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

Trong chế độ `decision`, loss chỉ được tính trên **quyết định cuối cùng** của trợ lý (`<tool_call>…</tool_call><|im_end|>`, chiếm đúng `37 / 1194` token ≈ `3.1%`), còn toàn bộ system prompt, mô tả tool, câu hỏi người dùng, các lượt trước và phần `<tool_response>` đều bị loại khỏi loss (`tool results supervised = False`). Kết quả từ tool (`tool result`) tuyệt đối không được tính loss vì đó là phản hồi từ môi trường (database SQLite) chứ không phải đầu ra do model quyết định; nếu tính loss lên phần này thì chẳng khác nào dạy model tự bịa (hallucinate) dữ liệu database. Nếu dùng mode `"everything"` (tính loss cả `1,194` token), hơn 96.9% gradient sẽ bị phân tán vào việc học thuộc prompt hệ thống và observation từ tool thay vì tập trung vào quyết định gọi đúng tool và tham số. Cuối cùng, tách mỗi quyết định thành một dòng giúp prompt lúc inference luôn là prefix chính xác của chuỗi huấn luyện (`True`), tránh lỗi lệch prefix như khi render cả trajectory (`1/4` lượt khớp).
