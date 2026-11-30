# How to Set Up an App for Development with Cursor AI — Ghi chú học

- Khóa: How to Set Up an App for Development with Cursor AI (Corbin Brown, tiếng Anh)
- Link: https://www.udemy.com/course/how-to-set-up-an-app-for-development-with-cursor-ai/
- Quy mô: 2 phần, 5 bài, ~42 phút — **HỌC XONG 5/5 (23/11 ~03:52)**, đủ điều kiện nhận chứng chỉ Udemy.
- Tính chất: chỉ gồm phần thiết lập ban đầu (tech stack + setup). Các bài sau trong series (làm frontend, backend, kiếm tiền) nằm ở 2 khóa riêng đã đăng ký: "How to Create Your App's Frontend with Cursor AI" và "How to Create Your App's Backend with Cursor AI".
- Cách học: đọc phiên âm chính thức từng bài trên Udemy, đánh dấu hoàn thành từng bài.

## Bài 1 — How to Create an App's Tech Stack (9:53)

- Không cần kinh nghiệm lập trình, AI làm phần việc nặng; mục tiêu cuối series là có một website thật mà ai cũng truy cập được.
- Tech stack ví dụ trong khóa: app tạo timestamp miễn phí cho video YouTube (cho người làm nội dung), kiếm tiền bằng Google Ads.
- 6 mảnh của stack:
  - **IDE:** Cursor AI (chính); ChatGPT hỗ trợ khi code phức tạp (giảng viên nhắc model o1-mini). Có thể thay bằng Windsurf hoặc VS Code — kỹ năng prompt vẫn dùng được.
  - **Frontend:** React (của Meta) kèm thư viện giao diện.
  - **Nguồn giá trị:** API của Bumpups (bumpups.com), endpoint tạo timestamp — đưa bất kỳ video nào trên mạng vào, API trả về timestamp. Thay vì tự xây pipeline xử lý video thì dùng API có sẵn (giống dùng API chat completion thay vì tự xây ChatGPT).
  - **Backend:** Firebase, sản phẩm của Google Cloud Platform (GCP), giao diện thân thiện với người mới; có thể thay bằng AWS.
  - **Quản lý phiên bản/triển khai:** GitHub — code ở máy local chỉ là thư mục trên laptop, hỏng máy là mất; GitHub lưu code trên mây và cho quay lại commit cũ (ví như checkpoint trong game).
  - **Kiếm tiền:** Google AdSense (banner quảng cáo như trên blog).
- **Áp dụng:** trước khi viết code, chốt 5 mảnh này cho app của mình — IDE AI + frontend + nguồn giá trị (API hoặc tự xây) + backend + GitHub + cách kiếm tiền; mọi thành phần đều có thể thay thế theo nhu cầu.

## Bài 2 — Signing Up for Essential Tools (2:21)

- Tạo tài khoản cho tất cả nền tảng cần dùng, để các bài sau nối chúng lại với nhau.
- Các bước:
  1. **Firebase/GCP:** vào Firebase, bấm "Get started in console", tạo tài khoản/đăng nhập, bắt đầu miễn phí.
  2. **Frontend:** React là framework mã nguồn mở, cài ở máy local (bài 3), không cần đăng ký tài khoản.
  3. **Bumpups:** tạo tài khoản tại bumpups.com, vào Settings > API, bật API, tạo API key đặt tên "timestamp" (có thể giới hạn key chỉ dùng cho endpoint timestamps, nhưng bài này chọn "all" rồi bấm "Create Secret key"); khi tạo tài khoản được tặng $5 credit API miễn phí.
  4. **GitHub:** đăng ký tại github.com bằng email, miễn phí.
  5. **Kiếm tiền để sau:** hoặc Google Ads, hoặc thu phí đăng ký kiểu $20/tháng, $40/tháng (như Bumpups) thì cần Stripe — đó là cả một series khác.
- **Áp dụng:** làm đúng thứ tự này cho bất kỳ app nào — tài khoản backend, API tạo giá trị, GitHub — rồi mới bắt đầu code.

## Bài 3 — Creating a Cursor AI Project & Installing React (8:56)

