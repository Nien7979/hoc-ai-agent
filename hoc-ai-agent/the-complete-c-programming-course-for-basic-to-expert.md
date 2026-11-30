# The Complete C Programming Course for Basic to Expert — Ghi chú học

- Giảng viên: Maria EduCare | 4,1★ (587 đánh giá) | 30.894 học viên
- 25 bài, 3h04m, cập nhật 11/2025, tiếng Anh
- Link: https://www.udemy.com/course/the-complete-c-programming-course-for-basic-to-expert/?couponCode=3A7DAA6EEB0EBE28F324
- Mã coupon: 3A7DAA6EEB0EBE28F324 (đăng ký đợt quét 167, 29/11/2026, 0đ)
- Cấu trúc khóa: chỉ có DUY NHẤT 1 phần "Phần 1: Introduction" (25 bài), không chia nhiều phần.

## Tiến độ

- 29/11/2026: học xong Bài 1–10 (10/25, 40% — My Learning hiển thị "Hoàn thành 40%").
- 29/11/2026 (tối, đợt 168): học xong Bài 11–21 (21/25, 84% — My Learning hiển thị "Đã hoàn thành 21 trên tổng số 25").
- 29/11/2026 (đợt 169): học xong Bài 22–25 — HOÀN THÀNH KHÓA 25/25 (100%). Chứng chỉ UC-3b7be45e-2174-43bb-b4f6-31fe74b4e97a, cấp cho Lê Niên ngày 29/11/2026 — https://www.udemy.com/certificate/UC-3b7be45e-2174-43bb-b4f6-31fe74b4e97a/ (ude.my/UC-3b7be45e-2174-43bb-b4f6-31fe74b4e97a).
- Bài tiếp theo: không còn — khóa đã hoàn thành, đã nhận chứng chỉ.

## Bài 1 — First Coding (6:55)

Xuất dữ liệu (output) trong C là cầu nối giữa code và kết quả.

- `#include <stdio.h>` — khai báo thư viện chuẩn vào/ra.
- `int main() { ... }` — hàm chính.
- `printf("This is my first coding.");` → in ra `This is my first coding.`
- Biến + định dạng: `int num = 42;` + `printf("The answer is %d\n", num);` → `The answer is 42` (`%d` = số nguyên, `\n` = xuống dòng).
- `float pi = 3.1415;` + `printf("The value of pi is %.2f\n", pi);` → `The value of pi is 3.14` (`%.2f` = số thực lấy 2 chữ số thập phân).
- Bài gặp 1 lỗi biên dịch (thiếu dấu chấm phẩy/khai báo) rồi sửa và chạy lại thành công.

**Áp dụng:** `printf` với `%d`/`%.2f` chính là cách in giá trị gỡ lỗi qua UART/serial trong firmware vi điều khiển — ví dụ in số đếm ADC, nhiệt độ, điện áp ra cổng nối tiếp để kiểm tra; `\n` để ngắt dòng trong nhật ký serial.

## Bài 2 — Create Files (5:42)

Làm việc với file trong C.

- `FILE *fp;` — con trỏ file.
- `fp = fopen("example.txt", "w");` — mở file để ghi (`"w"` = write).
- Kiểm tra lỗi: `if (fp == NULL) { printf("Error creating file"); }`
- Ghi: `fprintf(fp, "Hello, this is a C programming file.");`
- Đóng file: `fclose(fp);` rồi in `printf("File created successfully");`
- Kết quả: tạo file `example.txt` chứa dòng chữ trên.

**Áp dụng:** bộ 3 `fopen`/`fprintf`/`fclose` là nền tảng của ghi log dữ liệu — ví dụ công cụ trên PC/Linux gateway đọc Modbus rồi ghi log cảm biến, lịch sử cảnh báo, dữ liệu đo điện ra file CSV; hoặc ghi log lên thẻ SD của bộ ghi dữ liệu (data logger). Lưu ý: vi điều khiển bare-metal không có hệ file, nhưng với gateway Linux/PC thì áp dụng trực tiếp.

