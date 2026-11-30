# Luyện thi Claude Certified Architect – Foundations (CCAR-F) — Ghi chú Phần 2: Kiến trúc Agentic

Học từ nguồn miễn phí (Hoai quyết 23/11 ~23:19, không mua Premium LearningVN 249.000₫/năm).
- **Nguồn 1:** Anthropic — "Building effective agents" — https://www.anthropic.com/engineering/building-effective-agents (bản hiện tại chuyển hướng về https://www.anthropic.com/research/building-effective-agents)
- **Nguồn 2:** dsprep — "Claude Certified Architect, Foundations (CCAR-F): Free Study Guide" — https://dsprep.com/Certifications/claude-certified-architect-foundations/
- Học xong 23/11 ~23:21. Không mở learningvn.com, không làm mini-test (nội dung trả phí), không mua/đăng nhập gói trả phí nào.
- Phần 1: ~/workspace/knowledge/hoc-ai-agent/learningvn-claude-certified-architect-phan-1.md

**Khung thi theo nguồn 2 (guide CCAR-F v1.0, tháng 7/2026):** 60 câu, 120 phút, 4 scenario rút từ 6 scenario, điểm đạt 720/1000. Domain 1 Agentic Architecture & Orchestration 27% (~16 câu), Domain 2 Tool Design & MCP Integration 18% (~11 câu), Domain 3 Claude Code 20%, Domain 4 Prompt Engineering & Structured Output 20%, Domain 5 Context Management & Reliability 15% (~9 câu). Domain 1 + 2 = 45% trọng số. Khi làm bài thi, trả lời theo **guide CCAR-F tháng 7/2026** (một số chi tiết trong nguồn 2 ghi "as of September 2026" — đổi tên Task→Agent, thêm tool_choice `none`, khác biệt guide vs docs hiện tại).

---

## 2.1 Agent, workflow hay pipeline: chọn kiến trúc đúng cho bài toán
**Lĩnh vực thi chính: Domain 1 — Agentic Architecture & Orchestration (27%), Task 1.1, 1.6; liên quan Domain 2 (18%) khi chọn tool.**

**Khái niệm (Anthropic)**
- **Workflow:** hệ thống mà LLM và tool được điều phối qua **code path định sẵn, có thể dự đoán**. Người thiết kế biết trước các bước; LLM chỉ thực thi từng bước.
- **Agent:** hệ thống mà **LLM tự quyết định động** quy trình và cách dùng tool, có thể chạy nhiều vòng, tự chọn bước tiếp theo dựa trên kết quả trước đó.
- **Pipeline** trong ngữ cảnh này là một dạng workflow cố định: chuỗi bước tuyến tính, đầu ra bước trước là đầu vào bước sau.

**Quy tắc quyết định — khi nào dùng agent, khi nào dùng workflow cố định**
- Dùng **workflow cố định / prompt chaining** khi: các bước đã biết trước, giống nhau với mọi input, cần **tính dự đoán, kiểm soát, chi phí thấp, dễ debug**; ví dụ checklist review nhiều khía cạnh cố định, trích xuất dữ liệu theo schema cố định.
- Dùng **agent** khi: không thể dự đoán trước số bước / thứ tự bước; cần **linh hoạt, khám phá, thích ứng** theo dữ liệu trả về; bài toán mở, nhiều nhánh, cần tự quyết định dùng tool nào, khi nào dừng.
- Nguyên tắc vàng của Anthropic: **"Start simple" — bắt đầu với giải pháp đơn giản nhất có thể (thường là một LLM call, rồi workflow), chỉ thêm tính agentic khi đo được nó cải thiện kết quả.** Đừng dùng agent cho bài toán mà một prompt + code đã giải quyết tốt. Thêm độ phức tạp chỉ khi có bằng chứng về độ chính xác/lợi ích.
- Đánh đổi: agent linh hoạt hơn nhưng **khó dự đoán, khó debug, tốn token, dễ chạy vòng lặp vô hạn, dễ sai lệch tích lũy**; workflow dễ kiểm thử, rẻ, ổn định nhưng cứng, không xử lý được trường hợp ngoài kịch bản.

