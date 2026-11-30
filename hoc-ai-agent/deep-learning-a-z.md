# Deep Learning A-Z: Build Neural Networks & TensorFlow — Ghi chú học

- Khóa: Deep Learning A-Z: Build Neural Networks & TensorFlow (Logic Labs)
- Link: https://www.udemy.com/course/deep-learning-a-z-build-neural-networks-tensorflow/
- Đăng ký: 22/11/2026 ~12:25, mã 14782FA9D4966D45E461, giá gốc 399.000₫ → 0₫, mã đơn 2229006817
- Quy mô: 46 bài, 7,5 giờ, tiếng Anh
- Lưu ý kỹ thuật: bảng "Phiên âm" chính thức trong trình phát Udemy hiển thị trống trên trình duyệt cloud, nên các bài dưới đây được ghi lại từ âm thanh video (đã nghe trọn từng bài theo thứ tự).

## Tiến độ

- 22/11 ~13:26–14:56: học xong Phần 1 (2/2 bài) + Phần 2 (5/5 bài) = 7/46 bài, tiến độ Udemy 15%.
- 22/11 ~14:59–15:54: học xong Phần 3 (4/4 bài) = 11/46 bài (tiến độ Udemy 24%).
- ⚠️ 22/11 ~18:12: trình duyệt báo tiến độ thực tế đầu buổi là 15/46 (33%) — các bài 12–15 (Phần 4) được báo là đã hoàn thành ở các buổi trước, nhưng file này CHƯA có tóm tắt bài 12–15. Có thể một đợt quét khác đã học mà báo cáo chưa về; đợt sau kiểm tra lại và bổ sung, không bịa nội dung.
- 22/11 ~18:12–18:52: học xong bài 16–20 = 20/46 bài (tiến độ Udemy 43%).
- ⚠️ 23/11 ~01:37: lúc bắt đầu phiên quét, Udemy báo khóa đã ở 43/46 (93%) — các bài 21–43 đã được đánh dấu hoàn thành trên Udemy (có thể do các đợt quét sau 18:54 ngày 22/11 học, nhưng báo cáo của các đợt đó không về tới log/ghi chú này). File này KHÔNG có tóm tắt bài 21–43 — không bịa nội dung; đợt sau đối chiếu lại nếu cần.
- 23/11 ~01:37–02:36: học xong bài 44–45 = 45/46 bài (tiến độ Udemy 98%).
- Bài tiếp theo (bài cuối): bài 46 "Ethics and Bias in Deep Learning" (9 phút) — đã nghe thử ~1 phút đầu (mở đầu về đạo đức/thiên vị, 2 ví dụ: phát hiện thiên vị trong tập dữ liệu đơn giản, xác định mất cân bằng lớp trong phân loại), chưa tính là đã học.

## Phần 1 — Introduction to Deep Learning

### Bài 1. What is Deep Learning? (3:06)

- AI ⊃ ML ⊃ DL: AI là thuật ngữ chung (máy bắt chước hành vi con người); ML là tập thuật toán học từ dữ liệu; DL là dạng ML lấy cảm hứng từ cấu trúc não, nhiều mạng nơ-ron học từ lượng dữ liệu rất lớn.
- Quy trình làm DL: (1) hiểu bài toán, xem DL có phù hợp không; (2) thu thập lượng lớn dữ liệu; (3) xác định bộ dữ liệu liên quan; (4) phân tích dữ liệu; (5) huấn luyện mô hình; (6) chọn loại thuật toán DL phù hợp.
- Cách DL hoạt động: rút kết luận giống con người từ dữ liệu có cấu trúc logic, dùng cấu trúc nhiều lớp; mạng nơ-ron mô phỏng não trong nhận diện mẫu và phân loại; mỗi lớp như một bộ lọc (filter) xử lý dữ liệu để ra kết quả đúng.

### Bài 2. Overview and Tools — Python, TensorFlow, PyTorch, Jupyter (4:46)

