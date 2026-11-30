# Model Context Protocol: Build MCP Servers and Clients Python — Tóm tắt tiếng Việt

- **Khóa học:** Model Context Protocol: Build MCP Servers and Clients Python
- **Giảng viên:** Ryan Banze — **Đánh giá:** 4,8/5 (20 đánh giá), 853 học viên
- **Quy mô:** 14 bài, ~1 giờ 47 phút (Phần 1: 32 phút, Phần 2: 1 giờ 14 phút), cập nhật 4/2026
- **Ngôn ngữ:** tiếng Anh, phụ đề tiếng Anh [Tự động]
- **Link:** https://www.udemy.com/course/model-context-protocol-build-mcp-servers-and-clients-python/
- **Tình trạng học:** HỌC XONG 13/14 bài qua transcript chính thức, 24/11/2026 ~08:04. Video LỖI DRM ở cả 14 bài trên trình duyệt cloud ("Không thể phát video được bảo vệ này", 0:00/0:00, bấm "Thử lại" không hết) nên học bằng transcript. Riêng **bài 8 LỖI transcript phía Udemy** (panel hiển thị toàn bộ nội dung bài 7; tìm "FastMCP" chỉ trả đúng 1 dòng phụ đề cho bài 8, trùng dòng 3:00 của bài 7) — tóm tắt bài 8 dựa trên mô tả chính thức của bài học + dòng phụ đề duy nhất, KHÔNG phải transcript đầy đủ.
- **Tiến độ Udemy:** 0/14 (học qua transcript, video chưa xem nên chưa đánh dấu hoàn thành).
- **Lưu ý:** phụ đề tự động có vài chỗ nghe sai, đã hiệu chỉnh theo ngữ cảnh: "LNNs" = LLMs, "Cloud Desktop" = Claude Desktop, "ROMs" = prompts, "Starlet/UVicon" = Starlette/Uvicorn.

---

## Bài 1 — Introduction (2 phút)

MCP chuẩn hóa cách agent kết nối tool và dữ liệu, thay cho việc hard-code từng tích hợp. Code agent hiện tại lộn xộn: tool call hard-code, context lắp ráp khác nhau mỗi dự án. Với MCP, thay vì nối tay từng cái, xây hoặc cắm một MCP server; agent tự phát hiện khả năng, gọi khi cần, thay module không cần viết lại. Tính mô-đun giúp agent mở rộng về độ phức tạp, năng lực và số hệ thống chạm tới. Khóa học đi sâu cách hoạt động thực tế: tool calling ở mức dây (wire level), vì sao protocol thiết kế như vậy, các đường đi tutorial thường bỏ qua — code thật, trade-off thật.

**Áp dụng:** tách tool thành MCP server riêng thay vì hard-code vào agent; đánh giá vendor/tool theo chuẩn MCP thay vì tích hợp riêng lẻ.

## Bài 2 — Env setup and tool calling (10 phút)

Model API (Anthropic/OpenAI/Google) chỉ cho "dumb model": text in, text out, không internet, không dữ liệu live, không hành động. Tool calling: model phát ra structured call, ứng dụng thực thi với API thật, trả kết quả về, model dùng kết quả viết câu trả lời cuối.

Thực hành: cài `uv` (Astral) trên Windows, kiểm tra `uv version`, Python 3.13 (MCP Python yêu cầu ≥ 3.10), tạo venv bằng `uv`, kích hoạt venv, cài MCP Python SDK (+ CLI extras, ipykernel, Anthropic), import MCP kiểm tra đường dẫn cài đặt. Demo notebook với Anthropic: API key lưu biến môi trường (getpass, không hard-code), khởi tạo client, dùng model rẻ nhất. Hỏi "What's the weather in Tokyo?" không tool → model chỉ đoán theo kiến thức, tự thừa nhận cần kiểm tra app thời tiết. Thêm tool `get_weather` (trả hard-coded): định nghĩa tool (name, description, schema: city kiểu string bắt buộc), gửi cùng câu hỏi → model trả `stop_reason` "tool use", content chứa tool cần gọi + input. Code tự chạy hàm (model không chạy code), lấy tool ID để model đối chiếu kết quả với đúng lời gọi, gửi lại kết quả bằng 3 message (câu hỏi gốc, response chứa tool call, tool result kèm tool ID — model không tự nhớ kết quả tool, phải gửi lại tường minh), trích text cuối → câu trả lời dựa trên kết quả tool. Vòng lặp đầy đủ: model yêu cầu tool → code chạy → gửi kết quả lại → model hoàn thiện câu trả lời; trong agent thật vòng lặp này chạy tự động.

**Áp dụng:** tách rõ model (quyết định gọi tool) và code của mình (thực thi, trả kết quả); luôn truyền tool ID + giữ lịch sử (câu hỏi + tool call + tool result) khi gửi lại cho model; API key qua biến môi trường/getpass; quy trình setup chuẩn uv + venv + Python ≥ 3.10 + MCP SDK làm template cho mọi dự án MCP Python sau này.

## Bài 3 — Universal Tool-Connection Protocol (MCP) Concept (2 phút)

Một tool call là một round trip; agentic loop = bọc trong vòng lặp: kiểm tra `stop_reason`, nếu `tool_use` thì chạy hàm và đưa kết quả lại, nếu `end_turn` thì xong. Model quyết định gọi bao nhiêu tool, thứ tự nào; mình định nghĩa tool, model điều khiển trình tự.

Vấn đề: mỗi kết nối tool phải xây từ đầu, Claude nối GitHub khác GPT-4 nối GitHub, không tái dùng, bảo trì riêng. 10 model × 100 tool = 1.000 tích hợp tùy chỉnh; API tool đổi thì nhiều tích hợp hỏng độc lập. MCP gộp lại: M×N → M+N. Mỗi AI implement MCP một lần (client), mỗi tool implement một lần (server). 10 model + 100 tool = 110 implementation, client nào cũng nói chuyện được với server nào. Ví như USB: trước USB mỗi thiết bị một cổng riêng; USB cho mọi người một chuẩn chung; MCP là chuẩn đó cho AI và tool.

