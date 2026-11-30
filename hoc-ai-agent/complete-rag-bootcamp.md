# Complete RAG Bootcamp: Build, Optimize, and Deploy AI Apps — Ghi chú học

- Khóa học: Complete RAG Bootcamp: Build, Optimize, and Deploy AI Apps (Data Science Academy, School of AI, 4,1★, 55 đánh giá, 11.427 học viên, cập nhật 10/2025, tiếng Anh, phụ đề tiếng Anh [Tự động])
- Link: https://www.udemy.com/course/complete-rag-bootcamp-build-optimize-and-deploy-ai-apps/
- Đăng ký 22/11/2026 ~06:35, mã NOVFREE01, 399.000₫ → 0₫, mã đơn 2228993871.
- Cấu trúc: 9 phần, 34 bài, 6 giờ 31 phút — P1 Introduction to RAG (4 bài, 30 phút); P2 Foundations of RAG Architecture (4 bài, 32 phút); P3 Working with Embeddings and Vector Databases (4 bài, 38 phút); P4 Building RAG Pipelines with LangChain (4 bài, 34 phút); P5 Enhancing RAG Performance (4 bài, 36 phút); P6 Deploying RAG Systems (4 bài, 44 phút); P7 Advanced & Hybrid RAG Techniques (4 bài, 1h04); P8 Real-World Use Cases (4 bài, 1h11); P9 RAG for Developers & Data Scientists + Capstone (2 bài, 43 phút).
- Yêu cầu: kỹ năng Python cơ bản; tò mò về AI/LLM; máy tính có internet; tài khoản miễn phí/dùng thử cho các công cụ (OpenAI...).
- Lưu ý: học bằng transcript chính thức (tab Phiên âm) được; bài "Hands on Lab" là bài viết (article), không có video/transcript — đọc trực tiếp nội dung bài viết.

## Phần 1 — Introduction to Retrieval-Augmented Generation (học xong 4/4, 22/11 ~06:55)

### Bài 1.1 — What is RAG? (10 phút)

- LLM như ChatGPT/Gemini chỉ biết những gì đã được huấn luyện — kiến thức đóng băng tại thời điểm huấn luyện; hỏi sự kiện xảy ra sau đó, hoặc hỏi chính sách nội bộ công ty, LLM hoặc nói "không biết" hoặc tệ hơn là bịa ra — hallucination (ảo giác): câu trả lời nghe đúng nhưng sai sự thật. LLM cũng không truy cập được dữ liệu riêng tư (tài liệu, sổ tay, lịch sử khách hàng của tổ chức).
- RAG (Retrieval-Augmented Generation) = cho AI một "bộ nhớ thời gian thực"/kết nối tri thức: khi người dùng hỏi, retriever tìm thông tin liên quan trong knowledge base (tài liệu công ty, PDF, cơ sở dữ liệu), rồi generator (LLM) đọc ngữ cảnh đó và soạn câu trả lời trôi chảy, chính xác. Thay vì đoán, mô hình căn cứ đáp án vào dữ liệu thật.
- Hai thành phần: Retrieval — tìm sự thật (tìm kiếm trong thư viện/cơ sở dữ liệu, thu thập thông tin liên quan nhất); Generation — phía sáng tạo (lấy thông tin đó soạn câu trả lời giống người). Sinh mà không có truy xuất thì nghe tự tin nhưng có thể sai/bịa. Quy trình: Retrieve → Read → Respond (Truy xuất → Đọc → Trả lời) — mọi câu trả lời đều căn cứ vào dữ liệu đã xác minh.
- So với fine-tuning: fine-tuning phải huấn luyện lại toàn bộ mô hình mỗi lần dữ liệu thay đổi — tốn sức mạnh tính toán, chi phí, thời gian (đôi khi hàng ngày/tuần chỉ để thêm vài tài liệu), và gây "catastrophic forgetting" (quên kiến thức cũ khi học kiến thức mới). RAG để nguyên mô hình và đưa tri thức tới nó: knowledge base cập nhật bất cứ lúc nào, hệ thống cải thiện ngay mà không cần huấn luyện lại — động, mở rộng được, tiết kiệm chi phí, minh bạch (mỗi câu trả lời truy vết được về tài liệu nguồn).

### Bài 1.2 — RAG System Overview (8 phút)

- Vòng lặp Retrieve → Read → Respond. Ba thành phần cốt lõi:
  - (1) Retriever — quan trọng nhất: tìm thông tin liên quan nhất với câu hỏi; dùng vector embeddings để đo độ tương đồng giữa các đoạn văn; so sánh câu hỏi với mọi embedding đã lưu và trả về các tài liệu/đoạn khớp ngữ cảnh nhất. Công cụ thường dùng: FAISS, Pinecone, Chroma, Weaviate. Nếu retriever lấy dữ liệu không liên quan, dù mô hình thông minh nhất cũng cho đáp án sai.
  - (2) Knowledge base — "bộ nhớ dài hạn": mọi tài liệu, trang web, tập dữ liệu được chuyển thành vector embedding để retriever tìm theo ý nghĩa thay vì từ chính xác; hỗ trợ gần như mọi loại dữ liệu (PDF, file text, bảng, API có cấu trúc); cập nhật liên tục — thêm dữ liệu mới, xóa thông tin lỗi thời mà không cần huấn luyện lại LLM.
  - (3) Generator — thường là LLM: đọc ngữ cảnh đã truy xuất, hiểu nó và tạo câu trả lời giống người, trôi chảy, chính xác và tự nhiên; thường dùng prompt templates để hướng dẫn mô hình trả lời nhất quán và dựa trên sự thật; cần cân bằng sáng tạo với độ chính xác sự thật.
- Ưu điểm tổng thể: động (thích ứng ngay với thông tin mới), chính xác (mọi đáp án có dữ liệu thật làm chỗ dựa), mở rộng được (xử lý hàng triệu tài liệu và truy vấn hiệu quả, tiết kiệm chi phí), minh bạch (cho thấy thông tin lấy từ đâu → người dùng tin tưởng hơn).

### Bài 1.3 — Applications of RAG (10 phút)

