# Full Stack AI Engineer 2026 - Deep Learning - II — Phần 8 (bài 37–41): RNN, LSTM/GRU & Dữ liệu chuỗi

- Khóa học: Full Stack AI Engineer 2026 - Deep Learning - II (School of AI, 47 bài)
- Link: https://www.udemy.com/course/full-stack-ai-engineer-deep-learning-ii/
- Học 22/11/2026 ~05:25–05:54 qua transcript chính thức từng bài, đã đánh dấu hoàn thành trên Udemy.

## Bài 37 — Why Sequences Are Different (7 phút)

- Dữ liệu chuỗi mang ý nghĩa ở thứ tự — xáo trộn sẽ phá hủy thông tin ("dog bites man" khác "man bites dog"; "bank" chỉ rõ nghĩa nhờ từ xung quanh).
- Mô hình cổ điển giả định mẫu độc lập và kích thước cố định nên thất bại; cần bộ nhớ và xử lý từng bước; phụ thuộc ngắn/trung/dài hạn.
- CNN ↔ không gian, mô hình chuỗi ↔ thời gian.

## Bài 38 — Recurrent Neural Networks (RNNs) (8 phút)

- Hidden state h_t là vector tóm tắt lịch sử chuỗi, cập nhật từ input hiện tại và hidden state trước bằng trọng số học được.
- Unroll RNN thành chuỗi mạng chia sẻ trọng số để huấn luyện bằng BPTT.
- Các dạng: one-to-many (image captioning), many-to-one (sentiment), many-to-many (dịch máy).
- Hạn chế: vanishing/exploding gradient, trí nhớ ngắn — tiền đề cho LSTM/GRU/Transformer.

## Bài 39 — LSTM & GRU Intuition (7 phút)

- RNN thường mất phụ thuộc dài hạn và gradient biến mất theo cấp số nhân qua BPTT; cổng (gate) học được quyết định giữ/xóa/xuất thông tin.
- LSTM tách cell state — "đường cao tốc bộ nhớ" — với 3 cổng forget/input/output dùng sigmoid, cho gradient ổn định qua hàng trăm bước.
- GRU gộp forget+input thành update gate, bỏ cell state riêng, ít tham số hơn, train nhanh hơn.
- Thực hành: bắt đầu bằng GRU, nếu cần phụ thuộc dài hạn thì chuyển sang LSTM.

## Bài 40 — Use Cases: Time Series, Text, Signals (8 phút)

- "Time is information" — dự báo chuỗi thời gian (doanh số, năng lượng, thị trường, sức khỏe thiết bị) bằng LSTM/GRU; quy trình thu thập → tiền xử lý → train → dự báo → đánh giá bằng RMSE/MAE; đặc biệt chú ý sliding window và chuẩn hóa.
- Ngôn ngữ: sentiment/spam/chatbot, ví dụ "This movie was not good" — quên từ "not" là phân loại sai; pipeline tokenization → embedding → LSTM/GRU.
- Tín hiệu cảm biến (ECG, rung động, âm thanh): bất thường mang tính thời gian, cần hiểu toàn bộ lịch sử tín hiệu.
- Ứng dụng: bảo trì dự đoán, phát hiện lỗi, theo dõi sức khỏe.

## Bài 41 — Hands-On: Simple Sequence Prediction Model (lab)

- Dự đoán chuỗi thời gian bằng LSTM: cửa sổ trượt 30 giá trị quá khứ → dự đoán giá trị tiếp theo; dataset kiểu Air Passengers.
- Chia train/test 80/20 KHÔNG xáo trộn ("Never shuffle time-series. Order matters."); MinMaxScaler chỉ fit trên train.
- LSTM(input 1, hidden 64, 2 lớp, batch_first) lấy timestep cuối → Linear(64,1); MSELoss, Adam lr 0.001, 15 epoch.
- Đánh giá MAE/RMSE, vẽ Actual vs Predicted.
- Thử thách: đổi sang GRU, dự đoán nhiều bước, dropout 0.2, thử seq_len 15/30/60.

## Áp dụng thực tế

- LSTM/GRU phù hợp nhất với công việc điện của Hoai: dự báo chuỗi thời gian (dòng điện, tải tủ điện) và phát hiện bất thường tín hiệu cảm biến — đúng hướng bảo trì dự đoán. Quy tắc vàng: không bao giờ xáo trộn dữ liệu chuỗi thời gian khi chia train/test.
