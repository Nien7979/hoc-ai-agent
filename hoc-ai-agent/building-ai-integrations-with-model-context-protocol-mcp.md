# Building AI Integrations with Model Context Protocol (MCP)

- Khóa: Building AI Integrations with Model Context Protocol (MCP) — Anton Voroniuk & Lucas Soares, 4,3★ (143 đánh giá), 5.409 học viên, cập nhật 1/2026, tiếng Anh (trang ghi "Không có phụ đề" nhưng video thực tế giảng bằng nhiều ngôn ngữ: tiếng Tây Ban Nha bài 1, 3, 5, 8; tiếng Bồ Đào Nha bài 7, 14; tiếng Đức bài 10; tiếng Pháp bài 12; các bài viết đi kèm bằng tiếng Anh).
- Quy mô: 3 phần, 15 bài giảng, 1h38m, 5 trắc nghiệm, 1 hoạt động nhập vai.
- Đã học xong 15/15 bài (đọc transcript chính thức từng bài theo thứ tự), 5 trắc nghiệm đạt 22/22 câu đúng (4/4, 5/5, 4/4, 5/5, 4/4). Tiến độ Udemy: 95% (20/21).
- Hoạt động nhập vai "Explain MCP Like I'm Your Stakeholder" KHÔNG hoàn thành được do lỗi phía Udemy: tin nhắn mở đầu của AI stakeholder không tải được trong hơn 2 phút, sau khi gửi phần giải thích thì hiện "Lỗi — Đã xảy ra lỗi không xác định" và AI không trả lời; kết thúc không có báo cáo. Hoạt động không chấm điểm, không giới hạn số lần thử — thử lại sau.
- Học: đợt 83, 25/11/2026 ~20:27–21:01. Ghi chú từ transcript + bài viết chính thức của khóa.

## Bài 1 — Introduction to MCP (video, ~5 phút)

- MCP là giao thức mở chuẩn hóa kết nối giữa LLM và "context" (tài nguyên, công cụ, prompt).
- Vòng lặp agent: người dùng gửi truy vấn → LLM chọn dùng công cụ (tìm kiếm, Wikipedia, file, lịch, email...) hoặc trả kết quả cuối → lặp lại đến khi xong việc.
- Vấn đề M×N: mỗi LLM mới của nhà cung cấp khác phải viết lại kết nối tới cùng tài nguyên/công cụ/prompt; MCP là lớp trung gian biến bài toán thành M+N.
- Ba thành phần: Host (ứng dụng người dùng như Claude Desktop, IDE như Cursor, chứa LLM), Client (quản lý kết nối 1-1 với MCP server, phát hiện và gọi capability), Server (cung cấp tools, resources, prompts).
- Áp dụng: khi thiết kế pipeline AI, đừng viết tích hợp riêng cho từng LLM — đặt MCP làm lớp chuẩn ở giữa, để đổi LLM (Claude/GPT/Gemini) không phải viết lại tool.

## Bài 2 — What is MCP? (bài viết, ~3 phút)

- Bản viết tiếng Anh của bài 1: agent loop, bài toán M×N → M+N, Host/Client/Server, kèm tài liệu tham khảo (MCP official docs, thông báo của Anthropic).
- Áp dụng: dùng bài này làm tài liệu giải thích MCP cho stakeholder không kỹ thuật.

## Bài 3 — MCP Components and Capabilities (video, ~3 phút)

- Host quản lý tương tác và quyền của người dùng, điều phối luồng giữa yêu cầu gửi LLM và công cụ, hiển thị kết quả.
- Client quản lý kết nối 1-1, giao tiếp cấp giao thức, là trung gian host↔server, phát hiện và gọi capability.
- Server là dịch vụ bên ngoài, lớp bọc nhẹ quanh chức năng sẵn có, chạy local hoặc remote.
- 4 capability:
  - Tools — hàm thực thi do model điều khiển (như hàm Python); cần phê duyệt người dùng vì lý do bảo mật (ví dụ gửi email, lấy dữ liệu GitHub, cập nhật CSDL); mạnh nhất của MCP.
  - Resources — dữ liệu chỉ đọc do app điều khiển (nội dung file, bản ghi CSDL).
  - Prompts — mẫu do người dùng điều khiển, định hướng workflow (ví dụ mẫu review code).
  - Sampling — tương tác LLM do server khởi xướng, cần client hợp tác, tạo hành vi chủ động (ví dụ phân tích nhiều bước).
- Áp dụng: thiết kế tool nào cũng phải phân biệt rõ "tool ghi" (cần phê duyệt) và "resource đọc" (an toàn, không cần phê duyệt); dùng prompts để đóng gói quy trình chuẩn (review code, tóm tắt báo cáo).

## Bài 4 — Main Capabilities of MCP (bài viết, ~2 phút)

- Bản viết tiếng Anh của bài 3, kèm Key Takeaways và tài liệu (MCP official docs, Tools Specification). Áp dụng như bài 3.

