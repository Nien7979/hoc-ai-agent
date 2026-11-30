# Python for Beginners [2025]: Zero to Hero — Ghi chú học

- Giảng viên: Manish Agarwal
- Khóa Udemy: https://www.udemy.com/course/python-for-beginners-2025-zero-to-hero/ (course ID 6401091)
- Quy mô: 10 phần, 23 bài giảng, 1 giờ 59 phút (Udemy đếm 26 mục gồm cả quiz/bài viết)
- Tài khoản học: lhnien95@gmail.com ("Lê Niên")
- Tiến độ: 15/26 mục (58%) sau đợt quét Udemy 35, 23/11/2026 ~14:33–15:00. Phần 5 "Operators and Expressions" đạt 3/4; bài còn lại của phần 5 là "Practice - Operators and Expressions" (bài tập nộp code) — BỎ QUA theo quy tắc. Bài tiếp theo: Phần 6 "Control Flow Statements" (0/5, 21 phút). Hai bài tập thực hành "Practice - Python Basics and Syntax" và "Practice - Data Structures in Python" (mỗi bài 20 phút, yêu cầu nộp code) — BỎ QUA theo quy tắc không làm bài tập nộp code dài.

## Bài 1 — Welcome (video, 1 phút)

Giảng viên Manish giới thiệu khóa học dành cho người mới hoàn toàn, không cần kinh nghiệm lập trình. Lộ trình: cú pháp → cấu trúc dữ liệu → toán tử → câu lệnh điều kiện → hàm → xử lý ngoại lệ → lập trình hướng đối tượng. Cuối khóa có dự án thực hành để áp dụng kiến thức. Học viên có thể nhắn hỏi giảng viên bất cứ lúc nào.

## Bài 2 — Your Learning Goals (bài viết, 1 phút)

Bài viết yêu cầu học viên xác định mục tiêu học tập: học Python để làm gì, tự đánh giá trình độ hiện tại, chọn mục tiêu thực tế; điền biểu mẫu Google Form khảo sát của giảng viên.

## Bài 3 — Install Python (video, 2 phút)

Vào python.org, mục Download, tải bộ cài Python 3.13.1 (bản mới nhất cho hệ điều hành). Mở bộ cài, tích chọn "Add Python to path", bấm "Install Now", chờ xong rồi bấm "Close". Kiểm tra bằng Command Prompt với lệnh `python --version` — phải hiện 3.13.1 là cài đặt thành công.

## Bài 4 — Install PyCharm (video, 2 phút)

Tải PyCharm Community Edition (miễn phí, phù hợp người mới) tại jetbrains.com/pycharm. Chạy bộ cài, chọn tạo shortcut trên desktop và thêm thư mục bin vào PATH. Mở PyCharm, bấm "New Project", đặt tên dự án LearnPython, chọn interpreter Python vừa cài, bấm "Create". Tạo thư mục "Src" để chứa các file script, tạo file Python tên "hello", viết chương trình đầu tiên `print("Hello World")`, chuột phải chọn Run 'Hello' — console in ra "Hello world" nghĩa là interpreter đã thiết lập đúng.

## Bài 5 — Input, Output and Data Type Conversion (video, 6 phút)

Hàm `input()` nhận dữ liệu người dùng trong lúc chạy chương trình, ví dụ `user_input = input("Enter something")` rồi in lại bằng `print()`. Điểm quan trọng: `input()` luôn trả về chuỗi (str) — kiểm tra bằng `type()`. Muốn nhập số thì phải ép kiểu bằng `int()`/`float()`. Ví dụ: nhập tên rồi nhập tuổi, ép tuổi sang `int` rồi cộng 1 để in "Your age will be 21 years old next year". Nếu không ép kiểu, phép tuổi + 1 sẽ báo lỗi "can only concatenate str (not 'int') to str". Cuối bài giảng viên nhắc làm bài tập thực hành ở mục assignment.

## Bài 6 — Variables (video, 9 phút)

