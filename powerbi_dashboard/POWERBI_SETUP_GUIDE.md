# Telco Customer Churn — Power BI Dashboard Setup Guide

Yeh folder (`powerbi_dashboard/`) tumhare `winterlab.ipynb` project ka complete, native **Power BI Project (`.pbip`)** dashboard hai — saath mein regenerated clean CSV datasets, 32 DAX measures, saved ML artifacts, aur ek offline interactive browser preview bhi hai.

---

## Folder Structure

```text
powerbi_dashboard/
├── TelcoChurnDashboard.pbip              # 👈 Is file ko Power BI Desktop mein open karo
├── TelcoChurnDashboard.SemanticModel/    # TMDL semantic model (11 tables, 32 DAX measures)
├── TelcoChurnDashboard.Report/           # PBIR 4-page executive report + custom theme
├── powerbi_data/                         # 11 clean CSV files regenerated from notebook
├── models/                               # Saved rf_model.joblib, lr_model.joblib, scaler.joblib
├── DAX_Measures_Reference.dax            # Copy-paste reference of all 32 DAX measures
├── dashboard_preview.html                # Instant offline interactive preview (browser me kholo)
└── POWERBI_SETUP_GUIDE.md                # Yeh guide
```

---

## Power BI Desktop me Kaise Open Karein (3 Steps)

1. **Power BI Desktop open karo** (latest version recommended — PBIP/PBIR/TMDL ab default supported hai).
   - Agar `.pbip` opening ka option greyed out ho (older Desktop version): `File → Options and settings → Options → Preview features` me **"Power BI Project (.pbip) save option"** aur **"Store semantic model using TMDL format"** enable karke restart karo.
2. **`TelcoChurnDashboard.pbip`** ko double-click ya `File → Open report` se open karo.
3. Top ribbon pe **Refresh** click karo — saare 11 CSV tables automatically `powerbi_data/` se load ho jayenge aur chaaron dashboard pages populate ho jayenge!
   - Optional: Ek baar load hone ke baad `File → Save As → .pbix` karke standard `.pbix` file bhi bana sakte ho.

### Agar folder kahin aur move karo (e.g., doosre PC pe)
1. Power BI Desktop me **Home → Transform data → Edit parameters**.
2. **`DataFolder`** parameter ko naye `powerbi_data` folder path par set karo.
3. **Apply & Refresh** — saari queries ek hi baar update ho jayengi!

---

## 4 Dashboard Pages Included

| Page | Purpose | Key Visuals |
|---|---|---|
| **1. Executive Overview** | Full portfolio EDA (7,043 customers) | 5 KPI cards, Contract / Internet / Tenure / Payment churn charts, Contract & Internet slicers |
| **2. Model Comparison** | Dummy vs LR vs Random Forest vs ANN | Metrics grouped chart, ROC curves, 10-bin calibration curve, benchmark summary table |
| **3. Threshold & Drivers** | Business ROI optimization & feature importance | RF vs LR net benefit curve, Precision/Recall/F1 trade-off, Top 12 RF churn drivers, threshold table |
| **4. CLV & Action Plan** | 24-month CLV & 2×2 retention quadrant | CLV vs Churn Risk scatter plot, segment summary table, CLV sensitivity chart, customer action list + slicers |

---

## 2 Important Notebook Findings (Transparency Notes)

1. **Data Leakage Fix (Cell 18)**:
   - Original notebook me `x_test[num_cols] = scaler.fit_transform(x_test[num_cols])` tha.
   - Local regeneration pipeline me proper `scaler.transform(x_test[num_cols])` use kiya gaya hai.
   - Exact comparison:
     - **Dummy**: ROC-AUC `0.5000`, Brier `0.2654` (identical)
     - **Logistic Regression**: Notebook `0.8351` → Leakage-free `0.8350` (Brier `0.1380`)
     - **Random Forest**: Notebook `0.8380` → Leakage-free `0.8373` (Brier `0.1371`)
     - **ANN**: Local machine pe TensorFlow installed nahi hai, isliye `model_comparison.csv` me `winterlab.ipynb` Cell 28 ke exact saved metrics (`0.8274` AUC, `0.6589` P, `0.5267` R, `0.5854` F1, `0.1412` Brier) rakhe gaye hain aur Source column me clearly mention hai.
2. **Threshold Tuning Mismatch Fix (Cells 32–33)**:
   - Cell 32 markdown me Random Forest choose kiya gaya tha, lekin Cell 33 code me `best_p = probs['Logistic Regression']` run hua tha (peak **\$13,900** net benefit at `t = 0.45`).
   - Jab humne properly **Random Forest** par threshold tuning chalaya (`threshold_summary.csv`), peak expected net benefit **\$14,620** aaya at **`t = 0.35`** (**+\$720 extra net benefit**, 73.8% recall, 55.5% precision, 0.634 F1, 73.5% ROI).
   - `threshold_summary_all_models.csv` me dono models (RF & LR) saved hain taaki Page 3 par side-by-side comparison dikh sake!
