# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ `decision`, chỉ có 37 / 1194 token (3.1%) thuộc quyết định cuối `<tool_call>…</tool_call><|im_end|>` được tính loss, còn toàn bộ system prompt, câu hỏi của người dùng, các lượt gọi tool trước đó, phần `<think>` rỗng và các `<tool_response>` đều bị loại (gán nhãn `-100`). Kết quả từ tool (`tool result`) không bao giờ được tính loss vì đó là phản hồi của môi trường/hệ thống chứ không phải hành động của model; nếu tính loss lên phần này sẽ dạy model tự bịa ra observation thay vì chờ kết quả thật. Nếu dùng chế độ `everything`, cả 1194 / 1194 token (100%) đều mang loss, làm phân tán gradient vào các phần cố định và khiến model học vẹt dữ liệu đầu vào. Ngoài ra, việc tách từng quyết định thành một dòng riêng là cần thiết vì khi render cả trajectory chỉ có 1/4 lượt giữ được prefix khớp lúc inference (do chat template của Qwen3 xử lý `<think>` khác nhau giữa lượt cũ và lượt cuối), trong khi tách từng dòng đảm bảo `prompt_alignment_ok = True`.
