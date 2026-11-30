# Luyện thi Claude Certified Architect – Foundations (CCAR-F) — Ghi chú Phần 3: Prompt Engineering & Tối ưu hóa

Học từ nguồn miễn phí (Hoai quyết 23/11 ~23:19, không mua Premium LearningVN 249.000₫/năm).
- **Nguồn 1:** Anthropic Docs — Prompt engineering overview: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview — và trang con "Prompting best practices" (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), "Define success criteria and build evaluations" (https://platform.claude.com/docs/en/test-and-evaluate/develop-tests), "Reducing latency" (https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency)
- **Nguồn 2:** Anthropic Docs — Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs — và Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- **Nguồn 3:** dsprep — "Claude Certified Architect, Foundations (CCAR-F): Free Study Guide": https://dsprep.com/Certifications/claude-certified-architect-foundations/ — chỉ phần Domain 4 Prompt Engineering & Structured Output và các phần liên quan evaluator-optimizer / multi-pass review (Task 4.6), calibrate ngưỡng (Task 5.5).
- Học xong 23/11 ~23:54. Không mở learningvn.com, không làm mini-test 3.5 (nội dung trả phí), không mua/đăng nhập gói trả phí nào.
- Phần 1: ~/workspace/knowledge/hoc-ai-agent/learningvn-claude-certified-architect-phan-1.md
- Phần 2: ~/workspace/knowledge/hoc-ai-agent/learningvn-claude-certified-architect-phan-2.md

## Khung thi — Domain 4
- Domain 4 = Prompt Engineering & Structured Output, trọng số 20%, ~12 câu trong tổng 60 câu / 120 phút / 4 scenario rút từ ngân hàng 6 scenario; điểm đậu 720 trên thang 100–1.000 (theo dsprep, bám guide chính thức v1.0, hiệu lực tháng 7/2026).
- Domain 4 là domain chính trong Scenario "Claude Code for CI" và "Structured Data Extraction" (dsprep). Các Task 4.1–4.6: 4.1 tiêu chí review rõ ràng; 4.2 structured outputs; 4.3 evaluator-optimizer; 4.4 chọn sub-agent hay single agent; 4.5 giới hạn 3–5 sub-task / quản lý context; 4.6 multi-instance, multi-pass review.
- Lưu ý về phiên bản: dsprep cảnh báo tài liệu hiện tại (tới tháng 9/2026) có điểm khác guide tháng 7/2026 — khi làm bài thi, trả lời theo thuật ngữ / quyết định của guide, không theo tên tính năng mới nhất.

---

## 3.1 — Prompt Engineering nâng cao

### a) Rõ ràng, trực tiếp, chi tiết (Be clear, direct, and detailed)
- Anthropic: Claude hiểu được prompt rất dài và giàu context; prompt mơ hồ là nguyên nhân phổ biến nhất của đầu ra kém. Đừng giả định Claude hiểu ý mình.
- Viết chi tiết: nêu rõ bối cảnh, mục tiêu, đối tượng đọc, tiêu chí thành công, và cả "vì sao" nhiệm vụ quan trọng. Thêm context / động lực giúp Claude ưu tiên đúng thứ (ví dụ: "đây là email gửi khách hàng trả phí, cần lịch sự, không hứa hẹn thời gian cụ thể").
- Dùng từ ngữ chính xác, không mơ hồ; nếu có thuật ngữ chuyên ngành, định nghĩa ngay trong prompt.
- Prompt chi tiết tốt hơn prompt ngắn nhưng thiếu thông tin — đừng rút gọn tới mức mất bối cảnh cần thiết (xem thêm 3.2: rút gọn phần thừa, không rút phần quyết định chất lượng).

### b) Vai trò (role) — đặt ở system prompt
- Gán vai trò cụ thể trong system prompt: "You are a senior support engineer…", "You are a meticulous code reviewer…". Vai trò định hình giọng điệu, độ sâu, tiêu chuẩn nghề nghiệp.
- System prompt dùng cho hành vi / vai trò / quy tắc bền vững; user message dùng cho nhiệm vụ và dữ liệu cụ thể của lần gọi đó. Đừng trộn dữ liệu động vào system prompt — sẽ phá cache (xem 3.2).

### c) Tách dữ liệu khỏi chỉ dẫn — XML tags
- Dùng XML tags để phân tách rõ: chỉ dẫn ở ngoài, dữ liệu ở trong tag, ví dụ `<email>…</email>`, `<policy>…</policy>`, `<code>…</code>`, `<instructions>…</instructions>`. Claude được huấn luyện để hiểu và tôn trọng cấu trúc này.
- Lợi ích: tránh "prompt injection" vô tình (nội dung trong dữ liệu bị hiểu thành lệnh), giúp Claude trích đúng phần cần xử lý, và giúp việc parse / kiểm chứng sau này dễ hơn.
- Với dữ liệu dài, đặt tài liệu dài lên đầu prompt, câu hỏi / nhiệm vụ đặt ở cuối (xem mục e). Dùng tiêu đề, danh sách, tag để cấu trúc tài liệu dài; yêu cầu Claude "ground" câu trả lời bằng trích dẫn nguyên văn từ tài liệu (`<quote>…</quote>`) để giảm bịa đặt.

### d) Kiểm soát định dạng đầu ra
- Nói Claude "làm gì" thay vì chỉ nói "đừng làm gì": mô tả định dạng mong muốn một cách tích cực, cụ thể (ví dụ: "Trả về bảng Markdown có 3 cột: Vấn đề | Mức độ | Đề xuất").
- Cho dấu hiệu định dạng rõ ràng: ví dụ mẫu, hoặc yêu cầu output trong XML tags (`<summary>…</summary><action_items>…</action_items>`). Muốn JSON có cấu trúc chắc chắn thì dùng Structured Outputs (xem 3.4), đừng chỉ dặn bằng lời.
- Khớp phong cách prompt với định dạng output mong muốn; nếu muốn output ngắn gọn, chính prompt cũng nên ngắn gọn, có cấu trúc.

### e) Xử lý input dài (Long context tips)
- Đặt dữ liệu dài trước, câu hỏi sau: Anthropic ghi nhận cách này có thể cải thiện hiệu quả tới 30% so với đặt câu hỏi trước.
- Cấu trúc tài liệu dài bằng headings / XML; yêu cầu trích dẫn nguồn; nếu tài liệu quá dài, chia nhỏ (chunk) rồi tóm tắt từng phần, hoặc dùng sub-agent tóm tắt rồi chỉ trả về artifact đã tổng hợp (dsprep Task 4.5, Q16–Q17) — đừng nhồi toàn bộ raw data vào một context rồi kỳ vọng model nhớ hết.
- Đối với code review: giữ mỗi section <10% ngân sách context (dsprep Task 4.5); một agent chỉ nên đảm nhiệm 3–5 sub-task.

**Ví dụ áp dụng 3.1 — Email triage:**
System: "Bạn là nhân viên hỗ trợ cấp cao, lịch sự, không hứa hẹn SLA cụ thể."
User:
```
<instructions>Phân loại email dưới đây vào đúng 1 nhãn: billing / technical / refund / other. Trả kết quả trong <result><label>…</label><reason>…</reason><quote>…</quote></result>.</instructions>
<email>…nội dung email khách…</email>
<policy>…chính sách hoàn tiền (chỉ trích đoạn liên quan)…</policy>
```
Dữ liệu trong tag, chỉ dẫn ngoài tag; câu trả lời phải trích dẫn nguyên văn để kiểm chứng.

---

## 3.2 — Tối ưu hóa prompt cho hiệu suất

### a) Rút gọn mà vẫn giữ chất lượng — tránh thừa token
- Nguyên tắc Anthropic: prompt chi tiết thì tốt, nhưng phần thừa (lặp ý, bối cảnh không liên quan, ví dụ trùng lặp) chỉ tốn token, tăng độ trễ và làm loãng tín hiệu. Cắt phần thừa, giữ phần quyết định chất lượng: vai trò, tiêu chí, định dạng, ví dụ đại diện, dữ liệu cần thiết.
- Giảm độ trễ (Reducing latency): chọn model nhỏ hơn khi nhiệm vụ cho phép (Haiku cho phân loại / trích xuất / routing; Sonnet/Opus cho suy luận phức tạp); giới hạn `max_tokens` ở mức đủ dùng; dùng stop sequences để dừng sớm; dùng streaming để thấy token đầu tiên nhanh hơn; dùng Batch API cho khối lượng lớn không cần real-time.
- Tránh "extended thinking" / CoT dài khi không cần thiết — suy luận dài làm tăng cả token đầu ra lẫn độ trễ. Chỉ bật thinking cho nhiệm vụ thực sự cần suy luận nhiều bước.

### b) Thứ tự nội dung trong prompt
- Thứ tự chuẩn cho hiệu suất và cho cache: **nội dung tĩnh trước, nội dung động sau** — tool definitions → system instructions → context / ví dụ → dữ liệu của request hiện tại → câu hỏi cuối cùng.
- Với long context: dữ liệu dài lên đầu, query ở cuối (cải thiện tới ~30%, xem 3.1e).
- Đừng xen dữ liệu thay đổi (timestamp, ID request, nội dung user mới) vào giữa phần tĩnh — nó phá vỡ tiền tố chung và làm mất cache (xem mục c).

### c) Prompt caching — cấu trúc prompt quyết định hit/miss
- Cơ chế: cache lại tiền tố (prefix) của prompt bằng `cache_control`; lần gọi sau trùng tiền tố thì đọc từ cache, giảm chi phí và độ trễ. Có 2 cách: **Automatic caching** (một trường `cache_control` ở top-level, hệ thống tự đặt breakpoint ở block cacheable cuối cùng và tự dịch chuyển khi hội thoại dài ra) và **Explicit cache breakpoints** (đặt `cache_control` trực tiếp lên từng content block để kiểm soát chính xác).
- Thứ tự cache: `tools` → `system` → `messages`. Thay đổi ở tầng trên làm mất hiệu lực cả các tầng dưới (đổi tool definitions → mất toàn bộ cache; đổi system → mất system + messages).
- Đặt breakpoint ở **block cuối cùng mà tiền tố tới đó vẫn giống hệt nhau giữa các request** — tối đa 4 breakpoint. Lỗi thường gặp: đặt breakpoint sau block chứa timestamp / dữ liệu thay đổi mỗi request → hash tiền tố khác nhau, không bao giờ hit; sửa bằng cách dời breakpoint về block tĩnh cuối cùng (trước block động).
- Chi phí / TTL (theo trang Prompt caching): TTL mặc định 5 phút; 1 giờ tốn thêm (cache write 1h = 2× giá input cơ bản, 5 phút = 1,25×; cache read = 0,1×). Mỗi lần đọc cache sẽ làm mới TTL 5 phút. Cache hit yêu cầu trùng khớp 100% đoạn prompt, kể cả text và ảnh, tới breakpoint.
- Giới hạn tối thiểu để cache được: tùy model/nền tảng, ví dụ 1.024 token cho nhiều model (Opus 4.8, Sonnet 5…), 512 token cho một số model mới, 2.048 / 4.096 token cho một số model khác. Prompt ngắn hơn ngưỡng thì không được cache (không báo lỗi). Kiểm tra bằng `usage`: `total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens`; nếu cả hai trường cache đều = 0 thì prompt đã không được cache.
- Lookback: hệ thống chỉ tìm lại tối đa 20 block cho mỗi breakpoint; hội thoại dài quá mà breakpoint trôi xa hơn 20 block so với entry cũ thì cần thêm breakpoint giữa. Dùng Cache diagnostics để xem tiền tố của 2 request liên tiếp lệch nhau ở đâu.

**Ví dụ áp dụng 3.2 — Ticket routing số lượng lớn:**
System prompt tĩnh (vai trò + quy tắc phân loại + 3–5 ví dụ) đặt đầu và cache bằng breakpoint; mỗi ticket (nội dung động) đặt cuối. Dùng Haiku + Structured Outputs (schema `{category, priority, confidence}`), `max_tokens` vừa đủ, batch cho ticket không gấp. Không đặt timestamp/request-ID trước breakpoint; không bật thinking cho bài phân loại đơn giản.

---

## 3.3 — Few-shot learning & Chain-of-Thought

### a) Multishot prompting (few-shot)
- Anthropic: cho ví dụ là cách mạnh nhất để định hình định dạng, giọng điệu và tiêu chuẩn — tốt hơn nhiều so với chỉ mô tả bằng lời, đặc biệt với nhiệm vụ phức tạp.
- Số lượng: 3–5 ví dụ là điểm khởi đầu tốt (dsprep Q16 nhắc dùng 5-shot cho extraction). Ví dụ phải **liên quan, đa dạng và cân bằng**: bao phủ các nhãn / trường hợp biên, cả ví dụ đúng lẫn ví dụ "gần đúng nhưng sai" (ví dụ false positive) để model học ranh giới.
- Đặt ví dụ trong `<example>` tags có cấu trúc, mỗi ví dụ gồm input → output đúng định dạng mong muốn. Ví dụ không liên quan làm nhiễu và tốn token; ví dụ chỉ một chiều (toàn "critical") khiến model lệch nhãn.
- Đánh giá: nếu thêm ví dụ mà chất lượng không tăng, ví dụ đó thừa — cắt đi (nối với 3.2).

### b) Chain-of-Thought (CoT) — suy luận từng bước
- CoT: yêu cầu model suy luận từng bước trước khi kết luận ("Think step by step"). Anthropic: với model có thinking, ưu tiên dùng thinking tích hợp; CoT bằng lời là phương án dự phòng khi thinking tắt. Khi viết CoT, đưa hướng dẫn **chung** ("kiểm tra từng điều kiện, trích dẫn bằng chứng rồi mới kết luận") thay vì ra lệnh từng bước cứng nhắc — hướng dẫn quá chi tiết, áp đặt sẽ làm giảm chất lượng.
- Có thể kết hợp multishot + thinking: ví dụ mẫu cũng thể hiện quá trình suy luận, không chỉ đáp án cuối.

### c) Khi nào dùng CoT — và khi nào KHÔNG
- NÊN dùng: toán / logic nhiều bước, suy luận phức tạp, code review cần kiểm tra chuỗi điều kiện, nhiệm vụ mà đáp án trực tiếp thường sai.
- KHÔNG nên dùng: phân loại / trích xuất đơn giản, nhiệm vụ đã có ví dụ rõ ràng, yêu cầu real-time / chi phí thấp. Dsprep Q12 nhấn mạnh: đáp án đúng cho bài toán trích xuất chậm/kém không phải "thêm CoT" hay "dùng single agent", mà là prompt caching + structured outputs.

### d) Rủi ro của CoT
- **Tốn token và độ trễ:** CoT làm tăng mạnh output tokens; trang Reducing latency liệt kê CoT/thinking dài là một nguyên nhân gây chậm — cân nhắc model nhỏ hơn hoặc tắt thinking khi không cần.
- **Sai lệch tích lũy / trôi suy luận:** một bước sai sẽ kéo các bước sau lệch theo; suy luận càng dài càng dễ "overthinking" / lạc đề (Anthropic cảnh báo overthinking và việc chain prompt phức tạp cần draft → review → refine). Vì vậy CoT phải đi kèm tự kiểm tra (self-check: "kiểm tra lại đáp án có khớp dữ liệu gốc không") và/hoặc evaluator độc lập (xem 3.4), không tin mù quáng vào chuỗi suy luận.
- **Không thay thế được tiêu chí rõ ràng và schema:** CoT giúp suy luận tốt hơn, nhưng không đảm bảo output parse được hay đúng tiêu chí — cần structured outputs + evals.

**Ví dụ áp dụng 3.3 — Code review:**
Cho 4 ví dụ cân bằng trong `<example>`: 1 lỗi critical (SQL injection, kèm bằng chứng), 1 major, 1 minor (naming), 1 false positive (code trông nguy hiểm nhưng đã được sanitize — nhãn "no issue"). Prompt: "Suy luận từng bước theo checklist: (1) xác định dữ liệu không tin cậy, (2) truy vết tới sink, (3) kiểm tra biện pháp bảo vệ, (4) kết luận mức độ; trích dẫn dòng code liên quan trước khi kết luận." Không dùng CoT dài cho file chỉ đổi comment.

---

## 3.4 — Đánh giá & cải thiện chất lượng đầu ra

### a) Tiêu chí đánh giá rõ ràng (Define success)
- Trước khi tối ưu prompt, phải định nghĩa "thành công" bằng tiêu chí **cụ thể, quan sát được, đo được** — không dùng tiêu chí mơ hồ kiểu "trả lời hay". Ví dụ: "mọi trường bắt buộc có mặt; ngày tháng đúng định dạng ISO; nhãn thuộc tập cho phép".
- Xây evals: tập test "golden" (input + đáp án đúng), rubric chấm điểm (LLM-as-judge + người chấm mẫu), chạy trên tập nhỏ trước, đo failure modes, rồi mới lặp prompt. Anthropic: đầu tư vào evals trước khi scale; không tối ưu prompt bằng cảm tính trên 1–2 ví dụ.
- Dsprep Task 4.1: tiêu chí review phải rõ ràng để giảm false positive — mỗi mức độ (critical/major/minor) cần định nghĩa + ví dụ code minh họa; feedback phải ghi lại pattern đã phát hiện để vòng sau học được.

### b) Evaluator-Optimizer
- Mẫu "generator–evaluator" (Anthropic): một model tạo bản nháp, một model khác (evaluator) chấm / phê bình theo rubric, rồi generator sửa lại; lặp tới khi đạt ngưỡng.
- Dsprep Task 4.3 / Q19: evaluator-optimizer **phải có human-in-the-loop trước khi scale** — đừng tin blindly vào model eval, đừng scale ngay từ pass đầu tiên. Cách cải thiện đúng: cải thiện system prompt + thêm few-shot examples, rồi chạy lại vòng eval; không phải cứ tăng CoT hay tăng model.
- Evaluator cần tiêu chí riêng, độc lập với generator; nếu evaluator cũng là chính generator thì kết quả lạc quan giả (xem mục c).

### c) Multi-instance / Multi-pass review — vì sao self-review yếu
- Dsprep Task 4.6: **self-review yếu hơn hẳn independent review** — cùng một instance tự review code của chính nó sẽ có "false confidence", bỏ qua lỗi do cùng blind spot. Quy tắc: *never ship on first review; never trust your own review; never let the reviewer change code* (reviewer chỉ nêu vấn đề, người/instance khác sửa).
- Thiết kế đúng: **per-file pass + integration pass** — instance thứ nhất review từng file (kèm diff summary), instance thứ hai (fresh instance, context riêng) review tích hợp toàn bộ thay đổi; các reviewer có thể chạy song song dưới dạng sub-agents, mỗi sub-agent có context window riêng và chỉ trả về artifact đã tổng hợp (không trả raw data).
- Quyết định single-agent vs sub-agent (Task 4.4): dùng sub-agent khi công việc song song được, khi cần context riêng, hoặc khi một agent đã quá tải; single agent chỉ khi một model đủ khả năng và tiết kiệm context hơn.
- Giới hạn tải: một agent tối đa 3–5 sub-task (Task 4.5); nhiều hơn thì tách nhỏ / dùng sub-agent tóm tắt rồi trả artifact.

### d) Calibrate ngưỡng review (Task 5.5, dsprep)
- Ngưỡng review (ví dụ 0.7 / 0.8 trong các ví dụ của guide) **không phải hằng số đúng sẵn** — phải calibrate từ dữ liệu có nhãn: chọn ngưỡng theo trade-off false positive (báo sai → người dùng bỏ qua review) vs false negative (bỏ sót lỗi).
- Quy trình: bắt đầu từ ngưỡng mẫu, đo trên tập đã gán nhãn, điều chỉnh tới khi ổn định trong 2–3 ngày, theo dõi tỉ lệ false positive / accuracy theo thời gian; kiểm tra lại hàng tuần; lưu ngưỡng trong config, không hardcode; tiêu chí review ghi rõ trong prompt.
- Bẫy: đừng chọn ngưỡng theo số tròn cho đẹp; đừng chỉ nhìn accuracy tổng — 97% tổng thể vẫn có thể che giấu một segment (loại tài liệu / field) rất yếu. Phải đo accuracy theo từng doc type / field, và lấy mẫu stratified (cả mẫu high-confidence) để kiểm tra.
- Confidence: điểm confidence thô do model tự báo **bị loại** làm căn cứ escalation (dsprep Q3) — chỉ dùng confidence **đã calibrate, theo từng field** để routing review (Task 4.6/5.5).

### e) Structured Outputs — ép schema JSON, tránh parse text
- Cách dùng (Messages API): `output_config.format` với JSON Schema — định nghĩa `type: "object"`, `properties`, `required`, `enum`, `oneOf`…; có thể dùng tool `input_schema` làm schema (giới hạn 100 properties lồng nhau, tính cả schema của tool).
- Đảm bảo: output **luôn là JSON hợp lệ, đúng schema** — không cần parse text / regex, không sợ model thêm lời giải thích ngoài JSON. Muốn trích xuất dữ liệu có cấu trúc (extraction, classification, routing) thì đây là đáp án đúng, không phải "parse text cẩn thận hơn" (dsprep Q14, Task 4.2: validate và parse tại boundary).
- Giới hạn quan trọng (theo trang Structured Outputs): schema chỉ ép **cấu trúc**, không ép **giá trị đúng** — vẫn cần evals để kiểm tra ngữ nghĩa. Một số tính năng không tương thích (ví dụ: không dùng đồng thời với một số tính năng như extended thinking ở một số cấu hình / `tool_choice` ép buộc — kiểm tra bảng tương thích trên trang docs trước khi dùng); trang docs nêu Structured Outputs dùng qua Claude API / Claude Code SDK, và liệt kê các nền tảng chưa hỗ trợ — kiểm tra lại tính khả dụng theo nền tảng khi triển khai / khi gặp câu hỏi thi về nền tảng.
- Thực hành: mô tả rõ từng field trong schema (description), dùng `enum` cho nhãn cố định, `required` cho trường bắt buộc; thêm ví dụ few-shot đúng schema.

**Ví dụ áp dụng 3.4 — Ticket / extraction:**
Generator trích xuất `{ticket_id, category (enum), priority, due_date, confidence}` bằng Structured Outputs. Evaluator độc lập chấm từng field theo rubric (đúng nguồn? đúng định dạng? có trích dẫn?). Chạy per-file pass rồi integration pass bằng instance khác; ngưỡng routing review được calibrate từ 200 ticket đã gán nhãn (chọn ngưỡng cân bằng false positive/false negative, đo riêng theo từng category). Không bao giờ ship khi chỉ có self-review của chính generator, và không để reviewer tự sửa code/dữ liệu.

---

## Bẫy thi thường gặp (tổng hợp từ 3 nguồn)
1. Chọn "thêm CoT / single agent / thêm 1 ví dụ" khi đáp án đúng là prompt caching + structured outputs (Q12).
2. Cho rằng self-review đủ tốt — đáp án đúng là independent reviewer, reviewer không sửa code (Q13, Task 4.6).
3. Parse text bằng regex thay vì ép JSON schema và validate tại boundary (Q14, Task 4.2).
4. Dùng điểm confidence thô của model để quyết định escalation (Q3) — chỉ confidence đã calibrate theo field mới dùng để routing.
5. Lấy ngưỡng 0.7/0.8 trong ví dụ làm đáp án — ngưỡng phải calibrate từ labeled data; accuracy tổng cao có thể che segment yếu; phải stratified sampling.
6. Đặt cache breakpoint sau nội dung thay đổi mỗi request (timestamp) — phải dời về block tĩnh cuối cùng; đổi tools làm mất toàn bộ cache.
7. Nhồi toàn bộ raw data vào một context / một agent làm quá 5 sub-task — phải chunk, tóm tắt, dùng sub-agent trả về artifact (Q16–Q17, Q20).
8. Ví dụ few-shot chỉ một chiều / không liên quan / chỉ 1 ví dụ — cần 3–5 ví dụ đa dạng, cân bằng, có cả false positive.
9. Tin rằng prompt càng dài càng tốt, hoặc CoT dùng cho mọi task — cắt phần thừa, tắt thinking khi nhiệm vụ đơn giản.

---

## Tiến độ
- Phần 3 (chủ đề 3.1–3.4): XONG 23/11 ~23:54, học từ nguồn miễn phí (Anthropic Docs + dsprep Domain 4). Mini-test 3.5 không làm (nội dung trả phí của khóa).
- Tiếp theo: Phần 4 (Tích hợp Claude vào ứng dụng) — học từ nguồn miễn phí tương tự khi Hoai bảo học tiếp.
