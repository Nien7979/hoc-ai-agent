# Pivot Tables: Microsoft Excel Pivot Table and Data Analysis (Logic Labs)

- Khóa học: https://www.udemy.com/course/pivot-tables-microsoft-excel-pivot-table-and-data-analysis/
- Giảng viên: Logic Labs — 27 bài, 7,5 giờ. Đăng ký 18/11/2026 (mã E85CF3EEEFFF1811D91E, giá gốc 399.000₫ → 0₫).
- Tiến độ: 27/27 bài (100%) — HOÀN THÀNH KHÓA ngày 01/12/2026 (đợt quét Udemy 190). Udemy hiện "Chúc mừng bạn đã hoàn thành khóa học!" và chứng chỉ hoàn thành đã có (chưa tải chứng chỉ, chưa để lại xếp hạng). Bài 1–5 đã hoàn thành ở các đợt trước, chưa có tóm tắt chi tiết.

## Bài 9 — Custom Number Formatting (20:38)

- Định dạng số tùy chỉnh qua hộp thoại Format Cells (Ctrl+1): dùng mã như `#, "kg"` để hiển thị đơn vị mà vẫn giữ giá trị số để tính SUM.
- `0000` hiển thị số 0 không đáng kể; `?` căn thập phân; `0,"K"` rút gọn nghìn/triệu; tiền tệ; số âm theo từng đoạn cách nhau bằng dấu chấm phẩy; ký tự lặp `*`; định dạng ngày/giờ.

## Bài 10 — Summarizing Values (8:14)

- Tạo PivotTable (Insert → PivotTable), kéo trường vào Rows/Columns/Filters/Values.
- Chuột phải vào trường giá trị → Value Field Settings → "Summarize Values By" để đổi từ Sum mặc định sang Average, Max, Min, Count...

## Bài 11 — Show Values As (9:48)

- Hiển thị giá trị dưới dạng % of Grand Total, % of Column Total, % of Row Total hoặc % của một Base Field/Item; chọn No Calculation để trở về giá trị thường.

## Bài 12 — Advanced Sorting (8:57)

- Thứ tự sort mặc định: Số → Văn bản (kể cả chuỗi rỗng) → FALSE → TRUE → Lỗi → Ô trống luôn ở cuối.
- Hộp thoại Sort (tab Data) cho phép sort nhiều cấp, sort theo giá trị số, theo màu ô/màu chữ, theo Custom List, phân biệt chữ hoa/thường.

## Bài 13 — Advanced Filtering (10:27)

- Lọc cơ bản (Data → Filter hoặc Ctrl+Shift+L) và Advanced Filter với vùng tiêu chí riêng: lọc nhiều tiêu chí (ví dụ Customer Type = Public và Product Category = Power), ký tự đại diện * và ? (ví dụ chứa chữ "C" → Cartoon, Clothing), điều kiện số (Revenue > 300).
- Lưu ý: video bài này lúc đầu báo "Unable to play media" rồi tự tải lại và phát bình thường ở 2x.

## Bài 14 — Inserting and Formatting Slicers (8:27)

- Chèn Slicer từ PivotTable Analyze → Insert Slicer, chọn trường (Country, Customer Type) để lọc trực quan bằng cách nhấn vào ô slicer (chọn nhiều bằng Multi-Select).
- Định dạng qua tab Slicer — chọn Slicer Style có sẵn hoặc tạo New Slicer Style (đặt tên, đổi font, cỡ chữ, màu nền/viền, màu mục đang chọn).

## Tiến độ sau đợt 182 (30/11/2026)

- Bài 9–14 đã được đánh dấu hoàn thành trong đợt này (đã xem video 2x + transcript ở đợt 181). Bài 15 đã học xong ở tốc độ 2x kèm transcript và được đánh dấu hoàn thành. Tiến độ Udemy hiện 15/27.
- Bài tiếp theo: Bài 16 — Connecting Slicers to Multiple PivotTables (12 phút).

## Bài 15 — Inserting and Formatting Timelines (11 phút)

- Timeline là công cụ lọc theo thời gian của PivotTable, tương tự Slicer nhưng dành riêng cho trường ngày tháng, giúp lọc và tương tác với dữ liệu theo từng khoảng thời gian.
- Chuẩn bị dữ liệu gồm Order number (mã đơn), Date (ngày đặt hàng), Product number, Region, Cities, Quantity, Total Price; chuyển dữ liệu thành bảng bằng Ctrl+T.
- Chèn PivotTable (Insert → PivotTable, chọn sheet hiện tại hoặc sheet mới); đưa Product Name vào Rows (hoặc Filters), Region/City và Quantity, Total Price (Sum) vào Values.
- Chèn Slicer trước (ví dụ theo Product Name, City) để lọc nhanh, có thể chọn nhiều mục cùng lúc (multi-select).
- Chèn Timeline: chọn PivotTable rồi vào thẻ PivotTable Analyze → nhóm Filter → Insert Timeline, chọn trường ngày (Order Date); Timeline hiện ra với các năm (trong ví dụ: 2017, 2018, 2020, 2021, 2022).
- Sử dụng: bấm vào một năm để lọc PivotTable theo năm đó; kéo dãn/thu hẹp tay cầm hai đầu để chọn một khoảng thời gian; đổi mức thời gian (Time Level) sang Quarters (theo quý), Months (theo tháng) hoặc Days (theo ngày) để lọc theo quý/tháng/ngày.
- Định dạng/tùy chỉnh: dùng thẻ Timeline Tools/Options để đổi kiểu Timeline (Timeline Styles), ẩn/hiện Header, ẩn/hiện Selection Label (nhãn mức thời gian); bấm nút Clear Filter (biểu tượng xóa lọc) để xóa lựa chọn trên Timeline và khôi phục toàn bộ dữ liệu.
- Gỡ Timeline: bấm chuột phải vào Timeline rồi chọn Remove Timeline; nhấn Ctrl+Z để hoàn tác và khôi phục lại.
- Kết luận của bài: thêm Timeline giúp tăng cường đáng kể khả năng phân tích dữ liệu — cách nhanh và trực quan để lọc, xem dữ liệu theo từng khoảng thời gian cụ thể.

