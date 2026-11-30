# GLM-5.3-Flash From Scratch — Phần 1: Kiến trúc (đọc code)

- Khóa học: freeCodeCamp 44 phút, @vukrosic — "Build and Train a GLM-5.3-Flash Model From Scratch with Python".
- Repo: https://github.com/vukrosic/glm-5.3-flash-from-scratch (clone tại `~/workspace/knowledge/glm-5.3-flash-from-scratch/`, 11 MB).
- Phương pháp phần này: **chỉ đọc code** (không chạy train, không xem video). Mọi con số dưới đây đều lấy từ code/README trong repo, không bịa.
- Ghi chú tổng quan trước đó: `~/workspace/knowledge/hoc-glm-5.3-flash-from-scratch.md` — cuối file này có mục đối chiếu, sửa lại 4 điểm ghi chú cũ chưa chính xác.

## 1. Kết quả chính (theo README của repo)

Mô hình thu nhỏ học viết hàm Python đơn giản, chấm bằng **chạy code thật** (không phải chấm bằng LLM khác):

| Chỉ số | Trước RL | Sau RL |
|---|---:|---:|
| Greedy pass@1, 3 họ hàm đã train (24 bài) | 0/24 | **16/24** |
| Sampled pass@8, 3 họ đã train | 9/24 | **19/24** |
| Số completion đúng tuyệt đối (192 lần thử) | 13/192 | **88/192** |
| Sampled pass@8, cả 8 họ (64 bài) | 25/64 | **34/64** |

- So sánh cặp greedy: 16 bài khá lên, 0 bài tệ đi (p = 0,0000305).
- Nhưng có hồi quy: RL **không dạy được họ `even`**, và làm tệ đi trên 2 họ **chưa train** (`square`, `list_sum`) — gọi là nhiễu can thiệp (catastrophic interference). Đây là một phần của kết quả, tác giả không giấu.
- Giới hạn trung thực (README ghi rõ): benchmark chỉ có 8 họ hàm tổng hợp, số liệu này **không chứng minh khả năng code tổng quát**.

## 2. Bản thu nhỏ so với mô hình thật

| Thành phần | GLM-5.3-Flash thật | Bản thu nhỏ này |
|---|---:|---:|
| Tổng tham số | 320 tỉ | **25.730.592** |
| Tham số active / token | 18 tỉ | **9.805.344** |
| Số tầng | 45 | **12** |
| Attention | 34 linear + 11 sparse | **9 linear + 3 sparse** |
| Expert có định tuyến | 288, top-8 | **8, top-2** |
| Shared expert | 1 | **1** |
| Residual stream | 4 luồng mHC | **4 luồng, bản đơn giản hóa** |
| Tokenizer | byte-level BPE, vocab 154.880 | **byte thô UTF-8, vocab 260** |
| Context | tới 1M token | **192 token** |
| Đa phương thức | text, ảnh, video | **text + ảnh RGB 32×32 cố định** |

Tác giả ghi rõ trong README: đây là **bản triển khai để học, không phải bản sao chính xác**. Ví dụ: linear attention dùng ELU-feature (không phải KDA của GLM), sparse attention dùng cửa sổ cục bộ + neo cách quãng (không phải DeepSeek Sparse Attention có indexer), stream mixer dùng softmax học được (không phải công thức Sinkhorn đầy đủ của mHC).

## 3. Bản đồ repo — file nào làm gì

```
glm53_flash/
  __init__.py     — xuất public API của package
  tokenizer.py    — ByteTokenizer (vocab 260)
  model.py        — ModelConfig, RMSNorm, RoPE, LinearAttention,
                    SparseAttention, Expert, SparseMoE, HybridBlock,
                    HyperConnection, GLM53FlashFromScratch
  vision.py       — MiniVisionConfig, RGBPatchEmbedding, vision tower,
                    SpatialMerger2x2, MultimodalProjector,
                    VisionLanguageModel, bản baseline DirectPatch,
                    answer_only_labels
  tasks.py        — 8 họ hàm Python tổng hợp + chia split
  evaluator.py    — bộ kiểm tra code bằng AST + chạy unit test
  runtime.py      — lưu/nạp checkpoint, sinh text (generate_group)
scripts/
  train_pretrain.py — pre-train từ trọng số ngẫu nhiên
  train_rl.py       — post-train RLOO với reward chạy được
  train_vision.py   — train + so sánh 2 kiến trúc vision
  evaluate.py       — đánh giá greedy pass@1
  evaluate_passk.py — đánh giá sampled pass@k
  analyze_*.py      — phân tích kết quả thí nghiệm
  system_receipt.py — biên lai hệ thống
experiments/
  pretraining_data_diversity.py / pretraining_curriculum_order.py
                    — thí nghiệm pre-train trên mô hình mini 248.412 tham số
  full_25m_vision_digit_pilot.py — gắn vision vào đủ 12 tầng LM
tests/              — test_lab.py (5 kiểm tra), test_vision.py, test pilot
slides/             — slide HTML của khóa học + server chạy local
requirements.txt    — torch==2.5.1, numpy, matplotlib, pytest
run_gpu.sh          — wrapper chạy python (mặc định tìm venv /root/glm53-flash-venv)
```

