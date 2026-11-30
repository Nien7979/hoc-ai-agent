# React Fundamentals: Build Your First Dynamic Web Application

- Giảng viên: Vijayakumar K — tiếng Anh, phụ đề tự động tiếng Anh
- Quy mô: 5 phần, 17 bài, 1 giờ 03 phút
- Link: https://www.udemy.com/course/react-fundamentals-build-your-first-dynamic-web-application/
- Tiến độ: **17/17 (100%) — HỌC XONG 23/11/2026 ~07:52–08:15**, đủ điều kiện nhận chứng chỉ Udemy (chưa bấm nhận)
- Cách học: video Udemy KHÔNG phát được trên trình duyệt cloud (lỗi "Không thể phát video được bảo vệ này", 0:00/0:00 ở cả 17 bài, bấm "Thử lại" vẫn lỗi) — học qua **bản phiên âm (transcript) chính thức** của Udemy, đầy đủ cả 17 bài. Tất cả 17 bài đã đánh dấu hoàn thành trên Udemy (P1 3/3, P2 4/4, P3 4/4, P4 4/4, P5 2/2).
- Lưu ý: bản phiên âm tự động có lỗi ghi gộp — đã sửa lại đúng khi ghi chú (xem mục cuối). Bài 3 thực chất dạy cài Node.js cho backend, không phải cài React.

## Phần 1 — Nền tảng

### Bài 1. Welcome to the Course (3:48)
Ba trụ cột của React:
1. **Phát triển theo component** — UI như ngôi nhà lắp từ bộ phận thiết kế sẵn (cửa, cửa sổ); component là đơn vị tự chứa, tự quản lý giao diện + hành vi (button, navbar, user card). Lợi ích: tái sử dụng, cô lập lỗi (sửa 1 chỗ, mọi instance cập nhật), làm việc song song.
2. **Quản lý state** — state là dữ liệu thay đổi theo thời gian (nội dung giỏ hàng, tổng tiền). Quản lý tốt = một nguồn sự thật duy nhất: 1 component đổi state thì mọi component liên quan tự cập nhật.
3. **Hooks** — công cụ mạnh nhất của React hiện đại. Trước hooks phải dùng class cồng kềnh. `useState` cho state nội bộ (menu mở/đóng); `useEffect` xử lý side effect (fetch API, timer, thao tác DOM).

### Bài 2. What Is React? (3:07)
- Thách thức cốt lõi: quản lý state. Cập nhật DOM thủ công (tìm từng phần tử rồi sửa) tẻ nhạt, chậm, dễ lỗi.
- React xem UI như gạch Lego: component độc lập, tự chứa; 1 button hỏng không làm sập cả app.
- **State** = bộ nhớ nội bộ của component (giá trị bộ đếm, menu mở hay không). **Props** = dữ liệu cha truyền xuống con, giao tiếp có kiểm soát.
- **Virtual DOM**: cập nhật DOM thật tốn kém. React cập nhật bản sao VDOM nội bộ trước, so sánh VDOM mới/cũ, chỉ áp thay đổi tối thiểu lên DOM thật.
- Chuyển đổi tư duy: từ **imperative** (viết từng bước: tìm phần tử, đổi class, cập nhật text) sang **declarative** (chỉ khai báo kết quả mong muốn, ví dụ "đã đăng nhập thì hiện profile" — React lo phần "làm thế nào").
- Khi state đổi, chỉ component cần thiết mới re-render. Luồng dữ liệu một chiều (đi xuống) = một nguồn sự thật duy nhất.

### Bài 3. Setting Up Your React Development Environment (3:32)
⚠️ Nội dung thực tế: cài đặt môi trường **Node.js** cho backend JavaScript, không phải cài React.
- Node.js = runtime JavaScript ngoài trình duyệt, dùng cho server và CLI. Tải bản LTS từ nodejs.org, cài kèm npm.
- Kiểm tra: `node -v`, `npm -v` — thấy số phiên bản là đúng.
- Tạo dự án: `mkdir mynodeapp` → `cd mynodeapp` → `npm init -y` tạo `package.json` (manifest: metadata + dependencies). `node_modules` chứa package npm tải về — không sửa thủ công.
- File chính `index.js`; kiểm tra bằng `console.log("node environment initialized")`; chạy bằng `node index.js`.

## Phần 2 — JSX, component, props

