# OpenClaw Part 1: Build a Local AI Agent with Docker & Gemini — Ghi chú học

- **Khóa học:** OpenClaw Part 1: Build a Local AI Agent with Docker & Gemini — Kevin Hwang
- **Link:** https://www.udemy.com/course/openclaw-part-1-build-a-local-ai-agent-with-docker-gemini/
- **Quy mô:** 13 bài, 1h57m, 4,8/5 (8 đánh giá), 1.140 học viên, cập nhật 07/2026, tiếng Anh + phụ đề tự động
- **Trạng thái:** HỌC XONG 13/13 bài, 24/11/2026 ~09:54 — Udemy hiển thị "Đã hoàn thành 13/13"
- **Cách học:** video lỗi DRM cả 13 bài trên trình duyệt cloud nên học qua tab Transcript (phụ đề tự động) của từng bài. Không bài nào transcript hiển thị nội dung bài khác. Lưu ý: phụ đề tự động hay ghi sai tên lệnh ("OpenClaw" → "OpenCloud/OpenClue", `docker exec` → "docker eject", `wsl --install` → "wslinstall", `curl` → "core", `chmod` → "change mod", `loopback` → "lookback") — các lệnh dưới đây đã khôi phục theo đúng ý giảng viên. Số thứ tự bài trong lời giảng/tài nguyên lệch với danh sách Udemy (tài nguyên bài 6 tên "section2-lecture8"; giảng viên nhắc "lecture 13/14/15" trong khi Udemy chỉ có 13 bài).

## Tổng quan

Khóa này xây một **AI agent local thật sự** — không phải chatbot hỏi–đáp rồi quên. Agent chạy trên máy của chính bạn, trong Docker, dùng model Gemini 2.5 Flash, đọc được file của bạn, hiểu thư mục, tự tạo báo cáo tóm tắt. Sản phẩm cuối: một "AI assistant" local, ví dụ xuyên suốt là dự án mẫu **"Meeting Notes Organizer"** — agent đọc các file ghi chú họp trong một thư mục rồi tự tạo báo cáo tóm tắt.

**Lộ trình cả series:** Phần 1 (khóa này) — chạy agent local với Docker + Gemini; Phần 2 — điều khiển từ xa qua Telegram (gửi ảnh biên lai từ điện thoại, agent xử lý, gửi lại phản hồi); Phần 3 — multi-agent (nhiều agent phối hợp, ví dụ một agent biên lai + một agent nhật ký).

**Mô hình tư duy:** Gemini = bộ não; OpenClaw = agent; Docker = sandbox; Workspace = bàn làm việc.

## Phần 1 — Orientation: From Chatbots to Real AI Agents (19 phút)

### Bài 1 — Welcome & What You'll Build (7 phút)
- Agent local chạy trong Docker + Gemini, đọc file, hiểu thư mục, tự tạo báo cáo tóm tắt; bạn tự tay kiểm tra kết quả.
- Cấu trúc khóa: Phần 1 giới thiệu OpenClaw; Phần 2 cài Docker, dựng sandbox; Phần 3 lấy Gemini API key, chạy agent, kiểm soát chi phí; Phần 4 cho agent khám phá thư mục và tạo báo cáo; Phần 5 bảo mật.
- Yêu cầu: máy tính chạy được Docker; làm theo đúng thứ tự, đọc kỹ tài liệu từng bài.

### Bài 2 — Meet OpenClaw – Architecture & Key Concepts (6 phút)
- **OpenClaw là gì:** agent runtime — phần mềm kết nối LLM với Docker và các công cụ thật (đọc file, liệt kê thư mục, ghi báo cáo), chạy ngay trên máy bạn. Không phải mô hình AI, không phải ứng dụng chat.
- **Luồng:** Bạn (trình duyệt hoặc dòng lệnh) → OpenClaw trong Docker → Gemini (bộ não) + Tools → file local của bạn. LLM chỉ "suy nghĩ", OpenClaw thực thi.
- **5 khối xây dựng:** (1) LLM — Gemini 2.5 Flash; (2) Sandbox — Docker; (3) Tools — đọc file, liệt kê thư mục, ghi báo cáo; (4) Config — cài đặt, API key, system prompt; (5) Workspace — thư mục làm việc.
- **Phạm vi Phần 1:** một agent, chạy local trong Docker, dùng file tools, tạo báo cáo `.txt`. Không bao gồm: custom skills, điều phối nâng cao, triển khai production.
- **Bảo mật theo thiết kế:** container chỉ thấy đúng các volume được mount tường minh (config + workspace); không tự thấy toàn bộ ổ đĩa, Documents hay Desktop trừ khi bạn cấp quyền.