**Áp dụng:** khi cần nối nhiều model với nhiều hệ thống nội bộ, đừng viết tích hợp điểm-điểm; đầu tư một lần vào MCP server cho mỗi hệ thống; tính chi phí bảo trì theo M+N thay vì M×N khi thuyết phục đội dùng MCP.

## Bài 4 — MCP Architecture Tutorial (2 phút)

3 thành phần, ví như nhà hàng: Host = nhà hàng (quản lý toàn bộ); Client = bồi bàn (mang order xuống bếp, mang kết quả về); Server = bếp (làm việc thật).

- **Host** là ứng dụng AI (Claude Desktop, chatbot tự xây) — sở hữu tương tác người dùng, nói chuyện với LLM, quyết định nối tool nào.
- **Client** nằm trong host, một nhiệm vụ: duy trì một kết nối chuyên dụng tới một MCP server. Một client — một server, luôn luôn. Host cần GitHub + Postgres thì tạo 2 client. Host không bao giờ nói trực tiếp với server; client xử lý toàn bộ protocol ở giữa.
- **Server** là nơi capability sống: process riêng, expose tool (create issue, đọc file, chạy query); không biết/không quan tâm model nào ở đầu kia, chỉ nói MCP và làm việc của mình.

Luồng: user hỏi → host gửi LLM → LLM quyết cần tool → host đưa cho client đúng → client gửi server → server chạy → kết quả về theo đường cũ. Host điều phối, client giao tiếp, server thực thi — mỗi thành phần làm đúng một việc.

**Áp dụng:** khi debug agent, xác định lỗi ở tầng nào (host: điều phối/chọn tool; client: kết nối/protocol; server: thực thi tool) thay vì đổ lỗi chung chung; một client = một server, mỗi hệ thống nội bộ cần client riêng.

## Bài 5 — Claude Desktop Connectors Demo (3 phút)

Nối trực tiếp trên Claude Desktop (host). Nút + → Connectors → Manage connectors: các connector đã nối (GitHub, Google Drive); Browse all connectors = marketplace: Gmail, Calendar, Canva, Notion... Mỗi card là một MCP server do bên thứ ba xây, Anthropic review (Slack, Notion, Figma, Google Drive, PDF tools) — bấm một lần để nối. Đây là hệ sinh thái M+N trong thực tế.

Demo nối Filesystem server: xem trước các tool có sẵn (quản lý file, xử lý dữ liệu, tự động hóa việc lặp lại), bấm Install, cấp quyền cho một thư mục cụ thể (cô lập phạm vi cho demo), bật server, mở chat mới, hỏi dạng list file → server file system trả thông tin chính xác nhất. Lưu ý file `claude_desktop_config.json` (Settings → Developer → Edit config): cách khác để nối MCP server thủ công bằng JSON, thường dùng cho server tự xây/tự host không có trong marketplace. Với nội dung khóa học, UI là đủ; sau này sẽ sửa file JSON này để nối server tự xây.

**Áp dụng:** dùng Claude Desktop + connectors marketplace để thử nghiệm MCP không cần code — kiểm chứng ý tưởng agent trước khi xây server riêng; cấp quyền thư mục hẹp nhất có thể cho Filesystem server; dùng `claude_desktop_config.json` để nối server nội bộ tự xây.

## Bài 6 — RPC, MCP, and JSON-RPC Primer (8 phút)

RPC là khái niệm từ thập niên 1980 (gRPC là một dạng), cho phép gọi hàm trên máy khác như gọi hàm cục bộ. JSON-RPC 2.0 (2010): định dạng message — JSON là cách mã hóa (encoding), transport-agnostic (không phụ thuộc kênh truyền). MCP xây trên JSON-RPC 2.0.

3 loại message: **Request** (có ID + method, chờ response), **Response** (cùng ID, chứa result HOẶC error, không bao giờ cả hai), **Notification** (có method, không ID, fire-and-forget, không chờ trả lời).

2 transport: **STDIO** (client khởi chạy server như subprocess, STDIN/STDOUT, mỗi message một dòng, độ trễ micro-giây) và **Streamable HTTP** (server là process độc lập, POST tới một endpoint, SSE stream cho nhiều message/tiến trình, GET bền vững cho message do server khởi xướng). JSON giống hệt nhau ở cả hai transport — transport chỉ là phong bì.

Vòng đời: (1) **Initialization** — bắt tay 3 message: initialize request → server trả capabilities → initialized notification; xong bắt tay mới làm gì khác. (2) **Operation** — tools/list (khám phá), tools/call (thực thi), notification cả hai chiều (tools/list_changed, progress, cancel). (3) **Shutdown** — không có message shutdown: STDIO thì đóng STDIN, chờ/terminate; HTTP thì đóng kết nối.

Capabilities = hợp đồng: server khai báo tools/resources/prompts; client khai báo sampling (server nhờ LLM của client sinh text), elicitation (nhờ client thu thập input người dùng), completions (gợi ý giá trị argument). Không được dùng tính năng mà phía kia không khai báo.

Tóm lại: RPC = khái niệm, JSON-RPC = định dạng, MCP = protocol (method nào, thứ tự nào, cấu trúc nào). FastMCP lo phần serialize.

**Áp dụng:** debug lỗi MCP bằng cách kiểm tra bắt tay initialize đã xong chưa, message có đúng loại và ID có khớp không; chọn transport theo triển khai (STDIO cho local, Streamable HTTP cho server triển khai/cloud/nhiều client); khai báo capabilities đầy đủ ngay từ đầu — tính năng không khai báo thì client không dùng được.

## Bài 7 — STDIO vs Streamable HTTP (5 phút)

Một server, một client; mọi thứ protocol làm được: tools, resources, prompts, structured return types, error handling, images, progress, notifications. Chạy với 2 transport; logic server giống hệt, chỉ khác cách kết nối/khởi động.

