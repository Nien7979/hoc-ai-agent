# AI Infrastructure Explained (GPUs, vLLM, and LLM-D) — Ghi chú học

- Giảng viên: Mumshad Mannambeth (KodeKloud)
- Khóa: 14 bài, 51 phút, 4,8/5 (13 đánh giá), 338 học viên, tiếng Anh, cập nhật 5/2026
- Link: https://www.udemy.com/course/ai-infrastructure-explained-gpus-vllm-and-llm-d/
- Đăng ký: đợt 54 (Udemy, tài khoản lhnien95). Học xong 14/14 bài ngày 24/11/2026 ~11:40
- Cách học: cả 13 video đều lỗi DRM trên trình duyệt cloud ("Không thể phát nội dung được bảo vệ bởi DRM") → học bằng transcript (phiên âm) chính thức của từng bài; bài 14 là bài viết, không phải video. Không gặp mã 6 số, không captcha.

## Tổng quan

Khóa học giải thích hạ tầng phía sau mọi sản phẩm AI — dành cho SRE, sysadmin, DevOps, không cần nền tảng ML. Đi từ một GPU → model server → cách mô hình viết chữ → KV cache → nhiều người dùng trên một GPU → chia mô hình quá lớn → vì sao cân bằng tải thông thường vỡ → LLM-D (dự án mã nguồn mở của Red Hat, Google, IBM, NVIDIA).

Bối cảnh: Amazon, Google, Microsoft, Meta cộng lại chi hơn 700 tỷ USD cho hạ tầng AI trong năm nay — gấp 4 lần so với 4 năm trước khi ChatGPT ra đời, tăng gần 80% chỉ trong năm qua; McKinsey dự báo gần 7.000 tỷ USD đổ vào trung tâm dữ liệu tới năm 2030. Các bài toán khó của AI giờ là bài toán hạ tầng.

## Phần 1 — From a GPU to a Model Server

### Bài 1 — An Introduction to AI Infrastructure (2 phút)

- Hạ tầng phía sau mọi sản phẩm AI; đối tượng SRE, sysadmin, DevOps.
- Lộ trình khóa học: từ một GPU → model server → cách mô hình viết chữ → cache ẩn → nhiều người dùng trên một GPU → chia mô hình quá lớn → vì sao cân bằng tải thông thường vỡ → LLM-D: điều hành cả cụm server, định tuyến request, di chuyển cache, chia sẻ GPU công bằng, scale-down khi hết traffic.
- Không cần nền tảng ML.

### Bài 2 — From a GPU to a Model Server (14 phút)

- ChatGPT = chat (app/website) + GPT (mô hình). Mô hình = công thức + trọng số (weights) học từ ví dụ: ví dụ nhỏ nhân đôi số (trọng số 2); giá nhà theo diện tích/số phòng/tuổi nhà với các trọng số 300, 50.000, 1.000, 25.000. Huấn luyện là tìm trọng số từ hàng nghìn ví dụ thật.
- Transformer là công thức khoảng 1 trang code, gần như giống nhau ở GPT, Claude, Llama — khác nhau ở trọng số, hàng tỷ trọng số.
- Kích thước mô hình: nhỏ ~2GB, trung bình ~16GB, 70B tham số ~140GB, khổng lồ 500B+ tham số nặng vài trăm GB. File trọng số nằm trên đĩa, nạp vào bộ nhớ rồi đưa text vào, nhận text ra.
- CPU: vài core mạnh, xử lý tuần tự; GPU: hàng nghìn core nhỏ đơn giản chạy song song (Nvidia T4 ~2.500 core). CPU ~10 TFLOPS, GPU ~1.000 TFLOPS (gấp ~100 lần).
- RAM hệ thống xa GPU, đường truyền hẹp ~64 Gbps, chậm hơn ~50 lần so với tốc độ core xử lý; VRAM nằm ngay trên card, băng thông tính bằng TB/s, nhưng nhỏ (T4 chỉ 16GB; mô hình 70B cần ~140GB).
- **Ba con số quyết định mọi workload AI: compute (sức tính), capacity (dung lượng), bandwidth (băng thông).**
- Bảng so sánh: Desktop 1–3 TFLOPs, RAM 32/64GB, băng thông ~0,09 Tbps; Rack server 5–10 TFLOPs, băng thông ~0,5 Tbps; Data center: A100 312 TFLOPs, 80GB, 2 Tbps; H100/H200 990 TFLOPs, H100 80GB VRAM, H200 141GB; B200 2.250 TFLOPs, 192GB VRAM, băng thông ~8 Tbps.
- PyTorch điều khiển chip: nạp mô hình lên GPU chỉ ~6–7 dòng code (import torch, load model Llama, gọi generate). Script chạy một lần cho một người; muốn phục vụ hàng nghìn người cùng lúc cần model server luôn bật — vLLM xây trên PyTorch, bọc mô hình thành dịch vụ có API web chuẩn.

