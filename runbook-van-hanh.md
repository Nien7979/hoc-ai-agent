# Runbook vận hành — Hệ thống của Lê Niên (Javis)

> **Mục đích:** sổ tay để một người lạ đọc cũng hiểu hệ thống chạy thế nào và tự khôi phục được khi có sự cố.
> **Ngày viết:** 01/12/2026. **Cập nhật khi:** có dịch vụ mới, đổi port, đổi lịch cron, đổi hạn dùng.
> **⚠️ KHÔNG có mật khẩu, khóa, token hay giá trị bí mật nào trong file này.** Chỉ ghi *lấy ở đâu* (mục 10).

---

## 1. Bản đồ hệ thống (tổng quan)

| Thành phần | Cái gì | Ghi chú |
|---|---|---|
| **Máy ảo (VM)** | Ubuntu 24.04, 4 CPU, ~7.7 GB RAM, chạy dưới quyền root | Reset khoảng 2 giờ/lần, không báo trước. Mỗi lần reset: `/tmp` bị xóa, `/usr` bị xóa (tool cài bằng apt mất), `~/.ssh/known_hosts` bị xóa, `/opt` bị xóa. Thư mục `~` và `~/workspace` còn nguyên. |
| **VPS RackNerd** | 4 GB KVM, Los Angeles DC-03, IP `104.223.125.219`, AlmaLinux 9.8 | Miễn phí đến 27/11/2027, sau đó $47.98/năm. Panel điều khiển: https://ctrl.racknerd.com (vserverid 629001). Thanh toán: my.racknerd.com. |
| **Tài khoản Google** | `lehuunien95@gmail.com` (YouTube MPH, Gemini) + `lhnien95@gmail.com` (Drive 400 GB, YouTube Paws, Parade, Udemy) | Hai tài khoản dùng **chung một mật khẩu** (quyết 19/11) — không đổi một mình. Đăng nhập 2 bước: SMS về **0347••••270** (máy iPhone XS cũ đã nghỉ, push không còn tới được). |
| **Kênh YouTube** | Một Phút Hiểu Nhau `@motphuthieunhau` (137 sub, 30/11) · Paws & Laughs `@PawsAndLaughs_KidsTV` (34 sub, 30/11) | Chưa bật kiếm tiền. Nộp đơn YPP trước ~31/12/2026 để giữ ngưỡng cũ (1.000 sub + 4.000 giờ). |
| **Kênh Telegram** | `@lenien_official` (deal 0đ) · `@magiamgiashopee88` (mã Shopee) | Bot đăng bài: `@Nienlebot`. Gửi bằng CLI `telegram.py` (xem mục 8). |
| **GitHub** | `Nien7979` (đăng nhập bằng Google lehuunien95) | Repo học tập công khai: `Nien7979/hoc-ai-agent`. SSH key: `/home/hatch/.ssh/id_ed25519`. |

---

## 2. Máy ảo — dịch vụ đang chạy và cách khôi phục

### 2.1 Khôi phục tự động sau reset (QUAN TRỌNG NHẤT)

- **Script:** `~/workspace/scripts/khoi-phuc-sau-reset.sh` — chạy mỗi 15 phút bằng cron `khoi-phuc-sau-reset`.
- **Cơ chế:** script đọc `/proc/sys/kernel/random/boot_id` và so với file marker `~/workspace/scripts/.last-boot-id`. Không phải boot mới → thoát im lặng, không làm gì. Boot mới → khởi động lại các dịch vụ đã chết + chạy tiếp sao lưu đầy đủ nếu có job dở.
- **Trạng thái:** `~/workspace/scripts/khoi-phuc-status.json` · **Log:** `~/workspace/scripts/khoi-phuc.log`.
- **Chạy tay khi cần:** `bash ~/workspace/scripts/khoi-phuc-sau-reset.sh` (chỉ có tác dụng khi là boot mới; nếu không phải boot mới nó thoát im lặng — đó là đúng, không phải lỗi).

### 2.2 Bảng dịch vụ trên VM