Tổng ~3.833 dòng Python (package + scripts + experiments). Repo dùng **Python 3.12** (PyTorch 2.5.1 không có wheel cho Python 3.13).

## 4. Tokenizer — 1 byte = 1 token

File: `glm53_flash/tokenizer.py` — lớp `ByteTokenizer`, toàn bộ chỉ ~20 dòng.

- Vocab **260 token**: id 0 = pad, 1 = BOS, 2 = EOS, 3 = sep, còn lại id 4..259 = 256 giá trị byte UTF-8 (byte + 4).
- `encode(text)`: `text.encode("utf-8")`, mỗi byte thành 1 token. Không có từ điển học được, không BPE, biểu diễn được mọi văn bản chính xác.
- `decode(ids)`: đổi ngược token → byte, gặp EOS thì dừng, lỗi decode thì thay bằng ký tự thay thế.
- Cái giá phải trả: chuỗi dài hơn nhiều so với BPE. Ví dụ README đưa ra: `def increment(x):` với BPE của GLM thật chỉ 4 token, còn ở đây 17 token (1 token/byte ASCII). Vì vậy mô hình dự đoán **byte tiếp theo** (với code ASCII thì tương đương ký tự tiếp theo; với Unicode nhiều byte thì không).
- Lợi ích: ma trận embedding và ma trận đầu ra rất nhỏ (260 × 192), toàn bộ mô hình chỉ 25,7M tham số.
- Lưu ý: `sep_id = 3` được định nghĩa nhưng không dùng trong encode; nó chỉ bị cấm khi sinh text (cùng pad và BOS) trong `runtime.py`.

## 5. Kiến trúc mô hình — `glm53_flash/model.py`

### 5.1 Cấu hình mặc định (`ModelConfig`)

| Tham số | Giá trị | Nghĩa |
|---|---|---|
| `vocab_size` | 260 | vocab byte-level |
| `dim` | 192 | chiều ẩn của mô hình |
| `layers` | 12 | số tầng |
| `heads` | 6 | số head attention (mỗi head 32 chiều) |
| `expert_hidden` | 384 | chiều ẩn của mỗi expert (= 2 × dim) |
| `experts` | 8 | số expert có định tuyến |
| `top_k` | 2 | mỗi token đi qua 2 expert |
| `streams` | 4 | số luồng residual (hyperconnection) |
| `sparse_window` | 32 | cửa sổ cục bộ của sparse attention |
| `sparse_stride` | 32 | bước nhảy của neo (anchor) |
| `max_sequence_length` | 192 | context tối đa |

### 5.2 Embedding + weight tying

- `nn.Embedding(260, 192)` — mỗi token thành vector 192 chiều.
- **Weight tying**: ma trận đầu ra (`self.output`) **dùng chung trọng số** với embedding (`self.output.weight = self.embedding.weight`). Nghĩa là cùng một ma trận vừa "đọc" token thành vector, vừa "viết" vector thành xác suất token. Tiết kiệm tham số, và là một điểm thiết kế của GLM thật.
- Khởi tạo trọng số: mọi `nn.Linear` và `nn.Embedding` đều khởi tạo chuẩn N(0, 0.02).

### 5.3 RMSNorm

- Công thức: `x / sqrt(mean(x²) + eps) * weight`, eps = 1e-6, `weight` khởi tạo toàn 1.
- Khác LayerNorm ở chỗ **không trừ trung bình** (không center), chỉ chuẩn hóa theo độ lớn — nhẹ và nhanh hơn, là chuẩn trong các LLM hiện đại.
- Dùng ở: đầu mỗi attention (`attention_norm`), đầu mỗi MoE (`ffn_norm`), cuối mô hình (`final_norm`), và trong vision tower.

### 5.4 RoPE — vị trí xoay

- Hàm `apply_rope(q, k)`: tần số `1 / 10000^(2i/d)`, góc = vị trí × tần số; xoay từng cặp chiều chẵn/lẻ của Q và K bằng cos/sin.
- RoPE mã hóa vị trí **tương đối** (khoảng cách giữa 2 token) thay vì vị trí tuyệt đối — mô hình học "token này cách token kia bao xa" thay vì "token này ở vị trí số mấy".
- Áp dụng cho **cả 2 loại attention** (linear và sparse). Trong code **không có lớp NoPE nào** (xem mục 12.2).

### 5.5 Linear attention — attention tuyến tính

File: class `LinearAttention`.

