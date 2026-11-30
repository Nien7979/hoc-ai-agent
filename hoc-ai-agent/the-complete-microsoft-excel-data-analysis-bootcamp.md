# The Complete Microsoft Excel Data Analysis Bootcamp — Ghi chú học (tiếng Việt)

- **Khóa học:** The Complete Microsoft Excel Data Analysis Bootcamp — Click Learning, 4,3★/179 đánh giá, 13.343 học viên, 29 bài, 4h05, cập nhật 08/2024
- **Link:** https://www.udemy.com/course/the-complete-microsoft-excel-data-analysis-bootcamp/
- **Tiến độ:** 14/29 (Phần 4: 6/6, Phần 5: 4/4, Phần 3: 3/6, Phần 6: 1/3; Phần 1–2: 0) — số liệu kiểm chứng trực tiếp trên Udemy đợt 178 (30/11/2026); ghi chú đợt 177 ghi 3/29 là sai (chỉ tính riêng Phần 3).
- **Lý do chọn:** khóa Excel cũ "Microsoft Excel - Excel from Beginner to Advanced" (ID 1641222) đã bị gỡ khỏi Udemy nên học Pivot Table ở khóa này thay thế (đợt 177, 30/11/2026).

## Đợt 177 — 30/11/2026 (Bài 14–16, Phần 3 "Module 3: Data Analysis Techniques" 3/6)

### Bài 14 — Creating Pivot Tables (9 phút)

- PivotTable dùng để tóm tắt và phân tích dữ liệu lớn một cách nhanh chóng.
- Dữ liệu nguồn cần có tiêu đề cột rõ ràng, không có hàng/cột trống.
- Các bước: Insert → PivotTable → chọn vùng dữ liệu (Excel tự nhận diện) → đặt ở worksheet mới hoặc worksheet hiện có.
- Kéo trường Region → Rows, Sales Amount → Values (mặc định tổng theo vùng); thêm Salesperson → Columns để so sánh chéo.
- Đổi hàm tổng hợp Sum → Average/Count trong Value Field Settings.
- Lọc dữ liệu qua Filters; chèn Slicer để lọc tương tác trực quan.
- Refresh PivotTable khi dữ liệu nguồn thay đổi.

**Áp dụng:** tổng hợp doanh thu/hoa hồng Shopee theo vùng, theo nhân viên, theo sản phẩm từ file CSV xuất ra — thay cho việc cộng tay bằng SUMIF.

### Bài 15 — Analyzing Data with Pivot Tables (8 phút)

- Ôn lại cách tạo PivotTable: kéo Product → Rows, Sales Amount → Values.
- Lọc theo Date (chọn nhiều ngày cùng lúc) để phân tích theo khoảng thời gian.
- Đổi phép tính Sum → Average/Count/Max/Min tùy câu hỏi phân tích.
- Định dạng bảng qua tab Design (màu sắc, kiểu bảng).
- Đổi tên tiêu đề trường bằng cách nhấn đúp vào tên trường.

**Áp dụng:** phân tích doanh thu theo ngày/tuần/tháng, tìm ngày bán chạy nhất, sản phẩm có giá trị trung bình cao nhất.

### Bài 16 — Using Pivot Charts for Visualization (9 phút)

- PivotChart là biểu đồ được tạo trực tiếp từ PivotTable.
- Các bước: tạo PivotTable trước, rồi PivotTable Analyze → PivotChart, chọn loại biểu đồ (cột, đường, tròn, thanh).
- Tùy chỉnh qua tab Design (kiểu biểu đồ, bố cục, màu sắc).
- Lọc trực tiếp từ biểu đồ hoặc từ bảng PivotTable; thêm Slicer và Timeline để lọc theo ngày.
- Ví dụ: doanh số theo thời gian, so sánh doanh số theo vùng.
- Giữ biểu đồ đơn giản, dùng conditional formatting để làm nổi bật điểm quan trọng.

**Áp dụng:** vẽ biểu đồ doanh thu theo thời gian/vùng từ dữ liệu Shopee để nhìn xu hướng trong một cái nhìn, thay cho bảng số khô khan.

## Bài tiếp theo

