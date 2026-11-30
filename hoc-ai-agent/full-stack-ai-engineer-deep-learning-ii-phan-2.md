# Full Stack AI Engineer 2026 - Deep Learning - II — Ghi chú học (phần 2)

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (Data Science Academy × School of AI, Udemy)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Đăng ký: 22/11/2026, 0đ với mã NOVFREE01 (giá gốc 399.000₫), mã đơn 2228976169
- Quy mô: 47 bài, 10 mục, 6h15m — 4.6★, 8.156 học viên, cập nhật 2/2026
- Tiến độ: Mục 1 xong (bài 1–5/47) + Mục 2 xong (bài 6–10/47, đọc qua transcript, 22/11 ~02:40). Bài tiếp theo: bài 11 "Why Activation Functions Are Needed" (Mục 3).
- Lưu ý: tiến độ Udemy vẫn hiện 0/47 vì video chưa xem hết/mark hoàn thành — nội dung đã đọc đầy đủ qua transcript.

## Mục 2 — Neural Network Fundamentals (bài 6–10, 56 phút)

### Bài 6 — Biological Inspiration of Neural Networks (10 phút)

- Mạng nơ-ron lấy cảm hứng từ não người nhưng KHÔNG phải mô phỏng sinh học — chỉ là mô hình toán học trừu tượng, đơn giản hóa việc học từ trải nghiệm.
- Não học bằng cách thay đổi kết nối: đường truyền dùng thường xuyên thì mạnh lên, ít dùng thì yếu đi (tính dẻo synap — synaptic plasticity).
- Nơ-ron sinh học: sợi nhánh (dendrites) nhận tín hiệu → thân tế bào tích hợp → nếu đủ mạnh thì kích hoạt, truyền qua sợi trục (axon); synap điều chỉnh độ mạnh tín hiệu.
- Ánh xạ sang toán học: dendrites = đầu vào số, synap = trọng số (weights), thân tế bào = tổng có trọng số, axon = đầu ra qua hàm kích hoạt.
- Mạng cố tình bỏ qua tín hiệu hóa học, mệt mỏi, thời gian phát xung để đổi lấy khả năng tính toán và mở rộng.
- Vì sao mô hình này hiệu quả: xử lý song song, học phân tán (tri thức nằm rải khắp các kết nối), chịu lỗi tốt, càng nhiều dữ liệu càng tốt.
- Cảnh báo thực tế: mạng nơ-ron không có ý thức, suy luận hay hiểu biết — chỉ nhận dạng mẫu; giỏi việc hẹp, không có trí tuệ tổng quát, nên đừng kỳ vọng quá mức khi thiết kế hệ thống.
- Ứng dụng: tư duy theo "kết nối – dòng tín hiệu – điều chỉnh trọng số" giúp suy luận về hành vi mạng, gỡ lỗi, và hiểu gradient descent/backpropagation ở các mục sau.

### Bài 7 — Artificial Neurons & Perceptrons (11 phút)

- Nơ-ron nhân tạo là khối xây dựng cơ bản của mọi mạng: nhận nhiều đầu vào số, nhân mỗi đầu vào với một trọng số (độ quan trọng), cộng tổng có trọng số, cộng thêm độ chệch (bias — dịch ngưỡng kích hoạt, không có bias thì nhiều mẫu không học được), rồi qua hàm kích hoạt để tạo tính phi tuyến (không có nó thì mạng suy biến thành mô hình tuyến tính).
- Công thức: z = w·x + b, rồi y = f(z).
- Perceptron (Frank Rosenblatt, 1957) là dạng nơ-ron đơn giản nhất: đầu ra nhị phân 0/1, phân loại tuyến tính bằng một đường thẳng/siêu phẳng, học bằng cách điều chỉnh trọng số theo lỗi phân loại, dùng hàm bước (step function) theo ngưỡng.
- Quy trình quyết định 3 bước: tính tổng có trọng số + bias → áp dụng hàm bước theo ngưỡng (thường là 0) → xuất nhãn lớp 0 hoặc 1.
- Giới hạn: perceptron một lớp chỉ học được biên quyết định tuyến tính — bài toán XOR là ví dụ nổi tiếng không thể giải bằng một perceptron duy nhất (Minsky & Papert, 1969), khiến nghiên cứu mạng nơ-ron chững lại một thời gian.
- Đột phá: xếp chồng nhiều nơ-ron thành các lớp (đầu vào – ẩn – đầu ra) để học biên phi tuyến; mỗi lớp biến đổi dữ liệu thành biểu diễn ngày càng trừu tượng, mạng đủ sâu có thể xấp xỉ mọi hàm liên tục (bộ xấp xỉ hàm phổ quát).
- Ứng dụng: hiểu giới hạn của perceptron giải thích vì sao deep learning cần chiều sâu và tính phi tuyến.

