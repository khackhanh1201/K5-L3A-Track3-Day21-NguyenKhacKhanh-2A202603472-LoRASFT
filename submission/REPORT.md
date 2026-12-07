# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Khắc Khánh (cá nhân) · Máy: Colab T4 · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenKhacKhanh-2A202603472-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/13_7s5MrXv2drtYJysnAQeoYnO2WqTUSn · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Ở mode `decision`, loss chỉ được tính trên 37 / 1194 token (3.1%) là quyết định cuối `<tool_call>…</tool_call><|im_end|>`. Toàn bộ system prompt, ngữ cảnh hội thoại trước đó và đặc biệt là `tool result` (`<tool_response>`) bị loại khỏi loss vì đó là dữ liệu từ môi trường chứ không phải lời của model; tính loss lên `tool result` sẽ khiến model tự bịa observation.

## 2 · Train
Config: r=16, α=32, target modules=all-linear, lr=2e-4, epochs=1.0 · rows: 1040 · thời gian: ~11.3 phút (trên Colab T4).
Loss giảm cho thấy model đang khớp dần với định dạng và chuỗi token quyết định trên tập train, nhưng không phản ánh việc model có tuân thủ đúng 5 luật vận hành và gọi đúng chuỗi tool trên task mới hay không, nên không dùng loss để chọn hay kết luận chất lượng adapter.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 11072 |
| adapted | zero | 0.95 | 3104 |
| regression: contract còn lại | base → adapted | 0.20 → 0.10 | |

Kết luận: LoRA SFT thắng vượt trội so với prompt tốt nhất (`few`-shot) của chính base model trên contract `tool` (`pass^3` tăng từ `0.35` lên `0.95`, đồng thời lượng token tiêu tốn cho mỗi task giải được giảm hơn 3.5 lần từ `11072` xuống `3104`). Tuy nhiên, cái giá phải trả là khả năng ở contract không được train (`sql`) bị suy giảm nhẹ từ `0.20` xuống `0.10` (`delta = -0.10`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Trên lát cắt dev kiểm tra sau export (`--limit 5`), cả `n21-f16.gguf` và bản nén `n21-Q4_K_M.gguf` (giảm dung lượng còn 396.7 MB) đều giữ nguyên `pass^k = 1.00` so với trước export. Chat template đã được nhúng vào trong GGUF (`template_in_gguf = true`, 4168 ký tự) và hoạt động đúng.

## 5 · Điều chúng tôi chưa chắc
Phép đo ở Bước 3 dùng `--limit 20` (20 task dev đầu tiên cho mỗi contract) và Bước 4 dùng `--limit 5` với `--quants Q4_K_M` (không đo `Q8_0`) để kịp thời gian chạy trên Colab; do số lượng task ở Bước 4 nhỏ (5 task) nên chưa đủ khẳng định `Q4_K_M` không mất điểm ở quy mô toàn bộ tập dev. Ngoài ra, kết quả chỉ chạy với một seed (`21`) và `k = 3`, chưa đánh giá độ dao động giữa các seed train khác nhau.