- Cài 3 phụ thuộc: Node.js (để dùng React), Git (để dùng GitHub), Firebase (để dùng backend); chỉ làm một lần, là lớp nền để tạo phần mềm.
- Lệnh/các bước quan trọng (có trong Google Doc miễn phí đính kèm video):
  - Mac: cài Homebrew bằng `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`, rồi thêm Homebrew vào PATH bằng `(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> /Users/YOURNAME/.zprofile` và `eval "$(/opt/homebrew/bin/brew shellenv)"` (thay YOURNAME bằng tên người dùng macOS); cài Node bằng `brew install node`.
  - Linux: `sudo apt update` rồi `sudo apt install nodejs npm`.
  - Windows: tải bộ cài từ https://nodejs.org/, mở Command Prompt.
  - Tạo thư mục chứa code, ví dụ `tubestampprod` (app tạo timestamp cho YouTube): chỉ chữ thường, không khoảng trắng, không ký tự đặc biệt, không viết hoa (dễ lỗi code), đặt ở chỗ dễ tìm như Documents.
  - Mở Cursor, chọn Open Project, mở thư mục đó (góc trái trên hiện tên thư mục). Mở terminal tích hợp trong Cursor — dấu hiệu đúng là prompt hiện tên thư mục, nghĩa là lệnh đang tác động đúng vào thư mục đó; nếu không thấy tên thư mục thì lệnh đang tác động cả máy, là sai. Cách khác là mở Terminal riêng rồi `cd ~/documents/twostamp-prod`, nhưng dùng terminal tích hợp trong Cursor là đơn giản nhất.
  - Chạy `npx create-react-app .` (trong thư mục vừa tạo) để khởi tạo app React; file sẽ hiện ở thanh bên trái.
  - Mở một cửa sổ terminal thứ hai, chạy `npm start` để xem app tại localhost:3000 (chỉ xem được ở máy mình, chưa chia sẻ được); trình duyệt hiện "Edit src/App.js and save to reload". Sửa code rồi lưu là thấy thay đổi ngay ở localhost:3000.
  - Gặp lỗi "command not found": copy toàn bộ nội dung terminal, dán vào ChatGPT/Claude và làm theo hướng dẫn từng bước (mỗi hệ điều hành có khác biệt nhỏ).
- **Áp dụng:** đây là bước "đổ móng" cho mọi app React + Cursor — cài Node/Git/Firebase một lần, rồi mọi dự án sau chỉ lặp lại: tạo thư mục → mở bằng Cursor → `npx create-react-app .` → `npm start`.

## Bài 4 — Connecting Your App to GitHub (6:37)

- Đưa code lên GitHub (riêng tư) và nối máy local với GitHub bằng SSH thay vì token.
- Các bước: vào GitHub, tạo New repository, đặt tên trùng thư mục local (`tubestampprod`), thêm mô tả, chọn Private (trừ khi muốn mã nguồn mở), Create repository.
- Kết nối bằng SSH vì token riêng tư chỉ có hạn (khoảng 30–60 ngày), còn SSH tạo kết nối hai chiều không hết hạn, commit/pull không cần token: vào Settings > SSH and GPG keys > New SSH key; tạo key trong terminal bằng lệnh trong Google Doc (email trong lệnh phải là email gắn với tài khoản GitHub), bấm Enter qua các prompt (không đặt passphrase); lấy public key bằng lệnh tiếp theo, copy, dán vào GitHub, đặt tiêu đề ví dụ "MacBook key", Key type là Authentication, Add SSH key, đăng nhập lại để xác nhận.
- Lưu ý an toàn: khóa SSH đã lộ trên màn hình quay nên giảng viên phải xóa sau buổi quay — không bao giờ công khai khóa của mình.
- Cài Git (Mac, đã có Homebrew): `brew install git`. Trong terminal, chắc chắn đang ở trong thư mục dự án, chạy `git init`, rồi `git remote add origin <URL repo vừa tạo>`, commit đầu tiên: `git add .` → `git commit -m "first commit"` → `git branch -M main` → `git push -u origin main`; tải lại GitHub để kiểm tra code đã lên.
- Thói quen mỗi lần sửa code: `git add .` → `git commit -m "..."` → `git push origin main` ("main" là branch đang đứng; trong thực tế hiếm khi push thẳng lên main, thường tạo branch riêng rồi làm PR — sẽ nói ở bài sau). Google Doc trong video còn ghi phương án dùng Personal Access Token, nhưng lời giảng ưu tiên SSH.
- **Áp dụng:** mọi app đều nên có repo Private + SSH + commit checkpoint đầu tiên ngay sau khi khởi tạo, để sau này hỏng đâu cũng quay lại được; 3 lệnh add/commit/push là vòng lặp làm việc hằng ngày.

## Bài 5 — Setting Up Firebase for Your App (13:50)

