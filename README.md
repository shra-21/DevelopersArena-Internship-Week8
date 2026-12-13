# 🏆 Week 8 Capstone Project: Enterprise Retention, Revenue Growth & Expansion Strategy

> *Developers Arena Python Internship — End-to-End Real-World Business Analysis & Portfolio Capstone*

## Project Overview
This capstone project solves a multi-faceted enterprise business challenge by integrating **900 real records** across three operational domains—**Customer Churn (`500` accounts)**, **Retail Sales (`100` transactions)**, and **Real Estate Expansion Benchmarks (`300` properties)**—to answer three executive questions:
1. **Customer Retention:** Why are customers churning (`10.6%` overall attrition), and which accounts carry the highest early-tenure risk?
2. **Regional & Product Growth:** What explains the `₹18.6L` retail revenue gap between top-performing **North (`₹39.8L`)** and **West (`₹21.2L`)** regions?
3. **Capital-Efficient Hub Expansion:** Which market tier (**City Center**, **Suburb**, or **Rural**) optimizes expansion CapEx while preserving urban accessibility?

### Objectives & Success Metrics
- Clean, validate, and relationally integrate multi-source CSV datasets (`customer_churn.csv` + `sales_data.csv` + `house_prices.csv`) with zero data loss.
- Execute **3+ analytical techniques**: (1) Cohort & Exploratory Segmentation, (2) Inferential Hypothesis Testing (`Welch t-test`, `ANOVA`, `Chi-Square`), and (3) Predictive Modeling (`Multiple OLS Regression` + `L2 Logistic Churn Risk Scoring`).
- Deliver executive-ready artifacts: **1-page Executive Summary PDF**, **7-page Technical Report PDF**, **15-slide PowerPoint Presentation**, and a **90-day Implementation Plan**.

---

## Setup Instructions
1. **Navigate to the capstone directory:**
   ```bash
   cd capstone-business-analysis
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the modular notebooks in sequence (or run the master notebook):**
   ```bash
   python -m nbconvert --to notebook --execute --inplace notebooks/1_data_cleaning.ipynb
   python -m nbconvert --to notebook --execute --inplace notebooks/2_eda.ipynb
   python -m nbconvert --to notebook --execute --inplace notebooks/3_analysis.ipynb
   python -m nbconvert --to notebook --execute --inplace capstone_analysis.ipynb
   ```
   *(Or open `capstone_analysis.ipynb` in JupyterLab / VS Code and click **Run All**.)*

---

## Code Structure
```text
capstone-business-analysis/
├── capstone_analysis.ipynb                  # Master end-to-end portfolio notebook (Phases 1–5)
├── requirements.txt                         # pandas, numpy, matplotlib, seaborn, scipy, python-pptx, nbconvert
├── README.md                                # Comprehensive capstone & portfolio guide
├── data/
│   ├── customer_churn.csv                   # Raw customer subscription & churn dataset (500 rows)
│   ├── sales_data.csv                       # Raw retail transaction dataset (100 rows)
│   ├── house_prices.csv                     # Raw real estate expansion benchmark dataset (300 rows)
│   ├── raw_data.csv                         # Unified raw customer + sales left-join (500 rows x 15 cols)
│   ├── cleaned_data.csv                     # Cleaned, feature-engineered customer+sales table (500 rows)
│   └── house_prices_cleaned.csv             # Cleaned real estate dataset with Price_Per_SqFt (300 rows)
├── notebooks/
│   ├── 1_data_cleaning.ipynb                # Phase 2: Schema validation, ID normalization & feature engineering
│   ├── 2_eda.ipynb                          # Phase 3: Cross-domain EDA & figure generation
│   └── 3_analysis.ipynb                     # Phase 4 & 5: Hypothesis tests, OLS/Logistic models & ROI roadmap
├── reports/
│   ├── executive_summary.pdf                # 1-page C-suite executive brief
│   ├── technical_report.pdf                 # 7-page comprehensive technical report
│   └── figures/                             # 6 publication-ready visualizations (PNG, 150 DPI)
│       ├── 01_churn_tenure_contract.png
│       ├── 02_sales_trends_region_product.png
│       ├── 03_customer_ltv_segmentation.png
│       ├── 04_house_price_benchmark.png
│       ├── 05_correlation_and_drivers.png
│       └── 06_implementation_roadmap.png
└── presentation/
    └── business_presentation.pptx           # 15-slide executive PowerPoint presentation
