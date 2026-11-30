# ExpressJS Fundamentals — Ghi chú học

- Giảng viên: Patrick Schroeder — 9 bài (8 video + 1 bài viết), 50 phút, 4,4★ (2.382 đánh giá), 59.696 học viên, cập nhật 4/2017, tiếng Anh.
- Đăng ký: đợt quét 160 (29/11/2026), miễn phí vĩnh viễn 0đ, không mã. Học xong: 29/11/2026, 9/9 bài, tốc độ 2x, tiến độ "Hoàn thành 100%" trên trang My Learning.
- Chứng chỉ: khóa này KHÔNG cấp chứng chỉ hoàn thành (trang khóa học không có mục chứng chỉ).
- Link khóa học: https://www.udemy.com/course/expressjs-fundamentals/

## Lưu ý về độ cũ của khóa học

Khóa quay từ thời Express 4.x (2017) nên một số thứ đã đổi tên/thay thế — áp dụng phải đối chiếu tài liệu Express hiện tại:
- Jade nay đã đổi tên thành **Pug**.
- Lệnh `express` để tạo scaffold nay thuộc gói **express-generator** (`npm install -g express-generator`), không còn trong gói `express`.
- body-parser/cookie-parser nay phần lớn đã tích hợp sẵn trong Express (`express.json()`, `express.urlencoded()`).

## Bài 1 — Introduction (1 phút)

- Tổng quan khóa học: Express là gì và vì sao dùng làm framework phía server, cách dựng server, scaffold của Express, middleware, templating và routing.
- Điều kiện: đã biết cú pháp JavaScript và đã cài Node.js.
- Ý chính: Node + Express cho phép làm full-stack bằng một ngôn ngữ duy nhất là JavaScript.

## Bài 2 — Overview of Express (1 phút)

- Express là framework web "nhanh, không áp đặt (unopinionated), tối giản" cho Node.js — một lớp trên Node giúp quản lý server.
- Vì xây trên Node nên có I/O rất nhanh; Node bất đồng bộ, đơn luồng nên nhiều request có thể xử lý đồng thời mà không nghẽn.
- API của Express giúp cấu hình route, nhận/gửi request từ front-end và kết nối database dễ dàng.

## Bài 3 — Basic Setup (10 phút)

- `npm install -g express` — cờ `-g` cài toàn cục để dùng được lệnh `express` trên terminal (khác với cài cục bộ).
- Lệnh `express` tạo scaffold, rồi `cd <thư-mục>` và `npm install` để tải các gói trong package.json (express, body-parser, cookie-parser, morgan, serve-favicon, debug, jade) vào node_modules.
- app.js là điểm vào chính: `var express = require('express'); var app = express();` — require không có `./` thì Node tìm trong node_modules; tên biến đặt tùy ý nhưng thường dùng camelCase theo tên gói.
- Có `app.set`, `app.use`, `app.get`, `app.listen`. Chạy bằng `npm start` (script trong package.json trỏ tới bin/www, dùng app.listen, cổng 3000, thêm console.log để biết server đã chạy).
- Jade là template engine đi kèm scaffold: dạng HTML rút gọn, hiển thị theo thụt lề; index.jade extends layout, đặt biến title; routes/index.js và routes/users.js; vào localhost:3000/users sẽ thấy "respond with a resource".
- Cạm bẫy: Jade rất nhạy với khoảng trắng/thụt lề — sai thụt lề sẽ lỗi hoặc hiển thị sai vị trí; sửa nội dung route trong scaffold cũ phải khởi động lại server mới có hiệu lực.

## Bài 4 — Server Setup (8 phút)