### Bài 3 — A Closer Look at the Model Server (1 phút)

- Chạy mô hình = một lệnh `vllm serve` trỏ tới mô hình; vLLM đọc trọng số từ đĩa, nạp vào VRAM (~16GB, chờ 1–2 phút), server ở trạng thái chờ request.
- Giao tiếp bằng web request thông thường; vLLM nói đúng định dạng API của OpenAI nên mọi tool/script đang nói chuyện với OpenAI đều nói được với server của mình mà không sửa một dòng code.
- Một server giữ toàn bộ mô hình trong VRAM suốt thời gian chạy; thêm server thứ hai không rẻ — phải có thêm một bản sao đầy đủ của mô hình trên một GPU đắt đỏ khác.
- Model server là "con thú" nặng: đắt để chạy, chậm để khởi động, tốn kém để nhân bản.

## Phần 2 — What Happens When You Interact with LLM

### Bài 4 — How a Model Writes Text (3 phút)

- Mô hình không đọc/viết cả từ mà chia thành token; 1 token ≈ 3/4 từ. Ví dụ "serving LLMs is not like serving web apps" là 8 từ, ~9 token.
- Mọi thứ đều tính bằng token: mô hình đọc được bao nhiêu, trả tiền bao nhiêu, nhanh bao nhiêu.
- Mô hình chỉ có một "mánh": máy dự đoán — cho toàn bộ text tới thời điểm hiện tại, dự đoán token tiếp theo, gắn vào, lặp lại; câu trả lời 100 token = lặp 100 vòng, mỗi vòng 1 token — vì vậy câu trả lời hiện ra từng từ, streaming có sẵn miễn phí.
- Hai hệ quả: (1) request kéo dài — web request thường vài ms, vài trăm token = vài trăm vòng; (2) không hai request nào giống nhau — "capital of France" vài token vào, 1–2 token ra; tóm tắt hợp đồng 100 trang là hàng chục nghìn token; cùng một API, một server, nhưng một bên nặng gấp 1.000 lần bên kia.

### Bài 5 — The Pause and the Stream (5 phút)

- Hai nửa của vòng lặp: **prefill** (khoảng lặng) + **decode** (dòng chảy).
- Prefill: trước khi viết chữ nào, mô hình đọc toàn bộ prompt cùng lúc; mọi token đi qua toàn bộ mô hình trong một đợt bùng nổ; mô hình chỉ phải đọc ra khỏi VRAM một lần; hàng nghìn core cùng hoạt động; đợt này kết thúc và sinh ra token đầu tiên. Độ dài khoảng lặng tỉ lệ với kích thước prompt: "capital of France" ~7 token, không thấy lặng; hợp đồng 100 trang hàng chục nghìn token, một đợt bùng nổ trở thành gánh nặng thật. Độ trễ này gọi là **TTFT (Time To First Token)**.
- Decode: vòng lặp từng token; mỗi token = một lượt đọc toàn bộ mô hình; câu trả lời 200 token = nạp toàn bộ mô hình 200 lần; core gần như nhàn rỗi; nút thắt là băng thông bộ nhớ. GPU cao cấp đọc bộ nhớ ~3 TB/s; mô hình 16GB → đọc hết ~200 lần/giây → tối đa 200 token/giây; khoảng cách giữa các token ~5ms = **TPOT (Time Per Output Token)**. Các benchmark xây trên TTFT + TPOT.
- Tóm lại: prefill nặng về compute, chỉ một lần; decode nặng về băng thông bộ nhớ, mài mòn dài hơi; cả hai cùng chạy trên một GPU và thay phiên nhau.

