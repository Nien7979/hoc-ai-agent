# Loop Engineering: Build AI Agents That Run While You Sleep — Ghi chú học tập

- Giảng viên: Sawan Kumar — 3,8/5 (7 đánh giá), 31 bài, 1h55m, cập nhật 11/2026
- Link: https://www.udemy.com/course/loop-engineering-build-claude-chatgpt-ai-agents-that-run-while-sleep/
- Tài khoản học: lhnien95@gmail.com (Lê Niên)
- Tiến độ: **nội dung đã học đủ 31/31 bài** (đợt 62 ngày 24/11 ~18:29–18:47 bằng transcript chính thức). Lưu ý: video Udemy báo lỗi DRM ("Không thể phát video được bảo vệ này") trên trình duyệt này nên học bằng transcript; Udemy chỉ tự đánh dấu hoàn thành **0/31** — muốn lấy chứng chỉ Udemy thì phải xem lại đủ thời lượng video trên trình duyệt/thiết bị khác.
- Khái niệm cốt lõi: "loop engineering" — phần khó của công việc AI năm 2026 không còn là viết prompt mà là hệ thống quanh prompt: trigger (cái gì kích hoạt), checker (cái gì kiểm tra đầu ra), hành động khi kiểm tra thất bại và điều kiện dừng. Tên gọi xuất hiện từ tháng 6/2026 (Peter — OpenClaw: "stop prompting your agents, start designing the loops that prompt them"; Addy — kỹ sư Google — đặt tên cho thực hành này; Boris Cherny — Claude Code tại Anthropic).
- ⚠️ Các bước chỉ hiển thị trên màn hình video (lệnh cài đặt CLI, danh sách từ cấm đầy đủ, nội dung file test_analytics.py/analytics.py, schema validation chi tiết) không nằm trong transcript — cần mở lại video trên thiết bị khác để xem. Transcript bài 20 trùng khớp từng câu với bài 15 (khóa dùng lại cùng một bản ghi/video). Nhiều bài nhắc "Section 7" (capstone) và các bài tiếp theo (cách biết loop còn sống khi không theo dõi, nâng cấp checker lên true sub-agent, chọn model rẻ cho từng bước) nhưng chương trình đã xuất bản chỉ có 7 section (0–6), 31 bài, kết thúc ở bài Cost Control. Transcript do máy tạo (ASR) nên có lỗi nhận dạng: "Cloud Code"/"Chad GPT"/"N10"/"Paranthropic" lần lượt là Claude Code, ChatGPT, n8n, Anthropic.

## Section 0 — Welcome: Read Me First

### Bài 1 — What You'll Be Able to Do by Lecture 30

- Mục tiêu cuối khóa: thiết kế và triển khai các vòng lặp AI agent tự chạy khoảng 1 giờ qua đêm, hoàn thành việc thật mà không cần giám sát.
- Lộ trình: xây loop đầu tiên trong 15 phút bằng Claude Code; học 5 thành phần của mọi loop; học cách chọn task xứng đáng làm loop; học 5 pattern thực tế; triển khai loop chạy cả khi laptop đóng; capstone là tự xây, triển khai và bàn giao cho người không biết code.

### Bài 2 — Is This Course Right For You? (60-Second Test)

- Dành cho người đã prompt AI thường xuyên nhưng "đụng tường": phải chạy cùng một prompt 6–7 lần mới được một kết quả dùng được, thấy agent kẹt giữa chừng, hoặc nghe nói người ta chạy agent qua đêm mà không biết làm sao cho an toàn. Dành cho người dùng Claude Code, ChatGPT hoặc Claude trên trình duyệt; cho solo operator/founder nhỏ xây tool nội bộ; cho người đã làm automation có bước LLM trong Zapier/Make/script tự viết mà một nửa số lần chạy sai không dự đoán được.
- Không dành cho người chưa từng viết prompt; không phải khóa nghiên cứu kiến trúc agent hay so sánh LangGraph vs CrewAI — đây là khóa thực hành ở quy mô single-operator.
- Mọi demo dùng Claude Code; kiến thức 5 thành phần độc lập với công cụ, áp dụng tương tự cho Claude Code, n8n, LangGraph hay Python thuần.
- Yêu cầu: Claude Code cần gói Anthropic trả phí (Pro, Max, Team hoặc Enterprise), gói miễn phí không có quyền dùng Claude Code — đây là thứ trả phí duy nhất khóa học cần; Section 6 dạy đặt trần chi tiêu cứng mà Claude Code tự thực thi.

### Bài 3 — Your Complete Roadmap in One Slide

- Section 1 — loop đầu tiên trong 15 phút. Section 2 — 5 thành phần của mọi loop (Contract, Actor, Checker, Retry, Stopper). Section 3 — xây một loop thật từ đầu đến cuối trong 5 bài, mỗi bài thêm đúng một thành phần theo thứ tự Contract → Actor → Checker → Retry → Stopper. Section 4 — khi nào nên dùng loop (3 câu hỏi quyết định). Section 5 — 5 pattern hoàn chỉnh ở 5 lĩnh vực: content repurposing, code review, trích xuất dữ liệu, giám sát và nghiên cứu. Section 6 — vận hành loop không giám sát (chi phí, cách biết loop còn sống, loop nên "sống" ở đâu khi đóng laptop, cách xây checker thật sự không tự đóng dấu đạt cho chính mình). Section 7 (capstone, không có trong bản phát hành hiện tại) — chọn task thật, xây toàn bộ, triển khai và bàn giao cho người không biết code.

### Bài 4 — Setup: Claude Code + n8n in 15 Minutes

- Bài thực hành "chạy thử một loop thu nhỏ": mở Claude (app desktop hoặc trình duyệt), dán prompt yêu cầu viết một câu mô tả khóa học, rồi tự kiểm tra câu đó theo 3 quy tắc (contract): dưới 15 từ, không tính từ marketing, nêu một kết quả cụ thể; nếu vi phạm thì viết lại và kiểm tra lại, lặp đến khi đạt.
- Đó là loop thu nhỏ trong một lượt: model vừa là actor vừa là checker, việc viết lại là retry, dừng khi đạt là stopper; 3 quy tắc chính là contract.
- Lưu ý: model đồng thời làm actor và checker là một vấn đề (checker có thể tự "đóng dấu đạt" cho chính mình) — khóa học xử lý kỹ ở các bài sau.

### Bài 5 — My Promise + Your Commitment

