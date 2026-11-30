# The Journey of Deep Learning (Artificial Intelligence) — Ghi chú học

- **Khóa học:** The Journey of Deep Learning (Artificial Intelligence) — Umesh K. Gaikwad
- **Link:** https://www.udemy.com/course/the-journey-of-deep-learning/
- **Tiến độ:** HOÀN THÀNH 6/6 bài (30 phút), 26/11/2026, đợt 99. Trang Udemy hiện "Chúc mừng bạn đã hoàn thành khóa học!" (Phần 1: 4/4, Phần 2: 2/2). Xem video tốc độ 2x, tiếng Anh, không phụ đề. Không làm bài tập/kiểm tra (khóa không có), không đánh giá sao.
- **Thông tin khóa:** 4,4★ (91 đánh giá), 3.254 học viên, cập nhật 6/2021.

## Bài 1 — Introduction to Deep Learning (5 phút)

- Deep learning là nhánh của AI, dùng mạng nơ-ron nhân tạo nhiều lớp: nhận đầu vào rồi dự đoán đầu ra, dạng nhị phân có/không hoặc xác suất 0–1.
- 3 kiểu học: có giám sát, bán giám sát, không giám sát. Phân loại trực tiếp từ ảnh, văn bản, âm thanh.
- Điểm khác machine learning: ML tách riêng bước trích xuất đặc trưng và bước phân loại; deep learning gộp cả hai trong một mô hình nhiều lớp.
- Mạng nơ-ron nhân tạo cơ bản có 3 lớp bắt buộc: lớp đầu vào (nhận dữ liệu), lớp ẩn (xử lý), lớp đầu ra (dự đoán); mỗi lớp có nhiều nơ-ron, dùng các hàm hỗ trợ như hàm kích hoạt, hàm mất mát.
- Từ mô hình đơn giản này phát triển ra nhiều mô hình nâng cao: CNN, mạng nơ-ron sâu (DNN), autoencoder...
- Ứng dụng: nhận dạng giọng nói, dịch máy, thị giác máy tính, phát hiện vật thể, theo dõi hình ảnh, chú thích ảnh/video.

## Bài 2 — The Neuron (5 phút)

- Nơ-ron là đơn vị cơ bản của não và hệ thần kinh: nhận tín hiệu cảm giác, gửi lệnh vận động, truyền tín hiệu điện.
- Lịch sử: Cajal đề xuất học thuyết nơ-ron (năm 1891; trên slide ghi năm khó đọc, trông như 1991, nhưng Cajal sống 1852–1934 nên năm đúng là 1891). Tranh luận giữa Golgi (hệ thần kinh là một mạng lưới liên tục) và Cajal (các tế bào riêng biệt).
- Kính hiển vi điện tử sau đó chứng minh có khe hở giữa các nơ-ron — đó là khớp thần kinh (synapse), điểm nối hóa học giữa sợi trục (axon) của nơ-ron này với đuôi gai (dendrite) của nơ-ron kia.
- Cấu trúc nơ-ron sinh học chính là nguồn cảm hứng cho nơ-ron nhân tạo.

## Bài 3 — First Neural Model (7 phút)

- Năm 1943, McCulloch và Pitts giới thiệu mô hình nơ-ron nhân tạo đầu tiên, chỉ giải được bài toán đơn giản dạng có/không.
- Ví dụ mua điện thoại với 3 điều kiện: giá dưới 10.000, màu đỏ, pin tối thiểu 1000 mAh — mỗi điều kiện đạt thì đầu vào là 1, không đạt là 0; hàm kích hoạt so sánh với kỳ vọng. Hạn chế: mọi điều kiện được coi là quan trọng như nhau.
- Năm 1958, Frank Rosenblatt (trên slide ghi "Rosenberg") đề xuất mô hình Perceptron: mỗi đầu vào có một trọng số thể hiện mức độ quan trọng; tính tổng có trọng số Σ(trọng số × đầu vào) rồi so với một ngưỡng (threshold) để quyết định.
- Ví dụ: giá trọng số 0,8, màu 0,1, pin 0,1; chỉ giá đạt → tổng 0,8 > ngưỡng 0,7 → mua; ngược lại giá không đạt dù màu và pin đạt → tổng 0,2 < 0,7 → không mua.
- Giai đoạn 1962–1968: mạng perceptron nhiều lớp (MLP) gồm lớp vào – lớp ẩn – lớp ra, dùng hàm kích hoạt phi tuyến.
- Sau đó cuốn sách "Perceptrons" (Minsky & Papert, 1969) chỉ ra giới hạn của perceptron, mở đầu "kỷ nguyên đen tối" của AI (AI winter).

## Bài 4 — The Improvisation (4 phút)