### Bài 4. Understanding React Project Structure (4:09)
- Cấu trúc file sạch = xương sống của app mở rộng được. Tổ chức trong thư mục `src`.
- **Mô-đun hóa**: gom file liên quan của 1 tính năng/component vào 1 thư mục riêng (ví dụ component card + file CSS đi kèm trong thư mục `card`).
- `components/`: UI tái sử dụng (button, modal, navbar). Mỗi component là mini-module: `button/index.jsx` (logic), `button.css` (style), `types.ts` (định nghĩa prop).
- `styles/`: CSS reset toàn cục, biến (màu, typography) — không rải style chung qua nhiều thư mục component.
- `assets/`: ảnh, SVG, font dùng toàn cục — tách khỏi logic component.
- `utils/` / `helpers/`: hàm thuần không liên quan UI cụ thể (định dạng ngày, wrapper gọi API). Custom hook nằm riêng trong `hooks/` — tránh làm component chính phình to.
- Tính nhất quán quan trọng hơn sự hoàn hảo lúc đầu.

### Bài 5. JSX Fundamentals (3:49)
- JSX: viết code trông như HTML nhưng chạy trong JavaScript. JS thuần tạo hàng chục phần tử lồng nhau thì dài dòng, dễ lỗi.
- Trình duyệt không đọc JSX trực tiếp: công cụ build như **Babel** chuyển mỗi đoạn JSX thành lệnh gọi hàm React (ví dụ `<div>` → JS "tạo phần tử div"). Cú pháp đẹp, thực thi vẫn là JS thuần, quản lý bởi Virtual DOM.
- Nhúng biểu thức JS vào JSX bằng `{}`: hiển thị giá trị bộ đếm, lời chào cá nhân hóa; render có điều kiện (chỉ hiện lỗi khi form trống); áp class CSS khi hover.
- Danh sách: đừng viết 5 thẻ riêng cho 5 tên sản phẩm — dùng `map` rồi nhúng vào JSX để sinh markup tự động. Đây là nền tảng xây UI mở rộng được.
- Đừng dồn logic vào 1 file khổng lồ: mỗi phần UI (navbar, thẻ item) là component chuyên biệt.

### Bài 6. Building Your First React Components (7:06)
- **Class component (legacy)** vs **functional component + hook**:
  - Class: kế thừa lớp cơ sở React, state trong `this.state`, lifecycle `componentDidMount` / `componentWillUnmount`. Vướng mắc lớn nhất: binding `this` — quên bind thì method dùng state/props nội bộ lỗi âm thầm lúc runtime.
  - Functional: hàm nhận props, trả về JSX. Hook `useState` / `useEffect` "móc" vào state và lifecycle mà không cần class — sạch hơn, dễ đọc, dễ test.
- State: class dùng `this.state` + `this.setState`; functional dùng `const [stateValue, setStateFunction] = useState(initialValue)`.
- Side effect: class dùng nhiều lifecycle method riêng biệt; hook gom tất cả vào **một** `useEffect`, mảng phụ thuộc điều khiển khi nào chạy lại.
- Khuyến nghị: mọi phát triển React mới ưu tiên functional component + hook. Class chỉ còn gặp trong codebase cũ.
- Ghi nhớ: state → `useState`, side effect → `useEffect`, logic cốt lõi nằm trong hàm đơn giản. Thành thạo hook = tư duy hàm về dữ liệu UI.

### Bài 7. Passing Data with Props (3:37)
- Props = tham số truyền vào component; component con như cỗ máy chuyên dụng, props là nguyên liệu thô (nội dung, màu, kích thước hiển thị).
- Mục tiêu: separation of concerns + tái sử dụng — 1 component user card, cha cấp dữ liệu khác nhau cho từng instance, thay vì viết 5 component gần giống nhau.
- Truyền props trong JSX cha như thuộc tính HTML: chuỗi tĩnh bọc nháy đơn; dữ liệu động (biến, mảng, phép tính) dùng `{}`.
- Trong component con, mọi đầu vào gộp thành 1 object `props`, truy cập `props.name`, `props.age`. Thực tế hay truyền object (hồ sơ đầy đủ) hoặc mảng (danh sách sản phẩm) — gom dữ liệu liên quan thành 1 object prop; với mảng, con dùng `map`.
- **Luồng dữ liệu một chiều nghiêm ngặt**: con không được tự ý sửa props — chỉ đọc. Muốn đổi state thì con báo ngược lên cha bằng hàm callback.
- Khi `map` mảng phải cung cấp prop `key` duy nhất để React cập nhật DOM hiệu quả.
- Quy trình: cha sở hữu state → truyền props xuống; con là presentation layer, nhận props và render UI.