## Áp dụng

- Dùng Timeline để lọc báo cáo doanh thu/hoa hồng theo tháng/quý khi đối soát deal Shopee; kết hợp Slicer (theo kênh/sản phẩm) + Timeline (theo thời gian) trong cùng một dashboard PivotTable.

## Bài 6 — Grouping and Ungrouping (9 phút)

- Nhóm (Group) giúp thu gọn/mở rộng các hàng/cột liên quan trong PivotTable, tiện khi làm việc với tập dữ liệu lớn.
- Thao tác: tab Data → nhóm Outline → Group (hoặc Auto Outline).
- Có thể nhóm nhiều cấp (theo ngày, chi nhánh, danh mục, loại khách hàng...) để xem chi tiết mà vẫn giữ cấu trúc tổng thể.
- Bỏ nhóm bằng Ungroup (chọn hàng/cột) hoặc Clear Outline để xóa toàn bộ; dùng phím tắt để nhóm/bỏ nhóm nhanh.
- Tránh lồng nhóm quá nhiều cấp vì khó quản lý.

## Bài 7 — Formatting Error Values and Empty Cells (11 phút)

- Nhận diện lỗi #DIV/0!, #N/A, #VALUE! (thường do chia cho 0, nhập sai, công thức sai); tô màu để lỗi dễ thấy.
- Vào PivotTable Options → Layout & Format, tick "For error values show:" và "For empty cells show:" rồi điền 0 để thay lỗi/ô trống bằng 0.
- Tắt Grand Total trong Totals & Filters nếu không cần (hoặc tự tính bằng hàm SUM).
- Dùng Data → Refresh All để cập nhật PivotTable khi dữ liệu nguồn thay đổi.

## Bài 8 — PivotTable Styles (12 phút)

- Tạo PivotTable qua Insert → PivotTable, chọn vùng dữ liệu, đặt ở sheet mới hoặc vị trí có sẵn; kéo thả trường vào Filters/Columns/Rows/Values; lọc nhiều mục cùng lúc.
- Đổi cách tổng hợp qua Value Field Settings → Summarize Values By (Sum, Average, Count, Min, Max).
- Đổi giao diện qua tab Design → PivotTable Styles; có thể tạo kiểu riêng (New PivotTable Style) với định dạng từng thành phần (tiêu đề, hàng xen kẽ...) và lưu lại dùng cho lần sau.

## Áp dụng

- Dùng Group/Ungroup để thu gọn báo cáo doanh thu theo tháng/chi nhánh khi đối soát deal Shopee; thay lỗi #DIV/0! bằng 0 trong bảng tính hoa hồng để PivotTable không vỡ; lưu một PivotTable Style riêng cho báo cáo doanh thu/hoa hồng dùng lại mỗi tuần.


## Tiến độ sau đợt 183 (30/11/2026)

- Bài 16 đã học xong ở tốc độ 2x kèm transcript và được đánh dấu hoàn thành. Tiến độ Udemy hiện 16/27.
- Bài tiếp theo: Bài 17 — Use Pivot Tables and Slicers on Protected Worksheets (10 phút).

## Bài 16 — Connecting Slicers to Multiple PivotTables (11:58)

- Ý chính: một Slicer có thể điều khiển nhiều PivotTable cùng lúc — bấm một lần là mọi PivotTable được nối cùng lọc theo, giúp khám phá và trình bày dữ liệu hiệu quả, trực quan hơn.
- Chuẩn bị dữ liệu: bảng mẫu (Table 14) gồm Order ID, Order Date, Product Name, Region, City, Quantity, Total Price.
- Tạo PivotTable thứ nhất: Insert → PivotTable → hộp thoại Create PivotTable (đã chọn sẵn Table 14) → chọn New Worksheet (hoặc Existing Worksheet + Location) → OK → kéo Product Name và Region vào Rows, Quantity/Total Price vào Values → Sum of Quantity, Sum of Total Price, Grand Total. Có thể đổi kiểu tổng hợp Values từ Sum sang Average, Count, Min, Max hoặc dạng phần trăm.
- Tạo PivotTable thứ hai: làm lại y hệt (Existing Worksheet + Location), ví dụ bảng theo City (City ở Rows).
- Chèn Slicer: bấm vào trong một PivotTable thì mới hiện tab ngữ cảnh PivotTable Analyze (bấm ra ngoài tab biến mất) → PivotTable Analyze → Insert Slicer → tick Region và City → OK. Kéo để chỉnh kích thước/tùy biến slicer.
- Vấn đề: mặc định mỗi slicer CHỈ lọc PivotTable mà nó được tạo ra — bấm thử Region/City (kể cả multi-select chọn nhiều thành phố) chỉ PivotTable đầu thay đổi, bảng còn lại không đổi.
- Cách nối — Report Connections (mấu chốt của bài): chuột phải lên slicer → Report Connections (cũng có trên tab Slicer) → hộp thoại liệt kê các PivotTable (PivotTable7, PivotTable8, PivotTable11…) → tick thêm PivotTable cần nối → OK. Từ đó bấm slicer lọc đồng thời tất cả PivotTable đã nối.
- Ví dụ PivotTable thứ ba: Insert → PivotTable → Existing Worksheet → Order Date vào Rows (hiển thị theo năm), Quantity vào Values. Bảng này ban đầu chưa nối — lại chuột phải slicer → Report Connections → tick để nối, lúc này slicer nối cả ba PivotTable.
- Slicer thứ hai theo Order Date/Năm: PivotTable Analyze → Insert Slicer → tick Order Date → slicer hiện các năm (2018, 2020…). Ban đầu bấm 2020 chỉ đổi một bảng; sửa bằng Report Connections → tick thêm PivotTable7 rồi PivotTable8 → OK → slicer Năm lọc được tất cả các PivotTable; dùng multi-select để chọn nhiều năm cùng lúc.
- Kết bài: có thể nối mọi slicer với mọi PivotTable — một cú bấm lọc đồng bộ toàn bộ bảng.

