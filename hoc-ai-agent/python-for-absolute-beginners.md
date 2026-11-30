# Python for Absolute Beginners – A Free 2-Hour Crash Course (Abul Hossain)

- Khóa học: Python for Absolute Beginners – A Free 2-Hour Crash Course — Abul Hossain, 4,2/5 (152 đánh giá), 4.022 học viên, tiếng Anh, cập nhật 7/2026, 37 bài, ~1h48m.
- Đăng ký: đợt 127 (27/11/2026), mã KNPYTHON2027, giá 0đ.
- Tiến độ: **35/37 bài** (đợt 129, 27/11/2026 — học qua video tốc độ 2x, đánh dấu hoàn thành trên Udemy, không lỗi DRM). Còn 2 bài cuối: bài 36 "Learn Python Django Real World Application Development" và bài 37 "Want to learn more ?" — bài 36 LỖI DRM (đã bấm "Thử lại" 1 lần, vẫn lỗi), thử lại trên trình duyệt/thiết bị hỗ trợ Widevine.

## Phần 1 — Installing Python and Python Editors (5/5)

- **Bài 1 — Cài Python:** tải từ python.org (bài dùng Python 3.8.3, bản executable installer), chạy bằng quyền admin, **BẮT BUỘC tích "Add Python to PATH"** trước khi Install Now, kiểm tra bằng lệnh `python --version` trong CMD/PowerShell.
- **Bài 2 — PyCharm:** IDE của JetBrains, bản Community miễn phí, bản Professional trả phí; chọn Base Interpreter khi tạo project; có debugger, console, terminal.
- **Bài 3 — Plugin PyCharm:** cài thêm plugin từ kho plugin.
- **Bài 4 — VS Code:** tải từ code.visualstudio.com, mở thư mục project, cài extension Python (22 triệu lượt tải) + autopep8; tạo môi trường ảo bằng `python -m venv venv`, kích hoạt trên Windows bằng `venv\Scripts\activate.bat`, `pip list` kiểm tra gói, `deactivate` để về môi trường toàn cục.
- **Bài 5 — Atom:** tải từ atom.io, cài plugin Atom Python Run, Autocomplete Python, Python AutoPep8, Linter Pylint, terminal; Pylint báo lỗi biến chưa định nghĩa (phân biệt hoa/thường: `var` khác `Var`).

## Phần 2 — Python Basics (4/4)

- **Bài 6 — Giới thiệu Python:** ngôn ngữ bậc cao, hướng đối tượng, mọi thứ đều là object (thuộc tính + phương thức, truy cập bằng dấu chấm); ví dụ list `operating_system = ['windows','mac','linux']`, phương thức `append('unix')`; `type(20)` trả về class int.
- **Bài 7 — Hello World đầu tiên:** tạo project PyCharm (tự tạo venv), file test.py với `variable = 'hello world'` rồi `print(variable)`, chạy bằng Run hoặc gõ tên file trong terminal.
- **Bài 8 — Biến:** biến là "container" chứa giá trị (ví dụ như ví tiền); khai báo đơn giản `name = '...'`, không cần `$` hay `;` như PHP; in bằng hàm `print()`.
- **Bài 9 — Comment:** `#` cho comment một dòng; `'''...'''` hoặc `"""..."""` cho comment nhiều dòng; nên tập thói quen comment code để sau này đọc lại vẫn hiểu.

## Phần 3 — Data Types in Python (1/1)

- **Bài 10 — Kiểu dữ liệu:** 7 nhóm — Text (str), Numeric (int, float, complex), Sequence (list, tuple, range), Mapping (dict), Set (set, frozenset), Boolean (bool), Binary (bytes, bytearray, memoryview).

## Phần 4 — Python STRING Data and Methods (24/24)

