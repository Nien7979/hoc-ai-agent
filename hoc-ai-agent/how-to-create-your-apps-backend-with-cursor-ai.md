# How to Create Your App's Backend with Cursor AI — Ghi chú học

- Khóa học: **How to Create Your App's Backend with Cursor AI** — Corbin Brown
- Link: https://www.udemy.com/course/how-to-create-your-apps-backend-with-cursor-ai/
- Tài khoản: lhnien95@gmail.com ("Lê Niên")
- Học xong: 23/11/2026 ~05:25–05:39 — toàn bộ 5/5 bài (~56 phút), qua phiên âm chính thức, đánh dấu hoàn thành từng bài, tiến độ 5/5 (100%), đủ điều kiện nhận chứng chỉ Udemy.
- Đây là khóa thứ 3 trong bộ 3 cùng series (sau "How to Set Up an App for Development with Cursor AI" và "How to Create Your App's Frontend with Cursor AI" — cả hai đã học xong 5/5). Cả bộ 3 đã hoàn thành: đủ công thức xây app React + Firebase (setup, frontend, backend, deploy).

## Bài 1 — Installing Firebase Functions with Python and AI Assistance (12 phút)

- Mục tiêu khóa học: xây backend hoàn chỉnh chỉ bằng AI, không cần kinh nghiệm code.
- Chạy lại frontend để kiểm tra: `npm start`, mở localhost:3000.
- Bật Functions trong Firebase Console; cài `firebase-tools`, chạy `firebase init`.
- Gặp lỗi đăng nhập Firebase: chạy `firebase logout` rồi `firebase login` lại.
- Chọn ngôn ngữ backend: Python thường được ưu tiên vì tích hợp tốt với AI/OpenAI; chỉ dùng JavaScript khi cần Node.js.
- Tạo branch mới tên "backend" để làm việc riêng, tránh phá code chính.
- Deploy lỗi thì đưa cả thư mục `functions` cho Cursor AI và hỏi cách sửa.
- Vào thư mục `functions`, kích hoạt môi trường ảo (venv), chạy `pip install requirements`.
- Lỗi phiên bản thư viện `firebase-functions`: thay bằng URL GitHub trực tiếp rồi cài lại dependencies.

## Bài 2 — Deploying Your First Firebase Function (9 phút)

- Khi AI đi lạc (sửa lung tung, phá code đang chạy): quay về checkpoint ổn định gần nhất (git commit trước đó).
- Deploy: `firebase deploy` hoặc chỉ deploy functions: `firebase deploy --only functions`.
- Hai lỗi thường gặp:
  1. Quên chạy lệnh deploy.
  2. Sai phiên bản Python — Firebase Functions cần Python 3.12: `brew install python@3.12`, tạo file `.python-version`, sửa `firebase.json` đổi runtime từ 3.11 thành 3.12 cho khớp.
- Bỏ comment (Cmd+/) hàm mẫu trong `main.py` để code chạy thật, không còn là code mẫu.
- Lần deploy đầu tiên tạo hạ tầng nên lâu; các lần sau nhanh hơn nhiều.
- Khi deploy, Firebase có thể hỏi về dọn code cloud (mặc định giữ 1 ngày) — đặt 30 ngày để tối ưu chi phí.
- Repo sẽ open source: người khác chỉ cần gắn API key Bumpups và thông tin Firebase của họ là chạy được trong ~30 phút.

## Bài 3 — Setting Up the Firebase Emulator (6 phút)

- Sau khi deploy, kiểm tra function trong Firebase Console và xem logs (dấu ba chấm → View logs; thêm `console.log` trong backend để debug).
- Thiết lập Firebase Emulator để test local không tốn tiền deploy:
  - Khởi tạo/export các công cụ Firebase từ `firebase.js`.
  - Dùng `getFunctions` + `connectFunctionsEmulator` (localhost cổng 5001 khi chạy local).
- Chạy `firebase emulators:start` (nhớ có chữ "s" ở cuối — `emulators`, không phải `emulator`).
- Giao diện Emulator ở localhost:4000 là sandbox: tạo tài khoản dummy để test, xóa dữ liệu Firestore khi test xong.
- Cuối bài tạo checkpoint: `git commit -m "Python works and emulator set"`.

## Bài 4 — Connecting to the Bumpups API (15 phút)

