# Agentic Coding: Full-Stack Java Apps with Cursor and Copilot

- Khóa học: https://www.udemy.com/course/agentic-coding-full-stack-java-apps-with-cursor-and-copilot/
- Giảng viên: Anton Voroniuk, Mariana Kolodzheieva (Software Engineer, 10+ năm kinh nghiệm), Anton Voroniuk Support
- 2 phần, 16 bài video, 1h12m — 4,3★ (262 đánh giá), 11.491 học viên, cập nhật 9/2025, tiếng Anh, phụ đề tự động tiếng Anh
- Đăng ký đợt 81, 25/11/2026 (mã 4BBE47E9E86E68FAFF95, 399.000₫ → 0₫, đơn 2229321721)
- Cách học: video Udemy không phát được trên trình duyệt (lỗi DRM "Không thể phát video được bảo vệ này") nên học bằng cách đọc toàn bộ transcript phụ đề tự động tiếng Anh của cả 16 bài, theo thứ tự. Tiến độ Udemy vẫn hiện "0 trên tổng số 17" vì video chưa phát. Transcript tự động có lỗi nhận dạng giọng nói (ví dụ "courser" = Cursor, "WIP coding" = Vibe coding) — thuật ngữ trong ghi chú đã khôi phục theo ngữ cảnh.

## Phần 1 — Introduction to Vibe Coding with Cursor (28 phút)

### Bài 1 — Introduction (1 phút)
Lộ trình khóa học: dùng Cursor IDE và plugin GitHub Copilot trong IntelliJ IDEA để tạo (1) app Java dòng lệnh, (2) app desktop Java có giao diện đơn giản, (3) app web Java bằng Spring Boot + Thymeleaf, rồi deploy app web lên server để dùng online từ mọi nơi, mọi thiết bị. Thông điệp: AI giúp tăng năng suất làm việc.

### Bài 2 — What is Vibe Coding? (2 phút)
Vibe coding = mô tả bằng ngôn ngữ tự nhiên điều muốn xây dựng, để AI lo phần triển khai — "code ý tưởng, không code cú pháp". Đây là một dạng của Agentic development / Agentic coding: lập trình viên đóng vai trò như agent quản lý và cộng tác với công cụ AI (AI pair programming). AI không thay thế lập trình viên mà tăng năng suất cho họ; làm chủ công cụ AI là lợi thế cạnh tranh.
Áp dụng: đổi tư duy — tập trung giải quyết vấn đề thật, mô tả rõ "vibe" (kết quả mong muốn) thay vì viết từng dòng code thủ công.

### Bài tập nhập vai 1 — Your Journey in Agentic AI (~5 phút, không chấm điểm)
Tình huống: mới gia nhập một team nhỏ đang chuyển sang Agentic Coding; trong buổi họp online, team lead giới thiệu Cursor IDE và GitHub Copilot sẽ định hình project như thế nào. Câu hỏi: AI có thể giúp gì trong các task coding; học công cụ mới ra sao; agentic coding cải thiện năng suất trong project thực tế thế nào. Nhân vật AI đối thoại: Marcus Lee — Senior Software Architect & AI Development Evangelist, từng là Java backend truyền thống, early adopter của AI-assisted coding. Mục tiêu: (1) nói được ít nhất 1 cách AI hỗ trợ coding, (2) mô tả mức độ thoải mái với Cursor/Copilot, (3) đề xuất cách tự tích hợp AI vào việc học/làm. (Chỉ đọc, không làm thay.)

### Bài 3 — Introduction to Cursor IDE (4 phút)
Cursor là môi trường lập trình AI dựa trên VS Code. Cài đặt: vào cursor.com → Download theo hệ điều hành → mở installer → làm theo hướng dẫn. Giao diện: thanh bên trái là Explorer (file/thư mục); giữa là vùng code/file đang mở; thanh bên phải là khung chat (New Chat) để gõ prompt cho AI. Hai chế độ chat: Agent mode — AI được phép tạo/sửa code, "xây bất cứ thứ gì"; Ask mode — chỉ hỏi đáp, không sửa code, hữu ích để học/hiểu project sẵn có (mở project cũ rồi hỏi "chuyện gì đang xảy ra ở đây").
Prompt ví dụ: "generate a Java class for managing students", "fix the code", "explain the bug"; đính kèm ảnh chụp lỗi, nhờ AI phân tích và lập kế hoạch cho project.
Áp dụng: cài Cursor, mở project Java cũ bằng Ask mode để hỏi AI giải thích code; chuyển sang Agent mode khi muốn AI sửa/sinh code.