## Áp dụng

- Khi làm dashboard báo cáo doanh thu/hoa hồng: tạo nhiều PivotTable (theo sản phẩm, theo kênh, theo tháng) rồi nối chung một Slicer (theo kênh/sản phẩm) và một Slicer năm/tháng qua Report Connections, để một cú bấm lọc đồng bộ toàn bộ dashboard. Nhớ: mỗi slicer phải nối riêng — quên bước này thì slicer chỉ lọc đúng một bảng của nó.


## Tiến độ sau đợt 184 (30/11/2026)

- Bài 17 đã học xong (xem lại toàn bộ ở tốc độ 2x kèm transcript; thực ra bài này đã được đánh dấu hoàn thành từ trước phiên này). Tiến độ Udemy hiện 17/27 (63%).
- Bài tiếp theo: Bài 18 — Creating a Calculated Field (9:29) — video đã tự chạy tới 6:35 rồi tạm dừng, học nốt từ 6:35.

## Bài 17 — Use Pivot Tables and Slicers on Protected Worksheets (9:47)

- Ôn nhanh: PivotTable giúp tóm tắt và phân tích dữ liệu chỉ với vài cú nhấp chuột.
- Tạo PivotTable từ bảng dữ liệu chưa bảo vệ, đặt sang sheet mới; kéo trường vào vùng Rows/Values (ví dụ: tên nhân viên, thành phố, vùng/Region) để xem tổng theo từng nhóm.
- Chèn Slicer (Insert > Slicer): chọn trường cần lọc (ví dụ Region) để lọc PivotTable nhanh bằng một cú bấm, thay cho bộ lọc thủ công.
- Vấn đề: sau khi Protect Sheet (Review > Protect Sheet) thì PivotTable vẫn thao tác được, nhưng Slicer bị khóa, bấm vào không lọc được.
- Cách xử lý (mấu chốt của bài): Unprotect Sheet → chọn Slicer → chuột phải, chọn Size and Properties (Format Slicer) → tab Properties → bỏ chọn "Locked" → Protect Sheet lại (có thể đặt mật khẩu). Khi đó Slicer vẫn bấm/lọc bình thường dù sheet đã khóa, còn dữ liệu gốc thì không sửa được (cố sửa sẽ hiện cảnh báo, muốn sửa phải nhập mật khẩu để unprotect).
- Mẹo cuối bài: nhớ mật khẩu khi protect sheet; chỉ bảo vệ đúng những phần cần thiết; giữ nguồn dữ liệu luôn sẵn sàng để dùng Refresh cập nhật PivotTable/Slicer khi dữ liệu thay đổi.
- Kết luận: có thể dùng đồng thời PivotTable và Slicer ngay cả trên worksheet đã được bảo vệ.

## Áp dụng

- Khi gửi báo cáo doanh thu/hoa hồng đã khóa sheet cho người khác xem: bỏ tick "Locked" cho Slicer trước khi Protect Sheet để người nhận vẫn lọc được theo kênh/tháng mà không sửa được số liệu gốc.

## Tiến độ sau đợt 185 (30/11/2026)

- Bài 18 đã học xong (xem tiếp từ 6:34 đến hết bài 9:29 ở tốc độ 2x; Udemy đánh dấu hoàn thành). Tiến độ Udemy hiện 18/27 (67%).
- Bài tiếp theo: Bài 19 — Creating a Calculated Item (8:48) — video đã tự chạy tới ~4:44 rồi dừng, học nốt từ ~4:44.

## Bài 18 — Creating a Calculated Field (9:29)

- Calculated field là gì: một trường mới do mình tự tạo ngay trong PivotTable, được tính toán từ các trường đã có trong dữ liệu nguồn — không có sẵn trong bảng gốc và không thêm cột vào dữ liệu nguồn. Trường mới xuất hiện trong danh sách PivotTable Fields và có thể kéo vào vùng Values như mọi trường khác; giá trị được tính lại cho từng hàng (từng nhân viên) và cho dòng Grand Total. Rất hữu ích khi cần các phép tính tùy chỉnh, ví dụ trong báo cáo ngân sách, báo cáo doanh số hay phân tích dữ liệu.
- Cách tạo (ví dụ trong bài — bảng doanh số theo quý Q1–Q4 của từng nhân viên bán hàng): (1) Tạo PivotTable trước: Insert > PivotTable, chọn bảng/vùng dữ liệu, kéo Salesperson vào Rows và các quý Q1–Q4 vào Values. (2) Bấm vào trong PivotTable, mở thẻ PivotTable Analyze, trong nhóm Calculations chọn Fields, Items & Sets > Calculated Field. (3) Trong hộp thoại Insert Calculated Field: đặt Name (ví dụ "Sum of sales"), nhập công thức bắt đầu bằng dấu "=", dùng nút Insert Field để chèn tên trường vào công thức (tránh gõ sai tên), rồi bấm Add và OK. (4) Trường mới hiện trong PivotTable Fields — kéo nó vào Values là xong.
- Các ví dụ trong bài: "Sum of sales" = Q1+Q2+Q3+Q4 (ví dụ một nhân viên có tổng 170); "Commission of sum" = Sum of sales × một tỷ lệ phần trăm (trên màn hình: tổng 170 → hoa hồng 0,085); "Total amount" = Sum of sales + Commission of sum (170 + 0,085 = 170,085).
- Lưu ý quan trọng: công thức của calculated field luôn bắt đầu bằng "=" và dùng tên trường (nên chèn bằng nút Insert Field); một calculated field có thể tham chiếu tới một calculated field khác (như ví dụ Total amount dùng lại Sum of sales và Commission of sum); giá trị tự động tính lại theo từng hàng và tổng cộng, nên chỉ cần định nghĩa một lần là dùng được cho toàn bộ PivotTable.