MCP định nghĩa 3 transport: STDIO (subprocess cục bộ), SSE (HTTP + server-sent events, kết nối bền vững, server push event), Streamable HTTP (HTTP với streaming tùy chọn, transport khuyên dùng cho production hiện tại). Khóa học chỉ demo STDIO + Streamable HTTP, cố tình bỏ SSE: SSE đã bị Streamable HTTP thay thế (stateful/stateless, resumability, định dạng trả về JSON hoặc SSE, scale tốt hơn qua nhiều node); SDK vẫn còn SSE để tương thích ngược; V2 SDK đang phát triển, bản spec tới sẽ thay đổi mạnh tầng transport.

- **STDIO:** client spawn server làm subprocess, pipe STDIN/STDOUT, không mạng, không xung đột port; `stdio_client` nhận config object (binary, args) trả về 2 stream; `ClientSession` bọc stream; sau initialize mọi thứ giống hệt; không host, không port.
- **Streamable HTTP:** server chạy như process bền vững, client nối qua HTTP; khuyên dùng cho API đã triển khai/cloud/nhiều client; `json_response=True` để FastMCP trả JSON thuần thay vì stream SSE; SDK khuyên `streamable_http=True` cho production; mount path mặc định `/mcp`, port mặc định 8000; chạy server trước rồi mới chạy client; truyền URL thay cho config subprocess; sau initialize API giống hệt: `session.call_tool`, `session.list_tools`, mọi thứ như nhau.

Client chỉ 6 phần, giống nhau ở cả hai bản transport — transport là setup, không phải mối quan tâm của API; `ClientSession` không biết/không quan tâm transport nào đã nối nó — có read/write stream + `session.initialize` xong thì code giống nhau.

**Áp dụng:** viết client một lần, chạy được cả hai transport — chỉ đổi 2 dòng setup, đừng viết 2 client riêng; local/dev dùng STDIO (không port, không mạng), production/cloud dùng Streamable HTTP (port 8000, `/mcp`); đừng xây mới trên SSE — dùng Streamable HTTP.

## Bài 8 — MCP Simple Tools (5 phút) — ⚠️ transcript lỗi phía Udemy

Panel transcript hiển thị toàn bộ nội dung bài 7; tìm "FastMCP" trong khóa học chỉ trả đúng 1 dòng phụ đề cho bài 8, trùng y hệt dòng 3:00 của bài 7 ("tells FastMCP to respond with plain JSON"). Tóm tắt dưới đây dựa trên mô tả chính thức của bài học + dòng phụ đề duy nhất tìm được, KHÔNG phải transcript đầy đủ.

Học cách xây MCP server đơn giản với FastMCP và nối client. Giới thiệu cơ bản về tạo tool với FastMCP, định nghĩa các tool đơn giản như `add` và `greet`, nối qua client bằng STDIO; cũng thấy cùng server đó chạy qua Streamable HTTP với thay đổi tối thiểu.

**Áp dụng:** bắt đầu server MCP đầu tiên bằng FastMCP với 1–2 tool đơn giản (add, greet) để nắm pattern trước khi làm tool phức tạp; viết server sao cho đổi transport chỉ cần comment/uncomment, đừng hard-code transport vào logic tool.

## Bài 9 — MCP Resources Explained: Static URIs vs URI Templates (13 phút)

Resources khác tools: tool = hàm có argument, trả kết quả đã tính; resource = dữ liệu expose tại một URI, lấy bằng địa chỉ như URL. 2 loại: tĩnh (URI cố định, dữ liệu như nhau) và động (URI template có placeholder).

Server: chỉ import FastMCP; một dòng tạo instance server ("recipe helper resources" — tên client thấy); mọi resource đăng ký thuộc instance này. Dữ liệu: dict lookup trong bộ nhớ.

- **Resource 1 — cooking conversions (tĩnh):** `@mcp.resource` đăng ký như `@mcp.tool`; URI cố định; không tham số; docstring → description; FastMCP suy MIME text/plain từ kiểu trả về string.
- **Resource 2 — get_ingredients (động):** placeholder `{dish}` trong URI template; FastMCP khớp "recipe/pancakes", trích dish → argument Python; hàm tra cứu ingredients.

Chạy server 2 transport: comment/uncomment để đổi; resource call giống hệt. STDIO: client spawn server subprocess, stdio, không mạng/port, chỉ chạy client. Streamable HTTP: FastMCP chạy web server port 8000, chạy server ở terminal riêng, client ở terminal khác.

Client: AsyncIO; os/sys tìm đúng Python; `AnyUrl` (pydantic) — `read_resource` yêu cầu URL đã validate, bọc URI bằng `AnyUrl`; import cả hai transport client (`stdio_client`, `streamable_http_client`), chỉ một cái active; `ClientSession` quản lý session; types → `TextResourceContents`. Tìm đúng Python: đường dẫn tuyệt đối tới Python của `.venv` (sai interpreter → server không tìm thấy MCP, lỗi lúc khởi động; xử lý cả Windows/Unix). `stdio_server_params`: object mô tả cách launch subprocess (Python nào, file nào) — chỉ dùng cho STDIO, không có vai trò với HTTP. Kết nối: chỉ 2 dòng đổi giữa 2 transport (comment/uncomment); `session.initialize()` bắt tay; resource call giống hệt.

Chạy client, ghi lại các lần gọi:

