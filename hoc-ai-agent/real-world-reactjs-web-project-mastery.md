# REAL-WORLD REACT.JS WEB PROJECT MASTERY

- Giảng viên: Yunus Emre Gürlek — tiếng Anh, phụ đề tiếng Anh [Tự động]; cập nhật 8/2026; 5,0 (1 đánh giá); 53 học viên
- Quy mô: 6 phần, 26 bài, 30 phút (tổng các phần: 5+5+6+4+4+5 = 29 phút, Udemy ghi 30 phút)
- Link: https://www.udemy.com/course/real-world-reactjs-web-project-mastery/
- Yêu cầu: biết React cơ bản (components, props, useState)
- Tiến độ: **26/26 (100%) — HỌC XONG 23/11/2026 ~08:43–09:01**, đủ điều kiện nhận chứng chỉ Udemy (chưa bấm nhận)
- Cách học: video Udemy KHÔNG phát được trên trình duyệt cloud (lỗi "Không thể phát video được bảo vệ này" ở cả 26/26 bài) — học qua **bản phiên âm (transcript) chính thức** của Udemy, đầy đủ cả 26 bài. Tất cả 26 bài đã đánh dấu hoàn thành trên Udemy (P1 4/4, P2 4/4, P3 5/5, P4 4/4, P5 4/4, P6 5/5). Udemy hiện hộp hỏi xếp hạng sau bài 13 (đạt 50%) — đã bấm "Hỏi tôi sau", không đánh giá.
- Lưu ý: khóa học hoàn toàn về tư duy/khái niệm, "No coding, pure thinking" — **không viết một dòng code nào**. Bản phiên âm tự động có lỗi nghe nhầm (memo → "MIMO", Zustand → "Resistance", React Hook Form → "RiggedHookForm", SWR → "SVR", heavy library → "Hewlett-Packard library", technical debt → "technical depth", theme → "team", locale → "local", huge lists → "human lists", modals → "models") — đã hiệu đính theo ngữ cảnh khi ghi chú.

## Phần 1 — Foundations & Mental Model (4 bài, 5 phút)

### Bài 1. Why Most React Developers Struggle (0:59)
- Khóa học không viết code; mục tiêu là khả năng ra quyết định dưới áp lực: state nên đặt ở đâu, khi nào effect mới hợp lý, component được phép lớn tới đâu trước khi thành gánh nặng.
- Hầu hết codebase React khó thay đổi không phải vì React khó, mà vì team chưa từng thống nhất cách nghĩ về component, state và side effect.
- **Áp dụng:** trước khi viết thêm tính năng cho app Firebase, cả nhóm thống nhất trước các quy ước trên (state ở đâu, effect khi nào) thay vì mỗi người một kiểu.

### Bài 2. What a Component Really Is (1:36)
- Component không phải "mảnh UI" mà là một **đơn vị ra quyết định**: nhận thông tin và quyết định người dùng thấy gì.
- Mô hình tư duy: component = hàm, đầu vào là props + state, đầu ra là UI; mọi thứ còn lại (side effect, subscription, timer, DOM trực tiếp) là "escape hatch" vì thế giới thực không thuần khiết.
- Lỗi thường gặp: component biết quá nhiều — user hiện tại, giỏ hàng, team, route — thành **"God component"** nơi nhiều quyết định va chạm nhau.
- Câu hỏi trước khi viết/review component: **"Component này cần biết gì để làm đúng việc của nó?"** — phần còn lại là nhiễu, phải dời đi nơi khác.
- **Áp dụng:** component hiển thị dữ liệu Firestore chỉ nhận props cần thiết (ví dụ một document), không tự đọc auth, không tự biết cả route lẫn giỏ hàng.

