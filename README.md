# Netflix Recommendation & Analytics Dashboard

A complete portfolio-ready data analytics project covering **raw data → Python cleaning → analysis → Excel → Power BI model → content recommendations → interactive HTML dashboard**.

## Open these first

| Deliverable | File | What it contains |
|---|---|---|
| Interactive dashboard | [`dashboard/netflix_dashboard.html`](dashboard/netflix_dashboard.html) | Offline filters, KPIs, charts, catalog table, CSV export, and recommendations |
| Excel workbook | [`outputs/netflix_analytics_workbook.xlsx`](outputs/netflix_analytics_workbook.xlsx) | Raw/clean data, cleaning log, dictionary, KPIs, analysis tabs, charts, recommendation sample |
| Python walkthrough | [`notebooks/netflix_analytics_walkthrough.ipynb`](notebooks/netflix_analytics_walkthrough.ipynb) | Executed notebook with cleaning, QA, EDA, charts, and recommendation lookup |
| End-to-end lesson | [`docs/End_to_End_Tutorial.md`](docs/End_to_End_Tutorial.md) | Beginner-friendly explanation of the analyst workflow |
| Power BI guide | [`powerbi/PowerBI_Build_Guide.md`](powerbi/PowerBI_Build_Guide.md) | Import steps, relationships, pages, measures, validation, and publishing notes |
| Complete package | `../netflix_analytics_project.zip` | All project files in one archive |

## Project result

- **7,787** distinct catalog titles
- **5,377 movies** (69.1%) and **2,410 TV shows** (30.9%)
- Date-added coverage: **01 January 2008–16 January 2021**
- **117** known production countries and **42** known genre/category values
- Peak addition year: **2019**, with **2,153** titles
- Top genre: **International Movies**, with **2,437** titles
- Top production country: **United States**, with **3,297** titles
- Most common maturity rating: **TV-MA**, with **2,863** titles
- Average movie duration: **99.3 minutes**

These are descriptive results from this historical dataset—not current Netflix inventory or subscriber behavior.

## Data source and scope

The raw file is the [TidyTuesday Netflix titles snapshot](https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-04-20), which credits the [Kaggle dataset by Shivam Bansal](https://www.kaggle.com/shivamb/netflix-shows) and describes Flixable as the collection source. The project keeps the raw 12-column CSV unchanged after download.

This dataset contains catalog metadata, not user accounts, plays, likes, star ratings, completion, or subscription data. Therefore:

- the analytics describe catalog composition;
- the recommendation engine is content-based;
- the similarity score is not a predicted user rating;
- no causal conclusions about Netflix strategy should be drawn from the catalog alone.

## Folder structure

```text
netflix_analytics_project/
├── README.md
├── requirements.txt
├── run_all.py
├── run_project.bat
├── run_project.sh
├── data/
│   ├── netflix_titles_raw.csv
│   └── netflix_titles_clean.csv
├── src/
│   ├── clean_and_analyze.py
│   └── build_dashboard.py
├── notebooks/
│   └── netflix_analytics_walkthrough.ipynb
├── outputs/
│   ├── netflix_analytics_workbook.xlsx
│   ├── recommendations_top5.csv
│   ├── analysis_summary.csv
│   ├── data_quality_report.csv
│   └── analysis_*.csv
├── powerbi/
│   ├── fact_titles.csv
│   ├── dim_date.csv
│   ├── dim_genre.csv
│   ├── bridge_title_genre.csv
│   ├── dim_country.csv
│   ├── bridge_title_country.csv
│   ├── DAX_Measures.dax
│   ├── Power_Query_M.txt
│   ├── PowerBI_Build_Guide.md
│   ├── netflix_theme.json
│   └── data_model.svg
├── dashboard/
│   └── netflix_dashboard.html
└── docs/
    └── End_to_End_Tutorial.md
```

## Rebuild the project

### Windows

Double-click `run_project.bat`, or use PowerShell:

```powershell
cd netflix_analytics_project
py -m pip install -r requirements.txt
py run_all.py
```

### macOS or Linux

```bash
cd netflix_analytics_project
chmod +x run_project.sh
./run_project.sh
```

Or run each stage separately:

```bash
python src/clean_and_analyze.py
python src/build_dashboard.py
```

## Cleaning decisions

1. Required source columns are validated.
2. Exact duplicate rows and duplicate `show_id` values are removed if present.
3. Text is trimmed and repeated whitespace is collapsed.
4. Missing director, cast, country, and rating values become `Unknown` with original-missingness flags.
5. Missing dates remain blank after date parsing; dates are never guessed.
6. Duration is split into a numeric value and unit, with separate `duration_minutes` and `seasons` fields.
7. Added year/month, release decade, content age when added, primary genre, and primary country are derived.
8. Multi-valued genres and countries are normalized into Power BI bridge tables.
9. Quality assertions verify unique IDs, valid content types, plausible years, and type-appropriate durations.

## Recommendation method

`clean_and_analyze.py` creates a weighted text “soup” from:

- genre (high weight),
- director and cast,
- country,
- content type,
- maturity rating,
- release decade,
- title description.

`TfidfVectorizer` converts that text into a sparse feature matrix. `NearestNeighbors` finds the five smallest cosine distances for every title. Recommendations are saved to `outputs/recommendations_top5.csv` and embedded in the offline HTML dashboard.

This is suitable as a catalog-similarity baseline. A production recommender would require privacy-governed user–item interactions, time-aware evaluation, ranking metrics, bias/coverage monitoring, and online experiments.

## Power BI note

The project includes all import-ready CSV tables, M queries, DAX, theme, relationship design, and visual specifications. It does **not** include a `.pbix`, because Power BI Desktop is required to author and validate that proprietary file. Follow `powerbi/PowerBI_Build_Guide.md`; the unfiltered validation totals are listed there.

## Suggested portfolio story

> “I transformed a public Netflix catalog snapshot into a governed analytics product. I profiled and cleaned the source with Python, preserved missingness rather than fabricating values, modeled multi-valued genres and countries with bridge tables, built an Excel review workbook and a Power BI-ready semantic model, then added a TF-IDF content recommender and a self-contained interactive web dashboard.”