- Python thống trị DL: đơn giản, thư viện phong phú, cộng đồng lớn; xử lý dữ liệu, xây mô hình, tích hợp framework.
- Thư viện: Seaborn (thống kê, heatmap, phân phối); Matplotlib (cột, scatter, đường); Scikit-learn (khai thác/phân tích dữ liệu, xây trên NumPy/Matplotlib, mã nguồn mở); Pandas (làm sạch/xử lý dữ liệu — data wrangling, gộp nhóm, trực quan hóa); NumPy (phép toán mảng/ma trận).
- TensorFlow (Google, mã nguồn mở): sẵn sàng cho production, trực quan hóa mạnh, API cấp cao Keras giúp phát triển/triển khai dễ trên nhiều nền tảng.
- PyTorch (Facebook/Meta, mã nguồn mở): đồ thị tính toán động (dynamic computational graph), linh hoạt, phổ biến trong nghiên cứu và prototype nhanh, debug trực quan hơn đồ thị tĩnh của TensorFlow đời đầu. Quy trình: chuẩn bị dữ liệu → chuyển thành tensor → xây mô hình → đưa dữ liệu vào → dự đoán → đánh giá → cải thiện → lưu/nạp lại mô hình. Khi xây mô hình cần hàm mất mát (loss function), bộ tối ưu (optimizer), vòng lặp huấn luyện (training loop).
- Jupyter Notebook: môi trường tương tác gộp code + kết quả + văn bản giải thích (Markdown) trong một tài liệu; lý tưởng để thử nghiệm mô hình, trực quan hóa dữ liệu, ghi lại quá trình phát triển; mã nguồn mở, hỗ trợ nhiều ngôn ngữ, tích hợp cloud.

## Phần 2 — Math Essentials for Deep Learning

### Bài 3. Linear Algebra Refresher — Matrices, Vectors, Dot Products (9:14)

- Vector: danh sách có thứ tự các số, biểu diễn độ lớn và hướng; trong DL vector biểu diễn đầu vào/đầu ra của mạng nơ-ron. Ví dụ NumPy: `a = np.array([2,3])`, `b = np.array([1,4])`; `a+b = [3,7]`; `a−b = [1,−1]`; `a*b = [2,12]` (nhân từng phần tử).
- Ma trận: tập hợp số theo hàng/cột; biểu diễn trọng số giữa các lớp hoặc một bộ dữ liệu. Ví dụ: `A = [[1,2],[3,4]]`, `B = [[5,6],[7,8]]`; `A+B = [[6,8],[10,12]]`; `np.dot(A,B) = [[19,22],[43,50]]`.
- Tích vô hướng (dot product): một nơ-ron tính tổng có trọng số của đầu vào. Ví dụ: `inputs = [0.5, 0.9]`, `weights = [0.3, 0.7]`, `bias = 0.1`; `output = np.dot(inputs, weights) + bias = 0.5×0.3 + 0.9×0.7 + 0.1 = 0.88`. Phép toán này lặp lại hàng nghìn lần ở mọi lớp của mạng nơ-ron sâu.

### Bài 4. Calculus Basics — Gradients, Chain Rule (10:29)

- Gradient cho biết hàm thay đổi bao nhiêu theo đầu vào và hướng nào cần di chuyển để giảm loss; một biến thì gradient là đạo hàm; nhiều biến thì gradient là vector các đạo hàm riêng.
- Gradient số: `f(x) = x²`, tại `x = 3.0`, `h = 1e-5`, gradient ≈ `[f(x+h) − f(x−h)] / (2h) ≈ 6`.
- Gradient nhiều chiều: `f(x,y) = x² + y²` tại `(2, 3)`: `∂f/∂x = 2x = 4`, `∂f/∂y = 2y = 6`; vector gradient chỉ hướng hàm tăng nhanh nhất.
- Chain rule (quy tắc chuỗi): nền tảng toán học của backpropagation. Ví dụ: `u = 2x + 3`, `y = u²`, với `x = 2`: xuôi `u = 7`, `y = 49`; ngược `dy/du = 2u = 14`, `du/dx = 2`, `dy/dx = 28`. Trong DL quá trình này lặp lại trên hàng triệu tham số.

### Bài 5. Probability & Statistics in DL (8:48)

- Xác suất là nền tảng của mọi dự đoán; điểm số lớp mà mạng xuất ra thực chất là ước lượng xác suất lớp đó đúng.
- Softmax: `logits = [2.0, 1.0, 0.1]` → probabilities `[0.659, 0.242, 0.099]`, tổng bằng 1, mô hình tự tin ~66% vào lớp đầu.
- Chuẩn hóa dữ liệu: `data = [10, 20, 30, 40, 50]`, mean = 30, std ≈ 14.14, normalized = `(data − mean)/std = [−1.41, −0.71, 0, 0.71, 1.41]`. Chuẩn hóa giúp mọi đặc trưng đóng góp ngang nhau; nếu không, mô hình hội tụ chậm hoặc thiên lệch về giá trị số lớn. Thống kê đứng sau batch normalization, tính loss và regularization.
- Phân phối Gauss ước lượng likelihood: `norm.pdf(1.5, 0, 1) ≈ 0.1295` (trung bình 0, độ lệch chuẩn 1). Dùng trong variational autoencoder (VAE) và mạng nơ-ron Bayes.

