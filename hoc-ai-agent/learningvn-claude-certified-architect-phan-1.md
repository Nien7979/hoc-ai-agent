# Luyện thi Claude Certified Architect – Foundations (CCAR-F) — Ghi chú học

Khóa: LearningVN — https://learningvn.com/explore/luyen-thi-claude-certified-architect
Tài khoản: lhnien95@gmail.com (đăng ký 23/11 ~23:08, tên hiển thị "Lê Niên" — đặt sau khi xác minh email).
Lộ trình tổng: ~/workspace/knowledge/hoc-ai-agent/learningvn-luyen-thi-claude-certified-architect-roadmap.md

**LƯU Ý QUAN TRỌNG VỀ CẤU TRÚC:** trang lộ trình ghi 7 phần / 33 bài / 13h50m, nhưng nội dung khóa học thực tế ghi **10 phần / 42 bài / 6 bài test**. Tên bài thực tế cũng khác tên trên trang lộ trình. Ghi chú dưới đây theo tên bài THỰC TẾ trên trang học.

**LƯU Ý VỀ SỐ LIỆU THI:** bài học ghi phí thi 200 USD, thời gian 90 phút, tỉ trọng 5 nhóm 30/30/20/10/10 — nhưng bài cũng ghi rõ đây là "khung tham khảo, cần kiểm chứng với Anthropic". Số liệu đã kiểm chứng từ hướng dẫn thi chính thức của Anthropic (guide v1.0, hiệu lực 07/2026): phí **$125**, thời gian **120 phút**, 60 câu, đậu 720/1.000, tỉ trọng 5 lĩnh vực 27/20/20/18/15. Khi học, tin số liệu chính thức, coi số liệu trong bài là khung của khóa.

---

## Phần 1 — ĐÃ HỌC XONG 23/11 ~23:09 (4 bài miễn phí)

### 1.1 — Từ "dùng Claude" tới "thiết kế hệ thống Claude"
- CCAR-F là chứng chỉ của Anthropic cho người thiết kế giải pháp trên Claude, có 2 cấp: Foundations (nền tảng, tư duy thiết kế) và Professional (đi sâu triển khai thực tế, yêu cầu có Foundations trước).
- Điểm cốt lõi: dùng Claude = viết prompt trong 1 phiên chat; thiết kế hệ thống = kết hợp Claude API, prompt, RAG, tool, agent, bộ nhớ, bảo mật, giám sát, đánh giá, chi phí/latency để giải quyết bài toán kinh doanh lặp lại, có đo lường được.
  - Ví dụ: chatbot hỏi-đáp tài liệu nội bộ phải có RAG + trích dẫn nguồn + giới hạn truy cập; agent xử lý ticket phải có log, guardrail, fallback sang người.
- Nguyên tắc vàng: **"Đừng bắt đầu từ công cụ, bắt đầu từ bài toán"** — chọn giải pháp theo ràng buộc: độ chính xác, tốc độ, chi phí, bảo mật, dữ liệu, thay đổi.
- Hiểu lầm cần tránh: không phải cứ dùng model mạnh nhất là tốt; không phải càng nhiều context càng tốt; RAG không phải lúc nào cũng cần; agent không phải lúc nào cũng là đáp án.
- Kiến trúc sư cần trả lời được: bài toán là gì, thành công đo bằng gì, dữ liệu ở đâu, ai dùng, ràng buộc gì, thất bại thì sao, chi phí/latency bao nhiêu.
- Cách làm bài thi: tư duy "thiết kế giải pháp", không học thuộc lòng; đọc tình huống, xác định ràng buộc → chọn mẫu kiến trúc → giải thích đánh đổi.
- Áp dụng cho Hoai: đúng tư duy đang dùng cho Văn Phòng AI — bắt đầu từ bài toán (video, deal, học) rồi mới chọn công cụ (Flow/Kling, Xingchi/xKiro, cron), không chạy theo model mới nhất.

### 1.2 — Toàn cảnh kỳ thi CCAR-F: 5 nhóm, 60 câu tình huống, 720/1000
- Khung thi theo bài (KHUNG THAM KHẢO — xem lưu ý số liệu ở đầu file): 60 câu hỏi tình huống trắc nghiệm, 90 phút, thang điểm 1000, điểm đỗ 720, thi online có giám sát, phí thi ghi 200 USD.
- 5 nhóm nội dung theo khung của khóa: (1) Thiết kế giải pháp AI trên Claude — 30%; (2) Thiết kế & triển khai Agentic AI — 30%; (3) Tích hợp Claude API & ứng dụng — 20%; (4) Prompt engineering & tối ưu — 10%; (5) Bảo mật, đạo đức & tuân thủ — 10%.
- Cách ra đề: mỗi câu là một tình huống thực tế (ví dụ: công ty tài chính cần xử lý hồ sơ, yêu cầu bảo mật cao, chi phí giới hạn) và hỏi "nên chọn phương án nào" — đáp án đúng là phương án phù hợp nhất với ràng buộc, không phải phương án "mạnh nhất".
- Chiến lược làm bài: đọc kỹ ràng buộc trước khi chọn đáp án; loại đáp án vi phạm bảo mật/tuân thủ; ưu tiên phương án đơn giản, đo lường được, có fallback; quản lý thời gian ~1,5 phút/câu.
- Điểm cần nhớ: 720/1000 không phải 72% số câu đúng tuyệt đối mà là điểm theo thang chuẩn hóa của kỳ thi.

