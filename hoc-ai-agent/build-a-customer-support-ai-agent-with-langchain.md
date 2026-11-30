# Build a Customer Support AI Agent with LangChain — Ghi chú học tập

- Khóa học: **Build a Customer Support AI Agent with LangChain** — Pawan Deore, 4,5/5 (16 đánh giá), 10 bài, 50 phút, tiếng Anh
- Link: https://www.udemy.com/course/build-a-customer-support-ai-agent-with-langchain/
- Repo chính thức: https://github.com/pavandeore/customer-support-ai-agent-langchain.git
- Học xong: 24/11/2026 ~09:04 — **10/10 bài, Udemy hiển thị "Đã hoàn thành 10/10"**.
- Cách học: video lỗi DRM trên trình duyệt cloud ("Không thể phát video được bảo vệ này", bài 8 "Lỗi video") nên học bằng transcript/phụ đề chính thức; bài 2, 3, 9 là bài viết, đọc trực tiếp. Transcript là phụ đề tự động nên có lỗi nhận dạng giọng nói, đã sửa các lỗi rõ ràng. Không bài nào transcript lỗi hiển thị nội dung bài khác.
- Lưu ý: thứ tự bài trong trình học là RAG (bài 4) → Escalation (bài 5) → Knowledge Base (bài 6), khác thứ tự logic trong mô tả khóa học.

## Tổng quan dự án

Xây agent hỗ trợ khách hàng end-to-end bằng **FastAPI + LangChain + OpenAI + ChromaDB**, cuối khóa thêm observability bằng **LangSmith** để trace từng cuộc gọi: tốn bao nhiêu tiền, tiêu bao nhiêu token.

Demo trên doanh nghiệp mẫu "SkillSync AI" (edtech): hỏi "Give me details about AI engineering" → agent trả về chương trình AI Engineering dài 4 tháng, chi phí 3.200 USD, lấy chính xác từ knowledge base (file FAQ chứa danh sách khóa học); hỏi chính sách hoàn tiền → agent tra knowledge base và trả về (được hoàn trong vòng 7 ngày).

Cấu trúc project:

```text
main.py            # FastAPI server, route GET / và POST /chat
agent.py           # LLM + retriever + hàm ask_support_agent
knowledgebase.py   # Build vector store từ data/FAQs.txt
requirements.txt
.env               # OPENAI_API_KEY + LangSmith keys (từ .env.example)
data/FAQs.txt      # Dữ liệu doanh nghiệp (demo chỉ 78 dòng)
chroma_db/         # Vector store (được tạo bởi knowledgebase.py)
UI.py / test.html / script.js   # Giao diện chat mẫu
```

Cài đặt: `python3 -m venv venv` → `source venv/bin/activate` → `pip install -r requirements.txt`; chạy server `uvicorn main:app --reload --port 8000`.

## Bài 1 — Introduction (1:38)

Giới thiệu dự án và demo cuối: agent trả lời đúng từ knowledge base, thêm LangSmith trace chi phí/token từng cuộc gọi. Bài 2 chỉ là bài viết mời đăng ký kênh YouTube giảng viên (không có nội dung kỹ thuật). Bài 3: cài Git + Python 3.12 trở lên; file project nằm trong mục Resources của Bonus Lecture.

## Bài 4 — Implementing RAG (13:52, bài kỹ thuật chính)

**Khái niệm:** dataset = toàn bộ tài liệu text liên quan tới doanh nghiệp. Khi người dùng hỏi (vd về phí), agent tự lấy câu trả lời từ dataset, độ chính xác cao. Kiến trúc RAG: lưu embeddings vào ChromaDB, chỉ lấy đoạn text liên quan rồi đưa cho LLM trả lời.

**main.py** (viết từ đầu):

```python
from fastapi import FastAPI
from pydantic import BaseModel
from agent import ask_support_agent

app = FastAPI()

class ChatRequest(BaseModel):
    message: str

@app.get("/")
def root():
    return {"message": "customer support agent running"}

@app.post("/chat")
def chat(request: ChatRequest):
    response = ask_support_agent(request.message)
    return response
```

**agent.py:**

