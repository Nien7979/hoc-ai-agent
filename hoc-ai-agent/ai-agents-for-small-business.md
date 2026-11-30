# AI Agents for Small Business: No-Code Agentic AI Workflows

- **Giảng viên:** Empacer Team — **Thời lượng:** 32 phút video + 1 bài viết (6 bài) — **Ngôn ngữ:** tiếng Anh, không phụ đề
- **Link:** https://www.udemy.com/course/ai-agents-for-small-business/
- **Ngày học:** 29/11/2026 (đợt quét 153) — **Tiến độ Udemy: 1/6 bài**
- **Lưu ý:** cả 5 video đều KHÔNG phát được trong trình duyệt cloud do lỗi DRM (Udemy báo video được bảo vệ, trình phát dừng ở 0:00). Khóa không có transcript. Nội dung bài 1, 2, 4 tổng hợp từ mô tả khóa + mục tiêu học tập; bài 3 và 5 đọc chi tiết từ 2 file PDF tài nguyên đính kèm; bài 6 đọc toàn văn bài viết. Cần xem lại video trên thiết bị/trình duyệt hỗ trợ DRM (Widevine) để học đầy đủ và tích hoàn thành 5 bài video còn lại.

## Bài 1 — How an AI Agent Can Help Your Business (3 phút)

AI agent nhận một nhiệm vụ được định nghĩa rõ ràng và tự đưa nó đi tiếp; chủ doanh nghiệp vẫn giữ quyết định cuối cùng với mọi việc quan trọng. Agent không thay chủ, mà "lấy việc khỏi tay" chủ ở các công việc lặp lại, có quy tắc rõ ràng: trả lời tin nhắn hỏi đáp thường xuyên, theo dõi tín hiệu kinh doanh để đề xuất chiến dịch, xử lý đặt lịch — để chủ tập trung vào chiến lược.

## Bài 2 — Agentic AI Essentials: AI Agent vs. AI Chat vs. Automation (4 phút)

- **AI Agent:** nhận nhiệm vụ, tự quyết định các bước tiếp theo, dùng công cụ/nguồn dữ liệu đã kết nối, theo dõi tiến độ tới điểm kết thúc.
- **AI Chat:** chỉ trò chuyện/trả lời theo từng lượt, không tự thực hiện chuỗi bước hay giữ trạng thái công việc.
- **Automation (tự động hóa theo quy tắc):** chạy đúng kịch bản cố định, không tự phán đoán khi gặp trường hợp mới.
- Việc phù hợp cho agent: lặp lại, có nguồn dữ liệu và quy tắc quyết định rõ ràng, có điểm kết thúc xác định, có bước kiểm duyệt của chủ trước mọi hành động đối ngoại.
- Việc không phù hợp: quyết định về giá, ưu đãi, tuyên bố công khai — luôn cần chủ duyệt.

## Bài 3 — Build Your Marketing Campaign Agent Step by Step (9 phút)

Xây agent marketing đầu tiên. Builder no-code theo hướng "language-first" (nêu tên Microsoft Copilot Studio, Claude Code, Codex) hoặc visual builder; chọn theo thói quen, không cần biết code.

**Workflow Marketing Campaign Agent:**
1. Giám sát nguồn tín hiệu đã duyệt (có thể là web monitoring, theo lịch kiểm tra định kỳ).
2. Xác minh tín hiệu bằng nguồn xác minh + quy tắc độ mới (freshness).
3. Kiểm tra business readiness từ nguồn nội bộ hiện tại.
4. Áp dụng decision rule chọn 1 trong 3: **Act / No action / Human review**.
5. Nếu Act: chuẩn bị đúng 1 đề xuất chiến dịch gồm mục tiêu, đối tượng đủ điều kiện, thông điệp, CTA, kênh, thời gian, vật liệu/bước tiếp theo và ý tưởng nội dung — chỉ dùng dữ kiện và khuyến mãi đã duyệt.
6. Chủ sửa/duyệt đề xuất; agent cập nhật cùng một bản ghi campaign (lưu quyết định, bằng chứng, hạn dùng, repeatable opportunity reference, bước workflow hiện tại).
7. Kết thúc khi được duyệt / cơ hội đóng / hết hạn.

**Giới hạn quyền:** agent CHỈ được lập kế hoạch và lưu trữ — không tạo tài liệu cuối cùng, gửi, đăng, lên lịch, áp khuyến mãi, đổi giá hay cập nhật trang công khai. Mọi quyết định mới về giá, giảm giá, ưu đãi, tuyên bố, quy tắc đối tượng hay ngân sách đều chuyển Human review; khi cần duyệt, agent tạm dừng và báo chủ.

**Prompt mẫu (file đính kèm `marketing_campaign_agent_prompts.pdf`):** 2 phiên bản Text builder và Visual builder, dùng placeholder `[business]`, `[signal]`, `[source]` — dán vào builder, thay placeholder bằng thông tin thật của doanh nghiệp. File lưu tại `hidden_files/udemy-153-ai-agents/`.

## Bài 4 — Design the Workflow for Customer Inquiries and Bookings (11 phút)

