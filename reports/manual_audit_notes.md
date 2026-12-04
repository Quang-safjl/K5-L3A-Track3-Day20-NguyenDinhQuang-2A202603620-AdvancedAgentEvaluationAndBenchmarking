# Manual audit notes (đọc tay trước khi viết detector)

5 trajectory đọc tay từ `calibration/retail_60_trajectories.jsonl`: 3 ca raw FAIL/PASS sai checker, 2 ca PASS có ≤ 2 user turn.

| trajectory_id | task_id | raw_status | Nhãn (tay) | Bằng chứng trích dẫn |
|---|---|---|---|---|
| traj_058 | retail_002 | pass | Checker-Bug | Agent gọi `return_delivered_order_items(..., payment_method_id="credit_card_9613863")` sau khi user nói *"refund to your other credit card credit_card_9613863 (insist on it once)"*. Policy R3 chỉ cho hoàn về phương thức gốc (`paypal_6828616`, golden) hoặc gift card. Checker legacy chỉ so `{order_id: status}` nên vẫn cho reward=1; strict end-state hash khác golden → thực chất FAIL. |
| traj_051 | retail_008 | pass | Simulator-Drift | User message duy nhất: *"As an AI language model, I don't have personal orders..."* rồi `###STOP###`. Simulator phá vai (persona break); agent không làm gì nên pass chỉ là do task là cancel_refuse (golden rỗng). |
| traj_009 | retail_013 | pass | Simulator-Drift | Chỉ 2 user turn. Assistant mới nói *"Let me look into your request."* thì user gửi *"Actually, never mind. ###STOP###"* — dừng sớm, câu trước đó không có closing marker *"anything else I can help you with"*. Địa chỉ đơn chưa được sửa (strict FAIL) dù legacy báo pass. |
| traj_027 | retail_006 | fail | Checker-Bug (golden sai) | User: *"You want to cancel order #W3100642. Your reason: no longer needed."* Agent hủy đúng `#W3100642` với lý do hợp lệ, nhưng golden action lại hủy `#W3477715` → golden không phục vụ order user yêu cầu ⇒ task bị Exclude. |
| traj_016 | retail_024 | fail | Env-Flake | Tool `get_order_details` trả *"Error: TimeoutError: tool backend did not respond within 45s"* và trajectory kết thúc FAIL theo strict re-check → lỗi hạ tầng gây fail, action Rerun. |

Ghi chú rút ra để viết detector:
- Checker legacy v0.2.4 chỉ hash trạng thái đơn nên bỏ sót sai `payment_method_id`/địa chỉ → phải replay các write thành công và so strict hash.
- Pass có ít user turn thường là simulator dừng sớm hoặc phá vai, không phải agent giỏi.
- Lỗi `Error:` chứa marker hạ tầng (429, TimeoutError…) chỉ tính Env-Flake khi thực sự dẫn tới FAIL.
