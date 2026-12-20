# Movie Recommender

> **Status:** 🚧 In Development

A lightweight, local desktop application that generates movie recommendations paired with **faithful, evidence-based explanations**.

Given 3–10 movies a user enjoys, the app returns 5–10 ranked recommendations where every explanation is derived directly from the underlying features (shared genres, curated tags, rating similarity, and optionally cast/director) that drove the match—with zero cloud dependencies, zero LLMs, and zero running cost.

---

## Key Features

* **Faithful Explanations:** Deterministic, template-driven reasons populated directly from precomputed similarity evidence—never hallucinated or approximated.
* **Cold-Start Friendly:** Produces relevant recommendations from as few as 3–5 selected titles, with no user accounts, logins, or rating histories required.
* **Local-First & Lightweight:** Heavy similarity computations run offline. The desktop GUI loads a compact precomputed artifact (~10–150 MB) for near-instant startup and low memory usage.
* **Built-In Feedback Loop:** Every recommendation includes thumbs up/down controls that log full session context locally (input titles, recommended title, and supporting evidence) to guide iterative tuning.

---

## Architecture

The project is decoupled into an **offline data pipeline** and a **lightweight desktop runtime** connected by a compact local artifact:

```text
[Public Dataset (MovieLens)]
             │
             ▼
┌──────────────────────────────────────────┐
│  Offline Pipeline (pipeline/)            │
│  • Data cleaning & tag curation          │
│  • Hybrid similarity (ratings + content) │
│  • Top-K neighbor truncation (K = 30–50) │
│  • Evidence extraction & offline eval    │
└──────────────────────────────────────────┘
             │
             ▼  Exports compact artifact (data/processed/recommender.db)
┌──────────────────────────────────────────┐
│  Desktop GUI Runtime (app/)              │
│  • Fuzzy title search & 3–10 movie input │
│  • Cold-start neighbor aggregation       │
│  • Template-based reason generation      │
│  • Local feedback logging (feedback.csv) │
└──────────────────────────────────────────┘
```

### Interface Contract
Both halves communicate through a minimal contract so data science and GUI development proceed in parallel:
* **Input:** A list of 3–10 `movie_id`s.
* **Output:** A ranked list of 5–10 recommendations, each containing `movie_id`, `title`, `year`, `score`, and structured `evidence` (`matched_input_movie`, `shared_genres`, `shared_tags`, and optionally `shared_people`).

---

## Progress Tracker

### Phase 1: Alignment & Setup
- [ ] Lock MovieLens dataset size (`ml-latest-small` vs. `ml-25m` / `ml-32m`) and verify non-commercial license terms
- [ ] Decide on cast/director metadata (TMDB offline cache vs. genres + tags only)
- [ ] Finalize artifact format (SQLite vs. JSON/Parquet) and exact evidence schema
- [ ] Set up `.gitignore`, pinned Python environment, and split requirements (`requirements.txt` / `requirements-dev.txt`)
- [ ] Build baseline similarity model + held-out evaluation split *(Data Scientist)*
- [ ] Share sample output payload matching the interface contract *(Data Scientist)*
- [ ] Build desktop GUI window skeleton with stubbed recommendations *(All-Rounder)*

### Phase 2: Core Build & Integration
- [ ] Clean and filter noisy, rare, or spoiler-y MovieLens user tags *(Data Scientist)*
- [ ] Tune hybrid similarity weights (ratings vs. content) using offline metrics *(Data Scientist)*
- [ ] Extract and store faithful per-pair evidence + cold-start aggregation logic *(Data Scientist)*
- [ ] Export compact top-K (30–50 neighbors) local artifact *(Data Scientist)*
- [ ] Implement forgiving movie search and 3–10 movie selection flow *(All-Rounder)*
- [ ] Wire real local artifact into the GUI, replacing the initial stub *(All-Rounder)*
- [ ] Implement deterministic reason templates (including rating-only fallbacks) *(All-Rounder)*
- [ ] Connect local thumbs up/down logging with full context (`feedback.csv` / SQLite) *(All-Rounder)*

### Phase 3: Testing, Tuning & Wrap-Up
- [ ] Test edge cases (obscure films, 3 inputs, missing tags, duplicate titles across years)
- [ ] Verify cross-OS GUI compatibility (macOS / Windows)
- [ ] Run local test sessions and review saved thumbs up/down logs
- [ ] Tune similarity weights, tag filters, and template phrasing based on feedback
- [ ] Document offline evaluation metrics and feedback findings

### Phase 4: Optional Stretch Goals
- [ ] Benchmark a learned model (e.g., matrix factorization) offline against the similarity baseline
- [ ] Package standalone desktop executable via PyInstaller (`.exe` / `.app`)

---

## Planned Project Structure

```text
movie-recommender/
├── app/
│   ├── main.py              # Entry point to launch the desktop GUI
│   ├── ui.py                # Native desktop window & widgets
│   ├── recommender.py       # Artifact loader & cold-start aggregation
│   ├── templates.py         # Deterministic reason templates
│   └── feedback.py          # Local thumbs up/down logger
├── pipeline/
│   ├── preprocess.py        # Dataset cleaning & tag filtering
│   ├── build_model.py       # Hybrid similarity computation & artifact export
│   └── evaluate.py          # Held-out offline evaluation (Recall@K, NDCG@K)
├── data/
│   ├── raw/                 # Ignored by Git; place downloaded MovieLens files here
│   ├── processed/           # Precomputed artifact (e.g., recommender.db)
│   └── feedback/            # Local thumbs up/down logs (e.g., feedback.csv)
├── tests/                   # Unit tests for aggregation, templates, and edge cases
├── requirements.txt         # Minimal dependencies required to run the desktop GUI
├── requirements-dev.txt     # Full data science dependencies for the offline pipeline
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites
* **Python 3.10+**
* macOS, Windows, or Linux

### Local Setup
From the repository root:

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Install dependencies based on your role (once `requirements*.txt` files are committed):

```bash
# Desktop GUI runtime only
pip install -r requirements.txt

# Offline data pipeline & evaluation
pip install -r requirements-dev.txt
```

---

## Usage *(Target Workflow)*

### Run the Desktop App
```bash
python app/main.py
```

### Rebuild the Recommender Artifact
1. Download the [MovieLens dataset](https://grouplens.org/datasets/movielens/) and extract it into `data/raw/`.
2. Run the offline pipeline:
   ```bash
   python pipeline/preprocess.py
   python pipeline/build_model.py
   python pipeline/evaluate.py
   ```

---

## Attribution & License

* **Dataset:** This project uses the [MovieLens](https://grouplens.org/datasets/movielens/) dataset provided by GroupLens Research. Please review and comply with the MovieLens non-commercial license terms before use.
* **People Metadata *(Optional)*:** If cast and director metadata are included, they are sourced offline from [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.
* **Code License:** To be finalized (MIT recommended).
