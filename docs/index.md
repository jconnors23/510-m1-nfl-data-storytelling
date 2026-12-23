---
hide:
  - toc
---

# Overview

Win–loss record and point differential (total points scored minus total points allowed) are two standard measures of a football team's season. This project ranks all 32 teams by each measure for the 2024 regular season and identifies the teams whose two rankings differ by at least six places. Kansas City, for instance, ranked 1st by record (15–2) but 11th by point differential (+59). The conclusion is straightforward: on its own, neither measure fully captures how good a team was.

The repository's [README](https://github.com/jconnors23/510-m1-nfl-data-storytelling#readme) has the same summary and the commands to rebuild the tables and charts.

**Presentation video:**

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/sqv3Oi22v5w" title="NFL Data Storytelling presentation" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

If the video does not load, [watch it on YouTube](https://www.youtube.com/watch?v=sqv3Oi22v5w). The slide deck is on the [Presentation](presentation.md) page and as a PDF: [presentation-slides.pdf](assets/presentation-slides.pdf).

- **Code:** [github.com/jconnors23/510-m1-nfl-data-storytelling](https://github.com/jconnors23/510-m1-nfl-data-storytelling)
- **Documentation:** [jconnors23.github.io/510-m1-nfl-data-storytelling](https://jconnors23.github.io/510-m1-nfl-data-storytelling/)
- **How AI was used:** [design manifest](https://github.com/jconnors23/510-m1-nfl-data-storytelling/blob/main/design-manifest.md)
- **Course:** Duke AIPI 510, Module 1
- **Season:** 2024 regular season — 272 games, 32 teams, 17 games each

!!! info "Owner and Developer"
    **Josiah Connors** designed and built this project, and owns it. GitHub: [@jconnors23](https://github.com/jconnors23). The design, how it was implemented, and the details behind each choice are in the [design manifest](https://github.com/jconnors23/510-m1-nfl-data-storytelling/blob/main/design-manifest.md).

!!! info "Data Source: nflverse"
    **Every game in this project comes from [nflverse](https://github.com/nflverse), an open-source project that publishes NFL data.** This project uses the schedules release, filtered to completed 2024 regular-season games. It does not change the source, and it is not affiliated with nflverse. Credit and license: [source citation](https://github.com/jconnors23/510-m1-nfl-data-storytelling/blob/main/data/source-citation.md).

!!! warning "Unofficial Coursework Project"
    **This project is not affiliated with or endorsed by the National Football League.** Team names are used only to identify the teams.

## Linked Series

This is **Module 1** of a linked three-project NFL analytics series for Duke AIPI 510. The projects share nflverse data and a documentation style. Each repository is independent: nothing here uses the later projects' code, data, or results.

| Project | What it is | Code | Docs | Video |
| --- | --- | --- | --- | --- |
| **1. NFL Data Storytelling** (this project) | 2024 record vs. point differential | [GitHub](https://github.com/jconnors23/510-m1-nfl-data-storytelling) | [Docs](https://jconnors23.github.io/510-m1-nfl-data-storytelling/) | [YouTube](https://www.youtube.com/watch?v=sqv3Oi22v5w) |
| **2. NFL Statistical Analysis** | Pilot study of whether weekly TV picks move implied win chances | [GitHub](https://github.com/jconnors23/510-m2-nfl-statistical-analysis) | [Docs](https://jconnors23.github.io/510-m2-nfl-statistical-analysis/) | [YouTube](https://www.youtube.com/watch?v=DD7weJ0z4f8) |
| **3. NFL Prediction Analytics** | Pre-game winner predictor, MLflow, Lambda, and a CloudFront app | [GitHub](https://github.com/jconnors23/510-m3-nfl-prediction-analytics) | [Docs](https://jconnors23.github.io/510-m3-nfl-prediction-analytics/) | [YouTube](https://www.youtube.com/watch?v=Om_aYeCCiZE) |

## Audience and Motivation

The audience is NFL fans, sports media, and anyone who builds rankings or predictions from a short list of stats — plus students learning to question a single summary statistic. Records are quoted constantly ("they were 15–2!") as if a record alone settles how good a team was. This project shows, with one full season of data, that **a team can rank near the top by record and only in the middle by point differential** — the two rankings place the same team many spots apart — so a careful reader should look at both. Each number is an incomplete data point; the story is in where they disagree.

!!! abstract "The finding in one line"
    Five of 32 teams — about 1 in 6 — ranked at least six places apart on the two lists. All five ranked higher by record than by point differential. Same 272 games; two different stories.

## Dataset and Topic

Every completed 2024 regular-season game and its final score, from the public nflverse schedules data. The topic is narrow on purpose: compare each team's win–loss record with its season point differential, and study where the two diverge.

| Fact | Value |
| --- | --- |
| Teams | 32 |
| Weeks | 18 (one bye each) |
| Games per team | 17 |
| Completed regular-season games | 272 |
| Team codes (KC, DET, …) | nflverse abbreviations |
| Record `15–2` | 15 wins and 2 losses |

## How the Data Flows

```mermaid
flowchart TD
  rel["nflverse schedules release<br/>(games.csv)"] -->|pull_schedules.py| games["data/raw/nflverse_2024_reg_games.csv<br/>272 games"]
  games -->|record_vs_diff.py| table["data/processed/2024_record_vs_diff.csv<br/>32 teams"]
  table -->|record_vs_diff_charts.py| charts["data/figures/<br/>scatter, dumbbell, gap distribution"]
  table -->|engineered_features_chart.py| feat["data/figures/<br/>feature chart"]
```

## Pages, in Reading Order

| Page | What it covers |
| --- | --- |
| [Presentation](presentation.md) | The talk: video, PDF, and the eight slides |
| [Data preparation & feature engineering](feature-engineering.md) | The steps from games to teams, the column reference, the math |
| [Reproduction pipeline](reproduction-pipeline.md) | Diagrams of the full flow and the commands to rebuild it |
| [Exploratory data analysis](exploratory-data-analysis.md) | The five mismatch teams, what the charts show, what the numbers can't tell you |
| [Conclusions](conclusions.md) | The short version, limits, and what to look at next |

The [2024 ranking walkthrough notebook](https://github.com/jconnors23/510-m1-nfl-data-storytelling/blob/main/notebooks/2024-ranking-walkthrough.ipynb) runs the same steps cell by cell.