- Chatbot và trợ lý ảo: bot truyền thống kẹt khi câu hỏi nằm ngoài kịch bản — nghe máy móc, lặp câu trả lời mẫu, cho thông tin sai. Với RAG: truy xuất dữ liệu trực tiếp của công ty rồi soạn câu trả lời cá nhân hóa, tự nhiên, chính xác; bot tiến hóa theo thời gian thực → phản hồi nhanh hơn, giảm bực bội cho khách, giảm mạnh chi phí hỗ trợ.
- Hỗ trợ khách hàng: RAG lấy thông tin mới nhất từ tài liệu trực tiếp/cơ sở dữ liệu nội bộ trước khi trả lời → đáp án chính xác, tuân thủ, nhất quán với tiêu chuẩn mới nhất; nhiều công ty toàn cầu đã dùng RAG xử lý hàng nghìn ticket mỗi ngày với độ chính xác gần bằng con người.
- Quản trị tri thức doanh nghiệp: thông tin rải rác trên SharePoint, Confluence, PDF, báo cáo; RAG kết nối mọi nguồn dữ liệu nội bộ thành một trợ lý AI — phá vỡ silo dữ liệu, quyết định nhanh hơn dựa trên dữ liệu.
- Y tế và nghiên cứu: RAG kết nối AI trực tiếp tới nguồn y khoa đáng tin, tạp chí, kho thử nghiệm lâm sàng → lời khuyên/phân tích lâm sàng dựa trên phát hiện mới nhất, có bằng chứng và kiểm chứng được.
- Pháp lý và tài chính: RAG truy xuất tài liệu mới nhất và liên quan nhất từ cơ sở dữ liệu pháp lý/tài chính trước khi trả lời → mọi câu trả lời căn cứ vào bằng chứng thật (điều khoản hợp đồng, quy định tài chính); tóm tắt hợp đồng dài, kiểm tra khoảng trống tuân thủ, soạn thảo nhanh hơn.
- Giáo dục và nghiên cứu: RAG kết nối tới nguồn học thuật thật, bài nghiên cứu, sách giáo khoa → đáp án chính xác, có trích dẫn, phù hợp kiến thức mới nhất.
- Kết luận: cùng nguyên tắc truy xuất + sinh có thể chạy chatbot, trợ lý tìm kiếm doanh nghiệp hay trợ lý nghiên cứu y khoa; RAG nối khoảng cách giữa mô hình tĩnh và tri thức động.

### Bài 1.4 — Hands on Lab: Build Your First Mini RAG System using OpenAI API and FAISS (bài viết, 2 phút)

- Mục tiêu: hiểu RAG hoạt động thế nào; tải dữ liệu tùy chỉnh, chuyển thành embeddings, lưu vào vector database, truy xuất để trả lời câu hỏi theo ngữ cảnh; thấy sự khác biệt giữa câu trả lời LLM thường và câu trả lời có RAG.
- Phần 1: chứng minh thêm retrieval giúp chính xác hơn so với prompt LLM thuần. Mở Jupyter Notebook hoặc Google Colab; cài đặt `!pip install openai faiss-cpu tiktoken`; import openai, faiss, numpy, OpenAI; định nghĩa 3 tài liệu mẫu (định nghĩa RAG; "LangChain and LlamaIndex are popular frameworks for building RAG systems."; "Vector databases store text embeddings for efficient semantic search."); hỏi "What does RAG mean?" KHÔNG có retrieval bằng model gpt-4o-mini rồi in đáp án.
- Phần 2: triển khai từng bước pipeline RAG cơ bản — Embed → Store → Retrieve → Generate. Tạo embeddings bằng `text-embedding-3-small` (qua `get_embedding`); tạo chỉ mục FAISS `IndexFlatL2(dimension)` rồi `index.add(...)`; truy vấn "Explain what RAG is and name one framework.", lấy embedding của câu hỏi, tìm kiếm top k=2, nối các đoạn truy xuất thành context; sinh đáp án cuối bằng gpt-4o-mini với system prompt "Use the context to answer precisely." và user prompt chứa context + câu hỏi. Đầu ra kỳ vọng: câu trả lời theo ngữ cảnh, nhắc tới "Retrieval-Augmented Generation" và framework như LangChain/LlamaIndex.
- Phần 3 (thử thách): tải 3–5 bài Wikipedia hoặc PDF chính sách công ty; chia nhỏ thành các đoạn khoảng 200–300 từ; thay danh sách docs bằng văn bản của mình; chạy lại các bước RAG để xây trợ lý hỏi-đáp theo lĩnh vực. Sản phẩm nộp: file .ipynb hoặc link Colab đang chạy; 2 ảnh chụp màn hình: (1) đầu ra context đã truy xuất, (2) đáp án cuối do RAG sinh.
- Lưu ý: bài lab này mới chỉ đọc và tóm tắt — chưa thực thi code.

## Phần 2 — Foundations of RAG Architecture (học xong 4/4, 22/11 ~07:50)

### Bài 5 — 2.1 The Retrieval Process

- Retrieval là bước đầu quan trọng nhất; sparse (TF-IDF/BM25) theo từ khóa vs dense (embedding) theo ngữ nghĩa; chỉ số vector (FAISS, Pinecone, Chroma, Weaviate); đánh giá bằng precision, recall, top-k accuracy, latency.

### Bài 6 — 2.2 The Generation Process

- LLM tổng hợp ngữ cảnh thành câu trả lời tự nhiên; chất lượng phụ thuộc ngữ cảnh + cấu trúc prompt (câu hỏi + ngữ cảnh + chỉ dẫn), cửa sổ ngữ cảnh, grounding chống ảo giác, kỹ thuật temperature/trích dẫn/kiểm chứng sau sinh.

### Bài 7 — 2.3 Putting It Together

- Pipeline 6 bước và các tầng kiến trúc (UI, retrieval, generation, tích hợp, đánh giá); ví dụ truy xuất báo cáo bền vững của Tesla; 4 nhóm lỗi (đầu vào, truy xuất, sinh, hậu xử lý) và cách đánh giá.

### Bài 8 — Hands on Lab (bài viết, Udemy tự đánh dấu hoàn thành khi mở)

- Xây pipeline RAG mini bằng FAISS + OpenAI — embedding bằng text-embedding-3-small, tìm top-2, sinh đáp án bằng gpt-4o-mini trong hàm rag_pipeline; thử thách thay dữ liệu thật và so sánh có/không retrieval (chưa chạy code vì bài lab không yêu cầu nộp và không có API key trong phạm vi nhiệm vụ).

## Phần 3 — Working with Embeddings and Vector Databases (học xong 4/4, 22/11 ~08:53)

### Bài 9 — 3.1 What Are Embeddings?

- Embedding chuyển văn bản thành vector số nắm bắt ý nghĩa; các vector sống trong "không gian ngữ nghĩa", ý nghĩa tương tự nằm gần nhau (king–queen gần nhau, banana–keyboard xa nhau), nhờ đó AI làm được tìm kiếm ngữ nghĩa, gợi ý, truy xuất và RAG.
- Tìm kiếm từ khóa truyền thống chỉ khớp đúng từ, còn embedding khớp khái niệm; độ tương tự đo bằng cosine similarity (gần 1 = ý nghĩa gần giống nhau) hoặc khoảng cách Euclid.
- Phân biệt word embedding (Word2Vec, GloVe: mỗi từ một vector cố định, không hiểu ngữ cảnh) và sentence embedding (BERT, Sentence-BERT, OpenAI text-embeddings: cùng từ có vector khác nhau tùy ngữ cảnh) — loại sau là nền tảng cho RAG và tìm kiếm ngữ nghĩa.
- Đánh đổi về số chiều: càng nhiều chiều càng giàu ý nghĩa nhưng xử lý chậm và tốn lưu trữ hơn; trực quan hóa embedding cho thấy các ý tương tự tự gom cụm, và retriever tìm tài liệu có embedding gần nhất với truy vấn.

### Bài 10 — 3.2 Introduction to Vector Databases