```python
from dotenv import load_dotenv
load_dotenv()  # nạp OPENAI_API_KEY từ .env (key lấy ở platform.openai.com)
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain.chains import RetrievalQA

chroma_db_directory = "chroma_db"
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)  # rẻ, ổn định
embeddings = OpenAIEmbeddings()
vector_store = Chroma(persist_directory=chroma_db_directory,
                      embedding_function=embeddings)
retriever = vector_store.as_retriever(search_kwargs={"k": 3})  # top 3 chunk khớp nhất
qa_chain = RetrievalQA.from_chain_type(llm=llm, retriever=retriever)
```

- `gpt-4o-mini`, `temperature=0`: đáp án ổn định, tiết kiệm chi phí.
- `search_kwargs={"k": 3}`: lấy 3 kết quả khớp nhất với câu hỏi.
- Lưu ý: transcript bài 4 kết thúc ở dòng tạo `qa_chain`; hàm `ask_support_agent` được hoàn thiện ở bài 5.

## Bài 5 — Escalation Logic and Safety Controls (5:59)

Thêm tính năng **escalation** (chuyển cho người thật): khi người dùng không hài lòng và muốn nói chuyện với người thật, chỉ cần dùng từ khóa rõ ràng là cuộc trò chuyện được chuyển cho human.

```python
escalation_keywords = ["angry", "lawsuit", "human agent", ...]

def should_escalate(user_query):
    return any(word in user_query.lower() for word in escalation_keywords)

def ask_support_agent(query):
    if should_escalate(query):
        return {"success": True, "escalated": True,
                "answer": "<thông báo cố định về việc chuyển cho người thật>"}
    result = qa_chain.invoke(query)
    return {"success": True, "escalated": False, "answer": result["result"]}
```

- Việc đầu tiên trong `ask_support_agent` là kiểm tra escalation, trước khi gọi RAG.
- Muốn agent lấy được embeddings đúng thì ChromaDB phải có dữ liệu — do `knowledgebase.py` tạo (bài 6); `agent.py` chỉ trỏ đường dẫn tới vector store.

## Bài 6 — Building the Knowledge Base (8:38)

**knowledgebase.py:**

```python
from dotenv import load_dotenv
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

chroma_db_directory = "chroma_db"

def build_vector_store():
    loader = TextLoader("data/FAQs.txt")
    docs = loader.load()
    splitter = RecursiveCharacterTextSplitter(chunk_size=300, chunk_overlap=50)
    split_docs = splitter.split_documents(docs)
    embeddings = OpenAIEmbeddings()
    vector_store = Chroma.from_documents(documents=split_docs,
                                         embedding=embeddings,
                                         persist_directory=chroma_db_directory)
    print("Chroma DB vector created success")

if __name__ == "__main__":
    build_vector_store()
```

- Chạy: **dừng server main.py trước** (tránh lỗi), rồi `python3 knowledgebase.py` → thư mục `chroma_db` được tạo, embeddings lưu theo từng chunk.
- Sửa lỗi trong `agent.py`: `k` trong `search_kwargs` phải viết thường (`{"k": 3}`), `RetrievalQA` viết hoa R và QA.
- Kiểm thử qua POST /chat: "give me details of AI engineering" → đúng chương trình 4 tháng; "tell me all refund process" → hoàn tiền trong 7 ngày; "I want to talk to human agent" → `{"escalated": true, "success": true, "answer": "escalating to human agent"}`.

## Bài 7 — Real Life Product with UI (5:05)

Tích hợp agent vào trang mẫu `test.html` của SkillSync AI qua `script.js` (client nhúng bằng thẻ `<script src="script.js">`, cửa sổ chat pop-up hiện ra).

- Front-end chạy cổng 5504, back-end cổng 8000 → lỗi CORS. Sửa trong `main.py`:

```python
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True,
                   allow_headers=["*"], allow_methods=["*"])
```

Tạm cho phép mọi origin khi demo; production chỉ cho phép domain cụ thể.

- Sửa bug: gõ "hi" không hiện đáp án dù network đã có response — script dùng `data.response` trong khi API trả về trường `"answer"` → đổi thành `data.answer` là hiển thị đúng.
- Thử câu escalation qua UI → trả ngay "escalating to human agent".

## Bài 8 — Observability với LangSmith (2:58)

Thêm LangSmith: thêm `langsmith` vào `requirements.txt`, `pip install -r requirements.txt`, restart server — mọi request tới OpenAI sẽ đi qua LangSmith.

