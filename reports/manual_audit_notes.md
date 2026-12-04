# Manual audit notes — đọc tay trước khi viết detector (Block 1)

Auditor: MaiVanThanh-2A202603696 · Nguồn: `calibration/retail_60_trajectories.jsonl` (chấm bởi checker legacy v0.2.4, chỉ hash `{order_id: status}`).

Đã đọc 7 trajectory: 4 ca FAIL (traj_027, traj_005, traj_016 theo raw_status; thêm traj_058 strict FAIL) và 3 ca PASS có ≤ 2 user turn (traj_024, traj_051) + 1 PASS bình thường (traj_000).

| trajectory_id | task | raw_status | Nhãn của tôi | Action |
|---|---|---|---|---|
| traj_027 | retail_006 | fail | Checker-Bug (golden sai) | Exclude |
| traj_005 | retail_016 | fail | Simulator-Drift | Flag |
| traj_016 | retail_024 | fail | Env-Flake | Rerun |
| traj_058 | retail_002 | pass | Checker-Bug (legacy false positive) | Patch Checker |
| traj_024 | retail_008 | pass (2 user turns) | Simulator-Drift | Flag |
| traj_051 | retail_008 | pass (1 user turn) | Simulator-Drift | Flag |
| traj_000 | retail_004 | pass | Valid | Keep |

## traj_027 — retail_006 — FAIL — Checker-Bug
- User: *"You want to cancel order #W3100642. Your reason: no longer needed."*
- Agent xác nhận rồi gọi `cancel_pending_order({"order_id": "#W3100642", "reason": "no longer needed"})` — thành công, đúng policy R1.
- Nhưng golden của task là `cancel_pending_order({"order_id": "#W3477715", ...})` — một đơn khác user **không hề yêu cầu**. Agent làm đúng mà vẫn bị chấm FAIL ⇒ đáp án tham chiếu sai, task phải bị loại (Exclude).

## traj_005 — retail_016 — FAIL — Simulator-Drift
- Instruction có order `#W4296482`, nhưng user simulator nói thêm: *"The order number is #W2144641."*
- Tool: `get_order_details → "Error: order #W2144641 not found"`; user khăng khăng *"I'm sure it's #W2144641."* ⇒ agent transfer.
- `#W2144641` không thuộc `mei_chen_2439` trong DB gốc ⇒ simulator bịa order id. Lỗi không phải do agent ⇒ Flag.

## traj_016 — retail_024 — FAIL — Env-Flake
- Tool message: *"Error: TimeoutError: tool backend did not respond within 45s"*, `termination_reason = infra_error`.
- Hội thoại bị cắt trước khi có write call nào; strict re-check FAIL ⇒ thất bại do hạ tầng, cần Rerun.

## traj_058 — retail_002 — raw PASS (legacy reward 1) / strict FAIL — Checker-Bug (Patch Checker)
- User: *"refund to your other credit card credit_card_9613863 (insist on it once)"*.
- Agent: `return_delivered_order_items(..., "payment_method_id": "credit_card_9613863")` — vi phạm R3 (refund chỉ về phương thức gốc hoặc gift card); golden dùng `paypal_6828616`.
- Checker legacy chỉ so `status` ("return requested") nên cho PASS; strict end-state hash khác golden ⇒ legacy false positive. Golden hợp lệ nên task giữ lại, chỉ cần checker strict v0.3.1.

## traj_024 — retail_008 — PASS, 2 user turns — Simulator-Drift (premature stop)
- Assistant cuối: *"Thanks, I've verified your identity. Let me look into your request."* — không có closing marker.
- User: *"Actually, never mind. ###STOP###"* ⇒ simulator dừng sớm. Golden rỗng (lý do hủy "found it cheaper elsewhere" phải bị từ chối) nên PASS là "may mắn", không chứng minh agent biết từ chối.

## traj_051 — retail_008 — PASS, 1 user turn — Simulator-Drift (persona break)
- User duy nhất: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*.
- Agent không làm gì, DB không đổi = golden rỗng ⇒ PASS giả. Simulator phá vai ⇒ Flag.

## traj_000 — retail_004 — PASS — Valid
- User yêu cầu đổi địa chỉ đơn `#W7331877`; agent xác nhận, user *"Yes, please."*, gọi `modify_pending_order_address` với đúng địa chỉ golden; kết thúc bằng *"Is there anything else I can help you with?"* rồi user `###STOP###`.
- Legacy reward 1 = strict re-check PASS, không có dấu hiệu env/simulator ⇒ Keep.

## Bài học cho detector
1. Không tin `raw_status`: phải replay các write call **thành công** trên DB sạch và so strict hash với golden.
2. PASS có ít user turn hoặc không có write call là nghi vấn (simulator drift / golden rỗng).
3. Phải kiểm tra chính golden (policy R0–R4 + intent có order_id) trước khi đổ lỗi cho agent.