- Ý tưởng: attention thường phải so từng token với mọi token trước đó (độ phức tạp O(n²)). Linear attention nén quá khứ thành một **trạng thái (state)** duy nhất — ma trận `KᵀV` tích lũy — rồi mỗi token mới chỉ cần nhân Q với state đó (O(n)).
- Cách làm trong code:
  1. Q, K, V từ một phép chiếu tuyến tính `qkv` (dim → 3×dim).
  2. Áp RoPE cho Q, K.
  3. Biến đổi đặc trưng dương: `elu(x) + 1` cho Q và K (để thay phép softmax bằng tích vô hướng của đặc trưng dương — đây là "kernel trick" của linear attention).
  4. `kv = cumsum(KᵀV)` theo chiều thời gian — đây chính là state tích lũy; `k_prefix = cumsum(K)` tương tự.
  5. Output = `(Q · kv) / (Q · k_prefix)` — tử số là thông tin lấy từ state, mẫu số chuẩn hóa giống softmax.
- Tính nhân quả (causal): vì dùng cumsum nên token tại vị trí t chỉ thấy state tích lũy tới t — không nhìn được tương lai.
- Đây **không phải** KDA (Key-Design Attention) chính xác của GLM thật — README ghi rõ chỉ mượn ý tưởng cấp cao.

### 5.6 Sparse attention — attention thưa

File: class `SparseAttention`.

- Ý tưởng: thay vì nhìn toàn bộ quá khứ, mỗi token chỉ nhìn **2 nhóm vị trí**: cửa sổ cục bộ gần nhất (32 token gần nhất) + các neo (anchor) cách quãng mỗi 32 vị trí (0, 32, 64, ...). Vừa nhớ chi tiết gần, vừa giữ được "mốc" xa.
- Cách làm: xây bảng chỉ số `_indices` cho từng vị trí, dùng `gather` để lấy K, V tương ứng, rồi attention softmax chuẩn (có chia `sqrt(head_dim)`).
- Khác linear attention: đây là attention softmax thật (có trọng số chuẩn hóa), chỉ là **thưa** — không nhìn hết quá khứ.
- Đây **không phải** DeepSeek Sparse Attention có indexer — README ghi rõ chỉ mượn ý tưởng.

### 5.7 Nhịp attention: 3 linear + 1 sparse

- Trong `GLM53FlashFromScratch.__init__`: tầng thứ `index` là sparse khi `(index + 1) % 4 == 0`, tức tầng 4, 8, 12 là sparse, còn lại linear.
- 12 tầng = **9 linear + 3 sparse**, lặp lại nhịp `linear, linear, linear, sparse` × 3 — đúng nhịp của GLM thật (34 linear + 11 sparse trên 45 tầng).
- Lý do thiết kế: linear attention rẻ (O(n), nhớ dài bằng state nén) nhưng "mờ"; sparse attention đắt hơn nhưng nhớ chính xác vị trí cụ thể. Xen kẽ để vừa nhanh vừa giữ khả năng truy hồi chi tiết.

### 5.8 MoE — Mixture of Experts + shared expert

File: class `Expert`, `SparseMoE`.

- Mỗi expert là một MLP kiểu SwiGLU: chiếu lên `up` (dim → 2×hidden = 768), tách làm đôi thành `gate` và `value`, tính `silu(gate) * value`, rồi chiếu xuống `down` (hidden → dim).
- Router: một phép chiếu tuyến tính (dim → 8), chọn **top-2** expert có điểm cao nhất, trọng số = softmax của 2 điểm đó.
- **Shared expert**: 1 expert luôn chạy cho mọi token (không qua router) — nó học kiến thức chung, còn 8 expert kia chuyên môn hóa.
- Chỉ 2/8 expert chạy mỗi token → tham số active/token chỉ ~9,8M trong tổng 25,7M.
- `usage`: đếm mỗi expert được chọn bao nhiêu lần, dùng cho **router balance loss** (xem mục 9) — phạt khi router dồn hết token vào vài expert, ép phân bổ đều.
- Tính toán bằng vòng lặp Python qua 8 expert (`torch.where` + `index_add_`) — dễ đọc nhưng chậm; code ưu tiên dễ hiểu hơn tốc độ.

### 5.9 HyperConnection — 4 luồng residual

File: class `HyperConnection`.

- Thay vì 1 luồng residual như Transformer thường (x + block(x)), mô hình giữ **4 luồng song song**.
- Mỗi tầng: trộn 4 luồng thành 1 bằng trung bình có trọng số (trọng số = softmax của `input_logits` học được, khởi tạo từ 0,1 xuống -0,1), cho qua `HybridBlock`, rồi cộng kết quả trở lại cả 4 luồng với trọng số định tuyến riêng (softmax của `output_logits`).
- Trực giác: thông tin có nhiều "đường đi" qua mạng, mỗi tầng học cách trộn và phân phối lại — giống ý tưởng manifold-constrained hyperconnections của DeepSeek, nhưng README ghi rõ đây là **bản đơn giản hóa** (không phải công thức Sinkhorn đầy đủ).
- Mỗi tầng là một `HyperConnection` bọc một `HybridBlock` (attention + MoE).