- 5 điều để học hiệu quả nhất: (1) Tải "loop anatomy worksheet" đính kèm ở bài cuối Section 2 — bảng 5 ô trống tương ứng 5 thành phần; mỗi khi gặp một công cụ agent mới, điền bảng này trước khi làm gì khác. (2) Làm bài tập Q&A cuối mỗi section: đăng một contract, một transcript, một verdict — mỗi cái chỉ mất khoảng 2 phút. (3) Hai bài tuyệt đối không bỏ qua: bài về stopper (Section 3) và bài về chi phí (Section 6, bài 1). (4) Capstone chính là portfolio: chọn việc thật sự quan trọng, khi xong quay 60 giây video loop đang chạy. (5) 5 thành phần ổn định vì chúng xuất phát từ bản chất vòng lặp chứ không từ sản phẩm nào; demo có thể lỗi thời, gặp thì đăng Q&A.
- Loop thay đổi tuần làm việc của bạn không phải những loop ấn tượng, mà là những việc nhàm chán 30 phút mỗi sáng giờ tự chạy.

### Bài 6 — Quick Win & 2000+ AI Resources

- 90% người mua khóa học online không bao giờ hoàn thành. Quick win: sau mỗi section, dừng lại, chọn một thứ vừa học, dùng nó, xây nó, thử nó — đó mới là cách kiến thức "ngấm".
- Tài nguyên miễn phí kèm khóa học — "AI vault" (kho Notion) với hơn 2.000 tài sản: hơn 1.000 prompt AI, 400+ SOP và checklist, 400+ swipe file và template, hơn 200 công cụ/stack/automation; truy cập miễn phí, không cần đăng ký, bấm link trong mục Resources của khóa học.

### Bài 7 — A Small Request

- Review cụ thể, trung thực đáng giá gấp 10 lần một cú bấm đánh giá nhanh. Cách Udemy tính rating khác các nền tảng khác: từ 4.5 trở lên khóa mới được nền tảng coi là mạnh. Nếu có gì chưa ổn, đăng vào ô Q&A — giảng viên muốn sửa vấn đề hơn là để học viên rời đi.

## Section 1 — Your First Loop in 15 Minutes (11 phút, 4 bài)

### Bài 8 — The 60-Second Story: What Boris Cherny Actually…

- Đầu tháng 6/2026, ba người làm agent cùng nói một điều trong cùng một tuần: 7/6 Peter (OpenClaw) viết "Đừng prompt agent của bạn nữa, hãy thiết kế những vòng lặp prompt chúng"; 8/6 Addy (Google) đăng bài luận đặt tên cho thực hành này; cùng tuần Boris Cherny (Claude Code, Anthropic) được trích dẫn rằng anh không còn prompt Claude nữa, anh thiết kế các vòng lặp làm việc đó; 10 ngày sau Forbes đăng bài về chủ đề này.
- Điểm rút ra: bức tường hiện nay không còn là prompt, mà là thứ bao quanh prompt: cái gì kích hoạt nó, cái gì kiểm tra, cái gì thử lại và cái gì dừng nó.

### Bài 9 — Install the Two Tools — Copy-Paste Setup

- Cách cài dễ nhất: ứng dụng desktop, không cần terminal — vào claude.com, tải app desktop (macOS, Windows, Linux), chạy bộ cài đặt, mở app, đăng nhập, bấm tab "Code" ở giữa phía trên. Ngoài ra có bản command line (CLI) cho macOS/Linux/WSL; app desktop và CLI chạy cùng một engine.
- Claude Code yêu cầu gói Anthropic trả phí; dấu hiệu vẫn ở gói miễn phí: bấm tab Code mà hệ thống yêu cầu nâng cấp tài khoản.
- Lưu ý: tiêu đề bài nói "Two Tools" nhưng transcript chỉ hướng dẫn Claude Code; phần cài n8n không nằm trong lời thoại.

### Bài 10 — Run Your First /loop Live (Mirror My Screen)

- Chạy loop tự động đầu tiên thật sự trong khoảng 5 phút: mở Claude Code (bản demo trong video dùng ChatGPT để chứng minh phương pháp chạy được trên mọi nền tảng), dán một prompt duy nhất rồi rời bàn phím.
- Prompt mẫu: lặp lại việc viết tagline cho khóa "loop engineering" với contract: tổng cộng dưới 45 ký tự; phải chứa chính xác cụm "loop engineering"; phải nêu một kết quả cụ thể người đọc nhận được; không được dùng một số từ cấm.
- Hai điểm quan trọng: (1) Không đặt khoảng thời gian — "self-paced": model tự chọn độ trễ giữa các lần lặp, từ vài giây đến khoảng một phút–một giờ. (2) Dòng cuối của prompt quy định điều kiện dừng: ở chế độ self-paced, model tự kết thúc loop khi task xong; nếu không có hướng dẫn đó, loop sẽ chạy đến khi người dùng ngắt hoặc đến hạn 7 ngày (seven-day expiry).
- Diễn biến demo: lần lặp 1 thất bại — 47 ký tự (vượt 45); lần lặp 2 model cắt gọn còn 32 ký tự, chứa cụm từ yêu cầu, không từ cấm — mọi quy tắc đều đạt; lần lặp 3 giữ nguyên 32 ký tự và cho ra kết quả cuối cùng.
- Xử lý sự cố: nếu sau 8 lần lặp loop vẫn chạy, bấm Escape để xóa lần lặp đang chờ và dừng sạch, nới lỏng một chút (ví dụ 50 ký tự thay vì 45) rồi chạy lại; loop không hội tụ là một failure mode thật.

### Bài 11 — What Just Happened? Your First Loop, Annotated

- Phân tích 5 thành phần ngay trên loop vừa chạy: (1) Contract — 4 quy tắc ở đầu prompt; contract là thứ loop đang cố chứng minh là đúng, không phải mục tiêu. (2) Actor — thứ thực hiện công việc (ở đây là Claude viết tagline); không nhất thiết phải là model — có thể là script, API call hay build step. (3) Checker — thứ chấm điểm: ở đây là bước đếm ký tự và kiểm tra các quy tắc; lưu ý checker ở đây chính là cùng một model với actor (tự chấm bài tập của mình) — ở quy mô nhỏ thì chạy được, ở quy mô lớn hơn là vấn đề thật. (4) Retry — nếu quy tắc nào không đạt thì chỉ rõ quy tắc đó và lặp lại. (5) Stopper — nếu mọi quy tắc đạt thì in kết quả.
- Toàn bộ công cụ chẩn đoán chỉ là: contract, actor, checker, retry, stopper — mọi loop đều kiểm tra bằng 5 thành phần này; có cái mạnh, có cái yếu, có cái thiếu hẳn.

## Section 2 — Anatomy: The 5 Parts of Every Working Loop (18 phút, 5 bài)

### Bài 12 — The Contract — What the Loop Is Trying to Prove

