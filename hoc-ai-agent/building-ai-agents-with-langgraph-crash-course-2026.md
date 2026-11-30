# Building AI Agents with LangGraph! (Crash Course 2026)

- Giảng viên: George Paterakis — 5,0/5 (1 đánh giá), 121 học viên
- Link: https://www.udemy.com/course/building-ai-agents-with-langgraph-crash-course-2026/
- Quy mô: 3 phần, 9 bài giảng, 1 giờ 54 phút — tiếng Anh
- Trạng thái: ĐÃ HỌC XONG 9/9 (100%), 24/11/2026 ~07:03, đợt quét Udemy số 50
- Cách học: video DRM không phát được trên trình duyệt cloud; đã đọc transcript chính thức của Udemy qua tính năng "Tìm kiếm" trong khóa học (chỉ mục phụ đề chính thức, có timestamp từng dòng), từ khóa "agent" và "state", mở rộng toàn bộ kết quả của cả 9 bài.

## Bài 1 — AI Agents Explained (9:39)

- AI agent là gì: agent = LLM + công cụ (tools) + bộ nhớ (memory), vận hành theo vòng lặp: quan sát → suy nghĩ → hành động. LLM quyết định gọi công cụ nào, gọi công cụ, nhận kết quả rồi lặp lại đến khi hoàn thành nhiệm vụ.
- Khác workflow truyền thống ở chỗ: developer chỉ định vai trò, hướng dẫn và tập hợp công cụ cho phép; còn agent tự quyết định gọi công cụ nào tiếp theo, khi nào dừng và trả lời.
- Điểm mấu chốt: agent linh hoạt nhưng khó đoán (flexible and unpredictable). Khi không biết trước "đường đi" và muốn tìm ra đường đi thì agent là lựa chọn đúng.
- Hạn chế: agent đơn giản không có state bền vững (no persistent state); nhiệm vụ thực tế cần nhiều bước và có state — đó là lý do cần LangGraph.

## Bài 2 — Course Material (0:55)

- Giới thiệu ngắn về khóa học: khóa miễn phí khoảng 2 giờ về AI agents và AI workflows.
- Tài liệu và code khóa học đính kèm trong phần Tài nguyên (Resources) của bài học; gợi ý học thêm về AI agents.

## Bài 3 — When to Build AI Agents and when not to. (5:46)

- NÊN dùng agent khi: đầu vào biến đổi và trình tự hành động đúng phụ thuộc vào đầu vào đó; khi không biết trước đường đi. Ví dụ: nhiệm vụ nghiên cứu (tìm nhiều nguồn rồi tổng hợp thành báo cáo có cấu trúc) và tự động hóa hỗ trợ khách hàng (yêu cầu khách hàng quá đa dạng, không thể viết sẵn mọi nhánh).
- KHÔNG nên dùng agent khi: đã biết trước đường đi (viết code/workflow cố định là đủ và chắc chắn hơn); khi quyết định của LLM kéo theo hậu quả thực tế lớn; và vì tạo agent tốn chi phí, khó đoán — không bao giờ chắc agent sẽ làm đúng ý mình.
- Kết luận: đừng lúc nào cũng dùng agent; chỉ dùng khi lợi ích bù đắp được độ phức tạp và sự không chắc chắn; nhiều khi chỉ cần viết code thẳng là tốt nhất.

## Bài 4 — Introduction to LangGraph - AI workflows (25:02)

- Từ vòng lặp agent tự do sang workflow có cấu trúc, xác định (deterministic).
- So sánh LangChain Agent với LangGraph: ở LangChain Agent, state là ẩn (chính là kết quả các tool) và LLM tự quyết định đường đi; ở LangGraph, state tường minh, có cấu trúc.
- Bốn khối xây dựng: state, nodes, edges, graph.
  - State là nơi dữ liệu được lưu và chảy xuyên suốt graph, được định nghĩa bằng TypedDict.
  - Mỗi node là một hàm Python nhận state hiện tại, làm việc rồi trả về dict các thay đổi — không sửa state trực tiếp (đây là lỗi thường gặp).
  - Edges là luồng điều khiển; conditional edges chọn node tiếp theo dựa trên state (hàm if-then-else theo tiêu chí, ví dụ rẽ sang research node khi needs_research = true).
