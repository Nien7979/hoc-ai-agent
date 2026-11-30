# React with Hooks for Beginners — Ghi chú học (Moath M., Udemy, Course ID 4276784)

- Tài khoản: lhnien95@gmail.com ("Lê Niên"). Khóa 30 bài, đã đăng ký 23/11 ~08:40.
- Tiến độ: **30/30 (100%) — HỌC XONG 23/11 ~12:20**, đủ điều kiện nhận chứng chỉ Udemy (chưa bấm nhận).
- ⚠️ Lưu ý nguồn: khi bắt đầu phiên học 23/11 ~11:42, khóa đã ở 22/30 (73%) — các bài 1–22 đã hoàn thành từ trước trong một đợt quét mà báo cáo không về tới log, nên file này **CHỈ có tóm tắt bài 23–30** (đã học trong phiên này, xem hết video, đánh dấu hoàn thành từng bài; video phát bình thường, không lỗi DRM). Không bịa nội dung bài 1–22.
- Các bài 23–30 thuộc Phần 5 "Making Requests in React" (gọi API) + phần deploy.

## Bài 23. Introduction (Phần 5: Making Requests in React, 2 phút)

- Muốn gọi request trong React dùng **Axios** hoặc **fetch**.
- **fetch** là hàm có sẵn của JavaScript; nhận response phải tự chuyển sang JSON thủ công (`response.json()`).
- **Axios** là thư viện phải cài đặt (`npm install axios`) rồi `import axios from 'axios';` trong React script. Khác biệt: Axios tự chuyển response sang JSON; Axios có cơ chế bảo vệ chống tấn công CSRF, fetch không có.
- Cả hai đều phổ biến; khóa chọn Axios vì gọn gàng và dễ dùng hơn.
- Kiểm tra cài đặt: chạy `npm install axios` trong thư mục project, thêm import vào App.js, lưu và chạy app — không có lỗi, chỉ có cảnh báo "axios is defined but never used" (không phải lỗi, chứng tỏ đã cài đúng).
- Bài tiếp theo: xây app Article Searcher dùng Wikipedia API + Axios.

## Bài 24. The Article Searcher App (6 phút)

- Tạo app tìm kiếm bài viết Wikipedia. Tạo file mới `src/components/Search.js`: import React, functional component Search, return JSX `<h1>Test</h1>`, export default. Thay component Seconds cũ bằng Search trong App.js, chạy thử — hoạt động.
- Thay h1 bằng `<form>` chứa `<input type="text">` (mặc định input là text nếu không ghi type).
- Làm đẹp giao diện bằng **Semantic UI CSS**: tìm "semantic UI CDN" → cdnjs.com → copy link file CSS → dán vào thẻ `<head>` trong `public/index.html`, phía trên thẻ `<title>`.
- Dùng class Semantic UI: `className="ui form"` cho form; thu nhỏ thanh tìm kiếm bằng hệ thống grid: App.js return `<div className="ui grid container"><div className="eight wide column center aligned"><Search /></div></div>`. Thêm `placeholder="Search Wikipedia..."`.
- Biến input thành **controlled component** bằng hook useState: `const [value, setValue] = useState("");` (mặc định chuỗi rỗng); `<input value={value} onChange={(e) => setValue(e.target.value)} />`.
- Tạo component hiển thị kết quả: file `src/components/List.js`, import React, functional component List, return `<h1>Test</h1>`, export. Import List trong Search.js (không phải App.js) và render dưới form; cần thẻ bao ngoài nên dùng `<React.Fragment>` (div sẽ phá vỡ layout).
- Nội dung mẫu trong List: `<div className="ui segment"><a href="#"><h2>Test Page</h2></a><p>This is a test page.</p></div>` — tăng cỡ tiêu đề bằng cách bọc `<a>` trong `<h2>`/`<h3>`.

## Bài 25. Sending Requests (7 phút)