Biến là "chiếc hộp có nhãn" để lưu trữ giá trị; mỗi biến có kiểu dữ liệu và giá trị. Ví dụ: `name = "Alice"` (chuỗi, viết trong ngoặc kép), `age = 25` (số nguyên), `height = 5.7` (số thực), `is_student = True` (Boolean). Dùng `print()` để in giá trị và `type()` để kiểm tra kiểu. Python là ngôn ngữ kiểu động (dynamically typed) — không cần khai báo kiểu trước như Java/C, trình thông dịch tự xác định kiểu lúc chạy và biến có thể đổi kiểu trong lúc chạy. Gán nhiều biến trên một dòng: `a = b = c = 10`, hoặc `name, age, height, is_student = "John", 15, 5.10, False`. Hoán đổi hai biến không cần biến tạm bằng cú pháp `a, b = b, a` (tuple unpacking). Bài tiếp theo sẽ học về toán tử.

## Bài 7 — Trắc nghiệm 1: Basics (quiz, 5 câu, đúng 5/5)

Quiz ôn lại quy tắc đặt tên biến, nhập/xuất và ép kiểu dữ liệu. (1) Tên biến không hợp lệ là `2value` vì tên biến không được bắt đầu bằng số. (2) Nhập số nguyên đúng cách: `num = int(input("Enter number: "))`. (3) `x = 5`, `y = "5"` thì `print(x + int(y))` in ra 10. (4) `a = "10"`, `b = 5` thì `print(a * b)` in ra `"1010101010"` vì chuỗi nhân số nguyên sẽ lặp lại chuỗi. (5) Hàm `input()` luôn trả về kiểu `str`. Bài học rút ra: `input()` luôn trả chuỗi nên muốn tính toán số học phải ép kiểu bằng `int()` trước; phép nhân chuỗi với số nguyên lặp lại chuỗi đó.

## Bài 8 — Tuples (video, 2:36)

Tuple là tập hợp có thứ tự và bất biến — sau khi tạo xong không thể thay đổi nội dung, phù hợp để lưu dữ liệu không được sửa. Cú pháp dùng ngoặc tròn, ví dụ `my_tuple = (1, 2, 3, 4, 5)`. Truy cập phần tử theo chỉ số bắt đầu từ 0, ví dụ `my_tuple[1]` cho ra 2. Tuple không có `append`/`remove`; muốn "thêm" thì nối hai tuple thành tuple mới, ví dụ `new_tuple = my_tuple + (6, 7)`; muốn sửa đổi thì phải tạo một tuple mới.

## Bài 9 — Lists (video, 5:48)

List là tập hợp có thứ tự, khả biến, có thể chứa nhiều kiểu dữ liệu trong cùng một list, ví dụ `my_list = [1, 2, 3, 4, 5, "red", "blue", "green"]`. Chỉ số bắt đầu từ 0, ví dụ `my_list[1]` là 2 và `my_list[5]` là `"red"`. Thêm phần tử cuối bằng `append()`, xóa lần xuất hiện đầu tiên bằng `remove()`; cắt lát `my_list[1:4]` lấy các chỉ số 1, 2, 3 mà không lấy chỉ số 4. Python không có hàm replace cho list — muốn thay giá trị thì gán trực tiếp theo chỉ số, ví dụ `my_list[5] = "white"`.

## Bài 10 — Dictionaries (video, 4:31)

Dictionary là tập hợp các cặp khóa–giá trị; khóa là duy nhất và ánh xạ tới một giá trị cụ thể, có thể thay đổi được. Cú pháp dùng ngoặc nhọn và dấu hai chấm, ví dụ `my_dict = {"name": "John", "age": 30, "city": "New York"}`; giá trị có thể thuộc nhiều kiểu dữ liệu khác nhau. Truy cập giá trị qua khóa, ví dụ `my_dict["name"]`; thêm cặp mới bằng phép gán `my_dict["job"] = "engineer"`; xóa cặp bằng `del my_dict["age"]`; đổi giá trị bằng phép gán `my_dict["city"] = "Paris"`.