### Bài 6. Activation Functions — Sigmoid, Tanh, ReLU, Softmax (9:35)

- Sigmoid: `σ(x) = 1/(1+e^(−x))`, đầu ra (0, 1), hợp phân loại nhị phân; nhược điểm vanishing gradient làm mạng sâu huấn luyện chậm.
- Tanh: đầu ra (−1, 1), thường hội tụ nhanh hơn sigmoid; hợp lớp ẩn vì đầu ra cân bằng quanh 0.
- ReLU: `ReLU(x) = max(0, x)`, phổ biến nhất — huấn luyện nhanh, giảm vanishing gradient; nhược điểm "dying ReLU" (nơ-ron chết khi đầu vào âm, gradient = 0), khắc phục bằng Leaky ReLU và ELU.
- Softmax: biến điểm số thành xác suất cộng lại bằng 1, dùng ở lớp đầu ra phân loại nhiều lớp; ví dụ `[2.0, 1.0, 0.1] → [0.659, 0.242, 0.099]`.
- Chọn đúng hàm kích hoạt có thể thay đổi đáng kể hiệu năng mô hình.

### Bài 7. Understanding Loss Functions (9:26)

- MSE (hồi quy): `mse = np.mean((y_true − y_pred)²)`; ví dụ `y_true = [4, 6]`, `y_pred = [3.5, 5.0]`; lỗi lớn bị phạt nặng hơn vì bình phương. ⚠️ Lưu ý: tính lại từ số liệu nghe được cho kết quả 0,625, trong khi lời giảng đọc kết quả hiển thị là 0,5 — có thể số liệu trên màn hình khác lời đọc, cần đối chiếu khi xem lại bài.
- Binary Cross-Entropy (phân loại nhị phân, vd spam/không spam): `loss = −mean(y_true·log(y_pred) + (1−y_true)·log(1−y_pred))`; ví dụ `y_true = [1, 0, 1]`, `y_pred = [0.9, 0.2, 0.8]` → loss ≈ 0,18; loss tăng mạnh khi mô hình dự đoán sai một cách tự tin.
- Categorical Cross-Entropy (phân loại nhiều lớp): `loss = −sum(y_true·log(y_pred)) / số mẫu`; ví dụ `y_true = [[1,0,0],[0,1,0]]`, `y_pred = [[0.8,0.1,0.1],[0.2,0.7,0.1]]` → loss ≈ 0,29; thường dùng kèm Softmax.
- Chọn đúng hàm loss là yếu tố quyết định việc huấn luyện mạng nơ-ron.

## Phần 3 — Neural Networks Basics

### Bài 8. Perceptron & Multi-layer Perceptron (MLP) (8:53)

- Perceptron là một nơ-ron đơn: tính tổng có trọng số `z = np.dot(inputs, weights) + bias` rồi qua hàm bước (step function): `y = 1` nếu `z > 0`, ngược lại `y = 0`. Ví dụ: `inputs = [1, 0, 1]`, `weights = [0,5; −0,6; 0,3]`, `bias = 0,1` → `z = 0,9` → `y = 1`.
- Perceptron chỉ tách được dữ liệu phân tách tuyến tính (linearly separable) — không giải được bài toán phi tuyến như XOR.
- MLP xếp nhiều lớp nơ-ron (mỗi nơ-ron chỉ nối với nơ-ron lớp tiếp theo) nên giải được bài toán phi tuyến.
- Thực hành bằng sklearn: tạo dữ liệu hình trăng lưỡi liềm `make_moons(n_samples=200, noise=0,2, random_state=42)`, chia train/test (`test_size=0,2`), dùng `MLPClassifier(hidden_layer_sizes=(5,), activation='tanh', max_iter=1000)`, rồi `fit` → `predict` → tính `accuracy_score`.

### Bài 9. Forward and Backward Propagation (8:29)

