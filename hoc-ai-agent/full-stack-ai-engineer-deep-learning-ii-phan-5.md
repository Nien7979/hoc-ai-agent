# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 5 (bài 22–26): Tổng quát hóa & Regularization

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 47 bài)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học 22/11/2026 ~05:25–05:54 qua transcript chính thức từng bài, đã đánh dấu hoàn thành trên Udemy.

## Bài 22 — Bias–Variance in Deep Learning (7 phút)

- Bias là lỗi do giả định sai / mô hình quá đơn giản (underfitting: train và val đều kém). Variance là lỗi do nhạy cảm với dữ liệu train, học thuộc noise (overfitting: train tốt nhưng val kém).
- Tăng độ phức tạp thì bias giảm, variance tăng — điểm tối ưu ở giữa, tổng lỗi nhỏ nhất.
- Mạng nơ-ron vốn có bias thấp, variance cao nên regularization là bắt buộc.
- Chẩn đoán: cả hai lỗi đều cao = high bias; train thấp / val cao = high variance.
- Giảm bias: tăng capacity, train lâu hơn. Giảm variance: dropout, L1/L2, thêm dữ liệu, augmentation, early stopping.

## Bài 23 — Overfitting in Neural Networks (8 phút)

- Overfitting là học thuộc cả pattern lẫn noise/outlier: train gần như hoàn hảo nhưng thất bại trên dữ liệu mới. Mạng sâu đủ sức nhớ cả nhãn ngẫu nhiên.
- 4 yếu tố rủi ro: capacity quá lớn, dữ liệu quá ít, train quá lâu, thiếu regularization.
- Dấu hiệu chắc chắn: training loss giảm liên tục về 0 trong khi validation loss ngừng cải thiện rồi tăng; khoảng cách train–val ngày càng rộng; validation loss có dạng chữ U.
- Hậu quả thực tế: sụp đổ khi triển khai production, dự đoán không ổn định, tự tin sai lầm.

## Bài 24 — Regularization Techniques (L1, L2) (7 phút)

- Regularization thêm hạng phạt độ phức tạp vào loss để đổi một ít accuracy trên train lấy khả năng tổng quát hóa.
- L2 (weight decay) phạt bình phương trọng số, co nhỏ mọi trọng số một cách mượt mà, giữ mọi đặc trưng — lựa chọn mặc định.
- L1 phạt trị tuyệt đối, đẩy nhiều trọng số về đúng 0 tạo mô hình thưa (sparse) để chọn đặc trưng, nhưng kém ổn định và ít dùng cho deep learning.
- λ điều khiển độ mạnh — λ nhỏ thì vẫn overfitting, λ lớn thì underfitting; chỉnh bằng tập validation (thử 0.01, 0.001, 0.0001).
- Thực tế kết hợp L1/L2 với dropout, early stopping, augmentation.

## Bài 25 — Dropout & Batch Normalization (9 phút)

- Dropout tắt ngẫu nhiên neuron trong lúc train (tỉ lệ thường 0.2–0.3, 0.5 là mạnh); mỗi mini-batch thấy một kiến trúc con khác nhau, chống co-adaptation, hiệu ứng như ensemble nhiều mạng con; lúc inference dùng toàn bộ neuron.
- Batch norm chuẩn hóa activation mỗi tầng về trung bình 0 / phương sai 1, giảm internal covariate shift, cho phép learning rate cao hơn, hội tụ nhanh, ít nhạy với khởi tạo, kèm hiệu ứng regularization nhẹ.
- Mẫu chuẩn: Linear → BatchNorm → ReLU → Dropout. Không dùng cả hai ở tầng output.

## Bài 26 — Hands-On: Improving Model Generalization (lab)

- Train mạng cố tình quá mạnh trên dataset Breast Cancer Wisconsin (PyTorch + scikit-learn), chia 70/15/15, StandardScaler chỉ fit trên train.
- Baseline: Linear(128)–ReLU–Linear(64)–ReLU–Linear(1).
- Cải thiện từng bước: Dropout 0.3 → weight decay 1e-4 → BatchNorm + Dropout 0.2 → early stopping (patience 8, 100 epoch, khôi phục trạng thái tốt nhất).
- Đánh giá test bằng accuracy, classification report, confusion matrix.

## Áp dụng thực tế

- Checklist chống overfitting cho mọi model sau này: theo dõi khoảng cách train–val, mặc định dùng L2 + dropout 0.2–0.3, early stopping patience ~8, và luôn chia train/val/test đúng cách (scaler chỉ fit trên train).
