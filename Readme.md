# IMDb Relational Database Analysis

Exploratory data analysis and statistical hypothesis testing on the IMDb relational database, covering movie production trends, genre patterns, director/actor collaboration networks, and whether movie ratings differ significantly across years and genres.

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
├── analysis.ipynb              # main analysis notebook
├── src/
│   └── database/
│       └── connection.py       # SQLAlchemy engine setup
├── requirements.txt
└── README.md
```

## Setup

```bash
git clone <your-repo-url>
cd <repo-name>
python -m venv .venv
source .venv/bin/activate      # .venv\Scripts\activate on Windows
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Connection settings are read via `src/database/connection.py`. Copy `.env.example` to `.env` if you want to override the default guest credentials.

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

Python, pandas, SQLAlchemy, matplotlib, seaborn, scipy.stats