- Lý do lớn nhất khiến loop agent thất bại là mục tiêu được viết như một điều ước chứ không phải một contract. "Write a good headline" là điều ước — không ai kiểm chứng được "good"; còn "Under 60 characters, no weasel words, promises a concrete outcome" là một contract — 3 thuộc tính có thể kiểm chứng, mỗi thuộc tính trả lời được bằng có/không.
- Ba thuộc tính của một contract tốt: (1) Atomic — mỗi quy tắc chỉ kiểm tra đúng một thứ; "dưới 60 ký tự và dưới 8 từ" là hai quy tắc giả làm một. (2) Testable — mọi quy tắc phải trả lời được bằng có/không bởi một checker nào đó; nếu quy tắc cần "người nếm" để diễn giải thì đó chưa phải quy tắc, mà là sở thích. (3) Falsifiable — quy tắc không bao giờ có thể sai, ví dụ "nghe tự nhiên", thì không phải quy tắc mà là trang trí; mỗi quy tắc nên có một failure mode cụ thể mà bạn gọi tên được.
- Ví dụ contract tốt cho loop soạn thư trả lời hỗ trợ khách hàng (5 quy tắc): dưới 100 từ, xưng tên khách hàng bằng tên riêng, diễn đạt lại vấn đề trong một câu, kết thúc bằng bước tiếp theo rõ ràng, không dùng các cụm "per my last email" hay "as previously mentioned".
- Loop với điều ước thì quay mãi; contract thiếu 3 thuộc tính trên biến loop thành máy đánh bạc (slot machine) — cứ ra kết quả rồi xem mình thích hay không, đó không phải loop engineering mà là "slot engineering".

### Bài 13 — The Actor — Who Does the Work

- Actor không nhất thiết phải là LLM: có thể là LLM viết text/code, một script chạy build và trả về pass/fail, một API call trả về JSON, một subprocess scrape một trang web, hoặc một con người — mọi loop có bước "chờ con người phê duyệt" đều có một actor là người.
- Ba câu hỏi để chọn đúng actor: (1) Đầu ra là generative (sáng tạo) hay mechanical (cơ học)? Cần thứ mới mẻ thì actor thường là LLM; cần tra cứu hay biến đổi thì actor là deterministic — script hoặc API. (2) Một lượt chạy của actor tốn bao nhiêu? LLM call tốn tiền và mất vài giây; script call gần như miễn phí và chỉ mất mili giây — khi loop lặp 50 lần thì chênh lệch này không còn nhỏ. (3) Actor có tạo ra thứ mà lần lặp tiếp theo có thể xây tiếp lên không? Đầu ra phải đọc được bởi lần lặp sau: text thì dễ, JSON có cấu trúc thì dễ, còn ảnh chụp màn hình không có OCR là ngõ cụt.
- Hai lỗi actor thường gặp: dùng LLM cho việc script làm được (parse CSV: LLM làm được "đại khái", script làm hoàn hảo trong một dòng lệnh); và dùng script cho việc cần óc phán đoán (quyết định khiếu nại của khách hàng là tức giận hay thất vọng, regex không làm được).
- Loop tốt nhất trộn nhiều actor: LLM để tạo nội dung, script để kiểm tra độ dài, LLM để kiểm tra giọng văn, script để ghi log kết quả.

### Bài 14 — The Checker — Who Grades the Actor

- Checker là thành phần có đòn bẩy cao nhất trong toàn bộ loop: checker yếu thì loop yếu; actor giỏi đến đâu, contract chặt đến đâu cũng vô nghĩa nếu checker cứ "đóng dấu đạt" cho bất cứ thứ gì actor đưa ra — loop sẽ xuất xưởng rác.
- Hai mẫu checker: (1) Checker rẻ (cheap checkers) — xác định (deterministic), nhanh và rẻ: kiểm tra độ dài, regex, JSON schema validator, unit test, type check — tuyến phòng thủ đầu tiên, mọi quy tắc atomic trong contract nên được ép bằng checker rẻ nếu có thể. (2) Checker đắt (expensive checkers) — LLM-as-a-judge: một LLM thứ hai đọc đầu ra của actor và chấm theo contract; xử lý được các quy tắc kháng kiểm tra cơ học: giọng văn (tone), độ chính xác, "có thực sự trả lời câu hỏi không?".
- Quy tắc ngón tay cái: rẻ trước, đắt sau (cheap first, expensive second) — kiểm tra nào làm được bằng regex thì làm bằng regex; chỉ leo thang lên LLM-as-judge cho những quy tắc mơ hồ mà script thật sự không chạm tới được.
- Cái bẫy self-check: cùng một model vừa viết vừa kiểm tra có xu hướng nói "đạt" — không phải vì nó không trung thực, mà vì lý luận tạo ra bản nháp cũng là lý luận chấm bản nháp. Cách sửa: tách riêng — actor soạn thảo, một checker instance riêng (cùng loại model nhưng là cuộc hội thoại mới, không có ký ức về lượt soạn thảo) chấm theo contract.

### Bài 15 — The Retry — What Happens When the Checker Says No

- Vấn đề: checker vừa nói chính xác cái gì hỏng mà loop không làm gì với thông tin đó — chỉ báo verdict rồi dừng; đó là loop mà người ta bỏ sau hai tuần: xây checker tốt nhưng quên khép kín vòng phản hồi (feedback loop).
- Cách sửa: cùng model, cùng contract, chỉ một thay đổi cấu trúc — actor giờ "viết hoặc sửa lại dựa trên lý do thất bại của lần lặp trước" thay vì "viết một bản nháp".
- Demo trên ChatGPT với prompt "iterate on a customer support reply" (dưới 80 từ, kèm các quy tắc contract): lần lặp 1 — actor soạn nháp, cheap check (48 từ) + kiểm tra LLM: FAIL quy tắc 5 vì chứa cụm cấm "We apologize for any inconvenience."; lần lặp 2 — actor sửa cụm cấm, kiểm tra lại FAIL quy tắc 4 (phần kết không nói rõ khách hàng phải làm gì tiếp); lần lặp 3 — actor bổ sung bước tiếp theo, mọi kiểm tra pass, ra bản cuối.
- Điểm mấu chốt: không phải model thông minh hơn giữa lần 1 và lần 3, mà là retry đã đưa lý do thất bại cụ thể trở lại vào context của lần lặp sau — "failure reasons in, targeted revision out".
- Phân biệt naive retry (loop maxing): chạy lại cùng prompt và hy vọng kết quả khác — giả định lặp vô hạn cuối cùng sẽ ra đáp án đúng — không phải vậy, nó sẽ cho ra cùng những lỗi cũ chỉ khác từ ngữ. Retry không có feedback = loop maxing; retry có feedback = đang xây dựng thật.

### Bài 16 — The Stopper — How the Loop Knows It's Done

