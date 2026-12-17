# AI & GenAI Business Value Intelligence — Power BI Dashboard

![Overview Dashboard](screenshots/01_Overview.png)

## Overview

The **AI & GenAI Business Value Intelligence** dashboard is a multi-page **Power BI** executive analytics report covering **2023–2025**. It tracks enterprise AI performance across **business impact, investment, ROI, workforce adoption, cost structure, and governance risk**, enabling leaders to compare AI tools, departments, adoption channels, and AI categories from a single interactive view.

## Dashboard Pages & Key Insights

### 1. Overview
![Overview Page](screenshots/01_Overview.png)
* **Key KPIs:** Current Year Impact (`122.58bn`, `+19.8% YoY`), Investment (`39.18bn`, `+11.2% YoY`), ROI (`3.13`, `+7.7% YoY`), Hours Saved (`83.79M`, `+16.6% YoY`), Adoption (`0.73`, `+6.4 pp YoY`).
* **Visuals:** Business impact vs. AI investment & ROI trend (2023–2025), cost savings vs. revenue impact by AI category, total business impact by department (`IT`, `R&D`, `Marketing`, `Sales`, `Customer Service`, `Operations`, `Supply Chain`, `HR`), and an AI tool strategic matrix (investment vs. business impact).

### 2. Adoption
![Adoption Page](screenshots/04_Adoption.png)
* **Key KPIs:** AI Users (`16M`, `+6.0% YoY`), AI Tasks (`220M`, `+16.4% YoY`), Productivity (`0.21`, `+1.2 pp YoY`), Accuracy (`0.91`, `+0.1 pp YoY`), Satisfaction (`4.06`, `+2.0% YoY`).
* **Visuals:** Monthly AI-generated tasks trend by AI category, user share by adoption channel (`Self-Service`, `Enterprise Rollout`, `Manager Assigned`, `Pilot Program`), adoption funnel by job level (`C-Suite` to `Intern`), and use-case breakdown (`Workflow Automation`, `Knowledge Search`, `Data Analysis`, `Content Generation`, `Code Assistance`, and more).

### 3. Cost & ROI
![Cost and ROI Page](screenshots/03_Cost&ROI.png)
* **Key KPIs:** Net Value (`83.40bn`, `+24.3% YoY`), License Cost (`22.53bn`, `+11.1% YoY`), Infra Cost (`12.57bn`, `+11.6% YoY`), API Cost (`1.25bn`, `+23.8% YoY`), Cost Per Unit (`2.49K`, `+4.9% YoY`).
* **Visuals:** Quarterly AI cost mix composition (License vs. Infrastructure vs. Training vs. API), AI tool ROI leaderboard & rank shifts (2023–2025), net AI value contribution waterfall by department, and a detailed AI tool financial scorecard.

### 4. Governance
![Governance Page](screenshots/04_Governance.png)
* **Key KPIs:** Incidents (`18K`, `-14.1% YoY`), Governance Score (`87.38`, `+0.5 pts YoY`), Incident Rate (`115.08`, `-18.9% YoY`), High Criticality (`0.14`, `-0.2 pp YoY`), Accuracy (`0.91`, `+0.1 pp YoY`).
* **Visuals:** Quarterly AI incidents vs. governance score trend, risk tier mix (`Critical`, `High`, `Low`, `Medium`) across AI categories, incidents by department, and AI tool governance vs. incident exposure scatter plot.

## Interactive Filters & Tools Covered

* **Global Slicers:** `Year`, `Adoption Channel`, `Department`, and `AI Category`.
* **AI Tools Analyzed:** AWS AI, Azure AI, ChatGPT Enterprise, Claude Enterprise, GitHub Copilot, Google Gemini, Microsoft Copilot, Power BI Copilot, Salesforce Einstein, and ServiceNow AI.
* **AI Categories Analyzed:** Automation, Computer Vision, Conversational AI, Generative AI, NLP, Predictive AI, and Recommendation Systems.

## Repository Structure

```text
powerbi-analytics-dashboard/
├── README.md
├── screenshots/
│   ├── 01_Overview.png
│   ├── 03_Cost&ROI.png
│   ├── 04_Adoption.png
│   └── 04_Governance.png
└── <your-report-file>.pbix   # or .pbip Power BI project folder
```

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/samarth80-tech/powerbi-analytics-dashboard.git
   ```
2. Navigate to the project folder and open the `.pbix` or `.pbip` file in **Power BI Desktop**.
3. If prompted for data source connections, update the path in **Transform data** (`Power Query`) and click **Refresh**.

## Quick Git Setup

If you are pushing this project for the first time:

```bash
git init
git add .
git commit -m "Add AI & GenAI Business Value Intelligence Power BI dashboard"
git branch -M main
git remote add origin https://github.com/samarth80-tech/powerbi-analytics-dashboard.git
git push -u origin main
```

## Author

* **GitHub:** [@samarth80-tech](https://github.com/samarth80-tech)