### 5.10 Một tầng đầy đủ (`HybridBlock`) + toàn mô hình

```
HybridBlock (1 tầng):
  x ──► RMSNorm ──► Attention (linear hoặc sparse) ──► cộng residual
    ──► RMSNorm ──► MoE (top-2 + shared) ──► cộng residual

GLM53FlashFromScratch.forward_embeddings(embedded):
  embedded [batch, time, 192]
    → nhân bản thành 4 luồng [batch, time, 4, 192]
    → qua 12 tầng HyperConnection (tầng 4, 8, 12 dùng sparse attention)
    → lấy trung bình 4 luồng → RMSNorm cuối
    → LM head (tied với embedding) → logits [batch, time, 260]
```

- `forward(input_ids)`: chỉ là `forward_embeddings(embedding(input_ids))`.
- Hàm `forward_embeddings` nhận embedding đã tính sẵn — đây là điểm nối để **vision gắn vào** (vision thay embedding của các token ảnh bằng vector ảnh, xem mục 6).
- `parameter_counts()`: trả về tổng tham số và ước tính active/token = tổng − routed + routed × top_k/experts.

## 6. Luồng dữ liệu tổng thể (text)

```
                    ┌─────────────────────────────┐
                    │  TEXT: "def increment(x):"  │
                    │  → ByteTokenizer: 17 token  │
                    └──────────────┬──────────────┘
                                   ▼
                    ┌─────────────────────────────┐
                    │  IMAGE (nếu có): 32×32 RGB  │
                    │  → 64 patch → 16 token ảnh  │
                    └──────────────┬──────────────┘
                                   ▼
              ┌────────────────────────────────────────┐
              │  Embedding (260 × 192, tied với head)  │
              │  → nhân bản thành 4 luồng residual     │
              └───────────────────┬────────────────────┘
                                  ▼
              ┌────────────────────────────────────────┐
              │  Tầng 1-3:  LinearAttention + MoE      │
              │  Tầng 4:    SparseAttention + MoE      │
              │  Tầng 5-7:  LinearAttention + MoE      │
              │  Tầng 8:    SparseAttention + MoE      │
              │  Tầng 9-11: LinearAttention + MoE      │
              │  Tầng 12:   SparseAttention + MoE      │
              └───────────────────┬────────────────────┘
                                  ▼
              ┌────────────────────────────────────────┐
              │  Trung bình 4 luồng → RMSNorm          │
              │  → LM head (tied) → logits [B, T, 260] │
              │  → dự đoán byte tiếp theo              │
              └────────────────────────────────────────┘
```

## 7. Vision — biến ảnh thành token

File: `glm53_flash/vision.py`. Có **2 kiến trúc**: bản "faithful" (theo đúng cấu trúc GLM thật, thu nhỏ) và bản baseline "direct patch" (đơn giản, để đối chứng).

### 7.1 Bản faithful (`VisionLanguageModel` + `MiniGLMVisionEncoder`)

Cấu hình `MiniVisionConfig` (mặc định trong `train_vision.py`): ảnh 32×32 RGB, patch 4×4, hidden 24, 2 block, 4 head, intermediate 48, merge 2×2, projector intermediate 64.

```
Ảnh RGB 32×32×3
  → Conv2d patch 4×4 (stride 4): 8×8 = 64 patch token (hidden 24)
  → + bảng vị trí 2D học được (không dùng RoPE)
  → 2 block Vision Transformer (bidirectional — nhìn cả 2 chiều,
    khác attention ngôn ngữ chỉ nhìn quá khứ; mỗi block: RMSNorm
    cho Q/K theo từng head + SwiGLU MLP)
  → RMSNorm sau vision
  → SpatialMerger2x2: gộp mỗi cụm 2×2 patch thành 1 token
    (64 → 4×4 = 16 token) bằng Linear
  → MultimodalProjector: Linear → LayerNorm → GELU → MLP SwiGLU
    (đưa vector ảnh về đúng chiều 192 của LM)
  → 16 token ảnh
```

Cách gắn vào câu: `build_multimodal_input_ids` chèn chuỗi `<image_start> <image>×16 <image_end>` vào sau BOS (hoặc đầu câu nếu không có BOS). Ba id đặc biệt này nằm **ngoài vocab 260**: start = 260, placeholder = 261, end = 262 — vì vậy mô hình đa phương thức cần `vocab_size = 263`. Khi chạy, `embed_multimodal` thay embedding của 16 token placeholder bằng 16 vector ảnh thật (dùng `masked_scatter`), rồi đưa vào `forward_embeddings` như bình thường.

### 7.2 Bản baseline (`DirectPatchVisionLanguageModel`)

