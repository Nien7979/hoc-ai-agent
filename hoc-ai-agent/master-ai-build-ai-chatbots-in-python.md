# Master Artificial Intelligence: Build AI Chatbots in Python — Tóm tắt

- Giảng viên: Amine Baïna — 3,7/5 (34 xếp hạng), 1.751 học viên, cập nhật 3/2025
- Quy mô: 8 phần, 11 bài, 31 phút — miễn phí sẵn (đăng ký đợt 99)
- Link: https://www.udemy.com/course/mastering-artificial-intelligence-build-ai-agents-w-python/
- Học xong: 26/11/2026 (đợt 104), tiến độ Udemy 11/11 (100%), xem video 2x kèm transcript chính thức. Không làm bài tập/kiểm tra, không đánh giá sao (bấm "Hỏi tôi sau" khi hộp hiện sau bài 5).

## Tóm tắt từng bài

### Bài 1 — Introduction (1 phút)
AI agent là trợ lý ảo tự động hóa tác vụ, đưa ra insight, tương tác thông minh; khóa học dạy tạo agent giải quyết vấn đề thực tế.

### Bài 2 — Why Python? (1 phút)
Python dễ học, mạnh, cấu trúc dữ liệu cấp cao, cú pháp thanh lịch, dynamic typing, interpreted — lý tưởng cho scripting và phát triển ứng dụng nhanh.

### Bài 3 — Version 1.0 short part 1 (4:04)
Xây chatbot gọi Gemini 1.5 bằng thư viện `requests`: `API_URL` là endpoint Gemini, `API_KEY` để xác thực; hàm `call_gemini(prompt)` với headers JSON, params chứa key, payload dạng `{contents: [{parts: [{text: prompt}]}]}`, gửi `requests.post`, dùng `raise_for_status`.

### Bài 4 — Version 1.0 short part 2 (5:29)
Parse JSON trả về: lấy `candidates[0].content.parts[0].text`; nếu không có nội dung thì trả về thông báo "No content returned by the API"; bắt `RequestException` để xử lý lỗi mạng/API.

### Bài 5 — Version 1.0 short part 3 (3 phút)
Khối main `if __name__ == "__main__"`, vòng lặp `while True`, đọc input rồi strip, gõ "exit" thì thoát; gọi `call_gemini` và in kết quả bằng f-string; chạy bằng "Run Python File" trong VS Code. Demo: "hi" → chào hỏi; "who are you?" → model tự giới thiệu là mô hình ngôn ngữ của Google; hỏi version 1.5/2.0 thì model trả lời không có số version công khai.

### Bài 6 — How to get this Code for free? (1 phút, tài nguyên)
Link trang Notion chứa toàn bộ source code của chatbot (bản Notion dùng placeholder cho API key).

### Bài 7 — How to get a Free Gemini API Key? (1 phút, tài nguyên)
Link tài liệu Google AI Studio (aistudio.google.com/docs/api-key) để tạo key miễn phí; đợt này chỉ mở xem tài liệu, không tạo key.

### Bài 8 — Examples of AI agents (2 phút)
DataSquirrel — agent phân tích dữ liệu cho quản lý không chuyên kỹ thuật: Auto Clean / Analyze / Visualize / Insights / Report + API, không cần SQL. Quy trình 3 click: upload/kết nối dataset (CSV/Excel/Google Sheet/API) → auto-clean dữ liệu → auto-analyze + insight → chia sẻ và tự động refresh/báo cáo.

### Bài 9 — Course recapitulation (13:05)
Nhắc lại toàn bộ walkthrough code ở bài 3–5 và demo chạy trong VS Code.

### Bài 10 — Pydantic AI (2 phút)
Ví dụ hello-world với Pydantic AI: `from pydantic_ai import Agent`, model Gemini 1.5 Flash, system prompt "Be concise, reply with one sentence", `agent.run_sync("Where does hello world come from?")`, in `result.data`. "Hello world" xuất hiện lần đầu trong sách về C năm 1974. Muốn agent mạnh hơn cần thêm tools, dynamic system prompt và structured response.

### Bài 11 — Link to new course (1 phút, tài nguyên)
Link tới khóa miễn phí riêng "Introduction to Pydantic AI Agent Framework in Python" (https://www.udemy.com/course/introduction-to-agent-framework-pydantic-ai/, 9 bài, 31 phút, 3,1/5, 88 xếp hạng, 1.844 học viên) — chỉ mở trang giới thiệu, chưa đăng ký (ứng viên đợt sau: phải xác minh miễn phí trên trang khóa trước khi đăng ký).

## Áp dụng ngay

- **App AI:** dùng đúng mẫu `call_gemini` ở bài 3–5 (requests, payload contents/parts, raise_for_status, parse candidates) làm chatbot Gemini tối giản, rồi nâng cấp sang Pydantic AI (Agent + run_sync + system prompt + tools) để làm trợ lý trả lời bình luận, gợi ý tiêu đề, tóm tắt. System prompt cố định vai trò/giới hạn ("trả lời ngắn gọn 1 câu", "chỉ dùng thông tin trong nguồn"). Key để ở biến môi trường, không hard-code; log token usage và giới hạn max_tokens.
- **Lưu ý bảo mật:** source code chính thức trên Notion dùng placeholder cho key — key phải tự tạo tại Google AI Studio, không dùng key của người khác.

## Bài tiếp theo
- Ứng viên đợt 105: "Introduction to Pydantic AI Agent Framework in Python" (link ở bài 11).
