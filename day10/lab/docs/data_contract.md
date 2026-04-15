# Data contract — Lab Day 10

> Bắt đầu từ `contracts/data_contract.yaml` — mở rộng và đồng bộ file này.

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|-------------------|-------------------|----------------|
| Policy export CSV | batch file | duplicate, stale version | `quarantine_records`, `refund_no_stale_14d_window` |
| HR policy feed | batch file | effective_date cũ (2025) | `stale_hr_policy_effective_date` count |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| chunk_id | string | Có | ID ổn định theo hash |
| doc_id | string | Có | Thuộc allowlist contract |
| chunk_text | string | Có | Min 8 chars, max 300 chars (rule mới) |
| effective_date | date | Có | Chuẩn YYYY-MM-DD |
| exported_at | datetime | Có | Chuẩn YYYY-MM-DDTHH:MM:SS |

---

## 3. Quy tắc quarantine vs drop

Record vi phạm được ghi vào `artifacts/quarantine/*.csv` với cột `reason`.
- Team data owner review quarantine trước khi rerun.
- Không drop vĩnh viễn; dữ liệu được sửa từ nguồn và nạp lại qua pipeline.

---

## 4. Phiên bản & canonical

Canonical cho refund là `data/docs/policy_refund_v4.txt` với cửa sổ 7 ngày.
Chunk chứa nội dung 14 ngày được xem là stale và phải bị fix hoặc fail expectation.