### Bài 6 — The Model's Scratchpad (4 phút)

- Cách ngây thơ — mỗi token mới lại prefill lại mọi thứ — sẽ tạo khoảng lặng mới trước mỗi từ, chat quá chậm. Thực tế: prefill chỉ chạy một lần ở đầu, kết quả được lưu trong bộ nhớ GPU gọi là **KV Cache**; decode tái sử dụng, chỉ cộng thêm 1 token mới. Chỉ trả giá khoảng lặng một lần.
- Một tin nhắn = một request; trả lời xong, cache bị xóa; mô hình không nhớ gì giữa các tin nhắn. App chat gửi lại toàn bộ đoạn hội thoại mỗi lần (câu hỏi đầu, câu trả lời đầu, tin mới gộp lại); server đọc lại mọi từ từ đầu, làm lại từ đầu rồi vứt đi; càng trò chuyện lâu càng chờ lâu, chi phí tăng theo từng tin nhắn.
- **Prefix caching**: giữ các khối đã lưu, gắn nhãn theo đúng đoạn text đã tạo ra nó; lượt 2: mô hình nhận ra đã làm xong phần trừ tin mới nhất, chỉ prefill phần mới; lượt 10 tốn gần như lượt 2; khoảng lặng giữ nhỏ. Anthropic console: prompt caching — token đầu vào đã cache chỉ tốn ~1/10 token mới.
- Công việc đã lưu chỉ phụ thuộc vào text đứng trước nó, không phụ thuộc của ai — trợ lý công ty có cùng system prompt/instructions dài mở đầu mọi cuộc hội thoại: cùng text → cùng công việc đã lưu, làm một lần, dùng lại cho mọi người.

## Phần 3 — Why Serving Gets Hard

### Bài 7 — One GPU, Many Users (3 phút)

- **Batching**: GPU đằng nào cũng đọc toàn bộ mô hình cho mỗi token; cùng một lần đọc có thể sinh token tiếp theo cho nhiều người cùng lúc. Một lần đọc = 1 token cho 1 người hoặc 50 token cho 50 người. Gộp nhiều request thành một nhóm, chạy như một nhóm; mỗi người trả lời nhanh gần như nhau, tổng throughput (token/giây) tăng vọt; phục vụ 50 người với chi phí gần bằng 1 người. Không batching, kéo cả mô hình cho từng người một thì không ai đủ tiền.
- Giới hạn là bộ nhớ (KV cache): mỗi người trong batch cần scratchpad riêng trong VRAM suốt thời gian phục vụ; bộ nhớ nhỏ, phần lớn đã giữ toàn bộ mô hình; trọng số cố định luôn ở đó; phần còn lại mới là chỗ cho scratchpad. Hết chỗ → server đầy; người mới xếp hàng hoặc scratchpad của ai đó bị vứt — đó là lý do ChatGPT đôi khi báo hết công suất.
- Vấn đề KHÔNG phải bộ xử lý (core còn nhàn) — **bộ nhớ quyết định một GPU phục vụ được bao nhiêu người**; các đội mua nhiều GPU hơn mức toán học cần, GPU đắt đỏ nằm nhàn một nửa. Bộ nhớ cũng quyết định mô hình có vừa GPU không; mô hình lớn nhất không vừa một GPU.