## Áp dụng

- Khi làm báo cáo doanh số/hoa hồng: thay vì thêm cột phụ vào dữ liệu nguồn, tạo Calculated Field ngay trong PivotTable (ví dụ "Tổng doanh số" = Q1+Q2+Q3+Q4, "Hoa hồng" = Tổng × tỷ lệ, "Tổng nhận" = Tổng + Hoa hồng) để báo cáo tự tính lại khi lọc theo nhân viên/kênh/tháng.

## Tiến độ sau đợt 186 (30/11/2026)

- Bài 19 đã học xong (xem tiếp từ ~4:44 đến hết bài 8:48 ở tốc độ 2x kèm transcript; Udemy đánh dấu hoàn thành). Bài 20 học trọn bài ở tốc độ 2x kèm transcript, đã đánh dấu hoàn thành. Bài 21 cũng được đánh dấu hoàn thành do Udemy tự phát tiếp sau Bài 20 (không tạm dừng kịp vì nút tạm dừng bị lớp phủ video che) — đã xem hết nội dung và dừng video ngay sau đó. Tiến độ Udemy hiện 21/27 (78%).
- Bài tiếp theo: Bài 22 — Creating a Pivot Chart.

## Bài 19 — Creating a Calculated Item (8:48)

- Calculated item là gì: một mục mới do mình tự tạo ngay trong một trường (field) của PivotTable, được tính từ các item đã có trong trường đó — khác calculated field (tạo trường mới), calculated item tạo mục mới trong cùng một trường. Mục mới xuất hiện cùng các item gốc trong pivot và trong danh sách field.
- Cách tạo (ví dụ trong bài — trường trạng thái đơn hàng có các item Backorder, Cancelled, Pending, Shipped): (1) Bấm vào trong PivotTable, mở thẻ PivotTable Analyze → Fields, Items & Sets → Calculated Item. (2) Trong hộp thoại: chọn Field cần thêm item, đặt Name cho item mới, nhập công thức bắt đầu bằng "=" (ví dụ = Backorder + Pending + Shipped) — dùng double-click từng item trong danh sách Items để chèn vào công thức, tránh gõ sai tên. (3) Kiểm tra lại công thức trước khi bấm OK.
- Thêm/sửa/xóa calculated item cũng qua Fields, Items & Sets; có thể chọn nhiều item cùng lúc để lọc (ví dụ chọn Cancelled + item mới tạo).

## Áp dụng

- Khi làm báo cáo đơn hàng/doanh thu theo trạng thái: tạo calculated item gộp nhiều trạng thái thành một nhóm (ví dụ "Đang xử lý" = Backorder + Pending + Shipped) để xem tổng nhanh mà không cần sửa dữ liệu nguồn hay thêm cột phụ.

## Bài 20 — PivotTable Calculated Items and Solve Order (12:59)

- Tạo thêm calculated item theo vùng (Region), ví dụ NorthEast = North + East và WestSouth = West + South, cùng cách làm như Bài 19 (PivotTable Analyze → Fields, Items & Sets → Calculated Item).
- Định dạng giá trị của item mới: dạng Số hoặc Phần trăm (Home → Number, bỏ chữ số thập phân); chuyển về General khi cần xem lại số gốc.
- Solve Order (Fields, Items & Sets → Solve Order): khi một ô chịu tác động của từ hai calculated item trở lên, giá trị được quyết định bởi công thức đứng CUỐI trong thứ tự — dùng Move Up/Move Down để đổi thứ tự rồi Refresh pivot để thấy kết quả thay đổi. Có thể hiển thị giá trị dạng phần trăm của tổng.

## Áp dụng

- Khi báo cáo có nhiều nhóm gộp chồng nhau (ví dụ nhóm vùng + nhóm trạng thái cùng tác động một ô tổng): kiểm tra Solve Order trước khi chốt số, vì thứ tự công thức quyết định kết quả cuối cùng — đổi thứ tự rồi Refresh để đối chiếu.

## Bài 21 — GETPIVOTDATA (9:35)

- Hàm GETPIVOTDATA trích dữ liệu cụ thể từ pivot table; các đối số chính: data_field (tên trường dữ liệu cần lấy), pivot_table (tham chiếu tới pivot), rồi các cặp field/item để xác định đúng ô cần lấy.
- Cách dùng nhanh: gõ "=" rồi click vào ô số liệu trong pivot để Excel tự sinh công thức GETPIVOTDATA; sau đó thay các tham chiếu cố định (tên sản phẩm, quốc gia...) bằng ô dropdown Data Validation để tra cứu động theo lựa chọn, không cần VLOOKUP.