| Dịch vụ | Port | Lệnh khởi động (từ script khôi phục) | Kiểm tra còn sống |
|---|---|---|---|
| Relay Xingchi | 20129 | `python3 ~/workspace/omniroute/xingchi-relay/relay.py` (nohup, log `~/workspace/omniroute/xingchi-relay/relay.log`) | `curl -s -m 3 http://127.0.0.1:20129/` |
| muse2api | 18610 | `cd ~/workspace/knowledge/muse2api && source .venv/bin/activate && python -m muse2api` | `curl -s -m 3 http://127.0.0.1:18610/` |
| Free Claude Code (FCC) | 8082 | `bash ~/workspace/free-claude-code/start-fcc-server.sh` | `curl -s -m 3 http://127.0.0.1:8082/` |
| VoiceStudio | 3900 | `bash ~/workspace/voicestudio.sh` | `curl -s -m 3 http://127.0.0.1:3900/` |
| Parade host | 41775* | `paradev start --daemon` với `PATH` có `~/.npm-global/bin` + `~/superset/bin`, và `NO_PROXY` **phải gồm** `relay.superset.sh,api.paradev.com` (không bỏ proxy thì kênh relay cứ ngắt mỗi ~5s, không bao giờ nối được) | `pgrep -f "lib/host-service.js"` (host-service chạy là được; *port 41775 thường không nghe dù host đang chạy — đó là trạng thái cũ đã biết, không phải lỗi) |
| Shop bot Telegram | (không port) | `bash ~/workspace/telegram-shop-bot/start.sh` | đọc PID trong `~/workspace/telegram-shop-bot/bot.pid` rồi `kill -0 <pid>` + kiểm tra args chứa `bot.py` |

- **Quy tắc RAM:** chỉ khởi động lại khi RAM khả dụng ≥ 250 MB (`free -m`, cột available). Dưới 250 MB thì tạm hoãn, chờ quyết định.
- **Quy tắc process:** process do worker/subagent khởi động thường chết trong vài phút — khởi động lại từ phiên chính (main session) bằng `nohup`/`setsid`, rồi tự kiểm chứng bằng `pgrep -af <tên>`. Không tin lời báo "đã khởi động lại" nếu chưa kiểm chứng.
- **TUYỆT ĐỐI KHÔNG chạm tới:** cloud browser và hatch daemon (lệnh dừng/dọn RAM cũng không được đụng).
- **Mẹo `pgrep`/`pkill`:** dùng mẹo ngoặc `[b]racket` để lệnh không tự khớp chính nó (ví dụ `pgrep -af "[r]elay.py"`).
- **SSH:** dùng đường dẫn tuyệt đối: `-i /home/hatch/.ssh/id_ed25519 -o UserKnownHostsFile=/home/hatch/.ssh/known_hosts` (HOME lúc chạy exec có thể là `/root`, `~` trong tham số `-i` sẽ trỏ sai). Sau mỗi lần reset, `known_hosts` bị xóa — chạy lại `ssh-keyscan` cho host cần nối trước khi SSH.

### 2.3 Các lưu ý hạ tầng VM đã biết (đừng thử lại)

- VM **không tạo được TUN và không dùng được nft** (kể cả quyền root) → client VpnHood không bao giờ nối tunnel được từ VM này; test tunnel thật chỉ làm trên PC/điện thoại của Hoai. TCP trực tiếp VM → VPS:4433 thì mở.
- VM **không mở được muse.ai** (proxy chặn, curl trả 000) → kiểm chứng link space bằng `artifact.status`, nhờ Hoai bấm thử trên điện thoại.
- VM **không mở được port không chuẩn trên VPS** (ví dụ AdminBolt :8443) qua cloud browser → dùng trình duyệt trên điện thoại của Hoai.
- DNS của VM đôi khi tự tổng hợp sai → kiểm chứng DNS công khai qua Google/Cloudflare DoH.
- GitHub API hay hết quota ẩn danh (60 req/giờ, chia sẻ qua IP proxy ra ngoài) → khi API báo hết quota, kiểm chứng fork/repo bằng trang repo trực tiếp.
- Xingchi: endpoint `/v1/chat/completions` đã bị tắt — mọi lệnh gọi phải dùng **`/v1/responses`**.
- apt trên VM rất chậm (~87 kB/s) và `/usr` bị xóa sau reset → ưu tiên cài bằng npm với prefix `~/.npm-global` hoặc pip với `--break-system-packages` (ví dụ `edge-tts` bị xóa sau reset 30/11, cài lại bằng pip).

---

## 3. Sao lưu đầy đủ lên Google Drive