### Bài 8 — Serving the Giants (3 phút)

- **Sharding**: mô hình quá lớn cho một GPU (140GB, mô hình khổng lồ 500B+ tham số vài trăm GB, GPU chỉ ~80GB) → cắt thành mảnh, mỗi mảnh một GPU; gộp lại giữ toàn bộ mô hình. vLLM tự chia mô hình qua các GPU — chỉ cần trỏ tới mô hình khổng lồ, nói dùng bao nhiêu GPU.
- Mô hình là chồng các layer; prompt đi vào từ trên, chảy xuống từng layer, layer cuối sinh token. Hai cách chia: (1) theo layer — các layer đầu cho GPU1, các layer tiếp cho GPU2 (pipeline parallelism); (2) trong từng layer — chia các số hạng của phép cộng trong layer, GPU1 cộng nửa đầu, GPU2 cộng nửa sau rồi gộp (tensor parallelism).
- Vị trí GPU quyết định: trong cùng một máy, các GPU nối bằng NVLink — đường truyền siêu nhanh, nhanh hơn nhiều so với mạng thường — nên cách "nói chuyện nhiều" (chia trong layer) chạy được, GPU nói chuyện liên tục; 8 GPU trong một hộp trên link nhanh phục vụ chung như một máy — cách hầu hết mô hình lớn chạy ngày nay. Giữa các máy chỉ có mạng thường, chậm hơn → cách "nói chuyện ít": giao từng đoạn layer nguyên vẹn, mỗi máy chỉ chuyển một kết quả nhỏ cho máy tiếp theo.
- Quy tắc: giữ chuyện trò rôm rả trong một hộp, chuyện trò nhẹ nhàng giữa các hộp. Sharding giải quyết bài toán vừa vặn; vẫn chưa làm một server phục vụ cả thế giới.

### Bài 9 — Why Load Balancing Breaks (3 phút)

- Dịch vụ thật không bao giờ chỉ một server; cần một cụm, mỗi server có GPU đắt đỏ riêng mang bản sao mô hình riêng. Load balancer đặt trước, chia request đều theo round-robin — cân bằng traffic web hàng thập kỷ — nhưng sai với LLM vì 2 lý do.
- (1) **Cache locality**: tin đầu rơi vào server 2, đọc hội thoại, lưu công việc (KV cache) trong bộ nhớ; tin thứ hai: LB gửi sang server 5 — server này chưa từng thấy người dùng, không có gì đã lưu, phải đọc lại toàn bộ hội thoại từ đầu → lại chịu toàn bộ khoảng lặng prefill. LB coi các server như thể thay thế được cho nhau, nhưng không phải vậy; nó vứt đi công việc đã lưu hoàn toàn tốt trên phần cứng đắt nhất.
- (2) **Request không đều nhau**: LB giả định mọi request xấp xỉ bằng nhau nên chia đều = tải đều; nhưng request LLM khác nhau: một câu chào nhanh vs tóm tắt 50 trang. LB chỉ thấy cùng địa chỉ/kiểu traffic, không phân biệt được; có thể gửi request 50 trang tới server đang stream cho 30 người → cả 30 người chậm lại, request lớn mất lâu hơn nhiều. LB không nhìn được vào trong server: bộ nhớ mỗi server đầy bao nhiêu, công việc đã lưu của ai ở đâu, hàng đợi dài bao nhiêu.
- Phục vụ LLM cần cách định tuyến thông minh hơn nhiều.

## Phần 4 — Meet llm-d

### Bài 10 — Meet llm-d (4 phút)

