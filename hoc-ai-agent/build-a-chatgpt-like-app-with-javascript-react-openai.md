# Build a ChatGPT-Like App with JavaScript, React & OpenAI

- Giảng viên: Stephan Haewß — 4,4★ (257 học viên), cập nhật 10/2025, trình độ trung cấp, tiếng Anh, phụ đề tự động.
- Link: https://www.udemy.com/course/build-a-chatgpt-like-app-with-javascript-react-openai/
- Tiến độ: **12/12 bài (100%)** — học xong đợt 118, ngày 27/11/2026 (~58 phút, tốc độ 2x). Không có trắc nghiệm. Không đánh giá sao (bấm "Hỏi tôi sau" khi được hỏi sau Bài 3).
- Lưu ý kỹ thuật: video tải chậm (thường chỉ tải 4–13% rồi vừa tải vừa phát) nhưng đều phát được ở 2x. Nút "Chuyển đến bài giảng tiếp theo" bị nhảy cóc (sau bài 5 nhảy qua bài 6, sau bài 7 nhảy qua bài 8, sau bài 10 nhảy qua bài 11) — đã quay lại học đủ các bài bị nhảy; tiến độ cuối xác minh trên thanh bên là 12/12 (Phần 1: 4/4, Phần 2: 8/8).

## Nội dung từng bài

### 1. What's the course about? (2:18)
Dùng JavaScript, React, AstroJS và OpenAI API (API đứng sau ChatGPT) để xây app chat AI. Ban đầu khóa dự định 3 dự án, chương trình hiện tại chỉ còn 1 dự án: bản sao ChatGPT đơn giản. Chính kịch bản giới thiệu này do ChatGPT viết — minh chứng AI sinh văn bản giống người.

### 2. Tools used in this course (4:04)
Công cụ: JavaScript/Node.js, VS Code (không bắt buộc), React (frontend), AstroJS (server). Yêu cầu: biết JavaScript trên mức "hello world" (ES6: arrow function, const/let, destructuring, module, map/reduce); Node.js cơ bản; React cơ bản, nhất là hook useState, useEffect, useRef. Quản lý gói bằng npm (cũng có thể dùng yarn/pnpm). Vì sao chọn Astro thay vì Next.js: Next.js gắn chặt với React, còn Astro cho phép dùng nhiều frontend khác nhau (Solid, Vue, Svelte...), dựng nhanh, cấu hình ít — trọng tâm khóa là OpenAI API và nguyên lý LLM, không phải công nghệ server/frontend. Frontend có thể thay bằng Solid/Vue/Svelte hoặc thao tác DOM thuần vì UI rất cơ bản.

### 3. The OpenAI platform (5:53)
Ý cốt lõi: ChatGPT chạy bằng LLM của OpenAI; LLM chỉ làm một việc là hoàn thiện (complete) đoạn văn bản được đưa vào — "trò chuyện" thực chất là hoàn thiện toàn bộ lịch sử chat được gửi kèm, dự đoán từ tiếp theo có khả năng cao nhất dựa trên dữ liệu huấn luyện. Hệ quả: LLM không có trí nhớ — mỗi lần gọi API phải gửi kèm toàn bộ ngữ cảnh/lịch sử chat. Tài liệu: platform.openai.com/docs — có API reference, playground (thử gọi API không cần code), ví dụ Python/JS, thư viện, REST API (dùng được bằng curl/Postman). Đăng ký tài khoản (email/Google/Microsoft/Apple); lúc quay khóa, tài khoản mới được ~5 USD credit miễn phí để mua token (thông tin theo thời điểm quay, hiện tại có thể đã khác). Token ≈ từ nhưng có thể là một phần của từ; số token thường nhiều hơn số từ khoảng 1/3; cả token đầu vào lẫn đầu ra đều tính phí — lịch sử chat càng dài càng tốn tiền. Sau khi đăng ký thì tạo API key.