1. `list_resources` — in raw response; chỉ kitchen conversions xuất hiện; `recipe/{dish}` vắng mặt CÓ CHỦ Ý (template); MCP coi resource tĩnh và template động là 2 khái niệm khác, listing khác nhau; `list_resources` chỉ trả URI cố định; gọi `list_resource_templates` riêng cho động. MIME text/plain suy từ kiểu trả về string; description từ docstring. In URI thành list sạch: lặp `resources.resources`, lấy field `uri` — cách khám phá resource có sẵn.
2. `read_resource` tĩnh kitchen conversions — truyền đúng URI bọc trong `AnyUrl`; in raw result: response có contents list; mỗi item là `TextResourceContents`; uri echo lại địa chỉ yêu cầu; text chứa kết quả hàm trả về. Đọc text ra khỏi content block: lặp contents (ở đây 1 block), lấy `text[0]`.
3. `list_resource_templates` — động hiện ở đây; field `uriTemplate` "recipe/{dish}" — placeholder là hợp đồng; server lo matching/trích xuất; client chỉ cần biết hình dạng. Trích/in template URI: lặp `templates.resource_templates`, lấy `uriTemplate` — chuỗi pattern, không phải URI đã resolve.
4. `read_resource` động — truyền URI ĐÃ RESOLVE (không phải template); client thay tham số; FastMCP khớp recipe/pancakes với template, trích dish=pancakes, gọi `get_ingredients`; URI echo lại URI cụ thể; cấu trúc giống hệt tĩnh. Đọc text: 1 URI, 1 content block.

Entry point: `asyncio.run` tạo event loop, chạy async main (bắt buộc vì MCP là async); khối `__main__` đảm bảo main chỉ chạy khi file được thực thi trực tiếp.

Kết: server đăng ký 2 resource (1 tĩnh URI cố định, 1 động URI template); client dùng 2 lệnh discovery riêng (`list_resources` cho tĩnh, `list_resource_templates` cho động), rồi đọc cả hai cùng cách bằng `read_resource`. Resource primitive: ở một địa chỉ, lấy bằng URI, trả về dạng content. Đổi transport: comment/uncomment 1 dòng ở server; ở client comment `stdio_client`, đổi sang `streamable_http_client`; chạy server trước, chờ 1 giây, mở terminal mới, chạy client.

**Áp dụng:** dữ liệu tra cứu (bảng chuyển đổi, danh mục, file config) expose dạng resource tĩnh; dữ liệu theo khóa (công thức theo món, hồ sơ theo ID) dùng URI template động — đừng viết tool chỉ để đọc dữ liệu; luôn gọi cả `list_resources` và `list_resource_templates` khi khám phá server — chỉ gọi một cái sẽ bỏ sót nửa còn lại; `read_resource` luôn truyền URI đã resolve + bọc `AnyUrl`.

## Bài 10 — MCP Prompts: Single Messages vs Multi-Turn Conversation (10 phút)

Prompts khác tools: tool thực thi logic trả kết quả; prompt trả về message hoặc chuỗi message làm context hội thoại, thường đưa cho LLM. Server không quyết model làm gì với message, chỉ cung cấp chúng.

Server: FastMCP biến hàm Python thường thành MCP prompt. Base cung cấp `UserMessage` và `AssistantMessage` để xây chuỗi multi-turn — khối xây dựng để seed hội thoại. Một dòng tạo server; string là tên server.

- **Prompt 1 — cooking_instructions:** build string từ dish + skill_level, instruction sẵn sàng đưa cho model; skill_level mặc định beginner (tùy chọn khi gọi). Khi hàm prompt trả về plain string, FastMCP bọc nó trong một user message (role=user).
- **Prompt 2 — troubleshoot_dish:** trả về list message object trực tiếp, không bọc; cả dish và problem đều bắt buộc (không default). `UserMessage`/`AssistantMessage` từ base map sang role=user / role=assistant ở wire format MCP — seed hội thoại. Complaint của user trước, rồi assistant acknowledgement, rồi model tiếp tục. Message đến theo đúng thứ tự trả về. Mục tiêu: cho thấy pattern conversation-list so với input string chuẩn.

Transport: comment/uncomment để đổi (STDIO: FastMCP đọc STDIN/ghi STDOUT, client spawn server subprocess, chỉ chạy client; Streamable HTTP: FastMCP chạy uvicorn web server port 8000, server chạy độc lập, chạy server ở terminal riêng, client ở terminal khác). Client: AsyncIO; JSON format output `list_prompts`; OS/sys path + OS detection; import cả hai transport client, chỉ một active; Types cho kiểm tra `isinstance TextContent`; `ClientSession` và STDIO server parameters dùng chung cho cả transport. Tìm đúng Python: đi ngược thư mục tới project root, build đường dẫn tuyệt đối tới venv Python. `stdio_server_params`: object mô tả launch server (executable, file arg) — chỉ cho STDIO; HTTP không liên quan (server đã chạy, client nối bằng URL). Toggle kết nối: chỉ 2 dòng đổi; mọi thứ bên dưới (client session, initialize, prompt call) giống hệt.

Chạy client: `list_prompts` in raw schema — prompt không có input/output schema, chúng có arguments: list phẳng gồm name, description, required. FastMCP suy required từ việc param có default hay không. Description null vì cả hai prompt không dùng Field trên parameter.

- **Gọi 1 — cooking_instructions:** server: hàm trả plain string; FastMCP bọc trong một `PromptMessage` (role=user, content=text). Client: `prompt.messages` là list 1 item; lặp, kiểm tra isinstance, append role+text, in ra. Trả string từ hàm prompt là cách đơn giản nhất — FastMCP tự bọc user-message, đúng 1 message trả về.
- **Gọi 2 — troubleshoot_dish:** server: hàm trả list base.Message (2 item: user + assistant); FastMCP truyền nguyên như vậy, theo thứ tự, không bọc. Client: `prompt.messages` có 2 item; cùng vòng lặp; role=user trước, rồi role=assistant. Trả list[base.Message] cho toàn quyền kiểm soát hình dạng hội thoại — seed bao nhiêu turn tùy ý.