## Bài 3 — Arrays (8:21)

Mảng là tập hợp các phần tử cùng kiểu dữ liệu, truy cập theo chỉ số `arr[chỉ_số]`.

- `int arr[10];` rồi vòng lặp `for (i = 0; i < 10; i++) arr[i] = i + 1;` và in ra bằng `for (j = 0; j < 10; j++) printf("Element %d: %d\n", j, arr[j]);` → `Element 0: 1` ... `Element 9: 10`.
- Ví dụ thực tế: nhiệt độ 7 ngày `int weeklyTemperatures[7] = {25, 28, 30, 26, 27, 29, 31};` rồi in `Day 1: Temperature 25` ... `Day 7: Temperature 31`.

**Áp dụng:** mảng dùng làm bộ đệm mẫu ADC, bộ đệm vòng (ring buffer) cho UART, bảng tra cứu (lookup table, ví dụ bảng sin cho điều khiển PWM/biến tần), lưu lịch sử nhiệt độ 7 ngày, bảng hiệu chuẩn cảm biến — rất sát với lập trình vi điều khiển.

## Bài 4 — Compiler Warnings (5:54)

Cảnh báo biên dịch (warning) khác lỗi (error): warning không ngăn biên dịch nhưng báo hiệu nguy cơ.

- Ví dụ: `int x;` rồi `printf("The value of x is %d\n", x);` mà chưa gán giá trị cho x → cảnh báo `x is used uninitialized in this function`.
- Cách sửa: khởi tạo trước khi dùng `int x = 0;` → biên dịch không còn cảnh báo, chạy ra `The value of x is 0`.

**Áp dụng:** biến chưa khởi tạo trong firmware gây hành vi không xác định (trạng thái rơ-le ngẫu nhiên, số đọc sai) — nên biên dịch với `-Wall` và xử lý nghiêm túc mọi cảnh báo, đặc biệt quan trọng với code điều khiển.

## Bài 5 — Compiler Error (8:56)

3 loại lỗi biên dịch: lỗi cú pháp (syntax), lỗi ngữ nghĩa (semantic), lỗi liên kết (linker).

- Ví dụ 1: thiếu dấu `;` sau `printf` → lỗi `expected ';' before 'return'` — sửa bằng cách thêm dấu `;`.
- Ví dụ 2: viết `Int` (chữ I hoa) thay vì `int` → lỗi `unknown type name 'Int'; did you mean 'int'?` — sửa thành `int` thường.
- Ví dụ 3: dùng biến chưa khai báo `a = 10;` → lỗi biến chưa được khai báo — sửa thành `int a = 10;` rồi chạy ra `The value is 10`.

**Áp dụng:** đọc thông báo lỗi của trình biên dịch là kỹ năng gỡ lỗi hằng ngày với các toolchain nhúng (Keil, IAR, STM32CubeIDE, avr-gcc) — các thông báo này giống hệt nhau.

## Bài 6 — Logic Errors (6:25)

Lỗi logic biên dịch được và chạy được nhưng cho kết quả sai — khác lỗi cú pháp (trình biên dịch bắt được) và lỗi runtime (chương trình dừng khi chạy).

- Ví dụ: `int num1 = 5; int num2 = 7; int sum; sum = num1 - num2; printf("The result is %d\n", sum);` → ra `-2` thay vì `12` như mong đợi.
- Cách gỡ lỗi: so sánh kết quả mong đợi với kết quả thực tế, tìm nguyên nhân gốc (ở đây là trừ thay vì cộng), sửa `sum = num1 + num2;` → chạy ra `12`.

**Áp dụng:** đây là loại lỗi nguy hiểm nhất trong code điều khiển — ví dụ sai dấu trong công thức PID, đảo logic rơ-le, sai hệ số chuyển đổi giá trị cảm biến (mV → °C): chương trình vẫn chạy nhưng máy móc hành xử sai; phương pháp "so sánh kết quả mong đợi với thực tế" là cách kiểm chứng thuật toán điều khiển.

## Bài 7 — Runtime Error (8:46)