- Lan truyền thuận (forward): đưa dữ liệu đầu vào qua mạng để dự đoán; mỗi đầu vào nhân với trọng số, cộng bias rồi qua hàm kích hoạt. Ví dụ một nơ-ron với hàm sigmoid `σ(x) = 1/(1+e^(−x))`: `z = np.dot(inputs, weights) + bias`, `output = sigmoid(z) ≈ 0,6083`.
- Lan truyền ngược (backward): sau khi dự đoán, tính hàm mất mát (độ lệch so với giá trị thật) rồi truyền lỗi ngược lại để chỉnh trọng số. Ví dụ: `y_true = 1`, `y_pred ≈ 0,6083`; `loss = (y_true − y_pred)² ≈ 0,1534`; `dL/dy_pred = −2(y_true − y_pred)`; đạo hàm sigmoid `dy/dz = y_pred(1 − y_pred)`; `dL/dz = dL/dy × dy/dz ≈ −0,1868`; mạng cập nhật trọng số theo hướng ngược với gradient (gradient descent).

### Bài 10. Gradient Descent & Optimization (8:36)

- Gradient descent: ví dụ đứng trên đỉnh núi bị bịt mắt, mỗi bước cảm nhận độ dốc rồi bước nhỏ xuống dốc; công thức cập nhật `w_mới = w_cũ − lr × gradient`.
- Ví dụ hàm bậc hai `loss(w) = w² − 4w + 4 = (w−2)²`, `gradient = 2w − 4`, cực tiểu tại `w = 2`; với `w = 0`, `lr = 0,1`, chạy 10 vòng lặp thì `w` tiến dần về 2 và loss giảm dần (bước 5: `w ≈ 1,3446`, `loss ≈ 0,4295`).
- Ba optimizer: SGD — cập nhật theo mini-batch thay vì toàn bộ dữ liệu nên nhanh và mở rộng tốt, ví dụ `lr = 0,01`; Momentum — `momentum = 0,9`, thêm "vận tốc" giúp đi đúng hướng và làm mượt dao động; Adam (Adaptive Moment Estimation) — tự điều chỉnh learning rate cho từng tham số, kết hợp momentum và RMSprop, ví dụ `lr = 0,001`, là optimizer phổ biến nhất trong deep learning.

### Bài 11. Implementing Neural Nets from Scratch (NumPy) (14:45)

- Mạng nơ-ron là các lớp nơ-ron: mỗi lớp tính tổng có trọng số `z = W·x + b` rồi qua hàm kích hoạt (sigmoid/ReLU), tính loss và cập nhật trọng số bằng lan truyền ngược. Định nghĩa `sigmoid(x) = 1/(1+e^(−x))` và `sigmoid_derivative(x) = x(1−x)`.
- Ví dụ bài toán XOR (bài toán kinh điển mà perceptron đơn không giải được, cần lớp ẩn): `X = [[0,0],[0,1],[1,0],[1,1]]`, `y = [[0],[1],[1],[0]]`; `np.random.seed(0)`; `W1` kích thước (2,2), `W2` kích thước (2,1); huấn luyện 10.000 epoch: lan truyền thuận `z1 = X·W1`, `a1 = sigmoid(z1)`, `z2 = a1·W2`, `a2 = sigmoid(z2)`; lan truyền ngược `error = y − a2`, `d2 = error × sigmoid'(a2)`, `d1 = d2·W2ᵀ × sigmoid'(a1)`; cập nhật `W2 += a1ᵀ·d2 × 0,1` và `W1 += … × 0,1` (learning rate 0,1); sau huấn luyện đầu ra `a2` gần đúng bảng XOR, chứng tỏ mạng đã học được mẫu XOR.
- Ví dụ thứ hai — phân loại chữ số mini: dữ liệu giả 10 mẫu, 5 đặc trưng (`X = np.random.rand(10,5)`), mạng 5 đầu vào → lớp ẩn 8 nơ-ron → 10 đầu ra (10 lớp chữ số), `output.shape = (10,10)`; toàn bộ chỉ dùng toán thuần NumPy, không cần framework.

## Phần 5 — Training & Regularization (bài 16–19, học 22/11 ~18:12–18:52)

### Bài 16. Weight Initialization Techniques (9:29)