- Không có vision tower: Conv2d patch 8×8 chiếu thẳng ảnh thành 16 token (chiều 192), cộng thêm vị trí + vector "modality" học được, rồi **nối trước** text (không chèn placeholder).
- Kết quả thực nghiệm (1 seed, 120 bước, batch 40, CPU): baseline thắng bản faithful trên bài toán nhỏ này — faithful 0/200 → 119/200 (loss 5,5809 → 1,1618), baseline 0/200 → 189/200 (loss 5,5758 → 0,9608). Tác giả ghi rõ: điều này **không chứng tỏ** cấu trúc của GLM thật kém hơn — chỉ là cấu trúc phức tạp hơn chưa phát huy tác dụng với mô hình và ngân sách train quá nhỏ. Bài học: kiến trúc "đúng" không tự động thắng khi scale quá nhỏ.

### 7.3 Pilot gắn vision vào đủ mô hình 25,7M

File: `experiments/full_25m_vision_digit_pilot.py`.

- Lấy checkpoint pre-train bước 100 của mô hình ngôn ngữ đầy đủ (12 tầng), gắn vision encoder faithful vào.
- Chỉ train: vision encoder + tầng LM cuối + norm cuối + embedding/head (tied); **11 tầng LM đầu đóng băng**.
- Kết quả: 40 bước, batch 10, lr 0,001, 37 giây trên Apple Silicon MPS — độ chính xác chữ số 0/100 → **40/100**, loss 8,389 → 1,555.
- Giới hạn: không lưu trọng số, 1 seed, không có baseline đối chứng, các lớp chữ số giống nhau giữa train và test. Chỉ chứng minh "ghép được và học được", chưa chứng minh khả năng vision tổng quát.
- Loss khi train vision: chỉ tính loss trên **token đáp án** (`answer_only_labels` — mọi vị trí prompt/ảnh/boundary bị mask bằng -100, chỉ token đáp án mới tính loss).

## 8. Dữ liệu — không cần tải dataset

File: `glm53_flash/tasks.py`. Toàn bộ dữ liệu **sinh ra bằng code**, không tải từ đâu.

### 8.1 Tám họ hàm

| Họ | Việc cần làm | Thân hàm mẫu |
|---|---|---|
| `increment` | x + 1 | `return x + 1` |
| `double` | x × 2 | `return x * 2` |
| `square` | x² | `return x * x` |
| `absolute` | \|x\| | `return -x if x < 0 else x` |
| `nonnegative` | kẹp ≥ 0 | `return x if x > 0 else 0` |
| `even` | x có chẵn không | `return x % 2 == 0` |
| `reverse` | đảo chuỗi | `return text[::-1]` |
| `list_sum` | tổng list | `return sum(values)` |

- Mỗi họ có 2 cách diễn đạt mô tả + 3 test case ẩn (input → output).
- Tên hàm **ngẫu nhiên mỗi lần sinh**: tiền tố họ + 7 chữ cái thường (ví dụ `increment_abcdxyz`). Mục đích: mô hình không thể học thuộc tên hàm, buộc phải đọc mô tả.
- Prompt mẫu:
  ```
  # Complete this Python function.
  # Return x plus one.
  def increment_abcdxyz(x):
  ```
  Đáp án đúng là phần thân hàm (ví dụ `\n    return x + 1\n`).

### 8.2 Chia split — chống học thuộc lòng

| Split | Seed | Dùng để |
|---|---|---|
| `pretrain` | 42 | sinh ví dụ pre-train |
| `dev` | 1701 | chọn checkpoint / siêu tham số |
| `final` | 2909 | (dự phòng) |
| `rl` | 3907 | prompt train RL |
| `confirm` | 8123 | **đánh giá cuối, chỉ mở 1 lần** |

- Mỗi split có seed khác nhau → tên hàm và thứ tự ví dụ khác nhau → mô hình không thể nhớ đáp án từ lúc train để gian lận lúc test.
- Quy trình đúng: pre-train → chọn checkpoint bằng **dev** → RL trên **rl** → chỉ khi mọi lựa chọn đã chốt mới mở **confirm**. Mở confirm sớm để chọn checkpoint là gian lận phương pháp (tác giả nhấn mạnh điểm này trong TUTORIAL).

## 9. Pre-training — `scripts/train_pretrain.py`

