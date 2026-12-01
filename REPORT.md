# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Quách Ngọc Huy · **MSSV:** 2A202603956 · **Provider / model:** `LLM_PROVIDER=claude-cli`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

> Với `claude-cli`, token là **ước lượng** (`approx_tokens` = ký tự/4) và latency gồm ~8 s khởi động CLI mỗi lời gọi; chi phí USD = token ước lượng × giá niêm yết trong `.env`, chỉ dùng để so sánh tương đối. Trên Windows đã sửa `kb/crawl.py` (slug = `Path(path).stem`; bản cũ tách theo `/` nên slug chứa cả đường dẫn và không gold page nào khớp).

## 0. Đọc repo (mục 0.1)

1. Mọi hệ thống gọi cùng `llm.chat()` và cùng `generate()` (cùng `ANSWER_SYSTEM`, `MODEL_STRONG`, `max_tokens`); chỉ context khác nhau. Cache hit phát lại latency gốc. Token của thread song song: mỗi thread có `Usage` riêng (`threading.local`), `llm.imap` cộng (`_merge`) vào counter của thread gọi; benchmark tách riêng usage của judge.
2. Metadata: `url, title, section, prev, next, links, symbols` (+ `slug`, `markdown`). `prev/next` → cạnh `NEXT` (Part 5) và `follow_links` (Part 3); `links` → `LINKS_TO`, `follow_links`; `symbols` → node `Symbol`/`Object`, `MENTIONS`/`MEMBER_OF`, seed GraphRAG.
3. single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán: flat thua ở **conflict** (top-k lấy một phía) và **multi_hop/aggregation** (thông tin rải nhiều trang).

## 1. Khám phá corpus

| Section | timeline-js | timeline-react | examples | features | installing | basics | best-practices | integrations | about | graph-nexus | site |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Số trang | 24 | 21 | 13 | 12 | 10 | 8 | 7 | 6 | 5 | 3 | 1 |

Dài nhất: `timeline-js-api` (41 246 ký tự); ngắn nhất: `examples-teammessages` (105). **16 cặp gần trùng** (Jaccard shingle-5 ≥ 0,5, khác section), đều là `timeline-js-*` ↔ `timeline-react-*` (`handling-time` 0,98). Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

Nhận xét: 45/110 trang thuộc Timeline JS/React, 32 trang trong đó gần như y hệt nhau, nên top-k dễ bị bản sao lấp chỗ. Đáp án rải nhiều trang (q11, q23 cần 3 trang) và có **mâu thuẫn thật** (PDF: "None. The PDF writer is built into Nexus" vs "requires importing PDFKit"). Độ dài trang chênh ~400× nên chunk cố định cắt trang API dài thành mảnh mất ngữ cảnh.

## 2. Chunking, BM25, flat RAG

Đo trên cả 23 câu có gold (BM25, top-6): `fixed` 499 chunk, `heading` 808 chunk (median 386 ký tự).

| Chỉ số (23 câu) | `fixed` | `heading` |
|---|---|---|
| Có ≥1 gold trong top-6 | 23/23 | 23/23 |
| Gold-page recall | 0,92 | 0,93 (q11: 2/3 → 3/3) |
| Gold ở hạng 1 | 17/23 | **21/23** |
| MRR | 0,862 | **0,949** |

Khác biệt nằm ở **thứ hạng**. Breadcrumb lặp tên tính năng trong mọi chunk của section ("PDF Export > Text in PDF"), nên đoạn chỉ nói "fonts are not embedded" vẫn khớp "PDF fonts"; chunk theo section ngắn và tập trung nên ít bị chuẩn hoá độ dài phạt. Tokenizer tách `GraphNexus.webGLSupport` → `graphnexus, webglsupport, web, gl, support…`, nên "WebGL support" (q01) khớp tên API. Không bật embedding vì BM25 đã đạt 23/23.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | `answer` | đủ ngay sau search ban đầu |
| Câu thêm*: "Which pages does the Platforms and Dependencies page link to, and what license…" | 2 | `follow_links(…third-party-libraries)` → `answer` | đủ |
| q24 (giá license) | 4 | `search` ×4, mỗi lần query mới | hết `max_steps`, `sufficient=False` → "does not cover" |

\*21/25 câu benchmark dừng ở bước 1, không câu nào dùng `follow_links` (q14, q16 dùng `open_page`), nên minh hoạ bằng một câu ngoài bộ đề.

Chi phí: agentic 2,3 lời gọi/câu (flat 1,0), token vào 2 449 vs 1 117 (×2,2), latency 31,0 vs 14,8 s; USD/câu gần bằng (0,0032 vs 0,0035) vì lời gọi thêm là Haiku. Phần thêm dồn vào q24/q25 (5 lời gọi mỗi câu), nơi judge không bao giờ thấy đủ.