- Tóm lại vì sao phục vụ khó: mô hình vừa khít bộ nhớ; mỗi token bắt đọc lại toàn bộ; công việc đã lưu kẹt trên một server; bộ nhớ giới hạn người dùng đồng thời; định tuyến sai lãng phí chu kỳ GPU. Red Hat, Google, IBM, NVIDIA cùng giải quyết trong dự án mở → **LLM-D (llm-d)**.
- LLM-D là router thông minh đặt trước toàn bộ cụm: không ném request cho server nào rảnh tiếp theo mà dừng lại, suy nghĩ request nên đi đâu, gửi tới server phù hợp nhất; xem 3 thứ: công việc đã lưu mỗi server đang giữ, còn bao nhiêu bộ nhớ trống, hàng đợi dài bao nhiêu.
- (1) Theo dõi server nào giữ công việc đã lưu nào → tin tiếp theo quay thẳng về server đã có hội thoại; bỏ qua bước đọc lại, trả lời tức thì. Định tuyến kiểu này thay vì chia đều cho throughput cao gấp ~3 lần và phản hồi đầu tiên nhanh gấp 2 lần trên cùng phần cứng.
- (2) Nhìn vào trong mỗi server: bộ nhớ đầy bao nhiêu, hàng đợi dài bao nhiêu → gửi tới server thật sự còn chỗ.
- (3) Request có hai nửa rất khác nhau: prefill (nặng compute, đọc prompt một lần) vs decode (viết từng token chậm rãi). Trên một GPU chung chúng thay phiên nhau; ai đó dán 50 trang → một prefill lớn làm câu trả lời của mọi người phải chờ giữa dòng. LLM-D có thể tách thành hai pool riêng: một pool chỉ prefill, một pool chỉ decode; prefill toàn compute, decode toàn bộ nhớ → mỗi pool chạy phần cứng phù hợp công việc: ví dụ GPU kiểu H100 cho pool prefill, H200 bộ nhớ cao hơn cho GPU decode; khi prefill server đọc xong prompt, chuyển công việc đã lưu qua link nhanh sang decode server, server này stream câu trả lời. Tới 70% token/giây nhiều hơn trên cùng phần cứng.
- LLM-D chạy trên nền tảng mà các đội đã xây app cả thập kỷ: 60% tổ chức host Gen AI dùng nền tảng này để quản lý inference workload (bài blog của CNCF nói 66% dùng nó để quản lý một phần hoặc toàn bộ inference workload; khoảng 2/3 nói Kubernetes) — nền tảng đó là **Kubernetes**; LLM-D nằm ngay trên nó.

### Bài 11 — Putting It to Work (2 phút)

- Thách thức khi tinh chỉnh LLM-D: mỗi khái niệm có một núm chỉnh thật — router ưu tiên server giữ công việc đã lưu bao nhiêu so với server ít bận hơn; tách prefill/decode và mỗi bên bao nhiêu; một bản sao mô hình trải qua bao nhiêu GPU; mỗi server batch bao nhiêu request trước khi tụt lại. Mỗi núm đều dịch chuyển tốc độ và chi phí; đáp án đúng phụ thuộc mô hình, phần cứng, traffic. Tinh chỉnh bằng tay mất hàng tuần mà vẫn sai vài chỗ.
- LLM-D có **"well-lit paths"**: các recipe làm sẵn, mọi núm đã được đặt sẵn, mỗi recipe đã đo trên phần cứng thật. Menu có 3 path gần như kể hết câu chuyện: (1) **Optimized baseline** — một pool server giống hệt nhau, bật cache-aware routing, không gì khác; (2) **Prefill/decode split** — một pool đọc prompt (prefill pool), một pool viết câu trả lời (decode pool), công việc đã lưu chảy giữa chúng, định cỡ mỗi pool theo traffic riêng — path cho prompt dài, nặng; (3) **Trải một mô hình qua nhóm GPU** hoạt động như một server — thứ mô hình khổng lồ cần. Router giữ nguyên y hệt cả ba path; chỉ hình dạng cụm phía sau thay đổi.
- Hầu hết bắt đầu với path đầu tiên: thay đổi nhỏ nhất, hiệu quả lớn nhất.

