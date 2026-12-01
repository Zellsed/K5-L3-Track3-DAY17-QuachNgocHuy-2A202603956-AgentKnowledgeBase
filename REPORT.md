# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Quách Ngọc Huy · **MSSV:** 2A202603956 · **Provider / model:** `LLM_PROVIDER=claude-cli`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

> Lưu ý chung: với `claude-cli`, số token là **ước lượng** (`approx_tokens` = số ký tự / 4) và latency gồm ~8 s khởi động CLI mỗi lời gọi. Chi phí USD tính từ token ước lượng × giá niêm yết Sonnet/Haiku 5.5 trong `.env` — dùng được để **so sánh tương đối**, không phải hoá đơn thật. Môi trường Windows: chạy với `PYTHONUTF8=1`; đã sửa `kb/crawl.py` (slug lấy bằng `Path(path).stem`, trước đó tách theo `/` nên trên Windows slug chứa cả đường dẫn và mọi gold page đều không khớp).

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống gọi cùng `llm.chat()` và cùng `flat_rag.generate()` (cùng `ANSWER_SYSTEM`, cùng `MODEL_STRONG`, cùng `max_tokens=500`); chỉ có *context* khác nhau. Cache theo hash (model, system, prompt, max_tokens) và cache hit phát lại latency gốc, nên chạy lại vẫn so được. **Token song song:** mỗi thread có `Usage` riêng (`threading.local`); `llm.imap` reset counter trong worker rồi `_merge` vào counter của thread gọi (dưới `_lock`). Benchmark `reset_usage()` quanh mỗi câu, và tách riêng usage của judge.
2. **Metadata trang:** `url, title, section, prev, next, links, symbols` (+ `slug` từ tên file, `markdown` là thân). `prev/next` → cạnh `NEXT` (Part 5) và trang kế trong `follow_links` (Part 3); `links` → `LINKS_TO` và `follow_links`; `symbols` → node `Symbol`/`Object`, cạnh `MENTIONS`/`MEMBER_OF`, seed GraphRAG và `RELATED` khi `--no-llm`.
3. **Loại câu:** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán trước khi chạy: flat thua ở **conflict** (top-k chỉ lấy một phía) và **multi_hop/aggregation** (thông tin rải nhiều trang).

## 1. Khám phá corpus

| Section | timeline-js | timeline-react | examples | features | installing | basics | best-practices | integrations | about | graph-nexus | site |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Số trang | 24 | 21 | 13 | 12 | 10 | 8 | 7 | 6 | 5 | 3 | 1 |

