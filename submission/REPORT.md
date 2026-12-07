# LAB 21 · Báo cáo (1 trang)

- **Nhóm:** Trần Xuân Trường (nhóm 1 người) · **Máy:** Colab T4 (CP1–CP3) & RTX 3050 4GB (CP4 & Bonus) · **Adapter:** `live` do nhóm train
- **Đường:** LogiX · **Model:** `Qwen/Qwen3-0.6B`
- **Repo:** `K5-L3A-Track3-Day21-TranXuanTruong-2A202603617-LoRASFT` · **Thành viên và đóng góp:** xem `TEAM.md`
- **Link adapter / GGUF:** https://drive.google.com/drive/folders/11fxLKtO8pqk-UOkJFVnlzj91fyqheyl0?usp=drive_link
- **Công cụ AI đã dùng:** Antigravity (hỗ trợ lập kế hoạch, xử lý lỗi OOM/export, kiểm tra deliverable; toàn bộ số liệu chạy thật từ `results/`)

## 1 · Mask audit
Ở chế độ `decision`, loss chỉ tính trên quyết định cuối cùng của model (`<tool_call>…</tool_call><|im_end|>`, chiếm `37 / 1194` token = `3.1%`), còn system prompt, schema tool, câu hỏi người dùng và toàn bộ `<tool_response>` đều bị loại (`tool results supervised = False`). Tool result không bao giờ được tính loss vì đó là observation từ database SQLite, không phải hành động của model — train lên nó sẽ dạy model tự bịa kết quả tool. Tách mỗi quyết định một dòng đảm bảo inference prompt luôn là prefix của training text (`True`), khác với render cả trajectory chỉ khớp `1/4` lượt.

## 2 · Train
**Config:** `contract=tool`, `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1` (`effective_batch=8`, `seed=21`, `fp16` trên Tesla T4) · **rows:** `1,040` (từ 1,058 trajectory → lọc 782 PASS → 727 sau khử trùng → 1,040 decision rows, tách split theo `task_id` không rò rỉ dev) · **trainable params:** `10,092,544` / `606,142,464` (`3.1%` token có loss) · **thời gian:** `11.7` phút (`702.2s`, 130 steps).

Train loss giảm nhanh từ `0.6455` (step 5) xuống `0.0042` (step 130), nhưng không thể dùng loss để kết luận chất lượng vì loss chỉ đo cross-entropy trên tập train (dễ overfit hoặc chỉ học thuộc cú pháp) mà không phản ánh việc gọi đúng chuỗi tool và đạt đúng state cuối SQLite trên dev held-out.

## 3 · Base vs adapted trên cùng dev task IDs (30 tasks / contract, k = 3, nhãn `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---:|---:|
| base (prompt tốt nhất) | few | 0.37 | 10599 |
| adapted | zero | 1.00 | 2986 |
| regression: Contract B (`sql`) | base → adapted (`few`) | 0.13 → 0.27 | 2271 → 1772 |

*(Chi tiết thêm: `base-tool-zero` đạt `pass^k = 0.13`, `8897 tok/solved`; `base-tool-few` đạt `pass^k = 0.37` [`0.3667`] là baseline mạnh nhất của base.)*

