# 📉 Vodafone - Customer Churn Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green?style=for-the-badge)
![HTML5 & CSS3](https://img.shields.io/badge/HTML5%20%26%20CSS3-custom%20visuals-orange?style=for-the-badge)

## 📌 Executive Summary
A four-page interactive Power BI dashboard on customer churn for a telecom/ISP business. It shows how much of the customer base is churning, which services, contracts and payment methods churn concentrates in, and which customer segments are worth acting on first. The report is styled in the Vodafone red brand identity, with animated HTML/CSS visuals and navigation buttons between the four pages. Pages: Overview, Churn drivers, Deep dive, Insights.

**Live report:** https://app.powerbi.com/view?r=eyJrIjoiMjlmOGQ4ZWUtYWI2YS00NjM2LTkyZGMtM2FmNGJlZjFhZjZkIiwidCI6IjI1Y2UwMjYxLWJiZDYtNDljZC1hMWUyLTU0MjYwODg2ZDE1OSJ9

**[Download the dashboard (voda.pbix)](https://github.com/mostafakaram893/vodafone-customer-churn-dashboard/blob/main/voda.pbix)**

## 🗃️ Data Source
- **Practice data.** This is a practice project built on a public sample customer-churn dataset (7,043 telecom customers). It is not Vodafone data, and no figure in this report describes Vodafone's real customers or business. The Vodafone name and brand colours are used as a design theme only.
- The dataset carries the facts for each customer: services subscribed (internet type, online security, tech support, streaming), contract type, tenure, monthly and yearly charges, payment method, admin and tech support tickets, and whether the customer churned.

## 🎯 Key Business Questions
1. What share of customers is churning, and how does it move with tenure and contract length?
2. Which internet service, payment method and add-on combination carries the highest churn?
3. Which segments bring the most revenue at risk, not just the most churners?
4. What should retention look at first?

## 🛠️ Technical Highlights
- **Power Query** for cleaning and shaping the raw customer file: type handling, renaming, derived flags.
- **DAX measures** for every KPI and ratio (churn %, charges, subscription share), calculated from totals rather than averaged from row-level columns.
- **Data modelling** with a separate customer fact table and dimensions for services and contracts instead of one flat table.
- **HTML/CSS visuals** built as measures and rendered in Power BI's HTML Content visual, so the page layout, KPI cards, charts and navigation are code rather than a background image.

## 📁 Repository Structure
```text
vodafone-customer-churn-dashboard/
├── voda.pbix
└── README.md
```

## 📁 How to View
1. Download [`voda.pbix`](https://github.com/mostafakaram893/vodafone-customer-churn-dashboard/blob/main/voda.pbix).
2. Open it in Power BI Desktop (the HTML Content custom visual is embedded).