- **Script:** `~/workspace/scripts/luu-tru-drive-v2.py` (chạy bằng `python3`).
- **Lịch:** cron `sao-luu-drive-buoi-trua` 12:00 + `sao-luu-drive-cuoi-ngay` 00:00, mỗi ngày 2 lần.
- **Đích:** Drive tài khoản `lhnien95@gmail.com` (400 GB), thư mục gốc **"Niên — Lưu trữ máy"**.
- **Phạm vi:** toàn bộ `~/workspace` (knowledge/, your_files/, goals/, scripts/, user/, custom-skills/, documents/, ...) + file home (`~/MEMORY.md`, `~/USER.md`, `~/IDENTITY.md`, `~/SOUL.md`, `~/AGENTS.md`, `~/TOOLS.md`, `~/PROACTIVE_PREFERENCES.md`) + cây `~/memory/` + cấu hình app. **Loại trừ:** node_modules, .venvs/.venv, .git, .cache, __pycache__, chroot-noble (4,1 GB, dựng lại được), file > 500 MB.
- **Manifest:** `~/workspace/scripts/luu-tru-drive-manifest.json` — ghi mọi file đã tải lên (đường dẫn Drive, id, kích thước). Chạy lại sẽ bỏ qua file không đổi, thay file đã đổi tại chỗ (không trùng lặp).
- **Log:** `~/workspace/scripts/luu-tru-zips/` (`backup-daily-YYYY-MM-DD-noon.log`, `backup-full-YYYY-MM-DD-runN.log`, `don-dep-log.txt`).
- **Quy tắc tự dừng:** script tự dừng sau **5 lần timeout Drive liên tiếp (mỗi lần 600s)**; lần chạy theo lịch sau sẽ chạy tiếp từ manifest (không làm lại từ đầu).
- **Quy tắc dọn dẹp (Hoai 28/11):** file lỗi do timeout được GIỮ lại local, không tính lỗi, thử lại lần sau; hồ sơ sống (`udemy-enrolled.md`, log trong `goals/*/hidden_files/`, `home-files/`, `home-memory/`) **không bao giờ tự xóa**.
- **Quy tắc của Hoai: KHÔNG chạy lại toàn bộ sao lưu vào ban đêm.** Chờ lần chạy theo lịch (12:00/00:00).
- **Khôi phục 1 file từ Drive:** `/opt/hatch/bin/hatch_gws_cli drive files get --params '{"fileId":"<id>","alt":"media"}' --output <đường dẫn tuyệt đối>`.
- **Vấn đề đã biết (tính đến 01/12/2026):** có lệch +120 file / 256,22 MB phía Drive so với manifest (ảnh chụp cũ, không mất dữ liệu). Lần chạy gần nhất (run 9, 01/12) crash ở bước VERIFY do `TimeoutExpired` khi liệt kê Drive — lần chạy trưa 12:00 sẽ chạy tiếp.

---

## 4. Lịch chạy tự động (cron) — các job của người dùng

Chạy bằng cron của hệ thống Muse (`cron.list` để xem đầy đủ). Các job hệ thống (`feed-pulse-*`, `deterministic-doctor`, `profile-image`, `heartbeat`) không liệt kê ở đây.