- Khởi tạo trọng số quyết định tốc độ hội tụ và tránh vanishing/exploding gradient; tham số trainable cần khởi tạo bằng giá trị ngẫu nhiên nhỏ trước huấn luyện.
- Khởi tạo ngẫu nhiên mặc định của Keras — tốt hơn 0 nhưng chưa tối ưu: `model = Sequential([Dense(8, activation='relu', input_shape=(10,))])`.
- Khởi tạo 0 — thực hành xấu: học chậm, nơ-ron bão hòa, gradient không ổn định; mọi nơ-ron học giống nhau, không phá vỡ tính đối xứng: `from tensorflow.keras.initializers import Zeros; Dense(8, activation='relu', input_shape=(10,), kernel_initializer=Zeros())`.
- Xavier/Glorot — cân bằng phương sai đầu vào/đầu ra qua các lớp, chống vanishing gradient, hợp với tanh và sigmoid: `from tensorflow.keras.initializers import GlorotUniform; Dense(16, activation='tanh', input_shape=(10,), kernel_initializer=GlorotUniform())` rồi `Dense(1, activation='sigmoid')`; GlorotUniform lấy mẫu từ phân phối đều giữ tín hiệu cân bằng.
- He — phổ biến nhất cho lớp ReLU: HeNormal lấy mẫu từ phân phối chuẩn tối ưu cho ReLU, huấn luyện nhanh và ổn định, dùng trong CNN và mạng sâu hiện đại: `from tensorflow.keras.initializers import HeNormal; Dense(32, activation='relu', input_shape=(10,), kernel_initializer=HeNormal()), Dense(1, activation='sigmoid')`.

### Bài 17. Batch Normalization (8:10)

- Kỹ thuật tăng tốc và ổn định huấn luyện. Vấn đề: internal covariate shift — phân phối đầu vào của mỗi lớp liên tục thay đổi khi mô hình học.
- Batch Normalization chuẩn hóa đầu vào mỗi lớp về trung bình ≈ 0, phương sai ≈ 1.
- So sánh: mô hình không BN: `Sequential([Dense(64, activation='relu', input_shape=(20,)), Dense(32, activation='relu'), Dense(1, activation='sigmoid')])`; compile với optimizer Adam, loss binary_crossentropy, metrics accuracy. Mô hình có BN: chèn `BatchNormalization()` sau mỗi Dense (sau Dense 64 và sau Dense 32).
- Import: `from tensorflow.keras.layers import Dense, BatchNormalization; from tensorflow.keras.optimizers import Adam`. Kết quả: mô hình có BN huấn luyện nhanh hơn, đường accuracy mượt hơn.

### Bài 18. Dropout and Other Regularization Methods (9:12)

- Regularization chống overfitting — mô hình học thuộc cả nhiễu trên dữ liệu train nên kém trên dữ liệu chưa thấy; regularization hạn chế mô hình để khái quát tốt hơn.
- Dropout: mỗi lớp tắt ngẫu nhiên một tỉ lệ nơ-ron, buộc mô hình học biểu diễn phân tán, robust: `from tensorflow.keras.layers import Dense, Dropout; model = Sequential([Dense(128, activation='relu', input_shape=(784,)), Dropout(0.5), Dense(64, activation='relu'), Dropout(0.3), Dense(10, activation='softmax')])`; `model.summary()` — ví dụ phân loại chữ số (đầu vào 784, đầu ra 10 lớp softmax).
- L2 regularization (weight decay): phạt trọng số lớn, giữ trọng số nhỏ/đơn giản, biên quyết định mượt hơn; hình phạt tỉ lệ với bình phương trọng số cộng vào hàm loss: `from tensorflow.keras import regularizers; Dense(64, activation='relu', kernel_regularizer=regularizers.l2(0.01), input_shape=(784,))`.
- Data augmentation: hữu ích cho mô hình ảnh — tạo mẫu train mới bằng cách biến đổi nhẹ mẫu cũ (xoay, lật, zoom): `from tensorflow.keras.preprocessing.image import ImageDataGenerator; datagen = ImageDataGenerator(rotation_range=20, horizontal_flip=True, zoom_range=0.2); train_generator = datagen.flow_from_directory('train_data', batch_size=32)`. Giúp khái quát trên các biến thể thực tế mà không cần thêm dữ liệu.

### Bài 19. Optimizers: SGD, Adam, RMSProp, etc. (7:17)