### Bài 3 — Hardware & Cost Strategy: Your PC, Old Laptop, or VPS? (7 phút)
- **3 lựa chọn chạy OpenClaw:** (1) **Máy chính** — đơn giản nhất, CPU/RAM mạnh nhất; nhược điểm: chạy nền khi chơi game/edit video, tắt máy là agent tắt (chấp nhận được ở Phần 1). (2) **Laptop cũ** — tách biệt, máy chính sạch, để bật cả ngày để test; nhược điểm: chậm hơn, có thể cần cài lại OS sạch; vẫn chỉ trong mạng nhà, không truy cập từ xa. (3) **VPS nhỏ** — chạy 24/7 độc lập với điện/mạng nhà, môi trường sạch, truy cập từ nhiều thiết bị; đánh đổi: phí thuê tháng + phức tạp hơn (cần biết Linux cơ bản, SSH, firewall).
- **Khuyến nghị:** mới làm theo thì dùng máy chính; thích tách biệt thì laptop cũ; rành Linux server và muốn online thường xuyên thì VPS. Máy nào chạy Docker ổn định là được, sau này chuyển máy không phải học lại.
- **Chi phí Gemini:** Phần 1 chỉ dùng prompt ngắn, thư mục nhỏ — giảng viên tự test toàn bộ Phần 1 chỉ tốn **vài USD ngay cả khi không có credit miễn phí**.

## Phần 2 — Setting Up a Secure Docker Sandbox (38 phút)

### Bài 4 — Installing Docker, Windows & macOS Overview (19 phút)
- **Windows:** cài WSL 2 trước (PowerShell quyền Admin, chạy `wsl --install`), sau đó cài Docker Desktop cho Windows. Kiểm tra: `wsl -l -v` (đảm bảo có Ubuntu), `wsl -d Ubuntu`, `docker --version`, `docker ps`. Đặt Ubuntu làm distro mặc định (`wsl --set-default Ubuntu`); làm việc trong terminal Ubuntu, tránh PowerShell cho các bước sau.
- **macOS:** tải Docker Desktop cho Mac (đúng bản Apple Silicon hoặc Intel), cài đặt, kiểm tra `docker --version` và `docker ps` bằng terminal.
- **Linux (Ubuntu):** cài Docker Engine bằng script `install-docker-ubuntu.sh` trong repo GitHub của khóa học — tải script, cấp quyền thực thi bằng `chmod` rồi chạy; script tự cài `curl`, thêm Docker GPG key, thêm Docker repository, cài Docker Engine, thêm user hiện tại vào nhóm Docker (chạy Docker không cần `sudo`). Kiểm tra: `docker --version`, `docker ps`.
- **Lỗi thường gặp:** Docker chưa chạy → bật Docker Desktop/WSL trước khi kiểm tra; quên thêm user vào nhóm Docker thì phải dùng `sudo` hoặc đăng xuất/đăng nhập lại; kiểm chứng bằng `docker ps`.

### Bài 5 — Creating the OpenClaw Project Folders (`config` & `workspace`) (7 phút)
- Làm việc từ thư mục home (`cd ~`). Cần tạo: (1) thư mục dự án OpenClaw; (2) thư mục `config`; (3) thư mục `workspace`; (4) hai file rỗng `.env` và `docker-compose.yml`.
- Lệnh: tạo thư mục dự án rồi `cd` vào, tạo `config` và `workspace` bằng `mkdir`, tạo file rỗng bằng `vi` (mở `vi .env` và `vi docker-compose.yml`, để trống, lưu và thoát). Transcript không nêu rõ tên thư mục dự án — theo file hướng dẫn trong tài nguyên bài học.
- Kiểm tra: `ls -la` phải thấy `config`, `workspace`, `.env`, `docker-compose.yml`. Tất cả còn trống ở bước này — dựng khung trước, điền nội dung ở bài sau.