### Bài 3. Responsibility Boundaries (1:30)
- Trách nhiệm là khái niệm bị đánh giá thấp nhất trong React. Component khỏe mạnh có trách nhiệm hẹp, rõ ràng; khi một component vừa fetch dữ liệu, vừa validate form, vừa chứa business rule, vừa render thì chi phí thay đổi bùng nổ.
- Trách nhiệm là một **"hợp đồng"**: component hứa render đúng một phần UI với thông tin nhận được; khi nó tự fetch dữ liệu, tự đọc global store không thuộc về nó, tự quản lý form state của page thì hợp đồng trở nên mơ hồ.
- Hợp đồng mơ hồ tạo ra nỗi sợ — dev sợ chạm vào file vì không biết sẽ vỡ cái gì — và nỗi sợ làm team chậm lại hơn bất kỳ tính năng hay thư viện thiếu nào.
- Thói quen thực hành: mở một component, hỏi (1) trách nhiệm duy nhất của nó là gì, (2) code trong file có khớp câu trả lời không; nếu lệch thì đó là chỗ cần dọn.
- **Áp dụng:** tách riêng component render, hook fetch Firestore, và logic validate form; đừng để một file vừa gọi Firestore vừa render vừa validate.

### Bài 4. The Questions That Separate Juniors from Seniors (1:14)
- Junior hỏi "Viết cái này thế nào?"; senior hỏi "Cái này có nên tồn tại ở đây không?". Khác biệt không nằm ở số năm kinh nghiệm mà ở bộ câu hỏi mang theo.
- **Bộ 6 câu hỏi cần nội tâm hóa** (giảng viên quay lại ở mọi module):
  1. State này có nên sống ở đây không?
  2. Side effect này có thực sự cần thiết không?
  3. Giá trị này có tính được trong lúc render không?
  4. Trách nhiệm của component này có quá rộng không?
  5. Việc tối ưu này dựa trên vấn đề đã đo được hay dựa trên nỗi sợ?
  6. Code này 6 tháng nữa người chưa từng thấy nó có hiểu được không?
- Công cụ thay đổi, chất lượng câu hỏi thì không.
- **Áp dụng:** dùng 6 câu hỏi này làm checklist khi review code app Firebase trước mỗi lần merge.

## Phần 2 — Project Architecture (4 bài, 5 phút)

### Bài 5. Folder Structure Is a Thinking System (1:25)
- Cấu trúc thư mục không phải lựa chọn thẩm mỹ — cách tổ chức file định hình cách người ta nghĩ về hệ thống; cấu trúc xấu khiến quyết định sai trở nên dễ và quyết định đúng trở nên khó.
- Hai cách tổ chức chính:
  - **Theo layer** (theo vai trò kỹ thuật: components, hooks, utils, pages, services) — lúc đầu thấy tự nhiên, nhưng khi project lớn, tìm đủ mảnh của một feature phải mở nhiều thư mục và giữ bản đồ trong đầu mà chỉ tác giả gốc hiểu hết.
  - **Theo feature** (theo năng lực nghiệp vụ: auth, dashboard, billing, settings, notifications) — mọi thứ cần để hiểu/sửa một feature nằm gần nhau; người mới mở thư mục billing là thấy component, hook, type và API call liên quan billing mà không phải săn khắp repo.
- **Áp dụng:** tổ chức app Firebase theo feature (`features/auth`, `features/orders`, `features/dashboard`...) thay vì gom hết hook Firestore vào một thư mục hooks chung.

### Bài 6. Feature-Based Architecture in Practice (1:32)
- Ba quy tắc giữ cấu trúc feature-based khỏe mạnh:
  1. Thư mục feature phải hiểu được gần như độc lập.
  2. Code dùng chung chỉ là code thực sự được nhiều feature dùng.
  3. Hướng phụ thuộc phải rõ: feature được phép phụ thuộc vào hạ tầng dùng chung, nhưng các feature không nên phụ thuộc lẫn nhau một cách lộn xộn.
