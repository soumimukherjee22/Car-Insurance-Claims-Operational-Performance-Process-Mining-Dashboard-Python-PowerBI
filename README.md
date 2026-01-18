\# 🏎️ Car Insurance Claims: Process Mining & Operational Analysis

\!\[Python\](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)  
\!\[Power BI\](https://img.shields.io/badge/Power\_BI-Dashboard-yellow?logo=power-bi)  
\!\[Pandas\](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)  
\!\[SLA Compliance\](https://img.shields.io/badge/SLA\_Compliance-15.84%25-red)

\#\# 📌 Project Overview  
This project performs an end-to-end **\*\*Process Mining\*\*** analysis on a synthetic dataset of 30,000 car insurance claims (180,000 events). The goal was to identify why only **\*\*15.8% of claims\*\*** meet the corporate 30-day Service Level Agreement (SLA) and to pinpoint exactly where bottlenecks occur in the lifecycle of a claim.

\#\#\# 🎯 Key Objectives  
\* **\*\*Audit Process Health:\*\*** Measure the end-to-end cycle time for claims.  
\* **\*\*Identify Bottlenecks:\*\*** Locate specific activities causing the most significant delays.  
\* **\*\*Performance Benchmarking:\*\*** Analyze agent productivity and claim costs across demographics.  
\* **\*\*Data Storytelling:\*\*** Transform raw event logs into an executive-level Power BI dashboard.

\---

\#\# 📊 Key Insights & Results  
\* **\*\*The "FNOL" Bottleneck:\*\*** The *\*First Notification of Loss\** (FNOL) phase is the slowest part of the process, averaging **\*\*360 hours (15 days)\*\***.  
\* **\*\*Efficiency Gap:\*\*** The average total cycle time is **\*\*35.01 days\*\***, which is 5 days over the target SLA.  
\* **\*\*Agent Impact:\*\*** Michael Garcia processed the highest volume of high-value claims ($402k+), while Elizabeth Smith showed high efficiency in claim resolution.  
\* **\*\*Demographics:\*\*** "Middle Age" claimants represent the highest frequency of claims, though average costs remain consistent across groups (\~$5,498).

\---

\#\# 🛠️ Tech Stack & Workflow

\#\#\# Phase 1: Data Engineering (Python)  
The \`claims\_process\_analysis.ipynb\` handles the heavy lifting:  
\* **\*\*Time Delta Calculation:\*\*** Engineered features to measure the gap between 180,000 timestamps using \`.shift()\` and \`groupby\`.  
\* **\*\*SLA Tagging:\*\*** Created binary classifiers to flag non-compliant claims.  
\* **\*\*Data Cleaning:\*\*** Validated that the dataset had zero null values and consistent event ordering.

\#\#\# Phase 2: Business Intelligence (Power BI)  
The \`Operational Performance Dashboard.pdf\` showcases:  
\* **\*\*Executive KPIs:\*\*** Total Claims, Avg Cycle Time, and SLA Compliance Rate.  
\* **\*\*Bottleneck Heatmap:\*\*** Visualizes time-heavy activities (Assign Claim, Claim Decision).  
\* **\*\*Financial Breakdown:\*\*** Claim amounts by policy type (Liability, Comprehensive, Collision).

\---

\#\# 📂 Repository Structure  
\`\`\`text  
├── claims\_process\_analysis.ipynb     \# Data cleaning & KPI engineering (Python)  
├── activity\_duration.csv             \# Processed dataset for BI tools  
├── Operational\_Dashboard.pdf         \# Exported view of the Power BI report  
└── README.md                         \# Project documentation  
---

🚀 How to Use

1. **Clone the repo:**  
   Bash  
   git clone \[https://github.com/YOUR\_USERNAME/YOUR\_REPO\_NAME.git\](https://github.com/YOUR\_USERNAME/YOUR\_REPO\_NAME.git)

2. **Run Analysis:** Open the .ipynb file in Jupyter or VS Code to see the data transformation steps.  
3. **View Dashboard:** Open the PDF to see the final visual insights and operational recommendations.

## ---

**💡 Recommendations**

1. **Reduce Intake Lag:** Automating the FNOL phase could save up to 10 days per claim.  
2. **Staffing Reallocation:** Additional adjusters should be assigned during peak months (January/August) where claim volumes spike.  
3. **Process Redesign:** Optimize the "Assign Claim" to "Claim Decision" handoff to eliminate the 120-hour idle time.

---

**Author:** Soumi Mukherjee

**LinkedIn:** [www.linkedin.com/in/soumimukherjeeofficial](http://www.linkedin.com/in/soumimukherjeeofficial)

**Portfolio:** https://soumi-mukherjee-data-ana-2g7izmw.gamma.site