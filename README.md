# Caregiver Workforce & Shift Analysis (Jan–Nov 2026)

An end-to-end data analysis project examining 11 months of shift schedules across 9 anonymized caregivers (`S01`–`S09`). The goal is to evaluate total workload trends, shift balance, double-shift frequency, and potential burnout risks.

---

## 📂 Repository Structure
- `caregiver_analysis.ipynb` — Google Colab notebook containing data cleaning, validation, and visualization code.
- `process/caregiver_shifts_final.csv` — Cleaned, long-format master dataset (2,700 rows, 7 columns, anonymized).
- `result/` — Generated analytical visualizations (`.png`).

---

## 🧹 Data Preparation & Quality Control
- **Consolidation:** Merged 11 monthly Excel shift schedules into a single structured CSV dataset.
- **Validation:** Verified `0` missing values, `0` duplicate records (date + staff_id), and `100%` hour reconciliation against original source sheets.
- **Privacy:** Anonymized all staff names into IDs (`S01`–`S09`) and excluded raw Excel files.

---

## 📊 Key Visualizations & Insights

### 1. Monthly Working Hours Trend
![Monthly Working Hours](result/01_monthly_hours.png)
- **Peak Month:** August 2026 (`4,206 hrs`), closely followed by September (`4,029 hrs`).
- **Lowest Month:** November 2026 (`3,102 hrs`), aligning with active headcount fluctuations (7–9 caregivers/month).

### 2. Total Working Hours by Caregiver
![Staff Workload](result/02_staff_hours.png)
- **Balanced Core Team:** The 6 full-period caregivers (`S01`, `S03`, `S06`, `S07`, `S02`, `S05`) maintained a remarkably consistent load of **`5,151–5,268 hrs`** (~2.2% variance over 11 months).
- **Partial-Period Staff:** `S04` (`3,828 hrs`), `S08` (`3,636 hrs`), and `S09` (`1,449 hrs`) reflect shorter tenure or part-time schedules.

### 3. Shift Code Distribution
![Shift Distribution](result/03_shift_distribution.png)
- **Regular Day Shifts (`D`):** Accounted for the largest share at **923 records (34.2%)**.
- **Double Shifts (`D1+N` & `D+N`):** Combined to **916 records (33.9%)**, showing that caregivers worked 24–27 hour shifts nearly as often as standard 12-hour day shifts.

### 4. Peak Month Daily Heatmap (August 2026)
![August 2026 Heatmap](result/04_aug_heatmap.png)
- **Burnout Risk:** Several caregivers worked **2–3 consecutive 24–27 hour shifts** (e.g., `S01` on days 2–4, `S04` on days 17–19, `S07` on days 14–16).
- **Consistent Schedule:** `S08` worked **12 hrs/day for 31 consecutive days** with zero days off.
- **Flexible Support:** `S09` had the most days off (12 days).

---

## 🛠️ Tools Used
- **Python:** `pandas`, `matplotlib`, `seaborn`
- **Environment:** Google Colab
