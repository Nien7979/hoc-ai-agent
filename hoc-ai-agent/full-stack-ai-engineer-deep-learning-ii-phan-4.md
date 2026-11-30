# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 4: Training Neural Networks (bài 17–21)

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 4.6★, 8.170 học viên, 47 bài, 6,5 giờ, cập nhật Feb 2026, trình độ beginner)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học ngày 22/11/2026 ~04:36–04:50, qua transcript chính thức tiếng Anh đầy đủ (bài 21 là bài viết, đã đọc toàn bộ). Không có video lỗi.
- Tiến độ Udemy hiển thị: 0/47 (học bằng transcript nên Udemy chưa đánh dấu hoàn thành).
- Bài tiếp theo: bài 22 (Mục 5 — chưa rõ tên; xem tiếp ở lần học sau).

## Bài 17 — Gradient Descent Intuition (9:07)

**Ý chính: Gradient Descent (GD) là ý tưởng cốt lõi làm cho học máy khả thi — mọi AI ấn tượng, từ nhận dạng ảnh tới LLM, đều dựa vào nó.**

- Học máy = bài toán tối ưu: tham số → dự đoán → hàm loss đo lỗi → điều chỉnh tham số để tối thiểu loss. Quy trình: Predict → Measure error → Find direction → Minimize loss.
- **Loss surface (địa hình lỗi):** mỗi điểm = một bộ tham số; độ cao = lỗi; đỉnh = lựa chọn tệ; thung lũng = tốt hơn; mục tiêu là thung lũng sâu nhất = global minimum. Khó khăn: **local minima** — thung lũng tốt cục bộ nhưng không tốt nhất; GD không có bản đồ, chỉ đi theo độ dốc → giải thích vì sao kết quả khác nhau giữa các lần chạy, và vì sao khởi tạo + learning rate quan trọng.
- **Gradient = hướng dốc nhất làm loss TĂNG; muốn giảm loss thì đi ngược lại = negative gradient.** Ẩn dụ sườn đồi trong sương mù: sờ xem hướng nào là lên dốc = gradient; quay lại đi xuống = GD. Gradient cho hướng đi, không cho đích đến.
- Quy tắc cập nhật: θ ← θ − η·∇L(θ), với η là learning rate (kích thước bước). Học tập xuất hiện từ hàng nghìn cải tiến nhỏ, nhất quán. Insight: bước nhỏ đều đặn thắng bước lớn thất thường.
- **Learning rate:** quá nhỏ → chậm phi thực tế, tốn tính toán; quá lớn → vượt qua minimum, mất ổn định; vừa → hội tụ mượt, hiệu quả. LR là thứ đầu tiên cần kiểm tra khi loss bùng nổ hoặc dao động.
- Đọc loss curve: hội tụ mượt = lý tưởng; phân kỳ = LR quá lớn; dao động = mất ổn định; loss phẳng thường = vanishing gradients.
- 3 biến thể: **Batch GD** (toàn bộ dữ liệu, gradient ổn định, chậm); **SGD** (từng mẫu, nhiễu giúp thoát local minima, không ổn định); **Mini-batch GD** (batch nhỏ, dùng GPU hiệu quả, hội tụ ổn định — chuẩn ngành, mặc định trong PyTorch/TensorFlow).
- Vì sao GD vẫn thống trị ở quy mô tỷ tham số: mini-batch → huấn luyện trên dữ liệu khổng lồ mà không cần nạp hết vào bộ nhớ; automatic differentiation → tính gradient hiệu quả; GPU tăng tốc phép toán ma trận; Adam/RMSprop là mở rộng, không phải thay thế.
- *"Gradient descent is the engine of machine learning."*

**Áp dụng thực tế:** tinh chỉnh LR khi fine-tune (LoRA, classifier ảnh); đọc loss curve trên TensorBoard/W&B để chẩn đoán; chọn batch size theo VRAM GPU; chẩn đoán lỗi khi train model phân loại thumbnail/tag video (loss phẳng → nghi vanishing gradients; loss dao động → giảm LR).

## Bài 18 — Backpropagation Explained Simply (9:49)

**Ý chính: Backpropagation là thuật toán cốt lõi làm mạng neural học được — động cơ toán học của deep learning hiện đại.**