- Thư mục `shared` rất nguy hiểm nếu thành bãi rác: trước khi bỏ gì vào shared, hỏi "hôm nay nó có được hơn một feature dùng không?" — nếu không, giữ trong feature. Chia sẻ sớm tạo coupling khó gỡ.
- Các thư mục `utils`/`helpers` dễ mục nát: tên như `helpers.js`, `misc.js`, `common.js` che giấu trách nhiệm; nên đặt tên mô tả domain của hàm (ví dụ hàm format tiền cho hóa đơn nên nằm gần billing hơn là trong utils chung).
- Câu hỏi chẩn đoán hữu ích: **"Nếu file này biến mất ngày mai, feature nào sẽ vỡ?"** — nếu không trả lời nhanh được thì file đang ở sai chỗ.
- **Áp dụng:** chỉ đưa vào `shared/` những gì thật sự dùng chung (ví dụ khởi tạo Firebase, format ngày giờ); hàm format tiền đơn hàng để trong `features/orders`.

### Bài 7. Common Architecture Mistakes (1:17)
- Bốn lỗi kiến trúc gặp nhiều nhất:
  1. Mọi thứ nhét chung dưới `components` — pages, forms, models, list item trộn lẫn.
  2. Các feature import lẫn nhau tự do, tạo circular dependency, khiến việc tách feature ra rất đau.
  3. **Page component béo phì**: vừa fetch dữ liệu, vừa chứa business rule, vừa quản lý local state phức tạp, vừa render cây lớn — page chỉ nên điều phối (orchestrate), không phải nơi chứa toàn bộ logic.
  4. Tối ưu cấu trúc thư mục quá sớm trong những tuần đầu của sản phẩm — cấu trúc đơn giản lúc đầu là ổn, vấn đề là vẫn giữ đơn giản sau khi sản phẩm đã lớn; nợ kỹ thuật từ cấu trúc tích lũy âm thầm, đến lúc đau thì chi phí thay đổi đã cao.
- Chuyển sang tổ chức feature-based càng sớm khi sản phẩm đã có domain thật thì càng rẻ; đợi đến lúc đau cực độ mới chuyển là con đường đắt nhất.
- **Áp dụng:** đừng để page của app Firebase (ví dụ trang Dashboard) vừa gọi Firestore, vừa lọc/tính toán, vừa quản lý state form; tách logic ra hook/feature, page chỉ điều phối.

### Bài 8. How to Evolve Structure Over Time (1:09)
- Không cần cấu trúc hoàn hảo từ ngày đầu; cần cấu trúc có thể tiến hóa mà không phải viết lại toàn bộ app.
- Bắt đầu từ các domain đã hiểu; khi một thư mục trở nên khó điều hướng thì tách nó. Khi hai feature dùng chung một khái niệm, trích xuất cẩn thận vào shared hoặc thành một domain model nhỏ.
- Tránh refactor "big bang" cấu trúc thư mục: chuyển từng feature một, giữ đường dẫn cũ hoạt động bằng re-export nếu cần cho đến khi migration xong. Truyền đạt rõ hướng đi để team không tiếp tục thêm file vào chỗ cũ.
- Kiến trúc là một cuộc trò chuyện liên tục, không phải quyết định một lần; team nào coi như vậy sẽ duy trì được lâu hơn.
- **Áp dụng:** khi app Firebase thêm domain mới (ví dụ thêm module thanh toán), tách dần từng feature, giữ re-export để không vỡ import cũ.

## Phần 3 — State Management (5 bài, 6 phút)

### Bài 9. The State Decision Tree (1:35)
- State nên sống ở đâu là một trong những quyết định quan trọng nhất trong app React; làm theo thói quen sẽ sinh ra hoặc state toàn cục hóa quá mức, hoặc prop drilling đau đớn.
- **Cây quyết định 5 câu hỏi:**
  1. State chỉ dùng trong component này? → dùng local state.
  2. Cần cho vài component anh em? → nâng lên component cha chung gần nhất.
  3. Cần ở sâu trong cây và prop drilling thực sự đau? → cân nhắc context hoặc global store nhỏ.
  4. Dữ liệu đến từ server? → coi là **server state**, không phải client state.
  5. Có thực sự là client state phức tạp, toàn app, thay đổi thường xuyên? → lúc đó mới dùng global store.