- Khái niệm nâng cao:
  - Subgraph: có state, vòng lặp, routing riêng; tái sử dụng được; các key trùng tên tự động đồng bộ state giữa graph cha và graph con.
  - Send: gửi một state khác nhau tới từng node đích — dùng cho chạy song song.
  - Command: vừa cập nhật state vừa định tuyến trong một bước, hữu ích để tiếp tục từ checkpoint bị gián đoạn.
  - Agent as a Node: nhúng cả một agent hoàn chỉnh (dùng create_agent của LangChain) vào trong một node của graph.
- Quy tắc vàng cho production: phần xác định (validation, định dạng, logging) làm bằng code xác định; chỉ dùng node LLM agent cho suy luận và gọi tool; bắt đầu đơn giản, chỉ thêm phức tạp khi cần; mặc định production nên là hybrid (deterministic + agentic).

## Bài 5 — Code 9 LangGraph Agentic Workflows (15:29)

- Code thực hành 9 mẫu workflow agentic bằng LangGraph. Cách làm chung: định nghĩa workflow state (TypedDict), viết các hàm Python nhận state làm đầu vào, dùng StateGraph, add_node/add_edge rồi biên dịch graph; state tự động đi qua các node.
- 9 mẫu (theo mô tả khóa học): (1) Prompt Chaining, (2) Routing, (3) Parallelization, (4) Orchestrator-Workers, (5) Evaluator-Optimizer, (6) Agent as a Node, (7) Human in the Loop, (8) Reflection Loops, (9) Multi-Agent Supervisor.
- Ví dụ code quan trọng trong bài:
  - Routing có điều kiện theo state (có cần research hay không).
  - Chạy song song và gộp kết quả vào một state dạng list.
  - Mẫu map-reduce với state chứa URLs và URL results, fetch động từng URL.
  - Agent as a node: node research_agent chứa AI agent dùng tool, graph cha điều khiển khi agent chạy và chuyện gì xảy ra sau đó; ví dụ tool multiply và model gọi tool đọc message cuối từ state.
  - Subgraph tra cứu khách hàng (lookup theo customer ID rồi lưu gói dữ liệu vào state).
  - Mẫu hybrid: validate → process → format → output kết hợp node xác định và node agent.

## Bài 6 — Build your First Agentic Workflow with LangGraph (11:51)

- Xây workflow agent hoàn chỉnh đầu tiên. State đã được định nghĩa sẵn; node đầu tiên trích user request từ state, gọi LLM phân loại chủ đề và đặt needs_research = true nếu chủ đề là pricing, features hoặc comparison, ngược lại false; trả về partial state update dict (LangGraph cập nhật state từng phần hoặc toàn phần).
- Research node tra cứu topic trong state rồi lưu kết quả vào một field của state; sau đó LLM sinh phản hồi dựa trên research.
- Luồng: research → draft → review, rồi conditional edge; có cả subgraph với state phụ.
- Bài học lớn rút ra: cách xử lý state trong từng node khác nhau; đây là một trong những workflow agent phức tạp và thực tế nhất trong khóa học.
- Nhấn mạnh: khi xây agent cho khách hàng doanh nghiệp, human in the loop là điều quan trọng nhất.
- Cuối bài giới thiệu phần tiếp theo: memory.

## Bài 7 — Agents with Memory & Human Approval (24:40)