## Áp dụng

- Khi làm dashboard tra cứu doanh số theo sản phẩm/kênh/tháng: dùng GETPIVOTDATA + dropdown Data Validation để ô kết quả tự đổi theo lựa chọn, thay vì viết VLOOKUP dò bảng pivot (dễ sai khi pivot đổi hình dạng sau Refresh).

## Tiến độ sau đợt 187 (01/12/2026)

- Bài 22 đã học xong (video 11:39, xem trọn bài ở tốc độ 2x kèm transcript; video tiếp tục từ 1:14 đã xem dở từ trước; Udemy đánh dấu hoàn thành "Đã hoàn thành 22 trên tổng số 27"). Tiến độ Udemy hiện 22/27 (81,5%). Lưu ý: sau Bài 22, Udemy tự phát Bài 23 "Dynamic Chart Titles" (10:23) — video chạy tới ~8:57/10:23 (~86%) rồi dừng bằng cách điều hướng về My Learning; My Learning hiện Pivot Tables 85% (23/27 = 85,2%) nên KHÔNG CHẮC Bài 23 có được tính hoàn thành không — kiểm tra lại trạng thái Bài 23 trong lần học sau.
- Bài tiếp theo: kiểm tra Bài 23 "Dynamic Chart Titles", rồi học Bài 24.

## Bài 22 — Creating a Pivot Chart (11:39)

- Chuẩn bị dữ liệu: có tiêu đề cột, không có hàng trống (dữ liệu bán hàng mẫu: cửa hàng, quốc gia, vùng, mặt hàng, nhân viên bán, giá niêm yết, giá thực tế, chiết khấu).
- Pivot Chart phải có Pivot Table trước: bấm vào bảng → Insert → PivotTable → chọn vùng dữ liệu → đặt ở sheet mới hoặc sheet hiện có → OK → khung PivotTable Fields.
- Chèn PivotChart: chọn loại biểu đồ (Clustered Column, Stacked Column, 100% Stacked Column, 3D Clustered Column, Line, Pie, Bar, Area...). Biểu đồ ban đầu trống cho tới khi kéo trường vào: Region → Axis (hàng), Actual Price / List Price → Values.
- Đổi cách tính bằng chuột phải → Value Field Settings (Sum → Average, % tổng...). Đổi loại biểu đồ trực tiếp (Line thể hiện Average Actual Price vs Average List Price bằng 2 màu khác nhau). Thêm Discount.
- Lọc theo Region/Country bằng nút lọc trên biểu đồ hoặc Field List.
- Tùy chỉnh bằng tab Design → Chart Styles, Change Colors; nhãn dữ liệu (outside end, center, best fit, data callout) và bảng dữ liệu; đổi tiêu đề biểu đồ bằng cách bấm vào tiêu đề.
- Ưu điểm lớn là tính tương tác — lọc/drill-down ngay lập tức; khi dữ liệu nguồn đổi thì Data → Refresh All để cập nhật; thử nghiệm nhiều loại biểu đồ/tùy chọn.

## Áp dụng

- Khi làm dashboard doanh số theo vùng/sản phẩm: dựng PivotTable rồi chèn PivotChart (Clustered Column cho tổng, Line cho so sánh giá trung bình), kéo trường vào Axis/Values, dùng Value Field Settings đổi Sum → Average khi cần, lọc nhanh bằng nút lọc trên biểu đồ; đổi dữ liệu nguồn thì Refresh All để biểu đồ cập nhật theo.

## Tiến độ sau đợt 188 (01/12/2026)

- Bài 23 "Dynamic Chart Titles" (10:23): ĐÃ HOÀN THÀNH — ô tick "Đã hoàn thành" trong trình phát; đợt trước xem tới ~8:57/10:23 (~86%), đợt này nghe lại toàn bộ bài ở tốc độ 2x để tóm tắt. Tiến độ 23/27 (85%).
- Bài 24 "Creating an Interactive Dashboard" (16:48): học trọn vẹn trong đợt này ở tốc độ 2x (từ 0:45 tới cuối video), hệ thống hiện "Creating an Interactive Dashboard đã được đánh dấu là hoàn thành." Tiến độ 24/27 (89%) — My Learning hiện "Hoàn thành 89%".
- Lưu ý: sau Bài 24, bảng hỏi xếp hạng hiện lên — đã bấm "Hỏi tôi sau" (không đánh giá); trình phát tự chuyển sang Bài 25 "Creating a Pivot table Dashboard" nhưng KHÔNG phát (0:00, đã tạm dừng) — không học bài ngoài kế hoạch. Sau khi Bài 23 kết thúc, video tự phát tiếp Bài 24 và phát lại tới 3:34 trước khi tạm dừng — Bài 24 vốn đã hoàn thành nên không tính là học thêm bài mới.
- Bài tiếp theo: Bài 25 "Creating a Pivot table Dashboard".

## Bài 23 — Dynamic Chart Titles (10:23)