Dài nhất: `graph-nexus-timeline-js-api` (41 246 ký tự), `timeline-react-api` (34 757). Ngắn nhất: `examples-teammessages` (105), `examples-projecttimeline` (119). **16 cặp gần trùng** (Jaccard shingle-5 ≥ 0,5, khác section), tất cả là `timeline-js-*` ↔ `timeline-react-*` (vd. `handling-time` 0,98, `time-zones` 0,97). Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.setProperties`/`merge`/`options`/`expand`, `Graph.neighbours` (6).

Nhận xét: 45/110 trang thuộc Timeline JS/React và 16 cặp trong đó (32 trang) gần như y hệt, nên top-k dễ bị lấp bởi bản sao và mất chỗ cho trang khác. Một số câu trả lời nằm rải nhiều trang (q11 cần 3 trang, q23 cần 3) và có **mâu thuẫn thật** giữa các trang (PDF export: "None. The PDF writer is built into Nexus" ở `features-pdf-export` vs "requires importing PDFKit" ở `about-security`). Độ dài trang chênh 400× nên chunk cố định cắt các trang API dài thành nhiều mảnh mất ngữ cảnh.

## 2. Chunking, BM25, flat RAG

Đo trên **cả 23 câu có gold** (BM25, top-6 chunk → trang): `fixed` 499 chunk (1200 ký tự), `heading` 808 chunk (median 386).

| Chỉ số (23 câu) | `fixed` | `heading` |
|---|---|---|
| Có ≥1 gold trong top-6 | 23/23 | 23/23 |
| Gold-page recall trung bình | 0,92 | 0,93 |
| Gold ở hạng 1 | 17/23 | **21/23** |
| MRR trang gold đầu tiên | 0,862 | **0,949** |

Khác biệt ở recall chỉ một câu: q11 `fixed` 2/3 vs `heading` 3/3 (chunk "PDF Export > Dependencies" ngắn, tập trung nên lọt top-6). Khác biệt lớn ở **thứ hạng**: `heading` đẩy gold lên hạng 1 ở 21/23 câu. Breadcrumb `Title > H2 > H3` lặp lại tên tính năng trong mọi chunk của section (vd. "PDF Export > Text in PDF"), nên một đoạn chỉ nói "fonts are not embedded" vẫn khớp truy vấn "PDF fonts"; chunk ngắn theo section cũng ít bị chuẩn hoá độ dài BM25 phạt. Tokenizer tách `GraphNexus.webGLSupport` → `graphnexus.webglsupport, graphnexus, webglsupport, graph, nexus, web, gl, support`, nên câu hỏi viết "WebGL support" (q01) vẫn khớp tên API. Không bật embedding (corpus khớp tên API chính xác, BM25 đã đạt 23/23).

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (WebGL support) | 1 | `answer` | judge thấy đủ ngay sau search ban đầu |
| Câu thêm*: "Which pages does the Platforms and Dependencies page link to, and what license…" | 2 | `follow_links(…third-party-libraries)` → `answer` | đủ sau khi có danh sách link |
| q14 (migration React vs JS) | 2 | `open_page(timeline-react-migration)` → `answer` | đủ |
| q24 (giá license) | 4 | `search` ×4 (mỗi lần query mới, thêm 1–3 chunk) | hết `max_steps`, `sufficient=False` → trả lời "does not cover" |
| q25 (Svelte) | 4 | `search` → `open_page` → `search` → `search` | hết `max_steps`, `sufficient=False` |

\*Trong 25 câu benchmark không câu nào dùng `follow_links` (21/25 dừng ở bước 1), nên dùng một câu ngoài bộ đề để minh hoạ.

**Chi phí:** agentic 58 lời gọi / 25 câu = 2,3/câu (flat 1,0); token vào 2 449 vs 1 117/câu (×2,2); latency 31,0 s vs 14,8 s. Chi phí USD/câu gần như bằng (0,0032 vs 0,0035) vì phần thêm là lời gọi Haiku rẻ, và context agentic ít trùng lặp hơn. Phần lớn chi phí thêm dồn vào câu unanswerable (q24/q25: 5 lời gọi mỗi câu), đúng nơi judge "không bao giờ đủ".

## 4. Compiled wiki

- 22 trang chủ đề, 16 trang được đánh dấu bản sao, **36 dòng `CONFLICT:`**. Mâu thuẫn PDF tìm thấy ở 3 trang (`dependencies-security`, `export`), nguyên văn:
  `CONFLICT: PDF export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security] vs PDF export has no dependencies because the PDF writer is built into Nexus, so nothing needs installing, importing or loading by script tag [graph-nexus-features-pdf-export]`
- **Kiểm tra trang gốc:** `graph-nexus-features-pdf-export.md:20` "None. The PDF writer is built into Nexus, so there is nothing extra to install…"; `graph-nexus-about-security.md:27` "Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."; `graph-nexus-integrations-third-party-libraries.md:25` "PDF export uses PDFKit and can also use SVG-to-PDFKit." → mâu thuẫn **có thật**. Một số dòng CONFLICT khác là mâu thuẫn yếu/được hoà giải (vd. "no runtime dependencies" vs "extra dependencies for map mode", chính wiki ghi "may reconcile").
- Chi phí index wiki: **132 lời gọi** (110 fast + 22 strong), 220 506 token vào / 78 347 ra, ≈ **0,62 USD**, 2 011 s LLM.

## 5. Knowledge graph

| Lớp | Loại cạnh (số lượng) | Tổng |
|---|---|---|
| deterministic | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 | 1 242 |
| llm | REQUIRES 268, CONFIGURED_BY 261, PART_OF 165, DEFAULT_IS 93, ALTERNATIVE_TO 74, IGNORES 56, INCOMPATIBLE_WITH 47, REPLACED_BY 24 | 988 |
| derived | MENTIONED_IN 1 349, RELATED 730 | 2 079 |

Node (1 152): Symbol 266, Feature 228, Option 148, Value 112, Page 110, Method 80, Library 64, Component 51, Mode 37, Event 34, Section 11, Object 11. Bản `--no-llm`: 398 node / 1 398 cạnh. Chi phí lớp LLM: 110 lời gọi strong, 129 118 / 52 242 token, ≈ 0,78 USD.

- **Tỉ lệ bị loại:** sai ontology **0%**, sai evidence **0%** (988/988 triple đề xuất đều qua). Sonnet tuân thủ ontology đóng rất chặt; 959/988 evidence là chuỗi con nguyên văn, 29 chỉ qua nhờ ngưỡng ≥70% từ trùng. Bộ lọc vẫn hoạt động (test `test_extract_triples_validates` loại triple `LOVES` và evidence bịa), nhưng với model này nó không phải nút thắt chất lượng.
- **3 triple hữu ích:** `3D view -[INCOMPATIBLE_WITH]-> map mode` "Map mode is always 2D: `view3d` is ignored while a map is shown." (trả lời thẳng q10); `PDF export -[REQUIRES]-> PDFKit` [about-security] (một phía của q11); `combo().open -[INCOMPATIBLE_WITH]-> map mode` "You can't open combos in map mode." (q09).
- **Triple sai lọt lưới:** `Time Bar -[REQUIRES]-> map mode` [basics-time-bar], evidence "the time bar works with a chart in map mode…". Evidence là trích dẫn thật nên qua `evidence_ok`, nhưng quan hệ bị suy diễn sai ("works with" ≠ "requires"). Bộ lọc chỉ kiểm *trích dẫn có thật*, không kiểm *trích dẫn có hỗ trợ quan hệ*.

## 6. GraphRAG

- **q11:** seed = `ent:pdf export`, `ent:library`, `ent:nexus` + 3 trang BM25 (`third-party-libraries`, `about-security`, `basics-architecture`); subgraph 239 node / 493 cạnh, chạm 51 trang. Top passages chứa **cả 3 trang gold** + `installing-upgrading` (pdfkit "Required for PDF export"), và câu trả lời nêu rõ mâu thuẫn (judge 1.0). Flat top-6 cũng có đủ 3 trang gold (`third-party-libraries`, `about-security`, …, `features-pdf-export` ở hạng 6) nhưng câu trả lời **chọn một phía** ("Yes. PDF export uses PDFKit") → 0.5. Khác biệt không nằm ở recall mà ở chỗ graph đưa các fact `REQUIRES PDFKit` và đoạn "None. built in" cạnh nhau ở đầu context.
- **Bỏ hub cut-off** (`HUB_DEGREE=∞`): subgraph tăng 239 → **414 node**, 493 → 1 084 cạnh, chạm 94/110 trang (gần cả corpus, qua các hub như `page:graph-nexus-api-signatures` bậc 211). Context không đổi (vẫn ≤ `MAX_FACTS`=40, xếp theo `_edge_score`) nên câu trả lời q11 giống hệt — cut-off ở đây chủ yếu tiết kiệm tính toán và tránh nhiễu; nếu không có giới hạn `MAX_FACTS` thì nhiễu sẽ vào thẳng prompt.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 14% | 0% | 15.33 | 1.0 | 47 / 212 | 0.0022 | 0 |
| flat | 94% | 93% | 14.77 | 1.0 | 1117 / 125 | 0.0035 | 0 |
| agentic | 92% | 92% | 30.98 | 2.3 | 2449 / 173 | 0.0032 | 0 |
| wiki | 88% | 98% | 12.74 | 1.0 | 2100 / 124 | 0.0054 | 0 |
| graph | 88% | 93% | 14.09 | 1.0 | 2678 / 130 | 0.0067 | 0 |
| hybrid | 92% | 98% | 13.95 | 1.0 | 2737 / 130 | 0.0068 | 0 |

Theo loại (flat / agentic / wiki / graph / hybrid): single_hop 100/96/85/96/96 · multi_hop 88/88/100/75/75 · cross_component 100/100/67/67/100 · aggregation 75/75/100/75/75 · conflict 50/50/100/100/100 · unanswerable 100 cho mọi hệ thống có retrieval (closed_book 75%).

1. **Ai thắng ở đâu.** *single_hop*: flat (100%) — đáp án nằm trong một section, BM25 + breadcrumb đặt đúng chunk ở hạng 1; wiki thua (85%) vì nén thành fact làm rơi chi tiết (q15: có `focal` 1500 nhưng mất "smaller value = stronger perspective"; q22 mất id của parent aggregate). *conflict*: wiki/graph/hybrid (100%) vs flat/agentic (50%) — q11 ở trên; wiki thắng vì mâu thuẫn đã được biên dịch sẵn thành dòng `CONFLICT:`. *multi_hop/aggregation*: wiki (100%) — q07 (độ đo nào dùng hướng) và q18 (deprecation + upgrading) cần gom fact từ nhiều trang, wiki đã gom sẵn; flat/graph bỏ sót betweenness ở q07. *cross_component*: flat/agentic/hybrid (100%); graph thua q14 (seed rơi vào các trang Timeline "docs/getting-started", không chạm `*-migration` → recall 0, trả lời "does not cover") và wiki thua q09. Dự đoán "flat thua conflict" đúng; "flat thua multi_hop" chỉ đúng một phần (88%, thua wiki chứ không thua graph).
2. **Recall có giải thích accuracy không?** Chỉ ở hai đầu: closed_book recall 0% → 14%; graph q14 recall 0 → 0 điểm. Còn lại thì không: wiki và hybrid có recall cao nhất (98%) nhưng accuracy 88%/92% < flat (94%, recall 93%). Có 15 cặp (hệ thống, câu) recall = 100% mà vẫn < 1 điểm, vd. **wiki q09** recall 1.0 nhưng trả lời "The documentation does not cover this" (chunk wiki được chọn không chứa fact "combos đóng khi sang map mode") → 0; **flat q11** recall 1.0 nhưng chọn một phía → 0.5. Lưu ý recall của wiki/graph đo trên slug được *trích dẫn* trong context, nên dễ cao hơn lượng thông tin thật sự có.
3. **Điểm hoà vốn.** Hoà vốn khi `index_cost ≤ n × (cost_flat − cost_X)`. Ở đây chi phí/câu của wiki (0,0054) và graph (0,0067) **cao hơn** flat (0,0035) vì context của chúng dài hơn (2 100–2 700 vs 1 117 token) → hiệu số âm → **không bao giờ hoà vốn về token**; so với agentic (0,0032) cũng vậy. Index một lần: wiki 0,62 USD (≈ 177 câu flat), graph 0,78 USD (≈ 223 câu flat). Lợi ích của wiki/graph chỉ là *chất lượng* ở nhóm conflict (+50 điểm trên 1 câu) và latency thấp hơn agentic; nếu corpus thật có nhiều câu kiểu conflict/tổng hợp thì đó mới là lý do trả tiền index, không phải tiết kiệm token.
4. **Kiểm tra tay 5 câu:** đồng ý với judge **5/5** — agentic q02 = 0.5 (có `GraphNexus.mode("canvas")` + "before you create a chart" nhưng lại tự nói "docs don't say when", trong khi `integrations-webgl.md:37` có ghi); flat q11 = 0.5 (chọn một phía, đúng quy tắc JUDGE_SYSTEM); wiki q09 = 0 (từ chối dù có đáp án); graph q03 = 0.5 (thiếu "force-directed", có ở `layout-basics.md:31`); wiki q10 = 1 (đủ "always 2D" + "view3d ignored"). Ca biên: closed_book q25 = 0.5 (từ chối bịa tên package nhưng vẫn đưa bước cài generic) — tôi cũng chấm 0.5. **Thiên lệch có thể có:** judge cùng model Sonnet 5.5 với generator → có thể ưu tiên văn phong của chính nó (self-preference, Panickssery et al. 2024) và ưu tiên câu dài/nhiều trích dẫn (verbosity bias, Zheng et al. 2023); 5 câu kiểm tra không đủ để phát hiện thiên lệch nhỏ.
5. **Ý nghĩa thống kê** (bootstrap 1 000 lần trên 25 câu, CI 95% của hiệu accuracy): flat − closed_book = +0,80 [0,68; 0,90] (có ý nghĩa); flat − wiki = +0,06 [−0,06; 0,18]; flat − graph = +0,06 [−0,04; 0,18]; hybrid − flat = −0,02 [−0,08; 0,04]; flat − agentic = +0,02 [0,00; 0,06]. Mọi khoảng giữa các hệ thống có retrieval đều chứa 0 → **chưa đủ bằng chứng hệ thống nào hơn flat**. Nhóm `multi_hop + cross_component + conflict` (8 câu): flat 87,5%, hybrid 87,5%, graph 75% → không đạt điều kiện bonus "graph hơn flat ≥ 15 điểm".

**Giới hạn:** 25 câu (1 câu conflict, 2 aggregation → mỗi câu = 50 điểm % của nhóm), một lần chạy, judge cùng model generator, token ước lượng (claude-cli) và giá niêm yết chứ không phải hoá đơn, latency bị cộng ~8 s khởi động CLI cho mọi lời gọi.

## 8. Khuyến nghị

Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG với `heading_chunks` + BM25 làm mặc định**, vì trên corpus này nó đạt accuracy cao nhất (94%), rẻ nhất trong nhóm có retrieval trừ agentic (0,0035 USD/câu) và không tốn chi phí index; mọi chênh lệch với wiki/graph/hybrid đều nằm trong khoảng tin cậy chứa 0. Tôi sẽ thêm **bước biên dịch wiki một lần (~0,6 USD)** chủ yếu như công cụ *lint tài liệu*: nó tìm ra mâu thuẫn PDF thật mà flat bỏ qua, có giá trị cho đội viết docs hơn là cho từng câu trả lời. Graph/hybrid chỉ đáng khi có nhiều câu hỏi kiểu "X có dùng được với Y không" và khi đã có entity resolution; ở đây graph thua flat ở q14 vì seed sai, và lớp LLM (0,78 USD) không cải thiện accuracy tổng. Agentic nên dùng chọn lọc (router) cho câu khó/unanswerable, vì nó tăng gấp đôi latency mà không tăng accuracy.
