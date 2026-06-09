# 🎬 Disney OTT Market Analysis

## Objective
Nowadays, the OTT market has expanded since the coronavirus, and it has become more common to watch movies at home than in theaters. I analyzed Disney+ content data to explore where the OTT market will go in the future.

## Dataset
- **Source:** Disney+ Movies and TV Shows dataset
- **File:** `disney - disney.csv`
- **Features:** show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description

## Analysis
1. Import & explore the dataset
2. Check missing values and data types
3. Extract year, month, day from `date_added`
4. Release count in 2020 and 2021
5. Most released year
6. Pandemic vs Non-Pandemic releases
7. Highest and lowest release years

## Data Visualizations
1. Histogram of numerical columns
2. Box plot of numerical columns
3. Mean duration: Movies vs TV Shows
4. Yearly total watching series count
5. Mean duration by genre
6. Yearly release bar chart (highest year highlighted)
7. Correlation matrix heatmap

## Tech Stack
- Python 3.11
- pandas
- matplotlib
- seaborn