- Gửi request mỗi khi `value` thay đổi → dùng hook **useEffect** với mảng dependency `[value]`. Import axios trong Search.js.
- Trong effect, kiểm tra `if (value) { ... }` — không gửi request với chuỗi rỗng vì useEffect cũng chạy ở lần render đầu tiên (khi value = "").
- Gọi `axios.get("https://en.wikipedia.org/w/api.php", { params: { action: "query", list: "search", origin: "*", format: "json", srsearch: value } })` — các params do Wikipedia API quy định; viết dạng object params tương đương viết trực tiếp vào URL (`?action=query&list=search...`), gọn gàng hơn; có thể chỉ định thêm headers.
- Vấn đề: gửi request mỗi lần nhấn phím (value đổi mỗi lần gõ) → kém hiệu quả. Giải pháp **debounce**: `const timerId = setTimeout(() => { ...request... }, 1000)` — chỉ gửi sau 1 giây kể từ lần gõ cuối.
- `axios.get` là hàm bất đồng bộ (async): JavaScript chạy qua rồi `console.log(response)` ngay khi response chưa xong → dùng **async/await**: bọc hàm trong async, dùng `await axios.get(...)`.
- Vấn đề tiếp: gõ 2 phím A, B tạo 2 timer → dùng **return của useEffect (cleanup)** để hủy timer cũ: `return () => { clearTimeout(timerId); };`. Vì timerId khai báo trong khối if nên không dùng được trong return → khai báo ngoài: `let timerId = null;` (dùng let, không dùng const vì sẽ gán lại sau), rồi gán `timerId = setTimeout(...)`.
- Kiểm tra: mở trang + console + tab Network, gõ "cars" → sau 1 giây có request tới Wikipedia API với đúng params (action=query, list=search...). Trong tab Console, mở response object → thuộc tính `data` chứa dữ liệu thật → `data.query.search` là mảng 10 phần tử, mỗi phần tử có `title` và `snippet`.
- Code chính:
```js
useEffect(() => {
  let timerId = null;
  if (value) {
    timerId = setTimeout(async () => {
      const { data } = await axios.get("https://en.wikipedia.org/w/api.php", {
        params: { action: "query", list: "search", origin: "*", format: "json", srsearch: value }
      });
    }, 1000);
  }
  return () => { clearTimeout(timerId); };
}, [value]);
```

## Bài 26. Displaying the Results (4 phút)

- Vì results là mảng → khởi tạo state results là mảng rỗng: `const [results, setResults] = useState([]);`. Thay vì console.log, gán kết quả: `setResults(data.query.search);`.
- Dùng state để component re-render khi truyền data xuống List — đảm bảo List nhận bản dữ liệu mới nhất, không phải bản cũ.
- Truyền results xuống List: trong Search.js `<List results={results} />`; trong List.js nhận props bằng destructuring: `const List = ({ results }) => { ... }`.
- Áp template cho từng bài viết bằng hàm **map**:
```js
const renderedList = results.map((item) => {
  return (<div className="ui segment"><h2><a href="#" className="header">{item.title}</a></h2><p>{item.snippet}</p></div>);
});
```
`item` là từng phần tử của mảng results; `title` và `snippet` là thuộc tính do Wikipedia API trả về. Cách map hoạt động: map chạy hàm bên trong trên từng phần tử, áp thay đổi qua return, thu thập các phần tử đã cập nhật vào một mảng mới rồi trả về → `renderedList` là mảng chứa JSX của từng bài viết. Render mảng: chỉ cần `return renderedList;` — React tự render từng phần tử trong mảng.
- Kiểm tra: gõ "books" → kết quả hiện ra. Hai vấn đề còn lại: (1) Snippet hiển thị cả thẻ HTML thật, ví dụ `<span class="searchmatch">` — đó là cách Wikipedia nhấn mạnh từ khóa trong mô tả; (2) Console báo lỗi "Each child in a list should have a unique key" (mỗi phần tử con trong danh sách cần một key duy nhất).

## Bài 27. The dangerouslySetInnerHTML Prop (3 phút)

- Sửa vấn đề 1 bằng prop đặc biệt **dangerouslySetInnerHTML** của React. Cách dùng: trên thẻ `<p>`, ghi `dangerouslySetInnerHTML={{ __html: item.snippet }}` — prop nhận một object, trong object có key `__html` (hai dấu gạch dưới + html), giá trị là chuỗi HTML muốn chèn (`item.snippet`).
- dangerouslySetInnerHTML là prop dành riêng (reserved prop) của React, dùng để hiển thị văn bản mà **KHÔNG sanitize** (không loại bỏ thẻ HTML): nếu văn bản chứa thẻ HTML thì các thẻ đó sẽ được thực thi/hiển thị thật. Sau khi lưu: không còn thẻ `<span>` nào hiển thị nữa.
- ⚠️ **Nguy hiểm**: nếu văn bản chứa thẻ `<script>` hoặc mã độc, nó có thể chạy JavaScript trên trình duyệt — đó chính là tấn công **XSS (Cross-Site Scripting)**. Phải dùng cẩn thận và chỉ dùng khi tin tưởng hoàn toàn rằng văn bản chèn vào không độc hại — vì vậy React đặt tên prop là "dangerously" (nguy hiểm).
- Sửa link tiêu đề để dẫn tới trang bài viết thật: `href={"https://en.wikipedia.org/?curid=" + item.pageid}` — bọc trong cặp ngoặc nhọn, dùng dấu `+` để nối chuỗi với `item.pageid` (page ID do Wikipedia API trả về). Lưu ý: ban đầu giảng viên ghi nhầm dấu `/` thay vì `?` (...org/curid= → sửa thành ...org/?curid=). Muốn mở trong tab mới: thêm thuộc tính `target="_blank"` cho thẻ `<a>`.
- Code cuối (List.js):
```js
import React from "react";
const List = ({ results }) => {
  const renderedList = results.map((item) => {
    return (<div className="ui segment"><h2><a href={"https://en.wikipedia.org/?curid=" + item.pageid} className="header" target="_blank">{item.title}</a></h2><p dangerouslySetInnerHTML={{ __html: item.snippet }}></p></div>);
  });
  return renderedList;
};
export default List;
```

