# 📊 Student Performance Analysis Dashboard

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=Power%20BI&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Type-Analytics%20Dashboard-blue?style=for-the-badge)

**An interactive Power BI dashboard for analyzing student academic performance across multiple subjects, demographics, and educational backgrounds.**

🔗 **[View Live Dashboard](https://app.powerbi.com/groups/me/reports/431b4061-e62c-48ff-af0f-b822eb427253?ctid=3f8d2548-2579-4c56-b364-9a109ccff3aa&pbi_source=linkShare)**

</div>

---

## 📸 Dashboard Preview

<div align="center">

### 🖥️ Main Dashboard — All Subject Dashboard

![Dashboard Overview](https://i.imgur.com/placeholder_overview.png)
> *Student Performance Analysis Dashboard — Full View*

---

### 📈 KPI Cards & Score Metrics

![KPI Cards](https://i.imgur.com/placeholder_kpi.png)
> *Key Performance Indicators: Total Students, Avg Math Score, Avg Writing Score, Avg Reading Score, Avg Score %*

---

### 🏆 Top 5 Students by Performance

![Top Students Chart](https://i.imgur.com/placeholder_top5.png)
> *Clustered Column Chart comparing Math, Writing & Reading scores of top-performing students*

---

### 📊 Score Distribution by Demographics

![Demographics Charts](https://i.imgur.com/placeholder_demographics.png)
> *Donut, Pie, Bar & Ribbon charts breaking down scores by Gender, Ethnicity, Parental Education & Test Preparation*

</div>

---

## 🧾 Project Overview

The **Student Performance Analysis Dashboard** is a single-page, interactive Power BI report built to help educators, administrators, and analysts understand how various demographic and socioeconomic factors influence student academic outcomes. It provides a 360° view of performance across **Math**, **Reading**, and **Writing** subjects.

---

## 🎯 Objectives

- Track and monitor key academic metrics across a student population
- Understand how **gender**, **ethnicity**, **parental education**, and **test preparation** affect performance
- Identify **top-performing students** across all three subjects
- Enable dynamic filtering to explore specific student segments
- Support data-driven decision-making for educational institutions

---

## 📂 Data Source

| Property | Details |
|---|---|
| **File Name** | `Student_Performance_Analysis_Dashboard.pbix` |
| **Data Table** | `Marks` |
| **Tool** | Microsoft Power BI Desktop 2026.04 |
| **Created From** | Power BI Cloud |

### 🗂️ Dataset Columns (Table: `Marks`)

| Column | Description |
|---|---|
| `Student ID` | Unique identifier for each student |
| `Math Score` | Student's score in Mathematics |
| `Reading Score` | Student's score in Reading |
| `Writing Score` | Student's score in Writing |
| `Score Percentage` | Computed overall percentage across subjects |
| `Gender` | Student's gender (Male / Female) |
| `Ethnicity` | Student's ethnic group (Group A–E) |
| `Parental Education` | Parents' highest level of education |
| `Test Preparation` | Whether the student completed a test prep course |

---

## 📊 Dashboard Components

### 📋 Report Page: **All Subject Dashboard**

#### 🔢 KPI Cards (5 Cards)
| Card | Metric |
|---|---|
| 🎓 Student Count | Total number of students (Min of Student ID) |
| ➕ Avg Math Score | Average Mathematics score across all students |
| ✏️ Avg Writing Score | Average Writing score across all students |
| 📖 Avg Reading Score | Average Reading score across all students |
| 📊 Avg Score Percentage | Average overall performance percentage |

#### 🎛️ Slicers / Filters (4 Interactive Filters)
| Slicer | Filter Field | Mode |
|---|---|---|
| Ethnicity Filter | `Ethnicity` | Dropdown |
| Gender Filter | `Gender` | Dropdown |
| Parental Education Filter | `Parental Education` | Dropdown |
| Test Preparation Filter | `Test Preparation` | Dropdown |

#### 📈 Charts & Visualizations
| # | Visual Type | X-Axis / Category | Y-Axis / Value | Insight |
|---|---|---|---|---|
| 1 | 📊 Column Chart | Ethnicity | Avg Score Percentage | Score comparison across ethnic groups |
| 2 | 📉 Clustered Bar Chart | Parental Education | Avg Score Percentage | Impact of parental education on scores |
| 3 | 🍩 Donut Chart | Gender | Avg Score Percentage | Performance split by gender |
| 4 | 🥧 Pie Chart | Test Preparation | Avg Score Percentage | Effect of test prep course on outcomes |
| 5 | 🎀 Ribbon Chart | Ethnicity + Parental Education | Avg Score Percentage | Cross-demographic performance ranking |
| 6 | 📊 Clustered Column Chart | Student ID (Top 5) | Math / Writing / Reading Score | Top 5 students across all subjects |
| 7 | 🔵 Gauge | — | Avg Score Percentage | Overall performance gauge indicator |

---

## ✨ Key Features

- 🎨 **Custom Styling** — Blue corporate theme (`#12239e`), Courier New font, 28pt bold title
- 🃏 **Drop Shadow & Rounded Borders** — All visuals styled with radius `12px` and shadow effects
- 🔄 **Cross-Filtering** — All visuals interact with each other on selection
- 📱 **Responsive Layout** — Optimised for widescreen reports view
- 🎛️ **4 Dynamic Slicers** — Filter the entire dashboard simultaneously by ethnicity, gender, parental education, and test prep
- 🏆 **Top 5 Students** — Dedicated clustered chart highlighting the best-performing students by Student ID across all three subjects

---

## 🔍 Key Insights This Dashboard Answers

1. **Which ethnic group performs best on average?**
2. **Does parental education level significantly impact a child's academic performance?**
3. **Do male or female students score higher across subjects?**
4. **How much does completing a test preparation course improve performance?**
5. **Who are the top 5 students and how do their individual subject scores compare?**
6. **What is the overall average score percentage of the student population?**

---

## 🚀 How to Use

### Option A — View Online (Recommended)
Click the live dashboard link:
> 🔗 **[Open in Power BI Service](https://app.powerbi.com/groups/me/reports/431b4061-e62c-48ff-af0f-b822eb427253?ctid=3f8d2548-2579-4c56-b364-9a109ccff3aa&pbi_source=linkShare)**

> ⚠️ *Requires a Microsoft/Power BI account with access to the workspace.*

### Option B — Open Locally
1. Download `Student_Performance_Analysis_Dashboard.pbix`
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/)** (free)
3. Open the `.pbix` file in Power BI Desktop
4. Use the slicers on the right to filter the report
5. Click any chart element to cross-filter all other visuals

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI** | Dashboard development & publishing |
| **Power BI Desktop 2026.04** | Report authoring |
| **DAX** | Measures and calculated columns |
| **Power Query (M)** | Data transformation |

---

## 📁 Repository Structure

```
📦 Student-Performance-Dashboard
 ┣ 📊 Student_Performance_Analysis_Dashboard.pbix   ← Main Power BI file
 ┣ 📄 README.md                                      ← Project documentation
 ┗ 📂 screenshots/                                   ← Dashboard screenshots
    ┣ 🖼️ dashboard_overview.png
    ┣ 🖼️ kpi_cards.png
    ┣ 🖼️ top5_students.png
    ┗ 🖼️ demographics_charts.png
```

---

## 📌 Notes

- The dashboard contains a **single report page** titled *"All Subject Dashboard"*
- All 17 visuals are cross-interactive — clicking any data point filters the entire dashboard
- The **Score Percentage** field is a computed column derived from Math, Writing, and Reading scores
- Slicers use **Dropdown mode** for a clean, compact UI

---

## 👤 Author

> Built with ❤️ using Microsoft Power BI  
> Published to Power BI Service — December 2026

---

## 📜 License

This project is for educational and analytical purposes.  
Data used is anonymized student performance data.

---

<div align="center">

⭐ *If you found this dashboard helpful, please give it a star!* ⭐

[![Power BI Report](https://img.shields.io/badge/🔗%20View%20Report-Power%20BI-F2C811?style=for-the-badge&logo=Power%20BI&logoColor=black)](https://app.powerbi.com/groups/me/reports/431b4061-e62c-48ff-af0f-b822eb427253?ctid=3f8d2548-2579-4c56-b364-9a109ccff3aa&pbi_source=linkShare)

</div>
