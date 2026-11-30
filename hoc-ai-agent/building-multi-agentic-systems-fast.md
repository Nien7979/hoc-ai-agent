# Building Multi Agentic Systems Fast — Tóm tắt tiếng Việt

- Giảng viên: Michael Spurgeon Jr. — 19 bài, 43 phút, 6 phần. Cập nhật 08/2026. 140 học viên, 4,7/5 (theo trang khóa học).
- Nội dung: xây hệ thống AI đa tác tử hoàn chỉnh bằng Python, Groq và ChatGPT; bộ tạo bài blog với Orchestrator Agent quản lý quy trình và 3 tác tử con Idea, Outline, Writer; dùng Groq API với mô hình openai/gpt-oss-20b (miễn phí).
- Kết quả học được: xây hệ thống AI đa tác tử hoạt động được, dùng Groq API để gọi LLM miễn phí, thiết kế agent chuyên biệt, tích hợp ChatGPT để sinh code, quản lý prompt cho hiệu quả.
- Tình trạng học (đợt 114, 27/11/2026): đã học hết nội dung cả 19 bài qua transcript/slide/hướng dẫn bằng văn bản. Tiến độ Udemy ghi 5/19 vì video của khóa này không phát được trong trình duyệt (lỗi DRM/Widevine: "Không thể phát video được bảo vệ này. Hãy đảm bảo trình duyệt của bạn hỗ trợ phát nội dung được bảo vệ…") nên các bài video không tự đánh dấu hoàn thành; các bài dạng văn bản/slide đã tự đánh dấu hoàn thành khi đọc.

## Phần 1 — Giới thiệu

### Bài 1. Welcome to the Course (video, 1 phút)
- Chào mừng; khóa dạy cách nhanh nhất để tạo hệ thống đa tác tử (multi-agentic) hiện nay.
- Sẽ điểm qua vì sao hệ thống đa tác tử quan trọng và vì sao nên dùng thay cho tác tử đơn lẻ, rồi đi thẳng vào xây dựng bộ tạo bài blog đa tác tử (Multi-Agentic Blog Post Generator).
- Khóa này tập trung vào tốc độ; các khóa tiếp theo sẽ đi sâu khái niệm phức tạp hơn.

### Bài 2. Why a Multi-Agentic System? (Read Slides, 1 phút)
- Vì sao chuyển từ hệ đơn tác tử sang đa tác tử. Một tác tử đơn đảm đương được nhiệm vụ đơn giản, có phạm vi rõ; nhiệm vụ phức tạp gây 2 vấn đề:
  - (a) Trách nhiệm quá tải — một tác tử phải lập kế hoạch, suy luận, nghiên cứu, viết, rà soát, định dạng trong một lượt; càng nhiều vai trò càng khó.
  - (b) Prompt phình to và ngữ cảnh quá tải — prompt dài hơn, cửa sổ ngữ cảnh đầy, dễ lộn xộn và sai sót.
- Hệ đa tác tử chuyên môn hóa nhiệm vụ: Ideation Agent (nảy ý tưởng, brainstorm, khám phá không gian vấn đề), Structure Agent (tổ chức ý tưởng thành khung logic, mạch truyện), Review Agent (đánh giá phê bình về chất lượng, độ chính xác, tính nhất quán), Writing Agent (tập trung vào văn xuôi — nội dung rõ ràng, mạch lạc theo cấu trúc).
- Lợi ích: hướng dẫn tập trung (mỗi tác tử nhận prompt riêng cho vai trò, không nhiễu); hiệu quả tốt hơn (chuyên gia làm tốt hơn người đa năng trong nhiệm vụ hẹp); tách bạch trách nhiệm rõ ràng (một tác tử làm mọi việc thì khó kiểm soát, khó biết lỗi ở đâu); gỡ lỗi theo mô-đun (lỗi khoanh vùng ở một tác tử, kiểm tra/lặp lại từng tác tử độc lập, nhiều người làm song song trên các tác tử khác nhau); mở rộng tốt hơn (thêm tác tử = thêm năng lực, cải tiến một tác tử mà không làm lại toàn bộ pipeline, loại bỏ tác tử khi quy trình thay đổi).

