# IMDb Relational Database Analysis

Exploratory analysis and content-based movie recommendations built from the IMDb relational database. The project covers movie production trends, genre patterns, director/actor collaboration networks, statistical hypothesis testing, and a TF-IDF nearest-neighbor recommender.

The project has two related outputs: the analysis notebooks explain patterns in the source database, while the preprocessing and recommender notebooks create and search a movie feature dataset.

## Dataset

Data comes from the [CTU Prague Relational Learning Repository](https://relational.fel.cvut.cz/dataset/IMDb), which hosts the `imdb_ijs` database (actors, directors, movies, genres, and roles, ~800K+ actor records) on a public read-only MariaDB server.

No download or import needed. Connect directly with:

```
host: relational.fel.cvut.cz
port: 3306
user: guest
password: ctu-relational
database: imdb_ijs
```

## Project structure

```
.
├── analysis.ipynb              # exploratory analysis and statistical tests
├── data_extraction_and_preprocessing.ipynb # builds the recommender dataset
├── recommender.ipynb           # content-based movie recommender
├── movies_data.csv             # generated movie features used by the recommender
├── src/
│   └── database/
│       └── connection.py       # SQLAlchemy engine setup
├── requirements.txt
└── Readme.md
```

## Requirements

- Python 3.10 or newer
- Access to the public CTU Prague MariaDB server for data extraction
- The packages listed in `requirements.txt`

## Setup

```bash
git clone <your-repo-url>
cd <repo-name>
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

Connection settings are read from environment variables by `src/database/connection.py`. Create a `.env` file in the project root when you need to set or override the database connection:

```dotenv
DB_HOST=relational.fel.cvut.cz
DB_PORT=3306
DB_USER=guest
DB_PASSWORD=ctu-relational
DB_NAME=imdb_ijs
```

The database is public and read-only, but availability and query speed depend on the remote server. The extraction notebook must be run from the project root so `src.database.connection` and the output path resolve correctly.

## Workflow

1. Run `data_extraction_and_preprocessing.ipynb` to query the database and create `movies_data.csv`. The exported features combine each movie's genres, actors, and directors into a normalized, searchable tag field.
2. Run `analysis.ipynb` for schema checks, movie trends, collaboration analysis, and statistical tests.
3. Run `recommender.ipynb` to fit the TF-IDF and cosine-distance nearest-neighbor model. Call `recommend_movies("Movie Title")` to retrieve similar titles.

Run notebook cells from top to bottom. Re-run the extraction notebook after changing the source data or preprocessing logic; the recommender reads the resulting CSV and does not query the database directly.

## Generated data

`movies_data.csv` contains one row per movie retained by the preprocessing joins:

| Column | Description |
| --- | --- |
| `id` | Original movie identifier from the database |
| `name` | Movie title |
| `year` | Release year |
| `tag` | Lowercase space-separated genres, actor names, and director names |

Movies without a genre, actor, or director relationship are excluded by the inner joins used during feature construction.

## Recommender

The recommender uses `TfidfVectorizer(max_features=5000)` to represent each movie's `tag` field and `NearestNeighbors` with cosine distance to find similar rows. The requested movie itself is removed from the results. Title matching is case-insensitive and ignores surrounding whitespace; an unknown title returns an empty DataFrame.

Example:

```python
recommend_movies("The Matrix", n=10)
```

The similarity score is `1 - cosine distance`, where values closer to `1` indicate more similar metadata. This is a content-based baseline: it does not use ratings, user history, popularity, or collaborative filtering.

## What's in the analysis

- **Data validation** — schema inspection and referential-integrity checks (orphaned foreign keys across `roles`, `actors`, `movies`).
- **Movie analytics** — production volume by year, genre distribution, average IMDb rank by genre.
- **Director & actor analytics** — most prolific directors, genre breadth per director, most-cast actors, role diversity.
- **Collaboration analytics** — actor–director pairings, most frequent collaborations.
- **Statistical testing** — Shapiro-Wilk normality tests per group, followed by Kruskal-Wallis H tests (used in place of ANOVA since rank distributions were not normal) to test whether movie ratings differ significantly by genre and by year.

## Key findings

**Movie analytics**
- Production peaked in 2002 at 12,056 movies released, part of a broader surge from the late 1990s through early 2000s after near-flat output for most of the 20th century.
- Short films (81,013), Drama (72,877), and Comedy (56,425) are the three largest genre categories by movie count; Film-Noir (410) and War (4,350) are the smallest.
- Horror has the lowest average IMDb rank by genre (4.76) and Film-Noir the highest (6.70); Sci-Fi (5.01) and Action (5.34) also skew low, while Documentary (6.50) and Animation (6.56) skew high.

**Director analytics**
- Dave Fleischer directed the most movies in the dataset (616), followed by Georges Méliès (554) and D.W. Griffith (530), all early-cinema directors with high-volume short-format output.
- Arthur Lubin worked across the most genres (20), with Edward L. Cahn, Henry Levin, Edgar G. Ulmer, and Jean Yarbrough tied around 19, indicating a cluster of "generalist" directors from the studio era.

**Actor analytics**
- Mel Blanc appears in the most movies (909) and also holds the most distinct roles (538), consistent with his career as a voice actor across many animated shorts.
- Bess Flowers (672 movies) and Tom London (549 movies) round out the top three, both known as prolific background/character actors.

**Collaboration analytics**
- Frank Welker worked with the most distinct directors (351), well ahead of Bess Flowers (301) and Lee Phelps (267), reflecting a long voice-acting career spanning many productions.
- The most frequent single actor-director pairing is Mel Blanc with Friz Freleng, consistent with their long-running collaboration on Warner Bros. animated shorts.

**Movie quality (hypothesis testing)**
- Shapiro-Wilk tests rejected normality for every genre's rank distribution, ruling out ANOVA. The Kruskal-Wallis H test then returned p ≈ 0, so movie ranks differ significantly across genres.
- The same approach applied by release year: 92 of 115 yearly groups rejected normality, and Kruskal-Wallis again returned p ≈ 0, so average movie ranks differ significantly across years rather than staying flat over time.

## Tools

Python, pandas, NumPy, SQLAlchemy, PyMySQL, matplotlib, seaborn, SciPy, scikit-learn, and Jupyter


