# CRUD Towards Restful Api With Node Express and MongoDB — Ghi chú học

- Giảng viên: Code Block — 16 bài (14 video + 1 bài đọc + 1 tài nguyên), 1 giờ, 4,2★ (152 đánh giá), 7.539 học viên, cập nhật 10/2024, tiếng Anh + phụ đề tự động.
- Đăng ký: đợt quét 160 (29/11/2026), miễn phí vĩnh viễn 0đ, không mã. Học xong: 29/11/2026, 16/16 bài, 100%, tốc độ 2x.
- Chứng chỉ: chưa xác nhận trên trang khóa học (cần kiểm tra lại mục chứng chỉ khi mở khóa).
- Link khóa học: https://www.udemy.com/course/build-your-first-restful-api-with-node-express-and-mongodb/

## Lưu ý về độ cũ của khóa học

Khóa quay từ 2021 (cập nhật 10/2024) nên một số thứ đã đổi — áp dụng phải đối chiếu tài liệu hiện tại:
- `mongoose.connect` với `useNewUrlParser: true, useUnifiedTopology: true` — từ Mongoose 6 trở đi hai options này là mặc định, không cần truyền nữa.
- `UserModel.remove(...)` đã deprecated — dùng `deleteOne` / `deleteMany` / `bulkWrite` (console cảnh báo `DeprecationWarning` nếu dùng `remove`).
- Link hướng dẫn cài MongoDB trong bài 5 đã chết (MongoDB trả 404, tài liệu đã dời); file PDF hướng dẫn cài trên Windows ở bài 6 đã lưu kèm: `mongodb-setup-in-windows.pdf`.
- Giảng viên nói nhầm ở bài 14 (`req.body` thay vì `req.params`) rồi tự sửa — lấy ID từ `req.params`, không phải `req.body`.

## Bài 1 — Introduction (1:26)

- Lộ trình: kết hợp REST API (bản thiết kế) + CRUD (thao tác) để làm web app hoàn chỉnh; sẽ học MVC (Model View Controller) để tách file, middleware, biến môi trường, xử lý lỗi và Postman để test API.

## Bài 2 — RESTAPI (1:57)

- API = Application Programming Interface — tập quy tắc để các phần mềm "nói chuyện" với nhau; ví dụ tìm video trên YouTube: gửi yêu cầu → nhận danh sách kết quả từ dịch vụ (YouTube, Facebook, GitHub, Twitter...).
- REST = Representational State Transfer — tập quy tắc khi tạo API; ngày nay hầu hết API đều là RESTful.
- CRUD = Create, Read, Update, Delete — tập quy tắc khi xây API; mọi website đều là một CRUD API theo nghĩa nào đó (tạo tài khoản, lấy thông tin, cập nhật, xóa tài khoản).

## Bài 3 — Rest Api Practically (4:44)

- Demo CRUD ngay trên bình luận YouTube: Create — viết "I love this movie" rồi bấm Comment; Read — tải lại trang vẫn thấy bình luận; Update — bấm Edit, sửa thành "I love this movie very, very much, amazing acting and screen play" rồi Save (hiện chữ "edited"); Delete — bấm Delete, bình luận biến mất. Tương tự trên Facebook: bình luận/like/cập nhật/xóa đều là CRUD.

## Bài 4 — Project Setup (7:50)

- Tạo thư mục `rest_api`; `npm init` (tạo `package.json` mặc định); `npm i express mongoose dotenv` (cài 80 gói).
- File `app.js`: `require('dotenv').config()` phải đặt TRƯỚC cả khi require express — càng sớm càng tốt; `const express = require('express')`; `const app = express()`.
- File `.env` chứa `PORT=3000` (viết hoa, dạng `NAME=VALUE`); dùng `process.env.PORT` — gọi trực tiếp `PORT` sẽ lỗi "PORT is not defined"; `app.listen(process.env.PORT, () => console.log('listening on port ' + process.env.PORT))`; chạy `node app.js` → "listening on port 3000".
- Lưu ý: đừng hardcode API key/bí mật trong code — cho vào `.env`, chỉ người tạo dự án mới xem được.

