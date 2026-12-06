# Football Analytics Assistant

An analytics capstone that answers questions about Premier League player performance. It translates natural-language questions into SQLite queries and adds context from a glossary of football metrics.

## Dataset

[Premier League player statistics](premier_league_player_stats_2024_25.csv) contains **4,270 player-match rows, 478 player names and 20 teams**, with recorded dates from **August 16 to December 5, 2024**. Each row is specific to one player, team and recorded match date. The file covers part of the 2024–25 season. It contains goals, assists, xG, minutes, passing and other metrics. Opponents, home and away flags, and event timestamps are unavailable.

For example, summing all recorded rows per player returns Mohamed Salah with 13 goals and Erling Haaland with 12. The notebook includes this leaderboard as a reproducible SQLite example that runs without an API key.

## How it works

1. Load the CSV and normalize column names, dates and decimal-comma passing percentages.
2. Use GPT-4o mini to translate a question into a read-only SQLite query.
3. Retrieve metric definitions with OpenAI embeddings and FAISS.
4. Return the SQL, result table and a grounded explanation in Gradio.

## Run locally

Python 3.12 is recommended. Run these commands from the repository root.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Open [football_analytics_assistant.ipynb](football_analytics_assistant.ipynb) and run all cells to build the database and reproduce the leaderboard offline. To use the interactive assistant, set `OPENAI_API_KEY` and `FOOTBALL_LAUNCH_UI=1` in your shell before starting Jupyter. The interface runs on localhost. OpenAI calls may incur charges.

Try **Who scored the most goals in the recorded matches?**, **Show Erling Haaland’s xG by match date**, or **What is expected goals (xG)?**

The optional evaluation cells compare two prompts on 21 query-routing examples. Run them with `FOOTBALL_RUN_EVALUATION=1`. A routing pass checks whether the model returned a usable SQL result or correctly declined to generate SQL. It does not certify the numerical accuracy of the result. The validation example above is a direct data check.

A 32-player fictional [sample](sample_player_stats.csv) is also available. Set `FOOTBALL_DATA_PATH=sample_player_stats.csv` before starting Jupyter to use it instead.