## Phần 3 — State, sự kiện, render có điều kiện

### Bài 8. Understanding State with useState (2:54)
- `useState` trả về mảng 2 phần tử: `[giá trị hiện tại, hàm setter]`. Bắt buộc truyền giá trị khởi tạo, ví dụ `useState(0)` cho bộ đếm.
- **Không sửa biến state trực tiếp** — phải gọi setter. Setter báo React "dữ liệu đang đổi", React re-render và cập nhật UI. Sửa thủ công → React không biết, render dữ liệu cũ (stale data). Coi biến state là chỉ đọc.
- **Functional update**: truyền 1 hàm vào setter (`setCount(prev => prev + 1)`) để luôn làm việc với giá trị mới nhất, tránh lỗi do render bất đồng bộ.
- Tính cô lập: state của component A không can thiệp state của component B — debug và bảo trì dễ hơn.
- Luồng: khởi tạo → đọc (hiển thị) → cập nhật có kiểm soát (kích hoạt re-render). `useState` mang lại "bộ nhớ" cho functional component.

### Bài 9. Handling User Events (3:20)
- React dùng **Synthetic Events** (bọc sự kiện gốc của trình duyệt, API nhất quán cross-browser), không dùng DOM listener trực tiếp.
- `onClick`: truyền thẳng hàm vào prop `onClick`; bọc logic trong method chuyên biệt cho code sạch.
- Form submit: dùng `onSubmit` trên thẻ form; **luôn gọi `event.preventDefault()` ngay lập tức** — ngăn tải lại toàn bộ trang, để state tiếp quản.
- Mọi handler nhận đối tượng event làm tham số đầu tiên (`event.target` cho biết input nào kích hoạt).
- `onChange` cho trường input (kích hoạt mỗi khi giá trị đổi); `onKeyDown` bắt phím cụ thể (Enter, Tab). Kết hợp để làm validation phức tạp, gợi ý tự động.
- **Controlled component**: state React là nguồn sự thật duy nhất cho giá trị input — `value` = state, `onChange` cập nhật state. Ví dụ form đăng nhập: `onChange` bắt username, `onSubmit` khi Enter/Submit, `onBlur` validate khi rời trường.

### Bài 10. Conditional Rendering (3:40)
- Không thể viết khối `if` nhiều dòng trực tiếp trong JSX — 3 mẫu:
  1. **Ternary** (`điều kiện ? A : B`): lựa chọn nhị phân, ví dụ `isLoggedIn` true → thông điệp chào mừng, false → nhắc đăng nhập.
  2. **Short-circuit** (`điều kiện && <Component />`): nội dung tùy chọn — điều kiện false thì không render gì. Ví dụ `itemsCount > 0 && <CartItems />`.
  3. **Gán biến có điều kiện**: logic phức tạp / lồng nhiều ternary → dùng `if-else` JS chuẩn gán component vào biến trước `return`, rồi render biến đó.
- Chọn mẫu: A hoặc B rõ ràng → ternary; "có thì render, không thì thôi" → `&&`; logic phức tạp → biến.

### Bài 11. Rendering Lists and Using Keys (4:16)
- `map` = dây chuyền lắp ráp: mảng dữ liệu thô vào → mỗi object thành 1 instance component (user card...). Mở rộng UI bằng cách đổi tập dữ liệu gốc.
- **`key`**: React dùng key để nhận diện duy nhất từng phần tử — khi state đổi, key cho biết cái gì đổi/thêm/xóa (quá trình **reconciliation**). Không có key đúng, React có thể re-render lại cả danh sách dù chỉ 1 item đổi.
- Quy tắc: dùng định danh ổn định, duy nhất từ dữ liệu (lý tưởng là ID cơ sở dữ liệu). **Không dùng array index làm key** nếu danh sách có thể sắp xếp/lọc/sửa — chỉ an toàn khi danh sách hoàn toàn tĩnh. Ngoại lệ hiếm: dữ liệu thật sự không có ID thì dùng index làm dự phòng, nhưng cẩn thận với kéo-thả sắp xếp lại.
- Quy trình 3 bước: (1) có mảng dữ liệu; (2) `map` biến mỗi item thành component; (3) gán `key` ổn định, duy nhất cho phần tử ngoài cùng trong vòng `map`.

## Phần 4 — Form, useEffect, error boundary

