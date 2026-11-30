# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 9 (bài 42–46): Khởi tạo, Debug, Theo dõi, Tái lập & Lưu model

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 47 bài)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học 22/11/2026 ~05:25–05:54 qua transcript chính thức từng bài, đã đánh dấu hoàn thành trên Udemy.

## Bài 42 — Weight Initialization Strategies (9 phút)

- Khởi tạo trọng số quyết định gradient flow, tốc độ hội tụ, độ ổn định và hiệu năng cuối.
- Lỗi: toàn 0 gây đối xứng (cả lớp học cùng một đặc trưng), quá lớn gây nổ/NaN/bão hòa sigmoid-tanh, quá nhỏ gây gradient biến mất.
- Xavier giữ phương sai ổn định cho sigmoid/tanh; He scale mạnh hơn cho ReLU và các biến thể, là mặc định cho CNN sâu/ResNet/EfficientNet.
- RNN/LSTM/GRU: Xavier cho input→hidden, orthogonal cho recurrent để bảo toàn norm vector qua nhiều bước thời gian.
- Dấu hiệu cần xem lại init: loss bất ổn, học cực chậm, gradient nổ/biến mất.

## Bài 43 — Debugging Deep Learning Models (9 phút)

- Lỗi deep learning thường "câm" — train hàng giờ mà không học gì, loss giảm nhẹ hoặc hội tụ về nghiệm tầm thường.
- Triệu chứng dẫn đường: loss không giảm, NaN, khoảng cách train–val lớn, dự đoán hằng số, gradient biến mất/nổ, train cực chậm.
- Kiểm tra dữ liệu trước (shape, nhãn, chuẩn hóa, rò rỉ).
- Overfitting test: mô hình khỏe phải nhớ được 10–100 mẫu với loss gần 0 — nếu không, lỗi nằm ở cấu hình.
- Không dùng sigmoid trước CrossEntropyLoss (cần logits thô), dùng BCEWithLogitsLoss; theo dõi norm gradient, dùng gradient clipping; đơn giản hóa mô hình và thay đổi từng yếu tố một.

## Bài 44 — Monitoring Training & Validation Curves (9 phút)

- Khoảng cách train–val quan trọng hơn giá trị tuyệt đối; đường cong khỏe: cả hai cùng giảm đều, gap nhỏ ổn định.
- Underfitting: cả hai cùng cao và phẳng sớm → tăng capacity, giảm regularization, tăng LR, train thêm.
- Overfitting: train giảm/val tăng → early stopping, dropout, augmentation, weight decay.
- LR quá cao gây dao động/spike, quá thấp gây phẳng/lâu.
- Theo dõi metric theo mục tiêu kinh doanh (precision/recall/F1/AUC-ROC, RMSE/MAE/R², BLEU, mAP); công cụ TensorBoard/Weights & Biases/MLflow; lưu checkpoint theo validation, log hyperparameter/data version/seed.

## Bài 45 — Reproducibility in Deep Learning (10 phút)

- "If you can't reproduce it, you can't trust it".
- Nguồn ngẫu nhiên: khởi tạo trọng số, xáo trộn batch, chia train/val, dropout, GPU không xác định do thứ tự phép toán song song và số thực dấu phẩy động.
- Seed cho Python/NumPy/PyTorch (+ GPU seed) là cần nhưng chưa đủ; deterministic mode của PyTorch chậm hơn 10–20% nhưng đáng giá khi debug/tuning.
- Version dữ liệu và code bằng git, dùng config file, không sửa dataset tại chỗ; log mọi thứ (hyperparameter, seed, metric, framework/hardware); checkpoint lưu cả trọng số, optimizer state và epoch.

## Bài 46 — Saving, Loading & Versioning Models (9 phút)

- Mô hình là tài sản, không phải thí nghiệm dùng một lần — nếu không lưu/khôi phục/version được thì chưa production-ready.
- Mô hình tái sử dụng được gồm: trọng số + định nghĩa kiến trúc + trạng thái training (optimizer, LR schedule, epoch) + hyperparameter + logic tiền xử lý (scaler/tokenizer/encoder).
- PyTorch nên lưu state dict, checkpoint đầy đủ ("luôn lưu nhiều ngữ cảnh hơn mức bạn nghĩ cần").
- Khi load: tái tạo đúng kiến trúc, load state dict model + optimizer, đặt đúng device, bắt buộc validate trên validation trước khi deploy.
- Versioning semantic: major = đổi kiến trúc, minor = retrain/thêm feature, patch = tuning/sửa lỗi; kèm metadata (dataset version, số feature, metric, thời gian train, tác giả); công cụ MLflow/W&B/DVC — "consistency beats complexity".

## Áp dụng thực tế

- Quy trình chuẩn cho Niên Score và mọi model sau này: seed đầy đủ + config file + log hyperparameter/metric + checkpoint đầy đủ (trọng số + optimizer + epoch) + version semantic. Trước khi train model lớn, chạy overfitting test trên 10–100 mẫu để kiểm tra cấu hình.