## Bài 5 — MCP Communication Flow (video, ~3 phút)

- Luồng 7 bước: (1) người dùng gửi truy vấn cho host, (2) LLM trong host hiểu yêu cầu, (3) client kết nối tới server phù hợp, (4) phát hiện capability (tools/resources/prompts sẵn có), (5) LLM chọn capability và gọi, (6) server thực thi, (7) kết quả trả về client → tích hợp vào context của LLM → host trình bày đáp án cuối cho người dùng.
- Áp dụng: khi debug agent, đi theo đúng 7 bước này để xác định lỗi nằm ở khâu nào (phát hiện capability, gọi tool, hay thực thi).

## Bài 6 — How the Communication Flow Works? (bài viết, ~2 phút)

- Luồng đầy đủ 11 bước (thêm: client kết nối khi khởi động hoặc theo yêu cầu; thông tin capability được chuyển server→client→host; client xử lý lệnh thực thi; kết quả trả về; LLM tích hợp mọi thứ rồi sinh đáp án cuối) và bản rút gọn 7 giai đoạn.
- Áp dụng: dùng sơ đồ 11 bước làm checklist khi viết client — đặc biệt nhớ discovery có thể chạy lúc khởi động hoặc theo yêu cầu.

## Bài 7 — Building Your First MCP Server and Client (video, 25 phút)

- Thực hành theo ví dụ quickstart trong MCP docs. Cài uv (quản lý project Python), tạo thư mục "servidor MCP básico", `uv init` (tạo pyproject.toml), `uv venv`, kích hoạt venv, `uv add "mcp[cli]" httpx anthropic`.
- Tạo mcp_server.py và host_client_test.py. Server dùng `from mcp.server.fastmcp import FastMCP`, instance tên "servidor MCP simples", tool `@mcp.tool()` là hàm create_file(file_path, content) tạo file tại đường dẫn cho trước, chạy bằng `mcp.run(transport="stdio")`.
- Kiểm thử bằng MCP Inspector (`uv run mcp dev mcp_server.py`): kết nối, thấy tool create_file, chạy thử tạo test.txt — thành công.
- Client: lớp MCPClient với connect_to_server (async, dùng AsyncExitStack + stdio_client, tham số là đường dẫn script), process_query (liệt kê tools để discovery, gọi API Anthropic Claude Sonnet 3.5, xử lý tool_use → thực thi → gộp kết quả vào final text), chat_loop (vòng lặp chat mô phỏng host app). Chạy `uv run host_client_test.py mcp_server.py`, nhờ LLM viết đoạn văn 2 đoạn về pancake → tool tạo file pancake-essay.txt thành công.
- Áp dụng: đây là mẫu tối thiểu để xây MCP server/client Python đầu tiên — sao chép đúng khung này (FastMCP + stdio + MCPClient + chat_loop) rồi thay tool create_file bằng tool nghiệp vụ của mình (đọc file dữ liệu, gọi API nội bộ, ghi CSDL).

## Bài 8 — MCP Message Protocol: JSON-RPC 2.0 (video, ~5 phút)

- MCP dùng JSON-RPC 2.0 làm giao thức nhắn tin client↔server.
- 3 loại thông điệp: Request (ID + method + parameters; client→server), Response (cùng ID với request; thành công trả result, lỗi trả error), Notification (một chiều, thường server→client, đôi khi client→server — ví dụ báo đã khởi tạo xong).
- 2 transport: STDIO (local, chạy lệnh trên máy mình) và Streamable HTTP (remote, thay cho SSE cũ).
- Vòng đời 4 giai đoạn: Initialization (client gửi request, server báo version và capability, client xác nhận bằng notification), Discovery (client hỏi capability, server trả danh sách tools), Execution (client gọi hàm, server có thể gửi progress notification, cuối cùng trả kết quả), Termination (đóng kết nối, server xác nhận).
- Không cần hiểu sâu protocol vẫn xây được server/client, nhưng hiểu càng sâu càng làm tốt.
- Áp dụng: khi debug MCP, đọc log JSON-RPC theo ID để đối chiếu request/response; dùng notification để theo dõi tiến độ tool chạy lâu.

## Bài 9 — Understanding MCP Communication (bài viết, ~2 phút)

- Bản viết tiếng Anh của bài 8, kèm tài liệu (JSON-RPC 2.0 Specification, MCP Lifecycle Specification). Áp dụng như bài 8.

## Bài 10 — Building MCP Server-Client with Streamable HTTP Transport (video, ~19 phút)