### Bài 12. Building Forms with React (2:58)
- Form HTML chuẩn là **uncontrolled**: input tự quản lý state nội bộ, React không đọc được dữ liệu cho đến khi submit → khó validate và cập nhật UI động.
- **Controlled component**: component (không phải trình duyệt) là nguồn sự thật duy nhất. Hai prop then chốt: `value` (input hiển thị đúng state) + `onChange` (mỗi lần gõ, state cập nhật ngay).
- Handler: nhận event → lấy giá trị mới từ `event.target` → gọi setter → re-render.
- Lợi ích: reactivity — validate/định dạng theo thời gian thực (chặn email sai regex ngay khi đang gõ). Áp dụng cho select (`value` = option được chọn) và checkbox (toggle state Boolean).
- Nguyên tắc: state React luôn quyết định input hiển thị cái gì.

### Bài 13. Understanding the useEffect Hook (2:33)
- Side effect: log console, thay đổi DOM thủ công, subscription, network request — phá vỡ mô hình render thuần của React, cần công cụ chuyên biệt.
- Cấu trúc: `useEffect(() => { /* setup */ }, [dependencies])`. Mặc định chạy sau mỗi lần render.
- Fetch dữ liệu: bọc fetch trong `useEffect` với mảng phụ thuộc rỗng `[]` = "chỉ chạy 1 lần sau render đầu tiên" — ngăn gọi API vô hạn.
- Mảng phụ thuộc: nếu effect dùng 1 prop/state cụ thể, phải đưa vào mảng; khi dependency đổi, hàm cleanup chạy trước rồi setup chạy lại.
- **Cleanup**: hàm `return` trong effect — gỡ event listener, xóa timer, hủy subscription. Chu trình: mount → effect chạy; dependency đổi → cleanup rồi chạy lại; unmount → chỉ cleanup chạy.
- Luôn liệt kê mọi giá trị ngoài (prop, state, hàm) dùng trong effect để tránh stale closure.

### Bài 14. Dependency Arrays and Cleanup (3:21)
- **Stale closure**: dùng state/props trong `useEffect` mà không khai báo → effect chạy mãi với giá trị ban đầu đã lỗi thời.
- Mảng phụ thuộc = "bảng điều khiển"/whitelist: bỏ qua → effect chạy sau mỗi render (kém hiệu năng); thêm dependency → chỉ chạy khi giá trị đó đổi.
- Ví dụ: component nhận prop user ID và fetch theo ID đó → bắt buộc đưa user ID vào mảng phụ thuộc, nếu không sẽ fetch API cũ/sai khi ID đổi.
- Nếu mở kết nối/subscription/listener mà không đóng khi component biến mất → rò rỉ bộ nhớ, lỗi runtime. `return` trong effect = routine teardown (hủy đăng ký, xóa timer, `removeEventListener`).
- Hai quy tắc: (1) dependencies là lưới an toàn — luôn liệt kê; (2) cleanup là trách nhiệm của mình — mở gì thì đóng nấy. Kết hợp = "perfect effect": chỉ chạy khi cần, luôn tự dọn dẹp.

### Bài 15. Error Boundaries (4:14)
- 1 component lỗi khi render có thể làm sập toàn bộ app (màn hình trắng chỉ vì 1 mảnh dữ liệu sai định dạng hoặc 1 API thất bại).
- **Error boundary** = class component bọc (wrapper) cung cấp lưới an toàn: không ngăn lỗi xảy ra, mà ngăn lỗi gây thất bại toàn diện — bắt lỗi render trong boundary và hiển thị UI fallback trang nhã.
- Triển khai: class component chuyên biệt với lifecycle `componentDidCatch` (+ phương thức tĩnh `getDerivedStateFromError` — tên trong transcript bị gộp, đối chiếu lại tài liệu React khi áp dụng). `getDerivedStateFromError(error)` nhận lỗi; `componentDidCatch(error, info)` nhận thêm component stack trace để log debug.
- Khi lỗi bị bắt → cập nhật state boundary thành `true` → render UI fallback thay vì component con hỏng.
- Giới hạn: chỉ bắt lỗi render trong JSX. Lỗi bất đồng bộ (fetch, timeout) xảy ra ngoài vòng đời render → boundary không bắt được; kết hợp với `try/catch`.
- Chu trình: component ném lỗi lúc render → boundary bắt qua `componentDidCatch` → log chi tiết + cập nhật state → hiển thị fallback.

## Phần 5 — Tích hợp và tổng kết