**Cơ chế vòng lặp agent cơ bản (Task 1.1, nguồn 2)**
- Claude **không tự chạy tool**; nó trả về structured request (`tool_use` block với `id, name, input`), code của bạn chạy tool, rồi đưa kết quả trở lại bằng `tool_result` (khớp bằng `tool_use_id`).
- Vòng lặp: gửi messages + tools → đọc `stop_reason` → nếu `tool_use` thì chạy tool, append assistant turn + `tool_result` vào history, gửi lại toàn bộ history → lặp cho tới khi `stop_reason` là `end_turn` (hoặc các stop reason khác: `max_tokens, stop_sequence, refusal`; server-tool loop có thể trả `pause_turn` khi chạm giới hạn vòng lặp).
- API Messages là **stateless**: mỗi lần phải gửi lại toàn bộ history. `tool_result` phải đứng ngay sau `tool_use` nó trả lời; tool lỗi vẫn trả result với `is_error: true` để Claude tự sửa/thử lại.
- **Bẫy thi:** đừng parse text ("done", "task complete") để quyết định dừng; đừng dùng cap số vòng lặp làm cơ chế dừng chính — cap chỉ là backstop chống runaway. Claude Agent SDK có sẵn `max_turns`/`maxTurns` và `max_budget_usd`/`maxBudgetUsd` (mặc định không giới hạn), chạm giới hạn trả `ResultMessage` subtype `error_max_turns` / `error_max_budget_usd`.

**Ví dụ áp dụng**
- *Email triage:* nếu chỉ cần phân loại email vào 4 nhãn cố định + trích sender/subject → **workflow routing cố định** là đủ. Nếu email chứa nhiều yêu cầu, cần tra CRM, tra đơn hàng, rồi quyết định trả lời / hoàn tiền / leo thang tùy ngữ cảnh → **agent**.
- *Agent xử lý ticket:* ticket đơn giản, có quy trình xử lý chuẩn (xác minh KH → tra đơn → hoàn tiền dưới ngưỡng) → workflow có **prerequisite gate bằng code**. Ticket phức tạp, nhiều vấn đề gộp trong một message, cần điều tra → agent + coordinator.

---

## 2.2 Các mẫu agentic: prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer
**Lĩnh vực thi chính: Domain 1 (27%), Task 1.6 (decomposition), Task 1.2 (orchestrator); Domain 4 (20%) cho evaluator-optimizer/review đa lượt.**

**1. Prompt chaining — chuỗi prompt**
- Định nghĩa: chia task thành chuỗi bước, mỗi LLM call xử lý đầu ra của bước trước.
- Khi dùng: các bước **biết trước, cố định, cùng áp dụng cho mọi input**; mỗi bước dễ hơn và đầu ra kiểm tra được. Ví dụ: viết outline → kiểm tra outline → viết bài; trích xuất → kiểm tra → chuẩn hoá.
- Ưu: dễ debug, dễ kiểm soát, mỗi bước tập trung. Nhược: lỗi bước đầu lan sang bước sau; không thích ứng với input bất ngờ.

**2. Routing — định tuyến**
- Định nghĩa: phân loại input rồi chuyển cho **chuyên gia / prompt / tool phù hợp**, các nhánh còn lại không chạy.
- Khi dùng: input thuộc nhiều loại rõ rệt, mỗi loại cần xử lý khác nhau; cần tiết kiệm chi phí vì chỉ chạy nhánh cần thiết.
- Ví dụ: router phân loại ticket/email (billing / kỹ thuật / hoàn tiền / spam) rồi chuyển cho workflow chuyên biệt. Trong CCAR-F, routing còn là **classifier chọn subagent** (Task 1.2) và chọn tool (Task 2.1/2.3).
- Lưu ý: router sai thì toàn bộ nhánh sau sai — cần tiêu chí phân loại rõ ràng, few-shot ví dụ cho trường hợp mơ hồ.