## Bài 5 — Setup Database in Your Operating System (bài đọc)

- Hướng dẫn cài MongoDB Community Server theo từng hệ điều hành qua link "Setup Guide for Different OS" → https://www.mongodb.com/docs/guides/server/install/ — LINK ĐÃ CHẾT (MongoDB trả 404, tài liệu đã dời). Udemy tự đánh dấu hoàn thành khi mở bài đọc.

## Bài 6 — Mongodb setup in windows (tài nguyên)

- Chỉ gồm file PDF "MongoDB setup in Windows pdf.pdf" (528 KB) — hướng dẫn cài đặt MongoDB trên Windows, đã lưu kèm ghi chú này.

## Bài 7 — Connecting to the database (2:59)

- Chạy server MongoDB trước (`mongod`); `const mongoose = require('mongoose')`; `mongoose.connect('mongodb://localhost:27017/restApiDB', { useNewUrlParser: true, useUnifiedTopology: true })` — hai options này để không bị lỗi/cảnh báo (nay đã là mặc định); tên database (`restApiDB`) lấy từ connection string.
- `const db = mongoose.connection; db.on('error', console.error.bind(console, 'connection error:')); db.once('open', function() { console.log('We are connected') })`.
- Thêm script vào `package.json`: `"scripts": { "dev": "nodemon app.js" }` rồi chạy `npm run dev` thay vì gõ lại `node app.js` mỗi lần.

## Bài 8 — MVC pattern Separating routes (5:07)

- Đừng viết mọi route trong `app.js` (file sẽ rối); tạo thư mục `routes` + file `routes.js`; trong đó `const express = require('express')`; `const router = express.Router()` — vì `app` đã khởi tạo ở `app.js` nên ở đây dùng `router.get`/`router.post`, không dùng `app.get`; `router.get('/', (req, res) => { res.send('Hello from Homepage') })`; `module.exports = router`.
- Ở `app.js`: `const allRoutes = require('./routes/routes')` rồi `app.use(allRoutes)` — `app.use` chính là một middleware; mở localhost:3000 thấy "Hello from Homepage".
- Đây là MVC: `app.js` chỉ cấu hình server + kết nối DB; mỗi thứ nằm ở thư mục riêng (routes, controller, model...).

## Bài 9 — Middleware (6:36)

- Middleware nằm GIỮA chu trình request → response; là một hàm bình thường trong Express, nhận tham số.
- Sơ đồ: CLIENT REQUEST → Auth Middleware → (đạt: `next()` → GET/POST ROUTE Middleware → RESPONSE; không đạt: RESPONSE "authentication failed, please login").
- Ví dụ: Facebook bắt đăng nhập mới được like; YouTube ở chế độ ẩn danh bấm bình luận → bị chuyển sang trang sign-in (auth middleware kích hoạt).
- Middleware không chỉ có auth: còn dùng để chặn truy cập một phần trang, kiểm tra thanh toán, ghi log... Nếu vượt qua kiểm tra thì nhận dữ liệu, nếu không thì nhận phản hồi yêu cầu đăng nhập/làm theo yêu cầu của middleware đó.

## Bài 10 — Understanding and Creating Schema and Models (5:28)

- Model là bản thiết kế (blueprint) để tạo dữ liệu. Thư mục `Model`, file `UserModel.js` (viết hoa chữ đầu theo quy ước).
- Code: `const mongoose = require('mongoose')`; `const UserSchema = mongoose.Schema({ title: { type: String, required: true }, description: { type: String, required: true }, date: { type: Date, default: Date.now } })`.
- Validation: `required: true` — thiếu title/description thì bị lỗi; `date` tự động lấy `Date.now`, không nhập tay; xuất model: `module.exports = mongoose.model('User', UserSchema)`; mongoose tự số nhiều tên collection: 'User' → `users`, 'Cat' → `cats`.

## Bài 11 — Postman (6:17)