### Bài 3. What's Next! (1 phút)
- Trước khi xây dựng cần chuẩn bị công cụ: VS Code, Python, extension Python trong VS Code.
- Nếu đã cài rồi thì bỏ qua Phần 2 và Phần 3 (phần tiên quyết, tùy chọn) và đi thẳng tới "Setting Up Your Project Environment".

## Phần 2 — Cài VS Code

### Bài 4. Download VS Code (video, 6 phút)
- Tìm "VS Code download", vào trang chính thức, bấm nút tải cho Windows, chạy file cài đặt: "I accept" → Next → thư mục mặc định → Next → tên thư mục → Next → tích "create desktop icon", "register code as an editor for supported files", "add to path" (cần khởi động lại shell) → Next → Install → tích "launch Visual Studio Code" → Finish.
- Video tiếp theo: cài extension Python trong VS Code.

### Bài 5. (Instructions) Downloading VS Code on Windows (1 phút)
- 9 bước bằng văn bản khớp với video bài 4 (tìm kiếm, tải từ trang chính thức, chạy installer, chấp nhận thỏa thuận, chọn vị trí, chọn tác vụ bổ sung gồm tạo icon desktop và thêm vào PATH, Install, Finish, mở VS Code, kiểm tra VS Code mở được).

### Bài 6. (Instructions) Downloading VS Code on Mac (1 phút)
- 6 bước cho Mac: tải từ trang chính thức, mở file .zip đã tải, kéo "Visual Studio Code.app" vào thư mục Applications, mở từ Applications/Launchpad, xử lý cảnh báo bảo mật macOS nếu có (bấm Open), kiểm tra VS Code mở được và sẵn sàng cho các bước tiếp theo.

## Phần 3 — Cài Python

### Bài 7. Download and Setup Python on Windows (video, 3 phút)
- Tìm "python download", vào trang chính thức, Download Python → Download Python Install Manager, chạy file, chọn "launch when ready" → Install Python.
- Terminal hiện các câu hỏi: câu 1 gõ N hoa, câu 2 gõ y thường, câu 3 gõ Y hoa (có một dấu gạch chéo thừa do giảng viên gõ nhầm), cuối "view online help" gõ N hoa.
- Kiểm tra bằng Command Prompt: gõ `python --version` (máy giảng viên hiện Python 3.14.7); vào VS Code → Extensions → tìm "Python" của Microsoft → Install (kèm theo Pylance, Python Debugger, Python Environments).
- Video tiếp theo: thiết lập môi trường dự án.

### Bài 8. (Instructions) for Windows (1 phút)
- 8 bước bằng văn bản khớp video bài 7 (tải Python Install Manager, chạy và cài đặt, kiểm tra bằng `python --version` trong Command Prompt, mở VS Code, cài extension Python của Microsoft, xác nhận extension hiển thị trong danh sách đã cài).

### Bài 9. (Instructions) for Mac (1 phút)
- 9 bước cho Mac: tải Python Install Manager, chạy và làm theo hướng dẫn, trả lời các câu hỏi trong terminal (N, y, Y, N), kiểm tra bằng `python3 --version` trong terminal, mở VS Code, cài extension Python của Microsoft.

## Phần 4 — Thiết lập môi trường dự án