### Bài 6 — Docker Compose & Volume Mounts for OpenClaw (12 phút)
- **`.env`:** biến môi trường cho Compose — gateway token, cổng (port), chế độ (mode), đường dẫn thư mục trên host.
- **`docker-compose.yml`:** định nghĩa một service chạy OpenClaw trong Docker — image, biến môi trường (lấy từ `.env`), volume mounts (map thư mục config và workspace trên host vào container), ánh xạ cổng để truy cập dashboard từ trình duyệt.
- **`config/openclaw.json`:** cấu hình gateway — chế độ local, chỉ bind trên loopback (localhost), danh sách origin trình duyệt được phép.
- **Volume mounts (điểm cốt lõi):** file tạo trên host xuất hiện ngay trong container và ngược lại. Kiểm tra: tạo file `hello-from-host-test-volume.txt` trong `workspace` trên host, chạy `ls`, rồi vào container bằng `docker exec <container> /bin/bash` (hoặc `/bin/sh`), `cd /home/node/workspace`, `ls` và thấy file đó, rồi `exit`.
- **Chạy lần đầu:** `docker compose up -d` (chạy nền), kiểm tra `docker ps` — container phải ở trạng thái running. Chưa có Gemini key, chưa có dashboard ở bước này.
- Tài nguyên bài này: `openclaw-basic-p1-section2-lecture8.pdf`, `section2-lecture8-guide-docker-compose.yml Deep-Dive.pdf`, `section2-lecture8-codes.zip` (nội dung đầy đủ của `docker-compose.yml` nằm trong các file này, transcript chỉ mô tả cấu trúc).

## Phần 3 — Powering Your Agent with Gemini (21 phút)

### Bài 7 — Getting a Gemini 2.5 Flash API Key, Google AI Studio (5 phút)
- Các bước: (1) mở https://aistudio.google.com/ (đăng nhập tài khoản Google); (2) vào phần API keys; (3) nhấn "Create API key"; (4) để Google tự tạo một Google Cloud project mới ("Create API key in new project"); (5) sao chép key vừa tạo.
- Ghi key vào `.env`: mở `vi .env`, thêm dòng `GEMINI_API_KEY=...`, lưu lại. **Key là bí mật — không đăng lên mạng, không chia sẻ, không commit vào GitHub (repo public).**
- **Giá Gemini 2.5 Flash (tại thời điểm quay bài):** $0,30 / 1 triệu token input, $2,50 / 1 triệu token output; có free tier. Một bài kiểm tra nhỏ chỉ tốn **$0,01–$0,02**; một dự án Phần 1 hoàn chỉnh thường **dưới $10**. Giá thực tế có thể thay đổi — xem lại bài 9 về kiểm soát chi phí.

### Bài 8 — First Boot: "Hello OpenClaw!" and Health Check (10 phút)
- **5 bước:** (1) khởi động container từ thư mục gốc dự án (`docker compose up -d`, kiểm tra `docker ps`); (2) chạy wizard onboard trong container: `docker compose exec openclaw-gateway openclaw onboard`; (3) vào dashboard tại http://localhost:3000, dán gateway token (lấy trong `.env`); (4) phê duyệt thiết bị (device approval) bằng request ID; (5) nhắn "Hello, who are you?" trong dashboard.
- **Wizard onboard (phím mũi tên + Enter để chọn):** security notice → Yes; chế độ **Quick start**; giữ nguyên các giá trị cấu hình hiện tại; provider **Google**; auth **Google Gemini API key**; dán API key bài 7; model mặc định: Browse all models → **Google Gemini 2.5 Flash**; channels: Skip; search provider: Skip; configure skills now: **No**; hooks: **Skip for now** (bấm Space để tick checkbox); hatch agent: **Hatch later**.
- **Phê duyệt thiết bị:** sao chép request ID ở cuối màn hình đăng nhập, quay lại terminal chạy `docker compose exec openclaw-gateway openclaw devices approve <request-id>`. Các dòng "scope permission" hiện ra là bình thường; dòng cuối **"Approved"** là thành công.
- **Health check:** bấm Connect trong dashboard rồi nhắn **"Hello, who are you?"** — agent trả lời giới thiệu bản thân nghĩa là đã hoạt động.