- Mọi loop hoạt động cần ba stopper (belt, suspenders và một backup belt). Stopper 1 — dừng khi thành công (stop on success): checker nói contract đã đạt → loop kết thúc. Stopper 2 — dừng khi hết ngân sách (stop on budget): loop đã tốn quá nhiều — quá nhiều token, quá nhiều đô la, quá nhiều lần lặp, quá nhiều thời gian; hành động: dừng lại, ghi log dữ liệu cuối cùng, trả về một lỗi mà hệ thống bên ngoài bắt được. Stopper 3 — dừng khi con người can thiệp (stop on human interrupt): phím Escape — tài liệu Anthropic ghi rõ bấm Escape trong lúc loop đang chờ giữa các lần lặp sẽ xóa lần đánh thức đang chờ (pending wake-up) và kết thúc loop sạch sẽ.
- Lỗi production phổ biến nhất ở loop là thiếu một trong ba: chỉ có success — contract bất khả thi gây runaway (chạy mất kiểm soát); chỉ có budget — loop thành công vẫn tiếp tục tốn tiền sau khi đã thắng; chỉ có human — phải ngồi trông loop, phá hỏng toàn bộ ý nghĩa.
- Best practice: gắn cả ba: success kết thúc khi mọi việc suôn sẻ, budget bắt các lỗi, human bắt các bất ngờ.

## Section 3 — Building a Real Loop End-to-End (27 phút, 5 bài)

Task thực hành xuyên suốt Section 3: trả lời email của Sara — "Hi, I noticed my invoice from you this month got charged twice. Same amount, same day, both went through. Can you check what happened and refund the extra one? Thanks, Sara."

### Bài 17 — Write the Contract Live (3 Minutes, No Slides)

- Contract 5 quy tắc cho thư trả lời Sara: (1) dưới 80 từ; (2) chứa tên "Sara"; (3) diễn đạt lại vấn đề cụ thể — khoản phí bị trùng — trong một câu duy nhất; (4) kết thúc bằng bước tiếp theo rõ ràng, cụ thể mà Sara có thể thực hiện; (5) không chứa các cụm: "per my last email", "as previously mentioned", "kindly please find attached", "we apologize for any inconvenience".
- Vì sao chọn 5 quy tắc này: quy tắc 1 — thư hỗ trợ thường bị đọc lướt trên điện thoại; testable — Python đếm được số từ. Quy tắc 2 — thư không dùng tên khách hàng nghe như thư mẫu; testable — Python tìm chuỗi "Sara". Quy tắc 3 — nếu thư không làm điều này, Sara sẽ không biết bạn thực sự đã đọc tin nhắn của cô ấy; quy tắc fuzzy — giao cho LLM judge. Quy tắc 4 — bước tiếp theo cụ thể, không phải "we will look into it"; cũng fuzzy, cũng giao cho judge. Quy tắc 5 — mỗi cụm đều làm thư nghe như bot; testable — Python tìm từng chuỗi.
- Tỉ lệ 3 kiểm tra rẻ + 2 kiểm tra judge chính là tỉ lệ nên nhắm tới. Contract là thành phần có đòn bẩy cao nhất trong toàn bộ loop.

### Bài 18 — Add the Actor — Watch It Fail on Purpose

- Thí nghiệm: đưa cho model một contract mà không có cơ chế thực thi (enforcement) và xem điều gì xảy ra. Model không "gian lận" — nó chỉ tối ưu cho việc trông có vẻ đúng (looking correct), khác với thực sự đúng (being correct).
- Kết quả bản nháp Claude: "Hi, Sarah. We have received your report of a duplicate charge, same amount, processed twice on the same day. We are investigating now and will confirm the refund within one business day. To speed this up, reply with your invoice number and we'll process it immediately." — kiểm tra thủ công: 47 từ (đạt), chứa "Sarah" (đạt), diễn đạt lại vấn đề (đạt), bước tiếp theo rõ ràng (đạt), không cụm bị cấm (đạt).
- Kết luận: actor có năng lực — nó làm mọi thứ cần làm vì task khá dễ; nhưng mọi kiểm tra vừa rồi đều làm thủ công — chúng ta không biết liệu nó đã làm đúng hay chưa. Actor là actor, không phải checker: actor không có checker giống như một thực tập sinh tài năng mà không ai review. Các lỗi không ngẫu nhiên — chúng tập trung quanh các quy tắc fuzzy, những quy tắc script không kiểm tra được, và đó chính là chỗ judge thuộc về.

### Bài 19 — Add the Checker — Cheap Check First, LLM Judge Second

- Vấn đề: không có checker, bất cứ thứ gì actor làm cũng sẽ đến tay Sara và cô ấy sẽ phát hiện ra trước bạn. Mọi câu chuyện "AI tạo ra rác" mà bạn từng đọc đều là đúng khoảnh khắc này: actor nói dối, checker không tồn tại, và khách hàng phát hiện ra.
- Xây hai checker theo đúng thứ tự: cheap check trước, judge sau; chưa có retry, chỉ có verdict. Prompt mới: "You are drafting a customer support reply and then checking it against a contract… Step one, write the draft. Step two, cheap check — Python one liner."
- Kết quả chạy: Step 1: bản nháp xong. Step 2 — cheap check: words = 53, has Sara = true, forbidden = none. Step 3 — judge check với khung đọc đối kháng (adversarial read): "I did not write this, I am looking to fail it." Quy tắc 3 (diễn đạt lại vấn đề trong một câu duy nhất): bản nháp nêu "duplicate charge, the same amount was processed twice on the same day" — đủ cụ thể → Judge R3 = pass. Quy tắc 4 (bước tiếp theo cụ thể mà Sara thực hiện được): "reply with your invoice number" → Judge R4 = pass. Step 4 — verdict tổng thể: overall pass.
- Quy tắc thứ tự (ordering rule): cheap trước, judge sau — nếu cheap check fail thì bỏ qua judge, tiết kiệm một LLM call trên mỗi lần lặp mà Python đã bắt lỗi trước.
- Lưu ý: judge trong prompt này cùng loại model với actor; hướng dẫn "fresh mindset" chỉ là sự tách biệt mềm (soft separation), không phải sub-agent thật. Section 6 sẽ nâng cấp lên true sub-agent với context riêng.
- Hạn chế hiện tại: prompt mới chỉ báo lỗi rồi dừng, chưa có lặp lại (iteration). Bài tiếp theo sẽ bọc toàn bộ trong /loop và thêm retry.

### Bài 20 — Add the Retry — Feed Failure Back In, Watch Converge

- Gắn retry vào loop đã có contract + actor + checker: thay đổi cấu trúc duy nhất là prompt có hướng dẫn mới ở bước 1 — actor giờ "viết hoặc sửa lại dựa trên lý do thất bại của lần lặp trước".
- Demo trên ChatGPT: lần lặp 1 — FAIL quy tắc 5 (chứa cụm cấm "We apologize for any inconvenience."); lần lặp 2 — actor sửa cụm cấm, FAIL quy tắc 4 (phần kết không nói rõ khách hàng phải làm gì tiếp); lần lặp 3 — bổ sung bước tiếp theo, mọi kiểm tra pass, ra bản cuối.
- Lưu ý: transcript chính thức của bài 20 trùng khớp từng câu với bài 15 (cùng bản ghi/video được dùng lại — bài 15 giải thích khái niệm retry, bài 20 là bước gắn retry vào loop trong Section 3).