- Bài 14–16 (Phần 3 "Module 3: Data Analysis Techniques") — ĐÃ HỌC ở đợt 177 (tóm tắt ở trên); tiến độ Phần 3 đang 3/6 nhưng trình phát Udemy hiển thị Bài 14–16 đã hoàn thành — cần kiểm tra lại đợt sau (có thể các bài Pivot Table còn lại của Phần 3 là Bài 11–13).
- Bài chưa học thực sự (đợt 178, 30/11/2026): Bài 28–29 (Phần 6) và các bài còn lại của Phần 1 (0/5), Phần 2 (0/5). Trình phát đang dừng ở Bài 20 "Using Dynamic Ranges" (đã hoàn thành từ trước).
- Bài 17–19 (Phần 4 "Advanced Excel Functions") đã hoàn thành từ trước đợt 178 — xem lại ở tốc độ 2x ngày 30/11/2026, tóm tắt dưới đây.

## Đợt 178 — 30/11/2026 (xem lại Bài 17–19, Phần 4 "Advanced Excel Functions" 6/6)

### Bài 17 — IF, AND, OR Functions (8 phút)

- IF: kiểm tra một điều kiện, trả về một giá trị nếu đúng, một giá trị khác nếu sai. Cú pháp =IF(điều_kiện, giá_trị_nếu_đúng, giá_trị_nếu_sai). Ví dụ bảng điểm học sinh (Alice Toán 75/Khoa học 80, Bob 55/65, Charlie 85/50, Dana 60/70, Eve 45/55): =IF(B2>=60,"Pass","Fail") — B2 là ô điểm, >=60 thì "Pass", còn lại "Fail"; kéo công thức xuống các hàng dưới.
- AND: kiểm tra nhiều điều kiện cùng lúc, chỉ trả về TRUE khi TẤT CẢ điều kiện đều đúng. Ví dụ đậu khi cả hai môn đều >=60: =IF(AND(B2>=60,C2>=60),"Pass","Fail"). Alice (75,80) đậu; Charlie (85,50) trượt vì Khoa học 50 < 60.
- OR: trả về TRUE khi ÍT NHẤT MỘT điều kiện đúng. Ví dụ đậu khi ít nhất một môn >=60: =IF(OR(B2>=60,C2>=60),"Pass","Fail") — Bob (55,65) đậu nhờ môn Khoa học, Charlie đậu nhờ môn Toán.
- Tổng kết: IF dùng để rẽ nhánh theo điều kiện; AND yêu cầu mọi điều kiện đúng; OR chỉ cần một điều kiện đúng. Ba hàm thường lồng nhau (IF kết hợp AND/OR) để tạo công thức logic phân tích dữ liệu.

**Áp dụng:** phân loại đơn hàng Shopee (đạt/không đạt theo 2 tiêu chí doanh thu + số lượng) bằng IF lồng AND/OR thay cho lọc tay.

### Bài 18 — Conditional Formatting (8 phút)

- Định dạng có điều kiện: tự động áp dụng định dạng (màu nền, màu chữ, in đậm, gạch chân...) cho các ô thỏa tiêu chí, giúp dữ liệu dễ đọc và nổi bật điểm cần chú ý. Ví dụ bảng doanh số theo vùng: North 4500, South 5200, East 6800, West 4300, Central 5500.
- Cách làm cơ bản: chọn vùng dữ liệu → thẻ Home trên ribbon → Conditional Formatting → Highlight Cells Rules → Greater Than → nhập 5000 → chọn kiểu định dạng (ví dụ Green Fill with Dark Green Text; còn có Light Red Fill, Yellow Fill...) → OK. Các ô > 5000 được tô xanh. Có thể tùy chỉnh qua Custom Format (màu nền, màu chữ, viền, gạch chân, in đậm).
- Quy tắc nâng cao bằng công thức: Conditional Formatting → New Rule → "Use a formula to determine which cells to format". Ví dụ tô sáng các ô doanh số vừa > 5000 vừa < 10000: =AND(B2>5000,B2<10000) (bỏ dấu $ để công thức áp dụng tương đối cho từng ô), chọn tô vàng + in đậm → OK.
- Quản lý quy tắc: Conditional Formatting → Manage Rules để sửa, xóa hoặc sắp xếp lại thứ tự các quy tắc; có thể sửa lại màu nền của quy tắc đã tạo.
- Xóa quy tắc: Conditional Formatting → Clear Rules → Clear Rules from Selected Cells (chỉ vùng chọn) hoặc from Entire Sheet (toàn bộ trang tính).

**Áp dụng:** tô màu tự động các đơn Shopee doanh thu cao/thấp trong bảng tổng hợp để nhìn nhanh vùng cần chú ý.

### Bài 19 — VLOOKUP, HLOOKUP, INDEX, MATCH (11 phút)