- Lưu API key vào file `.env` trong thư mục `functions` — KHÔNG push lên cloud; người clone repo tự đặt lại key của họ.
- Lấy key miễn phí trên bumpups.com (tặng $5 credit khi đăng ký).
- Copy tài liệu endpoint `timestamps` từ docs của Bumpups, dán cho Cursor AI và bảo AI hiểu tài liệu trước, rồi mới yêu cầu tạo HTTP callable function gọi endpoint đó.
- Phân biệt: POST = gửi dữ liệu lên + nhận dữ liệu về; GET = chỉ nhận dữ liệu.
- Payload bắt buộc khi gọi endpoint: chỉ cần URL video YouTube.
- Cursor tự thêm thư viện `requests` vào `requirements.txt`.
- Nối frontend: file `timestamp.js` gọi hàm `generate_timestamps`, kết quả tạm in ra `console.log` để kiểm tra.
- Gặp lỗi CORS (trình duyệt chặn gọi API từ localhost:3000) → phải deploy thật (`npm run build` + `firebase deploy`) rồi test trên link live.
- Kiểm tra log trong Firebase Console thấy trạng thái API 200 là gọi thành công.
- Sau khi debug xong: xóa hoặc comment các `console.log` để không lộ thông tin ở production.

## Bài 5 — AI Prompts for Backend Development (14 phút)

- Hoàn thiện frontend:
  - Thêm mục History (lịch sử các video đã tạo timestamp).
  - Loading UI đẹp: gradient + spinner Font Awesome + icon búa đập.
  - Chặn URL không hợp lệ ngay ở frontend để tránh gọi HTTP callable tốn chi phí vô ích.
  - Mỗi timestamp liên kết đúng thời điểm trong video gốc (mở tab mới), có nút Copy all, nút reload để nhập video khác.
- Lưu lịch sử bằng `localStorage` (biến `timestamp_history` trong trình duyệt): xem/copy lại mà không cần gọi lại API — tiết kiệm chi phí YouTube API và Bumpups. Nhược điểm: đổi trình duyệt hoặc xóa cache thì mất lịch sử. Cách thường dùng: hybrid localStorage + Firebase reads.
- Tổ chức code theo component cha–con: `timestamp.js` là component cha; `history` / `video-list` / `stamp-pop` là component con.
- Kỹ thuật prompt AI hiệu quả:
  - Dán toàn bộ code JS/CSS gốc + cấu trúc payload mẫu, đặt tên file chính xác.
  - Yêu cầu dùng cùng màu sắc/UI hiện có.
  - Nếu AI trả code rời rạc, khó ghép: yêu cầu "give entire code with it imported" kèm toàn bộ file.
- Mẹo làm loading UI: đảo ngược boolean (`isLoading` → `!isLoading`), hoặc nhờ Cursor "make the loading UI always showing" để UI hiện liên tục khi chỉnh CSS.
- Cuối bài: `git add` / `git commit "done"`, rồi merge branch backend vào main. Video tiếp theo trong series là về monetization (kiếm tiền từ app).

## Áp dụng cho công việc của Hoai

- Bộ 3 khóa Corbin Brown đã hoàn thành cho ra một công thức đầy đủ, dùng được ngay: app React (frontend component nhỏ) + Firebase Hosting + Firebase Functions Python (backend) + API bên ngoài qua HTTP callable + deploy bằng Firebase CLI.
- Điểm áp dụng trực tiếp:
  - **Bumpups API ($5 credit miễn phí)**: tạo timestamp cho video YouTube — dùng được cho kênh "Một Phút Hiểu Nhau" (tạo mục lục/chapter cho video dài, hoặc công cụ hỗ trợ biên tập).
  - **Emulator local**: test backend miễn phí trước khi deploy thật — tránh tốn chi phí.
  - **localStorage lưu lịch sử**: mẫu tiết kiệm chi phí API, áp dụng được cho các công cụ nhỏ (không cần database vẫn lưu được lịch sử trên máy người dùng).
  - **Kỹ thuật prompt Cursor AI** (dán toàn bộ code + yêu cầu trả full file): áp dụng ngay khi dùng Cursor AI / Claude Code để sửa app điện, app tính toán, pipeline video.
- Lưu ý: Firebase Functions Python 3.12 — khi làm theo phải sửa `firebase.json` runtime cho khớp, và API key luôn để trong `.env`, không push lên repo công khai.