- Xây server "personal assistant" với 4 tools (create/read/update/list files) + 1 prompt `@mcp.prompt` (hướng dẫn LLM quản lý file), chạy bằng `mcp.run(transport="streamable-http")`.
- Kiểm thử bằng MCP Inspector tại localhost:8000/mcp (chọn transport Streamable HTTP).
- Client gần như giống bản STDIO, chỉ khác: dùng `streamablehttp_client` thay cho stdio_client, chỉ cần URL server thay vì đường dẫn script; dọn dẹp thêm session context. Nhớ đặt biến môi trường ANTHROPIC_API_KEY hoặc file .env. Có thể deploy lên AWS, Google Cloud hoặc Hugging Face Spaces (dịch vụ host MCP server).
- Áp dụng: dùng STDIO cho tool chạy local (Cursor/Claude Code trên máy mình); dùng Streamable HTTP khi cần chia sẻ server cho đồng nghiệp hoặc deploy lên cloud cho pipeline AI dùng chung.

## Bài 11 — Setting Up Your Project (bài viết, ~5 phút)

- Hướng dẫn viết đầy đủ cho ví dụ Streamable HTTP (code server.py 4 tools có try-except; client dùng StreamClient, Claude Haiku 4.5, cổng 8000 mặc định, server_url http://localhost:{port}/mcp; bảng so sánh STDIO vs Streamable HTTP; các bước kiểm thử; ví dụ tạo file mcp_message.py).
- Lưu ý trong bài: video dùng Claude 3.5 Sonnet nhưng code đã cập nhật lên Claude Haiku 4.5.
- Áp dụng: copy nguyên khung server.py/client_streamable_http.py này làm template chuẩn cho server HTTP của team.

## Bài 12 — Setting Up MCP Servers with Claude Code (video, ~13 phút)

- Claude Code là công cụ coding agent chạy trong terminal của Anthropic, cài bằng `npm install -g @anthropic-ai/claude-code`.
- Tạo server "top three foods" (tool trả về món ăn yêu thích của Lucas), thêm vào Claude bằng `claude mcp add "Lucas top three foods" <đường dẫn python trong venv> <đường dẫn script>`; kiểm tra bằng `/mcp` — server đã kết nối; Claude xin phép rồi mới gọi tool. Lệnh tạo file .mcp.json; thêm cờ `-s project` để giới hạn server trong project hiện tại.
- Áp dụng: đăng ký MCP server của team vào Claude Code để Claude tự gọi tool nội bộ (đọc codebase, chạy kiểm thử, ghi file) ngay trong terminal; dùng `-s project` để mỗi repo có server riêng.

## Bài 13 — Setting Up Your Project (bài viết, ~4 phút)

- Bản viết đầy đủ cho ví dụ STDIO (bài 7): code server create_file, code client đầy đủ (connect_to_server, process_query, chat_loop), lệnh chạy `uv run host_client_test.py ./mcp_server.py`, ví dụ pancake essay. Áp dụng như bài 7.

## Bài 14 — Connecting MCP Servers to Cursor (video, ~4 phút)

- Cursor là fork của VS Code. Mở Cursor Settings qua Command Palette → Tools & Integrations → Add custom MCP tool → file mcp.json; khai báo tên server "LucasTop3Foods", `command` = đường dẫn Python (`which python`), `args` = [đường dẫn file server]. Chấm xanh = đã kết nối (chấm vàng/đỏ thì reload Cursor).
- Dùng qua Agent Chat (Ctrl+Shift+P → Open new agent chat), hỏi "What are Lucas's top three foods?" → Cursor xin phép → Run tool → trả kết quả.
- Áp dụng: cấu hình MCP server vào Cursor để agent trong IDE dùng được tool nội bộ (đọc tài liệu dự án, tạo file, chạy lệnh) mà không cần viết plugin riêng.

## Bài 15 — Setting Up Your Project (bài viết, ~2 phút)

- Bản viết đầy đủ cho kết nối Cursor (mcp.json: name/command/args; chấm xanh = đã kết nối; dùng qua Agent Chat). Áp dụng như bài 14.

## Áp dụng tổng thể vào công việc của anh Hoai

- (a) Xây MCP server Python đầu tiên bằng khung FastMCP + tool create/read/update/list file, test bằng MCP Inspector trước khi đưa vào pipeline.
- (b) Viết host client theo mẫu MCPClient (connect_to_server/process_query/chat_loop) để tích hợp LLM (Claude) với tool nội bộ qua STDIO khi chạy local và Streamable HTTP khi deploy chung.
- (c) Đăng ký server vào Claude Code (`claude mcp add`, `-s project`) và Cursor (mcp.json) để coding agent dùng được tool nội bộ.
- (d) Thiết kế tool theo nguyên tắc: tool ghi luôn cần phê duyệt người dùng, resource chỉ đọc, prompt đóng gói workflow chuẩn, sampling cho tác vụ nhiều bước.
- (e) Debug theo luồng 11 bước và log JSON-RPC theo ID.
- (f) Liên hệ thực tế: MCP là lớp chuẩn để Văn Phòng AI / muse2api / Xingchi relay tích hợp tool nội bộ mà không phải viết lại cho từng LLM; pipeline video có thể gọi agent qua MCP server chung (tóm tắt, phân loại, sinh mô tả) thay vì tích hợp riêng từng model.
