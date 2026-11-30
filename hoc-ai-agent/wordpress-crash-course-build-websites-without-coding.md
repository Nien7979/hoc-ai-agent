# WordPress Crash Course: Build Websites Without Coding — Ghi chú học

- Giảng viên: Yogesh Dhiman — 6 bài, 2h13m, 3,9★ (38 đánh giá), 6.843 học viên, cập nhật 5/2026, tiếng Anh (phụ đề tự động EN).
- Đăng ký: đợt 146, mã CF3FEBB87174B4A4F200, 0đ. Học xong: 28/11/2026, 6/6 bài, tốc độ 2x.
- Chứng chỉ: UC-4da225ed-b41d-4ee9-a009-09ba92f30c06 — https://www.udemy.com/certificate/UC-4da225ed-b41d-4ee9-a009-09ba92f30c06/ — ngày hoàn thành 28/11/2026. Chưa tải file chứng chỉ về.
- Link khóa học: https://www.udemy.com/course/wordpress-crash-course-build-a-website-in-a-day-no-coding/

## Quy trình làm website theo khóa học

Mua tên miền + hosting (Hostinger) → cài WordPress → xóa nội dung/plugin mặc định thừa → cài theme Astra + Starter Template + Elementor → cài và cấu hình plugin (WooCommerce, Yoast SEO, Wordfence, UpdraftPlus, Contact Form 7…) → tùy chỉnh giao diện bằng Customizer/Elementor → tạo trang/menu/widget/sản phẩm → thêm form liên hệ, cookie banner, chat → chuyển sang Live.

## Bài 1 — What is WordPress? (9 phút)