### Bài 21 — Add the Stopper — Let It Run Unsupervised to F…

- Chỉ cần một contract có một quy tắc bất khả thi là bạn tỉnh dậy với hóa đơn API 200 đô la mà không có đầu ra — loop cứ chạy vì bạn chưa bao giờ bảo nó khi nào dừng; loop không có stopper là một "runaway" (chạy mất kiểm soát).
- Gắn cả ba stopper vào cùng loop: (1) theo dõi số lần lặp (iteration count); (2) nếu loop chạm 6 lần lặp mà chưa thành công thì tự hard stop và in ra trạng thái cuối cùng.
- Cấu trúc prompt: sau mỗi lần lặp, theo dõi số lần lặp và in nó ra ở đầu lần lặp. Sau khi soạn nháp hoặc sửa lại dựa trên lý do thất bại trước đó (nếu có): chạy cheap check rồi judge check; nếu judge fail thì ghi log và nhảy sang lần lặp tiếp theo. Nếu mọi kiểm tra đều pass: in "final" kèm theo thư trả lời và dừng loop. Nếu số lần lặp đạt 6 mà chưa thành công: in "stopped, iteration cap hit" kèm trạng thái cuối cùng và dừng loop.
- Giảng viên thừa nhận không thực sự demo được stopper hoạt động trong bài này vì lần lặp của anh không vượt quá 3–5 lần; ý tưởng sẽ được thấy rõ ở các section sau với prompt/task phức tạp hơn.
- Payoff: loop vừa xem đã hoàn chỉnh — nhưng thực ra chưa thực sự dùng đến retry và stopper vì đã có đáp án đúng ngay lần 1–3; nếu gặp tình huống phức tạp phải dùng đến stopper, không có nó loop sẽ chạy vô hạn số lần gọi API.
- Kết thúc Section 3: bạn đã xây gần như trọn vẹn một loop và thấy mọi thành phần ráp lại với nhau. Bài tiếp theo lùi lại một bước và hỏi: khi nào thực sự nên dùng loop? Vì trong ví dụ của giảng viên, thực ra không cần loop — đã có đáp án đúng ngay lần đầu.

## Section 4 — When to Reach for a Loop (16 phút, 4 bài)

### Bài 22 — The Three Questions Rule (5 phút)

- Cái bẫy: ai học xong section trước cũng muốn loop mọi thứ; mỗi tuần giảng viên đều thấy người ta xây loop cho task mà một prompt đơn giản xử lý được trong 5 giây — rồi tốn 3 giờ debug vì sao loop không hội tụ.
- 3 câu hỏi (viết vào file loop decision.md trong Claude Code, bắt đầu bằng "Should I build a loop for this task?"): Câu 1 — Is it iterative? (Có tính lặp không?) Việc tạo ra đầu ra có tự nhiên bao gồm thử, kiểm tra và sửa lại không? Câu 2 — Is it verifiable? (Có kiểm chứng được không?) Có tạo được contract cho đầu ra không? Nếu câu trả lời là "tôi biết khi tôi thấy nó" (I know it when I see it) thì task không verifiable. Câu 3 — Is it long horizon or high frequency? (Dài hơi hay tần suất cao?) Task có tốn hơn vài giây mỗi lần chạy không? Hoặc bạn có làm nó nhiều lần mỗi tuần không?
- Quy tắc quyết định: cả 3 đều yes → xây loop. Câu 1 + câu 2 yes nhưng không có câu 3 → smart prompt với self-check. Câu 1 + câu 3 yes nhưng không có câu 2 → đừng loop vội; loop không verifiable sẽ loop max — hãy làm cho nó verifiable trước. Câu 2 + câu 3 yes nhưng không có câu 1 → lên lịch một lần (schedule one shot), không phải loop. Chỉ một yes trở xuống → đừng tự động hóa.
- Cái bẫy nằm ở câu 3: xây một loop tốn tối thiểu 1 giờ (contract, checker, retry, stopper, testing); nếu chỉ làm task đó một lần thì giờ đó lãng phí; nếu làm 20 lần/tuần thì loop hoàn vốn ngay ngày đầu.

### Bài 23 — 3 Tasks That ARE Loops — Live Decisions (5 phút)

- Ví dụ 1 — Overnight PR triage (đánh giá pull request qua đêm): review các PR mới mỗi giờ, bình luận về các vấn đề hiển nhiên, gắn cờ những cái cần con người chú ý. Q1 iterative? Yes. Q2 verifiable? Yes — contract: không có CI nào fail, có test, không động vào file bảo mật, comment dưới 300 từ. Q3? Yes — chạy mỗi giờ, không giám sát. Verdict: strong loop — làm tay tốn 1 giờ/ngày, làm loop tốn 0 phút/ngày.
- Ví dụ 2 — Báo cáo nghiên cứu đối thủ hàng tuần: mỗi sáng thứ Hai, xuất một bản briefing về những gì đối thủ đã tung ra tuần trước, có trích dẫn, dưới 500 từ, 3 section. Q1 yes, Q2 yes (contract: dưới 500 từ, ít nhất 5 trích dẫn kèm ngày, 3 section — thay đổi sản phẩm, thay đổi giá, thay đổi tuyển dụng), Q3 yes (30 phút nghiên cứu chạy hàng tuần). Verdict: strong loop.
- Ví dụ 3 — Tạo biến thể nội dung: lấy một bài blog, tạo 20 biến thể short-form cho LinkedIn, Twitter, Instagram, Carousels; mỗi biến thể tuân thủ quy tắc nền tảng. Q1 yes, Q2 yes (contract theo từng nền tảng: giới hạn ký tự, số lượng hashtag, brand voice), Q3 yes (xuất bản hàng tuần, 20 biến thể mỗi tuần). Verdict: strong loop.
- Kết luận: ba lĩnh vực hoàn toàn khác nhau (code, nghiên cứu, nội dung), ba loop mạnh, cùng một pattern: iterative, verifiable, long horizon hoặc frequent.

### Bài 24 — 3 Tasks That Are NOT Loops — Where Loops Actively Hurt (4 phút)

