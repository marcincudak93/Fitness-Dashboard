# 🏋️ Fitness Dashboard | Power BI

**An interactive, seven-page fitness analytics project combining training records, cardio activity, body measurements, and habit consistency.**

![Power BI](https://img.shields.io/badge/Power_BI-Interactive_Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Data_Modeling-6D39AF) ![Power Query](https://img.shields.io/badge/Power_Query-Data_Preparation-6642A5) ![Portfolio](https://img.shields.io/badge/Portfolio-Analytics_Project-512799)

### 🔗 [**Explore the full interactive Power BI dashboard**](https://app.powerbi.com/view?r=eyJrIjoiMTZmZGE2MjEtMDQ3OS00ZGFkLTgxMzUtNmZlMmRlNGYyMmQ5IiwidCI6Ijc1YzJlNGQ0LWQwNGMtNGNlOS1hMGVhLWM5NzViZGM0MTdlYiIsImMiOjF9&pageName=cfb28092cd03bbc38411)

*Screenshots below are previews only. The live report includes all seven pages, interactive filters, slicers, drill-downs, and tooltips.*

Created for the **KajoData Power BI dashboard competition** and developed as a portfolio project demonstrating end-to-end data analysis: data preparation, modeling, measures, visualization, and interpretation.

---

## 📌 Project overview

The goal was to transform recorded fitness data into an accessible report showing **how training activity, consistency, and body measurements change over time**. The analysis combines strength training, accessory exercises, treadmill and other cardio sessions, activity dates, and irregular body measurements.

The dashboard uses a consistent purple-and-white design, dedicated navigation, and an insights page connecting the figures to findings, recommendations, and data-quality considerations.

## 🛠️ Tech stack & methodology

- **Power BI Desktop** — dashboard layout, KPI cards, visuals, navigation, filters, and custom tooltip pages.
- **Power Query** — cleaning and standardizing source data.
- **DAX** — aggregations, body-measurement changes, training gaps, weekly consistency, streaks, and other analytical KPIs.
- **Data modeling** — connecting exercise, cardio, calendar, and measurement data.
- **Data storytelling** — documenting findings and recommendations alongside the visuals.

## 📊 Key insights

| KPI | Result |
|:--|--:|
| Recorded active training days | **132** |
| Average gap between active days | **3.50 days** |
| Longest break between training days | **43 days** |
| Breaks of at least 7 days | **16** |
| Weeks meeting the 3-day training target | **21** |
| Longest streak of qualifying weeks | **4 weeks** |
| Body-weight change | **−3.46%** |
| Waist-circumference change | **−6.80%** |
| Waist-to-height ratio | **0.569 → 0.530** |

**Interpretation:** The recorded period shows a proportionally larger reduction in waist circumference than in body weight, and the consistency analysis identifies both sustained activity and extended interruptions. These are *descriptive observations*, not evidence of causation or proof of changes in body composition.

---

## 📸 Dashboard gallery — all 7 pages

### 1. Weight & Measurements

Body weight, waist-circumference trends, BMI, and waist-to-height ratio (WHtR), with KPIs summarizing changes over the recorded period.

![Weight & Measurements dashboard page](assets/01-weight-measurements.jpg)

### 2. Strength Training

Exercise selection, total exercise records and unique types, maximum load, repetitions, and training-volume development over time.

![Strength Training dashboard page](assets/02-strength-training.jpg)

### 3. Accessory Exercises

Additional exercises, estimated training volume, total repetitions, and recorded weights; calculation assumptions distinguish between single-dumbbell, two-arm, and bodyweight movements.

![Accessory Exercises dashboard page](assets/03-accessory-exercises.jpg)

### 4. Cardio

Treadmill sessions, distance, steps, duration and *estimated* calories, plus a monthly breakdown of other activity sessions.

![Cardio dashboard page](assets/04-cardio.jpg)

### 5. Training Calendar

A detailed calendar view of recorded physical activities, allowing individual training days and exercise selections to be explored.

![Training Calendar dashboard page](assets/05-training-calendar.jpg)

### 6. Consistency & Breaks

Training-gap lengths, active-day counts, weeks meeting the three-day target, longest weekly streaks and weekly training frequency.

![Consistency & Breaks dashboard page](assets/06-consistency-breaks.jpg)

### 7. Progress & Insights

Cross-category activity distribution, exercise timelines, daily activity patterns, key findings, recommendations, and data-quality issues.

![Progress & Insights dashboard page](assets/07-progress-insights.jpg)

---

## 🧮 Selected calculation assumptions

- **Active day:** a unique calendar date with recorded activity, even when multiple exercises were completed that day.
- **Training week:** Monday through Sunday, with ISO week-year rules.
- **Qualifying week:** at least three active days (an analytical target chosen for this report).
- **Longest weekly streak:** consecutive qualifying weeks; weeks below target interrupt the streak.
- **Training gap:** full calendar days between successive recorded active dates, excluding the two active dates. The gap is displayed on the following active date.
- **Extended training break:** a training gap of **7 days or longer**.
- **Training volume:** estimated from recorded weights and repetitions, with exercise-specific assumptions.
- **Treadmill calorie estimate:** based on duration, speed, MET values and an assumed **77.5 kg** body weight; incline is not considered.

Read more in [Methodology & data quality](docs/METHODOLOGY.md).

## 💡 Recommendations

- Aim for **at least three active days each week** and reduce extended breaks.
- Record body weight and waist measurements at regular intervals and under consistent conditions.
- Consider supplementary cardio sessions alongside strength training.
- Continue monitoring body measurements and WHtR over time.

## ⚠️ Data-quality limitations

Some exercise names required standardization; load conventions differ across movements; body measurements were not taken at equal intervals; activity counts represent different event types (individual exercise entries vs. sessions); and calories are estimates. For these reasons, comparisons and health-related interpretation should remain cautious.

## 📂 Repository structure

```text
Fitness-Dashboard/
├── README.md
├── report/
│   └── FitnessDashboard1.pbix
├── assets/
│   ├── 01-weight-measurements.jpg
│   ├── 02-strength-training.jpg
│   ├── 03-accessory-exercises.jpg
│   ├── 04-cardio.jpg
│   ├── 05-training-calendar.jpg
│   ├── 06-consistency-breaks.jpg
│   ├── 07-progress-insights.jpg
│   └── training_consistency.png
└── docs/
    ├── METHODOLOGY.md
    └── REPOSITORY_SETUP.md
```

**Try the dashboard:** [Open the live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiMTZmZGE2MjEtMDQ3OS00ZGFkLTgxMzUtNmZlMmRlNGYyMmQ5IiwidCI6Ijc1YzJlNGQ0LWQwNGMtNGNlOS1hMGVhLWM5NzViZGM0MTdlYiIsImMiOjF9&pageName=cfb28092cd03bbc38411). To inspect or edit the project, download [FitnessDashboard1.pbix](report/FitnessDashboard1.pbix) and open it in Power BI Desktop.

> **Note on source data:** A PBIX can contain underlying row-level fitness and measurement information. Be mindful of privacy before redistributing it. KajoData branding and third-party visual assets belong to their respective owners.

---

**Feedback and suggestions are welcome.**