## Bài 28. The key Prop (2 phút)

- **key** là prop dành riêng (reserved prop) của React, giúp React xác định component nào đã thay đổi, được thêm vào hay bị xóa khỏi DOM — nói cách khác, khi React re-render component. React kiểm tra nội dung của component: nếu giống nhau thì không re-render; nếu được thêm/thay đổi/xóa thì React sẽ re-render component đó.
- Với danh sách (array), cách duy nhất để React theo dõi từng phần tử là dùng prop key. Key phải **duy nhất (unique)** và **không đổi (constant)**, để React không nhầm lẫn component này với component khác.
- Áp dụng: `key={item.pageid}` trên thẻ `<div className="ui segment">` (pageid duy nhất cho mỗi bài viết Wikipedia). Lưu và kiểm tra: tìm "books" → cảnh báo "each child in a list should have a unique key" biến mất.
- Dọn các warning còn lại: (1) App.js import axios nhưng không dùng → xóa import axios khỏi App.js (chỉ dùng axios trong Search.js); (2) Thêm `rel="noreferrer"` cho thẻ `<a>` có `target="_blank"` trong List.js. Sau khi lưu + refresh: app chạy không còn lỗi, không còn warning. Tìm "cars" → kết quả hiển thị bình thường. Kết thúc app Article Searcher.

## Bài 29. Deployment with Vercel (2 phút)

- Deploy app bằng **Vercel**: vào vercel.com, đăng nhập (chưa có tài khoản thì Sign up tạo tài khoản rồi đăng nhập; giảng viên đăng nhập bằng GitHub — tài khoản đã tạo bằng GitHub trước đó) → vào dashboard.
- Mở terminal trong thư mục project, cài Vercel CLI: `npm i -g vercel` (mất vài giây; vercel@21.0.1, added 101 packages). Sau khi cài: chạy `vercel login` → nhập email đã dùng tạo tài khoản Vercel → Vercel gửi email xác minh → mở email, mã bảo mật (security code) trong email khớp với mã hiển thị trên terminal → bấm Verify → "Email confirmed".
- Chạy `vercel`, trả lời một số câu hỏi về project (mất một lúc). Xong, Vercel cấp một URL cho app → copy URL, mở trong trình duyệt → app đã deploy.
- Lưu ý: trên bản deploy, bộ đếm Seconds không đếm mỗi giây nữa vì đã đổi thành 5000 ms (5 giây) trước đó. Muốn sửa rồi deploy lại: sửa code (đổi về 1000 ms = 1 giây), rồi chạy `vercel --prod` (mất một lúc), xong copy URL mới (hoặc refresh trang cũ) → app đã cập nhật, bộ đếm chạy mỗi giây. Đó là cách deploy trên Vercel.

## Bài 30. Alternative Method (2 phút)

- Cách deploy khác: trong thư mục project chạy lệnh `npm run build` — lệnh này tạo ra bản production-ready của app React: một file HTML duy nhất (index.html) kèm các file JavaScript tĩnh và CSS.
- Sau khi chạy xong, trong thư mục project xuất hiện thư mục mới `build`. Mở ra thấy một file index.html duy nhất và thư mục `static` — thư mục static chứa code React đã biên dịch thành JavaScript tương thích với trình duyệt.
- Tuy nhiên, nếu mở trực tiếp file index.html thì không hiển thị gì. Lý do: cuối file index.html, thẻ `<script src="...">` đang yêu cầu đường dẫn dạng `/static/js/...` — React mặc định cho rằng thư mục static được host trên một web server và cấu hình để chấp nhận các request dạng `/static/...`.
- Vì vậy khi host file này, phải cấu hình server chấp nhận request tới đường dẫn `/static/js`. Muốn chạy được ngay khi mở file index.html: thêm dấu `.` vào trước các đường dẫn trong các thẻ `<script>` (và các thẻ link tương tự), kể cả đường dẫn icon React ở đầu file — tức đổi `/static/...` thành `./static/...`. Lưu file rồi mở lại → app hiển thị bình thường.
- Sau đó chỉ cần lấy file index.html cùng thư mục static và host lên bất kỳ nhà cung cấp static hosting nào. Đó là cách deploy app bằng lệnh `npm run build`.

## Áp dụng cho công việc của Hoai

- Mẫu app Article Searcher (useState + useEffect + Axios + debounce + cleanup) dùng được ngay cho các công cụ/app React + Firebase: ô tìm kiếm gọi API có debounce 1 giây, hủy timer cũ bằng cleanup của useEffect, render danh sách bằng map + key ổn định (dùng ID thật, không dùng index).
- `dangerouslySetInnerHTML` chỉ dùng khi nguồn tin cậy (snippet Wikipedia); nội dung do người dùng nhập thì không dùng — tránh XSS.
- Deploy nhanh app React bằng Vercel CLI (`vercel --prod`) hoặc `npm run build` + sửa `/static/` thành `./static/` rồi host tĩnh.