`asyncio.run` tạo event loop; main guard đảm bảo main chỉ chạy khi file thực thi trực tiếp. Kết: server đăng ký 2 prompt, mỗi cái dạy một hình dạng trả về (plain string → single user message; list of message objects → full multi-turn conversation). Client launches server qua stdio, bắt tay, request từng prompt. Mọi kết quả prompt đều có message list gồm `PromptMessage`, mỗi cái có role và content. Khối `async with` lo dọn dẹp process/session. Prompts = cách server đóng gói context hội thoại: server định nghĩa cấu trúc, client quyết làm gì với nó. Đổi transport: comment dòng stdio, uncomment streamable_http trong `mcp.run`; ở client comment dòng stdio client, uncomment streamable_http client. Launch server trước (xác nhận streamable_http server đang chạy), rồi chạy client.

**Áp dụng:** dùng prompt để đóng gói sẵn instruction/template hội thoại trên server (ví dụ: hướng dẫn nấu ăn theo trình độ, kịch bản xử lý sự cố) thay vì hard-code prompt ở client — đổi nội dung không cần sửa client; cần 1 message thì trả string, cần seed nhiều turn thì trả list[Message] theo đúng thứ tự; đọc arguments từ `list_prompts` để biết param nào bắt buộc (không default) trước khi gọi.

## Bài 11 — MCP Structured Returns (15 phút)

Câu hỏi: FastMCP làm gì với annotation kiểu trả về, và khi nào kết quả chứa dữ liệu có cấu trúc dùng được? Server: 6 tool demo kiểu trả về:

1. **get_nutrition — BaseModel** (ReturnInfo pydantic model; FastMCP introspect field annotation → output schema đầy đủ với field có tên + kiểu; rõ ràng nhất).
2. **get_cooking_time — TypedDict** (runtime là dict thuần; FastMCP đọc annotation cấp class → output schema giống hệt; nhẹ hơn).
3. **get_macro_ratios — dict[str, float]** (key carbs/protein/fat chỉ biết lúc gọi; schema dùng additionalProperties kiểu number, không phải field có tên).
4. **get_dish_rating — plain class có annotation** (FastMCP gọi `get_type_hints`, sinh output schema đầy đủ như BaseModel/TypedDict; NHƯNG content là địa chỉ bộ nhớ — pydantic-core không serialize được instance plain class, fallback sang string).
5. **get_substitute — dataclass** (decorator tự sinh `__init__`; FastMCP dùng annotation cho schema; pydantic-core serialize natively).
6. **get_recipe_note — plain class KHÔNG annotation** (không có annotation cấp class; FastMCP không inspect `__init__`; không có output schema).

Transport: comment/uncomment để đổi. Client: asyncio + JSON; OS/sys resolve venv Python; `ClientSession`; `stdio_server_params`; types; 2 transport client. Setup: đường dẫn tuyệt đối tới venv Python; sai interpreter → server không tìm thấy MCP. `stdio_server_params` chỉ cho STDIO. Kết nối: 2 dòng đổi giữa transport; `session.initialize` bắt tay. `list_tools`: outputSchema có mặt = FastMCP sinh schema từ kiểu trả về; `structuredContent` sẽ được điền lúc gọi; null = không schema, `structuredContent` none. 5 tool có schema, 1 không (`get_recipe_note`).

Gọi từng tool:

- **get_nutrition** — result có content (list, thường text content chứa chuỗi JSON) + `structuredContent` (dict khi có schema, None nếu không); content = chuỗi JSON (parse mới dùng được), `structuredContent` = dict Python sẵn (đọc theo key, không parse); cả hai mang cùng dữ liệu; `structuredContent` là lớp đúng để dùng.
- **get_cooking_time** — hành vi wire giống hệt BaseModel; TypedDict runtime là dict thuần.
- **get_macro_ratios** — key không có trong schema, chỉ xuất hiện lúc gọi; additionalProperties mô tả shape contract; `structuredContent` mang giá trị thật từ dữ liệu thật.
- **get_dish_rating (tool 4)** — `structuredContent` điền đầy đủ, NHƯNG content là địa chỉ bộ nhớ (pydantic-core không serialize plain class → fallback string); schema hợp lệ + `structuredContent` hợp lệ + content vô dụng; khi trả plain class có annotation, luôn đọc từ `structuredContent`.
- **get_substitute (tool 5, dataclass)** — cả hai lớp đều điền; dataclass cho FastMCP annotation làm schema VÀ làm class serialize natively; dish_rating vs ingredient_substitute có annotation giống hệt — chỉ khác một decorator `@dataclass`, một decorator sửa cả hai.
- **get_recipe_note (tool 6)** — `structuredContent` None, không annotation, không schema; content là địa chỉ bộ nhớ (cùng fallback pydantic); không có `structuredContent` để fallback; outputSchema null trong `list_tools` là tín hiệu sớm.

Kết — 2 câu hỏi: (1) `structuredContent` có được điền không? FastMCP sinh output schema từ annotation cấp class (BaseModel, TypedDict, plain class có annotation, dataclass luôn đủ điều kiện; class chỉ có annotation trong param `__init__` thì không → outputSchema null, `structuredContent` None ở mọi lần gọi; thấy được trước mọi lần gọi từ `list_tools`). (2) content có phải JSON dùng được không? Pydantic-core serialize natively BaseModel, TypedDict, dict, dataclass sang JSON; instance plain class, dù có annotation cấp class, fallback sang string (địa chỉ bộ nhớ). Annotation quyết định schema; không sửa được serialization. Dataclass sửa cả hai.

**Áp dụng:** tool trả dữ liệu có cấu trúc cho agent thì dùng Pydantic BaseModel hoặc dataclass — vừa có schema vừa có content JSON dùng được, tránh plain class; client luôn ưu tiên đọc `structuredContent` trước, chỉ parse content khi `structuredContent` là None; kiểm tra outputSchema trong `list_tools` trước khi gọi — null là cảnh báo sớm tool sẽ không trả structured data.

## Bài 12 — MCP CallToolResult (15 phút)

Mọi response của tool đều đi trong envelope `CallToolResult`. Các phần trước trả giá trị Python thuần, FastMCP tự bọc. Phần này: server trả `CallToolResult` trực tiếp — kiểm soát tường minh content list, error flag, embedded resource, image, metadata.