- Optimizer cập nhật trọng số để tối thiểu hóa hàm loss — dẫn mô hình đi qua "loss landscape" tới điểm thấp nhất, quyết định kích thước và hướng mỗi bước cập nhật.
- SGD (Stochastic Gradient Descent): đơn giản nhưng chậm, dễ kẹt ở cực tiểu cục bộ; mỗi lần cập nhật dùng một tập con ngẫu nhiên nên lặp nhanh: `from tensorflow.keras.optimizers import SGD; model.compile(optimizer=SGD(learning_rate=0.01), loss='binary_crossentropy', metrics=['accuracy'])`.
- SGD + momentum: thêm thành phần vận tốc, ghi nhớ gradient trước để đi đúng hướng, làm mượt đường học, giảm dao động; momentum=0.9 nghĩa là giữ 90% hướng trước đó: `SGD(learning_rate=0.01, momentum=0.9)`.
- RMSProp: tự điều chỉnh learning rate riêng cho từng tham số theo trung bình động của độ lớn gradient gần đây; hợp với bài toán non-stationary như RNN/dữ liệu nhiễu: `from tensorflow.keras.optimizers import RMSprop; model.compile(optimizer=RMSprop(learning_rate=0.01), loss='categorical_crossentropy', metrics=['accuracy'])`.
- Adam (Adaptive Moment Estimation): kết hợp momentum + RMSProp; nhanh, thích ứng, lựa chọn mặc định cho hầu hết bài toán từ nhận dạng ảnh đến NLP: `from tensorflow.keras.optimizers import Adam; model.compile(optimizer=Adam(learning_rate=0.01), loss='sparse_categorical_crossentropy', metrics=['accuracy'])`.
- Gợi ý của giảng viên: dùng Adam cho tác vụ chung; RMSProp khi huấn luyện không ổn định; SGD + momentum khi cần kiểm soát chặt quá trình huấn luyện.

## Phần 6 — Convolutional Neural Networks (bắt đầu bài 20, học 22/11 ~18:52)

### Bài 20. CNN Architecture Explained (4:55)

- CNN là phiên bản nâng cao của ANN, thiết kế để trích xuất đặc trưng từ dữ liệu dạng lưới (grid), đặc biệt là ảnh/video; dùng trong computer vision.
- Kiến trúc: ảnh đầu vào → lớp tích chập (convolutional) → lớp pooling → flattening → lớp dense → đầu ra; CNN biến đổi đầu vào thành dạng dễ xử lý hơn nhưng vẫn giữ các yếu tố quan trọng cho dự đoán.
- Lớp tích chập: nền tảng của CNN, thực hiện phép tích chập bằng kernel/filter quét toàn bộ ảnh, di chuyển ngang/dọc theo stride; kernel nhỏ hơn ảnh nhưng sâu hơn — ảnh có 3 kênh RGB thì kernel có độ sâu trải đủ 3 kênh.
- Lớp pooling: giảm chiều dữ liệu, giảm chi phí tính toán; hai loại: Max Pooling (trả về giá trị lớn nhất trong vùng kernel bao phủ) và Average Pooling (trả về giá trị trung bình trong vùng đó).
- Lớp fully connected: làm việc với đầu vào đã flatten — mỗi đầu vào nối với mọi nơ-ron, vector đã flatten đi qua các lớp tiếp theo để thực hiện phép toán/phân loại; thường nằm ở cuối kiến trúc.

## ⚠️ Khoảng trống ghi chú — bài 21–43 (đã hoàn thành trên Udemy, chưa có tóm tắt)

- Các bài 21–43 đã được Udemy đánh dấu hoàn thành trước phiên 23/11 ~01:37 (tiến độ đầu phiên 43/46), nhưng không có báo cáo/tóm tắt nào về các bài này về tới file này. Không bịa nội dung — phần này để trống cho tới khi đối chiếu lại được nội dung từng bài.

## Phần 13 — (bài 44–45, học 23/11 ~01:37–02:36)

### Bài 44. Data Augmentation & Synthetic Data (17 phút)