**3. Parallelization — song song hoá (2 dạng)**
- **Sectioning (chia phần):** chia task thành các subtask độc lập, chạy song song, rồi tổng hợp. Ví dụ: review 14 file, mỗi file một pass riêng, sau đó một pass tích hợp cross-file.
- **Voting (bỏ phiếu):** chạy cùng task nhiều lần/instance độc lập, lấy kết quả đồng thuận hoặc tốt nhất. Tăng độ tin cậy nhưng tốn chi phí gấp nhiều lần.
- Khi dùng: subtask **độc lập, không phụ thuộc lẫn nhau**; cần giảm độ trễ (thời gian = subtask chậm nhất). **Bẫy:** nếu các pass cần kết quả của nhau thì không song song được; coordinator phải emit nhiều Task call trong **cùng một response** mới thực sự song song (Task 1.3-S3).

**4. Orchestrator-workers — điều phối viên + worker**
- Định nghĩa: một **LLM trung tâm (orchestrator/coordinator) tự động chia task thành subtask, giao cho các worker subagent chuyên biệt, rồi tổng hợp kết quả**. Đây là tên Anthropic dùng; nguồn 2 gọi là **hub-and-spoke** (Task 1.2).
- Khi dùng: task phức tạp, **subtask không định trước, phụ thuộc vào input cụ thể**; cần linh hoạt, cần nhiều chuyên môn khác nhau.
- 4 việc của coordinator: **decompose (chia), delegate (giao), aggregate (tổng hợp), decide (chọn subagent nào thực sự cần)**. Cần kiểm tra **coverage**: nếu chia hẹp quá, mỗi worker thành công nhưng báo cáo thiếu mảng lớn. Cần **delegation chi tiết**: mỗi subagent cần objective, output format, hướng dẫn tool và nguồn rõ ràng; giao mơ hồ → worker làm lệch, trùng lặp.
- Chi phí: agent thường tốn ~4x token so với chat; multi-agent tốn 3–10x so với single-agent (số liệu Anthropic trích trong nguồn 2). Vì vậy **đừng spawn mọi subagent cho mọi request** — coordinator phải phân tích query và chỉ gọi subagent cần thiết; phiên bản đầu của hệ thống Research từng spawn 50 subagent cho query đơn giản.

**5. Evaluator-optimizer — đánh giá + tối ưu lặp**
- Định nghĩa: một LLM **tạo** ra kết quả, một LLM khác (**evaluator**) **đánh giá/chấm** và đưa feedback, generator cải thiện lặp lại cho tới khi đạt tiêu chí hoặc hết vòng.
- Khi dùng: có **tiêu chí đánh giá rõ ràng** (ví dụ: bản dịch phải chính xác, code phải pass test, báo cáo phải đầy đủ nguồn) và có thể lặp nhiều vòng để cải thiện.
- Biến thể thi quan trọng: **multi-instance / multi-pass review (Task 4.6):** session tự review output của chính nó yếu hơn vì còn "reasoning context" của lúc tạo ra nó; phải dùng **instance độc lập, context mới** để review. Chia review lớn thành **per-file pass (lỗi cục bộ) + integration pass (lỗi cross-file)** — đừng chỉ tăng context window hay chạy 3 pass đầy đủ rồi lấy đa số.

**Bảng chọn mẫu (Task 1.6, nguồn 2)**

| Hình dạng bài toán | Chọn |
|---|---|
| Bước cố định, giống nhau mọi lần (checklist review, outline→viết) | Prompt chaining |
| Input nhiều loại, mỗi loại xử lý khác | Routing |
| Subtask độc lập, cần nhanh / cần độ tin cậy cao | Parallelization (sectioning / voting) |
| Bước tiếp theo phụ thuộc vào phát hiện trước đó, điều tra mở | Orchestrator-workers / dynamic decomposition |
| Có tiêu chí rõ, cần cải thiện lặp | Evaluator-optimizer |
| Review lớn, nhiều file | Per-file pass + integration pass |