- Hầu hết team bỏ qua câu (4): nhét dữ liệu server vào Redux/Zustand vì cảm giác như global state — sinh ra vấn đề cache invalidation, logic loading trùng lặp, store phình to không rõ chủ sở hữu.
- **Áp dụng:** dữ liệu Firestore là server state — đừng nhét snapshot Firestore vào Redux/Zustand; giữ cache ở tầng server-state (hoặc listener của Firestore), chỉ state UI thuần (tab đang chọn, form draft) mới là client state.

### Bài 10. Server State Versus Client State (1:23)
- Đây là phân biệt quan trọng nhất trong React hiện đại.
- **Server state** là dữ liệu sống trên server và chỉ được cache tạm trên client; **client state** là dữ liệu chỉ sống trên client (UI toggle, form draft, tab đã chọn, filter tạm).
- Server state có bài toán riêng: caching, background refresh, dữ liệu cũ (stale data), phân trang, optimistic update, race condition. Các thư viện như React Query, SWR, RTK Query tồn tại để giải đúng các bài toán đó; tự quản lý server state bằng client store thông thường là tự làm lại các giải pháp đó một cách kém hơn.
- Bài kiểm tra thực tế: nếu cùng một dữ liệu có thể xuất hiện ở hai màn hình khác nhau và phải giữ nhất quán sau một mutation thì gần như chắc chắn đó là server state — đặt sau một thư viện server state và để thư viện sở hữu cache.
- **Áp dụng:** danh sách đơn hàng/sản phẩm từ Firestore hiển thị ở nhiều màn hình thì coi là server state; dùng listener/cache của Firestore (onSnapshot) hoặc React Query, và invalidate/refetch sau khi ghi; đừng tự duy trì bản sao trong useState rải rác rồi tự đồng bộ.

### Bài 11. Context Is Not a State Manager (1:08)
- Context thường bị lạm dụng như giải pháp global state. Thực chất Context là cơ chế **dependency injection**: truyền một giá trị sâu xuống cây mà không cần prop drilling; nó không tự giải quyết performance, caching hay update pattern.
- Khi giá trị thay đổi thường xuyên nằm trong context, mọi consumer đều re-render mỗi lần thay đổi. Điều đó ổn với giá trị hiếm khi đổi như theme hoặc locale, nhưng đắt với giá trị đổi thường xuyên như field của form hay dữ liệu realtime.
- Nếu cần context cho giá trị đổi thường xuyên: tách context, memoize cẩn thận, hoặc chuyển sang store có thể select từng slice. Đừng coi context là biến global miễn phí.
- **Áp dụng:** Context phù hợp cho auth user (hiếm đổi) và theme; không dùng một Context lớn chứa toàn bộ dữ liệu realtime Firestore (mỗi snapshot sẽ re-render cả cây) — tách context nhỏ theo từng mảnh hoặc dùng store select slice.

### Bài 12. Prop Drilling Is Not Always the Enemy (1:01)
- Prop drilling mang tiếng xấu, chỉ đúng một phần. Truyền props qua 2–3 tầng thường rõ ràng và dễ theo dõi; chi phí đưa context/store vào thường cao hơn chi phí của vài props.
- Prop drilling chỉ thành vấn đề thật khi số tầng lớn, khi nhiều props không liên quan đi cùng nhau, hoặc khi component trung gian tồn tại chỉ để chuyển tiếp props. Khi đó mới dùng composition hoặc context có mục tiêu.
- Mục tiêu không phải là "zero prop drilling" mà là quyền sở hữu rõ ràng và ít bất ngờ; đôi khi code rõ ràng nhất chính là code truyền một prop.
- **Áp dụng:** đừng vội bọc cả app Firebase bằng Context chỉ để tránh truyền 2 tầng props (ví dụ truyền userId xuống component con); chỉ dùng context/composition khi chuỗi props thực sự dài và rối.