Lỗi runtime xảy ra khi chương trình đang chạy.

- Ví dụ: `int dividend = 10; int divisor = 0; int result = dividend / divisor;` → chia cho 0, chương trình bị kết thúc (status -1073741676, lỗi số thực), không in được gì.
- Cách sửa: kiểm tra trước khi chia — `if (divisor != 0) { ... } else { printf("Error: Cannot divide by zero.\n"); }` → chạy ra `Error: Cannot divide by zero.`

**Áp dụng:** kiểm tra mẫu số trước phép chia là bắt buộc trong code vi điều khiển/PLC — ví dụ tính trung bình N mẫu (N có thể bằng 0), chia cho hệ số hiệu chuẩn có thể bằng 0, tính RPM = số xung / thời gian (thời gian = 0); crash/reboot trên vi điều khiển đồng nghĩa mất điều khiển, nên kiểm tra phòng thủ này rất quan trọng.

## Bài 8 — Comments (6:46)

Comment (ghi chú) trong code có 2 loại: một dòng `//` và nhiều dòng `/* ... */`.

- Ví dụ một dòng: `// Basic arithmetic operations`, `// Output the result`, `// End of the program` quanh đoạn `int result; result = 10 + 5; printf("The result is %d\n", result);` → ra `The result is 15`.
- Ví dụ nhiều dòng: khối `/* ... */` ở đầu chương trình trước `printf("Hello C programming language.\n");` → ra `Hello C programming language.`

**Áp dụng:** comment trong firmware là bắt buộc — ghi chú ý nghĩa từng thanh ghi/bit, ràng buộc thời gian, sơ đồ đấu nối, bản đồ địa chỉ Modbus; nhờ đó mới bảo trì được code điều khiển điện sau nhiều tháng.

## Bài 9 — Variables (5:38)

Biến là khối xây dựng cơ bản, nơi lưu dữ liệu.

- `int age = 25;` (số nguyên), `float height = 5.7;` (số thực), `char grade = 'E';` (ký tự, trong dấu nháy đơn).
- In ra: `printf("Age is %d\n", age);` → `Age is 25`; `printf("Height is %.1f\n", height);` → `Height is 5.7`; `printf("Grade is %c\n", grade);` → `Grade is E`.
- Nên đặt tên biến có ý nghĩa.

**Áp dụng:** biến ánh xạ trực tiếp sang đại lượng vật lý — `int` cho số đếm ADC/bộ đếm, `float` cho điện áp/nhiệt độ/dòng điện, `char` cho mã trạng thái (`'R'` đang chạy, `'F'` lỗi); chọn đúng kiểu giúp tiết kiệm RAM trên vi điều khiển nhỏ.

## Bài 10 — Data Types (9:21)

Kiểu dữ liệu định nghĩa loại dữ liệu mà biến chứa.

- `int intValue = 42; float floatValue = 3.14; char charValue = 'B';`
- In bằng `printf("Integer: %d\n", intValue);` → `42`; `printf("Float: %.2f\n", floatValue);` → `3.14`; `printf("Character: %c\n", charValue);` → `B`.
- Toán tử `sizeof` cho biết kích thước kiểu dữ liệu theo byte: `sizeof(int)` → 4 byte; `sizeof(float)` → 4 byte; `sizeof(char)` → 1 byte (bài có nhắc một cảnh báo về định dạng khi in `sizeof`).

**Áp dụng:** trên vi điều khiển 8/32-bit, kích thước kiểu rất quan trọng — ví dụ `int` trên AVR chỉ 2 byte (không phải 4), bộ đếm 16-bit tràn ở 65535, cần chọn `uint8_t`/`uint16_t`/`uint32_t` cho thanh ghi Modbus, số đếm timer, giá trị ADC; `sizeof` giúp viết code dùng chung được giữa các dòng vi điều khiển khác nhau.

## Bài 11 — Constants (7:49)

Hằng số là giá trị không đổi trong suốt chương trình, khai báo bằng từ khóa `const`, đặt tên viết hoa cho dễ nhận biết.

