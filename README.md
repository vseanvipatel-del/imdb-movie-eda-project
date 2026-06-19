# imdb-movie-eda-project
# IMDB Movie Data - Exploratory Data Analysis (EDA)

This repository contains a detailed Exploratory Data Analysis (EDA) workflow on a dataset containing 1,000 IMDB movie records. Leveraging Python's analytical library ecosystem (**Pandas**, **NumPy**, **Seaborn**, and **Matplotlib**), this project dives into movie performance metrics, user sentiments, financial revenues, and top industry creators[cite: 5].

## 📌 Project Overview
The core purpose of this notebook is to clean real-world cinema data, evaluate high-level metadata statistics, track yearly volume changes, and identify correlations between user-voted movie ratings and financial success[cite: 5].

---

## 📊 Dataset Structure
The calculations and visualizations run against the primary structural dataset:
* **Source Dataset File:** `7-IMDB-Movie-Data.csv`[cite: 5]

The table contains **1,000 unique rows** and **12 technical dimensions**:

| Column Name | Description |
| :--- | :--- |
| **Rank** | Numerical popularity entry rank[cite: 5] |
| **Title** | The explicit name title of the film[cite: 5] |
| **Genre** | Comma-separated category tags (e.g., Action, Sci-Fi)[cite: 5] |
| **Description** | Brief narrative plot summary of the movie[cite: 5] |
| **Director** | Lead creative director of the film[cite: 5] |
| **Actors** | Main cast list members involved[cite: 5] |
| **Year** | The specific release calendar year[cite: 5] |
| **Runtime (Minutes)** | Total duration measurement in minutes[cite: 5] |
| **Rating** | Platform aggregated user evaluation rating (0.0 - 10.0)[cite: 5] |
| **Votes** | Sum of aggregate user votes submitted[cite: 5] |
| **Revenue (Millions)** | Total domestic financial return in millions of dollars[cite: 5] |
| **Metascore** | Critics score normalized to a 0 - 100 scale[cite: 5] |

---

## 🔍 Analytical Milestones Explained
The workspace is systematically divided into 19 analytical operations[cite: 5]:

1. **Initial Snapshots:** Printing upper (Top 10) and lower boundaries (Last 10) to verify schema structural alignments[cite: 5].
2. **Dimension Auditing:** Uncovering overall matrix constraints (`data.shape`)[cite: 5].
3. **Data Integrity Check:** Evaluating column-wise data types, missing value entries, and total computational memory usage overhead via `.info()`[cite: 5].
4. **Data Cleansing:** Isolating missing attributes and completely discarding incomplete rows dynamically via `.dropna(inplace=True)`[cite: 5].
5. **Deduplication Audit:** Checking for redundant entries across the record grid using `.duplicated().sum()`[cite: 5].
6. **Statistical Spread Summary:** Compiling the basic distribution properties of all numerical metrics using descriptive statistics[cite: 5].
7. **Runtime Constraints:** Querying and filtering specific films with a massive watch duration equal to or exceeding 180 minutes[cite: 5].
8. **Peak Engagement Tracking:** Locating the definitive year that secured the maximum user voting volume[cite: 5].
9. **Financial Revenue Centroids:** Identifying the specific production calendar year that brought in the highest total revenue[cite: 5].
10. **Director Performance:** Grouping entries to reveal the highest average viewer rating sorted by director[cite: 5].
11. **Volume Fluctuations:** Grouping, tallying, and displaying the absolute count of movie releases categorized year-by-year[cite: 5].
12. **Financial Outliers:** Pinpointing the absolute highest-grossing film title on record[cite: 5].
13. **Leaderboard Tracking:** Filtering out the Top 10 elite films based on individual platform user review ratings and aggregate revenues[cite: 5].
14. **Correlation Evaluations:** Computationally checking if a higher user rating directly translates to an increased box office revenue draw[cite: 5].
15. **Custom Feature Engineering:** Creating an custom classification rule map to label movies as **"Good"**, **"Better"**, or **"Best"** based on custom numeric limits[cite: 5].

---

## 🛠️ Tech Stack & Dependencies
To build or alter the data pipelines locally, ensure your machine is running Python 3.8+ along with these libraries:
```bash
pip install pandas numpy seaborn matplotlib jupyter
