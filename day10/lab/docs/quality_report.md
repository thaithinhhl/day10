# Quality report — Lab Day 10 (nhóm)

**run_id:** inject-bad vs after-fix  
**Ngày:** 2026-04-15

---

## 1. Tóm tắt số liệu

| Chỉ số | Trước (inject-bad) | Sau (after-fix) | Ghi chú |
|--------|---------------------|-----------------|---------|
| raw_records | 10 | 10 | Không đổi |
| cleaned_records | 6 | 6 | Không đổi |
| quarantine_records | 4 | 4 | Inject có thêm reason mới |
| Expectation halt? | Có (`refund_no_stale_14d_window`) | Không | Sau fix pass toàn bộ halt checks |

---

## 2. Before / after retrieval (bắt buộc)

File bằng chứng:
- `artifacts/eval/after_inject_bad.csv`
- `artifacts/eval/after_fix.csv`

**Câu hỏi then chốt:** refund window (`q_refund_window`)  
**Trước:** `contains_expected=yes` nhưng index có chunk stale vì run inject đã bỏ refund fix.  
**Sau:** giữ `contains_expected=yes` và pipeline chuẩn không còn expectation fail về refund.

**Merit:** versioning HR — `q_leave_version`

**Trước:** `top1_doc_expected=no` (top1 không phải `hr_leave_policy`).  
**Sau:** `top1_doc_expected=yes` với top1 preview đúng “12 ngày phép năm”.

---

## 3. Freshness & monitor

Kết quả lệnh:

```bash
python etl_pipeline.py freshness --manifest artifacts/manifests/manifest_after-fix.json
```

Output: `FAIL` vì `latest_exported_at=2026-04-10T08:00:00`, age ~121h > SLA 24h.

Diễn giải: pipeline chạy đúng nhưng dữ liệu nguồn mẫu cố ý cũ, nên monitor đang cảnh báo đúng theo hợp đồng freshness.

---

## 4. Corruption inject (Sprint 3)

Kịch bản inject dùng file `data/raw/policy_export_inject.csv`:
- giữ chunk refund stale “14 ngày” và chạy với `--no-refund-fix --skip-validate`,
- thêm chunk quá dài để trigger `chunk_text_too_long`,
- thêm dòng `exported_at` sai format để trigger `invalid_exported_at_format`.

Kết quả phát hiện:
- expectation `refund_no_stale_14d_window` FAIL,
- quarantine ghi rõ reason mới ở `artifacts/quarantine/quarantine_inject-bad.csv`.

---

## 5. Hạn chế & việc chưa làm

- Chưa dùng embedding model sentence-transformers do lỗi tải package mạng.
- Đang dùng fallback embedding hash để bảo toàn luồng lab và tạo đủ artifact.