**Ví dụ áp dụng**
- *Email triage:* routing phân loại → parallelization: 3 worker tra cứu song song (CRM, đơn hàng, lịch sử ticket) → orchestrator tổng hợp thành bản nháp trả lời → evaluator kiểm tra giọng văn + chính xác số tiền trước khi gửi.
- *Ticket:* prompt chaining cho ticket chuẩn (xác minh → tra cứu → xử lý); orchestrator-workers cho ticket phức tạp nhiều vấn đề (mỗi vấn đề một worker).

---

## 2.3 Thiết kế vòng lặp agent: guardrails, điều kiện dừng, kiểm soát chi phí
**Lĩnh vực thi chính: Domain 1 (27%) Task 1.1, 1.4, 1.5 + Domain 5 Context & Reliability (15%) Task 5.1, 5.2, 5.3; Domain 2 (18%) Task 2.2, 2.3 cho lỗi và tool.**

**Guardrails — rào chắn (phải bằng code, không chỉ bằng prompt)**
- **Nguyên tắc phân biệt quyết định:** thứ tự/quy tắc **bắt buộc, có hậu quả tài chính/an toàn** phải enforce bằng code (hook, prerequisite gate); prompt chỉ là hướng dẫn, model tuân theo "hầu hết thời gian", hook chạy **mọi lần** sự kiện xảy ra.
- **PreToolUse hook:** chặn/sửa **trước khi tool chạy** — chặn hoàn tiền > $500, chặn `process_refund` cho tới khi `get_customer` đã trả về verified customer ID. Trả `permissionDecision: deny` + `permissionDecisionReason` (Claude đọc lý do để không retry vô ích; `systemMessage` chỉ hiện cho user). Thứ tự ưu tiên: **deny > defer > ask > allow**; hook deny vẫn có hiệu lực ngay cả ở `bypassPermissions`.
- **PostToolUse hook:** chuẩn hoá/cắt gọn **kết quả tool trả về trước khi Claude đọc** — đổi timestamp Unix ↔ ISO, chỉ giữ 5 field liên quan trong 40+ field của order lookup, thay `updatedToolOutput`. **Không dùng PostToolUse để chặn** — lúc đó tool đã chạy xong, tiền đã hoàn.
- **Matcher chỉ khớp tên tool** (không khớp argument/path): kiểm tra `amount` **bên trong callback**, không đưa ngưỡng vào matcher. MCP tool có tên dạng `mcp__<server>__<action>`.
- **Poka-yoke tool:** thiết kế tool sao cho khó dùng sai — ví dụ thay tool `fetch_url` chung chung bằng `load_document` chỉ chấp nhận URL tài liệu hợp lệ; đặt tên tham số không gây nhầm (`user_id`, không phải `user`).
- **Human-in-the-loop:** phê duyệt **nằm ngoài hội thoại** — "An approval typed in chat approves nothing." Dùng `PreToolUse` trả `defer` để thoát và resume sau khi có quyết định của người; với hành động nhạy cảm, yêu cầu xác nhận rõ ràng trước khi chạy.

