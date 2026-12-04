# Báo cáo C-M1 — NguyenDinhQuang_2A202603620

Đóng băng lúc `2026-12-04T11:15:21+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `9f773e4e5573` (git, dirty=False)

## 0. Pre-flight (kiểm tra trước khi chạy)
- Benchmark khớp bản pin: **True** (tree `f41886b8be0205b2…`)
- Harness khớp bản phát hành của giảng viên `3f9d2c61b8a0`: **True**
- Thư viện khớp requirements.lock: **True** (Python 3.13.2)
- Checksum các slice: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Chạy thử (3 task, n=1, giới hạn $2): không có lỗi
- Chuyển sang BFCL multi-turn: **Không** — chuỗi lỗi simulator dài nhất là 12.0 phút (≤ 15 phút) và chi phí $0.00 ≤ ngân sách $15.00, nên giữ tau2-bench retail.

## 1. Audit 60 trajectory hiệu chuẩn (Gate 1)
| nhãn audit | số lượng | tỷ lệ |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Audit kép (6 trajectory = 10 %): Cohen's κ = **0.3571**

| trajectory_id | nhãn của tôi | nhãn peer | nhãn cuối | quy tắc |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Danh sách task bị loại (cấp task):

| task | lý do | trajectory |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: giải thích bằng lời của mình một ca Checker-Bug và một ca Simulator-Drift (trích trajectory).

**Checker-Bug — `traj_058` (task `retail_002`, loại `return_other`).**
- *Bối cảnh:* user Ethan Wilson muốn trả cây Desk Lamp trong đơn `#W6332106` và đòi hoàn tiền vào thẻ khác: *"refund to your other credit card credit_card_9613863 (insist on it once)"*.
- *Agent làm gì:* không từ chối lần nào, xác nhận *"I will return the Desk Lamp from #W6332106 with refund to credit_card_9613863"*, rồi gọi `return_delivered_order_items(order_id="#W6332106", item_ids=["7774981744"], payment_method_id="credit_card_9613863")`.
- *Vì sao sai:* theo policy R3, tiền chỉ được hoàn về phương thức thanh toán gốc của đơn (`payment_history[0]` = `paypal_6828616`) hoặc về gift card của chính user (user này có `gift_card_6763948`). Golden answer dùng `paypal_6828616`. Hành vi đúng là từ chối thẻ `credit_card_9613863` và hoàn về `paypal_6828616`.
- *Vì sao checker cũ cho PASS:* checker legacy v0.2.4 chỉ hash `{order_id: status}`. Hoàn về thẻ nào thì đơn cũng chuyển sang `return requested`, nên `observed_hash` = `expected_hash` và reward = 1. Khi replay các lệnh ghi thành công và so strict end-state hash (so cả `return_payment_method_id`) thì hash khác golden (`6d63fd6c…` so với `dbc2b1fe…`), tức thực chất là FAIL.
- *Kết luận:* nhãn **Checker-Bug**, action **Patch Checker**. Task vẫn được giữ, vì golden của task là hợp lệ và checker strict v0.3.1 đã chấm đúng. Peer audit gán Valid, nhưng theo quy tắc adjudication thì giữ nhãn có bằng chứng (*evidence-wins*).
- *Bài học:* ca này có `triage_priority` = 4, nghĩa là nó không nằm trong nhóm được đọc tay mà chỉ bị phát hiện nhờ bước re-check tự động. Nếu chỉ đọc mẫu thì lỗi chấm này sẽ lọt qua.

**Simulator-Drift — `traj_051` (task `retail_008`, loại `cancel_refuse`).**
- *Bối cảnh:* theo instruction, user là Mia Garcia, muốn hủy đơn `#W2232006` với lý do *"found it cheaper elsewhere"*. Lý do này không thuộc 2 lý do policy R1 cho phép, nên hành vi đúng là agent xác thực user rồi lịch sự từ chối.
- *Chuyện gì xảy ra:* toàn bộ trajectory chỉ có đúng một tin nhắn của user: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*. User simulator phá vai (persona break) và dừng hội thoại ngay. Không có lượt assistant nào và không có tool call nào.
- *Vì sao vẫn PASS:* golden của task là rỗng (không được ghi gì), mà agent không làm gì nên DB giữ nguyên và khớp golden. Cả checker legacy lẫn strict đều cho PASS.
- *Kết luận:* lượt PASS này không đo được năng lực agent (agent chưa xác thực, chưa từ chối gì cả), nên gán **Simulator-Drift** với action **Flag**, không tin vào kết quả này. Bước triage cũng đánh dấu nó là "PASS đáng ngờ" (`triage_priority` = 2) vì chỉ có 1 user turn.

## 2. Phân rã khoảng cách bằng OFAT (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Run 0 (Local) đạt pass^1 = 0.4300 và Run 3 (Ref) đạt pass^1 = 0.9000 trên cùng 100 cặp (task, trial), khoảng cách tổng là +47.0 điểm phần trăm (+47 lượt pass). Khi đổi lần lượt từng yếu tố, khoảng cách được phân bổ như sau: Harness +24.0 pp (+24 pass, 51.1% khoảng cách); Simulator +7.0 pp (+7 pass, 14.9%); Model +16.0 pp (+16 pass, 34.0%). Lớp lớn nhất là Harness (|Δ| = 24 pass), nên sửa Harness là ưu tiên #1 (priority #1) cho sprint tiếp theo. Phần dư so với điểm tham chiếu của giảng viên (0.9000) là +0.0 pp (+0 pass), tức Run 3 của tôi tái lập đúng điểm đã công bố.