- WordPress là CMS mã nguồn mở, miễn phí, phổ biến nhất thế giới — làm blog, cửa hàng trực tuyến, portfolio.
- Ưu điểm: dễ dùng, miễn phí, không cần viết code (so với Java, .NET, C#, Python), tùy biến font/màu/kiểu chữ/hình ảnh/video, tương thích di động, tiết kiệm chi phí, mở rộng được.
- Cần có: (1) tên miền; (2) hosting (miễn phí cho tên miền phụ khó nhớ, đa số dùng hosting trả phí).
- Giảng viên dùng Hostinger + tên miền demo omrealestates.com; có mã giới thiệu của giảng viên trong Resources (giảm thêm 20% hosting — nội dung quảng bá, tự cân nhắc).
- Mua tên miền: Hostinger > Services > Domain name, kiểm tra còn trống hay đã bị mua (ví dụ amazon.com đã bị mua; travelling123.com còn trống trong video), Buy Now, thanh toán, điền thông tin.
- Cài WordPress trên Hostinger: Dashboard > Websites > chọn tên miền > WordPress > Overview > Install WordPress; nhập tiêu đề website, tên người dùng và mật khẩu quản trị, giữ mặc định rồi Install. Nếu WordPress đã cài sẵn, hệ thống hỏi có ghi đè (overwrite) hay không.

## Bài 2 — Finding and Installing Themes (23 phút)

- Từ Hostinger bấm WordPress Admin để vào trang quản trị (backend); frontend là giao diện khách thấy.
- Dọn dẹp mặc định: Posts > All Posts, xóa bài mẫu; Plugins, Deactivate trước rồi Delete hai plugin mặc định không cần (trong đó có plugin cache); Bulk Actions > Delete > Apply để xóa nhiều plugin cùng lúc.
- Theme quyết định giao diện: Appearance > Themes. Mặc định có 3 theme Twenty Twenty-…, chỉ một đang kích hoạt; nên xóa theme thừa, chỉ giữ khoảng 2 theme.
- Ba cách thêm theme: (1) Appearance > Add New Theme, tìm trong kho (Popular hơn 7.000 theme, Latest hơn 13.000, có Block Themes), Install rồi Activate; (2) Upload Theme, tải file .zip theme đã mua; (3) dùng FileZilla tải file theme lên hosting.
- Giảng viên khuyên dùng Astra vì nhanh và có nhiều starter template (cửa hàng, blog…); xem đánh giá/rating trước khi chọn (theme được chọn có nhiều đánh giá 5 sao).
- Cài Astra > Activate. Chỉ đổi theme thì website chưa thay đổi nhiều — cần Starter Templates: Astra > Starter Templates (hoặc từ Appearance). Hai lựa chọn: AI Website Builder và Classic Starter Templates; giảng viên chọn Classic + Elementor làm page builder.
- Thư viện template: e-commerce, portfolio, agency, tạp chí, cửa hàng organic, travel…; có mẫu miễn phí và trả phí — giảng viên chọn mẫu miễn phí (cửa hàng thời trang "Embrace Timeless Style!"), chọn font và màu (tông xanh lá/cam), Continue, bỏ qua tùy chọn không cần, nhập dữ liệu mẫu (dummy data).
- Nhập mẫu hoàn tất 100% trong khoảng 1,44 phút; website mẫu đã có menu Home/Shop/About Us/Contact Us, danh mục Casual, Work & Office, Activewear, Evening Dresses, mục Resources và liên kết mạng xã hội ở footer.
- Lưu ý: template chỉ là điểm khởi đầu; vẫn phải tùy chỉnh lại theo nhu cầu — đổi hình ảnh, nút, màu, chữ, video, liên kết mạng xã hội.

## Bài 3 — Installing and Configuring Plugins (23 phút)

- Plugin giống như app trên điện thoại: mỗi plugin thêm một chức năng cụ thể.
- Plugin đã có sau khi nhập template Astra: WooCommerce, Elementor, Starter Templates và một số plugin đi kèm theme.
- WooCommerce là plugin số 1 để bán hàng và nhận thanh toán. Tích hợp Stripe: WooCommerce > Settings, tạo tài khoản Stripe rồi Connect — nếu không kết nối, tiền khách trả sẽ không về tài khoản Stripe. Ngoài ra còn PayPal, PayU, Razorpay…; trước khi cài plugin thanh toán, xem rating/đánh giá, ưu tiên plugin 5 sao.
- Cài plugin: Plugins > Add New, tìm theo tên, Install rồi Activate. Plugin nên cài ngay từ đầu theo giảng viên: Akismet Anti-Spam (chặn spam), Yoast SEO (SEO lên Google), Wordfence (tường lửa, quét mã độc, bảo mật đăng nhập), UpdraftPlus (sao lưu để khôi phục khi website gặp sự cố), Contact Form 7 (form liên hệ), LiteSpeed Cache (cache), Really Simple SSL (SSL), plugin chèn code header/footer, plugin email automation/Mailchimp cho WooCommerce, Essential Addons, Royal Elementor Addons, Disable Gutenberg (tắt trình soạn thảo block).
- Cảnh báo quan trọng, lặp lại nhiều lần: KHÔNG cài hai plugin cùng chức năng (hai plugin SEO, hai plugin cache, hai plugin chống spam) vì xung đột và có thể làm website ngừng hoạt động; mỗi chức năng chỉ dùng một plugin.
- Sau khi cài, chọn tất cả plugin rồi Bulk Actions > Activate. Sau khi kích hoạt phải cấu hình từng plugin, nếu không plugin sẽ không hoạt động tốt.
- Cấu hình Yoast SEO: First-time Configuration, chọn Organization hay Person, điền tên tổ chức/website, tải logo, điền hồ sơ mạng xã hội Facebook, Twitter…; có thể bỏ qua bước nhập email lấy giấy phép bản trả phí; giữ nguyên thiết lập mặc định của Yoast (theo giảng viên là thiết lập tốt nhất).
- Cấu hình WooCommerce: có thể Skip trình hướng dẫn ban đầu rồi vào Settings điền sau: địa chỉ cửa hàng (video dùng dữ liệu giả), khu vực bán/giao hàng (tất cả quốc gia hoặc chỉ một quốc gia), bật thuế (Enable taxes) và coupon, chọn tiền tệ.
- Tab Products: giữ mặc định của trang Shop. Tab Tax: thêm thuế GST 18% — Country code India, Rate 18%, Tax name "GST 18%", Save Changes. Tab Shipping: tạo Shipping Zones, ví dụ khu vực Rajasthan miễn phí vận chuyển, các khu vực còn lại ở Ấn Độ thu phí (50 hoặc 100 rupee). Tab Payments: bật phương thức muốn nhận — Stripe, SEPA, Direct bank transfer, Check payments, Cash on delivery (COD); mỗi phương thức Finish setup rồi Save Changes; với Stripe phải vào Settings để kết nối tài khoản.

## Bài 4 — Customizing the Appearance (25 phút)

- UpdraftPlus: đặt lịch sao lưu tự động mỗi 2/4/8/12 giờ hoặc hằng ngày; giảng viên giữ mặc định và khuyên sao lưu sau khi website hoàn thiện. Bấm Backup Now để sao lưu ngay.
- Cách tùy chỉnh thứ nhất — Customizer: bấm Customize ở thanh trên cùng. Cột trái có các mục như Global; di chuột lên một thành phần sẽ hiện biểu tượng bút chì, bấm vào để sửa trực tiếp. Ví dụ: thay/xóa logo, chỉnh chiều rộng logo, hiệu ứng hover Zoom In, Top Offset của submenu, Border Radius, màu nền, font chữ; xong bấm Publish. Lưu ý: có thay đổi không áp dụng ngay, cần kiểm tra lại chiều cao/thiết lập liên quan.
- Cách tùy chỉnh thứ hai — Elementor: bấm Edit with Elementor. Có thể nhân đôi (Duplicate) một section rồi chỉnh bản sao.
- Mỗi phần tử trong Elementor có 3 tab: Content (nội dung — đổi chữ nút "View Collection" thành "New Collection", gắn link, đổi icon, kiểu nút), Style (màu sắc, Typography, cỡ chữ, font), Advanced (Margin và Padding — nhập 10px áp cho cả 4 cạnh khi đang liên kết, hoặc tắt liên kết để đặt riêng từng cạnh, ví dụ 20px và 5px).
- Thêm phần tử mới: bấm +, chọn Grid hoặc hộp trống, + Add element, ví dụ thêm Text, gõ nội dung, thêm khoảng trắng, căn giữa trong tab Style.
- Dùng template có sẵn: các mục Blocks, Pages, Templates — có mẫu miễn phí và trả phí (biểu tượng vương miện là trả phí). Royal Elementor Addons có nhiều template trang đẹp, cả miễn phí và trả phí.
- Tạo trang mới: Pages > Add New, đặt tên "About Us", Publish, đặt Page Template là "Elementor Full Width" để các trang đồng nhất; rồi Edit with Elementor > Add Royal Elementor > chọn template About Us > Insert, Save as Template (đặt tên), Insert > Apply, Publish/Update.
- Lưu ý thực tế: theme đã tự tạo sẵn một trang "About", giảng viên lại tạo thêm trang "About Us" nên trong Pages > All Pages sẽ có hai trang gần giống nhau — mở cả hai để phân biệt, tránh sửa nhầm trang.
- Sửa trực tiếp mọi chữ trên trang, ví dụ "Our Mission" thành "New Mission", thêm hình ảnh/video; tất cả đều làm được mà không cần code.

## Bài 5 — Creating Pages, Widgest & Menus (25 phút; tên phần trên Udemy viết là "Widgest")

- Chuyển website từ Coming Soon sang Live thì các thay đổi mới hiển thị ra mặt trước; khi còn Coming Soon thì sửa cũng không phản ánh ra frontend.
- Menu: Appearance > Menus. Có Header Menu và các Footer Menu. Tạo menu mới: Create a New Menu, đặt tên (ví dụ "Footer Menu One"), Create Menu; rồi ở cột trái chọn View All/Most Recent, tick các trang muốn thêm, Add to Menu; đổi tiêu đề mục menu, Remove để xóa trang khỏi menu, rồi Save Menu. Trong Menu Settings, chọn vị trí hiển thị: Primary Menu, Header Menu hoặc Footer Menu.
- Sửa menu có sẵn: trong khóa học đã có 4 menu; ví dụ mở menu Social Media, đổi một mục từ Facebook thành YouTube rồi Save Menu.
- Widget: Appearance > Widgets. Có các khu vực Footer Widget 1–4, Social Media, Resources… Thêm Navigation Menu widget, chọn menu vừa tạo (Footer Menu One), Save. Thay đổi của widget đôi khi không hiện ngay do cache — rời khỏi trang rồi làm mới, hoặc mở chế độ ẩn danh (Incognito) để kiểm tra; widget có thể mất vài giây đến vài phút mới phản ánh.
- Thêm/xóa widget: bấm Delete để xóa widget; có thể thêm Image widget, chọn ảnh, Save.
- Số cột footer: Customize > Footer Builder (hoặc mục Widgets trong Customizer), đặt 4 cột, hoặc đổi thành 3, 2 hay 6 cột. Trong Footer Builder còn có mục Copyright và Widget 1…, thêm/xóa widget, chỉnh Design/Spacing. Cũng có thể tạo/sửa menu và đổi vị trí menu ngay trong Customizer. Lưu ý: mỗi theme có các thiết lập khác nhau, cần tự tìm đúng mục cài đặt của theme đang dùng.
- Sản phẩm WooCommerce: Products > All Products, Edit để sửa đầy đủ hoặc Quick Edit để sửa nhanh, rồi Update.
- Thêm sản phẩm mới: Products > Add New — nhập tên sản phẩm, mô tả (video dùng dữ liệu giả), Set product image, Product gallery; Category: tạo danh mục mới, ví dụ "Formal Shoes" với danh mục cha là "Shoes"; Product tags: "shoes", "Formal shoes" (tốt cho SEO); chọn/tạo Brand; nhập Product short description.
- Trong Product data: Virtual/Downloadable chỉ dùng cho sản phẩm số — sản phẩm giày trong video là hàng vật lý nên không tick; nhập Regular price (ví dụ 799), Sale price, Tax 18%, Inventory và Shipping details; Publish, sản phẩm xuất hiện ở trang Shop. Có thể mở một sản phẩm mẫu có sẵn để xem cách người ta đã cài đặt rồi sao chép cách làm đó.
- Plugin HurryTimer (đồng hồ đếm ngược cho cửa hàng): cài đặt, Settings > Create Campaign, đặt tên (ví dụ "Mine"), chế độ Evergreen, Ends after 15 minutes, Restart when expired: Restart immediately, chọn WooCommerce, hiển thị trên trang sản phẩm ở vị trí Below price, Publish; shortcode [hurrytimer id="645"]. Trong video, đồng hồ lúc đầu chưa hiện đúng do cache — giảng viên xóa một campaign trùng đã tạo từ lần quay trước (lần quay cũ bị lỗi âm thanh), mở chế độ ẩn danh để kiểm tra và chờ vài phút.
- WPCode/Code Snippets: chèn code vào website, chủ yếu dùng mục Header and Footer — dán code (ví dụ code quảng cáo) vào phần Header, Body hoặc Footer rồi Save and Use.
- Contact Form 7: Contact > Edit form; form mẫu "Contact form 1" có shortcode [contact-form-7 id="37aac64" title="Contact form 1"], các trường: Your name [text* your-name], Your email [email* your-email], Subject [text* your-subject], Your message [textarea your-message] và nút Submit; các tab Form, Mail, Messages, Additional Settings để cấu hình theo nhu cầu.

## Bài 6 — Going Live! (28 phút)

- Mở đầu kiểm tra lại HurryTimer (sau vài giây đã hoạt động bình thường, xác nhận lỗi trước đó chỉ do cache) và Contact Form 7.
- Contact Form 7 chi tiết: Plugins > Installed Plugins > Contact Form 7 > Settings > Contact Form 1; Add New để tạo form mới — đặt tiêu đề rồi Save; sao chép shortcode. Tạo trang liên hệ mới: Pages > Add Page, dán shortcode vào rồi Publish (trong video đây là trang Contact thứ ba trên website demo). Cách khác trong Elementor: bấm +, thêm phần tử Shortcode, kéo thả vào trang, dán mã shortcode, Update/Publish rồi View Page. Lưu ý: đừng chọn template làm hỏng hiển thị của form; có thể chỉnh margin/kích thước (ví dụ 500 hoặc 200) — phải nhập đúng giá trị thì form mới hiển thị đẹp.
- Rà soát cuối khóa: giảng viên cho rằng đã bao quát phần lớn nội dung — thanh toán, marketing… Nếu cần thêm chức năng, Plugins > Add Plugin và tìm theo nhu cầu, ví dụ tìm "reCAPTCHA" sẽ thấy Advanced Google reCAPTCHA cùng nhiều lựa chọn khác; cài đặt, làm theo hướng dẫn và lấy key từ Google, không cần code, chỉ mất vài phút.
- Các plugin Featured/Popular được điểm lại: Elementor, WPForms, plugin migration/backup (UpdraftPlus), Site Kit by Google (theo dõi lưu lượng truy cập), Really Simple SSL (SSL), Wordfence (tường lửa).
- Cookie banner: cài plugin CookieYes, Activate, Settings > Customize Banner, xem trước banner (Banner Preview) rồi lưu — khách vào website sẽ thấy banner xin phép cookie; giảng viên nhấn mạnh đây là yêu cầu quan trọng theo quy định của Google/quyền riêng tư.
- Chat WhatsApp và live chat: (1) Joinchat — để khách nhắn WhatsApp/Telegram cho chủ website; cài và kích hoạt, nhập số WhatsApp muốn khách liên hệ. (2) Tawk.to — live chat; cài và kích hoạt, sau đó vào website tawk.to, đăng nhập hoặc tạo tài khoản miễn phí, Get Started để đăng ký, đăng nhập rồi Connect và Save Changes.
- Thêm danh sách sản phẩm nổi bật lên trang chủ: Home > Edit with Elementor, bấm + để thêm Flexbox, rồi + > Products > WooCommerce Product List/Products; danh sách sản phẩm hiển thị, chỉnh trong Content/Style/Advanced và đặt margin (ví dụ 50px). Ví dụ sản phẩm trong video: Anny Shoes ₹1.499,00 giảm còn ₹799,00; Urban Chic Ensemble ₹224,95; Weekend Wanderlust Wardrobe ₹119,95; Timeless Classic Collection ₹124,90–₹134,90; Bohemian Rhapsody Attire ₹145,50–₹155,50.
- Elementor Pro (bản trả phí): Elementor thường (miễn phí, đang dùng, phiên bản 3) và Elementor Pro (trả phí, nhiều tính năng hơn). Giảng viên cài bản Pro đã mua bằng Plugins > Add Plugin > Upload Plugin, tải file .zip lên rồi Activate; sau khi làm mới trang Elementor, các tính năng Pro xuất hiện (hiển thị sản phẩm dạng lưới đẹp hơn, thêm tùy chọn kiểu dáng và cài đặt). Một số tính năng trong Essential Addons cũng yêu cầu nâng cấp Pro nên không dùng được ở bản miễn phí.
- Kết khóa: giảng viên tổng kết rằng học viên đã học được nhiều nội dung hữu ích, mời bình luận nếu còn thiếu chủ đề hoặc gặp lỗi để được hỗ trợ.

## Mẹo lặp lại nhiều lần trong khóa

- Chỉ dùng một plugin cho mỗi chức năng; luôn cấu hình sau khi kích hoạt plugin.
- Thay đổi không hiện ngay thì kiểm tra cache/chế độ ẩn danh và chờ vài phút.
- Kiểm tra rating trước khi cài plugin/theme; dùng template có sẵn rồi tùy biến thay vì làm từ con số 0.
- Đặt Page Template "Elementor Full Width" cho đồng nhất.

## Hạn chế cần lưu ý

- Video dùng website demo bán thời trang/giày trên tên miền omrealestates.com với dữ liệu giả, giá tiền và thuế theo Ấn Độ (GST 18%, tiền rupee ₹) — khi áp dụng thực tế cần thay bằng thông tin, tiền tệ và thuế của mình.
- Một số đoạn giảng viên quay lại do lỗi âm thanh/cache nên nội dung Contact Form/HurryTimer bị lặp giữa bài 5 và bài 6.
- Tên một vài plugin/theme trong lời thoại nghe không rõ — chỉ ghi những tên đã xác nhận được trên màn hình hoặc trong lời thoại rõ ràng.

## Áp dụng vào công việc của Hoai

- Quy trình Astra + Starter Template + Elementor + WooCommerce có thể dùng để dựng nhanh website giới thiệu/bán hàng (ví dụ trang cho kênh, shop affiliate) mà không cần code — chỉ cần tên miền + hosting.
- Bộ plugin nền tảng (Yoast SEO, Wordfence, UpdraftPlus, Contact Form 7, LiteSpeed Cache, Really Simple SSL) là checklist khởi đầu cho bất kỳ site WordPress nào.
- Lưu ý khi áp dụng: thay thuế GST 18%/rupee bằng thuế và tiền tệ Việt Nam; dùng template miễn phí trước, chỉ mua Elementor Pro khi thực sự cần tính năng Pro.