### Bài 4 — First Program with Cursor (4 phút)
Mở Cursor từ thư mục trống: File → Open Folder → chọn thư mục trống. Cursor gợi ý cài Extension Pack for Java — đồng ý cài. Phím tắt mở/ẩn chat: Cmd/Ctrl + I. Prompt: "set up simple Java command line application" → Cursor tự tạo thư mục `src`, file `Main.java` (chứa `public static void main` + lệnh in), kèm file README (AI thường làm luôn phần tài liệu/test mà người ta hay quên). Cursor tự chạy lệnh biên dịch; nếu lỗi, nó đọc output và tự sửa ngay; biên dịch xong có `Main.class`, chạy app in ra "Hello, world."
Áp dụng: quy trình "ra lệnh → AI sinh code → AI biên dịch → AI tự sửa lỗi → chạy → kiểm tra output" — dùng được ngay cho mọi chương trình Java nhỏ, không cần viết dòng code nào cho bản nháp đầu tiên.

### Bài 5 — Habit Tracker Program (7 phút)
Quyền kiểm soát AI: chấp nhận hoặc từ chối thay đổi của Cursor; bỏ qua bước bất kỳ và hỏi lại bất cứ lúc nào; đang sinh code mà thấy sai thì dừng ngay và đổi hướng. Prompt: "create simple habit tracker". Code sinh ra: class `Habit` (trường `name`, `doneToday` mặc định `false`; constructor nhận name), class `HabitTracker` với `List<Habit>`, `Scanner` để tương tác người dùng, hàm `main` có vòng lặp vô hạn `while(true)` và menu 1–5: (1) Add Habit, (2) Mark Habit as Done Today, (3) List Habits, (4) Reset All for New Day, (5) Exit. Các method: `addHabit`, `markHabitDone` (liệt kê, hỏi số thứ tự, validate, xử lý exception), `listHabits`, `resetHabits`.
Lưu ý thực tế: console tích hợp của Cursor không nhận input bàn phím, nên giảng viên copy lệnh chạy sang terminal rồi dùng app ở đó.
Áp dụng: dùng AI sinh app console Java hoàn chỉnh trong vài phút (quản lý danh sách + menu + Scanner); khi console của IDE không nhập được thì chạy bằng terminal; sau đó lặp lại: test → hiểu code → debug/cải tiến → nhờ AI thêm test.

### Bài 6 — Interact with chat more (9 phút)
Dùng chat Cursor để HỌC, không chỉ sinh code. Hỏi "Explain — what is list?" → Cursor giải thích: `List` là interface Java đại diện cho dãy phần tử, giống mảng nhưng co giãn được; `new ArrayList<>()` tạo một instance. Hỏi "compare list and array" → Cursor đưa so sánh, ví dụ, cả bảng khi nào dùng array, khi nào dùng list (mảng phải đặt kích thước cố định lúc khởi tạo; ArrayList thì không). Nâng cấp app theo vòng lặp: nhờ thêm thói quen mặc định (drink water, exercise, read) → biên dịch lại, chạy bằng terminal. Thêm lưu trữ: prompt "I want to store my progress in file system" → Cursor đề xuất file text `habits.txt` (mỗi dòng = thói quen + trạng thái, ví dụ "drink water true, exercise false") và HỎI LẠI: ghi đè file mỗi lần thay đổi (đơn giản, chỉ giữ trạng thái mới nhất) hay giữ lịch sử thay đổi (phức tạp hơn) — chọn ghi đè đơn giản. Cursor import `java.io`, thêm 2 method `loadHabitsFromFile()` / `saveHabitsToFile()` dùng class `File`; lưu mỗi khi thêm/đánh dấu/reset. Kiểm chứng: đánh dấu "exercise" hoàn thành, thoát app, chạy lại vẫn thấy "exercise is done" — không mất tiến độ. Đây chưa phải database nhưng là bước đầu tiên. Cuối cùng nhờ viết documentation/README (cách chạy, cách dùng).
Nguyên tắc vàng của khóa học: "Đừng mất kiểm soát — hãy cố hiểu mọi thứ Cursor đưa ra."
Áp dụng: hỏi AI giải thích khái niệm Java chưa biết ngay trong lúc code; thêm tính năng theo vòng lặp nhỏ; lưu dữ liệu app console bằng file text trước khi học database; nhờ AI viết README.