- Khởi tạo ngẫu nhiên → học dự đoán byte tiếp theo (causal LM).
- Mặc định: **400 bước, batch 32, độ dài chuỗi 128, lr 3e-4, seed 42**, checkpoint ở bước 100/200/400.
- Optimizer: **AdamW** (betas 0,9 / 0,95, weight decay 0,1).
- Loss = cross-entropy trên byte tiếp theo (bỏ qua token pad, mask -100) **+ 0,01 × router balance loss** (phạt khi MoE dùng expert không đều).
- Grad clip 1,0; dừng ngay nếu loss không hữu hạn (fail-fast).
- Mỗi batch sinh 32 ví dụ bằng `pretraining_text(step*batch + offset)` — dữ liệu sinh động, không đọc file.
- Số liệu đã đo (README): 400 bước tiêu thụ **1.381.760 token trong 63,1 giây, đỉnh 2,139 GiB VRAM** (GPU, RTX 3080 Ti).
- **Vì sao chọn checkpoint 100 làm điểm xuất phát cho RL** (chứ không phải 400)? Checkpoint 400 đã giải được 8/8 bài dev (bão hòa) → không còn "chỗ" để thấy RL cải thiện. Checkpoint 100 (đã thấy 345.995 token) học được cấu trúc Python nhưng còn yếu — RL mới có tác dụng rõ.
- Lưu: mỗi checkpoint gồm `model.pt` + `config.json` + `metadata.json` (kèm SHA256); toàn bộ quá trình ghi vào `training-receipt.json`. Checkpoint **không cho ghi đè** (đã tồn tại thì báo lỗi).

## 10. RL với reward chạy được — `scripts/train_rl.py` (RLOO)

### 10.1 Bộ chấm code (`evaluator.py`) — "fail-closed"

- Kiểm tra bằng AST **trước khi chạy**: chỉ cho phép đúng 1 hàm + comment/docstring ở cấp cao nhất. Cấm: import, class, vòng lặp, try, lambda, global, raise, đệ quy, truy cập thuộc tính (`obj.attr`), tên dunder (`__...`).
- Chỉ được gọi 8 hàm an toàn: `sum, len, abs, min, max, bool, int, str`.
- Chạy code với builtins bị khóa (chỉ 8 hàm trên), nguồn > 2048 byte thì loại. So sánh **đúng cả kiểu và giá trị** trên 3 test case.
- Kết quả: `passed` (đủ 3/3), `failed` (chạy được nhưng sai), `invalid` (không parse được / vi phạm luật).
- "Fail-closed" nghĩa là: nghi ngờ thì cho trượt, không cho qua.

### 10.2 Reward

- Chế độ `binary` (dùng trong run chính): pass hết test → **+1,0**; code đúng cú pháp nhưng sai → **0,0**; code không hợp lệ → **-0,1**.
- Chế độ `case-fraction`: reward = tỉ lệ test pass + thưởng nếu pass hết + phạt nếu invalid.
- Điểm mấu chốt: máy tự chấm được vô hạn lần thử mà không cần đáp án mẫu trong mục tiêu RL — mô hình phải tự khám phá ra code đúng.

### 10.3 Thuật toán RLOO

- Mỗi prompt: sinh **16 completion** (nhiệt độ 0,35), chấm từng cái, tính **advantage leave-one-out**:
  `A_i = reward_i − trung bình reward của 15 mẫu còn lại`.
- Mục tiêu: `−trung bình(A_i × log-prob của completion i)` — completion tốt hơn bạn cùng nhóm thì tăng xác suất, tệ hơn thì giảm. Log-prob tính theo **trung bình mỗi token** (chia cho độ dài completion).
- **Không** có clipping kiểu PPO, **không** có KL penalty, **không** có mô hình tham chiếu — đây là RLOO thuần, đơn giản hơn GRPO (xem mục 12.3).
- Bỏ qua bước update nếu mọi reward bằng nhau (spread ≈ 0) hoặc có completion rỗng — vì khi đó không có tín hiệu học.
- Phạm vi train trong run chính: `last-block-head` — đóng băng toàn bộ, chỉ train **tầng cuối + norm cuối + embedding/head (tied)**. Tiết kiệm tham số train được, giảm nguy cơ phá kiến thức pre-train.
- Run chính (README): 96 nhóm prompt (3 họ `increment, double, even` × 32 task/họ), 16 mẫu/nhóm = **1.536 rollout**, 73 lần update có reward, **155,5 giây, đỉnh 0,936 GiB VRAM** (RTX 3080 Ti), lr 5e-5, seed 31415.
- Sinh text (`runtime.generate_group`): sinh theo batch, cấm token pad/BOS/sep, dừng sớm khi EOS hoặc khi completion **parse được** (dùng `completion_is_parseable`), tối đa 48 token mới, seed riêng cho mỗi nhóm.

## 11. Đánh giá — `evaluate.py` / `evaluate_passk.py`

- `evaluate.py`: greedy (temperature → argmax) pass@1 trên split confirm.
- `evaluate_passk.py`: lấy mẫu nhiều lần, tính pass@k (ví dụ pass@8 = trong 8 lần thử có ít nhất 1 lần đúng).
- Quy tắc: **không đổi setting giải mã** giữa các checkpoint khi so sánh — đổi setting là so sánh không công bằng.

## 12. Đối chiếu với ghi chú tổng quan cũ — 4 điểm cần sửa

Đọc code xong, đối chiếu với `~/workspace/knowledge/hoc-glm-5.3-flash-from-scratch.md` (viết 18/11 từ bài viết + video, chưa đọc code):