```

---

## Visual Documentation & Key Findings

### 1. Customer Retention & Contract Attrition (`01_churn_tenure_contract.png`)
![Customer Churn by Contract and Tenure](reports/figures/01_churn_tenure_contract.png)
- **Month-to-month** accounts churn at **20.6%** compared to **4.3%** for **One-year** contracts (`Chi-Square p < 0.001`).
- Churned accounts exhibit dramatically shorter tenure (**median 6 months**) than retained accounts (**median 42 months**, Welch `p = 8.98e-130`).

### 2. Retail Sales Trajectory & Regional Product Matrix (`02_sales_trends_region_product.png`)
![Retail Sales Trends and Heatmap](reports/figures/02_sales_trends_region_product.png)
- Total retail revenue reaches **₹12,365,048** across 100 orders (`₹123,650` average order value), rebounding **+69%** from February (`₹26.6L`) to March (`₹44.9L`).
- **North** (`₹39.8L`) significantly outperforms **West** (`₹21.2L`, Welch `p = 0.0211`), anchored by **North × Laptop** (`₹18.0L`).

### 3. Customer LTV & Early-Tenure Risk Cliff (`03_customer_ltv_segmentation.png`)
![Customer LTV and Tenure Risk](reports/figures/03_customer_ltv_segmentation.png)
- Accounts in the **`0–12m` cohort** experience a **63.1%** churn rate, dropping to **0.0%** beyond 12 months—pinpointing Year 1 as the highest-leverage retention window.

### 4. Real Estate Hub Expansion Cost Benchmarking (`04_house_price_benchmark.png`)
![Real Estate Cost Benchmarking](reports/figures/04_house_price_benchmark.png)
- Property location drives significant cost differences (**One-Way ANOVA `F = 58.68, p = 3.34e-22`**): **City Center** averages **₹33.15M** (`₹12,526/sq.ft.`), **Suburb** averages **₹25.11M** (`₹9,681/sq.ft.`, **24.3% lower CapEx**), and **Rural** averages **₹16.46M** (`₹6,442/sq.ft.`).

### 5. Correlations & Predictive Risk Drivers (`05_correlation_and_drivers.png`)
![Correlations and Logistic Churn Drivers](reports/figures/05_correlation_and_drivers.png)
- Standardized L2-regularized Logistic Regression (80/20 split) confirms `Tenure` as the strongest protective driver and `MonthlyCharges` + `Month-to-month` status as primary churn accelerators.

### 6. 90-Day Strategic Implementation Plan (`06_implementation_roadmap.png`)
![90-Day Strategic Implementation Roadmap](reports/figures/06_implementation_roadmap.png)

| Phase | Timeline | Initiative | Target KPI / Quantified Impact |
|---|---|---|---|
| **Phase 1** | Days 1–30 | Year-1 Onboarding Concierge & 1-Year Contract Migration Incentives | Cut `0–12m` churn by 35% (`~₹14.8L` ARR protected) |
| **Phase 2** | Days 31–60 | West-Region Laptop + Accessory Bundles & VIP Loyalty Perks | `+25%` West AOV uplift (`~₹12.5L` incremental revenue) |
| **Phase 3** | Days 61–90 | Suburb-First Hub Site Selection via OLS Pricing Guardrails | Save `~₹80.4L` CapEx per hub vs. City Center |

---

## Technical Details
- **Data Integration & Cleaning (`notebooks/1_data_cleaning.ipynb`):** Maps `CUST001`–`CUST100` to `C00001`–`C00100`, enforces `one_to_one` relational integrity across 500 accounts, verifies `Total_Sales == Quantity * Price`, and derives `Combined_LTV`, `Has_Purchase`, `Tenure_Group`, `Charge_Tier`, and `Price_Per_SqFt`.
- **Inferential Statistics (`notebooks/3_analysis.ipynb`):** Welch's unequal-variance t-tests, Chi-Square contingency test, and One-Way ANOVA (`scipy.stats`).
- **Predictive Modeling (`notebooks/3_analysis.ipynb` & `capstone_analysis.ipynb`):**
  - **Multiple OLS Regression (`house_prices_cleaned.csv`, 80/20 split):** Predicts property valuation from `Area`, `Bedrooms`, `Bathrooms`, `Age`, `Location`, and `Property_Type`.
  - **Newton-Raphson L2 Logistic Regression (`cleaned_data.csv`, 80/20 split):** Standardized gradient/Hessian IRLS solver scoring customer churn probability.
- **Automated Reporting (`capstone_analysis.ipynb`):** Generates `reports/executive_summary.pdf` (1 page), `reports/technical_report.pdf` (7 pages), and `presentation/business_presentation.pptx` (15 slides via `python-pptx`).

---

## Testing Evidence
End-to-end validation assertions run automatically in `notebooks/1_data_cleaning.ipynb` and `capstone_analysis.ipynb`:
- Exact row counts verified (`500` customer/sales rows, `100` active orders, `300` real-estate records; `Total_Sales == Quantity * Price` with zero mismatches).
- Out-of-sample 80/20 model validation verified on held-out test splits (`n = 60` properties for Multiple OLS, `n = 100` accounts for Logistic Churn).
- Artifact completeness assertions verify non-empty generation of `reports/executive_summary.pdf`, `reports/technical_report.pdf`, `presentation/business_presentation.pptx`, and all 6 figures in `reports/figures/`.