### Bài 7 — Summary (1 phút)
Tổng kết phần 1: vibe coding = mô tả kết quả muốn có, AI điền chi tiết; Cursor giúp viết/refactor/hiểu code Java nhanh hơn; tương tác với AI bằng ngôn ngữ tự nhiên; đã xây chương trình Java đầu tiên có AI hỗ trợ. Thay vì ghi nhớ mọi thứ, hãy tập trung vào tư duy/cấu trúc/logic và cộng tác với AI để giao việc nhanh và hiệu quả hơn. Tiếp tục rèn kỹ năng Java truyền thống, kết hợp với AI để năng suất và học tập tốt hơn.

## Phần 2 — IntelliJ IDEA Copilot plugin (44 phút)

### Bài 8 — Installing Copilot in Intellij Idea (3 phút)
Cài đặt: IntelliJ IDEA → Settings → Plugins → tab Marketplace → tìm "Copilot" → Install → khởi động lại IDE → xuất hiện biểu tượng GitHub Copilot Chat; ủy quyền bằng tài khoản GitHub. Giao diện tương tự Cursor; có thể đổi model (tùy gói). Ba chế độ: Ask (chỉ trả lời trong chat), Edit, Agent (sửa trực tiếp codebase) — chế độ agent của Copilot trong IntelliJ mới phát hành gần đây, trước đó chỉ có Ask. Có thể thêm context bằng cách mention file/thư mục đang mở. Tạo project mới: File → New Project → "Java Copilot project" để bắt đầu từ đầu.
Áp dụng: cài Copilot vào IntelliJ đang dùng hàng ngày — không cần đổi IDE; dùng Agent mode khi muốn AI sửa code, Ask mode khi chỉ muốn hỏi.

### Bài 9 — First program with Copilot (3 phút)
Chuyển Copilot sang agent mode, prompt: "create simple expense tracker" → Copilot làm việc giống Cursor: ghi chú từng bước, đọc thư mục source, báo tóm tắt 3 file đã thay đổi: `Expense.java`, `ExpenseTracker.java`, `Main.java`. Class `Expense` có `description`, `amount`, getters, `toString`; `ExpenseTracker` có `List` expenses, `addExpense`, `listExpense`; `Main` có vòng lặp `Scanner` + menu (add/list/exit). Chạy thử: thêm chi tiêu, liệt kê, thoát — vài phút có app theo dõi chi tiêu hoàn chỉnh ngay trong môi trường IntelliJ quen thuộc.
Áp dụng: dùng Copilot agent mode để tạo app Java console mẫu trong IntelliJ; đọc tóm tắt "files changed" của AI để nắm cấu trúc project sinh ra.

### Bài 10 — Creating fullstack application with Agent (5 phút)
Dùng agent để học công nghệ MỚI mà mình chưa biết. Hỏi agent "how to add UI for expense tracker" → agent đề xuất Java Swing (thư viện chuẩn làm GUI Java: cửa sổ, nút, ô text) và hỏi: "Would you like me to generate initial swing UI code for your expense tracker?" Prompt "Generate UI" → sinh class UI dùng Swing imports, tạo đối tượng tracker, gắn listener cho nút. Chạy thử: app chuyển từ console sang giao diện đồ họa — nhập chi tiêu qua form, xem danh sách, tiện hơn hẳn. Cải tiến giao diện: nhờ "make it nicer" hoặc gửi kèm ảnh mẫu về UI mong muốn → form căn giữa, đẹp hơn.
Áp dụng: khi cần công nghệ chưa biết (Swing, framework mới...), hỏi agent giải thích và nhờ sinh code mẫu, rồi học từ code đó thay vì học lý thuyết trước.

### Bài 11 — Setuping web spring boot application (6 phút)
Nguyên tắc làm việc quan trọng: TRƯỚC KHI nhờ agent sửa/sinh code, hãy trò chuyện và lập kế hoạch trước — hỏi "how to create a web application" (chưa nhờ tạo ngay), vì nhảy thẳng vào sinh code sẽ bỏ lỡ các lựa chọn khác. Agent trình bày các lựa chọn: framework web Java = Spring Boot; frontend = React, Angular hoặc HTML/CSS/JavaScript thuần; Java lo backend, frontend xây riêng. Agent hỏi lại: dùng Spring Boot hay stack khác? (chọn Spring Boot vì quen thuộc), dùng Thymeleaf; lưu trữ in-memory list hay database? (chọn database). Copilot chuyển project Java thuần thành project Maven (thêm `pom.xml`, nút "Load Maven project"); tóm tắt: tạo form setup Spring Boot với dependencies Web, Thymeleaf, Spring Data JPA, H2 database; các class tiếp theo: Model, Repository, MVC Controller, Templates (list/add/edit), `application.properties` (cấu hình database). Cần học Maven (tab Maven trong IntelliJ có nút sync; đang resolve dependencies). Lưu ý: lần lặp này mới chỉ thêm `pom.xml` — code đầy đủ ở lần sau. Đây cũng là lộ trình học: muốn làm web app thì cần học Maven, Spring... — AI chỉ ra hướng cần học tiếp.
Áp dụng: quy trình "hỏi cách làm → xem các lựa chọn → trả lời câu hỏi làm rõ của AI → mới nhờ sinh code"; dùng AI để lập lộ trình học công nghệ (Maven, Spring Boot, Thymeleaf, JPA, H2).

