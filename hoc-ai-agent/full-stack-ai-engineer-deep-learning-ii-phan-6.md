# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 6 (bài 27–31): PyTorch & Huấn luyện mạng

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 47 bài)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học 22/11/2026 ~05:25–05:54 qua transcript chính thức từng bài, đã đánh dấu hoàn thành trên Udemy.

## Bài 27 — Tensors & Computation Graphs (7 phút)

- Tensor là cấu trúc dữ liệu nền tảng: scalar 0-D, vector 1-D, matrix 2-D, tensor bậc cao cho ảnh/video/chuỗi.
- Shape và broadcasting là nguồn bug phổ biến — luôn in shape khi debug.
- Tạo tensor từ list/NumPy/random, đặt device CPU/GPU ngay lúc tạo; phép toán element-wise, nhân ma trận, reduction, reshape.
- Tránh in-place operation vì phá vỡ tính gradient.
- Computation graph động của PyTorch ghi lại mọi phép toán trong forward pass; autograd với requires_grad=True, .backward() tính gradient bằng chain rule, lưu ở .grad.

## Bài 28 — Building Neural Networks Using Modules (7 phút)

- nn.Module là nền tảng của mọi mạng PyTorch; __init__ định nghĩa tầng (gán vào self để PyTorch tự đăng ký tham số), forward định nghĩa luồng dữ liệu.
- nn.Sequential chỉ dùng cho mô hình tuyến tính đơn giản, không xử lý skip connection / logic rẽ nhánh.
- Kiểm tra mô hình bằng model.parameters() / named_parameters().
- model.train() bật dropout/batch statistics, model.eval() tắt chúng khi đánh giá — quên chuyển mode là lỗi tốn kém.

## Bài 29 — Training Loops & Evaluation (9 phút)

- Vòng lặp train: batch → forward → loss → backward → optimizer.step() → zero_grad, lặp qua nhiều epoch.
- Loss phải khớp nhiệm vụ (cross-entropy cho phân loại, MSE cho hồi quy).
- Thứ tự backward–step–zero_grad là bắt buộc (PyTorch tích lũy gradient theo mặc định).
- Đánh giá dùng model.eval() + torch.no_grad(), không cập nhật trọng số, đo trên validation để tránh rò rỉ dữ liệu.
- Lỗi thường gặp: quên eval, quên zero_grad, chỉ đánh giá trên train, không theo dõi metric.

## Bài 30 — GPU Acceleration Basics (8 phút)

- GPU có hàng nghìn core nhẹ xử lý song song, tăng tốc 10–100× cho phép toán ma trận/tensor.
- CPU đủ cho dữ liệu nhỏ/mô hình nông/prototype; GPU cần khi train trên CPU mất hơn vài phút.
- Kiểm tra bằng torch.cuda.is_available(); đưa model và dữ liệu cùng một device — trộn CPU/GPU gây lỗi runtime ngay.
- Bộ nhớ GPU thường 8–24 GB: tăng batch size để tận dụng, tránh chuyển dữ liệu CPU↔GPU liên tục, dùng gradient accumulation và mixed precision.

## Bài 31 — Hands-On: Fully Connected Network Project (lab)

- Xây MLP hoàn chỉnh phân loại Breast Cancer Wisconsin: Linear(64)–ReLU–Dropout(0.3)–Linear(32)–ReLU–Dropout(0.2)–Linear(1), BCEWithLogitsLoss, Adam lr 0.001 + weight decay 1e-4, train 50 epoch, lưu best_mlp.pt theo val loss.
- Mục tiêu Val/Test ≥ 95%.
- Thử nghiệm: Dropout 0.1/0.5, weight decay 0/1e-5/1e-4/1e-3, kích thước mô hình khác nhau.

## Áp dụng thực tế

- Mẫu code chuẩn cho mọi project PyTorch sau này: nn.Module + training loop (forward → loss → backward → step → zero_grad) + eval() + no_grad() + lưu best checkpoint theo val loss. Chạy trên CPU của máy ảo vẫn đủ cho dataset nhỏ; GPU chỉ cần khi train chậm hơn vài phút.