## Bài 11 — Sets (video, 5:00)

Set là tập hợp không có thứ tự, các phần tử là duy nhất nên không cho trùng lặp, không đánh chỉ số; set có thể thay đổi nhưng các phần tử của nó phải thuộc kiểu bất biến. Thêm phần tử bằng `add(6)`, xóa bằng `remove(3)`. Ba phép toán tập hợp cơ bản: hợp `set1 | set2` lấy mọi phần tử duy nhất của cả hai tập; giao `set1 & set2` chỉ lấy phần tử chung; hiệu `set1 - set2` chỉ lấy phần tử có ở tập đầu mà không có ở tập sau (ví dụ `{1, 2, 3} - {3, 4, 5} = {1, 2}`).

## Bài 12 — Trắc nghiệm 2: Data Structures (quiz, 5 câu, đúng 5/5)

Quiz củng cố bốn cấu trúc dữ liệu vừa học. (1) Điểm khác biệt chính giữa list và tuple: "Tuples are immutable, lists are mutable". (2) Cấu trúc dữ liệu không cho phép trùng lặp là Sets. (3) Với `my_list = [1, 2, 3, 4]`, muốn lấy giá trị 3 thì dùng `my_list[2]`. (4) Với `my_dict = {"a": 1, "b": 2}`, lệnh `my_dict["c"] = 3` sẽ thêm khóa mới `"c"` với giá trị 3. (5) Muốn xóa hết phần tử của một set thì dùng `clear()`.

## Bài 13 — Arithmetic and Conditional Operators (video, 10:07)

Toán tử là ký hiệu hoặc từ khóa thực hiện phép toán trên biến và giá trị; các nhóm: số học, so sánh, logic, gán, thành viên (membership), định danh (identity). Thực hành trong file mới `operators.py` trong thư mục `Src`. Số học với `x = 10`, `y = 3`: `x + y = 13`; `x - y = 7`; `x * y = 30`; `x / y = 3.33...`; `x % y = 1` (phần dư); `x ** y = 1000` (lũy thừa); `x // y = 3` (chia lấy phần nguyên, bỏ phần thập phân). So sánh trả về `True`/`False` (`>`, `<`, `==`, `!=`, `>=`, `<=`): `x > y` → True; `x < y` → False; `x == y` → False; `x != y` → True; `x >= y` → True; `x <= y` → False. Logic với `A = True`, `B = False`: `A and B` → False; `A or B` → True; `not A` → False. Gán rút gọn: `x = 5`; `x += 2` (tức `x = x + 2`); `x -= 3`; `x *= 5`; `x /= 2`. Membership: `nums = [1, 2, 3]`; `2 in nums` → True; `8 not in nums` → True. Identity: `x = [1, 2, 3]`; `y = x`; `x is y` → True (cùng một đối tượng); `x is not y` → False.

## Bài 14 — String Operators (video, 10:25)

Nối chuỗi bằng `+`: `first_name = "John"`, `last_name = "Doe"`, `full_name = first_name + " " + last_name` → `"John Doe"` (toán tử `+` không tự thêm khoảng trắng). Lặp chuỗi bằng `*`: `word = "Hello "`, `repeat_count = 3`, `repeated_word = word * repeat_count` → `"Hello Hello Hello "`. So sánh chuỗi dùng `==`, `!=`, `>`, `<`, `>=`, `<=`; Python so sánh từng ký tự theo giá trị Unicode (`'a'` = 97, `'b'` = 98, `'c'` = 99; `'A'` = 65, `'B'` = 66, `'C'` = 67) và chỉ so sánh ký tự tiếp theo khi chưa phân định được — ký tự đầu `'a'` (97) < `'b'` (98) nên `apple < banana` → True; `apple > banana` → False; `apple == banana` → False; `apple != banana` → True; `apple >= banana` → False; `apple <= banana` → True. Membership trong chuỗi: `sentence = "The quick brown fox jumps over the lazy dog"`; `"quick" in sentence` → True; `"Quick" in sentence` → False (phân biệt hoa/thường); dùng `not in` để kiểm tra chuỗi không có trong câu. Cắt chuỗi (slicing/indexing): `text = "Hello, World!"`; `text[0:5]` → `"Hello"` (chỉ mục bắt đầu từ 0: h=0, e=1, l=2, l=3, o=4, dấu phẩy=5, khoảng trắng=6…). Cuối bài: phần tiếp theo sẽ học Control Flow Statements.