- Anti-example 1 — Viết một chương sách: Q1 iterative? Yes. Q2 verifiable? No — không có contract cho một "chương sách hay"; điểm readability chỉ là proxy. Q3? Long horizon nhưng low frequency — cả đời chỉ viết 20 chương. Verdict: not a loop — dùng chat với human review. "No" ở verification là điểm chí mạng: loop không tự kiểm chứng được công việc của mình thì không có điều kiện dừng — hoặc chạy mãi hoặc hội tụ về rác.
- Anti-example 2 — Sửa bug nghiêm trọng hôm nay (production sập vì một bug trong payment flow): Q1 yes, Q2 yes (pass integration test, pass monitoring, hết cảnh báo), Q3? No — chỉ một bug hôm nay, high stakes. Verdict: not a loop — dùng smart prompt trong Claude Code với human oversight. Công việc quan trọng (critical work) thuộc về chat, không bao giờ thuộc về background loop. Stakes matter: loop dành cho công việc lặp lại, rủi ro thấp đến trung bình, ở quy mô lớn.
- Anti-example 3 — Chọn ý tưởng startup nào để theo đuổi (5 ý tưởng, chọn một để làm trong 12 tháng tới): Q1 yes, Q2? No — không có contract nào cho "ý tưởng đúng"; đây là quyết định trong điều kiện không chắc chắn. Q3? Dài hơi nhưng không bao giờ thường xuyên. Verdict: not a loop — đừng tự động hóa; nói chuyện với con người, suy ngẫm rồi quyết định.
- Kết luận: bất kỳ một "no" nào cũng phá vỡ trường hợp dùng loop. "No" ở verification là tín hiệu lớn nhất. Dùng đúng công cụ: chat cho công việc sáng tạo, smart prompt cho việc high stakes, không dùng gì cả cho những quyết định thuần con người.

### Bài 25 — Your Call: Apply the Rule to 3 of Your Own Tasks (3 phút)

- Bài tập thực hành: viết ra 3 task bạn thực sự làm ở công việc — 3 việc bạn sẽ làm trong tuần này hoặc tuần sau; phân tích bằng 3 câu hỏi kèm verdict cho mỗi task; đăng lên Q&A.
- Giảng viên làm mẫu với task "daily trading algo parameter tuned" — mỗi sáng kiểm tra hiệu suất qua đêm của trading algo, điều chỉnh tham số nếu drawdown vượt ngưỡng, ghi log thay đổi kèm lý do. Q1 yes, Q2 yes (contract: tham số mới nằm trong hard risk limits, backtest với 30 ngày gần nhất cho thấy cải thiện hoặc tệ nhất là không suy giảm, thay đổi được ghi log kèm lý do), Q3 yes (mỗi ngày 20 phút). Verdict: strong loop — giảng viên đã xây loop này quý trước và nó tiết kiệm cho anh một giờ mỗi ngày.

## Section 5 — Loops in the Wild: 5 Steal-and-Adapt Patterns (23 phút, 5 bài)

### Bài 26 — Pattern 1 — Content Repurpose Loop (Blog → Twe…)

- Task: xuất bản một bài blog mỗi tuần; cắt nó thành 15–20 bài short-form cho LinkedIn, X và Instagram — làm tay mất 2 giờ và đến biến thể thứ 8 thì chỉ còn đang diễn đạt lại biến thể thứ 3.
- Contract: "Generate a short form social variant from a source post. Source post is this. Contract: when 15 accepted variants exist, print final followed by all 15 numbered and then stop."
- Thực hành: lấy bài gốc từ savankumar.com (blog của giảng viên), dán lệnh loop vào Claude, chọn Sonnet (nhanh hơn), bấm Enter; loop chạy ở chế độ self-paced dynamic; nó fetch bài gốc từ web rồi chạy vòng lặp tạo biến thể.
- Diễn biến: attempt 1 — angle "AI is free" — accepted; variant 2 — 166 ký tự, khác với variant 1, là "misconception correction" — accepted; attempt 3 — accepted; variant 4–15 — mỗi lần đều re-check không trùng lặp angle chính; hoàn tất, in final 15 biến thể. Kết quả: 15 biến thể được chấp nhận, mỗi cái dưới 220 ký tự, đứng độc lập, bao phủ các angle khác nhau (cost, surprise, seal vs license, track market, solo operator pass, free zone vs mainland pricing…).
- Pattern tổng quát: bất cứ task nào "generate N thứ khác nhau" — việc kiểm tra mỗi output mới với các output đã được chấp nhận trước đó chính là thứ biến nó thành loop thay vì prompt; không có bước đó, bạn nhận 15 cách diễn đạt lại của cùng một ý; có nó, bạn nhận 15 angle khác nhau.
- Áp dụng cho: social variants, ad copy, test email subject lines, product descriptions, interview questions, quiz items — bất cứ đâu cần số lượng và sự đa dạng.

### Bài 27 — Pattern 2 — Code Review Loop (File → Triaged I…

- Vấn đề: dán file chứa bug vào chat và hỏi review thì sẽ nhận một danh sách vấn đề nghe có vẻ hợp lý — một số thật, một số bịa ra, không cái nào được kiểm chứng, không gì thực sự chạy.
- Chuẩn bị: một file analytics.py có 3 bug cố ý và file test test_analytics.py bắt được chúng; model chưa từng thấy cả hai file.
- Lệnh /loop: "Fix the failing tests in this project. Each iteration, run the test suit[e]. Print the exact pass fail counts. If all tests pass, print final, all tests [green] and stop the loop. If tests fail, read the first failing test and the code it exercises. Actor, make the minimal changes that fixes that one test. Do not refactor, do not fix multiple things at once. Rerun the test, print the new counts. … iteration cap is 10. If tests still fail at iteration 10, print stopped, cap hit with the remaining failures."
- Diễn biến: chạy test ban đầu: Pass 8, Fail 4. Iteration 1: sửa lỗi "top orders" — thứ hạng (rank) bị lệch 1 → Pass 10, Fail 2. Iteration 2: sửa "average order value" — thiếu guard cho danh sách rỗng; thêm empty-list guard trả về 0 → Pass 11, Fail 1. Sau đó: Pass 12, Fail 0 — "final, all test green".
- Kết luận: khi checker của bạn có thể là một test suite thật, hãy dùng test suite thật — đó là checker rẻ nhất và trung thực nhất tồn tại: nó không có ý kiến, không đóng dấu đạt, không thể bị thuyết phục để pass một thứ hỏng.
- Áp dụng cho: sửa bug, xác minh refactor, migration scripts, nâng cấp dependency — bất cứ thứ gì có test. Nếu codebase của bạn không có test, pattern này chính là lý do để viết test.

### Bài 28 — Pattern 3 — Data Extraction Loop (Unstructured…