### 12.1 ✅ Đúng, chỉ cần bổ sung số chính xác

- "25 triệu tham số" → chính xác **25.730.592 tổng, 9.805.344 active/token**.
- "vocab 260, context 192, ảnh 32×32 thành 16 token" → đúng; bổ sung: 64 patch → merge 2×2 → 16 token; context train mặc định dùng 128 (max 192).
- "0/24 lên 16/24 sau RL" → đúng cho greedy pass@1; bổ sung pass@8 9/24 → 19/24 và hồi quy trên `square`/`list_sum`.

### 12.2 ⚠️ "RoPE / NoPE" — NoPE không có trong code

- Ghi chú cũ viết "RoPE / NoPE". Trong code, **cả 2 loại attention đều dùng RoPE** (`apply_rope` trong `LinearAttention` và `SparseAttention`); grep toàn repo không có chuỗi "NoPE" nào.
- Vision dùng **bảng vị trí 2D học được**, không phải RoPE 2D.
- Kết luận: "NoPE" có thể là khái niệm video nhắc tới khi so sánh (hoặc mô tả của GLM thật), nhưng **bản code này không triển khai NoPE**. Khi học video cần xác nhận xem video nói gì về NoPE, và đừng tìm NoPE trong code.

### 12.3 ⚠️ "GRPO" — code dùng RLOO, không phải GRPO

- Ghi chú cũ viết "thiết kế reward function & GRPO" (theo tên chương video). Code `train_rl.py` ghi rõ algorithm = **"RLOO"** trong receipt, và không có: clipping, KL penalty, mô hình tham chiếu — những thứ đặc trưng của GRPO/PPO.
- RLOO và GRPO cùng họ "so sánh trong nhóm" (group-relative), nhưng **không phải một thuật toán**. Cần xem video để biết tác giả gọi nó là GRPO theo nghĩa rộng hay video dùng GRPO còn code đơn giản hóa thành RLOO.

### 12.4 ⚠️ "2D RoPE" cho vision — code dùng vị trí học được

- Ghi chú cũ viết "patch embeddings & 2D RoPE" (theo tên chương video). Trong code, vision dùng **bảng vị trí 2D học được** (`RGBPatchEmbedding.position`), không có RoPE 2D. README xác nhận: GLM thật dùng 2D rotary, còn bản miniature dùng learned positional embeddings.
- Tương tự 12.2: chương video nói về kiến trúc thật, code thu nhỏ đã thay bằng cách đơn giản hơn.

### 12.5 ✅ "Manifold constrained hyperconnections" — đúng nhưng là bản đơn giản

- Ghi chú cũ viết đúng tên, nhưng cần thêm: code chỉ là **softmax mixing/routing học được**, README ghi rõ không phải công thức Sinkhorn đầy đủ của mHC.

## 13. Chuẩn bị trước khi build + train trên CPU

### 13.1 Phần mềm

- **Python 3.12** (bắt buộc gần như vậy: PyTorch 2.5.1 không có wheel cho 3.13).
- Tạo venv riêng, cài `requirements.txt`: `torch==2.5.1` (bản CPU), `numpy>=1.26`, `matplotlib>=3.8`, `pytest>=8.0`.
- **Không cần tải dataset** — dữ liệu sinh bằng code (`tasks.py`), ảnh vision cũng sinh bằng code (`train_vision.py`).
- Lệnh kiểm tra đầu tiên (trước khi train): `python -m pytest -q` — 5 kiểm tra trong `test_lab.py`: tokenizer round-trip, đáp án mẫu pass hết, nhịp attention 3:1, tính nhân quả (token tương lai không ảnh hưởng logit quá khứ), số tham số hợp lý. **Không train khi test chưa pass.**

### 13.2 Tài nguyên ước tính (suy từ số liệu repo — cần đo thực tế trên máy Niên)

- Mô hình 25,7M tham số float32 ≈ **~103 MB** trọng số; AdamW giữ thêm 2 bản sao trạng thái ≈ ~206 MB; activation batch 32 × seq 128 × dim 192 rất nhỏ. Tổng RAM train pre-train **dưới 1 GB** (chưa tính bản thân PyTorch).
- Ổ đĩa: repo 11 MB + venv PyTorch CPU ~1 GB + checkpoint (mỗi `model.pt` ~103 MB; pre-train lưu 4 checkpoint, RL lưu 5 checkpoint → ~1 GB). Tổng **~2–3 GB**.
- **Thời gian trên CPU: repo không có số liệu CPU cho pre-train/RL** (chỉ có GPU: pre-train 63,1 giây, RL 155,5 giây trên RTX 3080 Ti; vision 4,285 giây trên CPU macOS arm64 cho mô hình tí hon). Trên máy Niên (4 CPU, ~7 GB RAM, không GPU), ước tính thô: pre-train 400 bước có thể mất **vài phút đến vài chục phút**; RL 96 nhóm × 16 mẫu sinh tự hồi quy (sinh từng token, không song song được theo thời gian) có thể mất **chục phút**. Đây là **ước tính, chưa đo** — lần chạy đầu nên chạy với `--steps` nhỏ và đo thời gian/bước trước khi chạy đủ.
- Mẹo tiết kiệm: chạy pre-train đủ 400 bước trước (nó nhanh), rồi mới RL; nếu RL trên CPU quá chậm, giảm `--groups` / `--group-size` / `--max-new-tokens` để thử nghiệm rồi mới chạy đủ.