### Bài 13. Keeping State as Low as Possible — And When Not To (1:03)
- "Giữ state càng thấp càng tốt" là hướng dẫn mặc định tốt: local state dễ suy luận và dễ xóa hơn, nhưng lời khuyên này có giới hạn.
- Khi cùng một mẩu state phải giữ nhất quán ở nhiều nơi xa nhau trong UI, nâng nó lên hoặc đặt vào shared store mới đúng. Ví dụ kinh điển: số lượng giỏ hàng hiển thị ở header và ở trang checkout. Ép state đó ở local sẽ sinh bug đồng bộ.
- Hỏi: **"Ai cần giữ đồng bộ với giá trị này?"** — nếu chỉ một component thì giữ local; nếu nhiều nơi xa nhau thì nâng lên. Nguyên tắc là rõ quyền sở hữu, không phải giáo điều về "độ cao".
- **Áp dụng:** số lượng giỏ hàng, trạng thái đăng nhập hiển thị ở cả header và trang checkout thì nâng lên store/context chung; còn filter/toggle chỉ dùng trong một màn hình thì giữ local.

## Phần 4 — Rendering & Performance (4 bài, 4 phút)

### Bài 14. What Actually Causes Performance Problems (1:02)
- React render lại component khi state hoặc props thay đổi — đó là bình thường và được kỳ vọng. Virtual DOM không phải phép màu miễn phí, nó có chi phí, nhưng trong hầu hết app, vấn đề hiệu năng thật sự không phải số lần render mà là: công việc đắt đỏ bên trong render, cập nhật DOM lớn, và danh sách lớn không có virtualization.
- Trước khi tối ưu, hãy đo: **React DevTools Profiler** cho thấy component nào tốn thời gian và vì sao. Không đo mà đoán sẽ sinh ra code khó đọc hơn và đôi khi chậm hơn trước.
- Luôn đo trên production build khi có thể — development mode làm thêm kiểm tra nên trông chậm hơn thực tế.
- **Áp dụng:** app Firebase chậm thì mở Profiler đo trước; đừng đoán rồi bọc memo khắp nơi.

### Bài 15. memo, useMemo, and useCallback — When They Help (1:21)
- Ba công cụ này hữu ích trong tình huống cụ thể và có hại khi dùng mặc định.
  - `React.memo` ngăn component re-render khi props bằng nhau theo shallow comparison.
  - `useMemo` cache một phép tính đắt đỏ giữa các lần render.
  - `useCallback` cache tham chiếu của hàm để component con đã bọc memo không thấy prop mới mỗi lần render.
- Lỗi phổ biến nhất là bọc mọi thứ: thêm phức tạp, tăng nguy cơ stale closure, thường không mang lại lợi ích đo được. Chỉ dùng sau khi profiler cho thấy chi phí thật và đã hiểu vì sao có chi phí đó.
- Quy tắc thực tế cho useCallback: dùng khi truyền hàm cho component con đã memo và component con đó sẽ re-render vô ích nếu không có nó; các trường hợp còn lại, hàm mới mỗi lần render thường là ổn.
- **Áp dụng:** đừng memo hóa mọi component trong app Firebase; chỉ memo component con đắt đỏ nhận callback ổn định (ví dụ hàng trong danh sách dài), sau khi Profiler xác nhận.

### Bài 16. Lists, Virtualization, and Real Bottlenecks (0:53)
- Danh sách lớn là nguồn gây giật (jank) thường gặp: render hàng nghìn DOM node rất đắt, dù memo giỏi đến đâu.
- Thư viện virtualization như **React Window** và **React Virtualizer** chỉ render phần danh sách đang hiển thị — thay đổi này thường mang lại lợi ích lớn hơn mọi memo cộng lại.
- Các nút thắt thật khác: tính toán nặng trong render, công việc đồng bộ trên main thread, và layout thrashing do đọc/ghi DOM sai thứ tự. Sửa phần việc đắt đỏ trước; memo chỉ là công cụ phụ.
- **Áp dụng:** danh sách dài từ Firestore (đơn hàng, sản phẩm) thì dùng virtualization + phân trang/limit query thay vì render toàn bộ; đừng cố memo từng hàng.