### 4. Important: Recent changes to the OpenAI API (and AstroJS) (bài đọc, 1:22)
OpenAI đã đổi API; module npm mới nhất (lúc viết bài là 4.20) không gọi được như trong video. API cũ 3.x vẫn dùng được tạm thời; dùng file package.json trong code mẫu rồi npm install thì vẫn chạy được. Giảng viên đã điều chỉnh code mẫu cho từng bài để có thể chọn phiên bản API. Thay đổi khi tạo đối tượng API: cũ — `import { Configuration, OpenAIApi } from "openai"; const configuration = new Configuration({ apiKey: "YOUR_API_KEY" }); const openai = new OpenAIApi(configuration);` — mới — `import OpenAI from "openai"; const openai = new OpenAI({ apiKey: "YOUR_API_KEY" });`. Gọi chat completion: cũ — `const completionResponse = await openai.createChatCompletion({ model: GPT_MODEL, messages }); let answerMessage = completionResponse.data.choices[0].message;` — mới — `const completionResponse = await openai.chat.completions.create({ model: GPT_MODEL, messages }); let answerMessage = completionResponse.choices[0].message;` (ngắn gọn hơn, nguyên lý không đổi). AstroJS: khi tạo project mới bằng `npm create astro` sẽ được phiên bản Astro mới, trong đó hàm xử lý request phải viết tên phương thức HTTP hoàn toàn bằng chữ hoa: `export async function GET({ params, url }) {...}` (tương tự với POST...).

### 5. Creating the basic AstroJS project (5:22)
Tạo app server AstroJS đầu tiên (server sẽ gọi OpenAI API và trả HTML + code React cho trình duyệt). Lệnh `npm create astro` rồi trả lời wizard: tên project/thư mục con "ai-chat", chọn mẫu "empty" (không dùng mẫu blog), cài dependencies: có, TypeScript: không, khởi tạo git: không. Kết quả: thư mục ai-chat có node_modules, public (chỉ có favicon.svg), src/pages/index.astro — file HTML mà Astro biên dịch và trả về trình duyệt. Chạy: `cd ai-chat`, `npm run dev` (script "dev" trong package.json gọi `astro dev`) → server ở localhost:3000. Trình duyệt hiện tiêu đề "Astro" từ index.astro; sửa thành "AI chatbot" rồi lưu — trang tự tải lại (hot reload).

### 6. Adding React to our project (4:50)
Dừng server, chạy `npx astro add react` và đồng ý các bước: tiếp tục, cài dependencies, sửa astro.config.mjs, sửa/tạo tsconfig.json. package.json có thêm react và react-dom v18 (kèm types). Tạo thư mục `components`, file `index.jsx` — component React chính. Trong `index.astro`, giữa cặp dấu `---`, import: `import App from "../components/index.jsx"` rồi dùng `<App client:only="react" />` — `client:only="react"` nghĩa là component chỉ render ở phía client, không render phía server (không SSR). Trong index.jsx ban đầu chỉ là: `export default function App() { return <div>App</div> }`. Khởi động lại server, trình duyệt hiện tiêu đề "AI chatbot" + chữ "App"; trong DOM, div nằm trong một "Astro Island" — gốc React của Astro; Astro có thể trộn Svelte/Vue/React trong các island.