- Mục đích: tiêu đề biểu đồ tự động cập nhật theo dữ liệu/lựa chọn Slicer, không phải sửa tay — rất hữu ích cho báo cáo/bài thuyết trình cập nhật thường xuyên.
- Dữ liệu mẫu: danh sách tên (Salesperson) + Quantity, có thêm cột "First letter" (chữ cái đầu của tên).
- Các bước: (1) Chọn dữ liệu → Insert → PivotTable → New Worksheet; đưa "First letter" vào Rows, Quantity vào Values. (2) PivotTable Analyze → Insert Slicer → chọn trường "First letter"; Slicer cho chọn nhiều (Ctrl), nút Clear Filter để reset; lọc (ví dụ C, D, E… hoặc G, J, K) thì PivotTable cập nhật theo. (3) Từ PivotTable tạo PivotChart: PivotTable Analyze → PivotChart → Bar chart → OK; tiêu đề mặc định của PivotChart là tĩnh, không phản ánh lựa chọn Slicer. (4) Làm tiêu đề động: tạo PivotTable phụ chỉ chứa các chữ cái, bỏ Grand Total (Remove Grand Total), dùng công thức TEXTJOIN để nối các chữ cái đang được chọn: =TEXTJOIN(", ", TRUE, <vùng các chữ cái>) — dấu phân cách ", ", bỏ qua ô trống (TRUE). (5) Nối tiêu đề biểu đồ với ô kết quả: bấm vào tiêu đề biểu đồ, gõ dấu = trên thanh công thức rồi bấm vào ô chứa công thức (có thể thêm chữ "Name that begins with " trước TEXTJOIN), ví dụ tiêu đề thành "Name that begins with C,D,E,F,G,I,J,K,L,M,N"; đổi lựa chọn Slicer thì tiêu đề đổi theo ngay. (6) Định dạng: đổi kiểu/màu biểu đồ trong tab Chart Design.
- Thao tác/công thức quan trọng: Insert Slicer; PivotChart (Bar); Remove Grand Total; TEXTJOIN(", ", TRUE, vùng); liên kết tiêu đề biểu đồ với ô bằng dấu = trên thanh công thức.

## Bài 24 — Creating an Interactive Dashboard (16:48)

- Mục đích: xây dựng dashboard tương tác từ một bảng dữ liệu bán hàng (Country, Region, Date, Items, Salesperson, Units Sold, Total Sales, Operating Profit, Operating Margin).
- Bố cục dashboard mẫu: 3 Slicer (Date, Country, Region) ở trên; bản đồ thế giới (Filled Map) thể hiện Sum of Units Sold theo quốc gia; biểu đồ cột TOTAL theo tháng (Jan–Jun); 4 ô KPI: Sum of Units Sold 363.400; Sum of Total Sales 1.882.802,5; Sum of Operating Profit 686.603,75; Average of Operating Margin 35%.
- Các bước: (1) Tạo sheet mới cho dashboard. (2) PivotTable 1 từ bảng dữ liệu (Insert → PivotTable → New Worksheet): đưa Units Sold, Total Sales, Operating Profit vào Values; Operating Margin đổi thành Average qua Value Field Settings → Average, định dạng % — đây là nguồn cho các ô KPI. (3) PivotTable 2 (Existing Worksheet): Country vào Rows, Total Sales vào Values → chọn dữ liệu → Insert → Maps (Filled Map) → copy/paste bản đồ sang sheet dashboard. (4) Ô KPI: dùng công thức = trỏ trực tiếp tới ô trong PivotTable (ví dụ =<ô Sum of Units Sold>) để KPI tự cập nhật khi PivotTable thay đổi; Average Operating Margin định dạng %. (5) PivotTable 3: Items vào Rows, Units Sold vào Values → PivotChart (Column) → copy/paste vào dashboard; tiêu đề biểu đồ dùng kỹ thuật tiêu đề động ở Bài 23 ("Sum of Total Sales"/"Sum of Units Sold"). (6) Slicer: từ PivotTable, Insert Slicer (Salesperson, Items, Country…) → copy Slicer sang sheet dashboard. Mặc định một Slicer chỉ lọc PivotTable của chính nó; để liên kết tất cả: bấm phải vào Slicer → Report Connections (PivotTable Connections) → tích chọn tất cả PivotTable → OK; lặp lại cho từng Slicer. Sau khi liên kết, chọn Salesperson/Item/Country/Date thì bản đồ, biểu đồ cột và KPI cùng cập nhật. (7) Tùy chỉnh: đổi kiểu Slicer (tab Slicer → các style), đổi thiết kế/nhãn dữ liệu và bảng màu của bản đồ (Chart Design, data labels, continuous colors).
- Thao tác/công thức quan trọng: Insert PivotTable (New/Existing Worksheet); Value Field Settings → Average + định dạng %; Insert → Maps (Filled Map); PivotChart (Column); công thức = liên kết ô KPI tới PivotTable; Insert Slicer; Report Connections để nối Slicer với mọi PivotTable; đổi Slicer style.

## Áp dụng (Bài 23–24)

- Khi làm dashboard doanh số: dùng TEXTJOIN + liên kết tiêu đề biểu đồ bằng dấu = để tiêu đề tự đổi theo Slicer; dùng Filled Map cho dữ liệu theo quốc gia; KPI trỏ thẳng vào ô PivotTable bằng công thức = để tự cập nhật; nhớ Report Connections cho mọi Slicer để một lựa chọn lọc toàn bộ dashboard.

## Tiến độ sau đợt 189 (01/12/2026)

- Bài 23 "Dynamic Chart Titles" (10:23): ĐÃ CÓ DẤU HOÀN THÀNH — xác nhận checkbox đã tick trong mục nội dung khóa học (đợt 188 nghe lại toàn bộ nay đã được ghi nhận).
- Bài 25 "Creating a Pivot table Dashboard" (13:33): học trọn bài ở tốc độ 2x kèm transcript, Udemy hiện "Creating a Pivot table Dashboard đã được đánh dấu là hoàn thành." Tiến độ 24/27 (89%) → 25/27 (93%) — xác nhận trên My Learning cuối phiên.
- Lưu ý: sau Bài 25, Udemy tự phát sang Bài 26 "Advanced Pivot Table Techniques" (24 phút) — phát được khoảng 5 phút ở tốc độ 2x rồi dừng bằng cách quay về My Learning; Bài 26 CHƯA tính là đã học. Bài tiếp theo: Bài 26, rồi Bài 27 "Top 25 Advanced Pivot Table Tips & Tricks" (31 phút) là bài cuối khóa.