- Vector database lưu và tìm embedding thay vì hàng/cột: truy vấn được chuyển thành vector rồi tìm vector gần nhất về ý nghĩa, ví dụ hỏi về banana vẫn trả về apple/mango dù từ đó không xuất hiện.
- Quy trình: dữ liệu → embedding → lưu thành các điểm trong không gian đa chiều kèm metadata → truy vấn cũng thành vector → tìm kiếm tương tự bằng cosine/Euclidean, dùng thuật toán lập chỉ mục như HNSW hay FAISS để tìm qua hàng triệu vector trong mili giây.
- Bốn thành phần: lớp lưu trữ, lớp lập chỉ mục (HNSW, IVF), query engine và lớp API; các công cụ phổ biến: Pinecone, FAISS, Weaviate, Milvus, Chroma — chọn theo ưu tiên tốc độ/mở rộng/đơn giản/linh hoạt.
- Vai trò trong RAG: vector database đóng vai retriever, trả các chunk liên quan nhất cho generator (LLM) để tạo câu trả lời chính xác, có căn cứ; không có retrieval thì generation chỉ là đoán.

### Bài 11 — 3.3 Building and Querying Vector Stores

- Kiến trúc chung 4 tầng: data ingestion → embedding generation → storage & indexing → query & retrieval; 5 bước xây dựng: thu thập dữ liệu → chunk thành mảnh nhỏ có ý nghĩa → tạo embedding cho từng chunk → lưu embedding kèm metadata (tiêu đề, document ID, timestamp) → kiểm thử và truy vấn.
- Metadata giúp nối embedding về nguồn gốc, lọc theo facet (ví dụ chỉ lấy tài liệu sau 2024) và xác minh nguồn trong RAG — embedding giúp AI hiểu, metadata giúp AI giải thích.
- Truy vấn: nhúng câu hỏi thành vector, so độ tương tự với mọi embedding đã lưu, trả top N kết quả gần nhất về ý nghĩa rồi đưa cho LLM làm ngữ cảnh.
- Ví dụ thực tế bằng Python + FAISS (nạp dataset, tạo embedding bằng OpenAI text-embedding-3-small hoặc Sentence Transformers, lưu vào FAISS index, truy vấn trong mili giây) và tối ưu hiệu năng bằng lập chỉ mục hiệu quả, giảm chiều (PCA, SVD), chèn theo batch, cache và benchmark.

### Bài 12 — Hands on Lab (bài viết, Udemy tự đánh dấu hoàn thành khi mở)

- Mục tiêu: hiểu embedding biểu diễn ý nghĩa ngữ nghĩa, tạo embedding bằng OpenAI API, lưu/lập chỉ mục trong FAISS, truy vấn bằng cosine similarity.
- Phần 1: cài đặt openai, faiss-cpu, numpy, pandas, matplotlib; tạo tập câu mẫu về mèo/chó và AI/ML; tạo embedding bằng text-embedding-3-small và so sánh độ tương tự — cặp câu về mèo giống nhau cao, câu về mèo so với câu về machine learning thấp.
- Phần 2: khởi tạo faiss.IndexFlatL2, thêm embedding, truy vấn "A sleepy kitten lying on a rug." để lấy về các câu về mèo — minh họa truy xuất theo ngữ nghĩa thay vì khớp từ khóa.
- Phần 3: xây lớp SimpleVectorStore tái sử dụng (add_texts, query với top_k=2), thử truy vấn về mèo; thử thách thêm: trực quan hóa bằng PCA/t-SNE và thử Chroma hoặc Pinecone thay FAISS.
- Chưa chạy code (bài lab không yêu cầu nộp, không có API key trong phạm vi nhiệm vụ).

## Phần 4 — Building RAG Pipelines with LangChain (học xong 4/4, 22/11 ~10:00)

### Bài 13 — 4.1 LangChain Core Concepts (11 phút)

- LangChain là một trong những framework mạnh nhất để xây ứng dụng RAG nâng cao; làm cho LLM không chỉ thông minh hơn mà còn có năng lực hơn — đóng vai trò orchestrator kết nối LLM với công cụ bên ngoài, nguồn dữ liệu và bộ nhớ, cho phép hệ AI suy nghĩ, truy xuất và phản hồi thông minh.
- 4 thành phần cốt lõi tích hợp: LLMs (bộ máy suy luận); Memory (lưu tương tác trước để giữ ngữ cảnh); Tools (truy cập dữ liệu thực và API); Retrievers (lấy thông tin liên quan từ vector database).
- Kiến trúc: tầng LM (lý luận — LLM xử lý chỉ dẫn, suy luận, sinh phản hồi); tầng Chain (xâu chuỗi nhiều nhiệm vụ/prompt thành workflow như Retrieve → Summarize → Answer); tầng Agent (quyết định động dùng công cụ nào, khi nào); tầng Memory (lưu tương tác trước, giữ ngữ cảnh qua các phiên như con người); tầng Tool (kết nối API, database, công cụ tìm kiếm, vector store).
- Chains: chuỗi các bước mà đầu ra bước này là đầu vào bước sau; nối prompt generation, retrieval, summarization thành trình tự logic (ví dụ: trả lời câu hỏi nghiên cứu — truy xuất → tóm tắt → tinh chỉnh thành đáp án); thiết kế linh hoạt giúp tái sử dụng và mô-đun.
- Agents: cho AI khả năng suy nghĩ và hành động; khác chains (workflow cố định), agents quyết định động từng bước theo tình huống — ví dụ hỏi "căn bậc hai của dân số New York là bao nhiêu?" — agent gọi search tool lấy dân số mới nhất, rồi calculator tính kết quả, rồi giải thích; chains có cấu trúc, agents thích ứng.
- Memory: chatbot truyền thống stateless — phiên mới là mất hết ngữ cảnh; các loại: Buffer memory (lưu toàn bộ lịch sử chat nguyên văn); Summary memory (nén hội thoại dài thành tóm tắt ngắn, giảm token mà giữ chi tiết chính); Vector store memory (lưu embedding của tin nhắn cũ, gợi lại thông tin tương tự về mặt ngữ nghĩa khi cần).
- Tools & Retrievers: tools là tiện ích/API bên ngoài agent có thể gọi — từ calculator đến API giá cổ phiếu thời gian thực; retrievers kết nối với tri thức đã lưu — lấy thông tin liên quan từ vector database, document store — cốt lõi của mọi pipeline RAG; không có tools và retrievers, LangChain chỉ là bộ não không tay, không bộ nhớ.
- Pipeline RAG hoàn chỉnh: user query → retriever tra cứu thông tin liên quan từ vector database/document store → ngữ cảnh đi qua LangChain (tầng giữa thông minh kết hợp suy luận, bộ nhớ, lựa chọn công cụ) → LLM sinh phản hồi có căn cứ, nhận thức ngữ cảnh, đáng tin cậy; bộ nhớ duy trì nhận thức qua nhiều tương tác; tools lấy dữ liệu mới, tính toán, tương tác API khi cần.
- Ẩn dụ: LangChain là nhạc trưởng của dàn nhạc — retriever, tools, LLM là nhạc cụ; riêng lẻ chỉ tạo âm thanh, cùng nhau tạo ra trí tuệ. Tổng kết: nếu AI là bộ não, LangChain là hệ thần kinh kết nối bộ nhớ, suy luận và cảm nhận thành một vòng lặp thông minh duy nhất.

