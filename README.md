\# CodeAlpha - Unemployment Analysis (India)



\## Overview

This project analyzes unemployment trends in India using two datasets, with a specific focus on quantifying the impact of the Covid-19 lockdown on unemployment rates.



This is Task 2 of my Data Science Internship at CodeAlpha.



\## Dataset

Two datasets from Kaggle's \[Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india) collection:

\- `Unemployment in India.csv` — monthly rates by state and area (Rural/Urban), 2019-2020

\- `Unemployment\_Rate\_upto\_11\_2020.csv` — monthly rates through November 2020, including regional zones and coordinates



\## Tools \& Libraries

\- Python

\- pandas — data cleaning and analysis

\- matplotlib — data visualization



\## Approach

1\. Loaded both datasets and identified data quality issues: inconsistent column naming (extra whitespace in headers and values), 28 fully blank rows, and a duplicated column name

2\. Cleaned column names and values, converted dates to proper datetime format, and dropped invalid rows

3\. Visualized the national unemployment rate over time to identify the Covid-19 impact

4\. Compared Rural vs Urban unemployment trends over time

5\. Identified the exact peak date and the hardest-hit regions

6\. Quantified the before/after Covid unemployment increase numerically

7\. Compared average unemployment rates across India's broader geographic zones



\## Key Findings

\- Unemployment peaked on \*\*31 May 2020\*\* at a national average of \*\*24.88%\*\*

\- Average unemployment rose from \*\*9.40% (2019)\*\* to \*\*20.19% (Apr-Jun 2020 peak)\*\* — an increase of \*\*10.80 percentage points\*\*

\- The 10 hardest-hit regions during the peak were all Urban or Rural pockets in \*\*Puducherry (75.00%)\*\*, \*\*Jharkhand (70.17% Urban, 55.10% Rural)\*\*, \*\*Himachal Pradesh (50.00%)\*\*, \*\*Bihar (47.26%)\*\*, \*\*Delhi (45.78%)\*\*, \*\*Punjab (40.59%)\*\*, \*\*Madhya Pradesh (40.49%)\*\*, \*\*Tamil Nadu (38.73%)\*\*, and \*\*Haryana (38.46%)\*\*

\- Both Rural and Urban areas saw sharp spikes, consistent with nationwide lockdown effects

\- By geographic zone, \*\*North India had the highest average unemployment rate (15.89%)\*\*, followed by East (13.92%), Northeast (10.95%), and South (10.45%), while \*\*West India had the lowest (8.24%)\*\*

## Visualizations

### National unemployment trend
![Unemployment trend over time](trend_over_time.png)

### Rural vs Urban comparison
![Rural vs Urban unemployment](rural_vs_urban.png)

### Top 10 hardest-hit regions (peak month)
![Top 10 regions by unemployment rate](top10_regions.png)

### Unemployment by zone
![Unemployment rate by zone](unemployment_by_zone.png)

\## How to Run

1\. Clone this repository

2\. Install dependencies: `pip install pandas matplotlib`

3\. Run `CodeAlpha\_UnemploymentAnalysis.py`

