# Unit & Invariant Tests

Chạy trực tiếp bằng Python (các tệp test kết thúc bằng `sys.exit(...)`):

```bash
for f in tests/test_*.py; do python3 "$f" || exit 1; done
```

| Tệp | Phạm vi kiểm tra |
|---|---|
| `test_water_balance.py` | Bất biến mô hình cân bằng nước FAO-56 |
| `test_log_filters.py` | 46 phép thử bộ lọc vật lý $V_1, V_2, V_4, V_5$ và phép neo thiết bị |
| `test_dmax_proposition.py` | Kiểm chứng điều kiện bất biến độ thiếu hụt (Mệnh đề 2) |