### Bài 14 — 4.2 RAG Implementation with LangChain (11 phút)

- Phần thực hành xây hệ RAG thật bằng LangChain. RAG = Retrieval-Augmented Generation — LLM truyền thống chỉ sinh từ dữ liệu huấn luyện; RAG tăng cường bằng cách cho model truy cập nguồn dữ liệu ngoài.
- Pipeline: dữ liệu (PDF, tài liệu, database) → chunking thành đoạn nhỏ → chuyển thành vector embeddings (biểu diễn số nắm bắt ý nghĩa văn bản) → lưu trong vector database; khi người dùng hỏi, retriever lấy thông tin liên quan nhất; nội dung được truy xuất truyền cho LLM qua LangChain → đáp án cuối dựa trên sự kiện thật, không chỉ pattern; không retrieval, AI dựa vào trí nhớ; với RAG, AI suy luận từ tri thức.
- Chuẩn bị dữ liệu là nền tảng: tài liệu lộn xộn/thiếu/không nhất quán → retrieval và generation cũng không đáng tin; LangChain cung cấp document loaders (PDF, text file, web page, database); tiền xử lý: làm sạch text, loại bỏ ký tự không mong muốn; chunking chia tài liệu dài thành đoạn nhỏ, thường 500–1000 token, để LLM xử lý hiệu quả mà vẫn giữ ngữ cảnh; chất lượng retrieval phụ thuộc trực tiếp chất lượng dữ liệu — garbage in, garbage out.
- Embeddings: biểu diễn số của text nắm bắt ý nghĩa ngữ nghĩa dưới dạng vector đa chiều, cho phép đo độ tương đồng; LangChain dễ tạo embeddings bằng OpenAI embeddings, Hugging Face transformers, Cohere Embed API; lưu trong vector database như FAISS, Pinecone, Chroma; khi người dùng hỏi, retriever so sánh embedding của câu hỏi với mọi document embedding, tìm chunk liên quan nhất theo độ tương đồng; embeddings làm retrieval thông minh — hệ hiểu "AI course" và "machine learning class" liên quan về khái niệm dù từ không khớp; embeddings là cầu nối giữa ngôn ngữ và logic.
- Retrievers: đóng vai trò search engine — nhận query, chuyển thành embedding, so sánh với mọi document vector, chọn top match theo cosine similarity hoặc metric khoảng cách khác; LangChain có Vector Store Retriever (FAISS, Pinecone, Chroma) và Multi-Query Retriever; tinh chỉnh tham số quan trọng: K nhỏ có thể bỏ sót ngữ cảnh, K lớn gây nhiễu.
- Kết nối retriever với LLM: LangChain dùng RetrievalQA và Conversational Retrieval Chain — hợp nhất input người dùng với tài liệu được truy xuất thành structured prompt gửi cho LLM → đáp án grounded (được sự kiện hỗ trợ thay vì đoán); hỗ trợ nhiều chain type: stuff, MapReduce, refine.
- Multi-document retrieval: ứng dụng thực tế hiếm khi dựa vào một nguồn; LangChain xử lý qua MultiVector Retriever hoặc Parent Document Retriever — embed và index nhiều nguồn độc lập, hợp nhất thông minh kết quả khi truy vấn; model tổng hợp mọi thông tin thành đáp án mạch lạc, giàu ngữ cảnh.
- Tối ưu hóa: bắt đầu với chất lượng dữ liệu (text sạch, cấu trúc tốt → embedding tốt hơn); tinh chỉnh chiến lược chunking (chunk nhỏ chính xác hơn nhưng quá nhỏ mất ngữ cảnh — thử nghiệm overlap và token size); fine-tune tham số retrieval (số tài liệu trả về k, similarity threshold — cân bằng tốc độ và độ chính xác); thêm caching; dùng persistent vector storage; theo dõi metrics (precision at k, recall, user feedback).
- Tổng kết: RAG không phải setup một lần — là quá trình tiến hóa; RAG không chỉ là công nghệ, là sự tiến hóa trong cách AI học, bằng cách kết nối suy luận với thông tin.

### Bài 15 — 4.3 Adding Context and Metadata (10 phút)

- Xây hệ RAG, chỉ truy xuất tài liệu là chưa đủ; điều thực sự quan trọng là truy xuất đúng thông tin. Context cho dữ liệu ý nghĩa: cho model biết tại sao thông tin quan trọng, khi nào nên dùng và cách kết nối với câu hỏi người dùng (ví dụ: chatbot tài chính được hỏi về lợi nhuận quý — context giúp tập trung vào báo cáo công ty gần đây, không phải lời khuyên tài chính chung chung).
- Metadata tạo cấu trúc bằng cách gắn thẻ tài liệu (tác giả, ngày, chủ đề, phòng ban) → lọc kết quả chính xác; LangChain cho phép đính metadata vào document khi ingestion và dùng nó để tinh chỉnh retrieval; kết hợp context + metadata biến hệ RAG từ phản hồi thụ động thành knowledge engine chủ động.
- Metadata là "data about data": mô tả ai viết, khi nào tạo, về cái gì, từ đâu; như nhãn giúp retriever và model tìm chính xác thứ cần; có thể có cấu trúc (key-value JSON, database field) hoặc không cấu trúc (ghi chú mô tả); trong LangChain, metadata quan trọng cả khi ingestion và retrieval.
- Gắn metadata trong LangChain: mỗi document là Document object gồm page_content (text) và metadata (chi tiết mô tả); metadata gắn xuyên suốt pipeline từ tạo embedding đến lưu vector; khi retriever tìm kiếm, nó dùng các trường metadata để lọc kết quả — ví dụ chỉ lấy tài liệu finance năm 2024 của một tác giả cụ thể; metadata như GPS tag cho dữ liệu.
- Context window: giới hạn kỹ thuật quan trọng nhất khi làm việc với LLM — số token model xử lý cùng lúc, như bộ nhớ ngắn hạn; mỗi prompt gồm câu hỏi người dùng, tài liệu được truy xuất, lịch sử hội thoại; gửi quá nhiều thông tin, model phải bỏ nội dung đầu → mất chi tiết quan trọng hoặc lặp lại; RAG mạnh ở chỗ chỉ truy xuất ngữ cảnh liên quan nhất thay vì nhồi mọi thứ.
- Context injection: nội dung được truy xuất và metadata được hợp nhất trực tiếp vào prompt trước khi tới LLM, đảm bảo mọi đáp án đều grounded trong thông tin thật; dùng prompt templates như bản thiết kế cho việc xây message động — nhận tham số (context, source, author) và tự động điền lúc runtime (ví dụ: "Using the [source] report by [author], summarize the key findings from [date]") — cho model cấu trúc rõ ràng và cơ sở thực tế, giảm hallucination đáng kể.
- Dynamic context construction: truy xuất từ nhiều nguồn (PDF, SQL, API, knowledge base), xếp hạng để tìm phần liên quan nhất; retrievers và rankers xác định và ưu tiên top-k chunk tương tự ngữ nghĩa nhất; các chunk đã chọn có thể được tóm tắt/nén để vừa context window trước khi inject vào prompt.
- Context evaluation: đánh giá chất lượng ngữ cảnh theo 3 chiều — Relevance (nội dung được truy xuất có trả lời trực tiếp query không), Faithfulness (đáp án có trung thành với sự kiện được truy xuất không), Factual accuracy (các sự kiện có đúng và đã xác minh không); công cụ như precision at K, context recall, factual consistency scoring có thể tự động hóa, nhưng phản hồi con người vẫn đóng vai trò lớn, nhất là lĩnh vực phức tạp như luật/y tế; theo dõi liên tục hiệu suất retrieval giúp fine-tune chunking, retrievers và metadata filters.
- Tổng kết: context và metadata như mô liên kết giữa dữ liệu và AI; không có chúng, ngay cả model mạnh nhất cũng khó tìm ý nghĩa; cùng nhau biến khối lượng dữ liệu không cấu trúc lớn thành hệ tri thức thông minh — làm RAG pipeline không chỉ hoạt động được mà còn hiệu quả.