### 7. Preparing to call the OpenAI API (10:07, bài dài nhất)
1. Đăng ký platform.openai.com (email/mật khẩu hoặc Google/Microsoft/Apple).
2. Tạo API key: bấm avatar người dùng → API keys → "Create new secret key", đặt tên (ví dụ "test key"). Sao chép ngay và cất cẩn thận — sau khi đóng hộp thoại chỉ còn thấy 2 ký tự đầu + 4 ký tự cuối; nếu mất phải tạo key mới. Giảng viên nói sẽ xóa key của mình trước khi phát hành video.
3. Cài gói: trong thư mục project chạy `npm install openai` (video dùng openai v3.3.0 — xem bài 4 để đổi sang v4).
4. Tạo file `src/pages/api/chat.js`: `import { Configuration, OpenAIApi } from "openai"; const configuration = new Configuration({ apiKey: "YOUR_API_KEY" }); const openai = new OpenAIApi(configuration);`.
5. Hàm `completeChat(newMessage)`: `await openai.createChatCompletion({ model: "gpt-3.5-turbo-0613", messages })` — model gpt-3.5-turbo-0613 là bản mới nhất lúc quay (hỗ trợ function calling); nếu chỉ ghi "gpt-3.5-turbo" thì sẽ trỏ tới model hiện hành tại thời điểm đó. `messages` là mảng lịch sử chat, ví dụ `[{ role: "user", content: "hello" }]`. Lấy câu trả lời: `completionResponse.data.choices[0].message.content` rồi return.
6. Trong handler GET: `const answer = await completeChat();` rồi trả về JSON. Thử nghiệm: gọi /api/chat bằng trình duyệt → nhận "Hello. How can I assist you today?" / "Hi there. How can I help you today?" — mỗi lần tải lại câu trả lời khác nhau (LLM không xác định). Lưu ý: API key của giảng viên có hiện trong video — tuyệt đối không dùng lại, phải dùng key của mình (giảng viên nói sẽ xóa key đó).

### 8. Adding an endpoint to the server (4:10)
Viết code server đầu tiên: trình duyệt gọi API của server → server gọi OpenAI API → trả chat completion. Trong thư mục `pages` tạo thư mục con `api`, trong đó là module JS `chat.js`, export hàm `get` — Astro hiểu rằng tại đường dẫn `api/chat` sẽ có một GET handler; gõ đường dẫn đó trên thanh địa chỉ trình duyệt là kích hoạt handler (trình duyệt gửi GET request). Hàm `export async function get({ request })` (async vì sau này dùng await) trả về `new Response(JSON.stringify({ answer: "Hello" }), { status: 200, headers: { "Content-Type": "application/json" } })` — body là chuỗi JSON, status 200 (OK), header Content-Type để trình duyệt biết body là JSON. Có thể đặt thêm header; status khác như 500 (lỗi server), 400/401... Thử: gõ /api/chat → nhận JSON `{ "answer": "Hello" }`. Quy ước: thư mục `api` chứa mọi hàm API (chat, và thêm sau này); ngoài `get` còn có thể export `post` — được gọi khi client gửi POST/PUT/DELETE.

### 9. Providing the user message to the OpenAI API (5:03)
Thay tin nhắn cố định "hello" bằng tin nhắn người dùng lấy từ tham số URL (query string sau dấu `?`). Astro cung cấp URL: trong `get({ request: req, url })`, dùng `url.searchParams.get("msg")` (tham số tên "msg" = message). Lỗi gặp trong bài: lần đầu chạy báo "Request failed with status code 400" vì completeChat vẫn được gọi mà chưa truyền msg (content là null). Sau khi sửa thành `completeChat(msg)`, thử `?msg=Hello` → chạy được. Nhưng server vẫn log msg = null — nguyên nhân: file astro.config.mjs chưa đủ, phải thêm `output: "server"` để bật server-side rendering; nếu không, Astro render trang tĩnh và không truy cập được URL/search params. Sau khi sửa config: thử `?msg=Hello world` → trả lời "So, how can I assist you today?"; thử "How is the weather today?" → "I'm sorry, but as an AI language model, I don't have real-time information... check a reliable weather web page..." — câu trả lời trung thực vì model không có dữ liệu thời gian thực. Đây là lần đầu chat thật với tin nhắn do người dùng cung cấp; component React sẽ gọi REST API này (bài sau).

