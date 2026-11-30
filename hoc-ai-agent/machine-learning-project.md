# Machine Learning Project — Dhamayanthi Muthukaruppiah (5 bài, 59 phút)

- Khóa: https://www.udemy.com/course/machine-learning-project-beginner/
- Đăng ký đợt 59 (24/11/2026), miễn phí sẵn trên Udemy, không mã. 5,0/5 (1 đánh giá).
- Học xong 24/11 ~16:37: đọc transcript chính thức 4/5 bài + 1 bài text (bài 4 không phải video, không có transcript). Video khóa này phát được bình thường. Không có quiz/exam.
- Dataset chính: `automobile_data.csv` (Kaggle), 205 dòng, 26 cột, biến mục tiêu là `price`.

## Bài 1 — EDA Part 1: Exploratory Data Analysis – Data Preprocessing (14:37)

- EDA bằng Python/Jupyter. Biến dự báo: symboling, make, fuel type, engine size, bore, stroke, horsepower…
- Phân biệt biến rời rạc (nam/nữ, màu sắc) và biến liên tục (nhiệt độ).
- Đọc và khám phá dữ liệu: `pd.read_csv()` → df; `df.head()`/`tail()`, `df.shape` (205, 26), `df.columns.to_list()`, `df.isnull().values.sum()`, `df.nunique()`, `df.dtypes` (int64/float64/object).
- ⚠️ Bẫy quan trọng: giá trị thiếu được ghi là `"?"` chứ không phải NaN nên `isnull()` báo 0; `number-of-doors` có 3 giá trị duy nhất vì `"?"` bị tính là 1 giá trị.
- Xử lý: lọc dòng `horsepower != "?"`, thay `"?"` bằng giá trị trung bình (dòng 130, 131 thiếu), `pd.to_numeric()` để đổi bore/stroke sang float, price sang int, rồi lưu DataFrame đã làm sạch ra CSV.

## Bài 2 — EDA Part 2: Analyzing Relationship Between Numeric Attributes (14:30)

- `df.corr()` cho biến số; đường chéo ma trận = 1.
- engine-size vs price r ≈ 0,86–0,87 (tương quan dương mạnh, dự báo tốt); horsepower vs compression-ratio −0,2 (âm); bore vs horsepower 0,57.
- `sns.regplot()` vẽ scatter + đường hồi quy. highway-mpg vs price tương quan âm; peak-rpm r ≈ −0,1 và stroke r ≈ 0,08 là tương quan yếu, điểm phân tán xa đường hồi quy → không phải dự báo tốt.
- Hệ số Pearson −1 đến 1. p-value: <0,001 bằng chứng mạnh, <0,05 vừa, <0,1 yếu, >0,1 không có bằng chứng (mức ý nghĩa 0,05 = tin cậy 95%).
- `from scipy import stats; stats.pearsonr(x, y)` trả (r, p): wheelbase–price r=0,58, p=4,5e-20; horsepower–price r=0,68, p=1,64e-29; width–price r=0,72, p=3,21e-35; city-mpg/highway-mpg tương quan âm vừa.

## Bài 3 — EDA Part 3: Analysis of Categorical Variables, Data Visualization (18:08)

- `df.describe()` (count, mean, std, min, 25%, 50%, 75%, max), `describe().T`, `describe(include='object'/'all')`, `df.info()`.
- Giá trị trung bình: horsepower 104,25; highway-mpg 30,75; giá trung bình ~13.207 USD, dao động ~5.000–45.000 USD; hãng nhiều nhất Toyota, nhiên liệu gas 185/205 xe, động cơ trước 202/205 xe.
- Box plot (`sns.boxplot`): body-style phân bố chồng nhau → không phải dự báo tốt; drive-wheels: rwd có giá trung bình cao nhất, 4wd ≈ fwd; engine-location tuy phân tách rõ nhưng chỉ có 3 xe động cơ sau so với 202 xe động cơ trước → không kết luận được (bẫy mẫu lệch).
- `value_counts()` (chỉ dùng cho Series): drive-wheels 120 fwd / 76 rwd / 9 4wd; phát hiện `"?"` trong number-of-doors rồi thay bằng mode là 4 và đổi sang int.
- `groupby()` tính giá trung bình theo nhóm; `pivot()` (index/columns/values, giống Excel) kèm `fillna(0)` cho tổ hợp không tồn tại (ví dụ không có xe 4wd mui trần).