### Bài 8 — Network Architecture: Layers, Weights, Biases (10 phút)

- Lớp đầu vào là cổng nhận dữ liệu thô, không học, không biến đổi — mỗi nơ-ron là một đặc trưng (ảnh: mỗi pixel là một đầu vào; bảng: mỗi cột là một đầu vào; văn bản: mỗi chiều của embedding là một đầu vào).
- Lớp ẩn là nơi học thực sự diễn ra: mỗi nơ-ron tính tổng có trọng số + kích hoạt; càng sâu, biểu diễn càng trừu tượng (ảnh: lớp đầu phát hiện cạnh, lớp giữa phát hiện hình dạng, lớp sâu nhận diện vật thể — học phân cấp).
- Lớp đầu ra dịch biểu diễn đã học thành dự đoán, thiết kế theo bài toán: hồi quy → 1 nơ-ron, giá trị liên tục; phân loại nhị phân → 1 nơ-ron + sigmoid → xác suất; phân loại đa lớp → nhiều nơ-ron + softmax → phân phối xác suất tổng bằng 1.
- Trọng số là tham số học cốt lõi: trọng số lớn khuếch đại tín hiệu, nhỏ thì giảm; được điều chỉnh bằng backpropagation (so dự đoán với thực tế, tính lỗi, cập nhật trọng số để giảm lỗi, lặp hàng nghìn–triệu lần); toàn bộ tri thức của mô hình đã huấn luyện nằm trong trọng số — lưu mô hình chính là lưu trọng số.
- Độ chệch (bias) dịch ngưỡng kích hoạt: không có bias thì mọi biên quyết định bị ép đi qua gốc tọa độ; bias cho phép nơ-ron kích hoạt ngay cả khi đầu vào bằng 0.
- Mỗi lớp đều lặp cùng một phép tính hai bước: biến đổi tuyến tính (trọng số + bias) rồi hàm kích hoạt phi tuyến.
- Lan truyền xuôi (forward propagation): dữ liệu đi từ lớp đầu vào tới đầu ra, từng lớp biến đổi rồi chuyển tiếp — đây là giai đoạn dự đoán, dùng cả khi huấn luyện lẫn suy luận.
- Ứng dụng: kiến trúc quá đơn giản thì underfit, quá phức tạp thì overfit; thiết kế kiến trúc tốt giúp hội tụ nhanh hơn, tổng quát tốt hơn và triển khai được trên hệ thống hạn chế tài nguyên — đây là kỹ năng cốt lõi của kỹ sư AI.

### Bài 9 — Forward Propagation Explained Intuitively (11 phút)