- Data augmentation: tạo biến thể mới từ dữ liệu hiện có bằng các phép biến đổi (xoay, lật…) mà không làm đổi ý nghĩa dữ liệu; giúp mô hình khái quát hóa tốt hơn, đặc biệt khi thiếu dữ liệu huấn luyện.
- Demo tăng cường ảnh bằng Keras ImageDataGenerator: `rotation_range=20, width_shift_range=0.2, height_shift_range=0.2, horizontal_flip=True`; dùng `datagen.flow(...)` sinh ảnh mẫu rồi vẽ lưới 3×3 so sánh ảnh gốc và ảnh đã tăng cường (ảnh MNIST 28×28, cmap='gray') — kết luận: dù chỉ có ít ảnh, các phép biến đổi nhân bản tập dữ liệu và làm mô hình robust hơn.
- Dữ liệu tổng hợp (synthetic data): dữ liệu tạo nhân tạo, không thu thập từ thực tế; hữu ích khi thu thập dữ liệu thật tốn kém, mất thời gian hoặc bị giới hạn.
- Demo: tạo tập phân loại tổng hợp 2 chiều bằng `make_moons(n_samples=1000, noise=0.2, random_state=42)`, trực quan hóa bằng `plt.scatter(x[:,0], x[:,1], c=y, cmap='coolwarm')`; chia train/test bằng `train_test_split(x, y, test_size=0.2)`; xây MLP `models.Sequential([Dense(16, activation='relu', input_shape=(2,)), Dense(8, activation='relu'), Dense(1, activation='sigmoid')])`; compile với loss binary_crossentropy, metrics accuracy; fit epochs=20, validation_data=(X_test, y_test); evaluate → độ chính xác kiểm tra cuối cùng 86%. Giảng viên nhấn mạnh dữ liệu tổng hợp rất tốt để kiểm tra và tạo nguyên mẫu mô hình trước khi áp dụng dữ liệu thực.

### Bài 45. Using MLflow and Experiment Tracking (9 phút)

- MLflow: công cụ theo dõi thí nghiệm (experiment tracking), quản lý phiên bản mô hình và đảm bảo tính tái lập (reproducibility); ghi lại tham số, chỉ số (metrics) và mô hình ở một nơi.
- Demo theo dõi thí nghiệm hồi quy tuyến tính: tạo dữ liệu tổng hợp `X = np.random.randn(100, 1) * 10, y = 3*X + nhiễu`; `train_test_split(X, y, test_size=0.2, random_state=42)`. Trong `with mlflow.start_run()`: huấn luyện `LinearRegression().fit(X_train, y_train)`; dự đoán `y_pred = model.predict(X_test)`; tính `MSE = mean_squared_error(y_test, y_pred)`. Ghi log: `mlflow.log_param("fit_intercept", model.fit_intercept)`, `mlflow.log_param("normalize", False)`; `mlflow.log_metric("mse", mse)`; `mlflow.sklearn.log_model(model, "linear_regression_model")`; in MSE. Xem thí nghiệm trong MLflow UI (`mlflow ui`): thấy các tham số, chỉ số (MSE) đã log và phiên bản mô hình đã lưu.
- Kết quả demo: MSE ≈ 1,07 (nghe được "1.0695" trong âm thanh; bản ghi âm tự động có nhiễu nên con số này nên đối chiếu lại khi xem lại video).

### Bài 46. Ethics and Bias in Deep Learning (9 phút) — HỌC XONG 23/11 ~03:05–03:24, khóa hoàn thành 46/46 (100%)

- ⚠️ Lưu ý nguồn: transcript trên thanh bên Udemy không hiện dòng nào; file phụ đề .vtt không mở trực tiếp được. Tóm tắt dưới đây dựa trên việc nghe toàn bộ audio video 0:00–8:51 và code hiển thị trên màn hình. Chỗ nào nghe không rõ được ghi rõ là "nghe được"/"chưa rõ" — không bịa.
- Mở đầu: đạo đức (ethics) và thiên kiến (bias) là chủ đề then chốt với bất kỳ người làm AI nào; đạo đức và phát hiện thiên kiến là thiết yếu đối với AI có trách nhiệm (responsible AI). Bài hứa khám phá ví dụ phát hiện thiên kiến trong một tập dữ liệu đơn giản (có nhắc "cân bằng lớp trong phân loại" ở mở đầu nhưng nghe không rõ, và phần còn lại chỉ triển khai một ví dụ duy nhất là thiên kiến giới tính về lương).
- Khái niệm: ngay cả một mô hình đơn giản cũng có thể vô tình thiên vị một nhóm nếu dữ liệu có vấn đề. Ý cốt lõi lặp lại ở cuối bài: thiên kiến nằm trong dữ liệu lịch sử, mô hình học theo dữ liệu đó rồi dự đoán thiên vị; phát hiện sớm cho phép sửa dữ liệu trước khi triển khai.
- Ví dụ duy nhất — dự đoán lương theo giới tính (pandas DataFrame):
  - `yearsExperience: [1, 2, 3, 4, 5, 6, 7, 8]`
  - `Gender: ["male", "female", "male", "female", "male", "female", "male", "female"]`
  - `salary: [50, 48, 60, 50, 70, 52, 80, 54]`
  - Cùng số năm kinh nghiệm tăng dần: lương nam 50, 60, 70, 80 (tăng nhanh), lương nữ 48, 50, 52, 54 (tăng rất chậm) — thiên kiến lịch sử "nhúng" trong dữ liệu mẫu.