## Bài 4 — What are the main characteristics which have the most impact on the car price (0:03)

- Không phải video — chỉ là bài text 1 câu: "This is the final lecture on Exploratory Data Analysis. I have added the jupyter notebook." kèm tài nguyên `EDA Part 4.ipynb`. Đã đọc toàn bộ nội dung text.

## Bài 5 — Descriptive Analytics of House Price Dataset: Statistical Descriptions of Data (11:44)

- Mô tả thống kê: xu hướng trung tâm (mean, median, mode) cho biết giá trị tập trung ở đâu; độ phân tán (range, quartiles, IQR, five-number summary, box plot, variance, std) cho biết dữ liệu trải rộng thế nào.
- Outlier là giá trị lệch hẳn các giá trị khác (cực đại/cực tiểu), làm lệch mean nhưng ít ảnh hưởng median/mode.
- Mean x̄ = (x1+…+xn)/n, chỉ dùng cho biến số; ví dụ lương mean 58.000 USD.
- Median: sắp xếp tăng dần, n lẻ lấy giá trị giữa, n chẵn lấy trung bình 2 giá trị giữa (ví dụ median 54.000 USD); dùng được cho biến số và biến thứ bậc.
- Mode là giá trị thường gặp nhất, dùng được cả biến định tính và định lượng; ví dụ 52.000 và 70.000 USD cùng xuất hiện 2 lần → bimodal.
- Range = max−min; Q1 là phân vị 25%, Q2 = median = phân vị 50%, Q3 là phân vị 75%; IQR = Q3−Q1 (khoảng chứa 50% dữ liệu giữa).
- Lệch (skewness): lệch phải/dương — giá trị dồn bên trái, đuôi phải dài; lệch trái/âm — ngược lại; với dữ liệu lệch nên báo kèm Q1, Q3 và median.
- Quy tắc outlier: giá trị vượt Q3 hoặc dưới Q1 quá 1,5×IQR. Five-number summary: min, Q1, median, Q3, max. Box plot: hộp từ Q1 đến Q3 (dài = IQR, chứa 50% dữ liệu giữa), đường median trong hộp, râu (whiskers) tới min/max trong giới hạn 1,5×IQR, các điểm ngoài là outlier.
- Phương sai σ² = (1/n)Σ(xi−x̄)²; Cov(X,X) = Var(X); độ lệch chuẩn σ = √phương sai — thấp nghĩa là giá trị gần mean, cao nghĩa là trải rộng.
- ⚠️ Nội dung bài là lý thuyết thống kê chung (ví dụ lương), transcript không có phần phân tích riêng cho dataset giá nhà dù tiêu đề ghi vậy.

## Áp dụng ngay

- Pipeline video/AI: dùng pandas đọc CSV/log, kiểm tra `"?"` hay giá trị thiếu, đổi kiểu dữ liệu, dùng `describe()`/`corr()`/box plot để phát hiện outlier (thời lượng render, dung lượng file, view bất thường), dùng `groupby`/`pivot` để so sánh hiệu quả theo nền tảng (TikTok/YouTube/Facebook) hay theo loại video, dùng p-value để kiểm chứng mối tương quan có ý nghĩa thống kê hay không trước khi kết luận.
- App điện: quy trình EDA này áp dụng trực tiếp cho dữ liệu công suất/điện năng/giá vật tư — đọc CSV, làm sạch giá trị thiếu, tính mean/median/mode, IQR và outlier để phát hiện số đo bất thường, rồi chọn biến dự báo (tương quan mạnh + p-value nhỏ) trước khi xây mô hình.
