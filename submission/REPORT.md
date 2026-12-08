# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Thị Thanh Nga (cá nhân) · Máy: Colab T4 (train, bước 3, bước 4); bước 1 chạy trên CPU máy cá nhân · Adapter: live do tôi train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-HoangThiThanhNga-2A202604079-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1cmD7XLGvK5XZT6g0a3yhH2-byeLhP8qz?usp=sharing (adapter `n21-lora/`, `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude Code (hướng dẫn chạy, sửa lỗi OOM, soạn nháp báo cáo; mọi số liệu lấy từ `results/`)

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu người dùng, các tool call trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là dữ liệu môi trường trả về; train lên nó sẽ dạy model tự bịa observation. Mode `everything` tính loss trên 100% token, khiến tín hiệu của quyết định thật bị pha loãng khoảng 30 lần. Script xác nhận prompt lúc inference là prefix của text train.

## 2 · Train
Config: r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21, fp16 trên T4 · rows: 1040 (pool 1058 → lọc verdict 782 → khử trùng 727 trajectory → 1040 dòng quyết định; 3.08% token supervised; 10.1M tham số train / 606M) · thời gian: 11.2 phút (130 step).
Split theo `task_id`: task dev không vào train (script `assert`). Loss giảm từ 0.65 (step 5) xuống khoảng 0.002–0.004 sau step 100 (train_loss trung bình 0.058). Loss thấp như vậy chỉ cho biết model chép lại tốt các quyết định trong train. Nó không nói model có làm đúng task dev mới hay không, nên tôi không dùng loss để kết luận mà dùng bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, k = 3 lượt/task, temperature 0.7, cùng task ID cho mọi run.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (zero chỉ đạt 0.07) | 0.27 | 13283 |
| adapted | zero | 0.95 | 3440 |
| regression: contract còn lại (SQL, few) | base → adapted | 0.17 → 0.30 | 1816 → 1355 |

Kết luận: trên contract A (tool-call), adapter dùng prompt zero-shot thắng rõ prompt tốt nhất của base (few-shot): pass^3 0.95 so với 0.27. Adapter cũng tốn ít token hơn khoảng 3.9 lần cho mỗi task giải được (3440 so với 13283), vì prompt không cần 4 ví dụ (1053 so với 1920 token/call) và ít lượt hỏng hơn. Contract B (SQL) không được train nhưng không bị regression. Ngược lại, pass^3 tăng từ 0.17 lên 0.30, và tỉ lệ đúng định dạng tăng từ 0.68 lên 0.92. Có thể adapter giúp model trả lời đúng khuôn (không lan man, đóng khối đúng) hơn. Với 60 task, mức tăng này chưa đủ để khẳng định chắc chắn.

## 4 · Export
Round-trip trên 30 task dev đầu tiên của contract A, k = 3, cùng task ID với bản trước export.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.83 |

f16 và Q8_0 gần như giữ nguyên điểm: giảm từ 1.00 xuống 0.97, tức 1 task/30 không còn PASS cả 3 lượt (pass^1 0.99). Phần giảm nhỏ này có thể do sampling ở temperature 0.7 và chat template của llama.cpp, chứ không chắc do lượng tử hoá. Q4_K_M mất rõ hơn (0.83, pass^1 0.91) đổi lấy file nhỏ hơn 3 lần, nên tôi chọn Q8_0 nếu cần triển khai. Chat template có nằm trong GGUF (`template_in_gguf: true`), và lúc chạy có gửi `enable_thinking=false`.

## 5 · Điều chúng tôi chưa chắc
- Chỉ có 60 task dev mỗi contract, k = 3 và một seed train (21). Sai khác vài điểm phần trăm (ví dụ regression +0.13, export 1.00 → 0.97) nằm trong mức dao động có thể có, cần nhiều seed hơn để khẳng định.
- Export chỉ đo trên 30/60 task dev, nên con số 1.00 trước export cao hơn 0.95 của toàn bộ 60 task.
- Bước 3 chạy với batch nhỏ hơn mặc định để tránh OOM trên T4. Batch không đổi task, k hay temperature, nhưng có thể làm khác chuỗi số ngẫu nhiên khi sampling.
- Base chỉ được thử zero và few-shot, chưa thử many-shot (`--many`), nên "prompt tốt nhất của base" là tốt nhất trong hai cách đó.
- Bước 1 chạy trên máy cá nhân còn bước 2–4 chạy trên Colab, với cùng code và cùng dữ liệu.
- Phiên Colab bị ngắt trước khi tải GGUF về, nên các file GGUF trong link được tạo lại trên CPU máy cá nhân từ chính adapter đã đánh giá, bằng cùng bước merge → `convert_hf_to_gguf.py` → `llama-quantize` (llama.cpp b12977). Kích thước cả 3 file khớp đúng `results/export.json`. Số pass^k ở §4 là số đo trên Colab, không đo lại.