## 4. Compiled wiki

- 22 trang chủ đề, 16 bản sao, **36 dòng `CONFLICT:`**. Mâu thuẫn PDF (trang `dependencies-security`, `export`): `CONFLICT: PDF export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security] vs PDF export has no dependencies because the PDF writer is built into Nexus… [graph-nexus-features-pdf-export]`
- Kiểm tra trang gốc: `features-pdf-export.md:20` "None. The PDF writer is built into Nexus…"; `about-security.md:27` "requires importing PDFKit and optionally SVG-to-PDFKit"; `integrations-third-party-libraries.md:25` "PDF export uses PDFKit…" → **mâu thuẫn có thật**. Vài dòng CONFLICT khác yếu hơn (wiki tự ghi "may reconcile").
- Chi phí index: **132 lời gọi** (110 fast + 22 strong), 220 506 / 78 347 token, ≈ **0,62 USD**.

## 5. Knowledge graph

| Lớp | Loại cạnh (số lượng) | Tổng |
|---|---|---|
| deterministic | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 | 1 242 |
| llm | REQUIRES 268, CONFIGURED_BY 261, PART_OF 165, DEFAULT_IS 93, ALTERNATIVE_TO 74, IGNORES 56, INCOMPATIBLE_WITH 47, REPLACED_BY 24 | 988 |
| derived | MENTIONED_IN 1 349, RELATED 730 | 2 079 |

Node (1 152): Symbol 266, Feature 228, Option 148, Value 112, Page 110, Method 80, Library 64, Component 51, Mode 37, Event 34, Section 11, Object 11 (`--no-llm`: 398 node / 1 398 cạnh). Lớp LLM: 110 lời gọi strong, ≈ 0,78 USD.

- **Bị loại:** sai ontology 0%, sai evidence 0% (988/988 qua; 959 evidence khớp nguyên văn, 29 qua nhờ ngưỡng 70% từ). Bộ lọc đúng (test loại `LOVES` và evidence bịa) nhưng Sonnet tuân thủ ontology chặt nên nó không phải nút thắt.
- **Hữu ích:** `3D view -[INCOMPATIBLE_WITH]-> map mode` "Map mode is always 2D: `view3d` is ignored…" (q10); `PDF export -[REQUIRES]-> PDFKit` [about-security] (q11); `combo().open -[INCOMPATIBLE_WITH]-> map mode` "You can't open combos in map mode." (q09).
- **Sai lọt lưới:** `Time Bar -[REQUIRES]-> map mode`, evidence "the time bar works with a chart in map mode". Trích dẫn có thật nên qua `evidence_ok`, nhưng "works with" ≠ "requires": bộ lọc kiểm trích dẫn tồn tại, không kiểm nó có hỗ trợ quan hệ.

## 6. GraphRAG

- **q11:** seed `ent:pdf export`, `ent:library`, `ent:nexus` + 3 trang BM25; subgraph 239 node / 493 cạnh, 51 trang. Passages chứa **cả 3 gold** + `installing-upgrading`, câu trả lời nêu mâu thuẫn (1.0). Flat top-6 cũng có đủ 3 gold (`features-pdf-export` ở hạng 6) nhưng trả lời "Yes. PDF export uses PDFKit" (0.5). Khác biệt không ở recall mà ở chỗ graph đặt fact `REQUIRES PDFKit` và đoạn "built in" cạnh nhau đầu context.
- **Bỏ hub cut-off:** 239 → **414 node**, 493 → 1 084 cạnh, 94/110 trang (qua hub như `page:graph-nexus-api-signatures` bậc 211). Context vẫn bị chặn ở `MAX_FACTS`=40 nên câu trả lời q11 không đổi; cut-off chủ yếu giảm tính toán và nhiễu ứng viên.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 14% | 0% | 15.33 | 1.0 | 47 / 212 | 0.0022 | 0 |
| flat | 94% | 93% | 14.77 | 1.0 | 1117 / 125 | 0.0035 | 0 |
| agentic | 92% | 92% | 30.98 | 2.3 | 2449 / 173 | 0.0032 | 0 |
| wiki | 88% | 98% | 12.74 | 1.0 | 2100 / 124 | 0.0054 | 0 |
| graph | 88% | 93% | 14.09 | 1.0 | 2678 / 130 | 0.0067 | 0 |
| hybrid | 92% | 98% | 13.95 | 1.0 | 2737 / 130 | 0.0068 | 0 |

