# AnchorAudit-MRV

[![English](https://img.shields.io/badge/Lang-English-blue.svg)](./README.md)
[![Tiếng Việt](https://img.shields.io/badge/Lang-Ti%E1%BA%BFng%20Vi%E1%BB%87t-lightgrey.svg)](./README.vi.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Python](https://img.shields.io/badge/python-%E2%89%A53.10-blue.svg)

**Language:** **English** | [Tiếng Việt](./README.vi.md)

Simulation code and cached meteorological inputs reproducing the tables and checks in:

> **Limits of physical audit of irrigation logs and conditions for device anchoring in measurement, reporting, and verification of low-emission rice**  
> Xuan Van Mai, Duc Minh Phuong Le\*, Tri Nguyen Dang, Khanh Duy Truong, Tuong Tri Nguyen\*  

## Scope

This repository contains only the simulation code, cached ERA5 hourly weather data (Can Tho, Soc Trang, Ca Mau; 2024–2025), invariant tests, and reference outputs for evaluating three audit tiers over simulated alternate wetting and drying (AWD) irrigation logs:

1. **Tier 1 — Single-Configuration Model** ($\theta_0$, fixed threshold $\tau_0 = 5$ mm, physical filters $V_1, V_4, V_5$).
2. **Tier 2 — Robust Detector** ($V_{\mathrm{rob}}(L) = \bigcap_{\theta \in \Theta} V_\theta(L)$ paired with elastic tolerance $\tau(N_{\mathrm{event}})$, $\sigma_{\mathrm{event}} = 7.67$ mm).
3. **Tier 3 — Device Anchoring** (directional multiset differences $\Delta^-, \Delta^+$ and hourly depth deviation $\Delta_{\mathrm{depth}}$ against signed controller records $\mathcal{G}$ as an internal consistency check).

## Quick Reproduction

Requirements: Python $\ge$ 3.10 (`numpy`, `scipy`, `matplotlib`). Cached ERA5 inputs are included in `data/era5_multi/`, so no API key is required.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.lock
bash reproduce_paper.sh
```

## Paper Tables $\leftrightarrow$ Scripts & Reference Outputs

| Paper Element | Script | Output File |
|---|---|---|
| Table 1 (Parameters) | `src/log_filters.py`, `experiments/out_of_theta_probe.py` | — |
| Tables 2, 3, 4, 6 | `experiments/robust_audit_eval.py --seeds 10` / `--full-theta --seeds 3` | `outputs/eval_theta_reduced_10seeds.csv`, `outputs/eval_theta_full_3seeds.csv`, `outputs/_verified_numbers.json` |
| Table 5 ($d_{\mathrm{dry}}$ sensitivity) | `experiments/sweep_dry_threshold.py` | `outputs/sweep_dry_threshold.csv` |
| Out-of-$\Theta$ check (Section 3.1.3) | `experiments/out_of_theta_probe.py`, `experiments/out_of_theta_fraud.py`, `experiments/make_out_of_theta_summary.py` | `outputs/out_of_theta.csv`, `outputs/out_of_theta_fraud.csv`, `outputs/_out_of_theta_summary.json` |

## Repository Structure

```text
AnchorAudit-MRV/
├── README.md            # English documentation
├── README.vi.md         # Vietnamese documentation
├── data/                # Cached ERA5 hourly weather inputs & fetch script
├── src/                 # FAO-56 water balance, physical filters, uncertainty set Θ
├── experiments/         # Simulation, sensitivity sweep, and out-of-Θ scripts
├── tests/               # Invariant checks for water balance, filters, and propositions
├── outputs/             # Reference CSV/JSON outputs matching Tables 2–6
├── reproduce_paper.sh   # End-to-end simulation runner
├── requirements.lock    # Pinned Python dependencies
├── pyproject.toml       # Project metadata
└── LICENSE              # MIT License
```

## Funding & Contact

Funded by Hue University under grant number **DHH2025-19-07**.  
Corresponding authors: `Ldmphuong@hueuni.edu.vn`; `ntuongtri@hueuni.edu.vn`.