- Dựng app từ đầu thay vì scaffold: `npm init` (nhấn Enter để tạo package.json, đổi main thành app.js), `npm install express --save` (tự thêm dependency vào package.json).
- Code: `var express = require('express'); var app = express(); app.listen(8000, callback)` — dùng được cổng bất kỳ > 80, ví dụ 8000; chạy bằng `node app` hoặc `node app.js`.
- Nên log "server started" bằng callback của listen thay vì console.log ngay sau đó: code phía trên chạy đồng bộ theo thứ tự — nếu server lỗi trước khi tới dòng log thì sẽ không bao giờ thấy log; callback (nhận err, nếu có lỗi thì log "server error", ngược lại log đã khởi động) mới xác nhận server thực sự chạy. Đây là ý nghĩa của lập trình bất đồng bộ/callback: request không làm treo trình duyệt, người dùng vẫn thao tác trong lúc chờ dữ liệu.
- Scaffold cũ không có app.listen trong app.js mà dùng `npm start` qua bin/www.
- Nodemon: `npm install -g nodemon`, chạy `nodemon app` để tự khởi động lại server mỗi khi lưu thay đổi file server. Giảng viên khuyên đặt app.listen ở cuối app.js.

## Bài 5 — Order & Middleware (8 phút)

- Thứ tự khai báo trong app.js rất quan trọng. `app.set` thường đứng đầu để định nghĩa template engine và thư mục views; ngoại lệ là Swig/Handlebars phải khai báo engine trước bằng app.engine, còn Jade/EJS chỉ cần set.
- Mọi thứ bên dưới đều là middleware và dùng `app.use` — middleware là các hàm được routing layer của Express gọi trước handler cuối cùng, nằm giữa lúc bắt đầu HTTP request và lúc kết thúc response; thứ tự app.use quyết định hàm nào chạy trước.
- Ví dụ điển hình: express-session phụ thuộc cookie-parser nên phải khai báo cookie-parser trước, nếu đặt session lên trên sẽ lỗi (bản cũ < 1.5).
- Các gói đi kèm scaffold: morgan (logger, ghi ra console phương thức GET/PUT/POST/DELETE, mã trạng thái, thời gian và file tải về như stylesheet/favicon); body-parser (cho dùng req.body để lấy dữ liệu form/object từ front-end); express.static (cho truy cập thư mục public chứa CSS/JS/ảnh).
- Route: `app.use('/', routes)` trỏ tới routes/index.js, dùng router của Express 4 để tách route ra file riêng thay vì viết tất cả trong app.js; tương đương có thể viết `app.get('/', ...)` ngay trong app.js, và các động từ GET/POST/PUT/DELETE đều dùng được.

## Bài 6 — Middleware Explained (8 phút)

- Middleware là các hàm được gọi trước handler cuối cùng, mỗi hàm dùng đối tượng request/response để sửa đổi hoặc chuyển tiếp request.
- Ví dụ thực tế: route `/upload` chỉ cho người đã đăng nhập — chèn `auth.isAuthenticated` làm middleware, hàm này kiểm tra JWT token hợp lệ rồi gọi `next()` để chuyển sang `controller.upload`; controller là hàm cuối chuỗi nên không cần tham số next.
- Tất cả middleware đều có tham số tùy chọn `next` để chuyển sang hàm tiếp theo; quên gọi next() thì request bị kẹt.
- Phân biệt: `app.use(...)` chạy trên mọi request, còn middleware truyền trực tiếp vào `app.get('/...', log, hello, ...)` chỉ chạy cho URL đó.
- Ví dụ tự viết trong file middleware-ex.js: hàm log in ra ngày, req.method và req.url; hàm hello ghi "hello world" ra trình duyệt; cả hai đều gọi next(). Nhờ hoisting của JavaScript, có thể khai báo hàm ở bất cứ đâu trong file.
- Thử nghiệm: dùng app.use(log) đồng thời truyền log vào app.get thì log in ra 2 lần — chứng minh app.use chạy cho mọi request. Chạy thử bằng `node middleware-ex.js`.

## Bài 7 — Templating (10 phút)

- Cài đặt bằng `app.set('view engine', 'jade')` và `app.set('views', path.join(__dirname, 'views'))` (cũng có thể set thư mục views trực tiếp không cần path.join; path.join hay dùng với express.static).
- Các lựa chọn:
  - **Jade** — template mặc định đi kèm Express (do T. J. Holowaychuk, tác giả Express, tạo ra), HTML rút gọn, hiển thị theo thụt lề, phải thụt lề nhất quán (1 hoặc 2 khoảng trắng) nếu không sẽ vỡ giao diện; giảng viên không thích vì lý do này.
  - **EJS** — cách set tương tự, mục đích chính là lặp qua collection (ví dụ danh sách sách, hiển thị title/author), nhược điểm là không có plugin Sublime Text tốt nên hiển thị màu xấu.
  - **Swig và Handlebars** — bắt buộc dùng `app.engine(...)` để khai báo phần mở rộng (vì có thể dùng nhiều đuôi file); Swig có cú pháp lặp giống Angular với `{{ }}` và `{% for %}…{% endfor %}`; Handlebars cũng dùng `{{ }}` nhưng API phát triển hơn, đuôi .hbs hoặc .html.
