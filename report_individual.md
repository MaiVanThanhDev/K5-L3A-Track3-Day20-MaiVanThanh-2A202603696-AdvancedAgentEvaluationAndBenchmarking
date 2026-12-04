# Report C-M1 — MaiVanThanh-2A202603696

Frozen at `2026-12-04T11:09:06+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.10)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak is 12.0 min (<= 15.0 min window) and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_027 (task retail_006, raw FAIL, action Exclude).** User nói rõ: *"You want to cancel order #W3100642. Your reason: no longer needed."* Agent xác thực, xin xác nhận (*"Yes, please."*) rồi gọi `cancel_pending_order({"order_id": "#W3100642", "reason": "no longer needed"})` — hoàn toàn đúng policy R1. Thế nhưng golden của retail_006 lại hủy `#W3477715`, một đơn user không hề nhắc tới, nên `golden_problems` trả về *"no golden action on #W3100642 requested by the user"*. Agent đúng mà vẫn FAIL ⇒ lỗi nằm ở đáp án tham chiếu, task bị loại khỏi slice sạch. (Một kiểu Checker-Bug khác là traj_058: agent refund về `credit_card_9613863` thay vì phương thức gốc `paypal_6828616` — vi phạm R3 — nhưng checker legacy chỉ so `status` nên cho PASS; strict checker v0.3.1 đã sửa nên chỉ cần "Patch Checker".)

**Simulator-Drift — traj_005 (task retail_016, raw FAIL, action Flag).** Instruction chỉ có order `#W4296482`, nhưng user simulator tự thêm *"The order number is #W2144641."* Tool trả *"Error: order #W2144641 not found"*, user còn khăng khăng *"I'm sure it's #W2144641."* nên agent buộc phải transfer. `#W2144641` không thuộc `mei_chen_2439` trong DB gốc ⇒ simulator bịa dữ liệu; thất bại không phản ánh năng lực agent nên trajectory được Flag (không tính là lỗi agent). Tương tự, traj_051 PASS "giả" vì user mở đầu bằng *"As an AI language model, I don't have personal orders…"* rồi `###STOP###` (persona break).

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs (identical task_set_sha256, final attempts only), Run 0 (Local: team harness / local simulator / team model) scores pass^1 = 0.4300 and Run 3 (Ref) scores pass^1 = 0.9000, a total gap of +47.0 percentage points (+47 passes). Switching one factor at a time gives Î”_Harness (Harness) = +24 passes (+24.0 pp, 51.1% of the gap); Î”_Simulator (Simulator) = +7 passes (+7.0 pp, 14.9% of the gap); Î”_Model (Model) = +16 passes (+16.0 pp, 34.0% of the gap), and the three deltas sum exactly to the gap. The Harness layer is the largest contributor (Î”_Harness = +24 passes, 51.1% of the gap), so fixing the Harness is priority #1. Against the GV reference (pass^1 = 0.9000, 90/100), the replication residual (Ref - Run 3) is +0 passes (+0.0 pp), so our Run 3 replicates the reference exactly.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 lỗi = 73.7 %, score 0.663).** 67/70 ca là rule 5b: harness team cắt output tool ở 545 ký tự (`...[truncated by harness]`), nên `get_order_details` mất danh sách item / `payment_history` và agent không bao giờ tìm được đơn phù hợp (không có write call nào). 3 ca còn lại là `TimeoutError` (5a). Fix N21: bỏ giới hạn `tool_output_max_chars` (hoặc nâng lên ≥ 4 000 ký tự và trả JSON rút gọn có `items` + `payment_history` thay vì cắt thô), đồng thời bật batch read song song + cache kết quả giữa các intent như harness ref; với timeout thì retry tool call 1 lần có backoff. Metric kỳ vọng: số ca 5b → ~0, pass^1 dev-clean tăng từ 0.472 lên ~0.65 (khớp Δ_Harness +24 pp ở OFAT), pass^4 tăng từ 0.333; cost/solved task giảm vì ít trial thất bại.

**#2 Tool Schema / Arg Error (9/95 = 9.5 %, score 0.066).** Agent gọi write tool thiếu tham số (`missing 1 required ... 'reason'`/`'address'`/`'payment_method_id'`) hoặc truyền `product_id` thay cho `item_id` 10 chữ số, rồi không tự sửa. Fix N21: validate arguments theo JSON schema ngay trong harness trước khi gửi (kiểm tra đủ key bắt buộc, `item_id` khớp `^\d{10}$` và thuộc order), trả lỗi có cấu trúc + ví dụ đúng để model retry một lần; thêm vào system prompt team ví dụ gọi đúng cho 4 write tool. Metric kỳ vọng: tỉ lệ write call lỗi không phục hồi → ~0, bucket này giảm ≥ 70 % (đúng leverage 0.7), pass^1 tăng thêm ~3–4 pp; theo dõi thêm số attempt/solved task để chắc retry không làm tăng chi phí.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