- `const int PI = 3.1416; const char GREETING = 'H';` rồi in bằng `printf` với `%d` cho số nguyên và `%c` cho ký tự.
- Ví dụ 2: `const int length = 5, width = 3;` diện tích = `length * width` = 15.
- Lợi ích: code dễ đọc, dễ bảo trì — muốn đổi giá trị chỉ sửa một chỗ duy nhất.
- Lưu ý: PI được khai báo `const int` nhưng gán 3.1416, nên khi in bằng `%d` chỉ hiện phần nguyên là 3; đúng ra nên dùng `const float PI = 3.1416f` và in bằng `%f`.

**Áp dụng:** đặt hằng số cho các giá trị cố định trong công cụ/app — ví dụ `const float DIEN_AP_DINH_MUC = 220.0; const int SO_KENH_PLC = 16; const int GIOI_HAN_DONG = 10;` mã hoa hồng Shopee, tỷ lệ chiết khấu, ngưỡng cảnh báo nhiệt độ/áp suất. Sau này đổi thông số chỉ sửa một dòng, tránh sót chỗ.

## Bài 12 — Booleans (7:29)

Kiểu `bool` lưu giá trị đúng/sai (true/false), cần khai báo `#include <stdbool.h>`.

- `bool isTrue = true; bool isFalse = false;` in bằng `%d` cho ra 1 và 0.
- So sánh cũng cho ra bool: `int x = 5, y = 10; bool isGreater = x > y; bool isEqual = x == y;` cả hai đều 0. Đổi x = 10, y = 10 thì isGreater = 0, isEqual = 1.
- Boolean là nền tảng của rẽ nhánh và điều khiển luồng chương trình.

**Áp dụng:** cờ trạng thái trong app/công cụ — ví dụ `bool daKetNoiPLC, bool loiCamBien, bool daDangVideo, bool donShopeeDaXacNhan`. Kiểm tra điều kiện như `(dienAp > 240)` hay `(nhietDo >= 80)` để bật cảnh báo, dừng máy, hoặc đánh dấu đơn affiliate đã đối soát.

## Bài 13 — Break or Continue (7:55)

`break` thoát hẳn khỏi vòng lặp ngay lập tức; `continue` bỏ qua phần còn lại của lần lặp hiện tại và nhảy sang lần lặp tiếp theo.

- Ví dụ break: `for (int i = 0; i < 10; i++) { if (i == 4) break; printf("%d", i); }` — chỉ in 0, 1, 2, 3 rồi dừng.
- Ví dụ continue: cùng vòng lặp nhưng `if (i == 5) continue;` — in 0–9 trừ số 5.
- Ví dụ thực tế: `int count = 1; while (count <= 10) { if (count == 5) { printf("Breaking out at 5"); break; } printf("%d", count); count++; }` — in 1, 2, 3, 4 rồi dừng ở 5.

**Áp dụng:** duyệt danh sách đơn Shopee/video thì `break` khi gặp đơn lỗi nghiêm trọng cần dừng xử lý; `continue` để bỏ qua video chưa render xong, dòng dữ liệu trống, hoặc cảm biến đọc lỗi, rồi xử lý tiếp các mục còn lại thay vì dừng cả pipeline.

## Bài 14 — For Loops (5:37)

Vòng lặp `for` gom khởi tạo, điều kiện và cập nhật vào một dòng: `for (khởi tạo; điều kiện; cập nhật)`.

- Ví dụ 1: `for (int i = 0; i < 10; i++) printf("%d\n", i);` — in 0 đến 9.
- Ví dụ 2: `for (count = 1; count <= 5; count++) printf("Iteration %d\n", count);` — in "Iteration 1" đến "Iteration 5".
- Luồng chạy: khởi tạo chạy một lần, kiểm tra điều kiện trước mỗi lần lặp, cập nhật sau mỗi lần lặp.

**Áp dụng:** lặp đúng số lần biết trước — quét 16 kênh I/O của PLC, duyệt 30 video trong pipeline để đổi tên/xuất file hàng loạt, tính tổng doanh thu của N đơn affiliate trong ngày, in bảng trạng thái từng thiết bị.

