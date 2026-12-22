# gchess
# Capstone Project — "RIG: The opening line"

**Team Members:** "Reyes Loh, Ian Ang, Gerrard Choo"
**Dataset Source:** [Lichess Open Database](https://database.lichess.org/), standard rated games. We used 9,944,137 games taken from the start of the January 2026 file.
**Assigned Folder:** `submissions/team-02/` (Chess Analytics)

---

## 1. Analytical Question
Which openings score best at each time control, and do the best openings change with the time control and player rating?

## 2. Folder Structure
lichess/lichess.ipynb — Downloads the games from Lichess and saves one CSV per time control
lichess/lichess_fixed.ipynb — Main analysis: loading, cleaning, checks, SQL views, rankings and charts
lichess/app.py — Interactive Streamlit dashboard
lichess/report/capstone_report.qmd — Executive report (Quarto)
lichess/lichess_out/ — Charts, plus the database the notebook creates (database not committed)
slides/ — Presentation deck (6 slides)

Our SQL runs in DuckDB inside lichess_fixed.ipynb, not in separate .sql files:

Pipeline stage	Where to find it
Ingest and checks	Step 1 (load) and Step 3 (missing values, row counts)
Clean	Step 2 (deduplicate, filter, cast types)
Analysis views	Step 4 (player_games, player_games_adj, opening_stats)

## 3. Data Setup (Do NOT Commit Raw Data!)

The CSV, parquet and DuckDB files are too large for GitHub, so .gitignore leaves them out.

Install the packages:
bash
pip install pandas numpy duckdb pyarrow requests zstandard matplotlib plotly "streamlit>=1.50"
Run the first cell of lichess/lichess.ipynb to download the games. It creates six lichess_2026-01_*.csv files in lichess/. This can take hours on a slow connection.
Open lichess/lichess_fixed.ipynb and click Run All. It creates lichess/lichess_out/lichess.duckdb and the charts.

The number of games depends on how much of the file is downloaded, so a new download may differ slightly from our totals.


## 4. How to Run the Dashboard
```bash
streamlit run app.py
```
## 5. Team Contributions & Authorship Log
*Each member must fill in their own row before the Day 12 presentation and oral defence.*

| Team Member | Role / Owned Component | Key Files / Deliverables | Share (%) | AI Tools Used & How Verified |
| :--- | :--- | :--- | :---: | :--- |
| [Gerrard] | [Planning, Quarto, ReadMe, Data, Slides] | `app.py`, `report`, `slides`| [33%] | [ReadMe, Slide: Claude X Figma] |
| [Ian] | [Data, Slides, Dashboard, API] | `lichess.ipynd`, `app.py`, `slides` | [33%] | [Helping with analysis, Troubleshooting, Loading the data] |
| [Reyes] | [Plotting graphs, Slides, Data, Dashboard] | `lichess_fixed.ipynd`, `app.py`, `slides` | [33%] | [Chart Graphs, Helping with the Dashboard, Proofread|] |