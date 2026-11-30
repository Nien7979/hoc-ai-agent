# Hands-On R Programming: Build Real World Data Projects

- Giảng viên: Brighter Futures Hub — 5 phần, 18 bài, 2h43m, tiếng Anh
- Đăng ký đợt quét Udemy 144 (28/11/2026), mã B815722F218C6DB3FC13, 399.000₫ → 0đ, đơn 2229708723
- Link: https://www.udemy.com/course/hands-on-r-programming-build-real-world-data-projects/?couponCode=B815722F218C6DB3FC13
- Tiến độ: 18/18 bài — HOÀN THÀNH 100%, chứng chỉ đã có trên Udemy (xác minh đợt 145, 28/11 ~17:45; khác với ghi chú đợt 144 ghi 4/18 — tiến độ thực tế trên Udemy đã là 18/18; chưa tải file chứng chỉ về).

## Tóm tắt tiếng Việt (bài 1–4)

### R là gì
- Ngôn ngữ lập trình mã nguồn mở, miễn phí, chuyên cho tính toán thống kê, phân tích dữ liệu và vẽ đồ họa.
- Do Ross Ihaka và Robert Gentleman phát triển năm 1993 tại Đại học Auckland, chịu ảnh hưởng của ngôn ngữ S; công bố lần đầu năm 1995, phổ biến mạnh cùng với khoa học dữ liệu từ những năm 2000.
- Ứng dụng: phân tích thống kê, khoa học dữ liệu, học máy (gói `caret`, `randomForest`), tin sinh học, kinh doanh.

### Cài đặt
- Tải R từ CRAN (r-project.org) trước rồi mới cài RStudio, giữ các tùy chọn mặc định.
- Mở RStudio, kiểm tra phiên bản, chạy chương trình đầu tiên: `print("Hello, World")`.

### Cú pháp cơ bản
- Gán biến, các kiểu dữ liệu: numeric, character, logical, complex.
- Tạo vector bằng `c()` — ví dụ: `numbers <- c(10, 20, 30, 40, 50)`; tạo danh sách bằng `list()`.

### Cấu trúc dữ liệu
- Truy cập phần tử vector bằng dấu ngoặc vuông.
- Tạo ma trận bằng `matrix()` với số hàng/cột; truy cập phần tử theo hàng và cột; chuyển vị ma trận bằng `t()`; tạo mảng nhiều chiều bằng `array()`.

## Áp dụng
- Phân tích dữ liệu phục vụ công việc của Hoai (dữ liệu kênh, dữ liệu điện) và học máy cơ bản với `caret` / `randomForest` khi học tới các phần sau.
- Học tiếp ở đợt sau: bài 5 trở đi (Data Frames and Lists...), còn 14 bài.

## Ôn lại bài 17–18 (đợt 145, 28/11 ~17:25–17:45, tốc độ 2x)

### Bài 17 — Hypothesis Testing (Kiểm định giả thuyết)
- Kiểm định t một mẫu: `t.test(nhóm, mu = 15)` — so sánh trung bình mẫu với một giá trị cho trước.
- Kiểm định t hai mẫu độc lập: `t.test(nhóm1, nhóm2)` — so sánh trung bình của hai nhóm.
- Kiểm định chi-bình phương: `chisq.test(tần suất quan sát, p = tần suất kỳ vọng)` — ví dụ trong bài: X-squared = 5, df = 2, p ≈ 0,08 → không đủ bằng chứng bác bỏ giả thuyết H0 ở mức ý nghĩa 5%.
- Cách đọc kết quả: dựa vào p-value để quyết định kết quả có ý nghĩa thống kê hay không.
- Lưu ý: bản ghi âm tự động của bài giảng hơi nhiễu nên một số con số chỉ mang tính tương đối.

### Bài 18 — Regression Analysis (Phân tích hồi quy)
- Hồi quy tuyến tính đơn: `lm(y ~ x, data = ...)`; đọc kết quả `summary()` — hệ số hồi quy, R-squared (ví dụ trong bài 0,9835), p-value.
- Hồi quy đa biến: `lm(y ~ x1 + x2 + ..., data = ...)`.
- Dự đoán giá trị mới: `predict(mô hình, newdata = data.frame(...))` — ví dụ kết quả khoảng 1242 và 35,1.
- Áp dụng: mô hình hóa và dự báo quan hệ giữa biến phụ thuộc và các biến độc lập (dự báo số liệu kênh, nhu cầu, doanh số...).
- Sau khi xem hết bài 18, Udemy hiện "Chúc mừng bạn đã hoàn thành khóa học!" — khóa ở trạng thái 18/18 hoàn thành, chứng chỉ có sẵn (chưa tải file về).