- Import model trong `routes.js`: `const userModel = require('../model/UserModel')`. Trình duyệt chỉ gửi được GET → dùng Postman để gửi POST. `req.body` chứa dữ liệu client gửi; `console.log(req.body)` để xem.
- Tải Postman tại postman.com (tự gợi ý theo hệ điều hành); tạo Collection "Beginner Friendly Rest Api" + request POST `http://localhost:3000`; tab Body → raw → JSON, ví dụ `{"title": "Ankit", "description": "Hello I am a good ..."}`.
- Lỗi gặp trong bài: Send xong terminal log `req.body` = `undefined` vì JSON không được parse mặc định → sửa bằng middleware `app.use(express.json())`, và PHẢI đặt TRƯỚC `app.use(allRoutes)` (thứ tự middleware — đúng bài học từ ExpressJS Fundamentals); sau đó terminal log được title + description.

## Bài 12 — CRUD: Creating a User (4:18)

- `const user = new userModel({ title: req.body.title, description: req.body.description })`; `user.save()` trả về promise: `.then(data => { console.log(data); res.send(data) })` / `.catch(err => { console.error(err); res.json({ message: 'failed to save to the database' }) })`.
- Lỗi gặp trong bài: validation "title is required" vì body gửi `"name": "Ankit"` trong khi schema yêu cầu `title` — sửa `name` → `title` rồi Send lại thì thành công.
- Kiểm tra bằng MongoDB Compass: database `restApiDB`, collection `users`, document mẫu: `{_id: ObjectId("60cafd8c6d3e852a10ebb594"), title: "Ankit", description: "hello i am a good user", date: 2021-06-17T08:05:22.951Z, __v: 0}` — `_id`, `date`, `__v` do Mongoose tự tạo. Tạo thêm user thứ hai (Rasmika — "I am a good programmer"). Dữ liệu persistent: khởi động lại server, tải lại vẫn còn.

## Bài 13 — CRUD: Fetching all Users (4:12)

- `router.get('/', async (req, res) => { try { const allUsers = await UserModel.find(); res.send(allUsers); } catch (err) { console.log(err); res.send({ message: 'error' }); } })`; `find()` không tham số = lấy tất cả; dùng `async/await` + `try/catch` (thử chạy code, lỗi thì chạy code trong catch).
- Lỗi gặp trong bài: `ReferenceError: ... is not defined` do gõ sai tên biến — sửa lại thì chạy.
- Test Postman: GET `http://localhost:3000` → trả về mảng 3 user.
- Mã trạng thái HTTP: 200 = OK (GET thành công), 201 = Created; 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.

## Bài 14 — CRUD: Retrieving Individual User (3:20)

- Route có tham số URL: `router.get('/:userId', async (req, res) => { try { const user = await UserModel.findById(req.params.userId); res.json(user); } catch (err) { res.json({ message: err }); } })`.
- ID lấy từ `req.params`, KHÔNG phải `req.body` (giảng viên lúc đầu nói nhầm `req.body` rồi tự sửa thành `req.params`).
- Test: tạo user mới "John" ("I am a good programmer") bằng POST, copy `_id` của John, GET `http://localhost:3000/<id>` → trả về đúng document của John.
- Lưu ý thứ tự route: `/:userId` phải đặt SAU route `/` vì Express khớp route theo thứ tự khai báo.

## Bài 15 — CRUD: Updating a User Data (2:49)

- `router.put('/:userId', async (req, res) => { try { const updatedUser = await UserModel.updateOne({ _id: req.params.userId }, { $set: { title: req.body.title, description: req.body.description } }); res.json(updatedUser); } catch (err) { res.json({ message: err }); } })`.
- Test Postman: PUT `http://localhost:3000/<id của John>` với body `{"title": "John Doe", "description": "I am a good magician"}` → phản hồi `{n: 1, nModified: 1, ok: 1}`, status 200 OK; kiểm tra lại bằng GET `/:userId` → "John Doe" / "I am a good magician".
- Lưu ý: lời giảng nói dùng PUT nhưng trong demo Postman hiển thị PATCH (cùng URL và body, kết quả như nhau).

