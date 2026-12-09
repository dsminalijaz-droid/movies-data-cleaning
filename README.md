# 🎬 Movies Data Cleaning & Merging with Pandas

A beginner-friendly data project that reads a multi-sheet Excel movie database with **pandas**, cleans inconsistent values, and merges the tables into a single analysis-ready DataFrame.

## 📂 Dataset

`movies_db_anonymized.xlsx` contains 5 sheets:

| Sheet | Description |
|---|---|
| `movies` | Title, industry (Bollywood/Hollywood), release year, IMDb rating, studio, language |
| `financials` | Budget and revenue with their unit and currency |
| `actors` | Actor name and birth year |
| `movie_actor` | Mapping between movies and actors |
| `languages` | Language lookup table |

> The names of movies, studios and actors in this dataset are anonymized/fictional. Ratings, years and financial figures are kept for practice purposes.

## 🧹 What this project does

1. Reads individual sheets from an Excel file using `pd.read_excel()`
2. Standardizes inconsistent currency labels (`$$`, `Dollars` → `USD`) using a custom converter function
3. Merges `movies` and `financials` on `movie_id`
4. Identifies data issues: mixed units (Thousands / Millions / Billions), mixed currencies (USD / INR) and unmatched IDs

## 🛠️ Tech Stack

- Python 3
- pandas
- openpyxl
- Jupyter Notebook

## ▶️ How to run

```bash
pip install pandas openpyxl jupyter
jupyter notebook Read__Write__Pandas__CSV.ipynb
```

Keep `movies_db_anonymized.xlsx` in the same folder as the notebook.

## 🔍 Key concepts practiced

- Reading Excel sheets with pandas
- Cleaning data with `converters`
- Joining tables with `pd.merge()` (inner vs. left join)
- Handling mixed units and currencies

## 🚀 Possible next steps

- Convert all budget/revenue values to a single unit (Millions) and a single currency (USD)
- Add profit and ROI columns
- Analyze Bollywood vs. Hollywood performance
- Join actors and languages for deeper insights
