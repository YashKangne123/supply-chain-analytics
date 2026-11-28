# Supply Chain Delivery Risk & Profitability Analytics

End-to-end exploratory data analysis (EDA) and statistical hypothesis testing project on **180,519 commercial supply chain order records** (`DataCoSupplyChainDataset.csv`).

## Key Analysis & Findings
- **Data Cleaning & Temporal Feature Engineering:** Parsed `order date (DateOrders)` into year/month features, audited missing values, and analyzed delivery status, sales distribution, and department-level profitability.
- **Statistical Hypothesis Testing (`scipy.stats`):**
  - **Chi-Square Test (Shipping Mode vs. Late Delivery Risk):** $\chi^2 = 31,425.00$, $p < 0.001$ — confirmed strong dependency between shipping tier and late delivery risk.
  - **One-Way ANOVA:** Evaluated profit variance across customer segments ($F = 0.26, p = 0.767$) and shipping duration across global regions ($F = 1.28, p = 0.173$).
- **Business Insights:** Uncovered an **85.11% combined SLA failure rate** for Premium Shipping (First & Second Class) and identified top profit-driving departments (e.g., Fan Shop at **\$1.50M** total profit).

## Tech Stack
- Python, Pandas, NumPy, SciPy (`scipy.stats`), Matplotlib, Seaborn, Jupyter Notebook

## Author
**Yash Kangane** — PGCP-AI, C-DAC Kharghar | [GitHub](https://github.com/YashKangne123)