| Job | Lịch | Việc |
|---|---|---|
| `khoi-phuc-sau-reset` | 15 phút | Phát hiện boot mới, khởi động lại dịch vụ + chạy tiếp sao lưu (mục 2.1) |
| `quet-deal-telegram-moi-gio` | 1 giờ | Quét deal 0đ (AppStore/Play/Windows/Udemy) → đăng `@lenien_official` |
| `udemy-free-courses-hourly` | 1 giờ | Quét khóa Udemy 0đ, đăng ký, đăng kênh, học tiếp |
| `udemy-free-courses-daily` | 10:08 hằng ngày | Theo dõi khóa Udemy miễn phí mỗi ngày |
| `udemy-email-cleanup-weekly` | Chủ nhật 09:48 | Dọn thư Udemy (lhnien95) |
| `shopee-voucher-quet-thoi-gian-thuc` | 5 phút | Quét mã Shopee từ magiamgia.com/shopee → đăng `@magiamgiashopee88` |
| `mot-phut-hieu-nhau-daily-production` | 05:06 hằng ngày | Sản xuất 9 video MPH cho ngày hôm đó (mục 7) |
| `mot-phut-hieu-nhau-motion-production` | 08:08 hằng ngày | Sản xuất 1 video chuyển động (khung 20:00) |
| `mot-phut-hieu-nhau-trend-scan-2100` | 21:06 hằng ngày | Quét xu hướng cho MPH |
| `mot-phut-hieu-nhau-trend-nong-giua-trua` | 12:06 hằng ngày | Quét trend nóng giữa trưa |
| `mot-phut-hieu-nhau-upload-0730` / `-1200` / `-1500` / `-1730` / `-1930` / `-2000-motion` / `-2100` | 07:06 / 11:06 / 15:06 / 17:06 / 19:06 / 20:06 / 21:06 | Đăng video MPH theo khung giờ (khung đôi 07:00, 17:30, 19:30 mỗi khung 2 video) |
| `mot-phut-hieu-nhau-reply-comments-1230` / `-2030` | 12:06 / 20:06 | Trả lời bình luận kênh MPH |
| `miller-part4-watch` | 08:06 hằng ngày | Theo dõi Miller phần 4 + báo cáo Treg |
| `monday-brief-kenh` | Thứ 2 09:48 | Monday Brief — tổng kết tuần 2 kênh |
| `paws-laughs-upload-*` | 07:06 / 11:06 / 15:06 / 17:36 / 19:36 / 20:06 / 21:06 + khung khỉ 11:36/19:06 + khung ếch 12:06/20:06 | Đăng video Paws & Laughs theo khung |
| `paws-laughs-approval-reminder` | 3 giờ | Nhắc duyệt video Paws |
| `canh-giveaway-racknerd-let-gleam` | 10 phút | Canh giveaway VPS RackNerd (LowEndTalk + Gleam) |
| `vyce-cloud-free-vps-watch` | 10 phút | Canh slot VPS miễn phí vyce.cloud |
| `tencent-cvm-trial-retry` | 15 phút | Canh + thử kích hoạt CVM miễn phí Tencent (đang BỊ CHẶN — cần Hoai tự liên kết thẻ, xem mục 9) |
| `ai-free-offers-daily-check` | 09:06 hằng ngày | Kiểm tra ưu đãi AI miễn phí |
| `canh-uu-dai-ten-mien-0d` | 09:48 hằng ngày | Canh ưu đãi tên miền 0đ (ailehuunien.com) |
| `phong-quet-uu-dai-mien-phi-hang-ngay` | 09:06 hằng ngày | Quét ưu đãi miễn phí cho làm video |
| `ttdh-dong-bo-hub` | 4 giờ | Đồng bộ Trung Tâm Điều Hành |
| `nhac-huy-parade-pro-2027-02-20` | 1 lần 20/02/2027 09:03 | Tự hủy gia hạn Parade Pro |
| `nhac-nop-ypp-truoc-31-12` | 1 lần 20/12/2026 09:06 | Nhắc nộp YPP trước 31/12 |
| `nhac-gia-han-vmx-studio` | 1 lần 10/12/2026 09:06 | Nhắc gia hạn VMX Studio |
| `aws-credit-check-2027-04-01` | 1 lần 01/04/2027 | Kiểm tra credit AWS + lưu dữ liệu máy ảo |

**Quy tắc sửa cron:** sửa job của người dùng phải cho xem trước nội dung đổi, chỉ áp dụng sau khi Hoai đồng ý. Không xóa job để "sửa" lỗi chạy — lỗi thì xem nguyên nhân rồi sửa đúng chỗ.

---

## 5. VPS RackNerd — 104.223.125.219

- **Thông số:** 4 GB KVM, Los Angeles DC-03, 60 GB disk, AlmaLinux 9.8. Miễn phí đến **27/11/2027**, sau đó $47.98/năm (PayPal).
- **Quản lý:** panel https://ctrl.racknerd.com (vserverid 629001) · thanh toán my.racknerd.com · SSH port 22 (key `~/.ssh/id_ed25519`).
- **Dịch vụ đang chạy trên VPS:**

