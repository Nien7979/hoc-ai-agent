# How to Create Your App's Frontend with Cursor AI — Ghi chú học

- Khóa: How to Create Your App's Frontend with Cursor AI (Corbin Brown, tiếng Anh)
- Link: https://www.udemy.com/course/how-to-create-your-apps-frontend-with-cursor-ai/
- Quy mô: 2 phần, 5 bài, ~1,5 giờ — **HỌC XONG 5/5 (23/11 ~04:45)**, đủ điều kiện nhận chứng chỉ Udemy.
- Tính chất: phần 2 của series Corbin Brown (sau khóa Setup đã học xong 23/11 ~03:52); làm frontend React cho app tạo timestamp YouTube (dùng API Bumpups + Firebase, xem khóa Setup).
- Cách học: đọc phiên âm chính thức từng bài trên Udemy, đánh dấu hoàn thành từng bài (không xem hết 79 phút video theo thời gian thực).
- Lưu ý: tiêu đề bài 4 và bài 5 bị hoán đổi nội dung — bài 4 ("Integrating Third-Party Apps") thực chất làm SEO/favicon, bài 5 ("SEO & Site Metadata") thực chất tích hợp YouTube Data API v3.

## Bài 1 — Setting Up Components (16 phút)

- Dùng AI để code toàn bộ frontend của ứng dụng. Landing page gồm 3 phần chính (nav bar, phần giữa nhập link YouTube + nút submit gọi timestamp component, footer) cộng component Bump Ups.
- Lấy mẫu thiết kế từ Figma (không dùng phần mềm chuyển Figma sang code).
- Cấu trúc frontend thành 4 component (nav bar, timestamp, bump ups, footer), mỗi component là một file .js + một file .css riêng để dễ phát triển và AI ít lỗi hơn.
- Tạo nhánh Git mới "front-end", tạo thư mục assets và Unauth (landingPage.js/.css làm file cha render các component con), import landing page vào app.js.
- Prompt đầu tiên trong Cursor: "Build a basic react page here saying hello landing page and give CSS as well."
- Commit thường xuyên ("landing page render"), push lên pull request; muốn quay lại thì dùng `git reset --hard <mã commit>` để hoàn tác khi AI làm hỏng code.
- **Áp dụng:** chia frontend thành component nhỏ (1 file .js + 1 file .css), file cha render component con; commit checkpoint sau mỗi bước chắc chắn để AI hỏng đâu cũng quay lại được.

## Bài 2 — CSS & Responsive Design (21 phút)

- Import toàn bộ component con vào landingPage.js; app.js là file "ông" render mọi thứ.
- CSS toàn cục đặt ở file cha, dùng max-width 1200px để trang hiển thị to như website bình thường thay vì hộp nhỏ ở giữa.
- Gỡ lỗi bằng cách chụp màn hình trang, đính kèm file liên quan và mô tả bằng tiếng Anh thường cho Cursor/ChatGPT.
- Xóa "dead code" (class CSS không được file JS nào dùng đến).
- Dùng ChatGPT o4-mini để tạo lại code navbar từ ảnh chụp Figma; ảnh logo PNG trong thư mục assets (import đặt ở đầu file).
- H1 được Google ưu tiên khi crawl.
- Quy tắc: đưa càng nhiều ngữ cảnh (toàn bộ file theo thứ bậc app.js → landingPage → component con) thì AI cho code càng đúng.
- **Áp dụng:** khi AI viết CSS lệch, chụp màn hình + gửi kèm file liên quan thay vì mô tả suông; luôn dọn dead code trước khi commit.

## Bài 3 — AI Prompts for Frontend Development (14 phút)

- "Gold chat" — một đoạn chat dài dùng mọi input trước làm ngữ cảnh, kết quả tốt hơn; nếu chat lệch hướng thì bắt đầu chat mới.
- Di chuyển component chỉ cần copy/paste dòng render trong file cha; component tái dùng được ở mọi trang.
- Icon dùng Font Awesome (chỉ icon miễn phí), hỏi Cursor lệnh npm để cài.
- Animation không cần thuật ngữ chuyên môn, mô tả bằng ngôn ngữ thường ("khi hover, icon mũi tên làm animation thật ngầu") và tham chiếu app mình thích (tông tối kiểu YouTube).
- Khi ưng một component, chụp màn hình gửi lại cho AI xác nhận để nó lấy phong cách đó làm chuẩn cho các component sau.
- Kiểm tra dữ liệu ở frontend trước khi gọi backend: dùng regex do AI viết để chỉ chấp nhận URL YouTube, tránh gọi backend vô ích.
- Khoảng cách giữa các component đặt bằng gap trong file cha (đừng đặt margin từng component); đường chia (divider) cũng đặt ở file cha dưới dạng class CSS riêng.
- File cha dùng để truyền dữ liệu (passing data) xuống component con.
- Sửa lỗi import "cannot find the module" bằng cách chụp cây thư mục source, đính kèm file và dán toàn bộ mã lỗi vào chat.
- **Áp dụng:** quy tắc vàng khi prompt AI làm frontend — giữ một "gold chat" dài, mô tả hiệu ứng bằng ngôn ngữ thường + app mẫu, validate input ở frontend bằng regex trước khi gọi API.