- VLOOKUP (tra cứu dọc): tìm một giá trị ở cột đầu tiên của bảng và trả về giá trị cùng hàng ở cột chỉ định. Cú pháp =VLOOKUP(giá_trị_tìm, vùng_bảng, số_thứ_tự_cột, kiểu_tìm) — kiểu_tìm FALSE = khớp chính xác, TRUE = khớp gần đúng. Ví dụ bảng nhân viên (ID, Tên, Phòng ban): =VLOOKUP(103, vùng_bảng, 3, FALSE) trả về "IT"; đổi 103 thành 105 thì ra "Finance". Dùng phím F4 để khóa vùng bảng ($) khi kéo công thức.
- HLOOKUP (tra cứu ngang): giống VLOOKUP nhưng tìm ở hàng đầu tiên của bảng và trả về giá trị ở hàng chỉ định. Cú pháp =HLOOKUP(giá_trị_tìm, vùng_bảng, số_thứ_tự_hàng, kiểu_tìm). Ví dụ bảng doanh số theo quý (hàng Product 500/600/550/700, Service 300/350/400/450, Support 200/250/300/350 cho Q1–Q4): =HLOOKUP("Q3", vùng_bảng, 3, FALSE) trả về 400 (Service quý 3); đổi thành "Q4" thì ra 450.
- INDEX: trả về giá trị tại vị trí hàng/cột cụ thể trong một vùng. Cú pháp =INDEX(vùng, số_hàng, [số_cột]) — số cột tùy chọn. Ví dụ tìm giá trị ở hàng 3, cột 2 của bảng.
- MATCH: tìm vị trí của một giá trị trong một vùng. Cú pháp =MATCH(giá_trị_tìm, vùng_tìm, [kiểu_khớp]) — 0 = khớp chính xác, 1 hoặc -1 = khớp gần đúng. Ví dụ tìm vị trí của "Product B" trong danh sách trả về 3.
- Kết hợp INDEX + MATCH: tạo công thức tra cứu mạnh và linh hoạt hơn VLOOKUP (không bị giới hạn tra cứu từ trái sang phải, không phụ thuộc số thứ tự cột cố định). Tổng kết: bốn hàm này là công cụ tra cứu thiết yếu để quản lý và phân tích dữ liệu hiệu quả, chính xác hơn.

**Áp dụng:** tra cứu giá/mã sản phẩm từ bảng giá vào bảng đơn hàng bằng INDEX+MATCH thay cho VLOOKUP (linh hoạt hơn khi cột tra cứu không nằm bên trái).

## Đợt 179 — 30/11/2026 (xác minh hoàn thành 29/29, không học thêm bài mới)

- Kiểm chứng trên trang khóa học lúc 11:11–11:12: toàn bộ 6 phần đều tick hoàn thành — Phần 1 (5/5), Phần 2 (5/5), Phần 3 (6/6), Phần 4 (6/6), Phần 5 (4/4), Phần 6 (3/3) — tổng 29/29 bài. Hệ thống hiện nút "Nhận chứng chỉ hoàn thành khóa học" (chứng chỉ đã sẵn sàng, chưa bấm nhận trong đợt này).
- Lưu ý: tiến độ đầu đợt 178 ghi 14/29, nhưng các bài 20–22 (Phần 4), 23–26 (Phần 5), 27–29 (Phần 6) đã được đánh dấu hoàn thành trước đợt 179 (hiện tượng tự đánh dấu đã gặp ở các đợt 174–175, 177) nên không có tóm tắt chi tiết cho các bài này trong ghi chú. Trình phát đang dừng ở Bài 13 (6:14/8:20, tốc độ 2x) là vị trí xem dở từ trước.
- Khóa tiếp theo đề xuất: "Pivot Tables - Microsoft Excel Pivot Table and Data Analysis" (Logic Labs, đang 19%), "Excel - Microsoft Excel Course Beginner to Expert" (Web Oral, đang 56%) hoặc "Python Masterclass 2021" (Code Block, đang 45%).

## Đợt 179 (tiếp) — 30/11/2026: Bài 3–10 (Phần 1–2) + chứng chỉ

- 🎉 HOÀN THÀNH 100% — 29/29 bài, chứng chỉ UC-763a700c-c224-4cf2-9c89-42ebe981815b (ude.my/UC-763a700c-c224-4cf2-9c89-42ebe981815b, số tham chiếu 0004), ngày 30/11/2026, giảng viên Click Learning. File PDF đã tải và kiểm chứng bằng pdftotext: hidden_files/chung-chi-excel-data-analysis-bootcamp-UC-763a700c-c224-4cf2-9c89-42ebe981815b.pdf.