### Bài 16 — Hands on Lab (bài viết, 2 phút, Udemy tự đánh dấu hoàn thành khi mở)

- Tiêu đề lab: "Creating a Complete RAG System Using LangChain, FAISS, and OpenAI". Mục tiêu: hiểu các thành phần cốt lõi của LangChain (Document Loaders, Text Splitters, Embeddings, VectorStores, Retrievers, Chains); xây pipeline hỏi-đáp có retrieval-augmented; thêm metadata và context-aware generation để cải thiện phản hồi LLM.
- Phần 1 (LangChain Core Concepts): cài đặt `!pip install langchain openai faiss-cpu tiktoken`; import OpenAIEmbeddings, CharacterTextSplitter, FAISS, OpenAI, RetrievalQA, Document; tạo 3 sample documents (về RAG, LangChain, FAISS); chunk với CharacterTextSplitter (chunk_size=100, chunk_overlap=10) → nhiều chunk nhỏ sẵn sàng vector hóa.
- Phần 2 (RAG Implementation): tạo embeddings OpenAIEmbeddings (text-embedding-3-small), lưu FAISS, retriever similarity k=2; LLM gpt-4o-mini; build RetrievalQA chain (chain_type="stuff", return_source_documents=True); hỏi "What is the benefit of using LangChain in RAG?" → đáp án ngắn gọn, có căn cứ ngữ cảnh, tham chiếu cấu trúc mô-đun của LangChain và vai trò trong retrieval.
- Phần 3 (Context and Metadata): rebuild documents với metadata (source, category); tạo lại FAISS vectorstore; truy vấn "Which tool helps with efficient vector search?" → đáp án nhắc FAISS, metadata hiển thị nguồn "Meta Research".
- Bonus Challenge: thêm category mới ("Use Cases") và test độ chính xác retrieval; thay FAISS bằng Chroma hoặc Pinecone; đổi search_type thành "mmr" cho retrieval đa dạng. Deliverables: notebook hoàn chỉnh với embedded text chunks, RAG retrieval + response hoạt động, hiển thị metadata, screenshot câu hỏi/đáp án/ngữ cảnh được truy xuất kèm metadata.
- Chưa chạy code (bài lab không yêu cầu nộp, không có API key trong phạm vi nhiệm vụ).
- Tổng kết: đã dùng LangChain để xây và điều phối RAG pipeline; học cách embed, lưu trữ và truy xuất text liên quan theo ngữ cảnh; làm giàu phản hồi bằng metadata-aware retrieval, tiến tới hệ RAG doanh nghiệp thực tế.

## Phần 5 — Enhancing RAG Performance

### Bài 17 — 5.1 Advanced Retrieval Techniques (10 phút)

- Sparse (TF-IDF/BM25, khớp từ) vs dense (embedding, khớp nghĩa); hybrid kết hợp cả hai; bi-encoder (mở rộng tốt) + cross-encoder (suy luận sâu, dùng để rerank); LLM-based reranking; query expansion; multi-hop retrieval nối bằng chứng qua nhiều nguồn.

### Bài 18 — 5.2 Optimizing Context and Prompts (10 phút)

- Context là lõi suy luận; quản lý context window (token), chunking 200–500 token với cửa sổ chồng lấn; prompt engineering (template có cấu trúc {context}/{question}); LangChain PromptTemplate và chains (simple, sequential, router, custom) nối retriever–prompt–LLM thành pipeline mô-đun.

### Bài 19 — 5.3 Evaluation and Metrics (12 phút)

- Bốn trụ cột: relevance, factual accuracy, coherence, efficiency; metric retrieval (precision, recall, MRR, noise ratio) và generation (faithfulness, fluency, relevance, readability; BLEU, ROUGE, BERTScore); kết hợp human evaluation và automated evaluation; evaluation là quá trình liên tục, "nhịp tim của tiến bộ".

### Bài 20 — Hands on Lab (bài viết, 2 phút)

- Lab dạng bài viết, KHÔNG có video/transcript — đã đọc toàn bộ nội dung: triển khai hybrid và MMR retrieval, tối ưu prompt/context với gpt-4o-mini, đánh giá bằng cosine similarity so với ground truth (≥0.8 "Excellent Alignment"); code trong lab chỉ được đọc, không chạy thử.

## Phần 6 — Deploying RAG Systems (học xong 4/4, 22/11 ~11:41)

### Bài 21 — 6.1 Front-End Integration (14 phút)

- Front-end là cầu nối giữa người dùng và backend RAG, biến trí tuệ thô thành trải nghiệm tương tác liền mạch. Luồng dữ liệu: người dùng → front-end (chat box/dashboard) → API gateway → retrieval (vector DB) → generation (LLM, ví dụ GPT) → response handler định dạng → trả về giao diện theo thời gian thực.
- Framework: React (chat UI động, streaming từng token, dashboard), Vue.js/Angular (doanh nghiệp, module hóa), Streamlit (low-code, prototype nhanh, công cụ nội bộ), Next.js (SSR + React, khả mở rộng, SEO).
- API: REST (chuẩn HTTP, trả trọn vẹn mỗi request) và WebSocket (kết nối liên tục, streaming từng token); API mang theo ngữ cảnh, phiên, lịch sử hội thoại, metadata.
- Giao diện chat: streaming thời gian thực, panel hiển thị tài liệu/nguồn đã truy xuất (minh bạch, tạo niềm tin), phản hồi thumbs up/down, ghi nhớ ngữ cảnh, bố cục sạch, chỉ báo đang nhập. Hiển thị nguồn giúp người dùng kiểm chứng, debug lỗi truy xuất và tinh chỉnh relevance scoring.
- Vòng lặp phản hồi: mọi đánh giá đều là dữ liệu để cải thiện retrieval/generation, giảm ảo giác; bắt đầu đơn giản (thumbs up/down) rồi mở rộng dashboard phân tích.
- Lưu ý: transcript bài này có một câu lạ xen vào trong lời thuyết minh (hỏi về việc tạo ảnh slide 1600x900) — dường như là lỗi của giọng đọc AI trong bài giảng.