### Bài 10. Create the Project Environment (video, 4 phút)
- Tạo thư mục dự án: File → Open Folder → Downloads → chuột phải vào khoảng trống → New → Folder → đặt tên "Blog Post Generator" → Select Folder.
- Tạo 3 thứ: (1) môi trường ảo: Terminal → New Terminal → chạy `python -m venv blog-postvenv` → Enter; nếu lỗi thì chạy lại lệnh lần nữa; nếu vẫn lỗi: xóa thư mục blog-postvenv (chuột phải → Delete → Remove to Recycle Bin), chuyển terminal sang Command Prompt (menu thả xuống) rồi chạy lại lệnh — sẽ chạy sạch; nếu không, hệ thống sẽ lỗi khi chạy sau này. Kích hoạt môi trường ảo bằng lệnh `blog-post-venv\scripts\activate`. (2) Tạo file requirements.txt: File → New File → requirements.txt. (3) Tạo file .env. Sau đó File → Save rồi bật File → Auto Save.
- Video tiếp theo: nhà cung cấp LLM API miễn phí (Groq) làm nền tảng cho các tác tử.

### Bài 11. (Instructions) for Creating Project Environment (1 phút)
- 8 bước bằng văn bản: mở VS Code, mở thư mục Downloads, tạo thư mục BlogPostGenerator, tạo môi trường ảo (Mac: `python3 -m venv blog-post-venv`; Windows: `python -m venv blog-post-venv`), kích hoạt (Mac: `source blog-post-venv/bin/activate`; Windows: `blog-post-venv\Scripts\activate`), tạo requirements.txt, tạo .env, bật Auto Save.
- Cấu trúc thư mục: BlogPostGenerator/ ├── blog-post-venv/ ├── requirements.txt └── .env.

### Bài 12. Creating Your Groq API Key and Setting Up the .env File (video, 3 phút)
- Tạo API key Groq miễn phí: vào groq.com (trong transcript ghi "grok.com" nhưng đúng là Groq, theo biến GROQ_API_KEY và mô hình openai/gpt-oss-20b trong mô tả khóa học), bấm Start building, đăng ký bằng email, bấm link trong email, vào console → API keys → create key, đặt tên hiển thị "blog-post-generator-key", chọn thời hạn "no expiration" → submit → copy key.
- Mở file .env, gõ `GROQ_API_KEY=` rồi dán key bằng Ctrl+V. Groq cho số lượng yêu cầu LLM miễn phí để xây hệ thống.

### Bài 13. (Instructions) for Creating Your Groq API Key and Setting Up the .env File (1 phút)
- 8 bước bằng văn bản khớp video bài 12 (đăng ký Groq, vào console, tạo key tên blog-post-generator-key, không hết hạn, copy key, mở .env, ghi `GROQ_API_KEY=<key>`, lưu file, kiểm tra: key đúng định dạng, .env đã lưu, không commit .env lên git).

## Phần 5 — Sinh code bằng ChatGPT

### Bài 14. Setting Up ChatGPT and Generating the Project Files (video, 4 phút)
- Đăng ký ChatGPT tại chatgpt.com bằng email; tải file đính kèm "blog post prompt PDF" của bài học.
- File prompt gồm: mục tiêu chính, kiến trúc dự án, thư mục/file trong VS Code, kiến trúc tác tử, yêu cầu code, yêu cầu đầu ra.
- Copy toàn bộ prompt → dán vào ChatGPT (chưa gửi) → bấm dấu + → web search (để ChatGPT tìm trên web code mới nhất) → bấm biểu tượng thinking → bật chế độ suy luận cao (high thinking mode) → kiểm tra đã bật cả web search và thinking → gửi (nút xanh/Enter) → chờ code được sinh ra.
- Video tiếp theo: đưa code vào các file tương ứng trong VS Code.

### Bài 15. (Instructions) Setting Up ChatGPT and Generating the Project Files (1 phút)
- 10 bước bằng văn bản khớp video bài 14 (đăng ký ChatGPT, tải file prompt PDF, đọc prompt, copy toàn bộ, dán vào ChatGPT, bật web search, bật chế độ suy luận cao, gửi prompt, chờ code, kiểm tra đầu ra: có đầy đủ 8 file, mỗi file có code hoàn chỉnh, cấu trúc đúng yêu cầu, giữ nguyên phản hồi của ChatGPT cho video sau).
- Kiến trúc dự án: blog_post_generator/ ├── .env ├── requirements.txt ├── main.py └── src/ ├── __init__.py ├── orchestrator.py ├── agents/ │ ├── __init__.py │ ├── idea_agent.py │ ├── outline_agent.py │ └── writer_agent.py └── utils/ └── groq_client.py.
- Các tác tử: OrchestratorAgent, IdeaAgent, OutlineAgent, WriterAgent; thứ tự chạy: IdeaAgent → OutlineAgent → WriterAgent.

