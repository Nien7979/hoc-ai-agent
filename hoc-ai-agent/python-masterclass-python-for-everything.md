# Python Masterclass 2021: Python for Everything [AI+ML+WebDev] — Ghi chú học

- Khóa học: Python Masterclass 2021: Python for Everything[AI+ML+WebDev] — Code Block, 4,5★ (106 đánh giá), 11.451 HV, 3 phần, 20 bài, 1h44m, tiếng Anh, cập nhật 8/2021
- Link: https://www.udemy.com/course/python-masterclass-python-for-everything/
- Đăng ký: miễn phí vĩnh viễn, không mã.
- Tiến độ: trước đợt 191 đã học xong Bài 1–9 (9/20 bài, 45%) ở các đợt trước nhưng CHƯA có tóm tắt viết — ghi chú này bắt đầu từ Bài 10. 01/12/2026 (đợt 191): học xong Bài 10–12, tiến độ 12/20 (60%). Bài tiếp theo: Bài 13 "Format string" (8 phút — đã tự phát 0:37 sau khi Bài 12 xong, chưa tính là đã học).

## Tóm tắt từng bài đã học

#### Bài 10 — Strings and String slicing (11 phút) — học 01/12/2026 (đợt 191, học tiếp từ điểm dừng cũ 5:00)

- Cắt chuỗi bằng cú pháp `chuỗi[start:end]`, chỉ số bắt đầu từ 0; chỉ số cuối KHÔNG được bao gồm — ví dụ `paragraph[0:9]` in ra "I have an", muốn lấy thêm ký tự ở chỉ số 10 thì phải viết `[0:11]`.
- Bỏ trống start thì mặc định cắt từ đầu chuỗi (`[:11]`); cắt từ một vị trí đến hết chuỗi bằng cách bỏ trống end (`[11:]` in toàn bộ phần còn lại); cuối bài giới thiệu thêm cách dùng bước nhảy (step) trong slicing.

**Áp dụng:** cắt tên file video, mã đơn, đường dẫn — ví dụ lấy phần mở rộng file, lấy mã đơn từ chuỗi dài; slicing là nền tảng để xử lý chuỗi trong script tự động hóa.

#### Bài 11 — Negative slicing (4 phút) — học 01/12/2026 (đợt 191)

- Chỉ số âm đếm ngược từ cuối chuỗi — ký tự cuối cùng là -1, rồi -2, -3...; ví dụ muốn lấy từ "garage" ở cuối chuỗi thì dùng `[-6:]` hoặc `[-6:-1]` (lưu ý: dùng -1 làm end sẽ không bao gồm ký tự cuối, muốn lấy hết thì bỏ trống phần end).
- Tương tự có thể đếm ngược để cắt bất kỳ đoạn nào tính từ cuối chuỗi, ví dụ `[-37:-32]`.

**Áp dụng:** lấy đuôi file (.mp4, .srt), lấy N ký tự cuối của mã đơn/tên file mà không cần biết độ dài chuỗi.

#### Bài 12 — String Modification (3 phút) — học 01/12/2026 (đợt 191)

- Các phương thức có sẵn để chỉnh sửa chuỗi: `.upper()` chuyển thành chữ hoa, `.lower()` chuyển thành chữ thường, `.strip()` xóa khoảng trắng ở hai đầu chuỗi, `.replace(cũ, mới)` thay thế ký tự hoặc từ — ví dụ thay "i" bằng "e", thay "garage" bằng "park".
- Các phương thức này trả về chuỗi mới chứ không thay đổi chuỗi gốc.

**Áp dụng:** chuẩn hóa tên file/tiêu đề video (lower/upper), làm sạch khoảng trắng thừa khi nhập dữ liệu từ form, thay từ trong tiêu đề hàng loạt bằng `.replace()`.

#### Bài 13 — Format string (8:06) — học 01/12/2026 (đợt 192)

- Format string là cách kết hợp chuỗi và số thành một chuỗi có ý nghĩa để in ra. Nối chuỗi: `a = "hello"`, `b = "world"` → `a + b = "helloworld"`; thêm khoảng trắng `" "` ở giữa → `"hello world"`.
- Vấn đề: Python không cho nối trực tiếp số với chuỗi: `"hello" + 23` → lỗi `TypeError: can only concatenate str (not "int") to str` (JavaScript thì tự ép kiểu nên làm được).
- Giải pháp: dùng phương thức `.format()`: `txt = "My name is {} and I am {} years old".format(name, age)` → `"My name is Ankit and I am 23 years old."` — cặp `{}` là chỗ giữ, `.format()` điền giá trị theo thứ tự.
- Ví dụ: `quantity = 5`, `item = "pizza"`, `price = 10` → `"I want 5 pizza for 10 dollars each."` bằng `.format(quantity, item, price)`.
- Bẫy thứ tự: truyền đối số sai thứ tự thì câu in ra sai nghĩa → dùng chỉ số trong ngoặc `{0}`, `{1}`, `{2}` để chỉ rõ đối số nào vào vị trí nào, ví dụ `"I want {1} {0} for {2} dollars each".format(item, quantity, price)`.

**Áp dụng:** in log/tên file/tiêu đề video có chèn số (số tập, ngày, số lượng) bằng `.format()` hoặc chỉ số `{0}` để không bị lỗi TypeError khi nối số với chuỗi.

#### Bài 14 — Lists (8:03) — học 01/12/2026 (đợt 193)

- List dùng để lưu nhiều giá trị trong một biến duy nhất, viết trong dấu ngoặc vuông `[]`, ví dụ danh sách đồ cần mua `items_to_purchase = ["Apple", "Banana", 20]`.
- List là 1 trong 4 kiểu dữ liệu có sẵn của Python (cùng tuple, set, dictionary), mỗi kiểu có cách dùng khác nhau.
- Ba đặc tính: có thứ tự (ordered, chỉ số bắt đầu từ 0), có thể thay đổi (changeable), cho phép trùng lặp (allow duplicates).
- Truy cập phần tử bằng chỉ số: `items[0]` là `"Apple"`, `items[1]` là `"Banana"`, `items[2]` là `20`.
- Thay đổi phần tử: gán giá trị mới theo chỉ số, ví dụ `items[1] = "Guava"` để thay `"Banana"` bằng `"Guava"`; thêm phần tử: dùng `.append()` để thêm vào cuối danh sách (ví dụ `items.append("Pencil")`), và `.insert()` để chèn vào giữa.

**Áp dụng:** lưu danh sách file video/tên tập/mã đơn trong một biến list rồi duyệt/xử lý hàng loạt trong script tự động hóa, thay vì tạo từng biến riêng.
