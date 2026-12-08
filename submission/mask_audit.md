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

Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối (`assign_vehicle` LX-0260 → XL-89). System prompt (luật + schema), câu của người dùng, các tool call trước đó và mọi `<tool_response>` đều chỉ là context. Tool result bị loại vì đó là dữ liệu do môi trường (SQLite) trả về chứ không phải lời của model; nếu tính loss trên nó, model sẽ học cách tự bịa observation thay vì chờ gọi tool thật. Các tool call trước đó cũng không tính loss ở dòng này vì chúng đã là "quyết định" của các dòng khác (mỗi quyết định một dòng), tránh học lặp. Với mode `everything`, 100% token (1194) mang loss, nên gradient bị chi phối bởi việc chép lại system prompt dài và các observation, còn tín hiệu cho quyết định thật bị pha loãng khoảng 30 lần. Script cũng xác nhận prompt lúc inference là prefix của text lúc train (`True`). Ngược lại, nếu render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng (do chat template của Qwen3 xử lý khối `<think>` khác nhau), nên tách mỗi quyết định thành một dòng là cần thiết.
