# Google Analytics 4 (GA4) & Marketing Data: Practice Exams

- Giảng viên: Himanshu Kaushik; cập nhật 06/2026; tiếng Anh; Intermediate.
- Cấu trúc: 4 bài kiểm tra (Set-1 đến Set-4), 200 câu hỏi. Ngưỡng đậu ở chế độ thi: 70%.
- Tiến độ: Set-1 xong 27/11/2026 (đợt 124) — 50/50 (100%), 19 phút. Set-2 LÀM LẠI xong 27/11/2026 (đợt 126) — 50/50 (100%), lần thử 2, 14 phút, lúc 19:31. Set-3 xong 27/11/2026 (đợt 126) — 50/50 (100%), lần thử 1, 13 phút, lúc 19:45. Set-4 xong 27/11/2026 (đợt 126) — 50/50 (100%), lần thử 1, 18 phút, lúc 19:59. **Khóa ĐÃ HOÀN THÀNH 100% (4/4, 200/200 câu đúng), Udemy hiện "Hoàn thành 100%" trên My Learning.** Chứng chỉ hoàn thành đã có (khi xem hết các bài kiểm tra theo quy trình đúng: bấm "Kiểm tra đáp án" ở TỪNG câu trước khi chuyển câu).

## Set-1 (50 câu) — 10 nhóm khái niệm

### 1. Google Tag Manager — Data Layer
- Data Layer là cầu nối truyền dữ liệu động (ví dụ: tổng tiền giao dịch) từ backend của website sang các tag GTM.
- Không phải DOM Element Listener, Trigger Variable hay GA4 Configuration Tag.
- Câu 1, 3, 26, 31, 35, 40.

### 2. Cross-domain tracking trong GA4
- Cấu hình trực tiếp trong GA4 Admin > Data Stream settings > "Configure your domains".
- Không cần sửa code hay dùng GTM.
- Câu 2, 21, 22, 49.

### 3. Mô hình dữ liệu GA4 lấy sự kiện làm trung tâm
- Đơn vị đo lường cốt lõi của GA4 là Events (sự kiện).
- Khác Universal Analytics vốn dựa trên sessions / pageviews / hits.
- Câu 4, 6, 23, 29, 38, 39, 45.

### 4. Mô hình phân bổ (attribution)
- Data-driven attribution là mô hình mặc định của GA4: dùng machine learning để chia công chuyển đổi cho nhiều điểm chạm theo tác động thực tế.
- Khác: Last click, First click, Linear, Time decay, Position-based.
- Câu 5, 20, 25, 30, 33, 44, 50.

### 5. Tích hợp Google Search Console với GA4
- Phân tích hiệu quả organic search: truy vấn tìm kiếm cụ thể, lỗi lập chỉ mục.
- Câu 7, 47.

### 6. Chỉ số tương tác thay Bounce Rate
- Engaged Sessions (phiên tương tác): phiên kéo dài trên 10 giây, có chuyển đổi, hoặc xem từ 2 trang trở lên.
- Phản ánh tương tác thực của người dùng chính xác hơn tỷ lệ thoát (bounce rate).
- Câu 8, 12, 13, 43.

### 7. Lưu trữ dữ liệu GA4
- Mặc định: 2 tháng cho dữ liệu cấp người dùng và cấp sự kiện.
- Có thể chỉnh tối đa 14 tháng.
- Câu 9, 34, 37, 46.

### 8. Liên kết GA4 với BigQuery
- Lợi ích chính: lấy dữ liệu sự kiện thô, không lấy mẫu — phân tích SQL nâng cao và tích hợp machine learning.
- Câu 10, 11, 14, 15, 16, 19, 28.

### 9. Tham số UTM
- Khi gắn link chiến dịch email, utm_source là tham số bắt buộc để GA theo dõi nguồn traffic chính xác.
- utm_medium, utm_campaign, utm_term, utm_content là tham số bổ sung.
- Câu 17, 24, 36, 42.

### 10. Audience Triggers
- Tính năng riêng của GA4: tự động bắn một sự kiện mới khi người dùng thỏa định nghĩa của một audience (ví dụ: đạt giá trị vòng đời cao).
- Câu 18, 27, 32, 41, 48.