- **Bài 11 — Python String type Data:** chuỗi là dãy ký tự trong `'...'`, `"..."` hoặc `'''...'''` (chuỗi nhiều dòng); số trong ngoặc là chuỗi (`type('1234')` là str); chuỗi bất biến (immutable); chỉ số bắt đầu từ 0, `var[0]` lấy ký tự đầu, cắt lát `var[0:-1]` bỏ ký tự cuối (`var[1:5] = 'ytho'` với `var='Python'`), `len(var)` đếm ký tự.
- Mọi phương thức chuỗi đều gọi dạng `biến.phương_thức(...)` và **không thay đổi chuỗi gốc**.
- **Bài 12 — capitalize():** viết hoa chữ cái đầu, các chữ còn lại thành chữ thường. `'python'.capitalize()` → `'Python'`. (Udemy viết sai chính tả tiêu đề bài: "Sting".)
- **Bài 13 — casefold():** chuyển toàn bộ chữ hoa thành chữ thường; mạnh ("aggressive") hơn `lower()` vì xử lý được nhiều chữ hoa hơn. `'PYTHON IS POWERFUL'.casefold()` → `'python is powerful'`.
- **Bài 14 — center(độ_rộng, ký_tự_đệm):** căn giữa chuỗi trong độ dài cho trước; mặc định đệm khoảng trắng, tham số thứ hai (không bắt buộc) chỉ định ký tự đệm. `'python'.center(20)` → `'       python       '`; `'python'.center(20, 'i')` → `'iiiiiiipythoniiiiiii'`.
- **Bài 15 — count(chuỗi_con):** đếm số lần một ký tự/từ xuất hiện, trả về số nguyên. `'Python is powerful and I love Python.'.count('Python')` → `2`.
- **Bài 16 — endswith(hậu_tố):** True nếu chuỗi kết thúc bằng giá trị chỉ định. `'Python'.endswith('n')` → True; `.endswith('m')` → False.
- **Bài 17 — find(ký_tự, bắt_đầu, kết_thúc):** trả về chỉ số đầu tiên tìm thấy, không thấy trả về `-1`; tham số bắt đầu/kết thúc không bắt buộc, chỉ số kết thúc không được tính (exclusive). `'Python is powerful'.find('l')` → `17`; `.find('l', 10, 18)` → `17`; `.find('l', 10, 17)` → `-1`.
- **Bài 18 — isalnum():** True khi toàn bộ chuỗi chỉ gồm chữ cái và chữ số. `'python007'.isalnum()` → True; `'python+007'.isalnum()` → False.
- **Bài 19 — isalpha():** True chỉ khi chuỗi toàn là chữ cái (không có số). `'Python'.isalpha()` → True; `'Python007'.isalpha()` → False. Khác `isalnum()` ở chỗ `isalnum()` chấp nhận cả chữ và số.
- **Bài 20 — isdigit():** True chỉ khi chuỗi toàn là chữ số. `'123456'.isdigit()` → True; `'123456a'.isdigit()` → False.
- **Bài 21 — islower():** True khi mọi chữ cái đều là chữ thường; một chữ hoa là False. `'python is powerful and i love it'.islower()` → True. Bài này giới thiệu nhanh `isnumeric()`: giống `isdigit()`, True khi chuỗi toàn là số.
- **Bài 22 — isprintable():** True khi chuỗi chỉ chứa ký tự in được (không chứa ký tự thoát). `'python is \n powerful'.isprintable()` → False vì có `\n` (xuống dòng).
- **Bài 23 — isspace():** True chỉ khi chuỗi toàn là khoảng trắng. `' '.isspace()` → True.
- **Bài 24 — istitle():** True khi mỗi từ đều bắt đầu bằng chữ hoa. `'Python Is Powerful'.istitle()` → True.
- **Bài 25 — isupper():** True khi mọi chữ cái đều là chữ hoa. `'PYTHON IS GREAT'.isupper()` → True; `'PYTHON IS GREAt'.isupper()` → False.
- **Bài 26 — lower():** chuyển toàn bộ chuỗi thành chữ thường. `'Python is great and powerful'.lower()` → `'python is great and powerful'`.
- **Bài 27 — lstrip(ký_tự):** loại bỏ các ký tự chỉ định ở đầu chuỗi (bên trái). `',,,,,,I love Python'.lstrip(',')` → `'I love Python'`.
- **Bài 28 — replace(cũ, mới):** thay một ký tự/từ bằng giá trị mới. `'I like Python'.replace('like', 'love')` → `'I love Python'`.
- **Bài 29 — rpartition(dấu_phân_cách):** tách chuỗi tại vị trí xuất hiện của giá trị chỉ định, trả về tuple 3 phần (trước, chính giá trị khớp, sau). `'I love Python because it is powerful'.rpartition('Python')` → `('I love ', 'Python', ' because it is powerful')`. Tuple là kiểu dữ liệu Python, học ở bài sau.
- **Bài 30 — rsplit():** tách chuỗi thành list. `'Python is powerful'.rsplit()` → `['Python', 'is', 'powerful']`. List là kiểu dữ liệu Python, học ở bài sau.
- **Bài 31 — splitlines():** tách chuỗi theo dòng thành list; với chuỗi một dòng thì cả chuỗi thành một phần tử duy nhất. `'python is powerful'.splitlines()` → `['python is powerful']`; khác `split()` (tách từng từ: `['python', 'is', 'powerful']`); `rsplit()` hoạt động tương tự `split()`.
- **Bài 32 — startswith(tiền_tố):** True nếu chuỗi bắt đầu bằng giá trị chỉ định. `'Python is powerful'.startswith('Python')` → True; `.startswith('Hello')` → False.
- **Bài 33 — swapcase():** đổi hoa thành thường và ngược lại. `'python is powerful'.swapcase()` → `'PYTHON IS POWERFUL'`.
- **Bài 34 — title():** viết hoa chữ cái đầu của mỗi từ. `'i love python'.title()` → `'I Love Python'`.

