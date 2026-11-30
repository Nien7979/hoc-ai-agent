# Data Analysis For Power Query with Excel and ChatGPT

- Khóa học: Data Analysis For Power Query with Excel and ChatGPT — Free Courses On Udemy
- Link: https://www.udemy.com/course/data-analysis-for-power-query-with-excel-and-chatgpt/
- Thông tin: 1 section, 6 bài, 1h16m, 3,7★ (853 học viên) — đăng ký đợt 101 (26/11/2026), miễn phí sẵn.
- Tiến độ: HOÀN THÀNH 6/6 — đã học 26/11/2026 ~19:00, video 2x, không lỗi DRM; trang hiện "Chúc mừng bạn đã hoàn thành khóa học!". Không làm bài tập/kiểm tra (khóa không có), không đánh giá sao (đã bấm "Hỏi tôi sau" sau bài 3).

## 1. Promo (1 phút)

Mục tiêu khóa: dạy Power Query Editor qua 2 ví dụ thực tế — Power Query Editor là gì, cách mở, lưu dữ liệu, biến đổi (transform) và làm sạch (clean) dữ liệu, tải dữ liệu (load), các thiết lập, và dùng ChatGPT để tạo công thức cho Power Query.

## 2. Introduction Power Query For Data Analysis (9 phút)

- Tải file tài nguyên (file zip: Windows chuột phải → Extract, Mac double-click).
- Định nghĩa cốt lõi: Power Query dùng để transform và clean dữ liệu.
- Ví dụ transform: tách cột Name ("Josh Kim") thành First Name / Last Name.
- Ví dụ clean: loại bỏ tên trùng lặp (chỉ giữ giá trị duy nhất) và xóa khoảng trắng thừa ở đầu/cuối tên.

## 3. Example 1: Power Query with Web Scrapping (28 phút)

- Lấy bảng huy chương Olympic 2020 từ Wikipedia: copy URL → Data → Get Data → From Other Sources → From Web → dán URL → OK → chọn bảng "2020 Summer Olympics medal table" trong cửa sổ Navigator.
- Ưu điểm so với copy-paste thủ công: không tốn công gõ tay, dữ liệu tự cập nhật khi nguồn web thay đổi.
- Chọn "Transform Data" (không chọn Load) để mở Power Query Editor: danh sách query bên trái, bản xem trước ở giữa, khung Applied Steps bên phải ghi lại mọi thao tác (đổi tên query, ví dụ "medals").
- "Use First Row as Headers": đưa dòng đầu (Rank, NOC, Gold, Silver, Bronze) thành tiêu đề cột; đổi tên cột (NOC → Country).
- Replace Values để thay giá trị (mở lại cài đặt bằng nút bánh răng của step; xem thanh công thức qua View → Formula Bar).
- Fill Down (Transform → Fill → Down): điền giá trị từ ô trên xuống các ô null trong cột Rank.
- Đổi kiểu dữ liệu số sang Whole Number.
- Phân biệt Transform (sửa ngay trên cột hiện có, kết quả ghi đè trong cột đó) và Add Column (tạo cột mới chứa kết quả, ví dụ Gold + 5 → cột mới "Addition").
- Sau khi transform/clean xong: Home → Close & Load để đưa dữ liệu vào Excel; mở lại Editor bằng Data → Get Data → Launch Power Query Editor; lọc bỏ dòng không cần (ví dụ dòng Total) bằng chuột phải → Filters; dùng Data → Refresh All để Excel cập nhật lại khi dữ liệu nguồn trên web thay đổi.

## 4. Example 2: Power Query with Business Data (17 phút)

- Dữ liệu doanh nghiệp từ file mẫu (sample shop data) trong phần Resources: Data → Get Data → From File → From Workbook (tùy định dạng file có thể là Text/CSV, XML, JSON, PDF) → Import → Transform Data; tiêu đề cột đã tự động được promote.
- Làm sạch: Transform → Format → Trim để xóa khoảng trắng thừa trong cột Name; Replace Values để thay null bằng "Missing" (mở lại cài đặt bằng bánh răng) — lưu ý phải hiểu vì sao có null/0 trước khi sửa, không sửa bừa.
- Chuyển cột tiền lương (Salary) sang kiểu Decimal. Chuẩn hóa cột Start Date về một định dạng ngày thống nhất.
- Tách cột Name: Transform → Split Column → By Delimiter (khoảng trắng) thành First Name / Middle Name / Last Name, có thể xóa cột tên đệm.
- Add Column → Conditional Column: tạo cột "Salary Bucket" theo điều kiện trên Salary — dưới 50.000 là "Under 50k", 50.000–100.000 là "Between 50k to 100k", trên 100.000 là "Above 100k" (ví dụ 120.000 → Above 100k).
- Add Column → Date: trích xuất Year từ Start Date để tính thâm niên.
- Add Column → Custom Column với công thức IF theo cột FTE: if [FTE] = 1 then "Full Time" else "Part Time" (FTE = Full-Time Equivalent); có thể di chuyển cột và mở lại cài đặt step bằng bánh răng.

## 5. ChatGPT for Power Query with Excel (17 phút)

- Dùng ChatGPT (chatgpt.com, đăng ký miễn phí bằng tài khoản Google/Microsoft, có cả bản desktop/app). Ba cách dùng:
  1. Học khái niệm — đặt vai trò bằng prompt kiểu "You are an expert in Power Query Editor and data analytics…", yêu cầu giải thích đơn giản, từng bước, kèm ví dụ và sơ đồ trực quan.
  2. Xin góp ý — chụp màn hình Power Query Editor (bảng medals) rồi upload ảnh, hỏi ChatGPT cần thay đổi gì; ChatGPT phân tích ảnh và gợi ý từng bước (ví dụ đổi tên cột, xóa cột thừa).
  3. Viết công thức M cho Custom Column — chụp màn hình cột Gold, mô tả rõ yêu cầu từng dòng (Shift+Enter để xuống dòng): nếu Gold < 20 thì ghi "less", ngược lại ghi "more"; copy công thức ChatGPT viết rồi paste vào Custom Column trong Power Query Editor.
- Lưu ý: mô tả yêu cầu càng rõ ràng, từng bước càng tốt; gặp lỗi cũng gửi kèm ảnh chụp màn hình cho ChatGPT.
- Giảng viên nhắc có khóa miễn phí khác về Prompting ChatGPT trên trang của mình.

## 6. Bonus (4 phút)

- Mở rộng sau Close & Load — tạo PivotTable từ dữ liệu đã load (chọn Existing Worksheet/vị trí, tích "Add this data to the Data Model") để làm PivotTable, biểu đồ và dashboard; nhắc lưu file.
- Phần còn lại của bài là quảng bá website/khóa Data Analytics 6 giờ của giảng viên (PivotTable, data modeling nâng cao) và gói membership — không có kỹ thuật mới.

## Áp dụng ngay

- Làm sạch/phân tích dữ liệu bán hàng và dữ liệu kênh (lượt xem Shorts, doanh thu affiliate) bằng Power Query: lấy dữ liệu từ web/file → Trim, Replace Values, Split Column, Conditional Column phân khúc (ví dụ doanh thu theo khoảng), Custom Column tính trạng thái — rồi Refresh All để cập nhật khi nguồn đổi, PivotTable + biểu đồ làm dashboard theo dõi kênh.
- Quy trình ChatGPT + Power Query: chụp màn hình Editor, hỏi góp ý từng bước; nhờ ChatGPT viết công thức M cho Custom Column khi cần phân loại dữ liệu (mô tả rõ từng điều kiện, kiểm tra lại công thức trước khi dùng).