## Bài 25 — Creating a Pivot table Dashboard (13:33)

- Mục đích: xây một dashboard hoàn chỉnh từ dữ liệu bán lẻ gồm các trường Region (khu vực), Retailer (nhà bán lẻ), Customer (khách hàng), Country (quốc gia), Revenue (doanh thu) và Profit (lợi nhuận), để "cắt lát" dữ liệu theo nhiều chiều và rút ra insight.
- Các bước: (1) Chuẩn bị dữ liệu: dữ liệu phải sạch và có tổ chức; bấm vào vùng dữ liệu, vào Insert → PivotTable, chọn New Worksheet (đặt PivotTable ở sheet mới). (2) PivotTable và PivotChart đầu tiên: kéo trường cần phân tích vào PivotTable (ví dụ: doanh thu theo tháng/quý); rồi Insert → PivotChart, chọn biểu đồ cột (Column Chart), tùy chỉnh màu sắc và kích thước; copy–paste biểu đồ sang một sheet riêng đặt tên là "Dashboard". (3) Thêm biểu đồ thứ hai và thứ ba: tạo PivotChart dạng Bar Chart theo Customer Name + Profit; tạo thêm PivotTable theo Date + Revenue; copy–paste tất cả vào sheet Dashboard. (4) Biểu đồ đường: tạo thêm PivotChart dạng Line Chart theo Region + Profit theo quý, đưa vào dashboard. (5) Chèn Slicer: chuột phải vào PivotTable → Insert Slicer (hoặc Insert → Slicer), chọn các trường Retailer, Region, Date/Month, Year; có thể chỉnh số cột hiển thị (ví dụ 3 cột), đổi kiểu (style) và kích thước cho gọn. (6) Chèn Timeline: Insert Timeline cho trường ngày để lọc dữ liệu theo khoảng thời gian (năm/tháng) bằng thanh trượt thời gian. (7) Liên kết tất cả (quan trọng nhất): lúc đầu mỗi Slicer/Timeline chỉ lọc đúng biểu đồ của nó. Chuột phải vào Slicer → Report Connections → tick chọn TẤT CẢ các PivotTable (làm tương tự với Timeline). Sau khi nối, một thao tác lọc — ví dụ chọn năm 2022, chọn một tháng, chọn khu vực Midwest, chọn một nhà bán lẻ — sẽ cập nhật đồng loạt toàn bộ dashboard. (8) Hoàn thiện dashboard: đặt tiêu đề có ý nghĩa, phản ánh đúng nội dung phân tích; sắp xếp các thành phần gọn gàng trên một sheet; dùng bảng màu và phông chữ nhất quán với ngữ cảnh dữ liệu. Giảng viên khuyên tiếp tục thử nghiệm và tinh chỉnh thiết kế cho phù hợp nhu cầu.
- Mẹo/khái niệm chính: PivotChart luôn gắn với một PivotTable nguồn; Slicer và Timeline là "bộ lọc trực quan" dùng chung; Report Connections là cầu nối để một bộ lọc điều khiển nhiều PivotTable/PivotChart cùng lúc — không nối thì dashboard chỉ là tập hợp biểu đồ rời rạc.

## Áp dụng (Bài 25)

- Khi làm dashboard doanh số bán lẻ: thêm Timeline bên cạnh Slicer để lọc nhanh theo năm/tháng; dùng Line Chart theo Region + Profit theo quý để thấy xu hướng; luôn kiểm tra Report Connections cho cả Slicer lẫn Timeline trước khi coi dashboard là xong — một bộ lọc chưa nối sẽ khiến dashboard cập nhật lệch nhau.

## Tiến độ sau đợt 190 (01/12/2026) — HOÀN THÀNH KHÓA

- Bài 26 "Advanced Pivot Table Techniques" (24 phút) và Bài 27 "Top 25 Advanced Pivot Table Tips & Tricks" (31 phút): học trọn bài ở tốc độ 2x kèm transcript, Udemy đánh dấu hoàn thành từng bài. Tiến độ 25/27 (93%) → 27/27 (100%). Udemy hiện "Chúc mừng bạn đã hoàn thành khóa học!" và "Chứng chỉ hoàn thành khóa học của bạn hiện đã có." (chưa tải chứng chỉ, chưa để lại xếp hạng).

## Bài 26 — Advanced Pivot Table Techniques (24:00)

