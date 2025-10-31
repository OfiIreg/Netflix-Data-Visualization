# Module 4 Assignment — Netflix Data Visualization

## Overview
This project provides a comprehensive exploratory data analysis (EDA) of the **Netflix Shows and Movies** dataset.  
It includes data preparation, cleaning, visualization, and integration with R, following academic and coding best practices.

The analysis was performed using **Python (Pandas, Seaborn, Matplotlib, Pyplot)** and **R (ggplot2)**, with emphasis on clarity, reproducibility, and professionalism.

---

## 1. Assignment Objectives

1. **Data Preparation**  
   - Unzip and rename dataset to `Netflix_shows_movies.csv`.

2. **Data Cleaning**  
   - Handle missing values appropriately.  
   - Remove duplicates and standardize key columns.

3. **Data Exploration (EDA)**  
   - Generate descriptive summaries and statistics.

4. **Data Visualization**  
   - Create visualizations to represent the most watched genres and the distribution of ratings using Seaborn, Matplotlib, and Pyplot.

5. **Integration with R**  
   - Recreate one visualization in R using ggplot2 and save the output.

---

## 2. Dataset Description

The dataset contains metadata for Netflix movies and TV shows, including:

| Column | Description |
|--------|--------------|
| type | Indicates whether the content is a Movie or TV Show |
| title | Title of the content |
| director | Director's name |
| cast | List of actors |
| country | Country of production |
| date_added | Date when the content was added to Netflix |
| release_year | Year of release |
| rating | Age or content rating (e.g., TV-MA, PG-13) |
| duration | Runtime (minutes or number of seasons) |
| listed_in | Categories/genres |
| description | Synopsis or summary |
| primary_genre | Newly created column representing the first genre listed |

---

## 3. Tools and Libraries Used

### Python
- pandas  
- numpy  
- matplotlib  
- seaborn  
- plotnine (optional, for ggplot2-like visuals)

### R
- ggplot2  
- dplyr  
- readr  
- scales

---

## 4. Workflow Summary

### Step 1: Data Preparation
- The raw file was renamed to `Netflix_shows_movies.csv`.
- A cleaned dataset was generated: `netflix_cleaned.csv`.

### Step 2: Data Cleaning
- Duplicates were removed.
- Missing values handled using context-aware imputation strategies:
  - Object columns: replaced with `'Unknown'`.
  - Numeric columns: replaced with column median.
  - Dates: filled with a sentinel date `'1900-01-01'`.
- A `primary_genre` column was created from `listed_in`.

### Step 3: Data Exploration
- EDA summary generated and saved in `eda_summary.txt`.
- Key statistics, missing value counts, and column data types included.

### Step 4: Visualization
Two core charts were created in Python:

| Visualization | File | Library Used |
|----------------|------|---------------|
| Most Watched Genres | `most_watched_genres_seaborn.png` | Seaborn / Matplotlib |
| Ratings Distribution | `ratings_distribution_seaborn.png` | Seaborn / Pyplot |

An additional **ggplot2-style** chart was generated in Python to emulate R styling:

| Visualization | File | Description |
|----------------|------|--------------|
| Most Watched Genres (ggplot2-style) | `most_watched_genres_ggplot_style.png` | ggplot2-inspired Seaborn chart |

### Step 5: Integration with R
A dedicated R script `integrate_genre_chart_in_R.R` was created.  
It reads `netflix_cleaned.csv` and produces a ggplot2 chart saved as:

- `most_watched_genres_R.png` (when run in R environment).

---

## 5. Output Files

| File | Description |
|------|--------------|
| `Netflix_shows_movies.csv` | Renamed version of original dataset |
| `netflix_cleaned.csv` | Cleaned dataset after preprocessing |
| `eda_summary.txt` | Text file summarizing data exploration results |
| `most_watched_genres_seaborn.png` | Seaborn bar chart of most watched genres |
| `ratings_distribution_seaborn.png` | Seaborn visualization of rating distribution |
| `most_watched_genres_ggplot_style.png` | ggplot2-style chart created with Seaborn |
| `integrate_genre_chart_in_R.R` | R script that reproduces genre chart using ggplot2 |
| `netflix_eda_notebook.ipynb` | Minimal Jupyter notebook summarizing workflow |

---

## 6. Reproducibility Instructions

### Python Environment Setup
```bash
pip install pandas numpy matplotlib seaborn
```

### Run Visualizations
```bash
python netflix_visualizations.py --input netflix_cleaned.csv --output_dir ./outputs
```

### R Environment Setup
```R
install.packages(c("ggplot2", "dplyr", "readr", "scales"))
```

### Run R Integration
```R
source("integrate_genre_chart_in_R.R")
```

---

## 7. Academic Information

**Course:** Programming in R & Python  
**Institution:** Nexford University 
**Student:** Ofure Iregbeyen  
**Date:** 2025-10-31 

---


**End of README**  
 
