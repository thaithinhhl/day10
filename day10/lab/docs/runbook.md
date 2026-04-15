# Runbook — Lab Day 10 (incident tối giản)

---

## Symptom

- Agent trả lời refund theo bản cũ “14 ngày làm việc”.
- Agent trả lời sai version phép năm (10 ngày thay vì 12 ngày).

---

## Detection

- Log expectation fail: `refund_no_stale_14d_window`.
- Eval CSV có câu `q_leave_version` top1 sai doc (`top1_doc_expected=no`) khi inject.
- Freshness FAIL nếu `latest_exported_at` quá SLA 24h.

---

## Diagnosis

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| 1 | Kiểm tra `artifacts/manifests/manifest_*.json` | Xác nhận `run_id`, `raw_path`, `no_refund_fix` |
| 2 | Mở `artifacts/quarantine/*.csv` | Xem `reason` để biết lỗi dữ liệu nguồn |
| 3 | Chạy `python eval_retrieval.py --out ...` | So sánh `contains_expected`, `hits_forbidden`, `top1_doc_expected` |

---

## Mitigation

- Chạy lại chuẩn: `python etl_pipeline.py run --run-id after-fix`.
- Nếu cần demo lỗi có chủ đích: `--no-refund-fix --skip-validate`.
- Sau rerun, chạy lại eval và freshness để xác nhận.

---

## Prevention

- Giữ expectation `refund_no_stale_14d_window` là `halt`.
- Alert khi freshness FAIL hoặc quarantine tăng đột biến.
- Ghi rõ owner contract tại `contracts/data_contract.yaml`.