Server: `CallToolResult` = envelope trả về cấp protocol. Loại content item: `TextContent`, `ImageContent`, `EmbeddedResource`. FastMCP `Image` = tiện ích phía server, convert thành `ImageContent` trên wire. `Annotated` gắn Pydantic model vào kiểu trả về `CallToolResult` để FastMCP validate structured content theo model đó.

Các tool:

1. **check_pantry** — kiểm tra tồn kho; `isError=true` báo lỗi cấp tool mà không raise Python exception; content list vẫn mang message; `isError` bỏ qua → mặc định false, chỉ đường lỗi mới set tường minh.
2. **get_recipe_card** — trả toàn bộ text công thức dưới dạng EmbeddedResource đính kèm (URI, MIME type, data trực tiếp trong `CallToolResult`); dùng khi tool trả cả tài liệu (text công thức, file config, báo cáo) thay vì reference để fetch riêng.
3. **generate serving chart** — trả ảnh PNG bọc thủ công trong `ImageContent`; ảnh đi dưới dạng chuỗi base64 trong `ImageContent`; bọc trong `CallToolResult` trực tiếp = cách cấp thấp, tự kiểm soát encoding.
4. **create_recipe_label** — vẽ PNG 200x80, trả kiểu `Image` của FastMCP; tiện ích phía server; FastMCP lo base64 + suy MIME → `ImageContent` trên wire; khác tool 3 chỉ ở phía server; `Image` = ít code hơn.
5. **get_dish_info** — trả description trong content + metadata app trong `_meta` (category, difficulty, source); app có thể lọc món trong UI, cache theo category, log source — những thứ model không cần; `_meta` chỉ cho client, không bao giờ đưa cho model; dùng cho UI hint, caching key, audit trail.
6. **clear_added_dishes** — xóa state; content list rỗng = cách đúng để acknowledge thành công mà không có data; `isError` vẫn false; tương đương MCP của việc trả None.
7. **get_validated_macros** — `Annotated[CallToolResult, MacroSummary]`; trả text đọc được trong content, data máy đọc được trong `structuredContent`, thông tin audit trong `_meta`; kết hợp kiểm soát `CallToolResult` tường minh với type schema; FastMCP đọc Pydantic model → output schema đầy đủ; tool duy nhất trong phần này có schema.

Transport: comment/uncomment để đổi. Client: async + JSON; OS/sys resolve venv path; `ClientSession`, `stdio_server_params`, types (`TextContent`, `ImageContent`, `EmbeddedResource` để kiểm tra isinstance); 2 transport client. Setup: đường dẫn tuyệt đối tới venv Python; `stdio_server_params` mô tả launch subprocess (chỉ STDIO). Chỉ 2 dòng đổi giữa transport; `ClientSession`/`session.initialize` giống hệt. `list_tools`: các tool này có outputSchema null — khi tool trả `CallToolResult` trực tiếp, FastMCP không suy được typed output shape; content list có thể chứa bất kỳ mix nào; chỉ `get_validated_macros` có output schema (`Annotated[MacroSummary]` cho Pydantic model). Trả `CallToolResult` trực tiếp → kiểm soát thủ công, không sinh schema tự động (không như kiểu trả về có tên ở phần trước).

Các lần gọi:

1. **check_pantry isError=true** — `session.call_tool` gửi name+args; server trả envelope `CallToolResult` (content list, isError boolean, meta, structuredContent); pattern lỗi MCP chuẩn — trả bình thường với isError=true thay vì raise exception; client kiểm tra `result.isError` trước khi đọc content. `structuredContent`=None (không có `CallToolResult` nào ở đây set nó tường minh).
2. **check_pantry isError=false** — trường hợp thành công; cùng code client xử lý cả hai; kiểm tra flag trước, rồi đọc content.
3. **get_recipe_card embedded resource** — raw result lồng nhau: content → EmbeddedResource → resource → TextResourceContents; client unwrap 2 lần kiểm tra isinstance để tới text; URI là `AnyUrl` (render dạng URL); text công thức nằm trong `resource.text`; URI chỉ là metadata; `structuredContent`=None; embedded resource mang data inline trong content, không có lớp structured riêng.
4. **generate serving chart (ảnh qua CallToolResult)** — client phát hiện `ImageContent` bằng isinstance; cùng kiểm tra bất kể server sản xuất ra sao.
5. **create_recipe label** — code client giống hệt lần gọi 4; server trả kiểu `Image` (PNG), FastMCP convert thành `ImageContent`.
6. **get_dish_info** — chú ý `_meta` ở tầng client; client có thể dùng `result.meta` để điều khiển hành vi app (thông tin model không thấy); raw result meta xuất hiện ở đầu; SDK đưa `_meta` vào `result.meta` ở biên client; `result.meta` = thứ chỉ application thấy, không bao giờ forward cho model; `structuredContent`=None; `_meta` và `structuredContent` là field độc lập.
7. **clear_added_dishes** — `CallToolResult` rỗng; content list rỗng, isError=false; pattern acknowledgement.
8. **get_validated_macros** — raw result cho thấy cả 3 field điền cùng lúc: meta, content, structuredContent; content mang summary đọc được; `structuredContent` mang giá trị typed; 2 biểu diễn của cùng dữ liệu cho consumer khác nhau; `result.meta` hoạt động ở đây; tool duy nhất có output schema trong `list_tools`; `Annotated[CallToolResult, MacroSummary]` bật schema; FastMCP validate structured content theo MacroSummary ở server trước khi gửi.

Kết: `CallToolResult` là envelope; trả trực tiếp cho kiểm soát tường minh mọi field của nó. Đổi transport: comment `mcp.run` với stdio, uncomment streamable_http (server); client: tắt `stdio_client`, bật `streamable_http_client`; chạy streamable_http server trước, rồi gọi qua client; cả 8 lần gọi thành công.

