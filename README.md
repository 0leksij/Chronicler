# The Chronicler: D&D Campaign Intelligence Assistant

An AI-powered assistant for Dungeon Masters built on the OpenAI Responses API. The Chronicler
helps DMs query campaign lore, look up D&D 5e rules, and balance encounters — all through a
single conversational interface with the persona of a dry-witted ancient archivist.

## Features

| Tool | What it does |
|------|-------------|
| **File Search** | Semantic search over 5 campaign lore documents (world, factions, NPCs, session notes, house rules) |
| **Open5e API** | Live lookup of monster stats, spell details, magic items, and weapons from the free Open5e database |
| **Encounter Calculator** | Official D&D 5e XP-threshold difficulty analysis (Easy / Medium / Hard / Deadly) |

## Project Structure

```
chronicler/
├── chronicler.ipynb          # Main notebook — primary deliverable
├── data/
│   ├── world_overview.txt    # The Shattered Reach world lore
│   ├── factions.txt          # Crimson Veil, Iron Covenant, Pale Assembly, Ember Wardens
│   ├── npcs.txt              # Key characters with secrets
│   ├── session_notes.txt     # Sessions 1–4 play records
│   └── house_rules.txt       # Custom campaign rules
├── requirements.txt          # Pinned Python dependencies
├── .env.example              # Environment variable template
└── README.md                 # This file
```

## Prerequisites

- Python 3.10+
- An OpenAI API key with access to `gpt-4o-mini` and the Responses API

## Running Locally (VS Code)

1. **Clone / download** this repository.

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set your API key.** Copy `.env.example` to `.env` and paste your key:
   ```bash
   cp .env.example .env
   # then edit .env and replace the placeholder with your real key
   ```

4. **Open the notebook** in VS Code (requires the Jupyter extension) or Jupyter Lab:
   ```bash
   jupyter lab chronicler.ipynb
   ```

5. **Run cells in order**, top to bottom. Section 2 uploads lore files and creates a vector store
   (this takes ~30 seconds and costs a small amount of API credits). Once run, note the printed
   `Vector Store ID` — you can paste it into `EXISTING_VECTOR_STORE_ID` to skip re-uploading on
   future runs.

## Running in Google Colab

1. Upload `chronicler.ipynb` to Colab.

2. Upload the entire `data/` folder: in the left sidebar open *Files*, then drag-and-drop the
   folder (or use the upload button and recreate the `data/` path).

3. Add your API key as a Colab secret:
   - Click the **key icon** (🔑) in the left sidebar
   - Add a secret named `OPENAI_API_KEY`
   - Paste your key as the value

4. The notebook auto-detects Colab and loads the key from secrets — no `.env` file needed.

5. Run all cells with **Runtime → Run all**.

## API Key Security

- **Never** hardcode your key in the notebook or commit it to version control.
- The notebook reads the key exclusively from `os.environ["OPENAI_API_KEY"]`.
- `.env` is gitignored by convention; `.env.example` (safe to commit) shows the required format.

## Costs

- Model: `gpt-4o-mini` (cheapest OpenAI model suitable for tool use)
- Vector store upload: one-time cost for the 5 lore files (~$0.01)
- Each demo query: roughly $0.01–0.05 depending on tool calls made
- The Open5e API is completely free and requires no key

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `openai` | 2.31.0 | OpenAI Responses API client |
| `requests` | 2.32.5 | HTTP calls to Open5e API |
| `python-dotenv` | 1.2.2 | Load `.env` file locally |