- Task: 14 hóa đơn (hoặc 100 email khách hàng, 300 phản hồi khảo sát) cần trở thành dữ liệu có cấu trúc. Một prompt duy nhất sẽ cho ra thứ trông đúng nhưng âm thầm sai ở 6 chỗ: ngày tháng parse theo định dạng Mỹ thay vì châu Âu, trường thiếu bị điền lặng lẽ bằng một giá trị nghe có vẻ hợp lý.
- File đầu vào: 8 hóa đơn lộn xộn (record 1–8) — lỗi đánh máy (typos), định dạng không nhất quán, vài record thiếu trường — và một validation schema đi kèm.
- Lệnh /loop: "Extract structured records from the messy input files, schema per record. Each iteration, take the next unprocessed record from the input file; actor, extract the fields into the schema. Validation check: if invalid because a field is missing or genuinely ambiguous and the source — do not guess — move the record to a needs human list with the specific reason and continue. If invalid because of a fixable format issue, fix and revalidate. When all records are processed, print final with the count of valid records and full needs human list."
- Kết quả cuối: 5 record hợp lệ (valid), 3 record cần con người review (records 4, 6 và 7) — những gì sửa được tự động đã được sửa; những gì cần review thì không đoán mò.
- Quy tắc sống còn của extraction loop: never guess a missing value — không bao giờ đoán giá trị còn thiếu, mà gắn cờ cho con người xử lý thay thế. Một loop trích xuất 90% sạch sẽ và trung thực gắn cờ 10% còn lại thì hữu ích vô hạn so với một loop trích xuất 100% nhưng có lỗi âm thầm bên trong.
- Áp dụng: xử lý hóa đơn, CRM imports, phân tích khảo sát, log parsing, sàng lọc CV — bất cứ đâu văn bản lộn xộn cần trở thành dữ liệu có cấu trúc.

### Bài 29 — Pattern 4 — PR Monitoring Loop (Fixed-Interval…

- Vấn đề: push một PR rồi tốn 20 phút tiếp theo để chuyển ngữ cảnh qua lại kiểm tra CI đã pass chưa, hoặc quên hẳn và sáng hôm sau mới biết nó đã đỏ (fail) chỉ 4 phút sau khi bạn rời đi.
- Đây là loop đầu tiên trong khóa dùng fixed interval (khoảng cố định) thay vì self-pacing. Lệnh loop: "loop three minutes check the status of the current branch's pull request. Each iteration, check CI status for the PR on this branch. If CI is still running, print [this] then stop the loop so I can decide what to do."
- Ý nghĩa của "three minutes": đó là fixed interval — mỗi 3 phút một lần, bất kể model nghĩ gì. Theo tài liệu Anthropic, khi bạn cho loop một interval, nó chuyển thành một cron schedule và chạy theo nhịp đó.
- Vì sao fixed thay vì self-paced ở đây? Vì thứ mình đang chờ có đồng hồ riêng của nó: CI tốn bao lâu thì tốn bấy lâu — model không có gì để "khôn ngoan" ở đây, nó chỉ cần kiểm tra lại sau 3 phút.
- Diễn biến demo: không lên lịch được — không có PR nào để kiểm tra và không có CI nào để đối chiếu: repo hiện tại không cấu hình git remote (no origin), có uncommitted changes, 5 file còn trong working tree, không tồn tại PR nào. Một cron 3 phút ở đây sẽ chỉ in "no PR" mỗi 3 phút trong 7 ngày — nên giảng viên hủy loop trước khi nó bắt đầu.
- Bài học rút ra: dùng fixed interval khi bạn đang chờ thứ có đồng hồ riêng — như CI, deploy, batch job, data pipeline, external API; dùng self-pacing khi chính loop điều khiển công việc. Nhầm lẫn điều này là lỗi phổ biến nhất giảng viên thấy: người ta self-pace một polling task và model hoặc kiểm tra quá hăng (đốt token) hoặc chờ cả giờ trong khi build đã xong trong 4 phút.
- Cảnh báo từ tài liệu: loop tasks là session-scoped và recurring — hết hạn một lần sau 7 ngày; nếu cần polling sống sót qua việc máy khởi động lại, đó là một công cụ khác.
- Áp dụng cho: CI monitoring, deploy watching, giám sát long-running job, kiểm tra trạng thái external API, batch pipeline monitoring.

### Bài 30 — Pattern 5 — Research Loop (Search → Verify → T…

- Vấn đề: hỏi AI một câu trả lời nghiên cứu có nguồn trích dẫn và nhận về thứ đọc rất hay với 5 citations — 3 cái thật và nói đúng như tóm tắt khẳng định; 1 cái thật nhưng nói khác đi; 1 cái hoàn toàn không tồn tại — và bạn không có cách nào biết cái nào là cái nào nếu không tự kiểm tra cả 5.
- Prompt (dán vào Claude, phiên mới, lệnh /loop): "loop research a question and produce a verified cited summary. The question is: what [happened] in Google's search generative experience rollout between January and June 2026 and how did it affect publisher traffic? Contract for the final summary: under 400 words; at least 4 citations; every citation must be verified — the URL must resolve and the page must actually contain support for the specific claim it is attached to; no claim without a verified citation. Each iteration: (1) if no draft exists, research and write a draft summary with inline citation; (2) verification — take each citation one at a time, actually fetch the URL, read the content, determine whether the page genuinely supports the specific claim it is attached to; (3) print [verdict] for each; if all citations pass both checks and at least 4 remain, [print final]."
- Diễn biến: bấm "Always allow"; iteration 1: fetch từng URL ứng viên để verify; model nghiên cứu, viết nháp có trích dẫn; cuối cùng: cả 4 URL nguồn đều verified, soạn nháp và in ra — mọi điều kiện contract đều đạt ngay ở iteration 1 → dừng loop. Ví dụ kết quả: "January 12, Google restricted AI overviews on health queries after a Guardian investigation [that] document[ed] misleading health guidance" kèm reference.
- Bài học rút ra: đừng bao giờ tin một citation mà model đưa ra nếu không có bước verification thực sự fetch nguồn. Đây là pattern loop có giá trị cao nhất trong toàn bộ khóa học vì nó biến output nghiên cứu của AI từ "điểm bắt đầu mà tôi phải kiểm tra" thành "output mà tôi có thể dùng được".
- Áp dụng: competitive research, market briefs, literature reviews, fact-checking, due diligence — bất cứ thứ gì bạn sẽ ký tên lên.
- Tổng kết 5 pattern: 5 forcing function khác nhau — compounding dedupe (khử trùng lặp tích lũy), real external state (trạng thái bên ngoài thật — test suite), messy real input (dữ liệu đầu vào lộn xộn thật), time (thời gian), và citation verification (xác minh trích dẫn); mỗi cái là một lý do cấu trúc khiến việc lặp lại là cần thiết, không phải hy vọng model sẽ "trượt tay". Khi thiết kế loop của riêng mình, hãy thiết kế forcing function trước.

## Section 6 — Running a Loop Unsupervised (4 phút, 1 bài)

### Bài 31 — Cost Control: Token Budgets & Runaway Alerts