**Áp dụng:** lỗi nghiệp vụ (hết hàng, không tìm thấy món) trả isError=true + message trong content, đừng raise exception làm vỡ phiên — client kiểm tra isError trước khi đọc content; trả tài liệu/ảnh thì dùng EmbeddedResource (tài liệu) hoặc Image/ImageContent (ảnh, base64) thay vì nhét text dài vào content; metadata chỉ cho app (category, độ khó, nguồn, cache key) để trong `_meta`, không lẫn vào content đưa cho model; cần vừa kiểm soát envelope vừa có schema thì dùng `Annotated[CallToolResult, Model]`.

## Bài 13 — MCP Async Context: Progress, Logging, and Resource Change Notifications (15 phút)

Server đăng ký tool, client gọi; phần này thêm 2 khả năng: tool có thể push log message + progress update cho client trong lúc chạy; tool có thể thay đổi state server và thông báo cho client rằng resource list đã đổi. Cả hai transport, đổi bằng cách comment một dòng.

Server: FastMCP đăng ký tool/resource. **Context** = type annotation cho object context được dependency-inject; FastMCP phát hiện theo type, truyền tự động lúc gọi, caller không bao giờ cung cấp. `ServerSession` tham số hóa context (type checker thấy được method session như `context.session.sendResourceListChanged`). Một dòng tạo server. Recipes = mutable state cấp module. Dynamic resource `get_ingredients` (đã thấy ở video resource template): dish là path parameter của URI template; FastMCP trích/truyền cho hàm; resolve theo dict recipes live lúc gọi.

- **Tool 1 — generate_shopping_list:** context notification; dedup + sort ingredient qua các món yêu cầu; list rỗng → `ctx.error` log + return sớm; mỗi món: báo progress, tra ingredient, log debug khi thành công / warning + bỏ qua nếu không tìm thấy. CTX được FastMCP inject, không bao giờ truyền bởi caller; cung cấp 5 cơ chế push, đều awaitable: `ctx.error` (logging notification level=error; KHÔNG raise/dừng thực thi — notification, không phải Python exception), `ctx.info` (trạng thái chung), `ctx.debug` (trace chi tiết), `ctx.warning` (không fatal; món không biết → warning, vòng lặp tiếp tục), `ctx.report_progress(progress, total, message)` → progress notification. Không cái nào xuất hiện trong `result.content` — message protocol riêng trước khi tool result trả về.
- **Tool 2 — add_dish:** resource mutation + notification; ghi entry mới vào dict recipes dùng chung, rồi thông báo cho client resource đã đổi. `ctx.session` cho truy cập trực tiếp tới server session bên dưới (`sendResourceListChanged`).

Chạy server: comment/uncomment để đổi; STDIO chỉ chạy client; Streamable HTTP chạy server ở terminal riêng, client ở terminal khác.

Client: AsyncIO; JSON pretty-print tool list; OS/sys resolve venv path; `AnyUrl` cho `read_resource`; `ClientSession`; types cho kiểm tra isinstance `TextContent`/`TextResourceContents`; import cả hai transport client, chỉ một active. `_python` đi ngược 2 thư mục tới demo root, build đường dẫn tuyệt đối tới venv Python. `stdio_server_params` mô tả launch subprocess (chỉ STDIO).

**Callback function:** 2 hook client đăng ký để nhận push notification từ server — MỚI trong phần này. `_logging_callback` đăng ký một lần trên `ClientSession` lúc khởi tạo — kích hoạt mỗi khi server gọi ctx.info/debug/warning/error; `params.level` cho biết level nào, `params.data` mang message. `_progress_callback` đăng ký theo từng lần gọi trên `call_tool` — kích hoạt mỗi khi server gọi `ctx.report_progress`; 3 arg khớp chính xác (progress, total, message).

Chạy: kết nối — một dòng đổi giữa transport (comment một, uncomment dòng còn lại); `ClientSession`, initialize, tool calls giống hệt. `stdio_client` spawn subprocess, trả read/write stream; Streamable HTTP nối bằng URL. `ClientSession` bọc stream, lo protocol. `_logging_callback` đăng ký lúc khởi tạo session (không phải theo từng lần gọi) → nhận log notification từ bất kỳ tool nào. `session.initialize` bắt tay.

- **Gọi đầu `list_tools`:** ctx vắng mặt trong cả hai input schema — cả hai tool đăng ký context làm argument; FastMCP phát hiện theo type, inject tự động, strip khỏi public schema; caller không bao giờ thấy nó. `list[str]` → JSON schema array of string. Cả hai tool đều có output schema với kiểu kết quả string (trả plain string; FastMCP bọc + sinh schema tự động).
- **Gọi 1 — generateShoppingList list rỗng + ctx.error:** `ctx.error` tới qua `_logging_callback` trước raw result; notification kích hoạt khi server chạy `ctx.error` trước khi return. isError=false dù đã gọi `ctx.error` — `ctx.error` là log level, không phải tín hiệu lỗi; tool return bình thường. `_progress_callback` đã đăng ký nhưng không bao giờ kích hoạt (server return trước vòng lặp progress; không có dòng reportProgress). Structured content "result: no dish provided" — FastMCP bọc plain string return.
- **Gọi 2 — generateShoppingList món biết + món không biết với ctx.warning:** mọi notification tới/in trước raw result; tool result chỉ sau khi hàm return; thứ tự phản ánh đúng thứ tự thực thi của server; ctx.info, ctx.reportProgress, ctx.debug xen kẽ đúng như server phát ra; 2 callback (`_logging_callback` + `_progress_callback`) chạy cùng nhau theo thứ tự đó. `ctx.warning` không fatal → bỏ qua, vòng lặp tiếp tục; list cuối chỉ ingredient của món biết, dedup + sort.
- **Gọi 3 — add_dish resourceMutation + sendResourceListChanged:** không có dòng ctx.info/debug/warning (add_dish không gọi cái nào); notification duy nhất là `sendResourceListChanged` — loại notification khác, KHÔNG đi qua `_logging_callback`. "Notification: added risotto" trong output là giá trị trả về của tool đọc từ `result.content`, không phải MCP notification thật (nhãn chỉ là cách client print đặt tên). Công thức risotto trước đó không tồn tại; sau khi `add_dish` ghi vào dict, `session.read_resource` thành công ngay — cùng hàm `getIngredients` giờ tìm thấy risotto. Hàm async main.

