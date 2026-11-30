# Full Stack AI Engineer 2026 - Deep Learning - II — Ghi chú học

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (Data Science Academy × School of AI, Udemy)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Đăng ký: 22/11/2026, 0đ với mã NOVFREE01 (giá gốc 399.000₫), mã đơn 2228976169
- Quy mô: 47 bài, 10 mục, 6h15m — 4.6★, 8.156 học viên, cập nhật 2/2026
- Tiến độ: Mục 1 xong (bài 1–5/47, đọc qua transcript). Bài tiếp theo: bài 6 "Biological Inspiration of Neural Networks" (Mục 2).
- Lưu ý: tiến độ Udemy vẫn hiện 0/47 vì video chưa xem hết/mark hoàn thành — nội dung đã đọc đầy đủ qua transcript.

## Giáo trình (10 mục, 47 bài)

- Mục 1: Introduction to Deep Learning — 5 bài, 41 phút
- Mục 2: Neural Network Fundamentals — 5 bài, 56 phút
- Mục 3: Activation Functions & Loss Functions — 6 bài, 57 phút
- Mục 4: Training Neural Networks — 5 bài, 40 phút
- Mục 5: Overfitting, Regularization & Generalization — 5 bài, 34 phút
- Mục 6: Deep Learning with PyTorch (or TensorFlow) — 5 bài, 36 phút
- Mục 7: Introduction to Computer Vision — 5 bài, 34 phút
- Mục 8: Introduction to Sequential & Time-Series Models — 5 bài, 33 phút
- Mục 9: Deep Learning Engineering Best Practices — 5 bài, 45 phút
- Mục 10: How to get your Certificate — 1 bài, 1 phút

## Mục 1 — Introduction to Deep Learning (bài 1–5)

### Bài 1 — Deep Learning là gì và vì sao quan trọng

- Deep learning là nhánh của machine learning, dùng mạng nơ-ron nhiều lớp học trực tiếp từ dữ liệu thô, tự động trích xuất đặc trưng — không cần con người thiết kế đặc trưng thủ công.
- Mỗi lớp học một mức trừu tượng khác nhau: lớp thấp học đặc trưng đơn giản (cạnh, góc trong ảnh), lớp cao học khái niệm phức tạp (khuôn mặt, vật thể).
- Mạnh với dữ liệu phi cấu trúc (ảnh, âm thanh, văn bản, video) mà thuật toán truyền thống gặp khó; càng nhiều dữ liệu hiệu quả càng tăng, trong khi ML truyền thống thường chững lại.
- Nền tảng của xe tự lái, trợ lý giọng nói, chẩn đoán y tế, dịch máy.
- Không phải phép màu: cần dữ liệu lớn, sức mạnh tính toán (GPU) và huấn luyện cẩn thận.

### Bài 2 — Machine Learning vs Deep Learning

- Deep learning là tập con chuyên biệt của ML, không thay thế ML — chọn cái nào tùy bài toán.
- ML: phụ thuộc feature engineering do con người thiết kế; hiệu quả với dữ liệu có cấu trúc (bảng tính, CSDL); chạy tốt trên CPU, dữ liệu nhỏ–vừa, tiết kiệm chi phí. Ví dụ: linear regression, decision trees, random forests, SVM. Hạn chế: chất lượng mô hình phụ thuộc nhiều vào chất lượng đặc trưng.
- DL: mạng nơ-ron nhiều lớp tự học đặc trưng từ dữ liệu thô; học theo tầng bậc, phát hiện mẫu con người bỏ sót; vượt trội với dữ liệu phi cấu trúc (ảnh, âm thanh, video, văn bản).
- Tài nguyên: ML cần ít dữ liệu, CPU đủ; DL cần dữ liệu lớn, GPU/TPU, huấn luyện từ nhiều giờ đến nhiều tuần.
- Hiệu năng theo dữ liệu: ML tăng rồi chững (diminishing returns, có trần); DL tiếp tục cải thiện khi thêm dữ liệu và vượt trần của ML ở bài toán phức tạp.
- Chọn ML khi: dữ liệu có cấu trúc, nhỏ–vừa, cần giải thích được mô hình (interpretability), tài nguyên hạn chế. Chọn DL khi: dữ liệu phi cấu trúc, mẫu phức tạp, dữ liệu lớn, ưu tiên độ chính xác tối đa và có GPU. Hệ thống hiện đại thường dùng cả hai.

### Bài 3 — Deep Learning được dùng ở đâu trong công nghiệp

- Thị giác máy tính (CNN): phân loại ảnh, phát hiện vật thể, nhận diện khuôn mặt; y tế (X-quang/MRI/CT, phát hiện bệnh sớm); sản xuất (kiểm tra lỗi thời gian thực); xe tự lái; giám sát/an ninh.
- NLP: Transformer và LLM hiểu ngữ cảnh, sắc thái thay vì chỉ khớp từ khóa; phân loại văn bản, dịch máy, phân tích cảm xúc, chatbot; GPT/BERT hỗ trợ few-shot/zero-shot.
- Giọng nói/âm thanh: speech-to-text độ chính xác cao, trợ lý Alexa/Siri/Google Assistant; nhận diện người nói; phát hiện sự kiện âm thanh; phân tích tổng đài, phụ đề trực tiếp.
- Hệ gợi ý: một trong những ứng dụng sinh lời nhất — Netflix, YouTube, Spotify; thương mại điện tử gợi ý sản phẩm, dự đoán ý định mua hàng.
- Hệ tự hành/robot: cảm nhận–lập kế hoạch–điều khiển từ camera/cảm biến/radar; Waymo, Tesla, Amazon.
- Y tế: phát hiện sớm, chẩn đoán nhanh, điều trị cá nhân hóa; dẫn chứng: phát hiện ung thư da đạt/vượt chuyên gia.
- Tài chính/bảo mật: phát hiện gian lận, đánh giá rủi ro, chống đe dọa mạng theo thời gian thực; chấm điểm tín dụng, xác minh danh tính; phát hiện xâm nhập, mã độc.
- Ý nghĩa nghề nghiệp: kỹ năng cốt lõi, nhu cầu tuyển dụng tăng nhanh, nền tảng cho computer vision, NLP, generative AI.

