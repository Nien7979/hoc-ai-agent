# Python Programming Fundamentals — Dharshan V (5 bài, 47 phút)

- Khóa: https://www.udemy.com/course/python-programming-fundamentals-v/
- Đăng ký đợt 59 (24/11/2026), miễn phí sẵn trên Udemy, không mã. Chưa có đánh giá.
- Học xong 24/11 ~16:37: đọc transcript chính thức 5/5 bài (video lỗi DRM trên trình duyệt cloud ở cả 5 bài). Không có quiz/exam.
- Lưu ý: các ví dụ trong khóa lấy bối cảnh dược phẩm (liều lượng mg, nồng độ), nhưng khái niệm Python là chung.

## Bài 1 — Type Casting and Input/Output (8:51)

- Chuyển kiểu dữ liệu: `int()`, `float()`, `str()`, `bool()`. `"250"` (chuỗi) khác `250` (số).
- `input()` luôn trả về chuỗi → phải ép kiểu trước khi tính toán. `print()` in kết quả.
- Ví dụ: `dose_mg = "250"` → `float(dose_mg) / 1000 = 0,25 g` (1 g = 1.000 mg); `age = int(input(...))` = 20; `weight = float(input(...))` = 55,5.
- Nhập sai kiểu sẽ lỗi — xử lý lỗi để bài sau (khóa không đi sâu).
- ⚠️ Giảng viên nói nhầm: phần bài tập trong transcript nói "chia cho 100" trong khi phần lý thuyết nói chia cho 1.000 — đúng phải là 1.000 (mg → g).

## Bài 2 — Python Operators for Pharmaceutical Calculations (9:28)

- Số học: `+ - * / // % **` — ví dụ `10+5=15`, `10*5=50`, `10//3=3`, `10%3=1`, `2**3=8`.
- Nồng độ = khối lượng / thể tích: 500 mg / 100 ml = 5,0 mg/ml.
- So sánh `== != > < >= <=` trả `True`/`False`: liều 600 mg > tối đa 500 mg → `True`.
- Logic `and`/`or`/`not`: `if age >= 18 and dose <= 500` → "Condition Satisfied" (ví dụ age=20, dose=450).

## Bài 3 — Basic String Operations (10:31)

- Chuỗi là dãy ký tự trong ngoặc. Nối: `"pharma" + "cy" = "pharmacy"`; lặp: `"pharma " * 3`.
- Chỉ số bắt đầu từ 0: `word[0] = 'P'`; cắt lát `word[1:4] = "har"` (không lấy ký tự cuối).
- Phương thức: `upper()`, `lower()`, `strip()`, `replace()`, `split()`.
- Ví dụ làm sạch tên thuốc: `" aspirin "` → `strip().lower()` = `"aspirin"`; tổng liều: aspirin 250 mg × 2 lần = 500 mg.

## Bài 4 — Loops For/While (11:31)

- `for` dùng khi biết trước dãy/số lần: `for i in range(1, 6)` in 1–5; duyệt danh sách tỉ lệ giải phóng thuốc `[12, 25, 40, 58, 75]` %.
- `while` dùng khi lặp theo điều kiện: đếm 1→5 với `count += 1`; kho giảm 100 → 80 → 60 → 40 → 20, mỗi lần trừ 20, dừng khi hết.
- Cảnh báo vòng lặp vô hạn nếu điều kiện `while` không bao giờ sai; ví dụ đọc nhiệt độ lặp lại đến khi vào khoảng chấp nhận được.

## Bài 5 — Libraries and Package Management (7:08)

- Thư viện = code viết sẵn dùng lại. Thư viện chuẩn: `math`, `statistics`, `random`, `datetime`; bên thứ ba: `numpy`, `pandas`, `matplotlib`, `scipy`, `openpyxl`.
- `import math; math.sqrt(25) = 5`; `from math import sqrt; sqrt(16) = 4`; `import numpy as np`.
- pip cài từ PyPI: `pip install numpy pandas matplotlib`; `pip show` / `pip list` / `pip freeze`; `pip install --upgrade numpy`; `pip install numpy==1.26.4` (giữ đúng phiên bản); `pip uninstall numpy` (kiểm tra phụ thuộc trước).
- Dùng môi trường ảo (virtual environment) riêng cho từng dự án để tránh xung đột phiên bản và tái lập được.

## Áp dụng ngay

- Viết script đổi đơn vị (mg↔g, kW↔A, mm²↔AWG…), chuẩn hoá chuỗi tên thiết bị/vật tư bằng `strip().lower()` và `replace()`.
- Dùng vòng lặp `for` duyệt danh sách file/video/thiết bị để xử lý hàng loạt; `while` để chờ/poll trạng thái (render xong, API trả về); `if` + `and`/`or` để kiểm tra ngưỡng (dòng, áp, liều lượng).
- Quản lý môi trường bằng pip + virtual environment khi cài `numpy`/`pandas` cho các công cụ AI (Xingchi relay, label_teacher, shop bot).