### 10. Basic UI in React (7:15)
Mở rộng component React: ô nhập text, nút Send, div hiển thị kết quả. Luồng: người dùng nhập text → bấm Send → text gửi lên server → server gửi sang OpenAI API → trả lời về React → `setAnswer(answer)` → render lại, đáp án hiện trong div. Handler onClick là hàm async: `const response = await fetch("/api/chat?msg=" + input); const answerObject = await response.json(); setAnswer(answerObject.answer);` — lúc debug ban đầu hard-code `?msg=hello`; sau đó lấy giá trị thật bằng `useRef`: `const messageInput = useRef();` gắn `ref={messageInput}` vào input, `messageInput.current` chính là phần tử DOM của ô nhập, `messageInput.current.value` là nội dung người dùng gõ. Thử nghiệm: gõ "Hello" → "Hello. How can I assist you today?"; gõ "How is the weather today?" → "I'm sorry but as an AI I do not have real time information." — đều chạy. Code khung: `import { useEffect, useRef, useState } from "react"; const [answer, setAnswer] = useState(); const messageInput = useRef();` rồi render `<input ref={messageInput} type="text" /> <button onClick={...}>Send</button> <div>{answer}</div>`. Hạn chế nêu trong bài: đây mới chỉ là app "hỏi — đáp một lần", chưa phải chat thật — mỗi lần gửi chỉ gửi tin nhắn cuối, model chỉ hoàn thiện tin nhắn đó. (useEffect được import sẵn nhưng bài này chưa dùng — dùng ở bài 11.)

### 11. Saving the chat history (7:16)
Vấn đề: app hiện tại là "Ask Me Anything", không phải chat thật — không có trí nhớ, mỗi tin nhắn đều như tin nhắn đầu tiên. Hai lựa chọn lưu lịch sử: phía client (trình duyệt) hoặc phía server. Lưu phía server có lợi: không phải gửi lại toàn bộ lịch sử từ client mỗi lần, chỉ gửi tin nhắn mới nhất; có thể lưu vào database trên server và truy cập từ bất cứ đâu. Bài này dùng cách server: biến `let messages = [];` lưu lịch sử. Khi người dùng gửi tin nhắn mới: `messages.push({ role: "user", content: msg })` (đúng định dạng gửi cho OpenAI API), rồi truyền mảng `messages` vào `completeChat(messages)`. Khi nhận đáp án: `messages.push({ role: "assistant", content: answer })` (role "assistant"), rồi mới trả đáp án về trình duyệt; đồng thời `console.log(messages)` mỗi lần. Thử nghiệm chứng minh có nhớ: hỏi "How is the weather today?" → đáp án xin lỗi; hỏi tiếp "Can you recommend an app for it?" → "Certainly. Here are a few popular weather apps." — chữ "it" ở đây chỉ thời tiết ở câu trước, chứng tỏ lịch sử được dùng. Hạn chế: muốn quên lịch sử phải khởi động lại server (messages về mảng rỗng); giảng viên gợi ý hướng cải tiến là tạo một ID mới mỗi khi tải lại trang để reset. Tóm lại: đây đã là app chat thật — trò chuyện với model, lịch sử được lưu và dùng lại lần sau. Code lõi:

```js
let messages = [];
export async function get({ request: req, url }) {
  const msg = url.searchParams.get("msg");
  messages.push({ role: "user", content: msg });
  const answer = await completeChat(messages);
  messages.push({ role: "assistant", content: answer });
  return new Response(JSON.stringify({ answer }), { status: 200, headers: { "Content-Type": "application/json" } });
}
async function completeChat(messages) {
  const completionResponse = await openai.createChatCompletion({ model: "gpt-3.5-turbo-0613", messages });
  return completionResponse.data.choices[0].message.content;
}
```

