# Introduction to Pydantic AI Agent Framework in Python — Ghi chú

- Khóa học: Introduction to Pydantic AI Agent Framework in Python — Amine Baïna
- Link: https://www.udemy.com/course/introduction-to-agent-framework-pydantic-ai/
- 4 phần, 9 bài, 31 phút, 3,1★ (88 đánh giá), tiếng Anh, cập nhật 02/2025
- Đăng ký đợt 105 ngày 26/11/2026 — miễn phí sẵn, không cần mã (course ID 6342957)
- Đã học xong toàn bộ 9/9 bài, tiến độ Udemy 100% (26/11/2026 ~21:32–21:38). Học bằng transcript chính thức + video 2x; không làm bài tập/kiểm tra (khóa không có), không đánh giá sao.
- Lưu ý: transcript là phụ đề tự động nên có lỗi nhận dạng (vd "pedantic" thay cho "Pydantic") — ghi chú đã hiệu đính theo ngữ cảnh và code trên màn hình. Khi quay khóa này Pydantic AI còn early beta, API có thể đã thay đổi so với bản hiện tại.

## 1. Pydantic AI là gì

- Định nghĩa: "PydanticAI is a Python agent framework designed to make it less painful to build production grade applications with generative AI" — framework agent Python để xây ứng dụng production với LLM bớt đau đớn hơn. Giấy phép MIT.
- Bối cảnh: tác giả Pydantic (Samuel Colvin) phấn khích khi gặp FastAPI; gần như mọi framework agent/LLM trong Python đều dùng Pydantic, nhưng khi dùng LLM trong Pydantic Logfire thì không có công cụ nào cho cảm giác tương tự nên ông tạo ra Pydantic AI.
- Ưu điểm:
  - Do đội ngũ đứng sau Pydantic phát triển — lớp validation của OpenAI SDK, Anthropic SDK, LangChain, LlamaIndex, AutoGPT, Transformers, CrewAI, Instructor…
  - Model-agnostic: hỗ trợ OpenAI, Anthropic, Gemini (Google), Amazon, Grok (xAI), Mistral; có giao diện đơn giản để thêm model khác.
  - Type-safe; control flow và kết hợp agent bằng Python thuần (đúng best practice như mọi dự án không AI).
  - Validate response có cấu trúc bằng Pydantic; stream response, kể cả validate response có cấu trúc khi đang stream.
  - Dependency injection type-safe — phục vụ testing và phát triển lặp theo hướng đánh giá (eval-driven).
  - Tích hợp Logfire để debug và giám sát hiệu năng/hành vi của ứng dụng LLM.

## 2. Hello World (Session 2, 2:20)

Ví dụ tối giản nhất, từ trang ai.pydantic.dev/hello-world-example, file `hello_world.py`:

```python
from pydantic_ai import Agent

agent = Agent('gemini-1.5-flash', system_prompt='Be concise, reply with one sentence.')
result = agent.run_sync('Where does "hello world" come from?')
print(result.data)
```

- Kết quả: câu đầu tiên dùng "hello world" xuất hiện trong sách giáo khoa ngôn ngữ C năm 1974.
- Chỉ cần: import `Agent`, khởi tạo agent với tên model + `system_prompt`, gọi `run_sync`, đọc `result.data`.
- Muốn agent mạnh hơn cần thêm tool, dynamic system prompt và structured response.

## 3. Tools & Dependency Injection — agent hỗ trợ khách hàng ngân hàng (Session 3, 3:54)

File `bank_support.py` (từ trang Tools & Dependency Injection Example trên docs):

```python
from dataclasses import dataclass
from pydantic import BaseModel, Field
from pydantic_ai import Agent, RunContext

@dataclass
class SupportDependencies:
    customer_id: int
    db: DatabaseConn

class SupportResult(BaseModel):
    support_advice: str = Field(description='Advice written to the customer.')
    block_card: bool = Field(description="Whether to block the customer's card.")
    risk: int = Field(description='Risk level of query.', ge=0, le=10)

support_agent = Agent(
    'openai:gpt-4o',
    deps_type=SupportDependencies,
    result_type=SupportResult,
    system_prompt='You are a support agent in our bank, give the customer support and judge the risk level of their query.',
)
```

- `deps_type`: khai báo kiểu dependency được tiêm vào agent.
- `result_type`: ép LLM trả về đúng cấu trúc Pydantic model đã định (ở đây có ràng buộc `risk` 0–10 bằng `ge`/`le`).

## 4. Dynamic system prompt và tool (Session 4, 2:14)

```python
@support_agent.system_prompt
async def add_customer_name(ctx: RunContext[SupportDependencies]) -> str:
    customer_name = await ctx.deps.db.customer_name(id=ctx.deps.customer_id)
    return f"The customer's name is {customer_name!r}"

@support_agent.tool
async def customer_balance(ctx: RunContext[SupportDependencies], include_pending: bool) -> float:
    return await ctx.deps.db.customer_balance(
        id=ctx.deps.customer_id, include_pending=include_pending
    )
```

- Dynamic system prompt: hàm truy vấn tên khách từ DB qua dependency, trả chuỗi chèn vào system prompt (`{customer_name!r}` là định dạng repr).
- Tool: cho phép LLM tự gọi hàm lấy số dư, tham số `include_pending` do LLM tự quyết định.