## Bài 15 — While Loop (8:15)

`while` kiểm tra điều kiện trước mỗi lần lặp, dùng khi chưa biết trước số lần lặp.

- Ví dụ: `int i = 0; while (i < 5) { printf("%d\n", i); i++; }` — in 0 đến 4 (bài giảng đọc nhầm kết quả thành 0–9, thực tế theo code là 0–4).
- Do-while chạy thân lặp ít nhất một lần rồi mới kiểm tra điều kiện.
- Ví dụ thực tế: `int count = 1; while (count <= 5) { printf("Iteration %d\n", count); count++; }` — in "Iteration 1" đến "Iteration 5".
- Nhắc lại: dùng break/continue để thoát hoặc bỏ qua lần lặp khi cần; phải có câu lệnh cập nhật biến đếm kẻo lặp vô hạn.

**Áp dụng:** vòng lặp chờ/kiểm tra liên tục — `while (chuaKetNoi)` thử kết nối lại PLC; `while (conVideoTrongHangDoi)` lấy video tiếp theo để render; đọc cảm biến đến khi đạt giá trị mục tiêu rồi mới dừng; kiểm tra đơn Shopee mới cho đến khi hết danh sách.

## Bài 16 — If Else (8:21)

if-else là rẽ nhánh theo điều kiện đúng/sai, giống đèn giao thông.

- Ví dụ chẵn/lẻ: nhập số bằng `scanf("%d", &number); if (number % 2 == 0) printf("%d is even number", number); else printf("%d is odd number", number);` — nhập 8 ra "even", nhập 3 ra "odd".
- Ví dụ dương/âm: `if (number > 0)` in "positive", else in "negative"; nhập 6, 1, 7 ra positive.
- Lưu ý: code này xếp số 0 vào nhánh else nên in ra "negative", trong khi 0 không âm cũng không dương — muốn đúng phải thêm nhánh `else if (number == 0)`.

**Áp dụng:** logic quyết định trong app/công cụ — nếu điện áp > 240V thì cảnh báo, nếu không thì chạy bình thường; phân loại đơn Shopee (đã giao/chờ giao/hủy) để tính hoa hồng; kiểm tra video đã đủ độ dài/định dạng chưa trước khi đăng.

## Bài 17 — Switch (6:19)

`switch` chọn một nhánh theo giá trị của một biểu thức, gọn hơn nhiều if-else nối nhau.

- Ví dụ: `int day = 3; switch (day) { case 1: printf("Monday\n"); break; case 2: printf("Tuesday\n"); break; case 3: printf("Wednesday\n"); break; default: printf("Invalid"); }` — in ra "Wednesday".
- Mỗi case phải có `break`, nếu quên sẽ "rơi xuyên" (fall-through) chạy luôn case dưới — lỗi rất hay gặp. `default` chạy khi không case nào khớp.
- Bài nhắc thêm switch lồng nhau và switch với enum.

**Áp dụng:** xử lý theo mã/trạng thái rời rạc — `switch (maLoiPLC)` để hiện thông báo lỗi tương ứng; `switch (trangThaiDon)` với các case: cho-xac-nhan, dang-giao, da-giao, da-huy; `switch (loaiVideo)` để chọn preset render (ngắn/dài, dọc/ngang) trong pipeline video.

## Bài 18 — Memory Address (6:16)

Mỗi biến được lưu tại một địa chỉ bộ nhớ. Toán tử `&` lấy địa chỉ của biến; con trỏ là biến lưu địa chỉ; `%p` dùng để in địa chỉ (dạng thập lục phân).

- Ví dụ 1: `int age; int *pAge = &age;` in `%p` ra địa chỉ của age; đổi age từ 40 thành 45 thì địa chỉ không đổi — giá trị đổi, chỗ lưu không đổi.
- Ví dụ 2: `int number = 42; printf("Value: %d\n", number); printf("Address: %p\n", &number);` — in giá trị 42 và địa chỉ dạng hex.
- Bài hé lộ phần sau: cấp phát động bằng malloc/free.