- Không dùng template engine nào: nếu dùng Angular/React chỉ dùng HTML, chỉ cần `express.static` trỏ tới thư mục public chứa index.html, không set view engine.

## Bài 8 — Routing (5 phút)

- Định nghĩa route bằng `app.get/post/put/delete(đường-dẫn, function(req, res) {...})`; tham số thứ nhất là vị trí route, thứ hai là hàm nhận req (request HTTP đến) và res (thứ trả về người dùng: trang web, ảnh, JSON/XML).
- Ví dụ `app.get('/', ...)` dùng `res.render('index', ...)` để render file trong thư mục views; dùng `req.params` để lấy tham số từ URL (ví dụ :id) rồi `res.send(...)` để trả chuỗi kèm tham số.
- Dùng `express.Router()` để tách route: cấu trúc app.js (khởi động server, gán route) — views/ (file Jade) — api/ (index.js + controller). Cụ thể: `app.use('/api', require('./api'))` (require một thư mục sẽ lấy index.js trong đó), trong api/index.js tạo router, `router.get('/', controller.main)`, controller export hàm dùng `res.render('index', {title: 'Express'})`; chạy app rồi vào localhost:8000/api sẽ thấy kết quả.
- Dùng controller chỉ là cách viết gọn/tách bạch — có thể viết thẳng route trong app.js nhưng app sẽ không còn mô-đun hóa.

## Bài 9 — BONUS Lecture: Coupon Codes and Links (bài viết)

- Chỉ là nơi giảng viên để link mạng xã hội và giảm giá các khóa trả phí khác (Angular 2 Essential Training, Projects in Node.js - Build 4 Apps, Web Scraping with CasperJS, Master the MEAN Stack — đều giảm $10) cùng kênh YouTube về lập trình JavaScript và lời cảm ơn. Không có nội dung dạy Express. Không bấm vào hay đăng ký bất kỳ khóa nào trong đó.

## Áp dụng vào công việc thực tế (mock API cho HomeHub)

- Dựng backend mock nhanh: `npm init`, `npm install express --save`, viết app.js với `app.listen(8000, () => console.log('server started'))`, chạy bằng `nodemon app` để sửa là tự khởi động lại; chia file theo bài 8: app.js + routes/api (index.js + controller) để mock `GET /api/devices`, `GET /api/devices/:id`, `POST /api/devices` trả JSON danh sách thiết bị/phòng của HomeHub mà chưa cần database thật.
- Dùng middleware đúng thứ tự: `app.use(express.json())` (vai trò như body-parser ngày xưa) để đọc req.body khi thêm/sửa thiết bị, middleware log kiểu morgan để ghi phương thức/URL/thời gian, middleware auth kiểm tra token rồi gọi `next()` mới cho qua controller — đặt auth sau parser nhưng trước route, và đặt express.static cho dashboard; quên next() hoặc đặt sai thứ tự (ví dụ session trước cookie-parser) sẽ gây kẹt request/lỗi như giảng viên đã cảnh báo.
- Tổ chức route mô-đun và giao diện: dùng `express.Router()` với `app.use('/api', router)` để tách riêng nhóm route thiết bị, phòng, cảnh (scene), dùng `req.params` cho :id và `res.json(...)` thay cho res.render khi chỉ phục vụ API; nếu cần trang quản trị đơn giản thì dùng EJS/Handlebars với `app.set('views', ...)` để lặp danh sách thiết bị, còn nếu front-end là React thì chỉ cần express.static tới thư mục public như bài 7.
- Học tiếp sau khóa này: CRUD Towards Restful Api With Node Express and MongoDB (cùng stack Node/Express/MongoDB, đã đăng ký đợt 160) để nối tiếp sang làm API thật với MongoDB.