- Vấn đề nó giải quyết: khi mạng dự đoán sai, cần cách hệ thống để biết mỗi trọng số đóng góp bao nhiêu vào lỗi cuối cùng → **gán trách nhiệm (error attribution)** cho từng trọng số. Phối hợp với GD: backprop tính gradient; GD dùng gradient để cập nhật trọng số.
- Một câu tóm tắt: *"Backpropagation computes how changing each weight affects the final loss."* 3 bước: (1) bắt đầu ở lớp output, nơi đo lỗi; (2) truy vết lỗi ngược từng lớp; (3) gradient định lượng đóng góp của mỗi trọng số.
- Hai pha: **forward pass** (dữ liệu vào → dự đoán, áp activation, tính loss) và **backward pass** (loss → gradient chảy ngược, mỗi lớp cập nhật trọng số theo đóng góp). Chu trình lặp hàng nghìn lần: Predict → Evaluate → Correct → Repeat.
- **Chain rule (quy tắc chuỗi):** output mỗi lớp phụ thuộc output lớp trước → chuỗi phụ thuộc; lỗi lan ngược; chain rule tính chính xác mỗi phép tính trước đó đóng góp bao nhiêu. Đứt một mắt xích ảnh hưởng mọi thứ phía sau.
- Hướng chảy: gradient tính trước ở lớp output, truyền ngược tới hidden layers; mỗi hidden layer tính đóng góp trọng số của mình, truyền tiếp về trước; lớp sớm nhất cũng học từ lỗi cuối cùng. Ẩn dụ "reverse assembly line" — tháo dỡ một lỗi; học là toàn cục, không chỉ cục bộ ở output.
- Cập nhật trọng số: gradient quyết định hướng & độ lớn; learning rate co giãn mức thay đổi; công thức nêu rõ trong bài: **New weight = Old weight − Learning rate × gradient**.
- Hiệu quả & quy mô: tái dùng phép tính của forward pass; mỗi gradient dựa trên gradient trước; xử lý hàng triệu/tỷ tham số; hợp với GPU; tạo nên cuộc cách mạng deep learning.
- Chế độ lỗi: **vanishing gradients** (gradient quá nhỏ, thường do sigmoid/tanh), **exploding gradients** (tăng không kiểm soát, mất ổn định), khởi tạo kém & chọn activation sai. Cách khắc phục: ReLU cải thiện dòng gradient; batch normalization ổn định; optimizer nâng cao điều chỉnh LR; residual connections giúp gradient đi qua mạng rất sâu.

**Áp dụng thực tế:** hiểu vì sao mạng sâu dùng ReLU + batch norm + residual (ResNet) huấn luyện được trong khi mạng sigmoid thuần bị kẹt; khi fine-tune model có sẵn mà loss không giảm, kiểm tra vanishing gradients/khởi tạo/LR thay vì đổi kiến trúc bừa; lớp đầu học chậm hơn lớp cuối vì gradient phải đi qua nhiều lớp.

## Bài 19 — Learning Rate & Convergence (9:00)

**Ý chính: Learning rate (LR) là siêu tham số quan trọng nhất; kiến trúc hoàn hảo cũng thất bại nếu LR chọn sai.**

- LR = kích thước bước trong tối ưu GD; sau khi tính gradient, LR quyết định độ lớn cập nhật trọng số. Ba tác động: ổn định huấn luyện, tốc độ hội tụ, hiệu năng cuối cùng.
- **LR quá nhỏ:** học nhưng chậm phi thực tế; hàng nghìn epoch thêm; hình bậc thang — mỗi bước giảm loss rất ít; lãng phí compute, điện, hàng giờ→hàng ngày; nguy cơ early stopping trước khi đạt minimum tốt.
- **LR quá lớn:** vượt qua minimum liên tục; loss dao động cao↔thấp; cực đoan: gradient bùng nổ, trọng số tăng không kiểm soát, giá trị NaN; "học nhanh ≠ học hiệu quả".
- **Điểm ngọt (sweet spot):** bước đủ lớn để tiến nhanh, đủ nhỏ để tôn trọng địa hình loss; loss giảm đều, hội tụ nhanh, ổn định.
- **Hội tụ (convergence):** loss ngừng cải thiện đáng kể; ≠ hoàn hảo — trạng thái ổn định, lợi ích giảm dần. 4 giai đoạn: trạng thái ban đầu → học tích cực → gần hội tụ → đã hội tụ. *"Convergence is about stability, not perfection."*
- Đọc loss curve: giảm mượt = khỏe; phẳng = đình trệ (LR quá nhỏ); dao động = LR quá cao; tăng = phân kỳ, can thiệp ngay.
- **LR scheduling:** điều chỉnh động — bắt đầu cao để tiến nhanh, giảm dần để tinh chỉnh gần minimum. Chiến lược: step decay, exponential decay, cosine annealing. Có sẵn scheduler trong framework hiện đại.

**Áp dụng thực tế:** khi train/fine-tune model cho app (phân loại ảnh, gợi ý tag video), luôn tune LR trước tiên; dùng LR schedule (cosine annealing) thay cho LR cố định; đọc loss curve mỗi lần chạy để quyết định tăng/giảm LR thay vì đoán mò; đặt early stopping dựa trên plateau của validation loss để tiết kiệm giờ GPU.

## Bài 20 — Optimizers: SGD, Momentum, Adam (9:00)

**Ý chính: Optimizer là động cơ dẫn dắt huấn luyện. GD cho hướng; optimizer quyết định cách di chuyển, nhanh thế nào, mượt thế nào, tin cậy ra sao.**