**Áp dụng:** hiểu vì sao PLC/app truy cập trực tiếp vùng nhớ, thanh ghi, buffer cảm biến; in địa chỉ để debug khi giá trị bị ghi đè; nền tảng để làm việc với mảng, chuỗi và cấp phát bộ nhớ động cho danh sách đơn hàng/video có số lượng thay đổi.

## Bài 19 — Pointer (6:57)

Con trỏ là biến mà giá trị của nó là địa chỉ của một biến khác. Khai báo `int *p;` gán `p = &var;` lấy giá trị tại địa chỉ đó bằng toán tử `*` (dereference).

- Ví dụ: `printf("Address of var variable: %x\n", &var); printf("Address stored in p variable: %x\n", p); printf("Value of *p variable: %d\n", *p);` — hai địa chỉ in ra giống nhau, `*p` cho ra giá trị của var (20).
- Con trỏ NULL: `int *ptr = NULL;` in ra 0 — nên gán NULL khi con trỏ chưa trỏ tới địa chỉ cụ thể, để tránh trỏ lung tung.

**Áp dụng:** truyền địa chỉ để hàm sửa trực tiếp giá trị gốc (ví dụ hàm cập nhật nhiệt độ, số đếm sản phẩm); duyệt mảng dữ liệu cảm biến bằng con trỏ cho nhanh; kiểm tra con trỏ khác NULL trước khi dùng để tránh crash app/công cụ đang chạy với PLC.

## Bài 20 — Strings (9:51)

Trong C không có kiểu string riêng — chuỗi là mảng ký tự kết thúc bằng ký tự null `'\0'`.

- Ví dụ: `char greeting[6] = {'h','e','l','l','o','\0'}; printf("Greeting message: %s\n", greeting);` — in ra "Hello". Viết dạng `"Hello"` thì trình biên dịch tự thêm `'\0'`.
- Các hàm trong `<string.h>`: `strlen` đo độ dài, `strcpy` sao chép chuỗi, `strcat` nối chuỗi.
- Ví dụ 2: `char str1[12] = "Hello"; strcpy(str3, str1); strcat(str1, str2);` rồi `strlen(str1)` — trong ví dụ chạy, sau khi nối độ dài in ra là 10 ("Hello" nối "World" thành "HelloWorld").
- Lưu ý: mảng đích phải đủ chỗ chứa chuỗi nối thêm, kẻo tràn bộ nhớ.

**Áp dụng:** xử lý tên file video, tiêu đề, mô tả, mã đơn Shopee, tên thiết bị PLC; nối chuỗi để tạo đường dẫn file (thư mục + tên video), ghép log "thiết bị + trạng thái + thời gian"; dùng strlen/strcpy khi chuẩn hóa dữ liệu nhập vào app, và kiểm tra độ dài trước khi sao chép để tránh tràn buffer.

## Bài 21 — Function (6:35)

Hàm là khối code thực hiện một việc, để tái sử dụng và tránh lặp lại code. Khai báo hàm gồm kiểu trả về, tên hàm và tham số; gọi hàm từ `main()`.

- Ví dụ 1: hàm `void greetUser(char name[])` in lời chào; trong main gọi `greetUser("Bob")`.
- Ví dụ 2: hàm `int addNumbers(int a, int b)` trả về `a + b`; trong main gọi hàm, lưu vào biến result rồi in "The sum is ..." bằng `%d`.
- Hàm giúp code gọn, dễ đọc, dễ sửa — một chỗ sửa, mọi nơi dùng đều hưởng.

**Áp dụng:** tách công việc thành hàm riêng — `tinhHoaHong(doanhThu, tyLe)`, `kiemTraDienAp(giaTri)`, `doiTenVideo(tenCu, tenMoi)`, `guiCanhBaoPLC(maLoi)`; app PLC gọi cùng một hàm đọc cảm biến cho nhiều kênh; pipeline video gọi hàm xử lý từng file thay vì copy-paste code cho mỗi video.

## Bài 22 — Function Declarations (8:01)