### Bài 12 — Inside the Cluster (5 phút)

- Cài đặt = hai lệnh: `helm install router` (cài router LLM-D và thiết lập các server vLLM) và `helm install model` (cài mô hình). Bắt đầu từ cluster Kubernetes đã có với các worker node, chưa chạy gì.
- Model server: mỗi server là một instance vLLM — cùng server đã dựng ở đầu khóa. Trên Kubernetes mỗi instance vLLM chạy như một pod, rơi vào node nào còn chỗ; nhóm pod giống hệt nhau = deployment — đó là prefill pool; decode pool là vài pod khác trên vài server khác.
- Gateway ở ngoài: cùng gateway như trước bất kỳ web service nào, cho một địa chỉ cho toàn bộ cụm; ngay sau nó là scheduler của LLM-D — bộ não nhỏ chứa logic cache-aware và load-aware; gateway nhận request, scheduler chọn pod.
- Mô hình khổng lồ: quá lớn cho một máy, phải trải qua nhiều máy; Kubernetes cần cách coi cả nhóm pod như một đơn vị. StatefulSet cho mỗi pod tên ổn định, khởi động theo thứ tự cố định 0,1,2,3 — hữu ích cho database như MySQL cần bật theo thứ tự — nhưng vẫn coi mỗi pod là replica riêng biệt. Các LLM chia qua các pod không phải server/replica riêng — gộp lại chúng là một server bị chia thành mảnh; scale phải thêm cả một nhóm nguyên vẹn, không chỉ một pod lẻ; nếu một shard lỗi, cả nhóm khởi động lại cùng nhau vì mô hình thiếu một mảnh thì không trả lời được gì. Kubernetes xây object mới: **LeaderWorkerSet** — leader pod cộng các worker, scale và tự chữa như một đơn vị. Mọi hộp đều là object Kubernetes chuẩn.
- Mô tả tất cả cho Kubernetes qua file **values.yaml** đưa cho helm khi deploy mô hình: mô tả URI tới mô hình Llama (nơi file mô hình tồn tại), định nghĩa bao nhiêu pod phục vụ prefill và bao nhiêu pod phục vụ decode. Đổi file values này bằng file khác → một cụm hoàn toàn khác. Apply chúng, LLM-D tạo prefill/decode pod, đặt gateway và scheduler phía trước, nối lại với nhau; một phút sau, hỏi cluster đang chạy gì — vài dòng text cho biết chính xác đang chạy gì.
- Vận hành: deploy trên Kubernetes, mọi server chỉ là pod; vòng lặp Kubernetes bình thường lo tất cả — đội vận hành đã tin tưởng. Pod crash → Kubernetes khởi động lại; cả máy chết → Kubernetes chuyển pod đi nơi khác. Reader và writer là pool riêng, tăng trưởng độc lập: thêm decode pod khi câu trả lời ùn tắc, thêm prefill pod khi prompt nặng. Kubernetes giữ server sống, LLM-D giữ chúng thông minh.
- Cách dùng: LLM-D đưa một địa chỉ duy nhất — inference gateway, một endpoint trước toàn bộ cụm (prefill pod, decode pod, mô hình khổng lồ đã shard). Không bao giờ gọi pod trực tiếp; dùng URL/IP gateway đưa.
- Luồng tóm tắt: request chạm gateway, scheduler chọn pod đã giữ công việc đã lưu, prefill pod đọc prompt, decode pod viết câu trả lời từng token một và stream; mô hình khổng lồ: cả nhóm GPU trải qua nhiều máy cùng làm việc như một.

### Bài 13 — Your Next Move (2 phút)