## Phần 5 — Numbers in Python (1/1)

- **Bài 35 — Numbers in Python:** ba kiểu số cơ bản — `int` (số nguyên, `a = 1`), `float` (số thực, `b = 1.0`), `complex` (số phức, `c = 2 + 3j`, 2 là phần thực, 3j là phần ảo). Kiểm tra kiểu bằng `type()`: `type(a)` → int; `type(b)` → float; `type(c)` → complex. Số phức chủ yếu dùng trong toán học và kỹ thuật điện, khóa học không đi sâu.
- Ép kiểu (casting): `int(1.0)` → `1`; `float(1)` → `1.0`; `complex(1)` → `(1+0j)`.
- Số ngẫu nhiên: Python không có hàm `random()` có sẵn mà dùng module `random` trong thư viện chuẩn: `import random`, `random.randrange(1, 1000)` sinh số nguyên ngẫu nhiên trong khoảng 1–1000 (mỗi lần chạy một kết quả khác nhau, ví dụ 314, 316...).

## Tiến độ cuối khóa (đợt 130, 27/11/2026) — 36/37 bài (97%)

- **Bài 36 — Learn Python Django Real World Application Development (2 phút):** CHƯA XONG — lỗi DRM ("Không thể phát video được bảo vệ này..."), đã bấm "Thử lại" 1 lần vẫn lỗi nên dừng theo quy định. Thử lại trên trình duyệt/thiết bị hỗ trợ Widevine ở đợt sau.
- **Bài 37 — Want to learn more ? (1 phút):** ĐÃ XONG — phát bình thường, đánh dấu hoàn thành.
- Sau bài 37, Udemy hiện phần xin xếp hạng khóa học ngay trên trang (không có nút "Hỏi tôi sau") nên không đánh giá gì.

## Áp dụng

- Quy tắc cài Python trên máy mới: luôn tích "Add Python to PATH" khi cài; dùng môi trường ảo (`python -m venv venv`) cho từng project thay vì cài gói vào Python toàn cục.
- Dùng VS Code + extension Python hoặc PyCharm Community (miễn phí) để viết script Python phục vụ pipeline video/app; comment code bằng `#` ngay khi viết.
- Các phương thức chuỗi (`capitalize`, `title`, `lower`, `strip`/`lstrip`, `replace`, `split`/`rsplit`, `find`, `startswith`/`endswith`, `count`) dùng để chuẩn hoá tiêu đề/mô tả video, xử lý tên file, đếm/lọc từ khóa khi làm script pipeline video; `random.randrange()` dùng khi cần chọn ngẫu nhiên (ví dụ xáo trộn thứ tự clip, chọn nhạc nền ngẫu nhiên).