- Tạo backend Firebase, nối code local với backend và deploy lên link website thật.
- Các bước:
  - Vào Firebase, Create Firebase Project, đặt tên trùng thư mục/repo (`tubestampprod`); bật Google Analytics (tạo tài khoản GA mới, chấp nhận điều khoản) — GA là add-on miễn phí, xem người xem/người dùng/vùng miền.
  - Chọn Web app (không phải mobile; app mobile sẽ có series riêng), Register app, đồng thời thiết lập Firebase Hosting — Hosting cho link website thật và thêm được domain riêng (domain Firebase mặc định "hơi kỳ").
  - Firebase trả theo mức dùng (gói Blaze, pay as you go), cực kỳ hào phóng, khi phát triển gần như không bao giờ bị tính phí trừ khi có lượng truy cập khổng lồ; nhưng hạ tầng kém tối ưu với quá nhiều lần đọc/ghi tài liệu thì có thể tốn tiền.
  - Nối code: trong terminal (đúng thư mục) chạy `npm install firebase`; trong Cursor, trong thư mục src tạo file `firebase.js`, copy code config từ console Firebase rồi dán vào (config bị làm mờ trong video vì là biến nhạy cảm).
  - Tạo file `.env` để chứa biến nhạy cảm, và thêm `.env` vào `.gitignore` để GitHub không bao giờ đẩy file này lên mây. Nhờ chatbot của Cursor viết lại `firebase.js` theo dạng `process.env.REACT_APP_API_KEY`, `REACT_APP_AUTH_DOMAIN`, … — tức trong `.env` viết `REACT_APP_API_KEY=...` (7 dòng), trong code tham chiếu bằng `process.env` + tên đó. Gỡ lỗi bằng cách thêm console.log để kiểm tra biến có đọc được không.
  - Cài Firebase CLI: `npm install -g firebase-tools` (cảnh báo vulnerabilities hiện ra là bình thường, không hỏng gì).
  - Đăng nhập: `firebase logout` (lần đầu có thể bỏ qua, nhưng nên làm mỗi lần quay lại code) rồi `firebase login` — mở tab trình duyệt, bấm y, chọn email gắn với tài khoản Firebase, nhập mật khẩu, bấm Allow. Chọn đúng project: `firebase use tubestamp-prod` (phải hiện "Now using project tubestamp-prod"; nếu không thấy project thì kiểm tra lại email đăng nhập có phải email tạo project không). Rồi `firebase init`, chọn Hosting (bấm Space, Enter), thư mục public để mặc định, trả lời No, No.
  - Deploy: `npm run build` (build frontend React) rồi `firebase deploy` (đẩy code mới nhất lên backend) — xong sẽ có 2 URL. Muốn gọi lại lệnh nhanh thì dùng phím mũi tên lên/xuống trong terminal. Có thể cần nâng cấp lên gói Blaze (pay as you go) khi làm Hosting, nhưng như trên, gần như không bị tính phí trừ khi dùng quá nhiều.
  - Kiến trúc trong series là monorepo (tất cả code — frontend, backend, kiếm tiền, functions — trong một thư mục); polyrepo là tách ra nhiều thư mục, phức tạp hơn, về lâu dài có thể chuyển sang.
  - Xử lý màn hình trắng sau deploy: do frontend React chưa nối đúng với Hosting, thường vì `firebase init` đã ghi đè/thiếu 2 file nền tảng — tạo tay `firebase.json` và `.firebaserc` (có thể nhờ Cursor AI tạo, chỉ cần đưa tên file). Trong `firebase.json`, dòng quan trọng là `"public": "build"` (public phải trỏ tới thư mục build); `.firebaserc` xác định project (`"projects": {"default": "tubestamp-prod"}`). Sửa xong chạy lại `npm run build` rồi `firebase deploy`, tải lại là có link thật, ví dụ `tubestamp-prod.web.app`; domain riêng làm sau.
  - Cuối cùng commit checkpoint: `git add .` → `git commit -m "firebase git react all set up"` → `git push origin main`.
- **Áp dụng:** đây là "công thức deploy" chuẩn cho app React + Firebase — `npm install firebase` + `firebase.js` + `.env`/`.gitignore` + `firebase-tools` + `firebase use <project>` + `firebase init` (Hosting) + `npm run build` + `firebase deploy`; gặp màn hình trắng thì kiểm tra `firebase.json` (`"public": "build"`) và `.firebaserc` trước tiên. Giảng viên nhấn mạnh đây là phần gây nản nhất với người mới (terminal, Homebrew, git, Firebase), cứ vượt qua bằng cách làm theo từng bước và hỏi AI, sau đó mới bắt đầu code thật — bài tiếp theo trong series là phát triển frontend.

## Bước tiếp theo

- Học tiếp 2 khóa cùng series đã đăng ký đợt 23 (23/11 ~03:04): "How to Create Your App's Frontend with Cursor AI" (5 bài) — **ĐÃ HỌC XONG 5/5 ngày 23/11 ~04:45**, ghi chú: ~/workspace/knowledge/hoc-ai-agent/how-to-create-your-apps-frontend-with-cursor-ai.md — rồi "How to Create Your App's Backend with Cursor AI" (5 bài) — áp dụng trực tiếp công thức setup ở trên để xây app/công cụ cho Hoai (ví dụ: app tạo timestamp cho video YouTube, hoặc công cụ cho kênh).
- Lưu ý khi thực hành trên máy Windows của Hoai: cài Node.js từ nodejs.org (không dùng Homebrew như trên Mac); các lệnh git/firebase/npm giống nhau.