- Cả khóa học là pod, deployment, routing, load balancing, caching, autoscaling, bộ nhớ, networking — gần như không có machine learning. Đó là công việc hạ tầng từ bài đầu tới bài cuối.
- Sysadmin/SRE/DevOps gần hơn bạn nghĩ: Linux, container, Kubernetes, monitoring là nền tảng mọi nền tảng AI đứng trên; đó là kỹ năng các đội đang khó tuyển. Mọi công ty đua nhau ship AI đều cần ai đó giữ GPU bận rộn, độ trễ thấp, hóa đơn trong tầm kiểm soát — người đó trông rất giống bạn.
- Không phải góc nhỏ: hàng nghìn tỷ USD đổ vào trung tâm dữ liệu cần người xây/vận hành. Diễn đàn Kinh tế Thế giới xếp AI và big data là kỹ năng tăng trưởng nhanh nhất của thập kỷ; LinkedIn gọi AI engineer là công việc tăng trưởng nhanh nhất ở Mỹ.
- Không cần thành data scientist hay huấn luyện mô hình; hãy chĩa kỹ năng hiện có vào workload mới: giữ nền tảng, thêm lớp AI — cách GPU hoạt động, model server như vLLM, orchestration với LLM-D — đúng stack khóa học đã mổ xẻ.
- Lộ trình học từng bước tại codecloud.com/learning-path/AI, từ nền tảng tới phục vụ mô hình ở quy mô lớn. Các bài toán khó của AI giờ là bài toán hạ tầng; không ai ở vị trí tốt hơn bạn để giải quyết chúng.

### Bài 14 — Lab: vLLM (1 phút, bài viết)

- "How to Access Labs on KodeKloud?" — 4 bước: (1) vào link khóa học trên KodeKloud; (2) xem ảnh chụp màn hình (nút ENROLL FOR FREE được khoanh đỏ); (3) đăng nhập bằng tài khoản của bạn hoặc tạo tài khoản nếu chưa có; (4) sau khi đăng nhập và đăng ký, truy cập được tất cả lab và bài học.
- Bài này đã đọc toàn bộ nội dung trên Udemy và được Udemy tự đánh dấu hoàn thành khi mở bài viết. KHÔNG thực hiện bước đăng ký KodeKloud (tạo tài khoản mới và đăng ký thêm một khóa học khác nằm ngoài phạm vi giao việc).

## Áp dụng vào công việc của Hoai

### Chạy LLM trên máy cá nhân / CPU

- Hiểu rõ vì sao CPU chậm: CPU chỉ ~10 TFLOPS, vài core tuần tự, RAM hệ thống xa và hẹp (~64 Gbps). Mô hình nhỏ (vài GB) vẫn chạy thử được trên laptop bằng PyTorch (~6–7 dòng code load model, gọi generate), nhưng mô hình lớn cần GPU vì GPU ~1.000 TFLOPS với hàng nghìn core song song và VRAM băng thông TB/s.
- Chọn mô hình theo 3 con số: compute, dung lượng VRAM, băng thông — ví dụ mô hình 70B cần ~140GB nên không vừa một GPU 16GB (T4) hay 80GB (H100) duy nhất.
- Liên hệ trực tiếp: GLM-5.3-Flash 25M tham số mà Hoai đặt build + train trên CPU là mô hình rất nhỏ theo thang này — vừa RAM thường, nhưng train/inference vẫn chậm vì CPU tuần tự; bài học này giải thích đúng nút thắt đó (băng thông RAM hệ thống, ít core).

### Tự host mô hình suy luận bằng vLLM

- Chỉ cần một lệnh `vllm serve` trỏ tới mô hình; vLLM nạp trọng số vào VRAM (chờ 1–2 phút cho ~16GB), giữ mô hình trong VRAM suốt thời gian chạy, phục vụ qua API đúng định dạng OpenAI — code đang gọi OpenAI (Văn Phòng AI, relay Xingchi, các script gọi API) có thể chuyển sang server của mình mà không sửa dòng nào.
- vLLM tự chia mô hình lớn qua nhiều GPU (tensor/pipeline parallelism), tự batching nhiều người dùng để một lần đọc mô hình phục vụ nhiều token cùng lúc.
- Chú ý chi phí: mỗi server là một bản sao mô hình đầy đủ trên GPU đắt đỏ, khởi động chậm, nhân bản tốn kém — tự host chỉ rẻ khi có GPU sẵn hoặc traffic đủ lớn để batching phát huy.