## Bài 15 — Trắc nghiệm 3: Operators and Expressions (quiz, 5 câu, đúng 5/5)

Quiz củng cố toán tử vừa học. (1) `result = 7 // 2` → 3 (chia lấy phần nguyên). (2) Toán tử lấy phần dư là `%`. (3) `a = 5`, `b = 8`, `print(a < b and b > 10)` → False (vì `8 > 10` sai, `and` cần cả hai vế đúng). (4) Muốn in ra `'HelloHelloHello'`: cả `'Hello' * 3` và `'Hello' + 'Hello' + 'Hello'` đều đúng → đáp án "Both a and b". (5) `print("Good" + "Morning")` → `"GoodMorning"` (nối chuỗi không thêm khoảng trắng).

## Bài 16 — Conditional Statements (if, elif, else) (video, 5:00)

Câu lệnh rẽ nhánh cho phép chương trình ra quyết định theo điều kiện đúng/sai; cú pháp `if điều_kiện:` rồi khối lệnh thụt đầu dòng. Ví dụ `x = 5`, `if x > 0:` in `"x is positive"`; với `x = -5` điều kiện sai nên khối lệnh bị bỏ qua. Thêm `else` để xử lý trường hợp còn lại: `if x > 0:` in `"x is positive"` còn `else:` in `"x is negative"` — nhưng `x = 0` sẽ bị in nhầm thành `"negative"`. Sửa bằng `elif`: `if x > 0:` in `"x is positive"`, `elif x == 0:` in `"x is zero"`, `else:` in `"x is negative"` — Python kiểm tra lần lượt, gặp điều kiện đúng đầu tiên thì chạy khối đó rồi thoát khỏi toàn bộ chuỗi rẽ nhánh.

## Bài 17 — Logical Operators (and, or, not) (video, 4:00)

`and` chỉ đúng khi cả hai điều kiện đều đúng: `age = 20`, `citizenship = True`, `if age >= 18 and citizenship:` in `"eligible to work"`; đổi `age = 10` hoặc `citizenship = False` thì cả câu lệnh bị bỏ qua. `or` đúng khi ít nhất một điều kiện đúng: `if age >= 18 or has_permission:` in `"you can go to the concert"` — tuổi dưới 18 nhưng có giấy phép vẫn được đi. `not` đảo ngược giá trị logic: `is_sunny = False`, `if not is_sunny:` in `"it is cloudy"`.

## Bài 18 — Loops (for, while) (video, 4:00)

Vòng lặp `for` dùng khi biết trước số lần lặp hoặc khi duyệt một dãy (list, chuỗi, `range`): `for i in range(5): print(i)` in ra 0, 1, 2, 3, 4. Vòng lặp `while` chạy chừng nào điều kiện còn đúng, dùng khi chưa biết trước số lần lặp: `count = 0`; `while count < 5: print(count); count += 1` in ra 0–4 rồi dừng khi `count = 5`; điều kiện được kiểm tra lại trước mỗi lần lặp, nên phải cập nhật biến đếm trong thân vòng lặp kẻo lặp vô hạn.

## Bài 19 — Break, Continue and Pass (video, 8:00)