| Dịch vụ | Địa chỉ | Ghi chú |
|---|---|---|
| AdminBolt panel | https://104-223-125-219.myboltip.com:8443 | User `admin` (mật khẩu Hoai tự đặt). **Đăng nhập root vào panel đã TẮT.** Khôi phục: chạy `bolt-cli admin-sso-generate` / `reset-admin-account-password` qua SSH trên VPS. Trial licence đến 27/12/2026. Cloud browser của VM không mở được port 8443 — dùng điện thoại. |
| Apache | 80/443 | 4 virtual host riêng cho các subdomain bên dưới; HTTP tự chuyển HTTPS 301. |
| MariaDB | 3306 | |
| VpnHoodServer v9.1.878 | TCP 4433 + UDP 7423 | TUN up (10.240.0.1/12), chứng chỉ tự ký, DNS 8.8.8.8/8.8.4.4, BBR bật. Access key chỉ nằm trong file cấu hình app (mục 10) — không paste ra chat, chỉ gửi bằng mã QR. |
| media2md | 127.0.0.1:8080 (systemd `media2md`) | FastAPI + Whisper `small` + tesseract vie/eng. Mật khẩu chỉ trong file `.env` trên VPS (mục 10). |
| nien-tts | 127.0.0.1:3000 (systemd `nien-tts`, user `nobody`, Node 20.20.2) | |
| PowerDNS | ns1/ns2.104-223-125-219.myboltip.com | firewalld không chạy. Python 3.12.16, tesseract 4.1.1. |

- **Subdomain trên `ainienle.ggff.net` (đã kiểm chứng sống ngày 01/12/2026 ~06:20 — cả 6 đều HTTP 200, SSH port 22 mở):**

| Subdomain | Nội dung |
|---|---|
| https://ainienle.ggff.net | Hub chính (26 app/công cụ) |
| https://api.ainienle.ggff.net | Niên API Hub (catalog 10.046 API) |
| https://dien.ainienle.ggff.net | Tính Toán Điện |
| https://mach-dien.ainienle.ggff.net | App Vẽ Mạch Điện (bản điện thoại) |
| https://tts.ainienle.ggff.net | Niên TTS |
| https://md.ainienle.ggff.net | Media2MD-Studio (có mật khẩu) |