### Bài 17. The Cost of Premature Optimization (0:52)
- Memo hóa không cần thiết có chi phí thật: code khó đọc hơn, dependency array thành nguồn bug tinh vi, thành viên mới tốn thời gian hiểu vì sao một giá trị được memo trong khi không cần.
- Văn hóa lành mạnh: đo trước, tối ưu sau, và ghi chú vì sao việc tối ưu tồn tại. Nếu không giải thích được phép đo nào biện minh cho memo đó thì gỡ nó đi.
- Công việc hiệu năng phải làm sản phẩm nhanh hơn cho người dùng, không phải làm codebase trông tinh vi hơn.
- **Áp dụng:** trong app Firebase, gỡ các useMemo/useCallback không có phép đo ủng hộ; ghi chú lý do ở chỗ nào thật sự cần memo.

## Phần 5 — Side Effects & Data Flow (4 bài, 4 phút)

### Bài 18. useEffect as an Escape Hatch (0:52)
- `useEffect` tồn tại để đồng bộ React với hệ thống bên ngoài React: DOM, network, browser API, widget bên thứ ba. Nó là escape hatch khỏi mô hình render thuần. Càng ít escape hatch càng cần, app càng dễ đoán.
- Anti-pattern phổ biến: dùng useEffect để tính một giá trị mà hoàn toàn có thể tính trong lúc render — nếu giá trị mới chỉ phụ thuộc props/state thì hãy tính (derive) trong render.
- Effect dùng để đồng bộ, không phải để tính toán trung gian. Khi viết một effect, phải giải thích được nó đang đồng bộ với hệ thống bên ngoài nào; nếu đáp án là "không có gì bên ngoài" thì effect đó có lẽ không cần thiết.
- **Áp dụng:** listener Firestore (onSnapshot) và đăng ký auth (onAuthStateChanged) là đồng bộ với hệ thống bên ngoài — dùng useEffect là đúng, nhớ cleanup (unsubscribe); còn giá trị tính được từ dữ liệu đã có (ví dụ tổng tiền từ danh sách) thì tính trong render, đừng dùng useEffect + setState.

### Bài 19. Dependency Arrays Done Correctly (1:04)
- Dependency array trả lời một câu hỏi: effect này dùng những giá trị nào? Nó không trả lời "khi nào effect nên chạy" theo nghĩa trừu tượng.
- Thiếu dependency sinh stale closure và bug; thừa dependency sinh chạy thừa. Hãy coi dependency array là công cụ cho **tính đúng đắn (correctness)**, không phải công cụ hiệu năng: làm cho đúng trước, rồi nếu effect chạy quá thường thì sửa thiết kế gốc thay vì nói dối về dependency.
- Hàm cleanup cũng quan trọng không kém: không chỉ để unsubscribe mà còn là nơi hủy công việc đang bay (in-flight work) để response cũ không ghi đè state mới hơn sau khi chuyển màn hình nhanh hoặc sau chuỗi thao tác nhanh.
- **Áp dụng:** effect onSnapshot Firestore phải liệt kê đúng dependency (ví dụ userId, query) và cleanup phải unsubscribe; khi userId đổi nhanh, cleanup ngăn snapshot cũ ghi đè dữ liệu mới.

### Bài 20. Data Fetching Strategies (0:59)
- Ba cấp độ fetch dữ liệu:
  1. **Fetch trong component** — đơn giản, ổn cho trường hợp rất nhỏ; đau khi nhiều component cần cùng dữ liệu hoặc khi caching/background update quan trọng.
  2. **Tách fetch vào custom hook** — cải thiện tái sử dụng và khả năng đọc, nhưng mỗi component vẫn tự quản lý loading/error state của mình.
  3. **Thư viện server-state** — thêm cache dùng chung: khử trùng lặp request (dedupe), background refetch, xử lý nhất quán dữ liệu cũ.
- Chọn cấp độ khớp với độ phức tạp của sản phẩm: dùng thư viện nặng cho trang marketing 3 trang là lãng phí; tránh thư viện server-state trong dashboard lớn cũng lãng phí.
- **Áp dụng:** app Firebase bắt đầu bằng custom hook (ví dụ `useOrders`) bọc onSnapshot; khi nhiều màn hình cần cùng dữ liệu và cần cache/dedupe thì chuyển sang React Query (hoặc dùng cache của Firestore) thay vì mỗi màn hình tự fetch.