Kết: 2 cơ chế để server giao tiếp với client trong lúc tool chạy — log + progress notification (ctx.info/debug/warning/error + report_progress, đều là push message cấp protocol, tới trước tool result theo thứ tự thực thi). Client nhận qua 2 callback: `_logging_callback` (đăng ký trên `ClientSession`, kích hoạt cho mọi log level của bất kỳ tool nào) và `_progress_callback` (đăng ký trên `call_tool`, chỉ kích hoạt cho `ctx.reportProgress` theo từng lần gọi). Không cái nào chạm tới `result.content` — tách biệt với giá trị trả về của tool. `ctx.error` là log level, không phải lỗi — không đặt isError=true. Resource list notification: `ctx.session.sendResourceListChanged` là loại notification riêng; báo client tập resource có sẵn đã đổi; không đi qua logging callback. Sau khi tool thay đổi state server, bất kỳ resource nào dựa trên state đó đều resolve được ngay; client có thể gọi `session.read_resource` ngay lập tức. Đổi transport sang HTTP: comment/uncomment dòng (server), lưu, chạy server; client: tắt STDIO, bật Streamable HTTP; lưu; mở terminal khác, chạy client; output trông như mong đợi.

**Áp dụng:** tool chạy lâu (tổng hợp, xử lý nhiều món) thì dùng `ctx.report_progress` + `ctx.info` để client hiện tiến độ/log theo thời gian thực thay vì im lặng chờ kết quả; lỗi không fatal (món không tồn tại, thiếu dữ liệu) dùng `ctx.warning` + bỏ qua, đừng raise exception làm chết cả batch; `ctx.error` chỉ để log — đừng nhầm với isError, muốn báo lỗi cho client thì set isError=true trong `CallToolResult`; khi tool thay đổi dữ liệu mà resource expose (thêm món, cập nhật danh mục), gọi `ctx.session.sendResourceListChanged` để client refresh danh sách resource; đăng ký `_logging_callback` một lần trên session và `_progress_callback` theo từng lần gọi tool cần theo dõi tiến độ.

## Bài 14 — Closing (2 phút)

Tổng kết: đã cover cả 3 MCP primitive (tools, resources, prompts), rồi đi sâu return types, envelope `CallToolResult`, async context để server nói lại với client giữa lúc thực thi. Đã nối toàn bộ server (19 tool, 2 resource, 2 prompt) vào MCP Inspector và Claude Desktop, điều khiển từ Python client qua cả STDIO và StreamableHTTP — toàn bộ MCP service ở tầng FastMCP.

Kênh Algo10AI: phần tiếp theo sẽ sâu hơn — Async Await, Starlette, Uvicorn (nếu cần), rồi các pattern quan trọng trong production: low-level server, lifespan management, sampling (server gọi LLM thay vì ngược lại), elicitation, completion, pagination, Starlette mounting, legacy SSE transfer — tất cả chạy bằng code thật, không slide.

**Áp dụng:** checklist hoàn thiện server MCP đầu tiên: đủ 3 primitive (tool/resource/prompt) chưa; test bằng MCP Inspector + Claude Desktop trước khi đưa cho agent dùng; lộ trình học tiếp theo theo giảng viên: low-level server, lifespan, sampling, elicitation, completion, pagination, Starlette mounting.

---

## Áp dụng vào công việc thực tế của Hoai

1. **Tách tool thành MCP server riêng** thay vì hard-code vào agent — áp cho Văn Phòng AI / các pipeline video: mỗi hệ thống nội bộ (khoá học, video, deal) là một MCP server, client nào (Muse, Claude Desktop, agent tự xây) cũng dùng được.
2. **Viết client một lần, chạy cả 2 transport** — local/dev dùng STDIO (không port, không mạng), production/cloud dùng Streamable HTTP (port 8000, `/mcp`); đừng xây mới trên SSE.
3. **Tool trả dữ liệu có cấu trúc** dùng Pydantic BaseModel hoặc dataclass — vừa có schema vừa có content JSON dùng được; tránh plain class (content fallback thành địa chỉ bộ nhớ). Client ưu tiên đọc `structuredContent` trước.
4. **Lỗi nghiệp vụ trả isError=true + message trong content**, đừng raise exception làm vỡ phiên; metadata chỉ cho app (category, độ khó, nguồn, cache key) để trong `_meta`, không lẫn vào content đưa cho model.
5. **Tool chạy lâu** dùng `ctx.report_progress` + `ctx.info` để hiện tiến độ/log theo thời gian thực; lỗi không fatal dùng `ctx.warning` + bỏ qua; khi tool đổi dữ liệu mà resource expose thì gọi `ctx.session.sendResourceListChanged`.
6. **Dữ liệu tra cứu** expose dạng resource (tĩnh cho bảng/danh mục, URI template động cho dữ liệu theo khóa) — đừng viết tool chỉ để đọc dữ liệu; khám phá server phải gọi cả `list_resources` và `list_resource_templates`.
7. **Prompt/template hội thoại** đóng gói trên server (trả string = 1 user message; trả list[Message] = seed multi-turn) thay vì hard-code ở client — đổi nội dung không cần sửa client.
8. **Debug theo tầng:** host (điều phối/chọn tool) → client (kết nối/protocol, kiểm tra bắt tay initialize + ID message) → server (thực thi tool).
9. **Checklist server MCP đầu tiên:** đủ 3 primitive (tool/resource/prompt); khai báo capabilities đầy đủ; test bằng MCP Inspector + Claude Desktop trước khi đưa cho agent dùng.