### 1.3 — Tư duy kiến trúc sư giải pháp AI: ràng buộc, đánh đổi, quyết định
- Kiến trúc sư giải pháp không chọn công nghệ "tốt nhất" mà chọn phương án phù hợp nhất với ràng buộc. Mọi quyết định kiến trúc đều là đánh đổi (trade-off).
- 6 loại ràng buộc chính: (1) Chất lượng/độ chính xác; (2) Chi phí; (3) Latency/tốc độ; (4) Bảo mật & tuân thủ; (5) Khả năng mở rộng & bảo trì; (6) Trải nghiệm người dùng.
  - Ví dụ: xử lý hồ sơ y tế ưu tiên chính xác + bảo mật, chấp nhận chậm và đắt hơn; chatbot tư vấn nhanh ưu tiên latency, chấp nhận sai số nhỏ có kiểm soát.
- Các đánh đổi kinh điển:
  - Model lớn vs model nhỏ (chính xác cao, đắt, chậm ↔ rẻ, nhanh, kém chính xác hơn)
  - RAG vs fine-tuning (RAG cập nhật nhanh, phụ thuộc dữ liệu ↔ fine-tuning ổn định, tốn kém, khó cập nhật)
  - Agent tự chủ vs workflow cố định (linh hoạt ↔ kiểm soát được)
  - Context dài vs chia nhỏ (đủ ngữ cảnh ↔ tốn token, dễ nhiễu)
- Quy trình ra quyết định 5 bước: (1) Xác định bài toán & tiêu chí thành công đo được; (2) Liệt kê ràng buộc cứng (không được vi phạm) và ràng buộc mềm; (3) Đề xuất 2–3 phương án; (4) So sánh theo bảng đánh đổi; (5) Chọn phương án, ghi lại lý do và phương án dự phòng (fallback).
- Ví dụ áp dụng: hệ thống tóm tắt hợp đồng — ràng buộc cứng là không được bịa điều khoản, nên chọn RAG + trích dẫn nguồn + kiểm tra lại bằng model, chấp nhận chậm hơn; không chọn agent tự do viết lại toàn bộ.
- Điểm cần nhớ cho bài thi: khi hai đáp án đều "đúng về kỹ thuật", chọn đáp án tôn trọng ràng buộc cứng (bảo mật, tuân thủ, độ chính xác) và có fallback/giám sát.

### 1.4 — Đăng ký thi & lộ trình Architect (Foundations → Professional)
- Lộ trình chứng chỉ: Foundations (CCAR-F) → Professional (CCAR-P). Foundations là nền tảng bắt buộc, tập trung tư duy thiết kế; Professional đi sâu triển khai, vận hành thực tế, yêu cầu đã có Foundations.
- Đăng ký thi: qua trang chứng chỉ của Anthropic — cần kiểm tra lại lệ phí, lịch thi, hình thức thi online có giám sát và điều kiện dự thi trên trang chính thức, vì các con số trong khóa học chỉ là khung tham khảo.
- Lộ trình học gợi ý: học hết Foundations (10 phần) → làm mini-test từng phần → làm đề thi thử tổng hợp → ôn lại các tình huống hay sai → đăng ký thi khi điểm thử ổn định trên ngưỡng đỗ.
- Điểm cần nhớ: đừng đăng ký thi vội khi chưa làm quen dạng câu hỏi tình huống; ưu tiên luyện "đọc ràng buộc → chọn phương án → giải thích đánh đổi" thay vì học thuộc khái niệm.
- **Nhắc lại cho Hoai: chỉ học nội dung — KHÔNG đăng ký thi thật (thi có giám sát + phí $125 + chỉ nhân viên tổ chức Partner Network mới được thi).**

---

## Tiến độ
- Phần 1 (4 bài): XONG 23/11 ~23:09.
- Tài khoản: lhnien95@gmail.com đã xác minh + đăng nhập OK 23/11 ~23:16, tên hiển thị "Lê Niên" (@lhnien95_680f), gói Miễn phí.
- Phần 2 (Kiến trúc Agentic, 6 mục: 2.1 Agent/workflow/pipeline; 2.2 các mẫu agentic chaining/routing/orchestrator-worker/evaluator-optimizer; 2.3 vòng lặp agent: guardrails, điều kiện dừng, kiểm soát chi phí; 2.4 multi-agent; 2.5 đánh đổi kiến trúc chi phí–độ trễ–độ phức tạp; 2.6 mini-test): **BỊ KHÓA SAU PREMIUM 249.000₫/năm — tài khoản miễn phí chỉ học được Phần 1. Hoai quyết 23/11 ~23:19: HỌC TIẾP TỪ NGUỒN MIỄN PHÍ — đang học chủ đề Phần 2 từ bài chính thức của Anthropic "Building effective agents" + hướng dẫn ôn thi CCAR-F miễn phí (dsprep). Ghi chú Phần 2 sẽ viết vào file riêng (learningvn-claude-certified-architect-phan-2.md).**
