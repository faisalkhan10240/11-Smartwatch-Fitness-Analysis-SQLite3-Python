# Smartwatch Fitness & Health Data Analysis - Python & SQLite3

## Situation & Task
Wearable fitness platforms collect dense daily activity logs, yet raw step counts alone rarely explain calorie expenditure or sedentary health risks. The goal of this project was to analyze **940 daily activity records** across **33 unique users** (`dailyActivity_merged.csv`) using Python and SQLite3 to engineer behavioral metrics, segment user archetypes, and uncover actionable wellness patterns.

## Action (Tech Stack & Workflow)
* **Tools Used:** Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly), SQLite3, Google Colab
* **Feature Engineering:**
  * Parsed `ActivityDate` timestamps and engineered four behavioral KPIs: `TotalActiveMinutes` (sum of Very, Fairly, and Lightly active minutes), `SedentaryPct` (inactive-to-total tracked time ratio), `IntensityIndex` (`VeryActiveMinutes / TotalActiveMinutes`), and `CaloriesPerStep` (metabolic efficiency).
  * Segmented the **33 users** into four behavioral tiers: **Sedentary Dominant** (`SedentaryPct > 0.75`), **High Intensity** (`IntensityIndex > 0.4`), **Active Walker** (`TotalSteps > 10,000`), and **Light Activity**.
* **In-Memory SQLite3 Querying & Visualization:**
  * Loaded the processed dataframe into an in-memory SQLite database (`activity`) to run SQL aggregations, `CASE` sedentary risk bucketing, weekday/weekend comparisons, and step-range consistency checks.
  * Built correlation heatmaps, Seaborn boxplots, and interactive Plotly scatter/OLS trendline and daily breakdown charts.

## Result & Key Insights
* **Sedentary Risk Dominance:** Out of **33 users**, **22 (66.7%)** fell into the **Sedentary Dominant** segment (`>75%` inactive time), followed by **8 Light Activity** and **3 Active Walkers**; across all **940 logged days**, **515 days (54.8%)** exceeded `1,000` sedentary minutes (`Extreme Sedentary`).
* **Intensity vs. Step Volume:** High-step days (`>10,000` steps) averaged **48.54 very active minutes** and **2,743.58 kcal** burned compared to **2.34 very active minutes** and **1,806.81 kcal** on low-step days (`<5,000` steps), with `TotalDistance` (**r = 0.64**) and `VeryActiveMinutes` (**r = 0.62**) correlating more strongly with calories than raw steps (**r = 0.59**).
* **Weekday vs. Weekend & Feature Adoption:** Activity remained consistent between weekdays (**7,668.70 avg steps**, **2,301.52 kcal**, **996.18 sedentary min**) and weekends (**7,550.57 avg steps**, **2,309.55 kcal**, **977.11 sedentary min**), while manual `LoggedActivitiesDistance` appeared in only **3.40%** of daily logs.

## Repository Structure
* `Smart_Watch_Analysis_Project.ipynb` - Complete Jupyter Notebook containing feature engineering, user segmentation, Matplotlib/Seaborn/Plotly visualizations, and SQLite3 analytical queries