### Bài 22 — 6.2 Backend APIs (14 phút)

- Backend API là "hệ thần kinh"/bộ điều phối giữa UI và pipeline RAG — query đi qua API trước rồi mới tới LLM; đảm bảo định dạng nhất quán và giám sát độ trễ; tách biệt module để thay retriever/model mà không sửa toàn hệ thống.
- 4 lớp: Request (validate đầu vào + xác thực), Processing (chuẩn hóa text, thêm metadata), RAG core (retriever, vector DB, generator — embedding search, ranking, sinh có ngữ cảnh), Response (định dạng, kèm metadata: nguồn, timestamp, confidence score). Công nghệ: REST, GraphQL, gRPC.
- Endpoint: /query (trả đáp án + nguồn + confidence), /context (xem tài liệu đã truy xuất — minh bạch, đánh giá chất lượng retrieval), /feedback (thu phản hồi để cải thiện độ chính xác), /health (trạng thái, uptime, độ trễ).
- Tích hợp retrieval-generation: query → embedding → vector DB → chunk liên quan nhất → LLM sinh câu trả lời có căn cứ; retriever và generator liên kết lỏng; cache kết quả retrieval, log để giám sát/tinh chỉnh.
- Bảo mật: OAuth2/JWT, phân quyền theo vai trò, HTTPS, log mọi lần truy cập; tránh lộ API key ở front-end, không validate đầu vào là lỗi nghiêm trọng.
- Xử lý lỗi & logging: lỗi validate (400), timeout, lỗi xác thực, lỗi nội bộ (500); trả thông báo có ý nghĩa không lộ chi tiết hệ thống; log timestamp, route, session; công cụ ELK, Datadog, CloudWatch; retry cho lỗi tạm thời; che dữ liệu nhạy cảm trong log.
- Mở rộng & tối ưu: API gateway, load balancer, horizontal scaling (thêm instance) ưu tiên hơn vertical, cache Redis/Memcached, async task queue, batch request, ANN search, autoscaling, giám sát latency/throughput/error rate.

### Bài 23 — 6.3 Deployment & Scalability (14 phút)

- Triển khai đưa RAG từ prototype trên laptop thành dịch vụ production thời gian thực, có thể mở rộng; quy trình: containerize (Docker) → test tự động → deploy cloud/on-prem → giám sát hiệu năng & lỗi; mục tiêu: tự động hóa, khả mở rộng, bảo mật, giám sát liên tục.
- Kiến trúc: Monolithic (dễ lúc đầu, khó mở rộng), Microservices (từng service độc lập: retrieval, vector DB, generation — mở rộng tốt, cô lập lỗi), Serverless (AWS Lambda, chỉ chạy khi cần — tiết kiệm chi phí, tự scale).
- Containerization: đóng gói app + dependencies + runtime thành image nhất quán mọi môi trường; Docker, Kubernetes, Docker Compose; image nhỏ, tag version, registry riêng, tự động build qua CI/CD.
- CI/CD: commit GitHub → pipeline (GitHub Actions, GitLab CI, Jenkins) test độ chính xác retrieval/chất lượng trả lời → build container → deploy AWS/GCP/Azure; deploy staging trước rồi production kèm giám sát.
- Giám sát & logging: theo dõi response time, độ chính xác retrieval; Prometheus + Grafana, Elastic Stack/OpenTelemetry, CloudWatch/Azure Monitor; metric: latency, retrieval accuracy, failure rate, hài lòng người dùng; log cả hai lớp retrieval & generation, ẩn danh dữ liệu người dùng, cấu hình cảnh báo.
- Mở rộng: horizontal/vertical scaling, autoscaling, load balancing, cache embedding/kết quả truy vấn, batch processing; công cụ Kubernetes/Docker Swarm.
- Versioning model: semantic versioning, changelog + kết quả đánh giá mỗi phiên bản; MLflow, DVC, Weights & Biases; canary release, rollback tự động về phiên bản ổn định khi hiệu năng giảm.

### Bài 24 — Hands on Lab (bài viết, 3 phút)

- Lab dạng bài viết, KHÔNG có video/transcript — đã đọc toàn bộ nội dung. Mục tiêu: tích hợp front-end với model RAG đang chạy; xây/expose backend API cho retrieval+generation; deploy local hoặc cloud có khả mở rộng.
- Phần 1 — Front-End Integration (6.1): Streamlit app.py — cài streamlit, langchain, openai, faiss-cpu, tiktoken; OpenAIEmbeddings text-embedding-3-small, FAISS với 3 đoạn mẫu, retriever k=2, OpenAI gpt-4o-mini, RetrievalQA, st.text_input, spinner, st.success(result); chạy "streamlit run app.py".
- Phần 2 — Backend APIs (6.2): FastAPI rag_api.py — cài fastapi, uvicorn, langchain, openai, faiss-cpu; cùng thành phần RAG; Pydantic model Query; @app.post("/query") trả {"answer": result}; chạy "uvicorn rag_api:app --reload"; test bằng curl POST http://127.0.0.1:8000/query; kết quả JSON mẫu: {"answer":"FAISS is used for fast similarity search in RAG systems."}.
- Phần 3 — Deployment & Scalability (6.3): lựa chọn 1 Streamlit Cloud (push app.py lên GitHub, share.streamlit.io); lựa chọn 2 Render/Railway cho API (push rag_api.py + requirements.txt, start command "uvicorn rag_api:app --host 0.0.0.0 --port 8080", biến môi trường OPENAI_API_KEY); URL công khai ví dụ https://rag-demo.onrender.com/query. Thử thách thêm: nối Streamlit tới FastAPI bằng requests.post(api_url, json={"question": query}) — tách bạch front-end/backend, sẵn sàng deploy cloud.
- Sản phẩm bàn giao: app Streamlit đang chạy; endpoint FastAPI trả JSON; link deploy tùy chọn (Render/Streamlit Cloud/HF Spaces).
- Chưa chạy code (bài lab không yêu cầu nộp, không có API key trong phạm vi nhiệm vụ).

## Phần 7 — Advanced & Hybrid RAG Techniques (học xong 4/4, 22/11 ~12:43)

### Bài 25 — 7.1 Hybrid Search (15 phút)

- Kết hợp tìm kiếm từ khóa BM25 (khớp chính xác nhưng cứng nhắc, bỏ lỡ đồng nghĩa như doctor/physician) với tìm kiếm vector (hiểu ngữ nghĩa, tìm được cardiologist khi hỏi heart doctor, nhưng dễ nhiễu và tốn tính toán).
- Truy vấn chạy song song qua hai retriever rồi hợp nhất bằng fusion: weighted fusion (ví dụ 60% BM25 / 40% vector), Reciprocal Rank Fusion, chuẩn hóa điểm về cùng thang đo.
- Tối ưu bằng caching, dynamic weighting theo ý định truy vấn, tinh chỉnh embedding/ranking và giám sát độ trễ, tải index, độ chính xác; vòng cải tiến liên tục: phân tích truy vấn → tinh chỉnh retrieval → điều chỉnh trọng số → giám sát → học liên tục.