**Điều kiện dừng (stopping conditions)**
- Dừng khi **task hoàn thành** (Claude tự kết thúc, `stop_reason: end_turn`), khi **đạt tiêu chí đánh giá** (evaluator-optimizer), hoặc khi **hết backstop** (max turns / max budget).
- Dừng **không** dựa vào: text "done", regex trích quyết định từ output, cap vòng lặp tùy tiện (cap có thể cắt ngang task hợp lệ dài, và chạm cap không nói gì về việc task đã xong hay chưa).
- **Escalation là một dạng dừng có kiểm soát (Task 5.2):** leo thang ngay khi khách **yêu cầu gặp người** (không điều tra trước); khi **policy mơ hồ/im lặng** (ví dụ price-match đối thủ khi policy không nói); khi **không tiến triển được**. **Không leo thang** chỉ vì khách bực mình nhưng vấn đề đơn giản và trong khả năng agent; **không leo thang** chỉ vì case phức tạp nhưng policy đã bao phủ — phức tạp ≠ leo thang. Khi lookup trả nhiều khách trùng tên: **hỏi thêm identifier, không chọn bằng heuristic**. **Không** leo thang theo sentiment hay self-reported confidence thô — sentiment không tương quan với độ phức tạp; confidence thô chỉ dùng để **định tuyến review sau khi đã calibrate** (Task 5.5/4.6), không dùng làm trigger leo thang.
- **Lỗi và lan truyền lỗi (Task 5.3, 2.2):** subagent **tự phục hồi lỗi transient tại chỗ** (timeout, service unavailable → retry nội bộ), chỉ lan truyền lên coordinator lỗi không tự giải quyết được, kèm **structured error context**: failure_type, cái đã thử (query/action), partial results, cái còn thiếu. **Phân biệt:** access failure (timeout → cần quyết định retry) ≠ valid empty result (query chạy thành công, không match gì → trả kết quả rỗng thành công, không phải `isError`). Lỗi tool trả trong result với `isError: true` (MCP) / `is_error: true` (Messages API), kèm `errorCategory` (transient / validation / business / permission) + `isRetryable` + thông điệp plain-language nói **sai gì và nên thử gì tiếp** ("Rate limit exceeded. Retry after 60 seconds."). Lỗi chung chung "Operation failed" chặn mọi khả năng phục hồi. Phân loại retry: transient → retry; validation → sửa tham số rồi gọi lại; business/policy → không retry, giải thích cho khách.

**Kiểm soát chi phí**
- Chi phí tăng theo: số vòng lặp, số tool call, **kích thước context bị gửi lại mỗi vòng** (API stateless — toàn bộ history + tool result được gửi lại), số subagent, số pass review.
- Biện pháp: (1) cap `max_turns` + `max_budget_usd` làm backstop; (2) **cắt gọn tool output trước khi vào history** (PostToolUse hook, `response_format: concise` — ví dụ Slack concise dùng ~1/3 token); (3) chỉ spawn subagent cần thiết; (4) đưa khám phá dài dòng vào **subagent riêng / fork context**, chỉ trả summary về main; (5) dùng model nhỏ hơn cho subtask đơn giản (Haiku cho phân loại, Sonnet/Opus cho synthesis); (6) prompt caching khi có thể, tránh đổi `tool_choice` giữa các request làm mất cache; (7) batch API cho việc không cần real-time (giảm 50% chi phí, xem 2.5).
- **Context (Task 5.1):** tóm tắt làm mờ số chính xác (amount, date, order number, %); vì vậy tách **case facts** ra ngoài lịch sử tóm tắt — lưu vào block có cấu trúc (`<case_facts>` customer_id, order, amount, status) hoặc file; đặt **key-findings summary lên đầu** input dài (chống "lost in the middle"); subagent chỉ trả condensed findings + metadata (dates, source locations), không trả toàn bộ transcript/reasoning chain.

**Ví dụ áp dụng**
- *Email triage:* guardrail PreToolUse chặn gửi email ra ngoài khi chưa có người duyệt nếu email chứa hoàn tiền > ngưỡng; dừng khi đã phân loại + soạn nháp + ghi log; cap 10 turns/email, budget $0.05/email; tool `lookup_order` chỉ trả 5 field liên quan.
- *Ticket:* gate "verified customer ID trước refund" bằng hook; timeout tra cứu → retry 2 lần trong subagent rồi mới báo coordinator kèm partial results; khách yêu cầu người → escalate ngay kèm structured handoff (customer ID, root cause, amount, recommendation — vì human không thấy transcript).

---

## 2.4 Multi-agent & phối hợp nhiều tác tử
**Lĩnh vực thi chính: Domain 1 (27%) Task 1.2, 1.3, 1.7; Domain 5 (15%) Task 5.3, 5.4, 5.6; Domain 2 (18%) Task 2.3 cho phân bổ tool.**