`break` thoát khỏi vòng lặp ngay cả khi điều kiện lặp chưa thỏa: `movies = ["Inception", "The Matrix", "Interstellar", "Titanic"]`, in `"Now watching …"` từng phim, gặp `"Interstellar"` thì in `"Found my favourite movie. Stopping the marathon."` rồi `break`, không xem `"Titanic"`. `continue` bỏ qua phần còn lại của lần lặp hiện tại và nhảy sang lần lặp kế tiếp: `dishes = ["pasta", "spicy curry", "salad", "spicy noodles"]`, món chứa `"spicy"` thì in `"Skipping …"` rồi `continue`, chỉ in `"Eating pasta"` và `"Eating salad"`. `pass` không làm gì, giữ chỗ cho code viết sau: `tasks = ["clean the room", "skip"]`, gặp `"skip"` thì `pass` (không in gì), còn lại in `"Doing task …"`. Cuối bài tóm tắt toàn Phần 6: rẽ nhánh để ra quyết định, toán tử logic để kết hợp điều kiện, vòng lặp để lặp lại công việc, `break`/`continue`/`pass` để điều khiển luồng bên trong vòng lặp.

## Áp dụng

- Kiến thức nền Python (input/ép kiểu, biến, kiểu động) dùng ngay cho các script tự động hóa của Hoai (xử lý file, gọi API, pipeline video) và cho lộ trình freeCodeCamp Python v9 đang học song song.
- Bốn cấu trúc dữ liệu (tuple bất biến, list khả biến, dictionary khóa–giá trị, set loại trùng lặp) là nền tảng để viết script xử lý dữ liệu: dùng list/dict để gom dữ liệu video và khóa học, set để loại trùng, tuple cho các hằng số không đổi.
- Toán tử số học/so sánh/logic và toán tử chuỗi (`+` nối, `*` lặp, `in`/`not in` kiểm tra, cắt lát) dùng ngay để viết biểu thức điều kiện và xử lý chuỗi trong script tự động hóa (so sánh số liệu, nối tên file, kiểm tra từ khóa trong tiêu đề video).
- Rẽ nhánh `if/elif/else`, toán tử logic `and`/`or`/`not` và vòng lặp `for`/`while` với `break`/`continue`/`pass` là khung xương của mọi script tự động hóa: duyệt danh sách video/khóa học, lọc theo điều kiện (giá 0đ, đúng chủ đề), dừng sớm khi đủ số lượng, bỏ qua mục không hợp lệ.

## Phần 7: Functions in Python — Bài 17. Defining Functions and Return Values (23/11/2026, video 7:00)

- Hàm là khối code tái sử dụng cho một nhiệm vụ cụ thể: chương trình thành mô-đun, dễ đọc, dễ bảo trì.
- Định nghĩa bằng từ khóa `def`: `def say_hello():` in "hello world"; gọi hàm bằng tên + dấu ngoặc `say_hello()`.
- Tham số/đối số: `greet(name)` chào Alice, Bob, Charlie tùy đối số truyền vào.
- Hàm nhiều tham số: `add(a, b)` in tổng; `add(3, 5)` → "sum: 8".
- Tham số mặc định: `greet(name="guest")` — `greet("Alice")` → hello Alice; `greet()` → hello guest.
- Trả về giá trị bằng `return`: `square(num)` trả về bình phương; `square(4)` = 16, lưu vào biến `result` rồi in "Square of 4 is 16".
- Áp dụng: gói các đoạn code lặp lại trong script tự động hóa thành hàm tái sử dụng (hàm kiểm tra giá 0đ, hàm đăng bài Telegram, hàm duyệt danh sách khóa học).

## Phần 8: Exception Handling — Bài 18. Exceptions and Exception Handling (23/11/2026, video 9:00)

