**🚗 Car Insurance Claims – Operational Performance & Process Mining Dashboard**

\!\[Python\](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)  
\!\[Power BI\](https://img.shields.io/badge/Power\_BI-Dashboard-yellow?logo=power-bi)  
\!\[Pandas\](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)  
\!\[SLA Compliance\](https://img.shields.io/badge/SLA\_Compliance-15.84%25-red)

📌 Project Overview
This project delivers an end-to-end Process Mining and Operational Performance analysis of a Car Insurance Claims Event Log dataset containing 30,000 unique claims and ~180,000 process events.
The goal was to analyze process efficiency, identify operational bottlenecks, monitor SLA compliance, and evaluate resource performance using Python for data engineering and Power BI for advanced analytics and visualization.
The final output is an interactive Operational Performance Dashboard that enables stakeholders to make data-driven decisions to optimize the insurance claims lifecycle.

---

🎯 Business Objectives
• Analyze the end-to-end claims lifecycle using event-level data
• Measure process efficiency and cycle time performance
• Monitor compliance against a 30-day Service Level Agreement (SLA)
• Identify process bottlenecks and high-delay activities
• Evaluate agent performance, claim costs, and demographic trends
• Provide actionable insights for operational improvement

---

🧩 Dataset Description

• Source: Kaggle – Car Insurance Claims Event Log for Process Mining

• Key Features:
 • Case-based event log structure (case_id, activity_name, timestamp)
 • Claim attributes (claim amount, policy type, accident type)
 • Resource data (agent, adjuster)
 • Claimant demographics (age group)
 • Vehicle details (make, model, year)
This structure enables true process mining analysis, including sequence tracking, waiting time analysis, and SLA evaluation.

---

🛠️ Technical Approach
🔹 Data Engineering (Python)
• Cleaned and preprocessed raw event logs using Pandas
• Handled missing values and inconsistent timestamps
• Sorted events by case_id and timestamp to preserve process logic
• Engineered key metrics:
End-to-End Cycle Time
Activity Duration
Waiting Time Between Activities
SLA Breach Flags

🔹 Analytics & Visualization (Power BI)
• Designed a multi-page Operational Performance Dashboard
• Built advanced DAX measures for:
Cycle time calculations
SLA compliance tracking
Resource performance metrics

• Created interactive visuals for:
Process efficiency
Bottleneck detection
Compliance monitoring
Agent and financial performance

---

📊 Dashboard Structure
1️⃣ Process Overview
• Total claims and events
• Average claim duration
• Process flow visualization
• Claims trend analysis

2️⃣ Process Efficiency Analysis
• Average & median cycle time
• Cycle time distribution
• Efficiency by policy type and accident category

3️⃣ Bottleneck Analysis
• Activity-level duration analysis
• Identification of high-delay process steps
• Waiting time comparison across activities

4️⃣ Compliance Monitoring
• SLA compliance rate (30-day target)
• SLA breach trends
• Compliance breakdown by claim type

5️⃣ Resource Performance
• Claims handled per agent
• Average processing time per agent
• Total claim value handled
• Identification of top and under-performing agents

---

📈 Key Findings & Insights
🔹 Process Efficiency & SLA Compliance
• Average claim cycle time: 35.01 days
• SLA compliance rate: Only 15.84% of claims meet the 30-day SLA
• Maximum observed cycle time: 54.12 days

🔹 Bottleneck Identification
• First Notification of Loss (FNOL) is the primary bottleneck
• Average duration: 360.16 hours
• Assign Claim and Claim Decision steps each add ~120 hours of delay

🔹 Resource & Financial Insights
• Agent Michael Garcia handled the highest total claim value (>$402,000)
• Average claim amount: $5,498.60
• Middle-aged claimants represent the highest volume of claims

---

🧠 Strategic Recommendations
1. Automate FNOL Intake
Reduce the largest bottleneck through digital claim submission tools.
2. Optimize Claim Assignment
Improve adjuster allocation to reduce administrative waiting times.
3. Proactive SLA Monitoring
Prioritize claims approaching 25 days to significantly improve SLA compliance.

---

🧪 Tools & Skills Demonstrated
• Python (Pandas, Data Processing)
• Power BI
• DAX (Advanced Measures)
• Process Mining Concepts
• Operational KPI Design
• SLA & Compliance Analysis
• Business Process Optimization

---

📂 Repository Contents
/data – Processed event log data
/notebooks – Python data preparation & KPI engineering
/powerbi – Power BI dashboard file
/reports – Process analysis documentation

---

README.md – Project documentation
📂 Repository Structure  
├── claims\_process\_analysis.ipynb     # Data cleaning & KPI engineering (Python)  
├── activity\_duration.csv              # Processed dataset for BI tools  
├── Operational\_Dashboard.pdf          # Exported view of the Power BI report  
└── README.md                           # Project documentation  
---

🚀 How to Use

1. **Clone the repo:**  
   Bash  
   git clone \[https://github.com/soumimukherjee22/Car-Insurance-Claims-Operational-Performance-Process-Mining-Dashboard-Python-PowerBI.git\](https://github.com/soumimukherjee22/Car-Insurance-Claims-Operational-Performance-Process-Mining-Dashboard-Python-PowerBI.git)

2. **Run Analysis:** Open the .ipynb file in Jupyter or VS Code to see the data transformation steps.  
3. **View Dashboard:** Open the PDF to see the final visual insights and operational recommendations.

---

**💡 Recommendations**

1. **Reduce Intake Lag:** Automating the FNOL phase could save up to 10 days per claim.  
2. **Staffing Reallocation:** Additional adjusters should be assigned during peak months (January/August) where claim volumes spike.  
3. **Process Redesign:** Optimize the "Assign Claim" to "Claim Decision" handoff to eliminate the 120-hour idle time.

---

**Author:** Soumi Mukherjee

**LinkedIn:** [www.linkedin.com/in/soumimukherjeeofficial](http://www.linkedin.com/in/soumimukherjeeofficial)

**Portfolio:** https://soumi-mukherjee-data-ana-2g7izmw.gamma.site
