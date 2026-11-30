# Methodology and data-quality notes

This document describes the definitions used in the Fitness Dashboard, based on the uploaded Power BI report and its stated assumptions. It is not a full independent audit of all DAX measures.

## Activity data

The dashboard combines strength exercises, accessory exercises, treadmill sessions and other activity records. The training calendar contains **dates on which at least one activity was recorded**.

A single day can contain more than one exercise or session; for **active-day metrics**, the date is counted only once. Exercise-entry counts, training-day counts and session counts are different units and should not be compared as though they were interchangeable.

## Weekly consistency

- Weeks start **Monday** and end **Sunday**.
- For labels by year, **ISO weeks** are appropriate: the week of **29 December 2025–4 January 2026** is ISO week 1 of 2026.
- A week qualifies when it contains **three or more distinct active dates**.
- The longest consistent streak counts consecutive qualifying weeks; weeks without activity must be included when evaluating whether the streak breaks.
- The comparison is based on a **self-selected analytical threshold** of three active days per week, not a universal assessment of training quality.

## Training gaps

For two consecutive recorded training dates, the number of *full days without activity between them* is:

```text
Gap (days) = Later active date - Earlier active date - 1
```

Examples: activity on Monday and Wednesday produces a **1-day gap** (Tuesday). A break is reported on the **next recorded training day**. Extended gaps are at least seven days long.

The report's key snapshot metrics were **43 days** for the longest gap and **16** for the count of gaps lasting seven days or longer. Differences can arise if calculations use different date/filter contexts; any current version should be checked against its plots.

## Body measurements

- **BMI:** body mass in kilograms divided by squared height in metres.
- **WHtR:** waist circumference divided by height, in the same measurement units.
- Percentage changes are descriptive and sensitive to which first/last measurements are selected.
- Changes in weight and waist circumference **do not establish changes in body composition by themselves**.

## Cardio estimates

Calorie values are estimated using treadmill speed, session duration, MET assumptions, and an assumed body weight of **77.5 kg**. **Treadmill incline is not included**. They are estimates, not directly measured energy expenditure.

## Recorded quality issues

The uploaded report itself identifies:

1. **Exercise Naming:** spelling errors and inconsistent naming standardized in Power Query.
2. **Weight Recording:** ambiguity between weight per hand and total weight, requiring explicit assumptions.
3. **Exercise Definitions:** unclear labels prevented precise classification in some cases.
4. **Bodyweight Exercises:** some push-ups were recorded with an unexplained 1 kg value.
5. **Irregular Body Measurements:** uneven recording intervals limit the reliability of short-term trends.

## Interpretation

The visualizations describe **recorded activity**, not necessarily all physical activity that took place. Missing records, changed definitions or selected filters can alter the results. Findings are for learning and analytical demonstration rather than medical advice.
