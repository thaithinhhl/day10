# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Trần Thái Thịnh 
**Vai trò:** Ingestion / Cleaning / Embed / Monitoring — full-stack trong bài lab cá nhân  
**Ngày nộp:** 2026-04-15  
**Độ dài yêu cầu:** **400–650 từ** (ngắn hơn Day 09 vì rubric slide cá nhân ~10% — vẫn phải đủ bằng chứng)

---

## 1. Tôi phụ trách phần nào? (80–120 từ)

**File / module:**

- `etl_pipeline.py`
- `transform/cleaning_rules.py`
- `quality/expectations.py`
- `docs/runbook.md`, `docs/quality_report.md`

**Kết nối với thành viên khác:**

Bài này em thực hiện các nhân nên tự đảm nhận toàn bộ chain từ ingest đến monitoring và hoàn thiện sprint 4 hoàn thiện docs/report.


---

## 2. Một quyết định kỹ thuật (100–150 từ)


Về embed, giữ cơ chế idempotent theo baseline: upsert theo `chunk_id` + prune id không còn trong cleaned snapshot. Điều này giúp rerun không phình vector store và dễ trace theo `run_id`. Trong môi trường thiếu `sentence-transformers`, thì thêm fallback embedding tối giản để vẫn hoàn thành flow lab và tạo đủ evidence cho sprint 3–4.

---

## 3. Một lỗi hoặc anomaly đã xử lý (100–150 từ)

Anomaly rõ nhất là run inject (`run_id=inject-bad`) cố tình bỏ refund fix nên expectation fail:

`expectation[refund_no_stale_14d_window] FAIL (halt) :: violations=1`

Em vẫn cho pipeline tiếp tục bằng `--skip-validate` để tạo before snapshot cho Sprint 3 và thêm rule quarantine mới để bắt lỗi có chủ đích trong dữ liệu inject:
- `chunk_text_too_long`
- `invalid_exported_at_format`

Bằng chứng nằm ở `artifacts/quarantine/quarantine_inject-bad.csv`:
- dòng reason `chunk_text_too_long`
- dòng reason `invalid_exported_at_format`


---

## 4. Bằng chứng trước / sau (80–120 từ)

Before (`after_inject_bad.csv`):
- `q_leave_version ... top1_doc_expected=no`

After (`after_fix.csv`):
- `q_leave_version ... top1_doc_expected=yes`

Hai dòng này cho thấy retrieval cải thiện theo đúng mục tiêu versioning HR trong README.  
Ở mức vận hành, log `run_after-fix.log` cũng xác nhận expectation suite không còn halt fail và manifest được ghi thành công (`manifest_after-fix.json`).

---

## 5. Cải tiến tiếp theo (40–80 từ)

Nếu có thêm 2 giờ có thể sẽ thêm pre-publish gate tự động: chạy `eval_retrieval.py` sau embed và fail pipeline nếu `hits_forbidden=yes` cho các câu trọng yếu (refund, leave version). Cách này biến evidence sprint 3 thành guardrail runtime thay vì chỉ là báo cáo thủ công.