**Mẫu phối hợp**
- **Hub-and-spoke / orchestrator-workers (1.2):** coordinator là trung tâm duy nhất giao tiếp, xử lý lỗi, tổng hợp. **Không** cho subagent nhắn peer-to-peer — mất observability, mất kiểm soát luồng thông tin, lỗi khó truy vết. Nếu hai subagent cần output của nhau → **đi qua coordinator**.
- **Agent teams (Claude Code):** các subagent có thể phối hợp chặt hơn, nhưng trong CCAR-F, đáp án chuẩn vẫn là coordinator routing.
- **Subagent invocation (1.3):** spawn bằng tool **Task** (guide gọi vậy; Claude Code v2.1.63 đổi tên thành **Agent**, Task vẫn là alias; trong Agent SDK còn hiển thị là "Task" trong `system:init`). Coordinator muốn spawn thì `allowedTools` phải chứa `"Task"` (theo guide).
- **AgentDefinition:** mỗi loại subagent có `description` (khi nào dùng — Claude dựa vào đó để auto-delegate), `prompt` (system prompt vai trò), `tools` (giới hạn tool; **bỏ trống = thừa hưởng mọi tool** — muốn read-only phải khai báo rõ), `model` (fable/opus/sonnet/haiku/inherit), cùng `disallowedTools, skills, mcpServers, maxTurns, background, permissionMode`…
- **Context passing — quy tắc quan trọng nhất:** subagent **không thừa hưởng conversation history của coordinator**. Nội dung duy nhất truyền sang là **prompt của tool spawn + system prompt + tool definitions** (+ CLAUDE.md project nếu có). Vì vậy phải **đưa đầy đủ findings vào prompt của subagent tiếp theo** — synthesis agent cần **toàn bộ** kết quả search + document analysis, không chỉ kết luận. **Ngoại lệ duy nhất: fork** — subagent fork thừa hưởng toàn bộ conversation tới thời điểm đó.
- **Tách content khỏi metadata (1.3-S2, 5.6):** giữ source URL, document name, page numbers, publication_date trong **field riêng**, không trộn vào text — để attribution sống sót qua mỗi handoff. Dạng record: `{claim, evidence_excerpt, source_url, document_name, publication_date}`.
- **Parallel spawning (1.3-S3):** coordinator emit **nhiều Task call trong cùng một response** → các subagent chạy đồng thời; thời gian = subtask chậm nhất. Trong Research system, 3–5 subagent song song là con số thực tế.
- **Session & fork (1.7):** session = conversation history SDK lưu trên disk (`~/.claude/projects/<encoded-cwd>/*.jsonl`), resume bằng `claude --resume <session-name|id>`, `--continue` cho session gần nhất, **fork** (`--fork-session`, `fork_session=True`, `/branch`) tạo session mới từ copy history rồi rẽ nhánh — fork chỉ branch **conversation, không branch filesystem**. Resumed session **không tự biết file đã đổi** — phải báo file nào đổi; nếu phần lớn tool output đã stale → bắt đầu session mới với structured summary thay vì resume.
- **Context trong codebase lớn (5.4):** cô lập khám phá dài dòng trong subagent (ví dụ Explore) hoặc `context: fork`, **persist findings vào file** (progress.txt, tests.json, git log), mang **phase summaries** sang phase sau; Grep tìm entry point → Read theo import, không đọc mọi file ngay từ đầu.

**Lỗi & độ tin cậy trong multi-agent (5.3, 5.6)**
- Subagent timeout → coordinator nhận structured error (failure_type, attempted query, partial results, coverage còn thiếu) rồi quyết định retry / re-delegate / proceed with partial + annotate coverage.
- **Provenance (5.6):** giữ claim-source mapping qua mọi bước tổng hợp; khi hai nguồn uy tín mâu thuẫn → **annotate conflict với cả hai nguồn, không tự chọn một giá trị**; để coordinator quyết định reconcile. Synthesis agent phải nhận đầy đủ mapping, không chỉ kết luận đã tóm tắt.
- **Coverage annotation:** output tổng hợp phải chỉ rõ finding nào được hỗ trợ tốt, finding nào chưa kiểm chứng được, nguồn nào còn thiếu.