### Bài 9 — Cost Control 101: Avoiding Surprise Bills with Gemini & OpenClaw (6 phút)
- Gemini tính phí theo token: mỗi request tốn token input (prompt + file) và token output (câu trả lời); chi phí tính theo lượng token đã dùng, không theo thời gian.
- Test nhỏ chỉ tốn vài xu ($0,01–$0,02); tổng chi phí cả dự án Phần 1 giảng viên thấy là **dưới $10**.
- **Hai biện pháp an toàn:** (1) đặt spend cap (giới hạn chi tiêu) trong Google AI Studio (ví dụ $10) — vượt giới hạn thì key dừng hoạt động, bạn sẽ thấy lỗi; (2) kiểm tra usage trong AI Studio bằng biểu đồ/logs để thấy số token đã dùng, khi nào dùng nhiều và số dư còn lại.
- Tránh vòng lặp vô hạn hoặc stress test lặp đi lặp lại. Kiểm tra usage định kỳ.

## Phần 4 — Your First Autonomous File Workflow (28 phút)

### Bài 10 — "You Are My Assistant Now": Paths & Identity Setup (12 phút)
- **Trình tự rất quan trọng:** (1) sửa đường dẫn trong `openclaw.json`; (2) xóa thư mục workspace cũ nằm dưới `config`; (3) khởi động lại container; (4) vào dashboard, gửi tin nhắn mới "Are you there?" để bắt đầu phiên mới; (5) mới thêm nội dung SOUL.md và IDENTITY.md (dán từ repo GitHub của khóa học). Không thêm SOUL/IDENTITY quá sớm — thêm trước khi sửa đường dẫn sẽ ghi sai chỗ.
- **Sửa đường dẫn:** trong `openclaw.json`, mục `agents-defaults` → trường `workspace`: đổi từ `/home/node/openclaw/workspace` thành `/home/node/workspace` (thư mục workspace đã mount).
- **Khởi động lại:** từ thư mục gốc dự án, chạy lại container. Vào dashboard, nhắn **"Are you there?"** — agent trả lời là hệ thống đã sẵn sàng.
- **Kiểm tra:** vào thư mục `workspace` sẽ thấy OpenClaw đã tạo **SOUL.md** và **IDENTITY.md**.
- **SOUL.md (mindset):** dán khối nội dung về tư duy làm việc của agent vào cuối file, dưới nội dung mặc định: bình tĩnh, có tổ chức, thực tế, tập trung vào file thật; ưu tiên lưu file trước, không bịa đặt.
- **IDENTITY.md (role):** dán khối nội dung về vai trò vào dưới template cơ bản: trợ lý tập trung vào file cho Phần 1 — phạm vi, cách hành xử, mục tiêu.

### Bài 11 — "What's in This Folder?": Autonomous Folder Exploration (8 phút)
- Dự án mẫu trong workspace: **"Meeting Notes Organizer"** với 4 thư mục: **Inbox** (ghi chú họp mới), **Reference** (tài liệu nền), **Output** (báo cáo đã tạo), **Archive** (ghi chú cũ).
- Prompt khám phá: *"Please explore the Meeting Notes Organizer folder and tell me what kind of project this is."*
- Câu hỏi tiếp theo: *"Which file should we read first if we want to create a summary report next?"* — agent trỏ tới các ghi chú họp trong Inbox trước, dùng Reference làm nền.
- Ý nghĩa: agent phải tự hiểu cấu trúc thư mục và vai trò của từng phần, không chỉ đọc một file đơn lẻ. Bước chuẩn bị cho bài 12.

### Bài 12 — Auto-Generating a Summary Report (.txt) from Local Files (9 phút)
- Quy trình: (1) đảm bảo agent đã khám phá thư mục ở bài 11; (2) nhờ agent tạo báo cáo dựa trên các file đã xem, với cấu trúc rõ ràng và tên file cụ thể; (3) kiểm tra file được tạo trong thư mục **Output**.
- **Cấu trúc báo cáo:** Overview (tổng quan), Meeting Summary (tóm tắt cuộc họp), Reference Highlights (điểm nổi bật từ tài liệu tham khảo), Action Items (các việc cần làm). Báo cáo ngắn gọn, theo cấu trúc, dùng đúng file đã đọc, lưu đúng tên file đã định.
- **Lệch tiêu đề ↔ nội dung:** tiêu đề bài trên Udemy ghi **(.txt)** nhưng thực hành tạo file **.md** — file kết quả là **SummaryReport.md** trong thư mục Output ("markdown summary report"). Prompt đầy đủ để tạo báo cáo nằm trong tài nguyên bài học, transcript không đọc nguyên văn.