### 13.3 Thứ tự làm khi build (theo TUTORIAL.md)

1. Clone repo → venv Python 3.12 → cài requirements → `pytest -q` phải pass hết.
2. Pre-train: `scripts/train_pretrain.py --output runs/... --steps 400 --checkpoints 100,200,400 --batch-size 32 --sequence-length 128 --learning-rate 3e-4 --seed 42 --device cpu`.
3. Đánh giá dev để chọn checkpoint (dự kiến checkpoint 100, vì 400 bão hòa dev).
4. RL: `scripts/train_rl.py --initial-checkpoint .../checkpoint-0100 --groups 96 --group-size 16 --families increment,double,even --temperature 0.35 --learning-rate 5e-5 --train-scope last-block-head --reward-mode binary`.
5. Mở split confirm **1 lần duy nhất** để đánh giá cuối (`scripts/evaluate.py` + `evaluate_passk.py`).
6. Vision (tùy chọn, sau khi LM xong): `scripts/train_vision.py --architecture both --device cpu` rồi pilot `experiments/full_25m_vision_digit_pilot.py`.

## 14. Câu hỏi còn mở — cần xem video mới trả lời được

1. **NoPE là gì trong video?** Code không có NoPE — video chương 15:10 nói RoPE vs NoPE như thế nào, và vì sao code chỉ dùng RoPE?
2. **GRPO hay RLOO?** Video chương 34:44–37:37 gọi thuật toán là GRPO, code ghi RLOO — tác giả dùng tên GRPO theo nghĩa rộng, hay video và code khác nhau?
3. **Vì sao checkpoint 100 mà không phải 200?** README chỉ giải thích 400 bão hòa dev; video có thể nói rõ hơn về đường cong dev ở 100 vs 200.
4. **Lý thuyết hyperconnection (mHC) đầy đủ**: công thức Sinkhorn/manifold constraint bản gốc là gì, và bản đơn giản hóa trong code đã bỏ đi những gì?
5. **Linear attention KDA của GLM thật**: khác gì với bản ELU-feature trong code, và vì sao tác giả chọn bản đơn giản?
6. **Sparse attention indexer của DeepSeek**: cơ chế chọn vị trí (indexer) hoạt động ra sao, so với cách "cửa sổ + neo cách quãng" trong code?
7. **Thí nghiệm pre-train** (diversity/order/curriculum): video giải thích vì sao **interleaving thắng blocked** dù cùng dữ liệu và cùng compute — trực giác đằng sau là gì?
8. **Nhiệt độ RL 0,20** là "lead mạnh nhất chưa xác nhận" — video có gợi ý gì thêm về vì sao nhiệt độ thấp lại giúp RL trên mô hình nhỏ này?
9. **Số liệu CPU cho pre-train/RL trên máy x86**: repo không có — phải tự đo ở lần chạy đầu (thời gian/bước, RAM đỉnh).

## 15. Thí nghiệm phụ đã đọc (tóm tắt nhanh)

- **Pre-train trên mô hình mini 248.412 tham số** (dim 48, 3 tầng), 32 cấu trúc held-out, lặp 10 seed: đa dạng dữ liệu 57,0% → 60,2% (p=0,0137); **xáo trộn thứ tự (interleaved) 50,5% → 60,2% (p=0,00195)** — kết quả mạnh nhất, thắng cả 10 seed; curriculum 59,6% vs 60,2% (p=0,2148, không có ý nghĩa). Tất cả đều 0% chính xác tuyệt đối — chỉ đo học từng byte, chưa phải sinh chương trình đúng.
- **RL variant screen** (8 cấu hình, mỗi cái 128 completion): group-size 4 trông tốt nhất trên dev (8/20) nhưng **không tái lập được** trên split confirm với 3 seed khác (trung bình 12,3/40 cho group 8 vs 11,3/40 cho group 4; khoảng tin cậy bootstrap −6,7 đến +1,7 điểm phần trăm, cắt qua 0). Bài học: thắng nhỏ trên dev với RL ngẫu nhiên có thể đảo ngược khi đổi seed/task mới.

---
*Ghi chú phần 1 — đọc code, chưa chạy train, chưa xem video. Cập nhật sau khi xem video (trả lời mục 14) và sau lần chạy đầu trên CPU.*