### Bài 21. The Four States of Data and Optimistic Updates (1:09)
- Mọi khung nhìn dữ liệu bất đồng bộ đều có ít nhất 4 trạng thái: **loading, error, empty và success**. Empty là trạng thái hay bị quên nhất: request thành công nhưng không có gì để hiển thị — thiết kế trạng thái empty để tránh màn hình đen và người dùng bối rối.
- **Optimistic update** cải thiện hiệu năng cảm nhận: khi người dùng thao tác, cập nhật UI ngay rồi mới gửi request ở nền; nếu request thất bại thì rollback và hiện lỗi. Mẫu này đòi hỏi quyền sở hữu rõ ràng của state tạm và một đường rollback đáng tin — không có rollback, optimistic update tạo ra "lời nói dối" khó khôi phục.
- **Áp dụng:** khi ghi Firestore (thêm/xóa/sửa), cập nhật UI ngay rồi rollback nếu write thất bại; luôn thiết kế đủ 4 trạng thái cho danh sách Firestore, đặc biệt là empty (ví dụ "Chưa có đơn hàng nào").

## Phần 6 — Real-World Patterns & Closing (5 bài, 5 phút)

### Bài 22. Designing Components by Knowledge, Not by Appearance (1:07)
- Quy tắc thiết kế hữu ích nhất: thiết kế component theo **những gì nó cần biết**, không theo vẻ ngoài của nó. Vẻ ngoài thay đổi, ranh giới tri thức ổn định hơn.
- Khi component biết quá nhiều (user identity, nội dung giỏ hàng, route hiện tại, feature flags) thì khó tái sử dụng và khó test. Tách theo tri thức: mỗi phần chỉ nhận thông tin cần cho quyết định của nó.
- God component tự bộc lộ: dài hơn 200 dòng, tích lũy nhiều useState, trộn fetch dữ liệu với logic và presentation, test cần setup lớn. Khi thấy dấu hiệu đó, tách trách nhiệm trước khi thêm tính năng mới.
- **Áp dụng:** component form trong app Firebase chỉ nhận dữ liệu form nó cần, không nhận cả user, cả giỏ hàng, cả feature flags; nếu file vượt ~200 dòng và nhiều useState thì tách.

### Bài 23. Composition Over Premature Context (0:54)
- Context mạnh và dễ lạm dụng; composition thường sạch hơn: truyền `children` hoặc dùng render props để component cha kiểm soát cấu trúc trong khi component con kiểm soát nội dung. Layout, modal và card hưởng lợi lớn từ kiểu này.
- Composition giữ luồng dữ liệu nhìn thấy được, context che giấu nó.
- Dùng context khi nhiều consumer ở xa cần cùng một giá trị hiếm khi thay đổi; ưu tiên composition khi quan hệ mang tính phân cấp và cục bộ.
- **Áp dụng:** Layout/Modal/Card trong app Firebase dùng `children` thay vì Context; chỉ dùng Context cho giá trị toàn cục hiếm đổi (auth, theme).

### Bài 24. Forms, Error Boundaries, and Refs (1:11)
- Form state là một domain riêng: nhiều field, rule validate, theo dõi touched/dirty, trạng thái submit — phức tạp mà useState thuần xử lý kém khi scale. Thư viện như **React Hook Form** tồn tại vì lý do này. Giữ form state gần form; đưa vào global store thường sinh nhiều vấn đề hơn là giải quyết.
- **Error boundary** bảo vệ phần còn lại của app khi một phần lỗi: hầu hết team hoặc bỏ qua, hoặc chỉ đặt một cái ở root. Các widget độc lập (chat, notification, embed bên thứ ba...) nên có boundary riêng để lỗi ở một chỗ không làm trắng cả màn hình.
- **Refs** có công dụng chính đáng: quản lý focus, đo layout, tích hợp thư viện imperative bên thứ ba, một số trường hợp animation; ngoài ra, với tới ref thường là dấu hiệu thiết kế có thể cải thiện.
- **Áp dụng:** form trong app Firebase dùng React Hook Form, state form giữ trong form; bọc Error Boundary riêng cho từng widget (ví dụ khung chat, khung thông báo) thay vì chỉ một boundary ở root; dùng ref cho focus/đo layout, không dùng ref để "chữa" luồng dữ liệu.