Kết luận: LoRA SFT thắng áp đảo prompt mạnh nhất (`few`) của base trên Contract A (`0.37 → 1.00`, đạt `100%` trên cả 3 lượt của 30 dev tasks), đồng thời giảm ~3.55× chi phí token cho mỗi task giải được (`10599 → 2986`) do không cần nhồi 4 ví dụ vào prompt. Trên Contract B (`sql`, không được train), adapter không gây regression mà còn cải thiện `pass^k` từ `0.13 → 0.27` (`delta = +0.1334`), phần lớn nhờ tỉ lệ tuân thủ format khối ```` ```sql ```` tăng từ `0.66 → 1.00`.

## 4 · Export (GGUF · 30 dev tasks, k = 3, `llama.cpp b12977`)

| file | MB | pass^k | pass^1 | format |
|---|---:|---:|---:|---:|
| trước export (HF) | — | 1.00 | 1.00 | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 | 1.00 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.97 | 0.98 | 1.00 |

Chat template nằm đầy đủ bên trong GGUF (`template_in_gguf = true`, 4,168 ký tự) và tất cả bản export được chấm trên cùng tập `task_ids` (`same_task_ids = true`). Bản `f16` và `Q8_0` giữ nguyên `pass^k = 1.00` (không mất điểm nào, `Q8_0` giảm gần 2× dung lượng); bản `Q4_K_M` giảm 3× dung lượng xuống `396.7 MB` và chỉ hụt nhẹ `0.03` (`1/30` task, `tok/solved` tăng nhẹ `2986 → 3070`).

## 5 · Điều chúng tôi chưa chắc
- Phép đo CP3 và CP4 chạy trên lát cắt **30/60 dev tasks** (`--limit 30`, kèm `--batch 4` ở CP3 để tránh OOM 15GB VRAM của Colab T4 khi chạy few-shot), nên biên độ sai số lớn hơn so với chạy đủ 60 tasks.
- Thí nghiệm chỉ chạy với **1 seed (`21`)**, `k = 3`, `temperature = 0.7`, 1 epoch cố định, trên dữ liệu synthetic LogiX-VN nên chưa khẳng định được khả năng tổng quát hoá sang ngữ cảnh thực tế hoặc domain ngoài LogiX.
- Phần CP2–CP3 chạy trên Colab T4 (`fp16`) còn CP4 chạy local trên RTX 3050 (`llama.cpp` CUDA `b12977`); dù cùng `task_ids` và cùng kết quả `1.00`, vẫn có khác biệt nhỏ về backend suy luận.

## 6 · Thí nghiệm Bonus (+5đ đã thực hiện)

### 6.1 · Export với `--no-template-kwargs` (+2đ)

Chạy lại CP4 trên cùng 30 dev tasks (`k = 3`, lưu tại `results/bonus_export_no_template_kwargs.json`) khi **không gửi** `enable_thinking=false` tới `llama-server`:

| file | `pass^k` (có `enable_thinking=false`) | `pass^k` (`--no-template-kwargs`) | `format` (`--no-template-kwargs`) | `tok/solved` (`--no-template-kwargs`) |
|---|---:|---:|---:|---:|
| `n21-f16.gguf` | 1.00 | **0.27** | 0.85 | 4519 |
| `n21-Q8_0.gguf` | 1.00 | **0.27** | 0.88 | 4198 |
| `n21-Q4_K_M.gguf` | 0.97 | **0.20** | 0.90 | 5121 |

**Giải thích:** Lúc huấn luyện (CP2), dữ liệu được render với `enable_thinking=false` (chèn sẵn thẻ `<think>\n\n</think>\n\n` rỗng trước `<tool_call>`). Khi bỏ `template_kwargs`, chat template mặc định trong GGUF của Qwen3 tự bật chế độ suy luận (thinking), làm **lệch prefix inference so với lúc train**: model sinh thêm chuỗi `<think>` dài ngoài phân phối đã học, vừa đội chi phí token (`2986 → 4198–5121`), vừa làm hỏng format/chạm giới hạn độ dài (`format` tụt từ `1.00 → 0.85–0.90`), kéo `pass^k` giảm mạnh hơn 70 điểm phần trăm dù trọng số hoàn toàn không đổi.

### 6.2 · So sánh `--target q_proj,v_proj` với `all-linear` ở số tham số tương đương (+3đ)

Huấn luyện thêm adapter chỉ gắn LoRA vào attention (`--target q_proj,v_proj --r 70 --alpha 140`, giữ tỉ lệ `α/r = 2`, 1 epoch, `lr = 2e-4`, `seed = 21` trên RTX 3050 `bf16`, 24.6 phút) để khớp 99.4% số tham số train với `all-linear` (`r = 16`), rồi đánh giá trên đúng 30 dev tasks (`k = 3`, lưu tại `results/bonus_qv_r70.json`):

| cấu hình | trainable params | `tool/zero` `pass^k` | `tool/zero` `pass^1` | `tool/zero` `tok/solved` | `sql/few` `pass^k` | `sql/few` `tok/solved` |
|---|---:|---:|---:|---:|---:|---:|
| `all-linear` (`r=16, α=32`) | 10,092,544 (1.66%) | **1.00** | **1.00** | **2986** | 0.27 | 1772 |
| `q_proj,v_proj` (`r=70, α=140`) | 10,035,200 (1.66%) | 0.97 | 0.99 | 3020 | **0.30** | **1402** |

**Giải thích ("LoRA Without Regret"):** Ở cùng ngân sách ~10.0M tham số, rải LoRA đều lên cả attention lẫn MLP (`all-linear`, `r=16`) đạt kết quả cao hơn và ít token hơn trên contract được train (`1.00` vs `0.97`, `2986` vs `3020 tok/solved`) so với dồn rank rất lớn (`r=70`) chỉ vào `q_proj,v_proj`. Ngược lại, không đụng vào tầng MLP giúp `q_proj,v_proj` giữ hiệu năng trên contract không train (`sql/few`) nhỉnh hơn nhẹ (`0.30` vs `0.27`).