- Exception là lỗi xảy ra khi chương trình đang chạy, làm gián đoạn luồng bình thường; nếu không xử lý, Python dừng ngay và các lệnh sau không chạy.
- Các loại thường gặp: `ZeroDivisionError` (chia cho 0), `TypeError` (cộng chuỗi với số nguyên), `IndexError` (truy cập phần tử thứ 10 của list chỉ có 5 phần tử), `FileNotFoundError` (mở file không tồn tại), `ValueError` (nhập chuỗi khi cần số nguyên).
- Cú pháp: `try:` chứa đoạn code có thể lỗi; `except <LoạiLỗi>:` xử lý khi lỗi đó xảy ra. Ví dụ: `num = 10; try: result = num / 0; except ZeroDivisionError: print("Cannot divide by zero.")` — chương trình in thông báo thay vì crash.
- Khối `else`: chỉ chạy khi khối `try` không có lỗi. Ví dụ nhập số: `try: num = int(input(...)); except ValueError: print("Invalid input. Please enter a number."); else: print("Great. No errors occurred.")` — nhập 10 thì in 10 rồi in câu chúc mừng.
- Khối `finally`: luôn chạy dù có lỗi hay không. Ví dụ `10/0` thì in "Cannot divide by zero." rồi vẫn in "This will always execute no matter what."; `10/2` thì in kết quả 5 rồi vẫn in câu đó.
- Phân biệt: `else` chỉ chạy khi `try` thành công, `finally` luôn chạy. Kết luận: `try/except/else/finally` giúp chương trình robust, xử lý lỗi một cách nhẹ nhàng.

## Phần 9: Object-Oriented Programming (OOP) in Python — Bài 19. Classes-Objects and Attributes-Methods (23/11/2026, video 10:00)

- OOP là mô hình lập trình dựa trên đối tượng và lớp, giúp tổ chức code, tái sử dụng và cấu trúc chương trình phức tạp.
- Class là bản thiết kế (blueprint), object là thể hiện thực tế: class `Car` định nghĩa `wheels, engine, color`; object BMW (4 bánh, hybrid, xanh) và Ferrari (4 bánh, petrol, đỏ) cùng kế thừa thuộc tính nhưng khác giá trị, và có thể có thêm thuộc tính riêng (BMW: `seats = 2`; Ferrari: `gears = 9, speed = 350`).
- Cú pháp: `class Car: def __init__(self, wheels, engine, color): self.wheels = wheels; self.engine = engine; self.color = color; def display_info(self): print("Car wheels:", self.wheels)` — `__init__` là constructor khởi tạo thuộc tính; `self` đảm bảo mỗi object có bản sao thuộc tính riêng.
- Tạo object: `bmw = Car(4, "hybrid", "blue"); ferrari = Car(4, "petrol", "red")`; gọi `bmw.display_info()`, `ferrari.display_info()`. Thêm thuộc tính ngoài class: `bmw.seats = 2; ferrari.gears = 9; ferrari.speed = 350`.
- Thuộc tính instance (`wheels, engine, color` — khác nhau theo từng object) khác thuộc tính class (định nghĩa ngoài `__init__`, ví dụ `location = "Europe"` — cả BMW và Ferrari đều có `location` là Europe mà không cần khai báo khi tạo object).

## Bài 20. Inheritance (23/11/2026, video 6:00)

- Kế thừa: lớp con (child) tự động có mọi thuộc tính/phương thức của lớp cha (parent), có thể ghi đè hoặc mở rộng. Ví dụ: lớp cha `Vehicle` (`brand, speed`) — `Car` và `Bike` kế thừa `brand, speed` và thêm đặc điểm riêng, thay vì viết lại.
- Cú pháp: `class ParentClass: ...` / `class ChildClass(ParentClass): ...`. Code: `class Vehicle: def __init__(self, brand, speed): self.brand = brand; self.speed = speed; def display_vehicle_info(self): print("Brand:", self.brand); print("Speed:", self.speed)`. `class Car(Vehicle): def __init__(self, brand, speed, fuel_type): super().__init__(brand, speed); self.fuel_type = fuel_type; def display_car_info(self): self.display_vehicle_info(); print("Fuel type:", self.fuel_type)`.
- `super()` dùng trong lớp con để gọi constructor của lớp cha, tránh trùng lặp code. Ví dụ chạy: `my_car = Car("Toyota", 200, "electric"); my_car.display_car_info()` → Brand: Toyota, Speed: 200, Fuel type: electric.
- Biến thể: một lớp con có thể kế thừa nhiều lớp cha (đa kế thừa); lớp A kế thừa B, B kế thừa C tạo thành kế thừa phân cấp (hierarchical).