### Bài 25. Choosing Tools and Avoiding Hype (0:48)
- Lựa chọn công nghệ phải phục vụ team và sản phẩm, không phục vụ chu kỳ xu hướng. Khi chọn giữa CSS-in-JS, CSS modules, Tailwind hay cách khác, hãy hỏi về gánh nặng bảo trì, chi phí runtime, ảnh hưởng bundle và độ khớp với design system. Độ phổ biến là tín hiệu yếu.
- Quy tắc tương tự áp dụng cho state library, routing và data fetching tool: ưu tiên thứ team có thể làm nhanh và vẫn bảo trì được sau hai năm. Chu kỳ hype rất giỏi tạo ra technical debt.
- **Áp dụng:** với app Firebase, chọn stack team đã quen và bảo trì được (ví dụ Tailwind + React Query/Firestore listener) thay vì chạy theo thư viện đang hot; đánh giá bằng chi phí bảo trì/bundle chứ không bằng độ phổ biến.

### Bài 26. Closing — The Habits That Matter (1:09)
- Tổng kết: công cụ sẽ tiếp tục thay đổi, các câu hỏi vẫn hữu ích: State này có nên sống ở đây không? Side effect này có cần thiết không? Trách nhiệm của component này có quá rộng không? Việc tối ưu này đã được đo chưa? Sáu tháng nữa người khác có hiểu code này không?
- Code React tốt không chỉ là code chạy được — mà là code dễ thay đổi, dễ hiểu và khó phá vỡ. Chất lượng đó đến từ tư duy, không từ thư viện.
- **Ba thói quen mang theo:**
  1. Với mỗi component mới, hỏi nó cần biết gì.
  2. Trước khi viết effect, hỏi giá trị có tính được trong render không.
  3. Khi hiệu năng có vẻ sai, mở profiler trước khi tối ưu.
- Giảng viên mời đặt câu hỏi từ tình huống cụ thể của dự án mình vì scenario thật dạy nhiều hơn trừu tượng.
- **Áp dụng:** dán 3 thói quen này vào checklist review cho app Firebase.

## Áp dụng vào app React + Firebase của anh Hoai (tổng hợp)

1. **Checklist review trước mỗi lần merge** — bộ 6 câu hỏi bài 4 + 3 thói quen bài 26.
2. **Tổ chức theo feature** (`features/auth`, `features/orders`, `features/dashboard`); chỉ đưa vào `shared/` thứ thật sự dùng chung (khởi tạo Firebase, format ngày giờ); page chỉ điều phối, không ôm fetch + business rule + state form.
3. **Firestore là server state** — không nhét snapshot vào Redux/Zustand; dùng onSnapshot/React Query làm chủ cache; Context chỉ cho auth/theme; prop drilling 2–3 tầng là bình thường.
4. **Hiệu năng:** đo bằng Profiler trên production build trước; danh sách dài dùng virtualization + phân trang/limit query; gỡ useMemo/useCallback không có phép đo ủng hộ.
5. **Data flow:** onSnapshot/onAuthStateChanged trong useEffect có cleanup đúng; giá trị tính được thì derive trong render; mọi danh sách Firestore đủ 4 trạng thái loading/error/empty/success, ghi dữ liệu dùng optimistic update có rollback.
6. **Form & độ bền:** React Hook Form, state form giữ trong form; Error Boundary riêng cho từng widget; ref chỉ cho focus/đo layout; component vượt ~200 dòng + nhiều useState thì tách theo tri thức.

## Khóa tiếp theo ưu tiên học

- "React with Hooks for Beginners" (đăng ký đợt này, course ID 4276784), rồi "Python for Beginners [2025]: Zero to Hero" (course ID 6401091) và "AI for Beginners: From Zero to Understanding AI" (course ID 7383307).