### Bài 16. Building the App: Integration (3:07)
- Dashboard = trung tâm vận hành, không chỉ tập hợp biểu đồ. Mục tiêu: luồng liền mạch — người dùng hiếm khi rời màn hình.
- Bố cục: chỉ số chính (key metrics) tóm tắt hiệu suất ở trên cùng; bên dưới là phân tích chi tiết (biểu đồ xu hướng, bảng từng bản ghi).
- Dashboard chỉ đọc là vô dụng: thêm **form tương tác** — cập nhật bản ghi, gửi yêu cầu mới ngay trên màn hình; input phản hồi ngay vào biểu đồ/chỉ số (real-time).
- Liên kết component bằng bộ lọc và dependencies: đổi khoảng ngày → mọi biểu đồ (doanh số, khách hàng, lợi nhuận) cập nhật ngay — hiệu ứng lan tỏa (cascading effect).
- Đơn giản là tối quan trọng: không nhồi quá nhiều chỉ số; nhãn rõ ràng, mã màu nhất quán; tóm tắt trên cùng, mục hành động ở giữa, chi tiết sâu ở dưới.
- Mở rộng: thiết kế mô-đun — mỗi view là module độc lập, thay/cập nhật không phá toàn bộ hệ thống; kiểm tra hiệu năng khi tải nặng.
- Thực hành: lấy 1 tập dữ liệu nhỏ, xây dashboard ≥3 khung nhìn dữ liệu, liên kết bằng form và bộ lọc có thể hành động.

### Bài 17. Course Wrap Up (3:30)
- Ôn lại: component composition (Lego), props + quan hệ cha-con, `useState`, `useEffect`, `key` duy nhất khi map danh sách, tránh re-render không cần thiết.
- Bước tiếp theo — **global state**: prop drilling qua nhiều tầng trở nên rối rắm. So sánh **Context API** (tốt cho theme/cài đặt đơn giản) với **Redux / Zustand** (luồng dữ liệu phức tạp, app lớn — hiệu năng tốt hơn, cấu trúc dự đoán hơn). Khám phá cả ba.
- Tối ưu hiệu năng: `useCallback` memoize hàm (ngăn tạo lại khi truyền props xuống); `useMemo` cache giá trị tốn kém (phép tính nặng chỉ chạy khi dependencies đổi).
- **TypeScript**: static typing, bắt lỗi trước khi chạy, type props và state đúng → code từ "chạy được" lên "vững chắc, chuẩn doanh nghiệp".
- **Framework full-stack**: Next.js / Remix — giải quyết routing, server component, fetch dữ liệu; SSR cải thiện SEO, thời gian tải lần đầu, trải nghiệm production.
- Cách duy nhất củng cố kiến thức: thực hành liên tục — xây dự án portfolio dùng TypeScript, global state, SSR.

## Áp dụng vào công việc của Hoai
- Bộ 3 khóa Corbin Brown (Setup + Frontend + Backend với Cursor AI + Firebase) đã học xong trước đó cho công thức app React + Firebase; khóa này bổ sung nền tảng React chuẩn (component, props, state, hooks, form, error boundary) để viết và refactor code React cho app của Hoai đúng pattern, thay vì chỉ dựa vào code AI sinh ra.
- Pattern áp dụng ngay: cấu trúc thư mục `components/` + `hooks/` + `utils/` + `styles/` + `assets/`; controlled component cho mọi form; `key` = ID ổn định khi render danh sách; `useEffect` luôn khai đủ dependencies + cleanup (tránh rò rỉ subscription/timer); error boundary bọc các khối UI dễ lỗi (dữ liệu API) để app không trắng màn hình.
- Khóa tiếp theo ưu tiên học: "REAL-WORLD REACT.JS WEB PROJECT MASTERY" (đã đăng ký 06:25 ngày 23/11) — thực hành dự án thật, rồi "Express.js Fundamentals" + "Node.js Basics" (đăng ký đợt này) cho backend.

## Lưu ý về bản phiên âm tự động (đối chiếu khi áp dụng)
- "nodev" = `node -v`; "npmv" = `npm -v`; "mtiderial"/"mkdiariel" = `mkdir`; "npm init y" = `npm init -y`; "node-index.js" = `node index.js`
- "event.prevectDefault()" = `event.preventDefault()`; "ZooSta" = Zustand; "an R bar" = a navbar; "Activity is key" có thể là "Reactivity is key"
- Bài 15: tên phương thức lifecycle tĩnh bị gộp giữa `getDerivedStateFromError` và `componentDidCatch` — đối chiếu tài liệu React chính thức trước khi dùng
- Bài 3 dạy cài Node.js (backend), không phải cài React; một số bài có phần mở/kết kiểu video YouTube (kêu gọi like/subscribe) dù là khóa Udemy