## Phần 6 — Đưa code vào VS Code và chạy

### Bài 16. Adding the Files and Code to VS Code (video, 6 phút)
- Tạo các file trong VS Code: main.py; thư mục src/ với __init__.py và orchestrator.py; thư mục con agents/ với idea_agent.py, outline_agent.py, writer_agent.py; thư mục con utils/ với __init__.py và groq_client.py.
- Điền code vào từng file bằng cách copy từ ChatGPT: requirements.txt trước, rồi main.py, src/__init__.py, src/orchestrator.py, src/agents/__init__.py (ban đầu giảng viên quên tạo file này nên phải bổ sung), idea_agent.py, outline_agent.py, writer_agent.py, src/utils/__init__.py, src/utils/groq_client.py.
- Sau bước này hệ thống sẵn sàng chạy.

### Bài 17. (Instructions) Adding the Files and Code to VS Code (1 phút)
- 13 bước bằng văn bản: tạo main.py, tạo thư mục src, tạo __init__.py và orchestrator.py, tạo thư mục agents với 3 file agent, tạo thư mục utils với __init__.py và groq_client.py, copy code từ ChatGPT vào từng file theo đúng thứ tự (requirements.txt trước), kiểm tra: đủ 9 file, mỗi file có code đầy đủ, không thiếu __init__.py ở src/agents, lưu tất cả (Auto Save đã bật).
- Cây thư mục đầy đủ như bài 15; file __init__.py để trống.

### Bài 18. Running the Multi-Agentic Blog Post Generator (video, 2 phút)
- Chạy hệ thống: trong terminal chạy `pip install -r requirements.txt`, bấm vào main.py (nó chạy hệ thống, kết nối thư mục src), chạy `python main.py`, nhập chủ đề "ask for a blog post on a guide to health and wellness", dán vào, Enter.
- Idea Agent chạy trước → Outline Agent → Writer Agent; kết quả: bài blog "The 30 Day Wellness Reset, a practical guide for busy professionals".
- Thử các chủ đề khác để xem đầu ra khác nhau; khóa học kết thúc tại đây.

### Bài 19. (Instructions) Running the Multi-Agentic Blog Post Generator (1 phút)
- 8 bước bằng văn bản khớp video bài 18 (mở dự án, mở terminal, `pip install -r requirements.txt`, mở main.py, `python main.py`, nhập chủ đề "A Guide to Health and Wellness", quan sát các tác tử chạy, xem lại bài blog cuối cùng) + Final Project Review: toàn bộ cây thư mục (blog_post_generator/ với .env, requirements.txt, main.py, src/__init__.py, orchestrator.py, agents/idea_agent.py, outline_agent.py, writer_agent.py, utils/groq_client.py) và hệ thống hoạt động được.

## Áp dụng vào công việc thực tế
- Mẫu kiến trúc đa tác tử (Orchestrator + Idea/Outline/Writer chuyên biệt, chạy tuần tự qua Groq API miễn phí với openai/gpt-oss-20b) có thể áp dụng ngay cho pipeline nội dung của Hoai: tách quy trình viết kịch bản video/kênh thành các tác tử nảy ý tưởng → lập dàn ý → viết → rà soát, mỗi tác tử có prompt riêng, gỡ lỗi theo mô-đun thay vì một prompt khổng lồ.
- Lưu ý bảo mật: khóa Groq để trong file .env, không commit lên git.
