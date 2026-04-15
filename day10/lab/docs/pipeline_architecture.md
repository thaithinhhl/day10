# Kiến trúc pipeline — Lab Day 10

**Nhóm:** day10-data-team  
**Cập nhật:** 2026-04-15

---

## 1. Sơ đồ luồng (bắt buộc có 1 diagram: Mermaid / ASCII)

```text
raw export CSV
  -> clean_rows()
  -> write cleaned + quarantine
  -> run_expectations()
  -> embed (upsert + prune)
  -> write manifest(run_id)
  -> freshness_check(SLA)
```

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner nhóm |
|------------|-------|--------|--------------|
| Ingest | `data/raw/*.csv` | list raw records | Ingestion Owner |
| Transform | raw records | cleaned CSV + quarantine CSV | Cleaning Owner |
| Quality | cleaned rows | expectation result + halt flag | Quality Owner |
| Embed | cleaned CSV | Chroma collection `day10_kb_lab` | Embed Owner |
| Monitor | manifest JSON | PASS/WARN/FAIL freshness | Monitoring Owner |

---

## 3. Idempotency & rerun

Pipeline idempotent theo 2 điểm:
- upsert theo `chunk_id` (không nhân bản vector khi rerun),
- prune id cũ không còn trong cleaned set (`embed_prune_removed`).

---

## 4. Liên hệ Day 09

Pipeline Day 10 publish dữ liệu sạch vào Chroma (`day10_kb_lab`), từ đó Day 09 agent có thể query cùng KB nhưng đảm bảo đúng version policy mới (refund 7 ngày, HR 12 ngày).

---

## 5. Rủi ro đã biết

- `sentence-transformers` tải chậm có thể fail install; đã có fallback embedding để giữ pipeline chạy.
- Freshness đang FAIL vì dữ liệu mẫu có `latest_exported_at` cũ hơn 24h.