- Chi phí thực sự của một loop là bao nhiêu. Đa số mọi người không bao giờ để loop chạy qua đêm, không phải vì không biết cách, mà vì trong đầu họ có câu chuyện đã đọc về ai đó tỉnh dậy với hóa đơn 400 hay 4.000 đô la.
- Đòn bẩy 1 — Visibility (biết nó tốn bao nhiêu): gõ "usage" trong Claude Code; lệnh mở ra màn hình usage: weekly Claude Code limit, co-work limit, phần usage credits, tất cả các model và mọi thứ hiển thị ngay trước mặt; cuộn xuống phần "plan usage breakdown" để xem chi tiết.
- Đòn bẩy 2 — Cap (giới hạn mức tối đa có thể tốn): gõ "usage credits" — lệnh mở trang Claude, tab Usage; ở đó có tùy chọn usage credits và đặt monthly spend limit (giới hạn chi tiêu hàng tháng), đặt xong Claude Code sẽ thực thi nó. Ví dụ trong video: monthly spend limit hiện đang đặt ở 130 đô la và đang tắt (turned off) — tức là dù đã đặt giới hạn, nó sẽ không áp dụng vì chưa bật lên.
- Đòn bẩy 3 — Reduce (giảm chi phí): loop không nhất thiết phải chạy trên model đắt nhất; với công việc kiểm tra đơn giản ("Does this match a pattern?", "Is this JSON valid?", "Does the string contain that phrase?") có thể chỉ phần đó của loop sang một model rẻ hơn và nhanh hơn.
- Tổng kết 3 đòn bẩy theo thứ tự quan trọng: (1) biết nó tốn bao nhiêu — usage; (2) giới hạn mức tối đa nó có thể tốn — usage credits (monthly spend limit); (3) giảm chi phí — chọn đúng model cho từng việc.
- Hành động ngay: đặt monthly spend limit hôm nay, trước khi xây thêm loop nào — chỉ mất 30 giây và đó là thứ giúp bạn thực sự rời đi được.
- Lưu ý: transcript kết thúc giữa chừng với câu "Next we'll know how to know your loop is still alive and when you are not watching it…" — bài học tiếp theo được nhắc tới (cách biết loop còn sống khi không theo dõi) không có trong chương trình 31 bài đã xuất bản.

## Áp dụng vào công việc thực tế của anh Hoai

1. Xây loop đầu tiên trong 15 phút bằng Claude Code (lệnh /loop): chọn 1 task lặp lại mỗi sáng (ví dụ: tổng hợp báo giá vật tư điện, soạn email báo giá/chăm sóc khách hàng) — viết contract 5 quy tắc (3 atomic + 2 fuzzy), chạy /loop self-paced, gắn budget stopper 1 USD hoặc 10 lần lặp, bấm Escape để dừng sạch khi cần.
2. Dùng file loop decision.md (3 câu hỏi: iterative? verifiable? long-horizon/frequent? + quy tắc quyết định) để chọn task trước khi xây loop: chỉ loop task nào 3 yes; task 5 giây thì dùng smart prompt; sửa sự cố điện khẩn cấp/high-stakes thì dùng chat có người giám sát, không dùng background loop; quyết định thuần con người (chọn hướng kinh doanh) thì không tự động hóa.
3. Tách checker khỏi actor trong mọi loop sản xuất: cheap checker trước (Python/regex/JSON schema: đếm từ, kiểm tra định dạng mã vật tư, kiểm tra số tiền, kiểm tra chuỗi cấm) rồi mới LLM-as-judge với khung adversarial ("I did not write this, I am looking to fail it"); không để model tự chấm bài của mình; nếu cheap check fail thì bỏ qua judge để tiết kiệm 1 LLM call.
4. Gắn đủ 3 stopper cho mọi loop chạy nền: success (checker báo pass thì in "final" và dừng), budget (cap 1 USD hoặc 10 lần lặp, in "stopped, iteration cap hit" kèm trạng thái cuối), human (phím Escape xóa pending wake-up, dừng sạch); đặt monthly spend limit trong Claude Code (lệnh "usage credits") TRƯỚC khi xây loop mới và bật nó lên (đặt mà không bật thì không có tác dụng); dùng model rẻ/nhanh cho bước kiểm tra.
5. Pipeline video: dùng Content Repurpose Loop — 1 video/blog dài → 15 biến thể short-form (mỗi cái dưới 220 ký tự, angle khác nhau, checker chống trùng angle) cho TikTok/YouTube Shorts/Facebook; dùng Research Loop (fetch và verify từng citation, URL phải resolve và trang phải thực sự chứa bằng chứng cho claim) để kiểm chứng thông số kỹ thuật/thiết bị điện trước khi đưa vào video; dùng Data Extraction Loop để biến báo giá/invoice lộn xộn thành dữ liệu có cấu trúc với nguyên tắc "never guess a missing value" — record thiếu trường thì đưa vào danh sách "needs human" kèm lý do cụ thể.
6. Giám sát chạy nền: dùng fixed interval (cron, ví dụ "loop three minutes…") khi chờ thứ có đồng hồ riêng (CI, deploy, batch job, pipeline dữ liệu, API bên ngoài); dùng self-pacing khi chính loop điều khiển công việc; nhớ loop tasks là session-scoped, hết hạn sau 7 ngày — việc cần sống qua khởi động lại máy phải dùng công cụ khác (n8n/cron trên server), và kiểm tra git remote/origin trước khi lên lịch loop giám sát PR (không có PR thì cron sẽ chỉ in "no PR" mỗi 3 phút trong 7 ngày).
7. Quy trình làm việc mỗi tuần: dùng loop anatomy worksheet (đính kèm bài cuối Section 2) để chẩn đoán mọi loop (contract, actor, checker, retry, stopper — cái nào mạnh, yếu, thiếu); dùng kho AI vault miễn phí trong mục Resources (hơn 1.000 prompt, 400+ SOP/checklist, 400+ swipe file/template, 200+ công cụ) làm điểm xuất phát; mỗi section làm bài tập Q&A (contract, transcript, verdict) để biến xem thành biết.
8. Code review cho app điện: dùng Code Review Loop — test suite làm checker (in số pass/fail chính xác mỗi lần lặp, sửa tối thiểu 1 test/lần, không refactor, không sửa nhiều thứ cùng lúc, cap 10 lần lặp); nếu app chưa có test thì viết test trước, vì test suite là checker rẻ và trung thực nhất (không có ý kiến, không đóng dấu đạt, không bị thuyết phục để pass thứ hỏng).

## Khóa tiếp theo ưu tiên học

- "AI Motion Graphics with Remotion, HyperFrames & Codex" (đợt 52, 10 bài, 1h02m), "Build & Monetize an AI Influencer" (đợt 54, 6 bài, 51m).
