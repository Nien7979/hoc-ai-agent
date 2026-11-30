# AI Video Generation w/ Sound Effects: Google Veo & AudioX

- Giảng viên: Amine Baïna
- Link: https://www.udemy.com/course/ai-video-generation-w-sound-effects-google-veo-2-audiox/
- 6 bài, ~31 phút, 4.3★ (9 đánh giá), 1.069 học viên, cập nhật 09/2026, tiếng Anh, phụ đề tự động
- Đăng ký: đợt 47, 24/11/2026 (miễn phí 0đ). Học xong nội dung 6/6 bài qua transcript chính thức, 24/11 ~03:20.
- Lưu ý: transcript là phụ đề tự động nên có từ nghe nhầm (vd "Imogen" = Imagen). Video bài 4 báo lỗi phát trong trình duyệt nhưng transcript vẫn đầy đủ.
- Dự án xuyên suốt cả khóa: tái hiện cảnh mosasaur trong Jurassic World — cá mập trắng treo lơ lửng trên hồ nước khổng lồ rồi bị mosasaur nhảy lên đớp.

## Bài 1 — Gemini & Imagen 4 & Veo 2 (p1, 8 phút)

- Tạo video đầu tiên bằng Veo 2 trong Google AI Studio (Generate Media), dùng 1 ảnh tham chiếu làm frame đầu (ảnh do Imagen tạo trước).
- Cài đặt: Veo 2, 16:9, 5 giây, 24 fps, 720p. Giảng viên quên viết negative prompt.
- Veo 2 đang quá tải: lần đầu bị từ chối — thử lại liên tục (đếm 1–10 rồi bấm lại) thì được chấp nhận. Có lúc báo lỗi "Permission denied / Fail to save" (đoán do Google Drive) nhưng video vẫn tạo thành công.
- Kết quả lần 1: cá mập đi LÊN khỏi mặt nước thay vì đi xuống như prompt (prompt ghi cá mập treo cao 50–100 m, từ từ hạ xuống) — vẫn dùng được làm frame mở đầu vì cá mập chạm mặt nước sẽ thu hút mosasaur.
- Thử lần 2 tệ hơn: lỗi phối cảnh, cá mập lúc nhỏ lúc to, lộn nhào — vì ảnh tham chiếu cá mập đã chạm nước nên Veo chỉ "kéo nó lên" một cách hợp lý, còn ý muốn "hạ xuống từ cánh tay cơ khí" bị ngược logic. Quyết định: giữ bản tạo đầu tiên.
- Veo 3 đã tích hợp âm thanh đồng bộ (kể cả lip-sync); Veo 2 thì KHÔNG có âm thanh — vì vậy cần thêm hiệu ứng âm thanh bằng công cụ riêng: AudioX.

## Bài 2 — Gemini & Imagen 4 & Veo 2 (p2, 6 phút)

- Tạo ảnh frame đầu bằng Imagen 4 trong Google AI Studio (giảng viên gọi là mô hình tạo ảnh tốt nhất).
- Dùng đúng prompt đã viết cho Veo nhưng bỏ phần mô tả chuyển động camera/pan và mô tả video vì ảnh tĩnh không cần. So sánh nhiều kết quả, tải về, phóng to xem, chọn ảnh tốt nhất.
- Prompt mẫu: cá mập trắng lớn dài 10–15 m nhưng trông nhỏ bé, treo cao 50–100 m; hồ nước là "a large water container / pool separated from the sea by metallic separation", tỉ lệ 16:9.
- Ép tỉ lệ bằng cách lặp lại prompt: thêm "held by its tail / tail fin by metallic cable", "200m", và phóng đại hồ "large enough to hold ten American football stadiums".
- Giới hạn: Imagen không phóng to hồ thêm được nữa và vẽ không tốt cảnh cá mập treo bằng đuôi — nhưng đã có bản tạo lưu lại được để dùng làm frame đầu cho Veo 2.

## Bài 3 — Gemini & Imagen 4 & Veo 2 (p3, 5 phút)