### Bài 3 — Entering and Editing Data (7 phút)
- Di chuyển ô bằng Tab (ngang) / Enter (dọc); sửa ô bằng double-click hoặc thanh công thức; dùng Fill Handle kéo để tạo chuỗi (tháng 1–12) hoặc sao chép dữ liệu; chèn/xóa hàng, cột bằng chuột phải; Undo/Redo (Ctrl+Z / Ctrl+Y hoặc Quick Access Toolbar).

### Bài 4 — Sorting and Filtering Data (7 phút)
- Sort A→Z / Z→A qua thẻ Data; Custom Sort để sắp xếp nhiều cấp (ví dụ: Region A→Z rồi Sales Amount nhỏ→lớn); Filter (Data > Filter) lọc theo giá trị cụ thể, Number Filters (ví dụ: Sales Amount > 500); xóa lọc/sắp xếp bằng Data > Clear.

### Bài 5 — Data Validation (9 phút)
- Data > Data Validation để kiểm soát dữ liệu nhập vào ô. List: tạo danh sách thả xuống (ví dụ: Yes, No). Whole number/Decimal: giới hạn khoảng (ví dụ: 1–100; nhập 0 sẽ báo lỗi). Date: giới hạn khoảng ngày (ví dụ: 01/01/2024–31/12/2024). Custom: quy tắc bằng công thức (ví dụ: =A1>10, giá trị ≤10 bị từ chối).

### Bài 6 — Removing Duplicates (5 phút)
- Cách 1 — Data > Remove Duplicates, chọn cột cần kiểm tra, Excel báo số bản trùng đã xóa và số giá trị duy nhất còn lại. Cách 2 — nhận diện trước bằng Home > Conditional Formatting > Highlight Cells Rules > Duplicate Values (tô màu, ví dụ: đỏ), xem lại rồi xóa thủ công.

### Bài 7 — Handling Missing Values (8 phút)
- Giá trị thiếu là ô trống, lỗi hoặc placeholder. Nhận diện bằng Conditional Formatting > New Rule > công thức (ISBLANK) để tô màu ô trống. Xử lý: xóa hàng thiếu bằng Filter; Find & Replace (Ctrl+H) thay ô trống bằng giá trị (ví dụ: 0); dùng hàm IF để điền giá trị thay thế; Power Query (Data > Get Data > From Table/Range) để lọc/xóa hàng trống.

### Bài 8 — Data Transformation Techniques (9 phút)
- Text to Columns (Data > Text to Columns: Delimited theo dấu phẩy/khoảng trắng hoặc Fixed width — tách họ tên thành First/Last name); Flash Fill (Ctrl+E — ví dụ: tách username khỏi email); Find & Replace (Ctrl+H, Replace All); Remove Duplicates; Power Query (Data > Get Data) để biến đổi nâng cao.

### Bài 9 — Structuring Data (8 phút)
- Nguyên tắc cấu trúc dữ liệu tốt: tiêu đề rõ ràng, duy nhất ở hàng 1; mỗi cột một kiểu dữ liệu nhất quán; tránh gộp ô, hàng/cột trống; dùng Format as Table (Home > Format as Table); dùng Data Validation (dropdown, định dạng ngày) để giữ nhất quán; chuẩn bị phân tích bằng Sort/Filter và PivotTable (Insert > PivotTable). Lỗi thường gặp: trộn kiểu dữ liệu trong một cột, để hàng/cột trống.

### Bài 10 — Using Text Functions (10 phút)
- LEFT (lấy N ký tự đầu), RIGHT (N ký tự cuối), MID (lấy từ vị trí chỉ định, ví dụ: 7 ký tự từ vị trí 6), LEN (đếm số ký tự), FIND (vị trí chuỗi con, phân biệt hoa/thường), SUBSTITUTE (thay văn bản cũ bằng văn bản mới, có số thứ tự), CONCATENATE/CONCAT (nối nhiều chuỗi, ví dụ: "Excel" + " " + "Functions").

## Chứng chỉ hoàn thành — 30/11/2026 (đợt quét Udemy 180)

- Đã hoàn thành 29/29 bài; đã bấm nhận chứng chỉ: mã UC-763a700c-c224-4cf2-9c89-42ebe981815b, tên Lê Niên, ngày 30/11/2026, số tham chiếu 0004.
- Trang chứng chỉ: https://www.udemy.com/certificate/UC-763a700c-c224-4cf2-9c89-42ebe981815b/
- File PDF đã kiểm chứng bằng pdftotext, lưu tại hidden_files/chung-chi-the-complete-microsoft-excel-data-analysis-bootcamp-UC-763a700c-c224-4cf2-9c89-42ebe981815b.pdf
