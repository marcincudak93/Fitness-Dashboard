# Fitness Dashboard | Power BI

**An interactive, seven-page Power BI report exploring training performance, physical activity, body measurements and consistency over time.**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Measures-6A39B1) ![Power Query](https://img.shields.io/badge/Power%20Query-ETL-4E2A94) ![Portfolio](https://img.shields.io/badge/Project-Data%20Analytics-6642A5)

> **[Explore the interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiMTZmZGE2MjEtMDQ3OS00ZGFkLTgxMzUtNmZlMmRlNGYyMmQ5IiwidCI6Ijc1YzJlNGQ0LWQwNGMtNGNlOS1hMGVhLWM5NzViZGM0MTdlYiIsImMiOjF9&pageName=cfb28092cd03bbc38411)** — view all seven report pages online.  

> This project was developed for a **KajoData dashboard competition** and is part of my data analytics portfolio.

## Dashboard preview

![Training Consistency & Breaks — Power BI dashboard](assets/training_consistency.png)

*Training Consistency & Breaks — one of seven interactive report pages. The complete Power BI dashboard also contains other analyses and visualizations.*

## Overview

The dashboard brings together recorded strength and accessory exercises, treadmill and other cardio activity, training dates, and body measurements. It is designed not only to visualize changes, but also to identify patterns, examine training consistency, and communicate evidence-based findings and limitations.

## Dashboard pages

| Page | What it shows |
|---|---|
| **Weight & Measurements** | Trends in body weight, waist circumference, BMI and waist-to-height ratio (WHtR). |
| **Strength Training** | Recorded strength exercises, training volume and performance patterns. |
| **Accessory Exercises** | Frequency and workload of additional exercises. |
| **Cardio** | Treadmill data, other activity sessions and approximate calorie expenditure. |
| **Training Calendar** | Day-by-day training activity and frequency. |
| **Consistency & Breaks** | Active training days, extended breaks, qualifying weeks and streaks. |
| **Progress & Insights** | Activity distribution, exercise timelines, key findings, recommendations and data-quality considerations. |

## Selected results

| Metric | Reported result |
|---|---:|
| Active training days | **132** |
| Average gap between active days | **3.50 days** |
| Longest training break | **43 days** |
| Breaks lasting at least 7 days | **16** |
| Weeks meeting the 3-day target | **21** |
| Longest streak of qualifying weeks | **4 weeks** |

Other descriptive findings in the report: **waist circumference −6.80%**, **body weight −3.46%**, and **waist-to-height ratio 0.569 → 0.530**. These results describe the dataset and should not be interpreted as medical or causal conclusions. Report values may vary with filters.

## Methodology

- **Active training day:** a distinct date on which at least one activity was recorded, irrespective of the number of individual exercises.
- **Training gap:** calendar days without recorded activity between two successive active dates; the gap is allocated to the next recorded training day.
- **Extended break:** at least 7 full inactive days.
- **Qualifying week:** Monday–Sunday (ISO calendar), with at least 3 active training days.
- **Longest weekly streak:** consecutive qualifying weeks. Inactive or below-target weeks interrupt a streak.
- **Training volume:** a repetition-and-load-based measure for exercises where these fields are available and comparable.
- **Treadmill calories:** an approximation based on duration, speed and MET values, using an assumed body weight of 77.5 kg and without treadmill incline.

More details: [Methodology and data quality](docs/METHODOLOGY.md).

## Tools & techniques

- **Power BI Desktop:** interactive report development, KPI cards, tooltips, navigation and visual design
- **Power Query:** combining, cleaning and transforming datasets
- **DAX:** calculated measures, time analysis, activity counts, gap calculations and weekly consistency indicators
- **Data modeling:** multiple activity and measurement tables, calendar-based analysis
- **Data storytelling:** findings, recommendations and explicit analytical assumptions

## Project files

```text
Fitness-Dashboard/
├── README.md
├── report/
│   └── FitnessDashboard1.pbix   # Power BI Desktop source file
├── assets/
│   └── training_consistency.png # Selected report screenshot
└── docs/
    └── METHODOLOGY.md
```

Download the `.pbix` file and open it in **Power BI Desktop** to inspect or adapt the report. The public Power BI version, when linked, is the best way to explore the interactive experience.

## Data quality & limitations

The analysis includes irregular measurement dates, differences in exercise naming, assumptions about load conventions, and estimated (not measured) calorie expenditure. Different activity tables can represent individual exercise entries versus entire sessions, so aggregated counts must be interpreted carefully. Details are documented in [METHODOLOGY.md](docs/METHODOLOGY.md).

## Privacy & attribution

The `.pbix` file may embed row-level fitness and measurement data, query paths and report metadata. Review these carefully before sharing the source file publicly. **Do not upload credentials or private records.**

Created for the KajoData challenge. KajoData name/logo and third-party visual assets belong to their respective owners. No open-source license is granted to the underlying data or assets.

---

**Feedback and suggestions are welcome!**
