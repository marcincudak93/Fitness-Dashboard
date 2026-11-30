# Fitness Dashboard | Power BI

**An interactive Power BI portfolio project exploring physical activity, training consistency, body measurements and progress over time.**

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling · Data Visualization

> **Interactive dashboard:** Add the published Power BI Service link here (not provided in this conversation).  
> **Source file:** [FitnessDashboard1.pbix](report/FitnessDashboard1.pbix).

![Training consistency and breaks — dashboard page](assets/training_consistency.png)

*Preview of one report page captured from a shared report screenshot. The live report includes additional pages, controls and interactions; the final Power BI source may contain later refinements.*

## Project overview

The project transforms recorded fitness activities and body measurements into a multi-page, interactive dashboard. The objective is to examine **training volume, frequency, breaks between activities, weight and waist trends**, and to summarize findings in an accessible way.

The report was developed as an entry to a **KajoData dashboard competition** and as a data analytics portfolio project. The dashboard uses English labels and a consistent purple-and-white visual theme.

## Dashboard pages

| Page | Focus |
|---|---|
| **Weight & Measurements** | Changes in body weight, waist circumference, BMI and waist-to-height ratio (WHtR) |
| **Strength Training** | Strength exercise counts, estimated training volume and exercise trends |
| **Accessory Exercises** | Additional exercises, frequencies and workloads |
| **Cardio** | Treadmill and other activity metrics, including estimated energy expenditure |
| **Training Calendar** | Activity patterns on individual dates |
| **Consistency & Breaks** | Training gaps, long breaks, active days and week-to-week consistency |
| **Progress & Insights** | Activity comparisons, key findings, recommendations and data-quality notes |

*The page labels were checked against the latest uploaded PBIX.*

## Selected results

The last `.pbix` version available for documentation and the related preview reported:

| Metric | Value |
|---|---:|
| Recorded active training days | **132** |
| Longest break between training days | **43 days** |
| Breaks lasting at least 7 days | **16** |
| Average gap between training days | **3.50 days** |
| Weeks meeting the weekly target | **21** |
| Longest streak of qualifying weeks | **4 weeks** |

Additional observations reported in the project include a **6.80% reduction in waist circumference**, a **3.46% reduction in body weight**, and a **waist-to-height ratio change from 0.569 to 0.530**. These are descriptive results from the recorded sample, not medical conclusions. Values in the live report can depend on the report version and active filters.

## Analytical methodology

- **Active day:** one distinct calendar date with at least one recorded activity, regardless of the number of exercise entries that day.
- **Training gap:** full days without recorded activity between consecutive active dates (date difference minus one day).
- **Extended break:** a training gap of **7 or more days**, attributed to the next recorded training date.
- **Qualifying week:** a **Monday–Sunday** week with **at least three active days**. ISO weeks are used; a week may begin in December and belong to the following ISO year.
- **Longest weekly streak:** the highest number of consecutive qualifying weeks, with zero-activity weeks interrupting the streak.
- **Strength volume:** rep/weight-based calculations where recorded values support them; ambiguous load conventions are documented as limitations.
- **Estimated treadmill calories:** based on speed, duration, MET assumptions and an assumed weight of **77.5 kg**; incline is not considered, so estimates are approximate.

See [Methodology & data quality](docs/METHODOLOGY.md) for more details.

## Skills demonstrated

- Data cleaning and transformation in **Power Query**
- Data modeling across activity and measurement tables
- DAX calculations for KPIs, time-based comparisons and custom training consistency metrics
- Interactive Power BI report design, navigation, slicers and tooltips
- Analytical storytelling: findings, recommendations and explicit data-quality limitations

## Repository structure

```text
fitness-dashboard-powerbi/
├── README.md
├── assets/
│   └── training_consistency.png
├── report/
│   └── FitnessDashboard1.pbix
├── docs/
│   ├── METHODOLOGY.md
│   ├── PUBLISHING_CHECKLIST.md
│   └── REPOSITORY_DETAILS.md
├── .gitattributes
└── .gitignore
```

## Opening the Power BI report

1. To **explore the dashboard**, open the public Power BI link at the top of this README.
2. To **inspect or edit the report**, download the `.pbix` file from the `report/` directory and open it using **Power BI Desktop**.
3. Depending on your environment, some custom visuals or data refresh connections may require additional setup. The live report is the best reference for the intended appearance.

## Data quality and limitations

The analysis documents inconsistent exercise names, ambiguous load definitions, occasional unexplained weights for bodyweight exercises, and irregular measurement dates. Calorie estimates are approximate. See [METHODOLOGY.md](docs/METHODOLOGY.md).

## Data privacy, attribution and reuse

- This is a **portfolio project built from recorded fitness activity and measurement data**. Do not assume that a public `.pbix` contains only aggregated, anonymous information; **review all model tables, embedded data, query steps and metadata before uploading it to a public repository**.
- **KajoData** is credited as the competition organizer. Its logo/trademarks and any third-party visual components remain the property of their respective owners.
- No separate open-source license is asserted for this repository or its data. Reuse requires permission unless otherwise allowed by law.

---

**Feedback and suggestions are welcome.**