## Bài 21. Polymorphism (23/11/2026, video 3:00)

- Đa hình: cùng tên phương thức nhưng hành vi khác nhau; các lớp khác nhau dùng chung tên phương thức nhưng mỗi lớp có cách triển khai riêng, dễ mở rộng.
- Dùng lại ví dụ bài 20, đổi tên cả hai phương thức display thành `show_info`. Trong `show_info` của `Car` phải dùng `super().show_info()` (không dùng `self.show_info()` vì sẽ gọi đệ quy chính nó). Lớp `Vehicle` có `show_info` chung chung; lớp `Car` ghi đè (override) `show_info` để chi tiết hơn.
- Ví dụ: `vehicle = Vehicle("Generic vehicle", 80); car = Car("Toyota", 200, "electric"); vehicle.show_info()` → Brand: Generic vehicle, Speed: 80; `car.show_info()` → Brand: Toyota, Speed: 200, Fuel type: electric. Cùng tên phương thức, nhưng định nghĩa khác nhau được thực thi tùy object.

## Bài 22. Encapsulation (23/11/2026, video 5:00)

- Đóng gói: hạn chế truy cập trực tiếp vào dữ liệu, chỉ cho phép sửa đổi có kiểm soát bằng getter/setter để tránh thay đổi dữ liệu ngoài ý muốn.
- Biến private: thêm tiền tố `__` (hai dấu gạch dưới) trước tên — `self.__speed = speed`: biến `speed` trở thành private của lớp `Vehicle`, chỉ các phương thức trong `Vehicle` mới truy cập được, không truy cập trực tiếp từ bên ngoài.
- Getter: `def get_speed(self): return self.__speed`. Setter: `def set_speed(self, new_speed): self.__speed = new_speed`. Lớp `Car(Vehicle)` dùng `super().__init__(brand, speed)` và `show_info` gọi `super().show_info()` rồi in `fuel_type`.
- Ví dụ: `car = Car("Toyota", 200, "electric"); car.get_speed()` → 200; `car.set_speed(250); car.get_speed()` → 250; `car.show_info()` → Brand: Toyota, Speed: 250, Fuel type: electric. Kết luận: biến private chỉ được đọc/sửa qua getter/setter, bảo vệ dữ liệu quan trọng.

## Phần 10: Thank You — Bài 23. Feedback (23/11/2026, trang văn bản, 1:00)

- Giảng viên cảm ơn học viên và nhờ góp ý về khóa học. Đã đọc nội dung và đánh dấu hoàn thành; KHÔNG gửi phản hồi/đánh giá thay Hoai.

## HOÀN THÀNH KHÓA HỌC — 26/26 mục (100%), 23/11/2026

- Đã học hết 23 bài giảng video + 3 quiz (Phần 1–10). Bài tập nộp code BỎ QUA theo quy tắc (Bài tập 6: Practice - Exception Handling; Bài tập 7: Assignment: OOP in Python).
- Tiến độ: 0/26 (12:25) → 6/26 (13:08) → 12/26 (13:51) → 15/26 (15:00) → 19/26 (15:57) → 20/26 (16:40) → 26/26 (18:11), học xong trong ngày 23/11.

## Áp dụng (bổ sung)

- `try/except/else/finally` để script tự động hóa không crash khi gặp lỗi: mã coupon chết, trang chặn bot, file thiếu — bọc đoạn code rủi ro trong `try`, xử lý từng loại lỗi trong `except`, dọn dẹp trong `finally`.
- OOP (class, kế thừa, đa hình, đóng gói) để tổ chức lại các script quét/đăng bài thành class tái sử dụng (ví dụ class `UdemyScanner` kiểm tra giá 0đ, class `TelegramPoster` đăng bài lên kênh), thay cho các hàm rời rạc hiện tại.