- Mã hoá giới tính: `data["GenderEncoded"] = data["Gender"].map({"male": 0, "female": 1})`; `X = data[["yearsExperience", "GenderEncoded"]]`, `y = data["salary"]`; `train_test_split(X, y, test_size=0.25, random_state=42)` (lúc gõ màn hình có lúc hiện 0.2, bản cuối là 0.25); `LinearRegression()`, `fit`, `predict`, `mean_squared_error`, in Predictions và MSE. Lưu ý: đây là hồi quy tuyến tính của scikit-learn để minh hoạ, KHÔNG phải mạng nơ-ron / mô hình deep learning. Giữa bài code lỗi cú pháp do thiếu dấu phẩy sau danh sách Gender, giảng viên sửa rồi chạy lại.
- Kết quả (mức "nghe được", chưa khẳng định toàn bộ): một giá trị dự đoán đọc là 36,57 và MSE là 65,30; toàn bộ mảng dự đoán không rõ trong bản nghe. Kết luận: mô hình dự đoán lương cao hơn cho nam do thiên kiến trong dữ liệu lịch sử; phát hiện sớm cho phép sửa tập dữ liệu trước khi triển khai (câu về cách sửa nghe không rõ từ).
- Bài KHÔNG đưa: định nghĩa chính thức về chỉ số công bằng, luật/quyền riêng tư/minh bạch cụ thể, hay danh sách biện pháp giảm thiên kiến có hệ thống (loại bỏ biến nhạy cảm, tái cân bằng dữ liệu, kiểm tra theo nhóm) — không ghi những điều này như nội dung của bài.
- Cách phát hiện/giảm thiên kiến theo đúng những gì bài làm: (1) nhìn trực tiếp vào dữ liệu theo nhóm (lương theo giới tính và kinh nghiệm); (2) đưa biến giới tính vào mô hình minh hoạ để thấy nó ảnh hưởng tới dự đoán; (3) chạy mô hình, xem dự đoán và MSE, đối chiếu: mô hình dự đoán lương nam cao hơn; (4) kết luận cần phát hiện sớm và sửa dữ liệu trước khi triển khai.
- Áp dụng thực tế (suy ra từ bài, không phải lời giảng viên): (1) Xây AI agent: kiểm tra dữ liệu huấn luyện theo nhóm (giới tính, vùng miền, nhóm người dùng…), so sánh dự đoán giữa các nhóm, cẩn trọng khi đưa thuộc tính nhạy cảm làm đặc trưng, phát hiện sớm ở giai đoạn dữ liệu. (2) Làm video: khi dùng AI gợi ý/viết kịch bản/lồng tiếng, kiểm tra đầu ra có thiên vị một nhóm khán giả hay giọng điệu/hình ảnh nào không. (3) App điện: nếu có mô hình dự đoán (mức tiêu thụ, ưu tiên hỗ trợ, phân loại khách hàng), kiểm tra dữ liệu lịch sử có lệch theo nhóm khách hàng nào không, đối chiếu dự đoán theo nhóm, sửa dữ liệu/rà soát trước khi triển khai.

## Tiến độ — HOÀN THÀNH KHÓA

- **46/46 bài (100%), 23/11 ~03:24.** Phần 13 "Best Practices & Industry Use" đạt 4/4, tất cả các phần hoàn thành. Udemy báo "Chứng chỉ hoàn thành khóa học của bạn hiện đã có" — chưa bấm nhận chứng chỉ (không cần thiết cho việc học; nhận sau nếu Hoai cần).
- ⚠️ File này vẫn thiếu tóm tắt bài 21–43 (đã hoàn thành trên Udemy từ trước nhưng không có báo cáo về); không bịa nội dung.