- Dữ liệu mẫu: Country, Region, Date, Item, Salesperson, List Price, Actual Price.
- Tạo PivotTable: Insert → PivotTable, chọn New Worksheet; chỉnh bố cục Field Sections and Area Sections side by side; sắp xếp trường A–Z hoặc theo thứ tự nguồn dữ liệu.
- Kéo Region vào Rows, List Price + Actual Price vào Values → Sum of List Price, Sum of Actual Price.
- Show Report Filter Pages: PivotTable Analyze → Options → Show Report Filter Pages — tạo 1 sheet cho mỗi giá trị bộ lọc (ví dụ mỗi Country) chỉ bằng 1 cú nhấp.
- Drill-down: double-click vào ô giá trị để xem các dòng dữ liệu gốc — Excel tạo sheet mới (ví dụ tổng List Price của Australia là 850).
- Data Bars trong PivotTable: chọn vùng giá trị → Home → Conditional Formatting → Data Bars → More Rules; áp dụng cho "All cells showing Sum of Actual Price"; chọn "Show Bar Only" để chỉ hiện thanh, không hiện số; gỡ qua Value Field Settings.
- Calculated Field: PivotTable Analyze → Fields, Items & Sets → Calculated Field; đặt tên và công thức, ví dụ cộng thêm 10% vào Actual Price (= 'Actual Price' * (1+10%)); xóa bằng cách chọn lại trường đó rồi Delete trong hộp thoại Calculated Field.
- Chênh lệch giữa các cột (tháng 6 vs tháng 7): đưa Month vào Columns, Actual Price vào Values; chuột phải → Show Values As → Difference From; Base Field = Month, Base Item = June.
- Định dạng số tùy chỉnh: chuột phải → Number Format → Custom; dùng mã định dạng kèm ký tự mũi tên/ký hiệu để phân biệt số âm và số dương.
- Nhóm tùy chỉnh (Custom Grouping): chọn các mục → chuột phải → Group (đặt tên Group 1, Group 2...), Ungroup để gỡ; nhóm ngày: chuột phải vào ngày → Group, đặt ngày bắt đầu/kết thúc, nhóm theo Months/Quarters/Years (ví dụ theo Quý).
- Chèn Timeline: PivotTable Analyze → Insert Timeline → chọn Date; lọc theo tháng/quý; tùy chỉnh hiển thị tiêu đề, thanh cuộn, nhãn lựa chọn và kiểu Timeline.

## Bài 27 — Top 25 Advanced Pivot Table Tips & Tricks (31:00)

- (1) Dùng Table làm nguồn (Insert → Table / Ctrl+T, tick "My table has headers") để PivotTable tự mở rộng khi thêm dữ liệu.
- (2) Show Details: double-click hoặc chuột phải → Show Details vào ô giá trị để xem các dòng gốc (ví dụ doanh thu Food and Staples).
- (3) Xóa nguồn dữ liệu: xóa sheet nguồn, PivotTable vẫn hoạt động nhờ bộ nhớ cache.
- (4) Thay ô trống: PivotTable Options → Layout & Format → "For empty cells show" → 0 hoặc chữ "No values" thay cho (blank).
- (5) Hiện mục không có dữ liệu: Field Settings → Layout & Print → "Show items with no data".
- (6) Nhóm trường văn bản: chọn các mục (ví dụ Customer Type: International/Midwest, Online/Public) → chuột phải → Group; đổi tên nhóm ở thanh công thức; Ungroup để gỡ.
- (7) Nhóm trường số: chuột phải → Group trên trường số, nhóm thành khoảng.
- (8) Nhóm trường ngày: chuột phải → Group, đặt ngày bắt đầu/kết thúc, nhóm theo Days/Months/Quarters/Years.
- (9) Tự động làm mới: PivotTable Options → Data → "Refresh data when opening the file".
- (10) Show Report Filters và (11) Show Report Filter Pages: tạo 1 sheet cho mỗi mục bộ lọc.
- (12) Cho phép nhiều bộ lọc: bật "Allow multiple filters" trong PivotTable Options; dùng ký tự đại diện trong Label Filters: * = bất kỳ chuỗi ký tự nào, ? = một ký tự bất kỳ.
- (13) Sắp xếp theo trường giá trị: chuột phải → Sort → More Sort Options → Ascending/Descending theo Sum of Revenue (hoặc Quantity); có thể kéo-thả thủ công (Manual).
- (14) Slicer: PivotTable Analyze → Insert Slicer (ví dụ Customer, Retailer Type); nhấp để lọc, đổi kích thước, dùng nhiều Slicer cùng lúc.
- (15) Timeline: PivotTable Analyze → Insert Timeline (chỉ có trường Date); chuyển đổi Months/Quarters/Years.
- (16) Hàm GETPIVOTDATA: lấy dữ liệu cụ thể từ PivotTable; cú pháp =GETPIVOTDATA(data_field, pivot_table, [field1, item1], ...) — data_field trong dấu ngoặc kép, pivot_table là tham chiếu ô đầu tiên của PivotTable, tiếp theo là các cặp field/item.
- (17) Conditional Formatting trong PivotTable: Home → Conditional Formatting → New Rule; áp dụng cho "All cells showing Sum of Revenue" (toàn bộ hoặc theo từng Region); dùng công thức để xác định ô cần định dạng (ví dụ so sánh với lựa chọn của Slicer, bỏ dấu $ trong tham chiếu); tô màu nền; sao chép bằng Ctrl+Shift+Down rồi paste.
- (18) Sắp xếp và xếp hạng: chuột phải → Value Filters → Top 10 → Top 5 theo Sum of Revenue (có thể đổi thành %); lọc Top/Bottom.
- Lưu ý: tiêu đề bài là "Top 25" nhưng transcript liệt kê các kỹ thuật trên (một số mẹo trình bày gộp) — danh sách này ghi đúng những gì bài giảng trình bày.

## Áp dụng (Bài 26–27)

- Khi phân tích doanh số: dùng Show Report Filter Pages để tách báo cáo theo từng quốc gia/khu vực trong 1 nhấp; dùng Difference From để so sánh doanh thu tháng này với tháng trước; dùng Calculated Field để cộng phụ phí/chiết khấu mà không sửa dữ liệu gốc.
- Khi làm dashboard: đặt nguồn dữ liệu thành Table (Ctrl+T) để PivotTable tự mở rộng; bật "Refresh data when opening the file"; dùng GETPIVOTDATA để lấy số liệu PivotTable đưa vào báo cáo/KPI; dùng Slicer + Timeline đã nối Report Connections để lọc toàn bộ dashboard.