- **Domain:** `ainienle.ggff.net` mua tại L53 (order #149520, $3.32/2 năm, hết hạn **27/11/2028**). Gia hạn: giá công khai $0.99–$2.99/năm; gia hạn trong panel https://customer.l53.net (nút "renew now", hệ thống tự phát hành hóa đơn gia hạn trước hạn 30 ngày; nạp tiền phải cộng 20% thuế). **Điểm yếu:** đây là subdomain của `ggff.net` — nếu `ggff.net`/L53 biến mất thì toàn bộ subdomain mất theo (xem kế hoạch kế thừa §8).

---

## 6. Kênh và quy trình đăng bài

### 6.1 Kênh Telegram deal — `@lenien_official`
- Chỉ đăng ưu đãi **0đ đã kiểm chứng trên trang chính thức** (giá/sao/hạn chỉ lấy từ trang gốc, không tin snippet tìm kiếm). Dedup: kiểm tra log `~/workspace/deals-*.json` + `~/memory/YYYY-MM-DD.md` trước khi đăng.
- Giới hạn: AppStore 10/ngày, Windows 3/ngày. Sao Play/hạn dùng chỉ lấy từ trang Play trực tiếp (không dùng AppBrain). Ngoại lệ Udemy: khóa dưới 4.0★ vẫn đăng khi coupon kiểm chứng 0đ (ghi đúng sao thật). Giá gốc Windows chỉ ghi khi thấy trên trang deal hoặc trang hãng. Deal mã promo phải kèm link AppHunt.
- Gửi bằng: `python3 ~/workspace/custom-connectors/custom.telegram/bin/telegram.py send --chat-id @lenien_official --text "..."` (file `telegram.py` không có quyền thực thi — luôn gọi qua `python3`). Log mỗi đợt vào `~/workspace/deals-*.json` + nhật ký ngày.
- **Shopee chỉ đăng lên `@magiamgiashopee88`**, dữ kiện chỉ lấy từ `magiamgia.com/shopee` (không scrape `shopee.vn`), không giới hạn số bài/ngày.

### 6.2 Udemy — học và đăng ký
- Tài khoản `lhnien95@gmail.com`, tên hiển thị "Lê Niên". Quét mỗi giờ (cron `udemy-free-courses-hourly`), chỉ đăng ký khi giá 0đ và không yêu cầu thẻ. Log: `~/workspace/goals/t-h-c-freecodecamp-v-l-y-ch-ng-ch-tr-n-t-i-kho-n-c-a-hoai/hidden_files/udemy-enrolled.md`. Tổng 01/12/2026: **1.812 khóa** (Pivot Tables 27/27 hoàn thành; Excel Web Oral 64%; Python Masterclass 65%).
- Nguồn chết: Enroller, Coursevania (cần tài khoản riêng — không tạo), Couponami/Discudemy bị chặn.

### 6.3 Kênh YouTube — sản xuất MPH hằng ngày (mục 7)
- Kênh Một Phút Hiểu Nhau: 9 video/ngày + 1 video chuyển động 20:00. Khung đôi 07:00 / 17:30 / 19:30 (2 video/khung), khung đơn 11:00 / 15:00 / 21:00 (1 video/khung).
- Quy trình đầy đủ: `~/workspace/knowledge/kenh-tam-ly/quy-trinh-san-xuat.md`. Hàng đợi ngày: `~/workspace/knowledge/kenh-tam-ly/queue-YYYY-MM-DD.json`. Video: `~/workspace/knowledge/kenh-tam-ly/YYYY-MM-DD/video-NN/`.
- Chuẩn video: dọc 9:16, 1080×1920, 30fps, 10–15 giây, hook 1–3 giây, phụ đề tiếng Việt cháy (burned-in) đồng bộ giọng đọc, chuyển cảnh dissolve ~1 giây + zoom/lia chậm liên tục (không cắt cứng), nhân vật đẹp, màu tươi sáng như thật, một series thống nhất. Giọng kể chính: vd2_smoky_teacup 95% (VieNeu-TTS).
- Nhạc: bản master KHÔNG nhạc; lúc đăng thêm nhạc qua thư viện âm thanh YouTube Shorts trên app điện thoại — video ấm áp dùng "Thiên Đường Với Người Thương" (Phương Mỹ Chi); video chia tay/hối hận dùng "Nhẹ Buông". Bản dự phòng có nhạc CC "Meditation Impromptu 01" (Kevin MacLeod, CC BY 4.0) ở mức ~15 dB dưới giọng đọc (volume tính theo giọng thực tế từng video, không dùng số cố định).
- Khi đăng: khai báo AI "Có", mô tả ghi "Video được tạo bằng AI. Câu chuyện hư cấu, nhân vật không có thật." + hashtag `#tamly #giadinh #motphuthieunhau`. Bình luận ghim cho mỗi video (1 câu + 1 câu hỏi mời chia sẻ).
- Quy tắc video bù (Chủ tịch 29/11): video lỡ khung được đăng bù vào 07:00 hôm sau, tối đa 2 video; ngày hôm đó vẫn đủ 9 video.
- Paws & Laughs: đăng không cần duyệt trước; kiểm tra bản quyền ở chế độ Unlisted trước, sạch mới chuyển Public; hàng đợi nên giữ > 10 video sẵn (đang 0 — cần làm tiếp, xem Goldie series + dog v3).

---

## 7. Kiểm chứng nhanh — "mọi thứ còn sống không?"

```bash
# Dịch vụ VM (trả về nội dung / không lỗi = đang nghe)
curl -s -m 3 http://127.0.0.1:20129/ >/dev/null && echo relay OK
curl -s -m 3 http://127.0.0.1:18610/ >/dev/null && echo muse2api OK
curl -s -m 3 http://127.0.0.1:8082/ >/dev/null && echo fcc OK
curl -s -m 3 http://127.0.0.1:3900/ >/dev/null && echo voicestudio OK
pgrep -f "lib/host-service.js" >/dev/null && echo parade-host OK
pgrep -f "luu-tru-drive-v2.py" >/dev/null && echo backup-dang-chay

# VPS + web (HTTP 200 = sống)
for u in https://ainienle.ggff.net https://api.ainienle.ggff.net https://dien.ainienle.ggff.net https://mach-dien.ainienle.ggff.net https://tts.ainienle.ggff.net https://md.ainienle.ggff.net; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 $u) $u"
done

# Sao lưu gần nhất
ls -t ~/workspace/scripts/luu-tru-zips/*.log | head -3
tail -5 ~/workspace/scripts/khoi-phuc.log
cat ~/workspace/scripts/khoi-phuc-status.json
```

---

## 8. Xử lý sự cố thường gặp

| Triệu chứng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| VM vừa reset | Reset định kỳ ~2 giờ/lần | Chờ cron `khoi-phuc-sau-reset` (15 phút) tự khôi phục; hoặc chạy tay `bash ~/workspace/scripts/khoi-phuc-sau-reset.sh`; kiểm chứng bằng mục 7 |
| Một port không nghe | Dịch vụ chết sau reset, RAM < 250 MB, hoặc process do worker khởi động đã chết | Chạy lại lệnh khởi động ở mục 2.2 từ phiên chính (nohup/setsid), chờ 8–10 giây, kiểm chứng lại bằng curl/pgrep |
| Sao lưu dừng giữa chừng | 5 timeout Drive liên tiếp (mỗi lần 600s) → tự dừng; hoặc crash ở bước VERIFY | KHÔNG chạy lại vào ban đêm. Chờ lần chạy theo lịch 12:00/00:00 tự chạy tiếp từ manifest. Xem log gần nhất trong `~/workspace/scripts/luu-tru-zips/` |
| LowEndTalk bị Cloudflare chặn | Turnstile/rate-limit (thường hết sau ~05:38 hoặc vài chục phút) | Dừng thử, chờ lượt cron sau; không spam thử liên tục (càng bị chặn lâu) |
| Đăng ký Udemy hỏi mã 6 số / Turnstile | Tài khoản bị kiểm tra | Dừng lượt quét đó, ghi log; chỉ báo Hoai 1 lần/ngày nếu chặn kéo dài. Mã 6 số gửi về email lhnien95 — chỉ Hoai đọc được |
| Facebook trên cloud browser bị chặn bot | Trang bot-wall, không có form đăng nhập | Dùng trình duyệt trên điện thoại của Hoai |
| GitHub API hết quota | Quota ẩn danh 60 req/giờ, chia sẻ qua IP proxy | Kiểm chứng fork/repo bằng trang web trực tiếp thay vì API |
| Cloudflare/Turnstile chặn đăng ký trên cloud browser | Chặn bot | Dừng thử, giao bước đó cho Hoai làm trên máy/điện thoại của anh |
| Bài đăng deal bị trùng | Deal đã đăng trước đó (log `deals-*.json`) | Không đăng lại; ghi chú trùng vào nhật ký ngày |
| Parade host báo offline trong app | Relay chưa nối (thiếu NO_PROXY) hoặc host chưa chạy | Kiểm tra `pgrep -f "lib/host-service.js"`; khởi động lại với NO_PROXY gồm `relay.superset.sh,api.paradev.com` (mục 2.2) |

---

## 9. Việc đang chờ Hoai (không tự làm được)

- **Tencent CVM:** gói CVM S5 2C4G miễn phí 3 tháng đã có hàng lại (30/11) nhưng kích hoạt yêu cầu **liên kết thẻ tín dụng qua Midaspay** — chỉ Hoai tự làm trên tài khoản Tencent của anh. Cron `tencent-cvm-trial-retry` đang tạm dừng chờ quyết định của anh (liên kết thẻ rồi báo để kích hoạt, hoặc bỏ).
- **TikTok Shop Affiliate:** Hoai tự làm captcha xoay ảnh trong app TikTok trên điện thoại (chưa xác nhận xong).
- **Ảnh cưới v3:** đã giao 30/11, chờ Hoai duyệt làm form chuẩn (bản gốc hiện nằm trong thùng rác 30 ngày sau khi Hoai yêu cầu xóa ảnh — khôi phục được đến 30/12/2026).
- **Goldie tập 1 v3:** Hoai chưa duyệt ("sửa tiếp"), chờ anh nói rõ cần sửa gì — không render lại khi chưa có hướng.
- **Niên PLC Tool:** Hoai chạy thử `run.bat` trên Windows thật và báo lại (chỉ test với PLC ảo; cắm vào PLC nhà máy cần quản lý cho phép).
- **Đăng nhập lại Flow:** để sau theo quyết định của Hoai (video 20:00 vẫn làm bằng ảnh tĩnh).
- **Nộp đơn YPP:** trước ~31/12/2026 (nhắc 20/12).
- **Gia hạn domain:** xem kế hoạch kế thừa §7 — gia hạn trong panel L53, cần Hoai đăng nhập (xem file `gia-han-domain-ainienle.md` cùng thư mục này).
- **Thẻ Visa •••• 3384 hết hạn 05/2027:** cập nhật thẻ mới trước hạn để tự động gia hạn (Parade, L53) không đứt.

---

## 10. Bí mật nằm ở đâu (chỉ vị trí — KHÔNG ghi giá trị)

| Bí mật | Lấy ở đâu |
|---|---|
| Mật khẩu các tài khoản (Google, GitHub, L53, RackNerd, AdminBolt billing...) | Secure Vault (Muse). Hoai tự đặt/đổi. Không ghi ra chat, file, hay memory. |
| VpnHood access key | File cấu hình app `~/workspace/knowledge/vpnhood-app/template/app/appsettings.json` (trường `DefaultAccessKey`). Chỉ chia sẻ bằng mã QR (`~/workspace/vpnhood-access-key-qr.png`). Không bao giờ paste key dạng text. |
| Media2MD APP_PASSWORD | Chỉ trong `/opt/media2md/.env` (0600) trên VPS. Đổi bằng SSH root + `systemctl restart media2md`. |
| Gemini API key | Chỉ trong `~/.gemini/.env` (0600) trên VM. |
| muse2api api_key | File `data/api_key` trên PC của Hoai (thư mục muse2api). Không ghi giá trị ra đâu. |
| Telegram bot token (@Nienlebot) | Hoai giữ, tự paste vào cấu hình trên PC của anh. Không paste vào chat. |
| SSH key | `/home/hatch/.ssh/id_ed25519` (private) + `.pub` (public). Không lộ nội dung private key. |
| RackNerd root password | Hoai giữ (hiện trên panel ctrl.racknerd.com sau khi cài lại OS; không ghi lại). |
| AdminBolt panel | User `admin` (mật khẩu Hoai đặt); user client `lehuunien95`. Khôi phục qua `bolt-cli` trên VPS. |
| Thẻ Visa •••• 3384 | Chỉ Hoai biết đầy đủ; hết hạn 05/2027. |

---

## 11. Lịch hết hạn cần nhớ

| Hạn | Ngày | Hành động |
|---|---|---|
| Gleam giveaway RackNerd | 01/12/2026 14:59 +07 | Hết hạn; kiểm tra mail lhnien95@gmail.com xem có trúng không |
| iReaShare Android Manager (GOTD) | ~15:00 01/12/2026 | Kích hoạt trước hạn |
| VMX Studio | 16/12/2026 | Gia hạn (nhắc 10/12) |
| YPP nộp đơn | trước ~31/12/2026 | Nộp khi đủ điều kiện (ngưỡng cũ) |
| Donemax Recorder (SOS) | ~14:00 03/12/2026 | Đổi quà trước hạn |
| AWS MFA bắt buộc | 07/12/2026 | Bật MFA tài khoản AWS lehuunien95 |
| AdminBolt trial licence | 27/12/2026 | Chờ key của dustinc hoặc gia hạn |
| Parade Pro miễn phí | 27/02/2027 (tự hủy 20/02/2027) | Cron tự hủy; sau đó về Free |
| AWS $100 credit | 22/05/2027 | Hết hạn |
| VPS RackNerd miễn phí | 27/11/2027 | Sau đó $47.98/năm |
| Domain ainienle.ggff.net | 27/11/2028 | Gia hạn trong panel L53 (hóa đơn tự phát hành trước hạn 30 ngày) |

---

## 12. Khi mọi tài khoản dừng (không có người kế thừa)

Hoai đã xác nhận ngày 01/12/2026: **không có người kế thừa.** Vì vậy hệ thống sẽ tắt dần theo lịch hết hạn ở mục 11; không ai giữ tài khoản, không ai trả phí duy trì. Phần còn lại được sau khi tài khoản dừng:

- **Video YouTube** (MPH, Paws) vẫn Public trên YouTube cho đến khi Google xóa tài khoản không hoạt động (2 năm không đăng nhập).
- **Code + ghi chú** trên GitHub công khai (`Nien7979/hoc-ai-agent` và các repo khác) tồn tại độc lập với tài khoản Muse.
- **Snapshot web** trên Wayback Machine (web.archive.org) — đã lưu ngày 01/12/2026 (xem kế hoạch kế thừa §8).
- **Sao lưu Drive 400 GB** mất theo tài khoản Google nếu 2 năm không hoạt động — không phải kho vĩnh viễn.

Chi tiết chiến lược duy trì vĩnh viễn: xem file kế hoạch `~/workspace/knowledge/ke-hoach-ke-thua/ke-hoach-ke-thua-va-duy-tri.md` §7–§8.