- Dùng Gemini rút gọn prompt cho vừa giới hạn ký tự của Veo 2 mà vẫn giữ chi tiết cốt lõi.
- Cấu trúc prompt rút gọn gồm 4 khối: Video Description (mô tả cảnh: góc cao, hồ tròn khổng lồ chứa được 4 sân bóng, cá mập 10–15 m treo cao 50–100 m hạ dần từ cánh tay cơ khí, khán đài tầng tầng lớp lớp) + Camera (extreme wide-angle, slow panoramic pan) + Lighting (ánh sáng ban ngày khuếch tán, spotlight vào cá mập) + Mood (hoành tráng, choáng ngợp, hồi hộp chờ đợi).
- Sau đó dùng Gemini tạo ảnh từ mô tả video đó (bỏ phần mô tả video và pan vì là ảnh tĩnh). Thêm chi tiết bằng câu lệnh tiếp nối: yêu cầu hồ có lối mở ra vùng nước lớn hơn, ngăn với biển bằng vách kim loại khổng lồ.
- Kết quả lần này bám ý tưởng hơn cảnh trong phim: hồ lớn, nhiều khán giả, có lối mở ra vùng nước lớn hơn. Tải ảnh về, rồi thử tạo lại cùng ảnh đó trong Imagen 4 của Google AI Studio để so sánh.

## Bài 4 — Gemini & Imagen 4 & Veo 2 (p4, 6 phút)

- Tạo video bằng Veo 2 từ ảnh Imagen đã chọn làm frame đầu: vào Google AI Studio > Generate Media > Veo 2, tải ảnh lên làm first frame, viết mô tả video, bấm tạo, chờ.
- Lần tạo đầu "not bad" nhưng chưa hoàn hảo nên tạo thêm lần nữa; bản cuối giảng viên rất ưng: mosasaur nhảy vọt lên khỏi mặt nước, đớp cá mập, tạo cú té nước (splash) lớn — nhận xét "perfect", "amazing and impressive".
- Cuối bài chuyển sang bước tiếp theo: thêm hiệu ứng âm thanh — tiếng nước té và tiếng đám đông hò reo.

## Bài 5 — Gemini & Imagen 4 & Veo 2 (p5, 4 phút)

