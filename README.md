# Football Analytics Assistant

A generative AI capstone that answers questions about football player performance. It translates natural-language questions into SQLite queries and retrieves relevant definitions of football metrics from a glossary.

## How it works

1. Load player statistics into SQLite and build a schema description.
2. Use GPT-4o mini to translate a question into a read-only query.
3. Retrieve metric definitions with OpenAI embeddings and FAISS.
4. Return an explanation, the SQL query and the resulting table in Gradio.

The notebook also contains two prompt versions and optional evaluation cells for SQL success, glossary questions, latency and API cost.

## Run locally

Python 3.12 is recommended. From the repository root, run:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Open [football_analytics_assistant.ipynb](football_analytics_assistant.ipynb). Running the notebook with the default settings prepares SQLite and the interface without calling an external API. To launch the interactive assistant, set OPENAI_API_KEY and FOOTBALL_LAUNCH_UI=1 in your shell before starting Jupyter. The interface runs on localhost. OpenAI calls may incur charges.

Try **Who are the top five players by assists?** or **What is expected goals (xG)?**

## Data

[sample_player_stats.csv](sample_player_stats.csv) contains 32 fictional players across four fictional teams. The sample demonstrates the workflow and carries no league statistics. A compatible player-statistics CSV can be supplied with FOOTBALL_DATA_PATH. Some optional evaluation prompts refer to the original 2024–25 dataset. To run those prompts, supply the original dataset separately and set FOOTBALL_RUN_EVALUATION=1 before launching Jupyter.