### Bài 12 — Developing fullstack application with Copilot (6 phút)
Sau khi có `pom.xml`, bấm nút sync của Maven — dependency nào tải xong sẽ hiện màu trắng (không đỏ). Nhờ Copilot tiếp tục → sinh 4–5 file: Repository, Controller, Templates, cấu hình database. Cấu trúc mới: package expense tracker; class `Expense` giờ có thêm trường ID + annotation `@Entity` (cần cho database), nhiều getters/setters hơn; `ExpenseRepository`, `ExpenseTrackerApplication`, Spring MVC Controller, template HTML (list/add expense). Lỗi là bình thường: ví dụ thiếu setter cho ID — tự sửa hoặc nhờ Copilot. Vòng lặp debug: chạy → copy lỗi → gửi cho Copilot → nó sửa 1 file (thêm setter) → chạy lại → logo Spring hiện, app khởi động trên cổng 8080. Mở trình duyệt gõ `localhost:8080` thì gặp lỗi — để sang bài sau debug.
Áp dụng: Copilot không chỉ sinh code mà còn debug và sửa lỗi — cứ copy nguyên thông báo lỗi gửi cho nó; kiểm tra Maven sync bằng màu dependency; biết cấu trúc chuẩn của app Spring Boot (Entity/Repository/Controller/Template).

### Bài 13 — Adding new features to the application (6 phút)
Debug lỗi `localhost:8080`: gửi thông báo lỗi cho Copilot → hóa ra phải vào đúng `localhost:8080/expenses` → app web hiện ra với nút "Add expense" và bảng chi tiêu. CRUD đầy đủ trên trình duyệt: thêm (mô tả + số tiền), sửa, xóa; mỗi chi tiêu có ID. Thêm style: prompt "Add styles for table" → bấm Rerun khởi động lại app → giao diện đẹp hơn. Thêm tính năng: nhờ thêm categories → form có thêm ô category. Cảnh báo quan trọng: AI sinh code được, nhưng đừng mất kiểm soát — phải hiểu từng dòng code, vì đến lúc không hiểu chuyện gì đang xảy ra thì chính AI cũng không giúp sửa được; vẫn phải học các công nghệ đó; dùng AI như trợ lý chỉ hướng cần học. Sửa lưu trữ: app đang dùng database in-memory nên tắt app là mất dữ liệu → đổi `application.properties` sang database dạng file (lưu trên đĩa) → khởi động lại, dữ liệu vẫn còn.
Áp dụng: nhớ URL đúng của Spring MVC là `/expenses` (không phải root `/`); thêm tính năng bằng cách mô tả bằng lời; chuyển H2 từ in-memory sang file để dữ liệu không mất khi restart.

### Bài 14 — Finalizing project. Tests, documentation, Github (5 phút)
Hoàn thiện: thêm test trước — project thương mại thật phải có test bao phủ; Copilot thêm class `ExpenseControllerTest`. Gặp lỗi thiếu dependency trong `pom.xml` → Copilot cập nhật pom, sync Maven, chạy lại vẫn lỗi → bài học: không có kinh nghiệm với công nghệ thì sẽ mắc kẹt với lỗi kiểu này — vẫn phải học công nghệ đó; cuối cùng "build success", có code coverage. README do Copilot tạo: mô tả "Expense Tracker — Spring Boot Thymeleaf — simple web based expense tracker", hướng dẫn setup/chạy, database nào, tests, cấu trúc project, tùy biến được gì. Thực tế: tự làm app này phải mất vài tháng học Spring Boot/Thymeleaf/database + 1–2 ngày phát triển; với AI thì nhanh hơn nhưng vẫn cần học. Đưa lên GitHub: chỉ đưa code, không đưa file dữ liệu và file cấu hình IDE. Kết quả: project hoàn chỉnh trên GitHub có tài liệu + test, chỉ trong vài phút.
Áp dụng: luôn nhờ AI sinh test + README cho project; đưa project lên GitHub ngay khi hoàn thiện (chỉ commit code, loại trừ file dữ liệu/file IDE).