### Bài 26 — 7.2 Multi-Modal RAG (23 phút)

- RAG đa phương thức tích hợp thị giác–ngôn ngữ để hiểu, truy xuất và sinh đáp án từ văn bản, ảnh, biểu đồ, video, âm thanh cùng lúc (ví dụ: X-quang + bài báo y khoa → tóm tắt chẩn đoán; ảnh sản phẩm + tài liệu kỹ thuật → giải thích cách hoạt động). Cốt lõi là vision encoder + language model.
- Quy trình 4 giai đoạn: ingestion (mô tả ảnh bằng multimodal LLM), embedding (đưa văn bản và mô tả ảnh vào cùng không gian vector), retrieval (tìm cả đoạn văn, sơ đồ, ảnh theo ý nghĩa) và generation (tổng hợp đáp án giàu ngữ cảnh).
- Ba chiến lược: Unified Embedding (CLIP/ALICE nhúng chung text + ảnh), Primary Grounding/captioning (chuyển ảnh thành mô tả chữ rồi truy xuất bằng text — đơn giản nhưng có thể mất chi tiết hình ảnh) và Separate Stores (hai vector DB riêng rồi hợp nhất lúc suy luận).
- Case study VizRAG: nhúng toàn bộ trang tài liệu dưới dạng ảnh, giữ quan hệ không gian text–hình–sơ đồ, chính xác hơn 20–40% so với RAG chỉ dùng text và loại bỏ lỗi OCR; ứng dụng trong hỗ trợ khách hàng, tài liệu doanh nghiệp, y tế (X-quang/MRI + báo cáo lâm sàng) và thương mại điện tử.

### Bài 27 — 7.3 Agentic RAG (23 phút)

- Agentic RAG là RAG thế hệ tiếp theo — AI không chỉ truy xuất mà còn hiểu, suy luận và hành động như nhà nghiên cứu số: tự phát hiện khoảng trống, lập kế hoạch truy vấn, đánh giá độ tin cậy, truy xuất lại theo thời gian thực. Ba trụ cột: Retrieval, Reasoning, Action.
- RAG truyền thống như thủ thư siêu hiệu quả, tốt với câu hỏi đơn giản nhưng thiếu tự chủ và suy luận đa bước. Ba bước tiến: trí tuệ tự chủ, ra quyết định chủ động (vòng lặp suy luận–phản tư, chọn công cụ), khả năng điều tra.
- Pipeline 4 giai đoạn: initial retrieval → autonomous analysis → multi-agent collaboration (agent retrieval, reasoning, tóm tắt, validation đối chiếu nguồn) → iterative refinement. Bốn tính năng nền tảng: Planning, Reflection, Tool use, Multi-agent collaboration.
- Ứng dụng: Google (enterprise search), Microsoft Copilot (hỗ trợ khách hàng, thời gian phản hồi giảm gần 40%), JPMorgan Chase (tuân thủ và rủi ro). Thách thức: quản trị AI có đạo đức, chi phí tính toán, chuẩn hóa phối hợp giữa các agent, tích hợp đa phương thức.

### Bài 28 — Hands on Lab, Phần 7 (bài viết, 3 phút)

- Lab dạng bài viết, KHÔNG có video/transcript — đã đọc toàn bộ nội dung. Lab xây hệ RAG nâng cao gồm 3 phần:
  - (1) Hybrid Search — BM25Okapi + FAISS với OpenAIEmbeddings, hàm hybrid_search(query, alpha=0.5) chuẩn hóa và cộng điểm có trọng số, lấy top 2.
  - (2) Multi-Modal RAG — CLIP (clip-ViT-B-32) mã hóa ảnh và mô tả văn bản, tìm caption khớp nhất bằng cosine similarity rồi đưa cho LLM mô tả theo ngữ cảnh.
  - (3) Agentic RAG — knowledge base FAISS + RetrievalQA làm công cụ, agent zero-shot-react-description tự lên kế hoạch truy vấn, truy xuất rồi sinh đáp án.
- Bonus: mở rộng bằng Elasticsearch/Weaviate, thêm metadata ảnh + văn bản, Agentic RAG đa công cụ.
- Chưa chạy code (bài lab không yêu cầu nộp, không có API key trong phạm vi nhiệm vụ).

## Phần 8 — Real-World Use Cases (học xong 4/4, 22/11 ~12:43)

### Bài 29 — 8.1 Enterprise & Industry RAG Solutions (23 phút)

- Doanh nghiệp ngập dữ liệu nhưng tri thức kẹt trong silo; RAG truy xuất tri thức nội bộ thời gian thực rồi sinh đáp án theo ngữ cảnh. Ba rào cản: data silos, access delays, AI truyền thống thiếu ngữ cảnh.
- Bốn lợi thế: Accuracy (neo vào nguồn đã xác minh), Currency (thời gian thực), Specificity (chuyên ngành), Scalability.
- Pháp lý: trợ lý tài liệu pháp lý tiết kiệm tới 75% thời gian nghiên cứu, truy cập điều khoản nhanh gấp 3 lần (phân tích hợp đồng, tuân thủ quy định, án lệ). Y tế: hỗ trợ chẩn đoán, quản lý lịch hẹn, truy cập nghiên cứu mới nhất; ví dụ Rad Buddy (sức khỏe phổi).
- Doanh nghiệp: knowledge base RAG cho mọi nhân viên hỏi bằng ngôn ngữ tự nhiên, tóm tắt thời gian thực, truy cập phổ cập. RAG biến thông tin thành trí tuệ thúc đẩy kết quả: làm việc thông minh hơn, quyết định nhanh hơn, kết quả đáng tin và có thể truy vết.

### Bài 30 — 8.2 Security & Governance (23 phút)

- Bảo mật và quản trị là nền tảng của RAG doanh nghiệp: kiểm soát truy cập, mã hóa khi lưu trữ và khi truyền, ghi log/kiểm toán mọi tương tác; tuân thủ GDPR, HIPAA, SOC 2.
- Quyền riêng tư dữ liệu: rủi ro phơi bày dữ liệu nhạy cảm (PII, tài chính, độc quyền) và rủi ro truy xuất động; thực hành tốt gồm RBAC, data minimization/retention và mã hóa đầu-cuối.
- Tấn công đối kháng: model inversion (phòng thủ bằng differential privacy và output filtering) và prompt injection (phòng thủ bằng input sanitization và adversarial training); phòng thủ theo lớp.
- Tuân thủ: GDPR, HIPAA, SOX, NIST, PCI DSS, ISO 27001; chính sách dữ liệu, đánh giá rủi ro định kỳ, audit trail và báo cáo.
- Giám sát và ứng phó sự cố: real-time monitoring, threat detection bằng AI, playbook ứng phó, backup/restore/failover, phản hồi tự động.
- Tương lai: khung bảo mật thích ứng, công nghệ tăng cường quyền riêng tư (homomorphic encryption, differential privacy, federated learning), quản trị và đạo đức chủ động.

