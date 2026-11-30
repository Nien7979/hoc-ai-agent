# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 7 (bài 32–36): CNN & Phân loại ảnh

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 47 bài)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học 22/11/2026 ~05:25–05:54 qua transcript chính thức từng bài, đã đánh dấu hoàn thành trên Udemy.

## Bài 32 — Why CNNs Work Better Than Dense Networks (8 phút)

- Ảnh 224×224 RGB đã có hơn 150.000 giá trị; dense layer flatten ảnh làm mất cấu trúc không gian, cần ~150 triệu tham số chỉ cho một lớp 1.000 neuron, dễ overfitting.
- CNN dùng local receptive field (3×3/5×5) và weight sharing (một filter 3×3 chỉ 9 tham số, bất biến theo vị trí), học phân cấp: cạnh/màu → hình dạng/texture → bộ phận → vật thể.
- Là xương sống của ResNet, EfficientNet và vision transformer lai.

## Bài 33 — Convolution, Filters & Feature Maps (7 phút)

- Tích chập quét filter nhỏ trên từng vùng cục bộ, tính tổng có trọng số; giá trị filter học được qua backprop chứ không hard-code.
- Mỗi filter là một bộ dò mẫu (cạnh dọc/ngang, đường cong, texture); output là feature map cho biết mẫu xuất hiện ở đâu và mạnh cỡ nào.
- Một lớp conv có hàng chục/trăm filter chạy song song; stride 1 chi tiết nhưng tốn tính toán, stride lớn nhanh nhưng có thể bỏ sót; valid padding làm nhỏ output, same padding giữ kích thước và bảo vệ thông tin ở biên.

## Bài 34 — Pooling Layers Explained (7 phút)

- Pooling downsampling feature map, không học tham số; max pooling giữ activation mạnh nhất trong cửa sổ (thường 2×2, giảm một nửa kích thước), cho tính bất biến dịch chuyển; average pooling làm mượt, giữ cả tín hiệu yếu.
- Pooling giảm tính toán/bộ nhớ, chống overfitting, tăng khả năng chống nhiễu.
- Kiến trúc hiện đại đôi khi thay pooling bằng strided convolution hoặc global average pooling.

## Bài 35 — CNN Architecture Walkthrough (8 phút)

- Pipeline: input tensor H×W×C, chuẩn hóa 0–1 → lặp lại Conv → ReLU → Pool để trích xuất đặc trưng phân cấp → Flatten (ví dụ 7×7×512 thành vector hơn 25.000 giá trị) → Dense để ra quyết định.
- Sigmoid cho phân loại nhị phân, softmax cho đa lớp.
- Mọi tham số từ filter đầu tiên đến neuron output được train đồng thời qua backprop.

## Bài 36 — Hands-On: Image Classification with CNNs (lab)

- CNN phân loại CIFAR-10 (10 lớp, ảnh 32×32 RGB); augmentation RandomHorizontalFlip + RandomCrop(32, padding=4), chuẩn hóa mean (0.4914, 0.4822, 0.4465), std (0.2470, 0.2435, 0.2616).
- Kiến trúc: Conv 3→32→64→128 + MaxPool, classifier Linear(128·4·4, 256) + Dropout 0.3, CrossEntropyLoss, Adam lr 0.001 + weight decay 1e-4, 10 epoch, lưu best_cnn_cifar10.pt.
- Thử thách: thêm Conv block/BatchNorm, tăng kênh lên 256, train 20 epoch, phân tích lớp nào hay bị nhầm nhất từ confusion matrix.

## Áp dụng thực tế

- CNN là công cụ phân loại ảnh cho các app sau này (ví dụ: phân loại linh kiện điện, nhận diện đối tượng trong ảnh/video kênh). Mẫu kiến trúc Conv→ReLU→Pool lặp lại + classifier có dropout là điểm bắt đầu chuẩn; augmentation (flip/crop) gần như luôn bật.