### Bài 15 — Using ChatGPT to deploy application (9 phút)
Mục tiêu: đưa app Spring Boot lên online để dùng từ mọi thiết bị; không biết deploy thì hỏi ChatGPT. Prompt: "I have spring boot web application and want to deploy it. I don't have experience." → ChatGPT gợi ý Render.com cho hobby project. Luồng Render: đăng nhập bằng GitHub → tạo Web Service mới → chọn project từ GitHub → môi trường Java + build command + start command — nhưng Render không có lựa chọn Java → hỏi lại ChatGPT kèm ảnh chụp màn hình → giải pháp: dùng Dockerfile. Nhờ Copilot thêm Dockerfile (project dùng Maven): tạo thư mục, build project Maven, chạy app. Kiểm tra local trước: build Docker image → chạy Docker container → app chạy, thêm/xóa chi tiêu bình thường. Deploy trên Render: chọn repository, chọn Docker, giữ nguyên các tùy chọn khác, chọn gói free → Deploy: Render checkout repo, build, tải dependencies, build success, push image lên registry, deploy; log giống hệt trong IntelliJ, có vài warning nhưng vẫn chạy; Render tự nhận cổng 8080. Kiểm tra URL công khai (nhớ thêm `/expenses`): app web Java public hoàn chỉnh, dùng được công khai.
Áp dụng: quy trình deploy miễn phí cho app Java: GitHub → Dockerfile (nhờ Copilot sinh) → test bằng Docker local → Render (Web Service, Docker, free) → kiểm tra URL công khai; khi gặp ngõ cụt (Render không có Java), hỏi lại ChatGPT kèm ảnh chụp màn hình.

### Bài 16 — Summary (1 phút)
Tổng kết phần 2: đã tạo expense tracker bằng Copilot trong IntelliJ IDEA, gặp lỗi và sửa cùng Copilot, deploy lên Render, có kinh nghiệm trọn vẹn vòng đời phát triển phần mềm (full cycle) kèm deploy; chỉ cần dùng ChatGPT để hỏi cách deploy. Dùng được AI agents và ChatGPT để phát triển phần mềm; dùng được mọi công nghệ, thêm UI cho app dù chưa có kinh nghiệm với công nghệ đó. Nhưng đừng mất kiểm soát — hãy hiểu và học mọi thứ mình dùng để đạt mục tiêu.

## Tổng kết — áp dụng ngay vào công việc của Hoai

1. Quy trình vibe coding 4 bước: mô tả bằng ngôn ngữ tự nhiên → AI sinh code → AI biên dịch/chạy → copy lỗi gửi lại AI để sửa. Dùng được ngay cho app/tool Java nhỏ.
2. Chế độ chat: Cursor: Agent mode (sinh/sửa code) vs Ask mode (chỉ hỏi, để học code sẵn có); Copilot trong IntelliJ: Ask / Edit / Agent. Phím tắt Cursor: Cmd/Ctrl + I mở/ẩn chat.
3. Học bằng AI: hỏi "Explain…" để học khái niệm (List vs Array…); hỏi "how to…" trước khi nhờ sinh code để thấy hết các lựa chọn; nhờ AI giải thích công nghệ mới (Swing, Spring Boot, Maven…) rồi mới dùng.
4. Kiểm soát AI: chấp nhận/từ chối từng thay đổi; dừng AI giữa chừng khi thấy sai; hiểu từng dòng code AI sinh ra — nếu không, đến lúc lỗi phức tạp thì AI cũng không cứu được.
5. Vòng lặp phát triển: prompt đơn giản → chạy thử → thêm tính năng từng bước nhỏ (thói quen mặc định → lưu file `habits.txt` → UI Swing → web Spring Boot → style/categories → database file) → test + README → GitHub → deploy.
6. Stack web Java chuẩn: Maven (`pom.xml`, nút sync) + Spring Boot + Thymeleaf + Spring Data JPA + H2; cấu trúc Entity (`@Entity`, ID) / Repository / MVC Controller / Template; app chạy cổng 8080, URL đúng là `localhost:8080/expenses`; chuyển H2 từ in-memory sang file để giữ dữ liệu.
7. Deploy miễn phí: GitHub → nhờ Copilot tạo Dockerfile → test Docker local → Render.com (Web Service, Docker, gói free) → kiểm tra URL công khai; bí thì hỏi ChatGPT kèm ảnh chụp màn hình.
8. Lưu ý thực tế: console tích hợp của Cursor/IDE có thể không nhập được input — chạy bằng terminal; lỗi thiếu dependency/test là bình thường, cứ sync Maven và nhờ AI sửa; app AI sinh ra thường chưa hoàn chỉnh ngay lần đầu.