- Thách thức: loss surface thực tế nhiễu, không lồi, nhiều chiều. Vanilla GD: vùng phẳng → gradient nhỏ, chậm; thung lũng hẹp → dao động qua lại; kẹt ở local minima nông/saddle point — không có ký ức về chuyển động trước.
- **SGD (baseline):** mini-batch thay cho toàn bộ dữ liệu → nhanh, tiết kiệm bộ nhớ, huấn luyện được trên dữ liệu khổng lồ. Công thức: θ ← θ − η·∇L. Đánh đổi: nhiễu — giúp thoát local minima nhưng cập nhật thất thường, hội tụ chậm. Điểm yếu: zigzag trong ravine (vách dốc, đáy thoai thoải); nhạy LR; chậm ở plateau.
- **Momentum:** velocity — tích lũy gradient quá khứ thành vector vận tốc. Ẩn dụ quả bóng lăn: tích tốc độ khi xuống dốc; hướng nhất quán → tăng tốc; dao động → trung bình hóa mất đi. Beta điển hình ≈ 0.9. Thường nhanh hơn SGD thuần 2–3 lần. Công thức: v ← β·v + ∇L; θ ← θ − η·v. *"Sense of direction and inertia."*
- **Adam (mặc định đa dụng):** kết hợp momentum + adaptive LR. Hai ước lượng chạy: first moment (trung bình gradient) và second moment (phương sai gradient). Điều chỉnh LR theo từng tham số: gradient nhỏ & nhất quán → cập nhật lớn hơn; gradient lớn/biến động → cập nhật nhỏ hơn. Bias correction đảm bảo ước lượng tin cậy ngay từ lần lặp đầu.
- So sánh: SGD đơn giản/dễ hiểu nhưng chậm, nhạy LR; Momentum cải thiện ổn định/tốc độ nhưng vẫn cần tune; Adam hội tụ nhanh, mặc định robust, lý tưởng cho thử nghiệm nhanh; nhược điểm: có thể hội tụ tới lời giải hơi kém hơn SGD được tune kỹ.
- Quy tắc: **bắt đầu với Adam; chỉ chuyển sang SGD+momentum khi cần kiểm soát tối đa và sẵn sàng tune nhiều.** *"Adam is the 'it just works' optimizer."*

**Áp dụng thực tế:** mặc định dùng Adam (lr=0.001) khi thử nghiệm nhanh model cho app/video pipeline; khi fine-tune model có sẵn cho tác vụ cụ thể (phân loại thumbnail YouTube) và cần độ chính xác tối đa, thử SGD+momentum (0.9) với LR schedule; nếu loss dao động trong ravine hẹp, thêm momentum thay vì chỉ giảm LR.

## Bài 21 — Hands-On: Training a Neural Network End-to-End (bài viết, 3 phút)

**Ý chính: Lab đầy đủ, pipeline hoàn chỉnh — load dataset thật, chia train/val/test, scale đúng cách (không rò rỉ), huấn luyện MLP bằng PyTorch, đánh giá bằng confusion matrix + classification report, rồi cải thiện model.**

Pipeline (PyTorch + scikit-learn, dataset Breast Cancer Wisconsin — X có 30 feature số, y nhị phân 0/1):

1. `pip install numpy pandas matplotlib scikit-learn torch`
2. Import: numpy, pandas, matplotlib, sklearn (`load_breast_cancer`, `train_test_split`, `StandardScaler`, `accuracy_score`, `classification_report`, `confusion_matrix`), torch, nn, TensorDataset, DataLoader
3. Chia 70/15/15 với `stratify`, `random_state=42` (test_size=0.3 rồi chia tiếp phần tạm với test_size=0.5)
4. **StandardScaler chỉ fit trên train, transform val/test (không leakage)**
5. Chuyển tensor float32, label `.view(-1,1)` cho BCE
6. DataLoader batch_size=32, shuffle=True cho train
7. MLP: Linear(input_dim,32) → ReLU → Linear(32,16) → ReLU → Linear(16,1), output là logits
8. Loss BCEWithLogitsLoss, optimizer Adam lr=0.001
9. Helper accuracy: sigmoid → dự đoán ≥ 0.5
10. Vòng lặp 30 epoch: train (zero_grad → forward → loss → backward → step) + validate (eval, no_grad); theo dõi train/val loss & acc
11. Vẽ learning curves (train/val loss và accuracy)
12. Đánh giá cuối trên test: accuracy, classification_report, confusion_matrix (**chỉ dùng test một lần**)
13. Cải thiện: (A) Dropout 0.2, mở rộng 64→32; (B) L2 weight_decay=1e-4; (C) tune LR (0.01 có thể phân kỳ, 0.0005 chậm nhưng ổn định); (D) nhiều epoch hơn + early stopping (dừng sau 5 epoch không cải thiện)
14. **Checklist debug:** loss không giảm → đã scale feature chưa? có dùng BCEWithLogitsLoss với logits không? giảm LR; accuracy ~50% → kiểm tra label shape (N,1), ngưỡng 0.5; train tốt val kém → dropout, mạng nhỏ hơn, weight decay.

**Áp dụng thực tế:** đây là khung pipeline chuẩn để train mọi classifier nhị phân cho công việc (phân loại thumbnail clickbait/không, phân loại bình luận spam, phân loại khung hình video); quy tắc "scaler chỉ fit trên train" và "test chỉ dùng một lần" tránh rò rỉ dữ liệu — lỗi phổ biến nhất khi tự làm pipeline; checklist debug ở bước 14 dùng được ngay khi gặp sự cố huấn luyện.