- Giới thiệu AudioX: dự án trên GitHub, mô hình Diffusion Transformer cho "anything-to-audio generation" — tạo âm thanh từ bất cứ đầu vào nào.
- Các chế độ: video-to-audio, text + video to audio, text-to-music, video-to-music, music completion (hoàn thiện nhạc).
- Demo: video-to-audio với prompt mèo kêu hai lần; text + video to audio với prompt tiếng sóng vỗ bờ với tiếng người cười.
- Lưu ý quan trọng: AudioX dùng vision language model để "nhìn" video, nhưng mô hình không tự thấy được người trong video — muốn có tiếng người cười thì phải ghi rõ trong prompt.
- Cảnh báo: có nhiều nền tảng/công cụ khác cũng tên Audio X — phải dùng đúng link GitHub của dự án này (địa chỉ trong video: https://zeyuet.github.io/AudioX/).

## Bài 6 — Gemini & Imagen 4 & Veo 2 (p6, 4 phút)

- Tạo âm thanh cho video mosasaur bằng AudioX, với prompt âm thanh do Gemini viết.
- Gemini viết mô tả âm thanh cho 3 giây đầu video: tiếng synth hum trầm sâu, tiếng đám đông rì rầm, tiếng chime futuristic cao, tiếng "whirr" cơ khí rất khẽ — không khí rộng lớn, trang trọng, đầy mong chờ.
- Giảng viên muốn âm thanh cơ khí rõ hơn nên hỏi Gemini mô tả riêng tiếng cánh tay cơ khí di chuyển về phía hồ: tiếng rên kim loại trầm từ bánh răng khổng lồ quay chậm, tiếng xì và vút của piston áp suất cao, tiếng cọt kẹt nhịp nhàng của thép chịu lực, tiếng vo vo nghiến của cáp nặng từ từ bung ra — cảm giác tổng thể: nặng nề, chính xác, mạnh mẽ như chuyển động chậm.
- Thao tác: tải video cá mập đã tạo về, mở AudioX, tải video lên, nhập prompt mô tả âm thanh, bấm tạo — AudioX tạo ra cả âm thanh và video đã ghép âm thanh. Kết quả giảng viên đánh giá tốt, đơn giản mà hiệu quả.
- Kết khóa: giảng viên mời học viên bình luận thêm các cách khác để thêm hiệu ứng âm thanh vào video có sẵn.

## 5 điểm áp dụng cho kênh của Hoai (YouTube/TikTok, dùng Google Flow/Veo)

1. Quy trình "ảnh trước, video sau": dùng Imagen (trong AI Studio, hoặc tạo ảnh trong Flow) chốt frame đầu ưng ý rồi mới đưa vào Veo/Flow làm first frame — khóa bố cục, nhân vật và tỉ lệ khung hình, tránh Veo tự "bịa" bối cảnh mỗi lần tạo. Với TikTok/Shorts, chốt frame đầu ở tỉ lệ 9:16 ngay từ bước ảnh.
2. Viết prompt theo cấu trúc 4 khối (Video Description + Camera + Lighting + Mood) và nhờ Gemini rút gọn khi vượt giới hạn ký tự; thêm số đo cụ thể để ép tỉ lệ (10–15 m, 50–100 m, "chứa được 4 sân bóng") khi muốn hiệu ứng khổng lồ.
3. Chấp nhận tạo nhiều lần và biết khi nào dừng: Veo hay quá tải (thử lại nhiều lần mới được), hay hiểu ngược chuyển động và lỗi phối cảnh. Quy tắc: giữ bản "đủ tốt" đầu tiên thay vì tạo mãi; với video 5 giây, mỗi cảnh chỉ cần 1 khoảnh khắc đắt giá (mosasaur nhảy lên đớp mồi + splash lớn) là đủ làm hook 3 giây đầu cho Shorts/TikTok.
4. Veo 2 không có tiếng — đừng đăng video "câm": dùng AudioX (video-to-audio) để tạo tiếng động theo đúng hình ảnh, và dùng Gemini viết prompt âm thanh trước khi đưa vào AudioX (mô tả từng lớp tiếng: tiếng nền, tiếng đám đông, tiếng cơ khí). Ghi rõ mọi yếu tố muốn nghe vào prompt vì mô hình không tự "thấy" hết chi tiết trong video; chỉ dùng đúng link GitHub của dự án AudioX. Với Veo 3/Flow có âm thanh tích hợp thì vẫn nên tách bước âm thanh riêng khi cần tiếng động chính xác theo từng cảnh.
5. Làm series theo công thức "một cảnh sốc + âm thanh thật": mỗi video chỉ 1 ý tưởng thị giác mạnh (quái vật khổng lồ, tỉ lệ phi thực, đám đông reo hò), tạo bằng Veo/Flow 5–8 giây, ghép âm thanh bằng AudioX, đăng đều dạng Shorts/TikTok/Reels. Đặt tên file và prompt theo series để giữ phong cách nhất quán, lưu lại mọi ảnh frame đầu + prompt đã dùng (kể cả bản lỗi) để tái sử dụng cho tập sau.

## Áp dụng ngay cho pipeline video của Hoai

- Motion video hằng ngày qua Flow (Veo 3 đã có tiếng): vẫn áp dụng được quy trình "chốt frame đầu bằng ảnh trước" — đặc biệt cho series gia đình cố định (Ba, Mẹ, Bé Mít) để giữ nhân vật nhất quán giữa các video; prompt 4 khối (cảnh + camera + sáng + mood) dùng được ngay cho Flow.
- Khi cần tiếng động chính xác theo từng cảnh (tiếng nước, tiếng đám đông, tiếng cơ khí) mà Flow/Veo 3 chưa ra đúng: tách bước âm thanh riêng bằng AudioX (video-to-audio) với prompt âm thanh do Gemini viết theo từng lớp tiếng.
- Lưu ý thực tế: Veo hay quá tải và hiểu ngược chuyển động — với video motion 1 ngày/lần, nên giữ bản "đủ tốt" đầu tiên thay vì tạo lại nhiều lần tốn credit ([tài khoản Veo của Hoai] còn 390 credits, reset 00:19 ngày 15/12).