- Lan truyền xuôi là quá trình biến đầu vào thô thành dự đoán: dữ liệu đi qua từng lớp, mỗi bước được biến đổi tinh chỉnh hơn.
- Điểm quan trọng: lan truyền xuôi KHÔNG hề học — mạng chỉ dùng trọng số hiện tại để tính đầu ra, tức là "dự đoán tốt nhất với những gì nó đang biết".
- Bắt đầu ở lớp đầu vào: tổ chức dữ liệu thành số (giá nhà: diện tích, số phòng ngủ, vị trí; ảnh: giá trị RGB của từng pixel; ngôn ngữ: embedding số mang ý nghĩa ngữ nghĩa).
- Phép tính đầu tiên: nhân mỗi đầu vào với trọng số, cộng tổng, cộng bias — gọi là biến đổi tuyến tính; tổng có trọng số là nơi mạng bắt đầu hình thành quyết định.
- Hàm kích hoạt biến đổi tổng này, tạo tính phi tuyến — không có nó thì xếp chồng bao nhiêu lớp cũng chỉ như một mô hình tuyến tính: ReLU (max(0, x), đơn giản, hiệu quả cho lớp ẩn), Sigmoid (0–1, xác suất), Tanh (−1 đến 1); lựa chọn tùy bài toán và vai trò lớp, ảnh hưởng lớn đến hiệu năng.
- Đầu ra của một nơ-ron thành đầu vào của lớp tiếp theo, cứ thế tầng tầng lớp lớp: lớp đầu học mẫu cơ bản, lớp giữa học đặc trưng cấp cao, lớp sâu đưa ra quyết định cuối cùng — "hiểu một lớp là hiểu tất cả các lớp".
- Lớp đầu ra: hồi quy → một giá trị liên tục (giá nhà, nhiệt độ); phân loại nhị phân → sigmoid → xác suất 0–1; đa lớp → softmax → phân phối xác suất.
- Ứng dụng cho kỹ sư AI: hiểu chính xác dự đoán được tạo ra như thế nào giúp gỡ lỗi (truy vết lượt lan truyền xuôi khi mô hình hành xử lạ), và là nền tảng bắt buộc trước khi học backpropagation — không hiểu cách tạo dự đoán thì không hiểu được cách học.

### Bài 10 — Hands-On: Build a Simple Neural Network from Scratch (14 phút)