## Bài 4 — Integrating Third-Party Apps (6 phút)

- Mở đầu liệt kê 3 việc còn lại (SEO, tích hợp YouTube API, responsive mobile), kiểm tra nhanh responsive bằng Inspect → chế độ mobile (Pixel 7): phần timestamp và nav bar chưa responsive.
- Sau đó làm SEO trước: tạo nhánh/commit checkpoint "before SEO", thêm favicon 32×32 (PNG chuyển sang ICO), logo 192×192 và 512×512 cho Chrome, sửa index.html (title "timestamp I powered YouTube timestamps", description "Generate accurate AI powered timestamps for any YouTube video in seconds"), build lại (`npm start`, Ctrl+C rồi chạy lại) và đồng bộ cả thư mục public lẫn build.
- **Lưu ý:** nội dung phiên âm chính thức của bài này chủ yếu là SEO/favicon/index.html, khác với tiêu đề "Integrating Third-Party Apps" (xem bài 5).
- **Áp dụng:** trước khi public app: favicon + logo PWA 192/512 + title/description trong index.html; mỗi bước lớn đều commit checkpoint trước.

## Bài 5 — SEO & Site Metadata (22 phút)

- Thực chất là bài tích hợp YouTube Data API v3: vào Google Cloud Console (dự án GCP tự tạo khi tạo project Firebase, ở đây là "timestamp prod"), bật YouTube Data API v3, tạo API key, lưu vào file .env với tiền tố REACT_APP_ (bắt buộc), giới hạn key chỉ dùng cho YouTube Data API v3.
- Đọc tài liệu API (endpoint videos.list), nhờ Cursor tạo logic: nhập URL YouTube → hiển thị thumbnail + title bên dưới ô nhập. Có hệ thống quota miễn phí của Google.
- Lần đầu lỗi "Video not found / API error": debug bằng console.log(payload) trong Chrome DevTools, phát hiện "API key is not valid"; thử hard-code key để xác định lỗi không phải do key; cuối cùng nguyên nhân là thêm biến .env xong quên restart `npm start` (Ctrl+C rồi `npm start` lại) — sau đó chạy được, nhớ xóa key đã lộ.
- Walkthrough code: regex chặn URL không phải YouTube, hàm handleSubmit, try/catch để app không sập khi lỗi, snippet.title (theo tài liệu YouTube), thumbnail dự phòng maxres → high → default, nút Generate/Loading.
- Commit "YouTube API" lên PR.
- Responsive mobile: dùng media max-width 900/600, căn giữa logo + tên ở nav bar trên mobile, thu nhỏ chữ timestamp, thêm margin-bottom 20px; responsive cấp trang làm ở landingPage.css/app.css.
- Mở link tab mới bằng target="_blank" + href.
- Màu sắc dùng biến CSS :root (ví dụ --color-highlight, dùng var(--color-highlight) khắp app) để đổi một chỗ là đổi toàn app, có thể làm bộ màu dark/light/theo thương hiệu.
- Kết thúc: git add/commit "mobile responsive", push origin front-end, merge pull request trên GitHub, xóa nhánh front-end, git checkout main rồi git pull origin main — main là checkpoint ổn định.
- **Áp dụng:** bài học debug kinh điển — thêm biến .env phải restart dev server; API key lưu .env + giới hạn quyền + xóa ngay nếu đã lộ trong code/log. Màu sắc app dùng biến CSS :root để đổi theme một chỗ.

## Bước tiếp theo

- Học tiếp khóa thứ 3 cùng series đã đăng ký đợt 23 (23/11 ~03:04): "How to Create Your App's Backend with Cursor AI" (5 bài) — hoàn thành bộ 3 Corbin Brown, rồi áp dụng công thức setup + frontend + backend để xây app/công cụ cho Hoai (ví dụ: app tạo timestamp cho video YouTube, hoặc công cụ cho kênh).
- Lưu ý khi thực hành trên máy Windows của Hoai: các lệnh npm/git/firebase giống nhau; tạo API key YouTube Data API v3 trong Google Cloud Console của tài khoản Firebase đã tạo ở khóa Setup, nhớ giới hạn key chỉ dùng cho YouTube Data API v3 và thêm REACT_APP_ vào .env.
