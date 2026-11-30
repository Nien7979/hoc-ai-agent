# Flutter cho app HomeHub — Phần 1: client DSM + màn hình đầu tiên (24/11/2026)

Ghi chú học Flutter/Dart trong lúc build app HomeHub (quản lý NAS).
Nguồn: tài liệu chính thức Flutter/Dart + DSM API Guide của Synology + code tự viết.

## 1. Dart — những gì đã dùng thật

- **Null safety:** biến có thể null thì khai báo `String?`; dùng `!` chỉ khi đã
  kiểm tra null trước đó. Ví dụ: `_synoToken == null ? {} : {'X-SYNO-TOKEN': _synoToken!}`.
- **async/await + Future:** mọi gọi API đều `Future<T>`; `await` trong hàm `async`.
  Lỗi ném bằng `throw`, bắt bằng `try/catch` hoặc `on DsmException catch (e)`.
- **Switch expression (Dart 3):** `switch (code) { 400 => '...', _ => '...' }`
  dùng để dịch mã lỗi DSM sang tiếng Việt.
- **Factory constructor:** `DsmFile.fromJson(Map)` để parse JSON trả về từ DSM.
- **Map spread:** `{...q, '_sid': _sid!}` để thêm session id vào query.

## 2. Flutter — widget đã dùng

- `MaterialApp` + `ThemeData(colorSchemeSeed: ..., useMaterial3: true)`.
- `StatefulWidget` + `State`: màn hình đăng nhập, dashboard, duyệt tệp đều
  giữ trạng thái (đang tải, lỗi, dữ liệu). `setState()` để vẽ lại khi dữ liệu về.
- **Quy tắc `mounted`:** sau `await`, widget có thể đã bị hủy — luôn kiểm tra
  `if (mounted) { setState(...) }` trước khi setState, và `if (!mounted) return;`
  trước khi chuyển màn hình. Quên kiểm tra này là lỗi hay gặp nhất.
- `Navigator.pushReplacement` để đổi từ màn hình đăng nhập sang dashboard
  (không cho quay lại màn hình login bằng nút Back).
- `TextField` + `TextEditingController` cho ô nhập; `obscureText: true` cho mật khẩu.
- `ListView.builder` cho danh sách tệp (chỉ vẽ dòng đang hiển thị, tiết kiệm RAM).

## 3. Client DSM — thiết kế

- Mọi gọi API qua 1 cổng duy nhất `entry.cgi`/`auth.cgi` trên cổng 5001 (HTTPS
  với NAS thật, HTTP với mock server trên máy ảo).
- Luồng: `SYNO.API.Info` (khám phá API, không cần login) → `SYNO.API.Auth`
  login lấy `sid` + `synotoken` → các API khác kèm `_sid`; POST gửi thêm header
  `X-SYNO-TOKEN`.
- 2FA: login lần đầu trả lỗi 403 → UI hỏi mã OTP 6 số → gọi lại kèm `otp_code`.
  `enable_device_token=true` để lần sau không hỏi OTP.
- Mã lỗi DSM hay gặp: 400 sai mật khẩu, 401 tài khoản bị vô hiệu, 403 cần OTP,
  404 OTP sai, 105 hết phiên đăng nhập, 408 không tìm thấy thư mục.

## 4. Bảo mật

- Mật khẩu NAS chỉ lưu bằng `flutter_secure_storage` → Keychain (iOS) /
  Keystore (Android). Không lưu vào file thường, không log mật khẩu.
- NAS thật bắt buộc HTTPS + ghim chứng chỉ (certificate pinning) — chưa làm ở v0.1.

## 5. Test + build — đã kiểm chứng 24/11

- `flutter test`: 3/3 test pass (login đúng, sai mật khẩu báo 400, 2FA thiếu OTP).
  Dùng `package:http/testing.dart` (MockClient) — test client mà không cần NAS thật.
- `flutter analyze`: 0 lỗi (chỉ còn 1 info: lint `material.dart` deprecated
  của Flutter 3.50, import chuẩn nên cứ để).
- `flutter build web`: build thành công, `build/web/index.html` có thật.
- Mock DSM (Python stdlib, port 15001): đã kiểm chứng bằng curl — login, list
  file, system info, sai mật khẩu 400, 2FA 403/OK đều đúng.
- Flutter 3.50.1 stable, cài trên VM (tar 1.448 MB; lưu ý: `current_release`
  trong releases_linux.json là hash git, không phải số phiên bản — lấy release
  stable đầu tiên trong danh sách; lỗi `tar: Cannot change ownership` khi giải
  nén với quyền root là vô hại, file vẫn đủ).

## 6. Học tiếp

- Chạy app thật trên điện thoại (cần build Android APK / iOS — iOS cần máy Mac
  hoặc dịch vụ build cloud).
- Certificate pinning + đăng nhập bằng device_token (bỏ qua OTP lần sau).
- Docker/Container Manager (chỉ NAS dòng Plus chạy được — DS124/DS223j không có).
