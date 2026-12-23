# NFL Data Storytelling

Win–loss record and point differential (total points scored minus total points allowed) are two standard measures of a football team's season, and they can rank the same team quite differently. This project ranks all 32 teams by each measure for the 2024 regular season and identifies the five teams whose rankings differ by at least six places. Kansas City, for instance, ranked 1st by record (15–2) but 11th by point differential (+59). The conclusion is straightforward: on its own, neither measure fully captures how good a team was.

**Presentation video: [watch it on YouTube](https://www.youtube.com/watch?v=sqv3Oi22v5w).** The slide deck is [docs/assets/presentation-slides.pdf](docs/assets/presentation-slides.pdf); the same slides are on the [presentation page](https://jconnors23.github.io/510-m1-nfl-data-storytelling/presentation/).

[![Thumbnail of the NFL Data Storytelling presentation. Click to watch it on YouTube.](https://img.youtube.com/vi/sqv3Oi22v5w/maxresdefault.jpg)](https://www.youtube.com/watch?v=sqv3Oi22v5w)

- **Documentation:** [https://jconnors23.github.io/510-m1-nfl-data-storytelling/](https://jconnors23.github.io/510-m1-nfl-data-storytelling/)
- **Code:** [https://github.com/jconnors23/510-m1-nfl-data-storytelling](https://github.com/jconnors23/510-m1-nfl-data-storytelling)
- **Course:** Duke AIPI 510, Module 1
- **How AI was used:** [design manifest](design-manifest.md)

> **Unofficial coursework project.** Not affiliated with or endorsed by the National Football League. Team names are used only to identify the teams.

## Linked Series

This is **Module 1** of a linked three-project NFL analytics series for Duke AIPI 510. The projects share nflverse data and a documentation style. Each repository is independent.

| Project | What it is | Code | Docs | Video |
| --- | --- | --- | --- | --- |
| **1. NFL Data Storytelling** (this project) | 2024 record vs. point differential | [GitHub](https://github.com/jconnors23/510-m1-nfl-data-storytelling) | [Docs](https://jconnors23.github.io/510-m1-nfl-data-storytelling/) | [YouTube](https://www.youtube.com/watch?v=sqv3Oi22v5w) |
| **2. NFL Statistical Analysis** | Pilot study of whether weekly TV picks move implied win chances | [GitHub](https://github.com/jconnors23/510-m2-nfl-statistical-analysis) | [Docs](https://jconnors23.github.io/510-m2-nfl-statistical-analysis/) | [YouTube](https://www.youtube.com/watch?v=DD7weJ0z4f8) |
| **3. NFL Prediction Analytics** | Pre-game winner predictor, MLflow, Lambda, and a CloudFront app | [GitHub](https://github.com/jconnors23/510-m3-nfl-prediction-analytics) | [Docs](https://jconnors23.github.io/510-m3-nfl-prediction-analytics/) | [YouTube](https://www.youtube.com/watch?v=Om_aYeCCiZE) |

## Documentation

The **[live documentation site](https://jconnors23.github.io/510-m1-nfl-data-storytelling/)** is the best way to read this project. The same pages live in [`docs/`](docs/index.md) and read in this order:

1. [Overview](docs/index.md)
2. [Presentation](docs/presentation.md) — video, PDF, and the eight slides
3. [Data preparation & feature engineering](docs/feature-engineering.md)
4. [Reproduction pipeline](docs/reproduction-pipeline.md) — the exact commands to rebuild the data and charts
5. [Exploratory data analysis](docs/exploratory-data-analysis.md)
6. [Conclusions](docs/conclusions.md)

The [2024 ranking walkthrough notebook](notebooks/2024-ranking-walkthrough.ipynb) runs the same steps cell by cell.

## Building the Docs Site

The site is built with [MkDocs](https://www.mkdocs.org/) and the Material theme, and deploys automatically to GitHub Pages on every push to `main` via `.github/workflows/docs.yml`. To preview it locally:

```bash
python3 -m venv .venv
```

```bash
.venv/bin/python -m pip install mkdocs-material -r requirements.txt
```

```bash
.venv/bin/mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Details

- **Requires** Python 3.11 or newer; dependencies are pinned in `requirements.txt`.
- **Produces** `data/processed/2024_record_vs_diff.csv` (32 teams) and the chart PNGs in `data/figures/`.
- **Scope:** the 2024 regular season only — 272 games, 32 teams, 17 games each.

## Data Source

nflverse schedules release, `games.csv` — <https://github.com/nflverse/nflverse-data/releases/tag/schedules>. License CC-BY-4.0; cite nflverse (Carl, Baldwin, and the nflverse team). Credit next to the data: [data/source-citation.md](data/source-citation.md).