Khai báo hàm (function prototype) cho trình biên dịch biết tên hàm, kiểu trả về và kiểu tham số trước khi hàm được định nghĩa sau `main()`.

- Mẫu code: `int addNumbers(int a, int b);` khai báo trước main, gọi trong main, định nghĩa sau main với `return a + b;` (cùng ví dụ `void greetUser(char name[])`). Chạy thử in ra "The sum is...".
- Điểm cần nhớ: khai báo giúp code dễ đọc, dễ bảo trì và trình biên dịch kiểm tra được lời gọi hàm.

**Áp dụng:** khai báo hàm trước giống như khai báo biến/tag trước khi dùng trong chương trình PLC — viết một lần, gọi nhiều lần với tham số khác nhau, ví dụ hàm tính tổng tiền đơn Shopee theo số lượng × đơn giá, hàm kiểm tra ngưỡng dòng điện/nhiệt độ trong tủ điện.

## Bài 23 — Function Parameters (7:00)

Tham số (parameter) là biến khai báo trong định nghĩa hàm, đóng vai trò "chỗ giữ" cho giá trị truyền vào khi gọi hàm; đối số (argument) là giá trị thật truyền vào.

- Mẫu code: `void greetUser(char name[])` gọi `greetUser("Alice")` in "Hello Alice — Welcome to function parameter"; `int sum(int a, int b)` gọi `sum(6, 9)` cho kết quả 15.
- Điểm cần nhớ: tham số có thể khác kiểu dữ liệu; truyền đúng thứ tự và đúng kiểu.

**Áp dụng:** hàm trong C giống như các khối chức năng (function block) trong PLC — cùng một hàm đọc cảm biến dùng cho nhiều kênh chỉ khác tham số kênh/ngưỡng; hàm tính hoa hồng nhận doanh thu và tỉ lệ làm tham số.

## Bài 24 — C Enums (8:00)

Enum tạo các hằng số có tên, giúp code dễ đọc và ít lỗi khi làm việc với tập giá trị cố định.

- Mẫu code: `enum Color { RED, GREEN, BLUE };` (mặc định RED=0, GREEN=1, BLUE=2, có thể gán giá trị riêng); khai báo `enum Color chosenColor = GREEN;` rồi dùng `switch` với các `case RED/GREEN/BLUE` và `default` in "Invalid color choice". Chạy thử in "You chose the green color".

**Áp dụng:** enum giống danh sách trạng thái cố định — trạng thái đơn hàng (chờ xử lý / đang giao / hoàn thành), trạng thái máy (chạy / dừng / lỗi) — thay vì nhớ số 0-1-2 dễ nhầm; dùng trong code PLC/firmware để mã trạng thái tự giải thích.

## Bài 25 — C Structure (7:00)

Struct là kiểu dữ liệu do người dùng định nghĩa, gom nhiều kiểu dữ liệu khác nhau dưới một tên; thành viên gọi là member/field, truy cập bằng toán tử chấm.

- Mẫu code: `struct Person { char name[50]; int age; float height; };` khai báo `struct Person person1;` gán `strcpy(person1.name, "Smith"); person1.age = 27; person1.height = 5.8;` rồi in bằng printf với `%s`, `%d`, `%.2f`. Kết quả: "Person Information / Name: Smith / Age: 27 / Height: 5.8".

**Áp dụng:** struct giống một bản ghi đầy đủ về một đơn hàng hay một thiết bị (tên khách, số lượng, giá, trạng thái) thay vì rải rác nhiều biến rời — tương tự cách tổ chức dữ liệu khi làm bảng theo dõi đơn Shopee trong Excel hay khi quay video hướng dẫn theo từng bước rõ ràng.

## Lưu ý

- Transcript Udemy là bản tự động tạo nên vài từ bị nhận dạng sai, nhưng logic code trên màn hình rõ ràng; tóm tắt trên theo transcript và code đã hiển thị.
- Hai lần Udemy hiện hộp mời xếp hạng khóa (sau Bài 2 và Bài 10) — đã bấm "Hỏi tôi sau", không đánh giá.
