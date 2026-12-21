# AnchorAudit-MRV

[![English](https://img.shields.io/badge/Lang-English-lightgrey.svg)](./README.md)
[![Tiếng Việt](https://img.shields.io/badge/Lang-Ti%E1%BA%BFng%20Vi%E1%BB%87t-blue.svg)](./README.vi.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Python](https://img.shields.io/badge/python-%E2%89%A53.10-blue.svg)

**Ngôn ngữ:** [English](./README.md) | **Tiếng Việt**

Mã nguồn và dữ liệu khí tượng phục vụ tái lập toàn bộ các thử nghiệm mô phỏng của nghiên cứu:

> **Giới hạn của kiểm toán vật lý nhật ký tưới và điều kiện áp dụng neo theo thiết bị trong đo đạc, báo cáo, thẩm định lúa phát thải thấp**  
> Mai Xuân Văn, Lê Đức Minh Phương\*, Nguyễn Đăng Trị, Trương Khánh Duy, Nguyễn Tương Tri\*  

## Phạm vi

Kho mã này chỉ chứa mã chạy mô phỏng, dữ liệu khí tượng ERA5 theo giờ đã lưu sẵn (Cần Thơ, Sóc Trăng, Cà Mau; năm 2024–2025), kiểm tra bất biến và các tệp kết quả đối chiếu cho ba tầng kiểm toán nhật ký tưới khô-ướt luân phiên (AWD) mô phỏng:

1. **Tầng 1 — Mô hình đơn cấu hình** ($\theta_0$, ngưỡng tuyệt đối $\tau_0 = 5$ mm, bộ lọc vật lý $V_1, V_4, V_5$).
2. **Tầng 2 — Bộ phát hiện bền vững** ($V_{\mathrm{rob}}(L) = \bigcap_{\theta \in \Theta} V_\theta(L)$ kết hợp ngưỡng co giãn $\tau(N_{\mathrm{event}})$, $\sigma_{\mathrm{event}} = 7{,}67$ mm).
3. **Tầng 3 — Phép neo thiết bị** (đối chiếu hiệu đa tập $\Delta^-, \Delta^+$ và độ lệch mức tưới theo giờ $\Delta_{\mathrm{depth}}$ với bản ghi thiết bị có chữ ký $\mathcal{G}$ như phép kiểm tra tính nhất quán nội tại).

## Tái lập nhanh

Yêu cầu: Python $\ge$ 3.10 (`numpy`, `scipy`, `matplotlib`). Dữ liệu ERA5 đã được lưu sẵn trong `data/era5_multi/`, không cần API key.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.lock
bash reproduce_paper.sh
```

## Ánh xạ Bảng kết quả $\leftrightarrow$ Mã mô phỏng & Tệp đầu ra

| Thành phần bản thảo | Script mô phỏng | Tệp đầu ra đối chiếu |
|---|---|---|
| Bảng 1 (Tham số) | `src/log_filters.py`, `experiments/out_of_theta_probe.py` | — |
| Bảng 2, 3, 4, 6 | `experiments/robust_audit_eval.py --seeds 10` / `--full-theta --seeds 3` | `outputs/eval_theta_reduced_10seeds.csv`, `outputs/eval_theta_full_3seeds.csv`, `outputs/_verified_numbers.json` |
| Bảng 5 (Độ nhạy $d_{\mathrm{dry}}$) | `experiments/sweep_dry_threshold.py` | `outputs/sweep_dry_threshold.csv` |
| Kiểm tra ngoài $\Theta$ (Mục 3.1.3) | `experiments/out_of_theta_probe.py`, `experiments/out_of_theta_fraud.py`, `experiments/make_out_of_theta_summary.py` | `outputs/out_of_theta.csv`, `outputs/out_of_theta_fraud.csv`, `outputs/_out_of_theta_summary.json` |

## Cấu trúc kho mã

```text
AnchorAudit-MRV/
├── README.md            # Tài liệu tiếng Anh
├── README.vi.md         # Tài liệu tiếng Việt
├── data/                # Dữ liệu khí tượng ERA5 và script tải dữ liệu
├── src/                 # Mô hình cân bằng nước FAO-56, bộ lọc vật lý, tập bất định Θ
├── experiments/         # Script mô phỏng, quét độ nhạy d_dry và kiểm tra ngoài Θ
├── tests/               # Kiểm tra bất biến cân bằng nước, bộ lọc và mệnh đề
├── outputs/             # Tệp CSV/JSON đối chiếu khớp Bảng 2–6
├── reproduce_paper.sh   # Kịch bản chạy lại toàn bộ mô phỏng
├── requirements.lock    # Phiên bản thư viện cố định
├── pyproject.toml       # Thông tin dự án
└── LICENSE              # Giấy phép MIT
```

## Tài trợ & Liên hệ

Nghiên cứu được tài trợ bởi Đại học Huế trong khuôn khổ đề tài mã số **DHH2025-19-07**.  
Tác giả liên hệ: `Ldmphuong@hueuni.edu.vn`; `ntuongtri@hueuni.edu.vn`.
