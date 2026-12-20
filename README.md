# Sleep Health & Lifestyle Analysis

Exploratory data analysis (EDA) of a sleep health and lifestyle dataset, done in a Jupyter notebook (`main.ipynb`) with pandas and matplotlib.

## Overview

The notebook loads a CSV of 10,000 people and explores how lifestyle, work and health factors relate to sleep duration, sleep quality, daytime fatigue and sleep disorders.

## Dataset

- **File:** `sleep_health_lifestyle.csv`
- **Size:** 10,000 rows x 20 columns
- **Missing values:** none
- **Note:** the data appears to be synthetic or simulated (clean, integer-like patterns), so relationships may look neater than in real-world data.

### Columns

| Column | Type | Description |
|---|---|---|
| `person_id` | str | Unique identifier (dropped for analysis) |
| `age` | int | Age in years |
| `gender` | str | Gender (dropped for analysis) |
| `occupation` | str | Job category (e.g. Nurse, Software Engineer, Driver, Teacher, Doctor, Other) |
| `work_hours_week` | float | Weekly work hours |
| `shift_work` | int (0/1) | Whether the person works shifts |
| `stress_level` | int | Self-reported stress score |
| `bmi` | float | Body mass index |
| `smoker` | int (0/1) | Smoking status |
| `alcohol_drinks_week` | int | Alcoholic drinks per week |
| `caffeine_mg_day` | int | Daily caffeine intake (mg) |
| `screen_min_before_bed` | int | Screen time before bed (minutes) |
| `exercise_min_week` | int | Weekly exercise (minutes) |
| `steps_per_day` | int | Average daily steps |
| `resting_heart_rate` | int | Resting heart rate (bpm) |
| `bedtime_hour` | float | Bedtime as a 24-hour decimal (e.g. 22.3) |
| `sleep_hours` | float | Hours slept per night |
| `sleep_quality` | int | Sleep quality score |
| `daytime_fatigue_score` | float | Daytime fatigue score |
| `sleep_disorder` | int (0/1) | Whether a sleep disorder is present |

## What the notebook does

1. Loads the CSV and inspects columns and data types
2. Drops `person_id` and `gender` for analysis
3. Checks for missing values (none found)
4. Visualizes:
   - Histogram of sleep duration
   - Bar chart of sleep disorder counts
   - Scatter plot of stress level vs sleep quality
   - Horizontal bar chart of mean sleep hours by occupation (relative to a 6.8 h baseline)
   - Correlation heatmap of all numeric features

## Key observations

- The data is clean, with no missing values.
- Sleep disorders are the minority class, so accuracy alone is misleading for any classification model. Use recall, F1 or AUC.
- Sleep duration is roughly bell-shaped, centred near 7 hours.
- Higher stress tends to go with lower sleep quality.
- Daytime fatigue moves inversely with sleep hours and quality, so it is better treated as an outcome than a predictor.
- Occupation differences look small; check group sizes before drawing conclusions.
- Some outliers (e.g. very high caffeine or exercise values) should be inspected.

These are based on the plots and sample rows. Confirm them with computed statistics before reporting.

## Requirements

- Python 3.10+
- pandas
- numpy
- matplotlib
- Jupyter

```bash
pip install pandas numpy matplotlib jupyter
```

## Usage

1. Place `sleep_health_lifestyle.csv` somewhere accessible.
2. Update the path in the notebook's `pd.read_csv(...)` call (it currently points to a local absolute path).
3. Open and run the notebook:

```bash
jupyter notebook main.ipynb
```

## Suggested next steps

- Compute grouped statistics, e.g. `df.groupby('sleep_disorder').mean(numeric_only=True)`
- Rank correlations against `sleep_hours`, `sleep_quality` and `sleep_disorder`
- Inspect outliers with `describe()` and boxplots
- Build a classifier for `sleep_disorder` with imbalance-aware metrics
- Avoid causal claims; the relationships are associations

[REMARK]
This file is built partially with claude!
