# 4SF25CI166_3A

## Google Play Store | Reach, ratings and update patterns
**Milestone 2 · 4SF25CI166 · Section 3A**

This project examines how app reach varies across categories, price models and update cohorts. It compares review counts with star ratings and checks whether missing ratings affect the interpretation.

[Open the code notebook](Milestone_2.ipynb) · [View the saved charts and results](https://github.com/tgsugam48-droid/4SF25CI166_3A/blob/08b5b6357d648479b78d15e33c1d18d62c835af5/Milestone_2.ipynb)

## Project files

| File | Purpose |
|---|---|
| [Milestone_2.ipynb](Milestone_2.ipynb) | Python cells for all five tasks. Run All to generate the results and eight plots. |
| [googleplaystore.csv](googleplaystore.csv) | Unmodified [source CSV](https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv) from the instructor’s list |
| [playstore_processed.csv](playstore_processed.csv) | One row per title including 12 new features |
| [requirements.txt](requirements.txt) | Python analysis packages |

## Run locally
1. Keep all files together and open a terminal in this folder. Use Python 3.12.
2. Install the packages and start Jupyter with the following commands.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab Milestone_2.ipynb
```

3. Choose **Run → Run All Cells**. The last cell regenerates the processed CSV and verifies its dimensions. No download or account is needed to load the data.

## Method
Inspect memory, field types, missing values, duplicate rows and invalid formats. Convert dates, prices, sizes and install floors to comparable units. Infer the missing price model from zero price. Resolve repeated titles by latest update and then largest review count. Preserve absent ratings and device-dependent sizes as missing. Flag extreme values using the 1.5 × IQR rule and retain plausible observations.

Compare distributions, group medians and Spearman correlations. Use six large categories for within-category comparisons. Verify value ranges and expected nulls before export. In the processed CSV, Installs is a lower bound and Size_MB uses decimal megabytes. Blank fields indicate unavailable or inapplicable data.

## Engineered features
| Feature | Construction | Analytical use |
|---|---|---|
| Update_year | Calendar year of last update | Compare annual cohorts |
| Days_since_update | Days from last update to 8 August 2018, the latest observed date | Compare recency within a year |
| Weekend_update | Saturday or Sunday update | Examine release scheduling |
| Genre_count | Number of distinct semicolon-separated tags | Distinguish single and cross-genre listings |
| Android_min_major | First major number of the version requirement | Compare broad compatibility groups |
| Install_band | Group floors at 10k, 100k, 1M and 10M | Compare reach using readable segments |
| Reviews_per_1k_floor | Reviews × 1,000 divided by a positive install floor | Compare review intensity using the published denominator |
| Category_titles | Count of retained titles in each category | Describe category representation in this sample |
| Rating_gap | Stars minus category median stars | Compare ratings with relevant peers |
| Size_vs_category | Size divided by category median size | Flag relatively large downloads |
| Paid_price_rank | Average percentile rank of price within paid category peers | Compare relative pricing across categories |
| Category_paid_pct | Paid titles as a percentage of category titles | Describe the prevalence of paid listings |

## Findings and conclusion
The raw file has **10,841 rows × 13 columns**. Removing 483 exact repeats and one malformed listing leaves 10,357 rows. Selecting one record per title removes another 698 rows, reducing the Games share from 10.82% to 9.79%. The cleaned table has **9,659 rows × 13 columns** and the final table has **9,659 rows × 25 columns**.

Free titles have a median install floor of 100,000 compared with 1,000 for paid titles. Medical is an exception among the six largest categories, with both groups at 1,000. Review count has a strong rank association with reach (0.968), while stars have a weak one (0.027).

Combining install bands with update recency reveals a difference that star ratings alone hide. The smallest and largest bands both have a median of 4.4 stars, yet the median time since update is **187 days below 10,000 installs and 21 days at 10 million or more**. Only 1,759 of 3,145 titles in the smallest band have ratings, compared with all 1,374 in the largest. Always report rating coverage alongside stars.

The category benchmarks allow comparisons among similar listings. Relative size distinguishes a large app for its category from one that simply belongs to a download-heavy category. Price ranks keep very expensive titles from dominating comparisons.

### Limits and predictive use
The data describe a historical sample with updates through 8 August 2018. That date anchors recency and may differ from collection day. Install floors are approximate, titles may collide and category selection is ambiguous for 85 titles. The dataset contains neither individual user histories nor verified sales. These comparisons cannot establish causes.

This analysis is descriptive. For prediction, split by time before fitting category summaries or ranks, then apply training-only benchmarks to later records. Calculate recency at prediction time. Exclude the target and its derivatives, such as install bands and review intensity when forecasting installs, and rating gaps when predicting ratings. Use only information available before the forecast.