## Phần 5 — Security (11 phút)

### Bài 13 — Security First: How OpenClaw Protects You (11 phút)
- Docker là lớp bảo mật mặc định — không hoàn hảo, nhưng là ranh giới tốt hơn hẳn so với chạy agent trực tiếp trên máy. Container chỉ thấy những gì được mount; không mount thư mục nhạy cảm thì agent không chạm tới được.
- **Củng cố bảo mật (3 bước thực hành):**
  1. **Chuyển secrets khỏi file text:** đưa secret vào biến môi trường hệ thống local — ví dụ trong terminal Ubuntu: `export OPENCLAW_GATEWAY_TOKEN="..."` (trong `~/.bashrc`, sau đó `source ~/.bashrc`), rồi **xóa token khỏi `.env`**.
  2. **Xóa Gemini key khỏi file cấu hình:** mở `config/agents/main/agent/auth-profiles.json`, xóa giá trị key (để trống) để key không còn nằm trong file.
  3. **Truyền key từ host vào container:** thêm một dòng env trong `docker-compose.yml`, ở service gateway, để truyền `GEMINI_API_KEY` từ biến môi trường của host vào container (dạng `GEMINI_API_KEY=${GEMINI_API_KEY}`).
- **Quyền thư mục workspace:** kiểm tra bằng `ls -ld workspace` (mặc định thường là `755` — người khác vẫn đọc được). Siết lại bằng `chmod 700 workspace` để chỉ owner mới được đọc/ghi/vào thư mục.
- **Kiểm tra lại:** chạy `docker compose up -d` (nếu container chưa chạy) rồi `docker compose logs -f` để xem log: khởi động sạch, không lỗi token/key/workspace là đạt.
- **Xem trước Phần 2 (không thuộc khóa này):** Telegram Remote Control — dùng bot trên điện thoại để ra lệnh cho agent, ví dụ gửi ảnh biên lai để agent xử lý trong workflow file tương tự.

## Áp dụng vào công việc của Hoai

- **Agent local trên máy Windows của Hoai:** WSL 2 + Docker Desktop đã là hướng đi đúng (máy Hoai chạy Windows); OpenClaw chạy trong container, chỉ mount đúng thư mục workspace nên an toàn hơn chạy agent trực tiếp trên máy. Chi phí Gemini 2.5 Flash cho workflow file nhỏ chỉ vài USD — rẻ hơn nhiều so với chạy agent trên cloud.
- **Mẫu workflow file dùng ngay:** Meeting Notes Organizer (Inbox → Reference → Output → Archive) áp dụng thẳng cho việc tổng hợp ghi chú họp/phòng ban của Văn Phòng AI, tổng hợp deal/giveaway, hoặc tóm tắt tài liệu học — agent tự khám phá thư mục rồi tạo báo cáo markdown có cấu trúc Overview / Summary / Highlights / Action Items.
- **SOUL.md / IDENTITY.md:** trùng khớp với cách Văn Phòng AI đã vận hành (Javis là điều phối viên, Chủ tịch Lê Niên giữ quyết định cuối) — có thể dùng đúng mẫu này để "dạy" agent local vai trò trợ lý tập trung vào file, ưu tiên lưu file trước, không bịa đặt.
- **Bảo mật:** 3 bước bài 13 (secret vào biến môi trường + xóa khỏi `.env`, xóa key khỏi `auth-profiles.json`, `chmod 700 workspace`) là checklist bắt buộc trước khi chạy agent local với dữ liệu thật của Hoai.
- **Hướng tiếp theo:** Phần 2 của series (Telegram Remote Control) rất đáng học khi ra mắt — điều khiển agent từ điện thoại qua Telegram khớp với cách Hoai đang dùng Telegram (@lenien_official, @Nienlebot) hàng ngày.