- Mạng nơ-ron sâu (DNN) trở lại với nhiều lớp, mỗi lớp thực hiện phép toán phức tạp.
- Các đột phá lớn:
  - Thuật toán giảm độ dốc (gradient descent) — chiến lược tối ưu phổ biến nhất, điều chỉnh tham số để tối thiểu hóa hàm mất mát.
  - Lan truyền ngược (backpropagation, 1986, Rumelhart) — cập nhật trọng số lặp đi lặp lại, đệ quy, cho đến khi mạng làm đúng nhiệm vụ.
  - Mạng tích chập (CNN) phát triển trong giai đoạn 1980–1995 dù bị hạn chế phần cứng.
  - Năm 2006, Hinton đề xuất cách khởi tạo trọng số hiệu quả (tiền huấn luyện theo lớp).
  - Cuộc thi ImageNet (hơn 14 triệu ảnh, nhiệm vụ phân loại ảnh) — AlexNet (2012) là mạng deep learning đầu tiên chiến thắng áp đảo, từ đó deep learning lan rộng khắp các viện nghiên cứu và ứng dụng.
- Kết luận: mạng càng "sâu" khi càng có nhiều lớp, giống như não người gồm nhiều lớp nơ-ron.

## Bài 5 — Deep Learning Model Building: Important Concepts (7 phút)

- Hàm kích hoạt: Sigmoid (đầu ra 0–1), tanh (−1 đến 1), ReLU (phổ biến nhất, đầu ra 0 đến vô cùng), Softmax dùng ở lớp cuối cho bài toán phân loại đa lớp (mỗi lớp nhận một xác suất). Mỗi hàm có ưu/nhược điểm riêng, chọn theo bài toán.
- Trình tối ưu (optimizer): giảm tổng mất mát, khởi tạo trọng số; các loại SGD, Adam, Adagrad... (theo giảng viên, Adam/Adadelta cho hiệu quả tốt nhất, SGD kém nhất).
- Hàm mất mát (loss function): đo khoảng cách giữa kết quả dự đoán và kết quả kỳ vọng, dự đoán càng sai thì mất mát càng lớn; chọn theo loại bài toán — hồi quy (MSE, MAE...) hay phân loại (binary cross-entropy...).
- Epoch: một vòng duyệt toàn bộ tập huấn luyện; số epoch tối ưu không cố định, tùy từng bài toán.
- Lan truyền ngược: tính gradient của hàm mất mát theo từng trọng số, đi ngược từ lớp cuối về lớp đầu để cập nhật trọng số.

## Bài 6 — Deep Learning Model Building: Process Flow (4 phút)

Quy trình xây dựng mô hình, minh họa bằng bài toán phân loại ảnh Fashion-MNIST (70.000 ảnh 28×28: 60.000 ảnh huấn luyện, 10.000 ảnh kiểm tra):

1. Lấy tập dữ liệu.
2. Làm phẳng (flatten) ảnh 28×28 thành mảng một chiều.
3. Chọn số lượng và loại lớp — lớp Flatten làm lớp đầu tiên, lớp Dense (mỗi nơ-ron nối với mọi nơ-ron của lớp trước và sau) dùng cho lớp ẩn và lớp ra.
4. Chọn số nơ-ron và hàm kích hoạt cho từng lớp — lớp vào theo số giá trị đầu vào, lớp ra theo loại bài toán (hồi quy hay phân loại), lớp ẩn dùng ReLU/tanh/sigmoid, lớp ra dùng softmax.
5. Chọn hàm mất mát, trình tối ưu rồi biên dịch mô hình.
6. Huấn luyện theo số epoch đã chọn, lan truyền ngược dừng sau epoch cuối.
7. Kiểm tra hiệu năng trên tập kiểm tra đã giữ riêng — độ chính xác trên tập kiểm tra luôn thấp hơn trên tập huấn luyện, điều này hoàn toàn bình thường vì mô hình chưa từng thấy tập kiểm tra.

## Áp dụng vào công việc thực tế

- Hiểu đúng bản chất mô hình AI khi dùng và viết prompt cho các công cụ AI trong pipeline video (không coi AI là "hộp đen" — biết dữ liệu đi qua các lớp, hàm kích hoạt và hàm mất mát như thế nào).
- Phân biệt rõ ML vs DL khi chọn công cụ: bài toán cần trích xuất đặc trưng thủ công (ML) hay để mô hình tự học đặc trưng (DL).
- Quy trình flatten → Dense → activation → loss/optimizer → train → test là khung tham chiếu khi đọc tài liệu về AI agent và khi đánh giá các mô hình/công cụ AI mới cho kênh.
- Khái niệm epoch / train-test split giúp đọc hiểu đúng các bài benchmark và tránh ngộ nhận khi một công cụ quảng cáo "độ chính xác 99% trên tập huấn luyện".