- Vấn đề của agent không có bộ nhớ: mỗi phiên hội thoại bắt đầu lại từ đầu; người dùng mong agent nhớ họ là ai, đã trao đổi gì, các quyết định và sở thích trước đó — agent không nhớ thì thiếu chuyên nghiệp.
- Hai loại state: application state (dữ liệu tầng ứng dụng: hồ sơ người dùng, sở thích, bước workflow hiện tại) và conversation state (lịch sử tin nhắn). Thiết kế state bằng TypedDict; tin nhắn được thêm vào list messages; agent vận hành với đầy đủ ngữ cảnh.
- Quản lý bộ nhớ dài: không lưu mọi thứ — chỉ lưu những gì agent cần cho từng việc; tóm tắt (summarize) trước khi lịch sử quá dài (ví dụ chỉ giữ 3 tin nhắn gần nhất bằng vài dòng Python); ví dụ: agent hỗ trợ không cần biết địa chỉ nhà của người dùng.
- Human approval: agent tự chủ thực hiện hành động thật (hoàn tiền, gửi email, gọi API) nên mọi hành động đều có hậu quả thật; cần phê duyệt của con người cho các hành động nhạy cảm — graph tạm dừng (interrupt) tại điểm phê duyệt, con người xem đề xuất kèm lý do của agent, dữ liệu liên quan và rủi ro, rồi chấp thuận/từ chối/sửa đổi, graph tiếp tục theo quyết định.
- Cần audit log ghi lại mọi quyết định của agent; đặc biệt cẩn thận với các thông báo pháp lý/tuân thủ vì một sai lầm lớn của agent có thể gây hậu quả nghiêm trọng.

## Bài 8 — How to code agents with memory & human approval (12:28)

- Agent stateless: mỗi lần gọi bắt đầu với context mới — hỏi "what is my name" ở lần gọi thứ hai thì agent không biết.
- Thêm memory bằng checkpointer (MemorySaver): mỗi cuộc hội thoại có thread_id riêng; gọi lại với cùng thread_id thì agent nhớ tên người dùng (ví dụ "Bob") và đơn hàng đã đặt.
- Code: định nghĩa chat node gọi LLM, lưu phản hồi vào messages state (reducer tự append tin nhắn mới); truy cập state như dict; lọc tin nhắn human/AI.
- Nâng cao: node load_memory và save_memory dùng user_id trong state để tải/lưu hồ sơ dài hạn (ngôn ngữ ưa thích, phong cách giao tiếp, vấn đề trước đây).
- Human approval bằng interrupt: graph dừng, đưa state cho người dùng kiểm tra, người dùng nhập quyết định trong terminal rồi dùng Command resume để tiếp tục.
- Có các hàm helper để xem nội dung state (phục vụ debug).
- Lưu ý: MemorySaver chỉ dùng cho demo, không dùng cho production.

## Bài 9 — Your First Agent with Memory and Human Approval (10:13)

- Bài tập tổng hợp: xây agent hoàn tiền (refund) có memory và human approval.
- Agent state gồm: messages, refund_amount_approved, modified_amount, action_taken.
- Các node: load_memory (lấy customer_id từ state rồi tải hồ sơ và sở thích người dùng), update_preference (cập nhật long-term memory và state khi người dùng đổi sở thích), save_memory (lưu memory dài hạn theo user_id và các field trong state).
- Dùng StateGraph với agent state, add_node, nối edges, truyền checkpointer; invoke graph và chờ ở điểm interrupt; in state sau phê duyệt (đã chấp thuận hay bị từ chối) rồi trả state về graph để tiếp tục và in final state.

## Áp dụng vào công việc thực tế

- Mặc định production là hybrid (deterministic + agentic): phần xác định (validation, định dạng, logging) làm bằng code xác định, chỉ dùng node LLM agent cho suy luận và gọi tool — áp dụng ngay cho pipeline video và các tool tự động hóa của Hoai (ví dụ: node xác định kiểm tra file/transcript trước khi đưa cho agent xử lý).
- Human in the loop là bắt buộc với mọi hành động có hậu quả thật (hoàn tiền, gửi email, gọi API, đăng bài): graph tạm dừng ở điểm phê duyệt, người duyệt xem đề xuất + lý do + rủi ro rồi mới cho tiếp tục; kèm audit log mọi quyết định của agent.
- Memory: phân biệt application state (hồ sơ, sở thích, bước workflow) với conversation state (lịch sử tin nhắn); chỉ lưu những gì agent cần cho từng việc, tóm tắt khi lịch sử quá dài; MemorySaver chỉ dùng cho demo, production cần checkpointer bền vững.
- Node không sửa state trực tiếp mà trả về dict thay đổi — quy tắc code cần nhớ khi viết LangGraph.
- Khi chưa biết trước "đường đi" (đầu vào biến đổi, ví dụ phân loại yêu cầu khách hàng rồi research) thì dùng agent; khi đã biết trước đường đi thì viết code/workflow cố định cho chắc chắn và rẻ hơn.
