# 🛡️ Education & IT Scam Analysis Dashboard

![Dashboard Preview](dashboard.png)

## 📄 Project Overview
This project focuses on analyzing the rising trend of scams within the **Education and IT sectors**. With the growth of digital learning and remote jobs, deceptive practices targeting students and job seekers have increased significantly.

Using **Microsoft Power BI**, this dashboard transforms unstructured data into actionable insights, helping to visualize the scale of financial loss, identifying high-risk platforms, and highlighting the most vulnerable demographics.

## 🎯 Problem Statement
In recent years, scams involving fake internships, online courses, and job frauds have surged, primarily exploiting fear and the fear of missing out (FOMO) among fresh graduates. The objective of this analysis was to:
* Identify the **most dangerous platforms** used by scammers.
* Quantify the **financial impact** on victims.
* Analyze **yearly trends** to see if scam activities are increasing.
* Compare scam frequency between the **IT and Education sectors**.

## 🛠️ Tools & Technologies
* **Data Cleaning & Processing:** Microsoft Excel (Standardization, Duplicate Removal).
* **Visualization & Analysis:** Microsoft Power BI.
* **Logic & Calculations:** DAX (Data Analysis Expressions) for custom measures.
* **Data Source:** Publicly available reports from National Cyber Crime Portal, RBI Alerts, and news outlets.

## 📊 Dashboard Features & Visuals
The dashboard includes the following key analytical views:

### 1. Key Performance Indicators (KPIs)
* **Total Scams Analyzed:** 25 verified cases.
* **Total Amount Lost:** ₹2,225.0K (approx. 22 Lakhs).
* **Most Targeted Group:** Students.
* **Riskiest Platform:** Websites.

### 2. Analytical Charts
* **Platform-wise Scam Distribution (Donut Chart):** Visualizes which channels (Website, Telegram, WhatsApp) are used most frequently. Websites account for **36%** of scams, followed by Telegram.
* **Scam Count by Sector (Bar Chart):** Compares the volume of scams in IT vs. Education.
* **Yearly Scam Trend (Line Chart):** Tracks the trajectory of scams from 2022 to 2024, showing a clear upward trend peaking in 2024.
* **Top Scams by Loss (Table):** A detailed breakdown of specific scam types (e.g., Fake College Admission, Online MBA Scam) and the associated financial loss.

## 💡 Key Insights
* **Primary Targets:** Students and fresh graduates are the most affected group due to high competition and anxiety regarding placements.
* **High-Value Scams:** "Fake College Admission" and "Online MBA Scams" result in the highest financial losses, reaching up to ₹300K per case.
* **Platform Risk:** While social media (Telegram/WhatsApp) is common for communication, **Websites** remain the primary platform for executing the fraud.
* **Growth:** Scam activity has shown a steady increase from 2022 through 2024.

## 🔄 Data Pipeline & Methodology
1.  **Data Collection:** Manual gathering of ~25-30 scam cases from verified news articles and government advisories.
2.  **Data Cleaning:** Used Excel to remove duplicates, standardize scam categories, and convert monetary values into a numeric format for analysis.
3.  **Power BI Implementation:**
    * Imported clean data from Excel.
    * Created DAX measures to calculate "Total Amount Lost" and "Scam Count."
    * Designed an interactive UI with Slicers for **Platform** and **Year** filtering.

## 🚀 How to Run This Project
1.  Clone this repository.
2.  Open the `.pbix` file in **Microsoft Power BI Desktop**.
3.  Use the filters on the top right to analyze data by specific years (2022-2024) or platforms.

## 👤 Author
**Krish Jain**