**Ví dụ áp dụng**
- *Hệ thống nghiên cứu đa agent (Scenario 3 của CCAR-F):* coordinator → 4 subagent chuyên biệt (web search, document analysis, data analysis, synthesis). Search + analysis chạy song song; synthesis chỉ có tool `verify_fact` hẹp (scoped cross-role tool) thay vì toàn bộ web search tool; search timeout → trả structured error, coordinator re-delegate query hẹp hơn; synthesis giữ claim-source mapping, annotate conflict thay vì chọn bừa.
- *Email triage đa agent:* coordinator phân loại → worker tra cứu (CRM/order/history) song song → worker soạn thảo → reviewer độc lập kiểm tra trước khi gửi. Mỗi worker chỉ có tool của vai trò mình; synthesis worker không có quyền gửi email.

---

## 2.5 Đánh đổi kiến trúc: chi phí – độ trễ – độ phức tạp
**Lĩnh vực thi: xuyên suốt Domain 1 (27%) + Domain 2 (18%) + Domain 5 (15%); đặc biệt Task 1.2, 1.6, 4.5, 4.6, 5.4, 5.5.**

**Ba trục đánh đổi**
- **Chi phí (cost):** tính bằng token × số vòng × số agent × số pass. Multi-agent tốn 3–10x token so với single-agent; evaluator-optimizer và voting nhân chi phí theo số vòng/pass; context dài bị gửi lại mỗi request nên càng dài càng đắt. Giảm chi phí: workflow cố định thay agent khi được; model nhỏ cho subtask dễ; trim tool output; subagent thay vì nhét mọi thứ vào main context; batch API.
- **Độ trễ (latency):** agent nhiều vòng + nhiều subagent tuần tự = chậm; parallelization giảm latency (thời gian = subtask chậm nhất) nhưng tăng chi phí; batch API rẻ 50% nhưng **không có SLA độ trễ đảm bảo** (hầu hết xong <1h, tối đa 24h, hết 24h thì expire, kết quả lưu 29 ngày) — chỉ dùng cho việc không ai chờ (báo cáo overnight, audit tuần). Việc có người chờ (pre-merge check) phải dùng synchronous API.
- **Độ phức tạp (complexity):** càng nhiều agent, hook, pass, càng khó debug, khó dự đoán, khó bảo trì, càng nhiều điểm lỗi (decomposition hẹp, delegation mơ hồ, lỗi lan truyền). Quy tắc: **chọn kiến trúc đơn giản nhất đạt được độ chính xác yêu cầu; chỉ thêm một lớp phức tạp khi đo được cải thiện.**

**Các đánh đổi cụ thể cần nhớ cho thi**
- **Workflow cố định vs agent:** rẻ + dự đoán được + dễ test ↔ linh hoạt + xử lý trường hợp lạ. Chọn sai hướng nào cũng trả giá: workflow cho bài toán mở → thất bại ở edge case; agent cho bài toán cố định → tốn tiền, chậm, khó kiểm soát.
- **Một agent lớn vs nhiều agent nhỏ:** một agent có mọi tool (18 tool thay vì 4–5) → chọn tool kém chính xác hơn (độ chính xác giảm rõ sau 30–50 tool); nhiều agent nhỏ, mỗi agent ít tool chuyên biệt → chính xác hơn nhưng tốn token, cần coordinator, cần handoff đúng.
- **Cho subagent tool của vai trò khác:** tiện (khỏi qua coordinator) ↔ vi phạm least privilege, dễ misuse. Quy tắc: nếu nhu cầu thường xuyên nhưng đơn giản → cho **scoped tool hẹp** (ví dụ `verify_fact` cho synthesis agent, 85% case đơn giản); nếu phức tạp → **route qua coordinator**.
- **tool_choice:** `auto` (mặc định, model tự quyết có gọi tool không) ↔ `any` (bắt buộc gọi một tool, không chỉ định tool nào) ↔ forced `tool` (bắt buộc gọi tool chỉ định, dùng để ép bước đầu tiên như `extract_metadata`) ↔ `none` (cấm tool). Ép tool thì model không giải thích trước khi gọi; đổi `tool_choice` giữa các request làm mất prompt cache. Lưu ý: một số model mới (Opus 5.5, Fable/Mythos 5.1) trả 400 với `any`/forced tool — thay bằng `auto` + strict tool use / structured outputs.
- **Self-review vs independent review:** self-review rẻ, nhanh, nhưng yếu (bias từ reasoning context lúc tạo); independent review tốn gấp đôi nhưng bắt lỗi tốt hơn. Tương tự: tăng context window không giải quyết được chất lượng attention — chia per-file + integration pass mới giải quyết.
- **Độ chính xác vs chi phí review con người (5.5):** đo accuracy theo **document type và field**, sample cả output high-confidence (vì confidence thô chưa calibrate), calibrate ngưỡng trên dữ liệu đã label; chỉ đưa case mơ hồ/mâu thuẫn cho người review, không review tất cả (tốn kém) cũng không auto-approve tất cả (rủi ro).
- **Tóm tắt vs giữ nguyên context (5.1/5.4/1.7):** resume giữ mọi chi tiết nhưng chi phí mỗi request tăng dần và mang theo stale data; resume từ summary rẻ hơn nhưng mất số chính xác — chọn theo mức độ stale của dữ liệu cũ.
- **Batch vs real-time (4.5):** batch rẻ 50%, tối đa 100.000 request / 256 MB mỗi batch, `custom_id` (1–64 ký tự) để match kết quả trả về không theo thứ tự, chỉ resubmit request lỗi — nhưng không có SLA; SLA ví dụ: nộp batch mỗi 4h để đảm bảo SLA 30h với cửa sổ xử lý 24h.