### 12. How to proceed (bài đọc, 0:38)
Chúc mừng — đã xây xong chatbot AI đầu tiên có ghi nhớ lịch sử, dùng JavaScript, React, Astro, OpenAI API; đây là nền tảng của mọi hệ thống chat AI hiện đại. Muốn phát triển tiếp (cải thiện thiết kế, UX, giao diện), giảng viên đăng các bài tiếp theo và toàn bộ source code thành tài nguyên công khai miễn phí trên Skool (không cần đăng ký): "Build a ChatGPT-Like App with Astro, React & OpenAI" — có full codebase (kể cả các bài sắp tới), giải thích thêm và tài liệu bổ sung về OpenAI API.

## Lưu ý khi làm thật

- Code trong video dùng OpenAI API v3 và model gpt-3.5-turbo-0613 đã cũ — khi làm thật nên dùng cú pháp v4 ở bài 4 và model mới hơn, đồng thời kiểm tra lại giá/credit OpenAI hiện tại.
- Astro trong video là v2 (astro.config.mjs cần `output: "server"`); Astro mới yêu cầu handler GET/POST viết hoa.
- API key của giảng viên hiện rõ trong video bài 7/9 — không dùng lại; key phải ở phía server, không bao giờ để lộ trong code trình duyệt.

## Áp dụng cho Hoai

- Khung xương sẵn dùng: lấy đúng bộ khung Astro + React + endpoint /api/chat của khóa này làm "trợ lý AI nội bộ" cho kênh: một trang web nhỏ (chạy localhost hoặc deploy riêng) để nhập prompt → OpenAI trả về ý tưởng. Ví dụ: nhập chủ đề video → AI gợi ý 5 tiêu đề, hook 15 giây đầu, dàn ý kịch bản, mô tả + hashtag YouTube/TikTok; nhập transcript thô → AI tóm tắt, tách chapter, viết caption/mô tả.
- Lịch sử chat (bài 11) là phần quan trọng nhất cho pipeline: giữ `messages` (hoặc lưu vào file/DB) để AI nhớ bối cảnh cả series video, phong cách kênh, đối tượng khán giả; dùng system message (`{ role: "system", content: "..." }`) để "đóng vai" biên kịch/phong cách Hoai — ví dụ: "Bạn là biên kịch video YouTube tiếng Việt, giọng gần gũi, câu ngắn, hook mạnh trong 10 giây đầu". (Khóa không dạy system message, nhưng nó nằm ngay trong mảng messages nên thêm được.)
- Tách endpoint theo việc: giống thư mục `api/` trong bài 8, tạo thêm /api/title, /api/script, /api/caption — mỗi endpoint một nhiệm vụ, frontend React gọi bằng fetch với ?msg= như bài 10.
- Tiết kiệm token/chi phí (bài 3): lịch sử càng dài càng tốn tiền; nên cắt lịch sử (chỉ giữ 10–20 tin gần nhất), tóm tắt lịch sử cũ thành 1 tin system, dùng model rẻ cho việc vặt (tiêu đề, hashtag) và model mạnh hơn chỉ khi viết kịch bản dài.
- Những thứ khóa này CHƯA có, cần tự bổ sung trước khi dùng thật: hiển thị toàn bộ lịch sử chat trong UI (bài 10 mới hiện 1 đáp án cuối), nút "Đoạn chat mới" để reset messages (bài 11 nêu nhưng chưa làm), streaming (hiện chữ dần như ChatGPT thật), lưu lịch sử vào database/file thay vì biến trong RAM (khởi động lại server là mất hết), đăng nhập/giới hạn người dùng (không để lộ endpoint /api/chat công khai vì ai cũng gọi được và đốt tiền key của mình), và render markdown cho đáp án dài.
- Áp dụng nhanh nhất, ít code nhất: copy đúng 3 file của khóa (index.astro, components/index.jsx, src/pages/api/chat.js), đổi model sang model mới, thêm system prompt tiếng Việt về làm video, chạy `npm run dev` — có ngay một chatbot trợ lý viết kịch bản/tiêu đề chạy trên máy mình trong buổi chiều.