## 5. Chạy agent (Session 5, 2:18)

```python
deps = SupportDependencies(customer_id=123, db=...)
result = await support_agent.run('What is my balance?', deps=deps)
print(result.data)
```

- Câu "What is my balance?": `support_advice='Hello John, your current account balance, including pending transactions, is $123.45.'`, `block_card=False`, `risk=1`.
- Câu "I just lost my card!": `support_advice="I'm sorry to hear that, John. We are temporarily blocking your card to prevent unauthorized transactions"`, `block_card=True`, `risk=8` — agent tự quyết định khóa thẻ và đánh giá rủi ro cao.
- Lưu ý trong docs: code minh họa rút gọn (thiếu định nghĩa `DatabaseConn`); bản đầy đủ của `bank_support.py` có trên trang docs.

## 6. Instrumentation với Pydantic Logfire (Session 6, 2:09)

File `bank_support_with_logfire.py` — chỉ cần thêm 3 dòng:

```python
import logfire

logfire.configure()
logfire.instrument_asyncpg()
```

- `instrument_asyncpg()` dùng cho database Postgres (driver asyncpg).
- Giao diện Logfire: dự án demo "Pydantic AI Demo", dashboard trực tiếp (live), cảnh báo (alerts), khám phá (explore), cài đặt, dòng thời gian (timeline) liệt kê các lần chạy (executions) và trace chi tiết từng bước thực thi (span).

## 7. Khám phá Logfire (Session 7, 4:22)

- Chạy bằng `uv run bank_support.py`; dự án Logfire: https://logfire.pydantic.dev/samuelcolvin/pydantic-ai-demo — hai lần chạy hiện trên timeline.
- Một execution gồm các bước: agent run prompt "What is my balance" → model request (run step 1) → handle_model_response → running tools → customer_balance → model request (run step 2).
- Span phụ: truy vấn kiểm tra kết nối asyncpg `SELECT 1 FROM pg_database WHERE datname = $1` (2 ms).
- Bấm vào span "agent run prompt" xem được: service name, Trace ID, Span ID, thời gian bắt đầu/kết thúc và thời lượng (vd ~2 giây), model OpenAI GPT-4o và toàn bộ messages: system prompt "You are a support agent in our bank. Give the customer support and judge the risk level of their queries", system prompt động "The customer's name is Anna", user prompt "What is my balance".

## 8. Phân tích sâu trace Logfire (Session 8, 7:17)

- Lần chạy "What is my balance": dynamic system prompt chạy `SELECT name FROM customer WHERE id = $1` lấy tên khách; model request → model structured response; chi phí token lần 1: request 173, response 15, tổng 188 token; tool call `customer_balance` với args JSON `{"include_pending": true}` → tool_return → truy vấn `SELECT balance, pending_balance FROM balances WHERE customer_id = $1` (Postgres); model request lần 2 → model structured response; chi phí lần 2: request 200, response 38, tổng 238 token; tool call `final_result` với args JSON chứa `support_advice`; kết quả cuối `SupportResult(..., block_card=False, risk=1)`.
- Lần chạy "I just lost my card": `support_advice` bị Logfire che (scrubbing: "The following data was redacted from the span attributes" vì giá trị chứa chuỗi trùng mẫu nhạy cảm), `block_card=True`, `risk=8`; giảng viên lưu ý kết quả này đáng nghiên cứu thêm (lần trước agent chỉ xin lỗi và nói sẽ khóa thẻ để chống gian lận, lần này nhắc tới vấn đề xác thực).
- Kết luận: Logfire rất hữu ích vì cho thấy chi tiết toàn bộ quá trình thực thi của agent.

## 9. Kết thúc (Session 9, 0:29)

- Giảng viên mời đánh giá và bình luận, hẹn gặp ở mini-course tiếp theo. Slide cuối: "PydanticAI — Agent Framework / shim to use Pydantic with LLMs"; badge: CI passing, coverage 98%, PyPI v0.0.12, Python 3.9–3.13, license MIT.

## Áp dụng ngay

- Mẫu agent `bank_support.py` là khung chuẩn để nâng cấp chatbot Gemini tối giản (khóa Master AI) lên Pydantic AI: `Agent` + `deps_type` + `result_type` + `@agent.tool` — dùng cho trợ lý trả lời bình luận, gợi ý tiêu đề/tóm tắt video.
- Pattern `result_type` (Pydantic model có `Field` mô tả + ràng buộc `ge`/`le`) áp dụng để ép LLM trả JSON có cấu trúc đúng định dạng: vd phân loại bình luận (mức độ ưu tiên 0–10, có cần trả lời không, hành động đề xuất).
- Dynamic system prompt (`@agent.system_prompt` + `RunContext`) để chèn ngữ cảnh riêng của từng video/kênh vào prompt mà không hard-code.
- Logfire (`logfire.configure()` + instrument driver DB) để trace toàn bộ lượt chạy agent: xem token từng bước, tool call nào chạy, câu trả lời nào bị redact — dùng khi debug agent chạy đêm/hàng loạt.
- Lưu ý thực tế: khóa quay lúc Pydantic AI còn early beta (v0.0.12) — khi áp dụng, đối chiếu API với docs hiện tại tại ai.pydantic.dev; key/model để ở biến môi trường, không hard-code.