- Bài thực hành xây mạng nơ-ron hoàn toàn từ đầu, chỉ dùng Python thuần + NumPy, không dùng TensorFlow, PyTorch hay scikit-learn — mục tiêu là hiểu, không phải hiệu năng/quy mô.
- Bài toán hồi quy dự đoán giá nhà từ 2 đặc trưng: diện tích (sq ft) và số phòng ngủ → đầu ra liên tục là giá nhà; trực giác "nhà càng lớn, càng nhiều phòng ngủ thì càng đắt" giúp kiểm chứng mô hình có đang học đúng hướng không.
- Bộ dữ liệu tổng hợp, nhỏ (4 mẫu, 2 đặc trưng) nhưng phản ánh đúng mẫu nhà đất thật, để có thể kiểm tra thủ công từng giá trị — trong thực tế cũng thường bắt đầu bằng dữ liệu khám phá nhỏ trước khi mở rộng lên hàng triệu bản ghi; và lưu ý mạng không "hiểu" nhà hay giá — nó chỉ học một ánh xạ toán học từ đầu vào sang đầu ra.
- NumPy là xương sống của hầu hết framework deep learning (mảng, vector, ma trận); matplotlib chỉ để trực quan hóa (vẽ giá thực tế so với dự đoán).
- Chuẩn bị dữ liệu: ma trận đầu vào X (mỗi hàng là một căn nhà, mỗi cột là một đặc trưng; kích thước 4×2), mảng mục tiêu Y (giá nhà, kích thước 4×1) — căn chỉnh kích thước (shape alignment) là tối quan trọng vì phép nhân ma trận chỉ đúng khi chiều khớp nhau, và đây là nguồn lỗi phổ biến nhất của người mới.
- Chuẩn hóa đặc trưng (feature scaling) là bước quan trọng nhưng hay bị bỏ qua: diện tích 1200–2000 lấn át số phòng ngủ 2–4 nếu đưa giá trị thô vào mạng; chuẩn hóa X về trung bình 0, độ lệch chuẩn 1 giúp gradient ổn định, học không thất thường; cũng cần co giãn cả Y. Trong hệ thống ML thực tế, scaling là bắt buộc — cải thiện mạnh tốc độ hội tụ và độ ổn định.
- Kiến trúc: mạng 3 lớp — đầu vào 2 nơ-ron (mỗi đặc trưng một nơ-ron), một lớp ẩn 3 nơ-ron (đủ để học quan hệ phi tuyến mà hồi quy tuyến tính không bắt được), đầu ra 1 nơ-ron (giá nhà dự đoán); chọn kích thước kiến trúc là cân bằng giữa khả năng biểu diễn và overfitting.
- Khởi tạo: trọng số là số ngẫu nhiên nhỏ để phá vỡ tính đối xứng (trọng số giống nhau thì mọi nơ-ron học giống nhau), bias bắt đầu bằng 0, đặt random seed để tái lập kết quả — thực hành chuyên nghiệp khi gỡ lỗi.
- Lan truyền xuôi: nhân ma trận + bias được z1 → ReLU được A1 → biến đổi tuyến tính nữa ra dự đoán cuối; hồi quy nên không áp hàm kích hoạt ở đầu ra.
- Hàm mất mát MSE (trung bình bình phương sai số) đo độ sai của dự đoán — bình phương giúp mọi lỗi đều dương và phạt nặng sai số lớn; mất mát là tín hiệu quan trọng nhất của huấn luyện, giảm dần nghĩa là đang học.
- Backpropagation: dùng quy tắc dây chuyền (chain rule) để tính gradient cho từng tham số, cho biết nên dịch mỗi trọng số theo hướng nào để giảm lỗi — "không phải phép màu, mà là toán học"; vòng lặp huấn luyện mỗi epoch gồm lan truyền xuôi → tính mất mát → tính gradient → cập nhật trọng số, lặp nhiều lần; tốc độ học (learning rate) quá lớn thì huấn luyện mất ổn định, quá nhỏ thì học rất chậm.
- Trực quan hóa: vẽ giá thực tế so với dự đoán, đường chéo là dự đoán hoàn hảo, điểm gần đường chéo là tốt — biểu đồ giúp phát hiện bias, variance và vấn đề dữ liệu, là công cụ gỡ lỗi và trao đổi không thể thiếu.
- Kết luận của bài: đã tự tay xây xong một mạng nơ-ron hoàn chỉnh (chuẩn bị dữ liệu, scaling, thiết kế kiến trúc, lan truyền xuôi, tính mất mát, huấn luyện, đánh giá) — nền tảng này làm cho backpropagation, optimizer và kiến trúc sâu ở các mục sau dễ nắm bắt hơn nhiều; "không còn đoán mò nữa, mà là làm kỹ thuật".

## Áp dụng vào việc của anh Hoai

- Mục 2 là nền tảng toán cốt lõi của deep learning: công thức z = w·x + b, forward propagation, MSE, backpropagation bằng chain rule — dùng trực tiếp khi build/train model từ đầu trên CPU (kế hoạch GLM-5.3-Flash) và khi đọc/viết code cho model Niên Score (hiện dùng Transformer encoder, nhưng cùng nguyên lý trọng số + lan truyền xuôi + cập nhật theo lỗi).
- Bài 10 cho mẫu code tham chiếu: mạng 3 lớp NumPy thuần (2–3–1) với feature scaling, khởi tạo ngẫu nhiên nhỏ + seed, vòng lặp epoch — có thể chạy thử ngay trên VM để kiểm chứng trước khi áp vào model lớn hơn.
- Bài học thực hành đáng nhớ nhất: shape alignment và feature scaling là hai nguồn lỗi phổ biến nhất của người mới — kiểm tra shape và scale dữ liệu trước khi nghi ngờ kiến trúc.
- Mục 3 tiếp theo (Activation Functions & Loss Functions, 6 bài, 57 phút) sẽ đi sâu ReLU/Sigmoid/Tanh và các hàm mất mát — học tiếp ở đợt sau.