Thiết kế workflow cho agent thứ hai trước khi dựng:
- Xác định các loại inquiry thường xuyên và kết quả mong muốn của từng loại.
- Xác định nguồn thông tin đáng tin cậy của doanh nghiệp và bản ghi khách hàng hiện tại nằm ở đâu.
- Định nghĩa "một trạng thái hiện tại duy nhất" cho mỗi inquiry (dùng đúng trường trạng thái trong hệ thống sẵn có, tên trạng thái theo ngôn ngữ doanh nghiệp và theo kết quả đang hướng tới).
- Xác định agent được đọc/làm gì, workflow bắt đầu khi nào, khi nào chờ duyệt, khi nào kết thúc.
- Tích hợp kiểm tra availability và đặt lịch (chỉ khi có lịch hẹn) với lịch live; trường hợp không rõ/ngoại lệ chuyển cho chủ (human-review state).
- Nguyên tắc: chỉ chuyển trạng thái khi hệ thống đã kết nối xác nhận kết quả — trạng thái Booked chỉ dùng sau khi live calendar xác nhận lịch hẹn; mọi tin nhắn/hành động tiếp theo của agent đều phải là "permitted" (được phép) và chuẩn bị sẵn để chủ duyệt.

## Bài 5 — Build, Test, and Launch Your Communication and Booking Agent (6 phút)

Dựng, kiểm thử và đưa agent giao tiếp/đặt lịch vào hoạt động. Hệ thống cần kết nối: inbox/hộp thư và live calendar.

**Workflow Communication & Booking Agent:**
1. Tiếp nhận inquiry mới và follow-up.
2. Giữ bản ghi khách hàng hiện tại luôn cập nhật.
3. Chuẩn bị tin nhắn/hành động tiếp theo được phép để chủ duyệt.
4. Kiểm tra availability trước khi đề nghị/tạo booking.
5. Chỉ chuyển trạng thái khi hệ thống xác nhận (Booked chỉ sau khi live calendar xác nhận).
6. Trường hợp không rõ/ngoại lệ chuyển sang human-review state.
7. Đóng (closed state) khi đủ điều kiện kết thúc của doanh nghiệp; mỗi inquiry lưu: đã biết gì, hành động tiếp theo được phép, đang chờ ai.

**Iteration prompt (điểm mới quan trọng, dùng chung cho cả Text và Visual builder):** để cải tiến agent sau mỗi lần test — mô tả hành vi mong muốn vs. kết quả thực tế, xem lại setup và lịch sử hoạt động, xác định đúng MỘT tầng (layer) nhiều khả năng gây lỗi nhất. Trước khi sửa phải trình chủ: nguyên nhân + bằng chứng, một thay đổi đề xuất duy nhất, hướng dẫn/cài đặt hiện tại và đề xuất (exact), những gì giữ nguyên, và test đã lỗi + test đã từng đúng cần chạy lại. Chờ chủ duyệt rồi chỉ sửa đúng phần đã duyệt; giữ nguyên job, tài khoản đã kết nối, quyền, cổng duyệt và điều kiện kết thúc trừ khi thay đổi đã duyệt chạm tới chúng; chạy tự động chỉ giới hạn ở nguồn test riêng, hành động đối ngoại vẫn nằm sau cổng duyệt.

**Prompt mẫu (file đính kèm `communication_booking_agent_prompts.pdf`):** Text builder, Visual builder và Iteration prompt. File lưu tại `hidden_files/udemy-153-ai-agents/`.

## Bài 6 — Bonus Lecture (bài viết, đã đọc toàn văn)

Người học đã biết agentic AI là gì, khi nào agent thực sự hữu ích và cách dựng một agent từ đầu. Giới thiệu Empacer — trợ lý AI điều khiển bằng giọng nói, làm việc với ngữ cảnh doanh nghiệp để hỗ trợ marketing, giao tiếp, lập kế hoạch, phân tích; gợi ý dùng thử công cụ tạo ý tưởng nội dung miễn phí của Empacer để chọn góc cho bài đăng mạng xã hội tiếp theo, và học thêm các khóa miễn phí khác của Empacer. Lời khuyên: chia sẻ ngữ cảnh, kết nối nguồn dữ liệu, ủy quyền một việc lặp lại trước, để dành thời gian cho chiến lược.

## Áp dụng ngay cho công việc của Hoai

- **Marketing Campaign Agent cho kênh:** giám sát tín hiệu (xu hướng, đối thủ, phản hồi khán giả) → xác minh + kiểm tra readiness → quyết định Act/No action/Human review → đề xuất 1 chiến dịch/bài đăng (mục tiêu, đối tượng, thông điệp, CTA, kênh, thời gian) → Hoai duyệt trước khi đăng. Khớp đúng quy trình Văn Phòng AI: agent chỉ chuẩn bị, Chủ tịch duyệt mọi nội dung đối ngoại.
- **Communication & Booking Agent:** mẫu này dùng được cho mọi quy trình tiếp nhận yêu cầu lặp lại — phân loại inquiry, giữ một trạng thái duy nhất cho mỗi việc, chỉ chuyển trạng thái khi hệ thống xác nhận, ca khó chuyển người duyệt.
- **Quy tắc an toàn chung:** agent chỉ lập kế hoạch + lưu trữ; mọi hành động đối ngoại (gửi/đăng/lên lịch/đổi giá/khuyến mãi) phải qua duyệt; mọi quyết định giá/giảm giá/ưu đãi/ngân sách → Human review.
- **Iteration prompt:** áp dụng khi test agent trong Văn Phòng AI / HomeHub — mỗi lần test lỗi chỉ sửa đúng một điểm, chạy lại cả test lỗi và test đã từng đúng, giữ nguyên quyền và cổng duyệt.
- **Công cụ:** Microsoft Copilot Studio, Claude Code, Codex (language-first) hoặc visual builder; Empacer (trợ lý giọng nói + công cụ tạo ý tưởng nội dung miễn phí). Điều kiện cần: tài khoản builder no-code + quyền truy cập inbox/calendar của doanh nghiệp.