### Hạ tầng cho Văn Phòng AI

- Đừng dùng load balancer round-robin thông thường: nó vứt KV cache (tin nhắn sau rơi sang server khác phải prefill lại toàn bộ hội thoại) và không phân biệt request nhỏ/lớn (một request tóm tắt 50 trang làm chậm cả 30 người đang stream).
- Cần định tuyến cache-aware + load-aware như LLM-D: đưa tin tiếp theo về đúng server đã giữ KV cache (throughput ~3x, TTFT nhanh ~2x); tách pool prefill (nặng compute, dùng GPU kiểu H100) khỏi pool decode (nặng bộ nhớ, dùng GPU bộ nhớ lớn kiểu H200) để tăng tới 70% token/giây.
- Triển khai trên Kubernetes bằng 2 lệnh Helm (`helm install router`, `helm install model`) + file values.yaml (URI mô hình, số pod prefill/decode); dùng Deployment cho các pool, LeaderWorkerSet cho mô hình khổng lồ chia nhiều pod, Gateway làm một endpoint duy nhất; Kubernetes tự restart pod, tự chuyển pod khi máy chết.
- Bắt đầu bằng "optimized baseline" (một pool + cache-aware routing) rồi mới tách prefill/decode khi prompt dài/nặng.
- Thực tế hiện tại: Văn Phòng AI chạy muse2api + relay Xingchi trên 1 VM, chưa có GPU — áp dụng ngay được ở mức nguyên tắc (định tuyến theo hội thoại, không round-robin mù), còn LLM-D/vLLM là hướng đi khi có máy chủ GPU (mục tiêu chung: kênh + affiliate tài trợ server mạnh hơn).

### Tối ưu chi phí API

- Mọi thứ tính bằng token (1 token ≈ 3/4 từ). Dùng prefix caching / prompt caching để tái sử dụng system prompt dài và lịch sử hội thoại: token đã cache chỉ ~1/10 giá token mới; lượt hội thoại thứ 10 tốn gần như lượt thứ 2.
- Theo dõi 2 chỉ số: **TTFT** (thời gian tới token đầu tiên — do prefill) và **TPOT** (thời gian mỗi token đầu ra — do băng thông bộ nhớ khi decode).
- Giới hạn thực sự là bộ nhớ VRAM cho KV cache chứ không phải sức tính: đừng mua GPU theo TFLOPS mà hãy tính mô hình có vừa VRAM không, còn bao nhiêu chỗ cho KV cache của người dùng đồng thời. Batching là cách rẻ nhất để tăng throughput vì một lần đọc mô hình phục vụ được nhiều người.
- Áp dụng ngay: các system prompt dài của Văn Phòng AI (SOP phòng ban, vai trò nhân viên) là ứng viên số 1 cho prompt caching — cùng text mở đầu mọi cuộc hội thoại thì chỉ tính phí 1 lần; rút ngắn system prompt lặp lại trong mỗi request cũng giảm TTFT.

## Bài tiếp theo ưu tiên học

- "Faceless YouTube Scriptwriting Masterclass" (đợt 49, 8 bài, 1h47m)
- "Build Production-Ready AI Agents with LangChain! (2026)" (đợt 50, 9 bài, 1h53m)
- "Loop Engineering: Build AI Agents That Run While You Sleep" (đợt 51, 31 bài, 1h55m)
- "AI Motion Graphics with Remotion, HyperFrames & Codex" (đợt 52, 10 bài, 1h02m)
- "Build & Monetize an AI Influencer" (đợt 54, 6 bài, 51m)