### Bài 4 — Lộ trình cho AI Engineer (7 giai đoạn)

1. Nền tảng toán: đại số tuyến tính (vector, ma trận), xác suất/thống kê, tối ưu hóa (gradient descent). Nắm toán giúp suy luận, chẩn đoán và điều chỉnh mô hình.
2. Kiến trúc cốt lõi: Fully Connected Networks, CNN (ảnh/không gian), RNN (tuần tự), LSTM/GRU (phụ thuộc dài hạn) — học điểm mạnh/hạn chế để chọn đúng kiến trúc.
3. Framework: PyTorch/TensorFlow — tensor, computation graph, auto-gradient, training loop, đánh giá, tăng tốc GPU. Nên giỏi sâu một framework hơn biết nông nhiều framework.
4. Dự án thực hành: phân loại ảnh bằng CNN, phân loại văn bản (NLP), dự báo chuỗi thời gian bằng RNN/LSTM; đi trọn vòng đời từ chuẩn bị dữ liệu đến inference.
5. Tối ưu hóa và production: tinh chỉnh siêu tham số (learning rate, batch size), regularization (dropout, weight decay), gỡ lỗi (vanishing gradients, exploding losses), đo lường theo bài toán kinh doanh — điểm phân biệt junior với senior.
6. Kỹ thuật chuyên nghiệp: reproducibility, versioning code/dữ liệu/mô hình, pipeline sạch, experiment tracking, sẵn sàng triển khai (tốc độ inference, tài nguyên, giám sát).
7. Nâng cao: Transformer/attention, LLM, Generative AI (GPT, BERT), multimodal, AI agents và RAG.
- Khóa này bao phủ 5 giai đoạn đầu; sau đó sẵn sàng bước vào generative AI, LLM và thiết kế hệ thống nâng cao.

### Bài 5 — Công cụ & Framework (PyTorch / TensorFlow)

- Thông điệp: công cụ không thay thế tư duy — chúng khuếch đại tư duy. Framework gánh phần toán nặng (gradient, phép toán tensor, tối ưu hóa) để tập trung vào thiết kế mô hình và thử nghiệm.
- Vì sao framework thiết yếu: (1) tự động hóa toán phức tạp; (2) thử nghiệm nhanh — thử kiến trúc/siêu tham số trong vài phút; (3) mở rộng liền mạch từ laptop lên GPU/cloud không viết lại code; (4) sẵn sàng production.
- PyTorch: Python-first, dynamic computation graph (cấu trúc mạng đổi được lúc chạy), dễ debug, lý tưởng cho prototype và nghiên cứu. Dùng bởi Meta, Tesla, OpenAI, Amazon.
- TensorFlow: nền tảng đầu-cuối của Google, mạnh ở triển khai production; hệ sinh thái Keras, TensorFlow Serving, TensorFlow Lite, huấn luyện phân tán. Dùng bởi Google, Airbnb, Netflix, PayPal.
- Chọn lựa: PyTorch — cú pháp Pythonic, đồ thị động, dễ debug; TensorFlow — công cụ production mạnh, hệ sinh thái trưởng thành. Khóa này dùng PyTorch làm framework chính, khái niệm TensorFlow vẫn được giải thích để kỹ năng có tính chuyển giao.
- Hệ sinh thái đi kèm: NumPy (phép toán số, nền tảng tensor), Pandas (nạp/làm sạch dữ liệu), Matplotlib/Seaborn (trực quan hóa), Scikit-learn (tiền xử lý, scaling, cross-validation, metric).
- Phần cứng: CPU đủ cho mô hình nhỏ và học khái niệm; GPU thiết yếu khi mô hình lớn (rút huấn luyện từ nhiều ngày xuống vài giờ/phút); Google Colab cho GPU miễn phí — không cần thiết bị đắt tiền để bắt đầu.
- Kết quả kỳ vọng cuối khóa: tự xây mạng nơ-ron từ đầu bằng PyTorch, hiểu từng layer/activation; huấn luyện hiệu quả, tinh chỉnh siêu tham số, chống overfitting; tự tin chuyển đổi giữa PyTorch và TensorFlow; sẵn sàng cho computer vision, NLP, reinforcement learning.

## Áp dụng vào việc của anh Hoai

- Mục 1 là nền tảng khái niệm, chưa có code để áp dụng ngay. Điểm dùng được ngay: khung chọn ML vs DL (bài 2) và lộ trình 7 giai đoạn (bài 4) để định hướng học tiếp; PyTorch là framework chính của khóa — khớp với hướng build/train model trên CPU đã có trong kế hoạch (GLM-5.3-Flash) và model Niên Score.
- Từ Mục 2 trở đi có bài Hands-On (xây mạng nơ-ron từ đầu, CNN phân loại ảnh, RNN/LSTM dự báo chuỗi) — áp dụng trực tiếp được vào các tool/app của anh khi tới đó.