**Ví dụ áp dụng — so sánh 2 thiết kế cho cùng hệ thống email triage**
- *Thiết kế A (rẻ, nhanh, đơn giản):* router cố định + 1 agent, tool giới hạn, cap 5 turns, không subagent. Chi phí ~1x, độ trễ thấp, dễ debug. Phù hợp khi email mẫu chuẩn, ít edge case.
- *Thiết kế B (đắt, chậm hơn, chính xác hơn):* orchestrator + 3 worker song song + evaluator + human review cho hoàn tiền > $500. Chi phí ~4–8x, độ trễ cao hơn nhưng xử lý được email phức tạp, nhiều yêu cầu gộp. Chỉ chọn B khi đo được first-contact resolution / độ chính xác tăng đáng kể (mục tiêu Scenario 1: 80%+ first-contact resolution, escalation accuracy 95%+).
- *Ticket:* ticket chuẩn → workflow; ticket cần điều tra nhiều nguồn → multi-agent; review code PR lớn → per-file pass + integration pass + independent reviewer, không phải "model lớn hơn + context lớn hơn".

---

## Ghi chú nhanh để ôn (quy tắc quyết định)
1. Bước biết trước → chaining; bước phụ thuộc phát hiện → orchestrator; input nhiều loại → routing; subtask độc lập → parallel; có tiêu chí rõ → evaluator-optimizer.
2. Quy tắc bắt buộc → code/hook, không phải prompt. Chặn trước khi chạy = PreToolUse; chuẩn hoá sau khi chạy = PostToolUse.
3. Dừng theo `stop_reason`, không theo text. Cap/budget chỉ là backstop.
4. Subagent không thừa hưởng history — đưa đủ dữ liệu vào prompt; giữ metadata nguồn ở field riêng.
5. Lỗi transient → retry tại chỗ; lỗi business → không retry, giải thích; empty result ≠ lỗi.
6. Leo thang khi: khách yêu cầu, policy im lặng, không tiến triển. Không leo thang theo sentiment/confidence thô hay chỉ vì case phức tạp.
7. Rẻ nhất chưa chắc tốt nhất: đo accuracy/latency/cost rồi mới thêm agent, subagent hay pass review.

---

## Tiến độ
- Phần 2 (chủ đề 2.1–2.5): XONG 23/11 ~23:21, học từ nguồn miễn phí (Anthropic + dsprep). Mini-test 2.6 không làm (nội dung trả phí của khóa).
- Tiếp theo: Phần 3 (Prompt Engineering & Tối ưu hóa) — học từ nguồn miễn phí tương tự khi Hoai bảo học tiếp.
