# Part 1 — Data Audit, EDA & Business Understanding

## Overview

This part of the D2C Customer Churn Intelligence Capstone covers:
- Loading and inspecting all raw datasets
- Data quality audit (missing values, duplicates, outliers, join issues)
- Exploratory data analysis on customer behavior, orders, support tickets, web events, and churn distribution
- Five evidence-backed churn-risk hypotheses
- A business memo for the retention team

**Snapshot Date:** `2025-09-30`  
**Target:** `churn_next_60d` — no purchase in 60 days after snapshot

---

## File Structure

```
Part1-Data-Audit-EDA/
├── eda_audit.ipynb          ← Main analysis notebook
├── charts/                  ← Generated EDA charts
├── Data_quality_report.md   ← Structured quality report
├── business_memo.md         ← Business recommendations memo
├── requirements.txt         ← Python dependencies
└── README.md
```

---

## Python Environment

This project was developed and tested with the following environment:

| Property | Value |
|---|---|
| **Python Version** | Python 3.14.4 |
| **Python Executable** | `~\AppData\Local\Python\pythoncore-3.14-64\python.exe` |
| **OS** | Windows 11 (64-bit) |

> **Note:** To avoid compatibility issues, please use **Python 3.14.x (64-bit)**. You can download it from [python.org](https://www.python.org/downloads/). On Windows, run commands using `python` (not `python3`).

---

## Setup & Run Instructions

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd Part1-Data-Audit-EDA
```

### 2. Create a virtual environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Place the dataset files
Copy the following CSV files into a `data/` folder inside this directory:
```
data/
├── customers.csv
├── orders.csv
├── support_tickets.csv
├── web_events_snapshot.csv
├── churn_labels.csv
├── rfm_modeling_snapshot.csv
└── intervention_history.csv
```

### 5. Run the notebook
```bash
jupyter notebook eda_audit.ipynb
```
Run all cells from top to bottom (`Kernel > Restart & Run All`).

---

## Outputs

| File | Description |
|---|---|
| `eda_audit.ipynb` | Full EDA notebook with 6+ charts/tables |
| `charts/` | Directory containing the generated EDA charts |
| `data_quality_report.md` | Structured audit of all data issues |
| `business_memo.md` | Short memo for business stakeholders |

---

## Key Findings Summary

See `business_memo.md` for the full narrative and `eda_audit.ipynb` for supporting charts.

---

## Notes

- All analysis uses data on or before `2025-09-30` only.
- Post-snapshot orders in `orders.csv` are NOT used as features.
