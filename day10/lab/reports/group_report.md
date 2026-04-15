# Báo Cáo Nhóm — Lab Day 10: Data Pipeline & Data Observability

**Tên nhóm:** day10-data-team  
**Thành viên:**
| Tên | Vai trò (Day 10) | Email |
|-----|------------------|-------|
| Trần Thái Thịnh | Ingestion / Raw Owner | tranthaithinh258@gmail.com
| Trần Thái Thịnh | Cleaning & Quality Owner | 
| Trần Thái Thịnh | Embed & Idempotency Owner | 
| Trần Thái Thịnh | Monitoring / Docs Owner | 

**Ngày nộp:** 2026-04-15  
**Độ dài khuyến nghị:** 600–1000 từ

---

> **Nộp tại:** `reports/group_report.md`  
> **Deadline commit:** xem `SCORING.md` (code/trace sớm; report có thể muộn hơn nếu được phép).  
> Phải có **run_id**, **đường dẫn artifact**, và **bằng chứng before/after** (CSV eval hoặc screenshot).

---

## 1. Pipeline tổng quan (150–200 từ)

> Nguồn raw là gì (CSV mẫu / export thật)? Chuỗi lệnh chạy end-to-end? `run_id` lấy ở đâu trong log?

**Tóm tắt luồng:**

Triển khai pipeline ETL theo luồng ingest → clean → validate → embed → monitor.  
Raw input là `data/raw/policy_export_dirty.csv` có duplicate, doc lạ, stale policy và format date lỗi.  
Sau clean, pipeline ghi 2 artifact chính: `artifacts/cleaned/*.csv` và `artifacts/quarantine/*.csv`.  
Expectation suite quyết định halt/continue trước khi embed. Với run chuẩn (`run_id=sprint2`), toàn bộ expectation halt pass.  
Embed được thiết kế idempotent bằng `upsert chunk_id` và prune vector cũ không còn trong cleaned set.  
Mỗi lần chạy đều tạo `manifest_<run_id>.json` để theo dõi lineage và freshness.

**Lệnh chạy một dòng (copy từ README thực tế của nhóm):**

`CHROMA_COLLECTION=day10_kb_lab /home/thinhtt/.pyenv/versions/3.10.15/envs/Vin_Lab/bin/python etl_pipeline.py run --run-id sprint2`

---

## 2. Cleaning & expectation (150–200 từ)

> Baseline đã có nhiều rule (allowlist, ngày ISO, HR stale, refund, dedupe…). Nhóm thêm **≥3 rule mới** + **≥2 expectation mới**. Khai báo expectation nào **halt**.

### 2a. Bảng metric_impact (bắt buộc — chống trivial)

| Rule / Expectation mới (tên ngắn) | Trước (số liệu) | Sau / khi inject (số liệu) | Chứng cứ (log / CSV / commit) |
|-----------------------------------|------------------|-----------------------------|-------------------------------|
| R7: invalid_exported_at_format | Không có reason này | Có 1 dòng quarantine khi inject | `quarantine_inject-bad.csv` |
| R8: chunk_text_too_long | Không có reason này | Có 1 dòng quarantine khi inject | `quarantine_inject-bad.csv` |
| R9: strip invisible/BOM | Không có xử lý | Chunk BOM vẫn qua pipeline nhưng đã được clean trước embed | `cleaning_rules.py` |
| E7: chunk_id_unique | Không có check | `duplicate_chunk_id=0` | `run_after-fix.log` |
| E8: exported_at_iso_datetime | Không có check | `invalid_exported_at=0` trên run chuẩn | `run_after-fix.log` |

**Rule chính (baseline + mở rộng):**

- Baseline: allowlist doc_id, parse effective_date, quarantine HR stale, dedupe, refund 14→7.
- Rule mới: `invalid_exported_at_format`, `chunk_text_too_long`, `strip invisible/BOM`.
- Expectation mới: `chunk_id_unique` (halt), `exported_at_iso_datetime` (warn).

**Ví dụ 1 lần expectation fail (nếu có) và cách xử lý:**

Khi chạy `inject-bad` với `--no-refund-fix --skip-validate`, expectation `refund_no_stale_14d_window` fail (`violations=1`), nhưng pipeline vẫn tiếp tục embed để tạo dữ liệu before cho Sprint 3.

---

## 3. Before / after ảnh hưởng retrieval hoặc agent (200–250 từ)

> Bắt buộc: inject corruption (Sprint 3) — mô tả + dẫn `artifacts/eval/…` hoặc log.

**Kịch bản inject:**

Sử dùng `data/raw/policy_export_inject.csv` để chủ động tạo corruption: giữ stale refund 14 ngày, thêm 1 chunk quá dài và 1 dòng exported_at sai format.

**Kết quả định lượng (từ CSV / bảng):**

- `after_inject_bad.csv`: `q_leave_version` có `top1_doc_expected=no`.
- `after_fix.csv`: `q_leave_version` chuyển sang `top1_doc_expected=yes`.
- Log inject có `refund_no_stale_14d_window FAIL`; log after-fix chuyển về `OK`.

---

## 4. Freshness & monitoring (100–150 từ)

> SLA bạn chọn, ý nghĩa PASS/WARN/FAIL trên manifest mẫu.

SLA freshness đặt 24 giờ theo contract.  
Kết quả chạy `etl_pipeline.py freshness --manifest artifacts/manifests/manifest_after-fix.json` trả về FAIL do dữ liệu mẫu có `latest_exported_at` quá cũ (~121h), phù hợp đúng với cơ chế monitor mong muốn.

---

## 5. Liên hệ Day 09 (50–100 từ)

> Dữ liệu sau embed có phục vụ lại multi-agent Day 09 không? Nếu có, mô tả tích hợp; nếu không, giải thích vì sao tách collection.

Collection Day 10 được tách thành `day10_kb_lab` để tránh xung đột với Day 09 trong lúc test. Sau khi xác nhận quality pass, Day 09 có thể chuyển truy vấn sang collection này để dùng bản dữ liệu đã clean/validate.

---

## 6. Rủi ro còn lại & việc chưa làm

- Cần cài hoàn tất `sentence-transformers` để dùng embedding model chuẩn thay vì fallback.
- Chưa có scheduler tự động chạy pipeline/freshness định kỳ.