- Tạo project ở langsmith.com (Home → All Applications → Create New, tên "test"), chọn OpenAI → Generate API key → dán key vào `.env` (xem mẫu `.env.example`, cần thêm 4 giá trị).
- Demo: gửi "give details about AI engineering" → vào phần tracing thấy 1 trace mới, mất 8,4 giây để truy xuất, xem được chi phí, số token tiêu thụ, chi tiết input/output.

## Bài 9 — Installation & Project Repository (bài viết)

Cài Git + Python; clone repo; tạo `.env` từ `.env.example` và điền key thật; `python3 -m venv venv` → `source venv/bin/activate` → `pip install -r requirements.txt`.

## Bài 10 — Bonus: Custom MCP Server với FastMCP (12 phút)

Tạo MCP server to-do đơn giản, kết nối vào Claude:

```python
from fastmcp import FastMCP

mcp = FastMCP("Simple Note Taker")
notes = [{"id": 0, "text": "remember to deploy server"},
         {"id": 1, "text": "hit Apple at 5 a.m."}]  # note 2 nghe chưa rõ trong transcript

@mcp.tool
def get_notes() -> str:
    return "".join(f"{note['id']}: {note['text']}\n" for note in notes)

@mcp.tool
def add_note(text: str) -> str:
    new_id = len(notes)
    notes.append({"id": new_id, "text": text})
    return "Success! Saved note"

if __name__ == "__main__":
    mcp.run(transport="http", host="0.0.0.0", port=8000)
```

- Cài: `pip install fastmcp`; chạy `python3 ./main.py` (lần đầu lỗi do gõ sai `__main__`, sửa rồi chạy lại → server chạy cổng 8000).
- Claude không nhận URL localhost trực tiếp — cần URL HTTPS: `npm install -g localtunnel` rồi `lt --port 8000` → nhận URL HTTPS trỏ về server local.
- Trong Claude: Customize → Connectors → Add custom connector, tên "custom to do", remote server URL = `<URL HTTPS>/mcp` → Add → connect → hiện 2 tool `add_note` và `get_notes` → chọn Always allow.
- Kiểm thử: "show me my notes" → 2 note ban đầu; "add new note to write essay on Apple" → tool được gọi, note thêm vào bộ nhớ; "show me my notes" lại → tổng 3 note.

## Lưu ý thực hành rút ra

- Luôn tạo `.env` từ `.env.example` và dùng API key của chính mình (giảng viên dùng key thật trong video — không dùng lại).
- Chạy `python3 knowledgebase.py` TRƯỚC khi chạy server, và dừng server khi build vector store.
- `k` viết thường trong `search_kwargs={"k": 3}`; `RetrievalQA` viết hoa.
- Khi tích hợp UI: nhớ thêm `CORSMiddleware` và dùng đúng tên trường trả về là `"answer"` (không phải `"response"`).
- LangSmith chỉ hoạt động sau khi đã dán key vào `.env`, cài package `langsmith` và restart server.
- MCP server local cần localtunnel để có URL HTTPS thì Claude mới kết nối được.

## Áp dụng cho công việc của Hoai

1. **Mẫu agent RAG + escalation dùng ngay cho shop bot / kênh deal:** thay `data/FAQs.txt` bằng FAQ sản phẩm + chính sách kênh (giá, link, cách nhận ưu đãi), agent trả lời đúng từ dữ liệu thật thay vì bịa; câu giận dữ / đòi người thật → escalation về cho Niên/Hoai xử lý thay vì để bot trả lời bừa.
2. **LangSmith observability:** áp cho mọi agent đang chạy bằng LangChain (Văn Phòng AI, các pipeline) — trace chi phí/token từng cuộc gọi, phát hiện agent nào đốt token vô ích.
3. **FastMCP + localtunnel:** cách nhanh nhất để đưa tool nội bộ (vd tra cứu tiến độ video, tra cứu deal) vào Claude dưới dạng tool thật, không cần deploy server công khai — đúng hướng MCP server riêng đã ghi ở khóa MCP trước (tách tool thành MCP server thay vì hard-code vào agent).
4. **CORS + tên trường response:** bài học nhỏ nhưng hay gặp khi gắn UI chat vào FastAPI — kiểm tra `data.answer` khớp với JSON API trả về trước khi debug sâu.
