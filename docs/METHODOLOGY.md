# Methodology & data quality

This document summarizes the assumptions communicated in the Fitness Dashboard Power BI report.

## Data scope

The report combines entries for strength exercises, accessory exercises, treadmill sessions, other physical activities, body weight and body circumference. Activity entries and sessions are not always directly comparable, so their counts should not automatically be read as equivalent workouts.

## Training days & weekly consistency

- **Active day:** a unique calendar date with at least one recorded exercise or activity. Multiple records on the same day count as one active day.
- **Weekly period:** Monday through Sunday. ISO week-year rules apply (e.g., the week starting on 29 December 2025 is ISO week 1 of 2026).
- **Qualifying week:** at least 3 active days in the week. This is an analytical target, not a universal clinical recommendation.
- **Longest qualifying streak:** consecutive qualifying weeks. A week with fewer than 3 active days, including zero days, breaks the streak.
- **Gap before activity:** the number of full days between two successive recorded active days, excluding both activity dates.
- **Extended break:** a gap of 7 or more days, shown against the subsequent recorded activity date. Breaks before the first available record or after the last record are not included in this between-activities measure.

## Fitness measures

- **Body-weight and waist measurements:** readings may be irregularly spaced; conclusions are descriptive.
- **Body mass index (BMI):** calculated from weight and height; it is not a direct measurement of body composition.
- **Waist-to-height ratio (WHtR):** waist circumference / height, in consistent units.
- **Training volume:** calculated from exercise repetitions and logged weights where comparable. Some exercises represent combined or unilateral loads differently; avoid treating all weights as interchangeable.
- **Cardio estimates:** treadmill calories use session duration, speed, MET assumptions and an assumed body weight of **77.5 kg**. Incline is not modeled; these values are estimates, not instrument measurements.

## Data quality limitations

1. **Exercise nomenclature:** names may have required standardization to combine variants of the same movement.
2. **Load interpretation:** dumbbell, barbell and bodyweight exercises do not always use the same load convention.
3. **Measurement frequency:** body measurements were not necessarily recorded at equal intervals.
4. **Different event units:** exercises, activities and sessions may differ in granularity.
5. **Estimated energy use:** calories are modeled and depend on simplifying assumptions.

## Interpretation

The report describes recorded activity, not a controlled experiment. Changes in weight, waist and training activity do not establish causality or prove improvements in body composition. The screenshot and cited headline metrics reflect a particular report state; filters and later data updates may change results.
