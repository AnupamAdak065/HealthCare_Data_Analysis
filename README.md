# Healthcare Data Analysis & Patient Outcomes

## 1. Table of Contents

1. [Introduction](https://www.google.com/search?q=%232-introduction)
2. [Dataset Information](https://www.google.com/search?q=%233-dataset-information)
3. [Tools Used](https://www.google.com/search?q=%234-tools-used)
4. [Key Calculations & KPIs](https://www.google.com/search?q=%235-key-calculations--kpis)
5. [Detailed Observation](https://www.google.com/search?q=%236-detailed-observation)
6. [Recommendation & Drive Growth](https://www.google.com/search?q=%237-recommendation--drive-growth)
7. [Dashboard Previews](https://www.google.com/search?q=%238-dashboard-previews)
8. [Conclusion](https://www.google.com/search?q=%239-conclusion)
9. [Author & Contact](https://www.google.com/search?q=%2310-author--contact)

---

## 2. Introduction

In the highly complex and resource-intensive healthcare sector, optimizing patient throughput and tracking financial metrics are critical for operational success. This project delivers an end-to-end data analysis of hospital admissions, patient demographics, and billing records to uncover actionable insights. The focus of this analysis is to evaluate hospital performance, identify major revenue drivers, and understand medical condition outcomes to enhance clinical and financial decision-making.

---

## 3. Dataset Information

* **Volume:** 55,500 total admission records spanning a five-year period (2019–2024).
* **Patient Base:** 40,235 unique patients treated across 39,876 facilities by 40,341 unique doctors.
* **Data Quality & Transformation:** Raw data underwent rigorous ETL processing to ensure integrity. A total of 5,500 duplicate admission records were identified and dropped, and negative length-of-stay anomalies were successfully validated and cleared. Dimension tables (Patients, Doctors, Hospitals) were normalized and mapped back to the main transactional fact table to enable dynamic, relational dashboarding.

---

## 4. Tools Used

* **Python (Pandas, NumPy):** Used for advanced data wrangling, handling missing values, calculating derived columns (e.g., Length of Stay, Billing Categories), and deduplication.
* **Matplotlib & Seaborn:** Deployed for programmatic exploratory data analysis (EDA) to visualize distributions and correlations.
* **Power BI:** Utilized to build a fully interactive, multi-page relational dashboard with DAX calculations and time-intelligence toggles.
* **Microsoft Azure / Snowflake:** Cloud environment architecture for hosting, querying, and staging the underlying data models.

---

## 5. Key Calculations & KPIs

* **Total Revenue (Billing):** $1.41 Billion
* **Total Admissions:** 55,500
* **Total Unique Patients:** 40,235
* **Average Length of Stay:** 15.5 Days
* **Average Billing per Abnormal Case:** $25,538
* **Inconclusive Test Rate:** 33.1%

---

## 6. Detailed Observation

* **Condition Drivers:** Diabetes leads in both volume and revenue ($239M), while Cancer ranks lowest in total billing ($232M).
* **Admission Modalities:** Resource demand is highly stable, with an even ~33% split across Elective, Urgent, and Emergency admissions.
* **Diagnostic Efficiency:** A significant 33.1% (18,356 cases) of test results are "Inconclusive," highlighting a major area for process improvement.
* **Insurance Market Share:** The payer mix is highly competitive, led slightly by Cigna (20.3%) and Medicare (20.2%).
* **Time-Based Trends:** Annual admissions held steady at ~11K from 2020-2023, with a 2024 drop (3.9K) reflecting incomplete YTD data.

---

## 7. Recommendation & Drive Growth

* **Diagnostic Optimization:** Investigate the 33.1% "Inconclusive" test rate to reduce redundant testing costs and improve patient turnaround.
* **Targeted Resource Allocation:** Allocate specialized staffing and ward space to Diabetes and Arthritis, our highest-volume and top revenue drivers.
* **Predictive Staffing Models:** Leverage the stable ~33% admission type split to automate and optimize physician and nursing schedules.
* **Insurance Negotiations:** Use the evenly distributed top-tier insurance market share (e.g., Cigna at 20.3%) to negotiate better aggregate payout rates.

---

## 8. Dashboard Previews

The Power BI report is divided into highly focused, interactive pages:

1. **Overview - Patient Admission Summary:** High-level KPIs, monthly admission trends, and admission type/insurance provider distributions.
2. **Medical Condition & Outcome Analysis:** Granular breakdowns of admissions by condition, test result ratios, and Length of Stay vs. Average Billing correlation.
3. **Billing & Insurance:** Financial distribution tracking total billing by medical condition, insurance provider market share, and the top 10 highest-billing hospitals.
4. **Doctor & Hospital Performance:** Ranks the top-performing doctors and hospitals by total admissions and billing efficiency, alongside average length of stay metrics per facility.
5. **Time-Based Analysis:** Interactive trend lines showing admission volume and billing revenue, with toggle controls to drill down into Yearly, Monthly, and Daily granularities.
6. **Patient Details:** A comprehensive drill-through table providing raw, row-level patient data (Age, Gender, Condition, Admission Type, Doctor) for targeted operational audits.

---

## 9. Conclusion

This project successfully transitions raw healthcare transactional data into a strategic business asset. By tracking $1.41 Billion in billing and optimizing the performance metrics of over 40,000 providers, hospital administrators can identify specific bottlenecks—such as high inconclusive test rates—and shift from reactive patient management to proactive, data-driven healthcare administration.

---

## 10. Author & Contact

**Anupam Adak**

*Data Analyst*

* 📧 **Email:** anupamadak065@gmail.com
* 💼 **LinkedIn:** [Anupam Adak]