## Bài 16 — CRUD: Deleting a User (2:56)

- `router.delete('/:userId', async (req, res) => { try { const deletedUser = await UserModel.deleteOne({ _id: req.params.userId }); res.json(deletedUser); } catch (err) { res.json({ message: err }); } })`.
- Giảng viên ban đầu dùng `UserModel.remove(...)` nhưng console cảnh báo `(node:11268) DeprecationWarning: collection.remove is deprecated. Use deleteOne, deleteMany, or bulkWrite instead.` → đổi sang `deleteOne` thì hết cảnh báo.
- Test: DELETE `http://localhost:3000/<id>` → `deletedCount: 1`; GET lại → `null`; GET all → chỉ còn 2 user.
- Tổng kết toàn khóa: Create (POST) → Read (GET tất cả + GET một user) → Update (PUT) → Delete (DELETE).

## Nối tiếp kiến thức từ ExpressJS Fundamentals

- `app.js` khởi tạo app + `app.listen`; middleware đúng thứ tự (`express.json()` trước khi gắn routes); `express.Router()` tách route khỏi file chính; `res.json`/`res.send` trả dữ liệu.
- Cộng thêm: `mongoose.connect`, Schema/Model, `async/await` + `try/catch`, phân biệt `req.params` (ID trên URL) với `req.body` (dữ liệu JSON gửi lên), mã trạng thái HTTP, Postman và biến môi trường `.env`.

## Áp dụng vào công việc thực tế (API thật cho HomeHub, thay mock API)

- Dựng backend thật thay cho mock API ở ghi chú ExpressJS Fundamentals: `npm init`, `npm i express mongoose dotenv`, viết `.env` chứa `PORT` và `MONGODB_URI` (không hardcode bí mật vào code), `require('dotenv').config()` đặt ngay đầu `app.js`.
- Cấu trúc thư mục theo MVC: `app.js` (cấu hình server + `mongoose.connect` + `app.listen`) — `routes/` (router thiết bị/phòng/cảnh) — `models/` (schema Mongoose) — `middleware/` (auth, log).
- Model thiết bị ví dụ: `DeviceSchema = mongoose.Schema({ name: { type: String, required: true }, type: { type: String, required: true }, room: { type: String, required: true }, status: { type: String, default: 'off' }, createdAt: { type: Date, default: Date.now } })`; `module.exports = mongoose.model('Device', DeviceSchema)` (collection tự thành `devices`).
- 5 endpoint chuẩn: `POST /api/devices` (tạo mới, `new Device(req.body)` + `save()`, trả 201), `GET /api/devices` (`find()`), `GET /api/devices/:id` (`findById(req.params.id)`), `PUT /api/devices/:id` (`updateOne({ _id }, { $set: req.body })`), `DELETE /api/devices/:id` (`deleteOne`, kiểm tra `deletedCount`).
- Thứ tự middleware bắt buộc: `app.use(express.json())` TRƯỚC `app.use('/api', router)` (nếu không `req.body` sẽ `undefined` như lỗi ở bài 11); auth middleware đặt sau parser nhưng trước route; route `/:id` đặt SAU route `/`.
- Viết handler bằng `async/await` + `try/catch`, trả `res.json` kèm mã trạng thái (200 OK, 201 Created); dùng `deleteOne` thay cho `remove` đã deprecated; bỏ hai options `useNewUrlParser`/`useUnifiedTopology` vì Mongoose mới đã mặc định.
- Test bằng Postman (collection riêng cho HomeHub, body raw JSON) và kiểm tra dữ liệu bằng MongoDB Compass; chạy dev bằng `nodemon` qua script `"dev": "nodemon app.js"`.
- Học tiếp sau khóa này: Python Masterclass 2021 (đợt 160, 20 bài, 1h44m) hoặc Learn Javascript for Free 2022 (đợt 160, 8 bài, 1h56m) — ưu tiên Python Masterclass để nối tiếp lộ trình Python v9.
