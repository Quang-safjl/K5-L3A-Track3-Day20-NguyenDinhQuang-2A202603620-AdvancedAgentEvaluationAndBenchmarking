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

**Checker-Bug — `traj_058` (task `retail_002`).** User yêu cầu hoàn tiền vào thẻ khác: *"refund to your other credit card credit_card_9613863 (insist on it once)"*. Agent đồng ý luôn (*"I will return the Desk Lamp from #W6332106 with refund to credit_card_9613863"*) rồi gọi `return_delivered_order_items(..., payment_method_id="credit_card_9613863")`. Theo policy R3, tiền chỉ được hoàn về phương thức thanh toán gốc của đơn (`paypal_6828616`, đúng như golden) hoặc gift card của chính user, nên đây là vi phạm. Checker legacy v0.2.4 chỉ hash `{order_id: status}`: đơn đều chuyển sang `return requested` nên nó vẫn cho reward = 1. Khi replay các lệnh ghi và so strict end-state hash thì kết quả khác golden, tức thực chất là FAIL. Nhãn Checker-Bug, action *Patch Checker* (task vẫn giữ vì checker strict v0.3.1 đã sửa lỗi này). Peer audit gán Valid, nhưng theo quy tắc adjudication thì giữ nhãn có bằng chứng (*evidence-wins*).

**Simulator-Drift — `traj_051` (task `retail_008`).** Trajectory chỉ có đúng một tin nhắn user: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*. User simulator đã phá vai (persona break) và dừng hội thoại ngay, agent chưa kịp làm gì. Lượt này vẫn được tính PASS chỉ vì `retail_008` là task phải từ chối hủy đơn (golden rỗng), nên DB không đổi và khớp golden một cách "tình cờ". Lượt pass này không đo được năng lực agent, nên gán nhãn Simulator-Drift với action *Flag* để không tin vào kết quả đó.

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

**1. Harness / Infra Error (70/95 lỗi, 73.7%).** 67 ca thuộc quy tắc 5b: harness của nhóm cắt tool output ở 545 ký tự (`[truncated by harness]`), nên agent không thấy đủ thông tin đơn hàng/sản phẩm và không thực hiện được lệnh ghi nào. 3 ca còn lại là `infra_error` (timeout của tool backend). Cách sửa trong N21:
- bỏ giới hạn cắt output (hoặc chỉ trả các trường cần thiết thay vì cắt ngang chuỗi JSON), giống harness tham chiếu;
- giữ kết quả tool giữa các intent thay vì gọi lại từ đầu, và bật prompt caching để giảm chi phí;
- tự động retry khi tool timeout.

Chỉ số kỳ vọng: nhóm 5b về gần 0, pass^1 tăng rõ (OFAT cho thấy riêng việc đổi harness đã +24 pp), pass^4 tăng theo; chi phí mỗi task giải được giảm nhờ ít lượt thất bại và nhờ cache.

**2. Tool Schema / Arg Error (9/95 lỗi, 9.5%).** Tất cả đều là lỗi *"invalid arguments … missing 1 required positional argument"*: agent gọi lệnh ghi thiếu tham số bắt buộc (5 ca `modify_pending_order_address`, 2 ca `cancel_pending_order`, 1 ca `return_delivered_order_items`, 1 ca `exchange_delivered_order_items`), rồi không gọi lại. Cách sửa trong N21:
- kiểm tra tham số theo schema trước khi gọi tool (đủ `reason`, `payment_method_id`, `address` đủ 6 trường kể cả `address2` rỗng, `item_id` 10 chữ số);
- khi tool trả `Error: invalid arguments`, đưa thông báo lỗi lại cho model và cho phép sửa rồi gọi lại tối đa một lần.

Chỉ số kỳ vọng: số ca Tool Schema / Arg Error từ 9 xuống ≤ 2, pass^1 tăng khoảng +4 đến +5 pp, đặc biệt ở các task `modify`.

## 4. Manifest đóng băng (Gate 4)
- model đích `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- sha256 của system prompt `d86a2784c728a8b6…`
- protocol k=4, n=4, giới hạn ngân sách cứng N21–N23 = **$27.40**