### Bài 31 — 8.3 Integrating RAG into Workflows (22 phút)

- Nhân viên mất gần 2 giờ mỗi ngày tìm thông tin trên Notion, Slack, Google Drive; RAG nối các silo thành một hệ thống tri thức thông minh duy nhất, trả lại thời gian và tăng tốc ra quyết định.
- Tích hợp Notion (knowledge base thông minh, tự động tạo task/cập nhật database), Slack (ingest tin nhắn qua API OAuth, đồng bộ có chọn lọc) và Google Drive (qua MCP server, tìm kiếm/tóm tắt docs và sheets).
- Ví dụ CodeLink: Slack bot RAG trả lời chính sách công ty từ Notion qua 5 bước Extract → Process → Store → Query → Generate, điều phối bằng n8n.
- Tự động hóa Q&A 6 bước: Authenticate & Connect (OAuth) → Ingest & Normalize → Chunk & Embed → Retrieve Semantically → Generate Answers → Deliver In-App.
- Best practices: xác thực an toàn (scope tối thiểu), pipeline bền bỉ (retry, giám sát lỗi), bảo mật cấp doanh nghiệp (SOC 2, mã hóa đầu-cuối, audit), điều phối mô-đun (n8n).
- Kiến trúc tổng thể 5 bước: Data Sources → Ingestion Pipeline → Vector Database → Query Interface → AI Response.

### Bài 32 — Hands on Lab, Phần 8 (bài viết, 3 phút)

- Lab dạng bài viết, KHÔNG có video/transcript — đã đọc toàn bộ nội dung. Lab RAG cấp doanh nghiệp gồm:
  - (1) RAG theo ngành — trợ lý tài chính nạp báo cáo bằng PyPDFLoader, chunk 800/overlap 100, OpenAIEmbeddings + FAISS, RetrievalQA với gpt-4o-mini, tóm tắt hiệu quả tài chính quý 3.
  - (2) Security & Governance — kiểm soát truy cập theo vai trò (analyst chỉ xem financial, executive xem thêm confidential; từ chối khi không đủ quyền), audit log (timestamp | user | query vào audit_log.txt), bộ lọc prompt chặn từ hạn chế (password, internal policy, personal data) chống prompt injection.
  - (3) Tích hợp workflow — Slack Notification Bot (slack_sdk, đăng báo cáo RAG lên #finance-insights) và xuất rag_reports.csv cho Power BI/Tableau.
  - (4) Bonus mini project: Healthcare RAG Assistant, Legal RAG System, Aviation Maintenance RAG, Customer Support RAG Chatbot.
- Chưa chạy code (bài lab không yêu cầu nộp, không có API key trong phạm vi nhiệm vụ).

## Phần 9 — RAG for Developers & Data Scientists + Capstone (học xong 2/2, 22/11 ~12:43)

### Bài 33 — 9.1 RAG for Developers & Data Scientists (21 phút)

- RAG nối LLM với dữ liệu riêng để có đáp án chính xác, truy vết được, cập nhật — thay vì fine-tune cho từng use case. Quy trình: load dữ liệu → lưu vào vector DB → truy xuất theo truy vấn → sinh đáp án có căn cứ.
- Tích hợp API/LLM: Connect your data (database, REST API, PDF, spreadsheet) → Fetch live data → Build seamlessly (LangChain, LlamaIndex hoặc pipeline tùy chỉnh).
- Ba framework: LlamaIndex (index và truy xuất dữ liệu chuyên ngành, tìm kiếm ngữ nghĩa, nhẹ và tùy chỉnh cao), Haystack (deepset, sẵn sàng sản xuất cho tìm kiếm và Q&A), Ollama (chạy mô hình cục bộ như Llama 3.1, riêng tư, hỗ trợ tới 128.000 token).
- LlamaIndex như thủ thư số: tổ chức dữ liệu thành index, chuyển thành vector embedding, truy xuất cực nhanh. LangChain (điều phối workflow, chaining task, agent đa bước) kết hợp với LlamaIndex (quản lý dữ liệu, indexing, retrieval) tạo kiến trúc RAG tốt nhất.
- Ví dụ xây ứng dụng hoàn chỉnh: Ollama + Llama 3.1 + LangChain + LlamaIndex — cài Ollama, load tài liệu bằng LangChain, index/retrieve bằng LlamaIndex, sinh đáp án bằng Llama 3.1.

### Bài 34 — 9.2 Capstone Project (23 phút)

- Capstone "Build an AI Knowledge Assistant" — xây trợ lý tri thức AI từ dữ liệu tùy chỉnh, kết hợp embedding, vector DB và LLM.
- Bước 1: chọn domain (tài liệu công ty, bài báo nghiên cứu, FAQ hỗ trợ, hướng dẫn sản phẩm). Bước 2: tạo embedding (chunking ngữ nghĩa, OpenAI text-embedding-004) và lưu vào vector DB (ChromaDB, Pinecone, Weaviate).
- Bước 3: logic retrieval & generation — query embedding → vector search → context injection → answer generation (Gemini 2.0 Flash, GPT-4 Turbo), giảm hallucination.
- Bước 4: xây chatbot frontend (Streamlit/Gradio cho prototype; FastAPI/Flask + React/Vue cho production), session memory, xử lý thời gian thực, fallback thông minh.
- Bước 5: đánh giá và tinh chỉnh — độ chính xác/liên quan (đánh giá bởi con người, BLEU/ROUGE), hiệu năng/mở rộng (độ trễ, tải), trải nghiệm người dùng (khảo sát, tương tác), vòng phản hồi lặp liên tục.
- Deliverables: GitHub repository, ứng dụng triển khai được (demo Streamlit/FastAPI), báo cáo kỹ thuật và video demo.
- Ví dụ thực tế: HP Printer Assistant (giảm 40% ticket hỗ trợ), medical triage, RAG trong học thuật (phân tích tiếng ồn đô thị, công cụ giáo dục tương tác).

## Tiến độ

- Đã học xong toàn bộ khóa: 34/34 bài (100%, 22/11 ~12:43), đủ điều kiện nhận chứng chỉ Udemy + School of AI (chưa bấm nhận chứng chỉ). Bài lab chỉ đọc, chưa chạy code (không có API key trong phạm vi nhiệm vụ).
- Xác minh lại 23/11 ~06:36: trang học hiện "Đã hoàn thành 34 trên tổng số 34", chứng chỉ đã có sẵn (chưa nhận); số "20/34" trong log udemy-enrolled.md là số liệu cũ, đã đính chính. Đợt này ôn lại bài 34 qua transcript chính thức.

## Áp dụng thực tế (dự kiến)

- RAG là kiến thức nền trực tiếp cho công việc AI agent của Hoai: xây trợ lý tra cứu tài liệu nội bộ, chatbot hỗ trợ khách hàng dựa trên dữ liệu thật thay vì fine-tuning tốn kém. Sau khi học xong P2–P4 (kiến trúc, embeddings/vector DB, LangChain) sẽ thử xây một mini RAG bằng OpenAI API + FAISS theo bài lab 1.4, dùng tài liệu thật (ghi chú học, kịch bản video) làm knowledge base.