## Lưu ý về giải thích của Udemy
- Mỗi đáp án chỉ có dòng giải thích mẫu chung ("Incorrect choice based on official Google documentation." / "Correct. This aligns directly with standard GA4/marketing analytics configurations.") và một dòng tổng kết theo chủ đề. Nội dung học nằm ở chính câu hỏi và đáp án đúng đã kiểm chứng.

## Áp dụng vào công việc của anh Hoai
- Đo lường kênh: dùng GA4 + GTM/Data Layer để đo hành vi người xem khi gắn link ngoài (mô tả video, bio kênh).
- Cross-domain tracking: cấu hình trong GA4 Admin khi traffic đi qua nhiều tên miền (ví dụ: link rút gọn → trang đích).
- Đọc Engaged Sessions thay bounce rate khi đánh giá chất lượng traffic từ video.
- Gắn UTM đầy đủ cho mọi link chiến dịch (utm_source bắt buộc) để biết video/kênh nào mang traffic về.
- Dùng Search Console + BigQuery khi cần phân tích sâu (truy vấn tìm kiếm, dữ liệu thô không lấy mẫu).

## Tiến độ
- [x] Set-1 (50 câu) — 27/11/2026, 100% (50/50), 19 phút.
- [x] Set-2 (50 câu) — LÀM LẠI 27/11/2026 (đợt 126), lần thử 2: 100% (50/50), 14 phút, lúc 19:31. Lần thử 1 (đợt 125) chỉ 2% (1/50) do lỗi quy trình (chỉ câu 1 được lưu đáp án) — ĐÃ SỬA XONG bằng cách bấm "Kiểm tra đáp án" ở từng câu. Phân bổ câu: UTM 10 (Q1, 11, 16, 25, 27, 29, 36, 43, 46, 49); Bounce Rate/Engaged Sessions 7 (Q9, 23, 26, 33, 35, 44, 45); Audience Triggers 7 (Q19, 20, 22, 24, 37, 39, 42); Data Layer 5 (Q13, 14, 18, 30, 31); Google Search Console 4 (Q2, 10, 32, 40); lưu giữ dữ liệu 4 (Q3, 5, 8, 41); cross-domain 4 (Q4, 15, 48, 50); BigQuery 4 (Q7, 17, 28, 34); Events 3 (Q6, 38, 47); attribution 2 (Q12, 21).
- [x] Set-3 (50 câu) — 27/11/2026 (đợt 126), lần thử 1: 100% (50/50), 13 phút, lúc 19:45. Phân bổ câu: attribution 8 (Q8, 11, 19, 22, 28, 35, 37, 41); UTM 7 (Q2, 3, 5, 18, 24, 32, 36); Google Search Console 7 (Q1, 4, 16, 26, 40, 43, 44); BigQuery 6 (Q6, 23, 30, 31, 46, 47); Events 5 (Q10, 20, 29, 33, 45); Bounce Rate/Engaged Sessions 5 (Q9, 12, 17, 25, 49); Audience Triggers 5 (Q13, 27, 34, 38, 42); lưu giữ dữ liệu 3 (Q7, 14, 21); cross-domain 3 (Q15, 48, 50); Data Layer 1 (Q39).
- [x] Set-4 (50 câu) — 27/11/2026 (đợt 126), lần thử 1: 100% (50/50), 18 phút, lúc 19:59. Phân bổ câu: Google Search Console 8 (Q1, 9, 17, 19, 36, 45, 48, 50); cross-domain 7 (Q11, 26, 31, 33, 42, 43, 44); Audience Triggers 5 (Q3, 6, 18, 21, 49); Data Layer 5 (Q4, 8, 10, 35, 37); BigQuery 5 (Q5, 13, 15, 28, 39); attribution 5 (Q7, 22, 30, 38, 46); lưu giữ dữ liệu 4 (Q2, 16, 25, 27); Events 4 (Q14, 24, 34, 41); Bounce Rate/Engaged Sessions 4 (Q20, 32, 40, 47); UTM 3 (Q12, 23, 29).
- **Khóa HOÀN THÀNH 100% ngày 27/11/2026 — 200/200 câu đúng, cả 4 bộ đề đều đạt 100%.**

## Bài học quy trình (27/11/2026)
- Khi làm practice test trên Udemy: bấm "Kiểm tra đáp án" ở TỪNG câu để đáp án được lưu trước khi chuyển câu. Không chuyển câu bằng bảng câu hỏi bên trái khi chưa kiểm tra đáp án — đáp án sẽ bị mất và bị tính là chưa trả lời.