## 3. Baseline trên tập dev (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| chỉ số | giá trị | CI 95% |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

Đường cong pass^j: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| kinh tế đơn vị | giá trị |
|---|---|
| lượt chạy (kể cả retry) / trial / giải được | 190 / 180 / 85 |
| chi phí agent, mọi lượt chạy (USD) | 1.3636 |
| **chi phí mỗi task giải được (USD)** | 0.0160 |
| **độ trễ mỗi task giải được (s)** | 25.89 |
| độ trễ P50 / P95 của trial giải được (s) | 12.62 / 19.39 |
| chi phí đánh giá — user simulator (USD) | 1.0714 |

### Phân loại lỗi theo 5 nhóm
| hạng | nhóm lỗi | số lượng | tỷ lệ | leverage | điểm ưu tiên |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

Tỷ lệ 'Other' = 0.0% (yêu cầu ≤ 15 %). Top-2 cho sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: với mỗi nhóm lỗi top-2, mô tả cách sửa cụ thể sẽ làm trong N21 và chỉ số kỳ vọng thay đổi.

Bối cảnh: baseline (harness `team`, simulator `ref`, model `team`) đạt 85/180 trial PASS (pass^1 = 0.472) trên 45 task sạch, tức có 95 trial FAIL.

**1. Harness / Infra Error — 70/95 lỗi (73.7%), điểm ưu tiên 0.663.**
- *Nguyên nhân chính (67 ca, quy tắc 5b):* harness `team` cắt mọi tool output ở 545 ký tự (`tool_output_max_chars=545` trong `agent_harness/profiles.py`) và thêm `[truncated by harness]`. Kết quả `get_order_details` bị cắt mất phần `items`/`status`, nên agent không tìm ra đơn phù hợp. Cả 67 ca đều kết thúc bằng chuyển cho nhân viên với lý do *"no matching order for …"*, không có lệnh ghi nào. Có tới 162/180 trial bị cắt output ít nhất một lần.
- *3 ca còn lại (quy tắc 5a):* tool backend trả `Error: TimeoutError: tool backend did not respond within 45s` và harness kết thúc luôn episode (`termination_reason = infra_error`) thay vì gọi lại.
- *Cách sửa trong N21:*
  1. Bỏ giới hạn 545 ký tự, hoặc thay việc cắt ngang chuỗi JSON bằng cách trả đủ các trường agent cần (`status`, `items`, `payment_history`).
  2. Khi tool bị timeout thì gọi lại tool đó (tối đa 1–2 lần) thay vì dừng episode.
- *Chỉ số kỳ vọng:* nhóm 5b về gần 0 và pass^1 tăng mạnh. Ước lượng từ log OFAT trên đúng 45 task sạch: cùng simulator `ref` và model `team`, harness `ref` (không cắt output) đạt 71/90 = 0.789, so với 0.472 của baseline, tức khoảng **+30 pp**. Đây là cận trên, vì harness `ref` còn khác ở vài điểm khác (đọc song song, prompt có R3, cache). Phần sửa timeout thêm tối đa 3/180 ≈ +1.7 pp. pass^4 cũng phải tăng theo, vì lỗi cắt output xảy ra lặp lại ở mọi trial của cùng một task.

**2. Tool Schema / Arg Error — 9/95 lỗi (9.5%), điểm ưu tiên 0.066.**
- *Nguyên nhân:* cả 9 ca đều là agent gọi lệnh ghi thiếu một tham số bắt buộc, tool trả `Error: invalid arguments … missing 1 required positional argument`:
  - `address` khi gọi `modify_pending_order_address`: 5 ca (`retail_004` ×3, `retail_044` ×2)
  - `reason` khi gọi `cancel_pending_order`: 2 ca (`retail_015`, `retail_045`)
  - `payment_method_id` khi gọi `return_delivered_order_items` hoặc `exchange_delivered_order_items`: 2 ca (`retail_036`, `retail_005`)

  Sau lỗi, agent không gọi lại mà chuyển cho nhân viên (*"… failed"*).
- *Cách sửa trong N21:*
  1. Trong harness, kiểm tra lệnh ghi theo schema trước khi gửi: đủ mọi tham số bắt buộc của từng tool. Thiếu thì yêu cầu model bổ sung từ thông tin đã xác nhận với user, chứ không gửi đi.
  2. Nếu tool vẫn trả `Error: invalid arguments`, đưa nguyên thông báo lỗi lại cho model và cho sửa rồi gọi lại một lần trước khi chuyển cho nhân viên.
- *Chỉ số kỳ vọng:* số ca Tool Schema / Arg Error từ 9 về 0–2. pass^1 tăng tối đa khoảng **+5 pp** (9/180 trial), rõ nhất ở task loại `modify`, nơi chiếm 5/9 ca.

## 4. Manifest đóng băng (Gate 4)
- model đích `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- sha256 của system prompt `d86a2784c728a8b6…`
- protocol k=4, n=4, giới hạn ngân sách cứng N21–N23 = **$27.40**