Theo loại (flat / agentic / wiki / graph / hybrid): single_hop 100/96/85/96/96 · multi_hop 88/88/100/75/75 · cross_component 100/100/67/67/100 · aggregation 75/75/100/75/75 · conflict 50/50/100/100/100 · unanswerable 100 cho mọi hệ thống có retrieval (closed_book 75).

1. **Ai thắng.** *single_hop*: flat (100%); wiki thua (85%) vì nén thành fact làm rơi chi tiết (q15 mất "smaller focal = stronger perspective", q22 mất id parent aggregate). *conflict*: wiki/graph/hybrid 100% vs flat/agentic 50% (q11, mâu thuẫn đã được biên dịch sẵn hoặc đặt cạnh nhau). *multi_hop/aggregation*: wiki 100%, vì q07 (độ đo nào dùng hướng) và q18 (deprecation + upgrading) cần gom fact nhiều trang; flat/graph bỏ sót betweenness ở q07. *cross_component*: flat/agentic/hybrid 100%; graph thua q14 (seed rơi vào trang Timeline "docs", không chạm `*-migration`, recall 0), wiki thua q09. Dự đoán "flat thua conflict" đúng; "flat thua multi_hop" chỉ đúng so với wiki.
2. **Recall và accuracy.** Chỉ giải thích được ở hai đầu (closed_book recall 0 → 14%; graph q14 recall 0 → 0 điểm). Wiki/hybrid recall cao nhất (98%) nhưng accuracy 88%/92% < flat (94%). Có 15 cặp recall = 100% mà < 1 điểm, vd. **wiki q09** trả lời "does not cover" vì chunk wiki được chọn không có fact cần thiết (0); **flat q11** chọn một phía (0.5). Recall của wiki/graph đo trên slug được trích dẫn, nên dễ cao hơn thông tin thực có.
3. **Hoà vốn:** cần `index_cost ≤ n × (cost_flat − cost_X)`. Wiki (0,0054/câu) và graph (0,0067) **đắt hơn** flat (0,0035) vì context dài hơn → hiệu số âm → **không bao giờ hoà vốn về token** (so với agentic 0,0032 cũng vậy). Index wiki 0,62 USD ≈ 177 câu flat; graph 0,78 USD ≈ 223 câu. Lợi ích chỉ ở chất lượng nhóm conflict/tổng hợp.
4. **Kiểm tra tay 5 câu: đồng ý 5/5** — agentic q02 = 0.5 (có `GraphNexus.mode("canvas")` + "before you create a chart" nhưng lại nói "docs don't say when", trái `integrations-webgl.md:37`); flat q11 = 0.5 (chọn một phía); wiki q09 = 0 (từ chối dù có đáp án); graph q03 = 0.5 (thiếu "force-directed", `layout-basics.md:31`); wiki q10 = 1. **Thiên lệch:** judge cùng model Sonnet 5.5 với generator → self-preference (Panickssery et al. 2024) và verbosity bias (Zheng et al. 2023); 5 câu không đủ phát hiện thiên lệch nhỏ.
5. **Bootstrap** (1 000 lần, CI 95% hiệu accuracy): flat − closed_book +0,80 [0,68; 0,90]; flat − wiki +0,06 [−0,06; 0,18]; flat − graph +0,06 [−0,04; 0,18]; hybrid − flat −0,02 [−0,08; 0,04]; flat − agentic +0,02 [0,00; 0,06]. Giữa các hệ thống có retrieval mọi khoảng đều chứa 0 → **chưa đủ bằng chứng hệ thống nào hơn flat**. Nhóm multi_hop + cross_component + conflict (8 câu): flat 87,5%, hybrid 87,5%, graph 75% → không đạt bonus "graph hơn flat ≥ 15 điểm".

**Giới hạn:** 25 câu (1 conflict, 2 aggregation → mỗi câu = 50 điểm % của nhóm), một lần chạy, judge cùng model generator, token ước lượng và giá niêm yết chứ không phải hoá đơn, latency cộng ~8 s khởi động CLI.

## 8. Khuyến nghị

Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG (`heading_chunks` + BM25) làm mặc định**, vì ở đây nó có accuracy cao nhất (94%), 0,0035 USD/câu và không tốn index; chênh lệch với wiki/graph/hybrid đều nằm trong CI chứa 0. Tôi sẽ thêm **biên dịch wiki một lần (~0,6 USD) như công cụ lint tài liệu**: nó tìm ra mâu thuẫn PDF thật mà flat bỏ qua. Graph/hybrid chỉ đáng khi có nhiều câu "X dùng được với Y không" và đã có entity resolution; ở đây graph thua q14 vì seed sai, và lớp LLM (0,78 USD) không tăng accuracy tổng. Agentic nên dùng qua router cho câu khó/unanswerable, vì nó gấp đôi latency mà không tăng accuracy.
