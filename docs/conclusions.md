---
hide:
  - toc
---

# Conclusions

## Scope of the Analysis

For the 2024 regular season, it ranked all 32 NFL teams two ways — **by win–loss record** and **by point differential** (total points scored minus total points allowed) — and measured how far each team moved between the two lists. For the full findings and charts, see the [exploratory data analysis](exploratory-data-analysis.md).

## Key Findings

- **Most teams rank in a similar place on both lists.** The average gap between the two rankings is 2.9 places.
- **Five of the 32 teams — 16%, about 1 in 6 — ranked 6 places or more apart:** KC, CAR, LA, MIN, and HOU. In every one of the five, the team ranked **higher by record than by point differential** — it won often, but its season point differential was smaller than its record suggests. That is a meaningful share: mismatches are the exception, not a one-off.
- **The clearest single example is two 15–2 teams.** *Kansas City* went 15–2 with a point differential of **+59** (11th in the league), while *Detroit* went 15–2 with **+222** (1st). Same record, very different point differentials.

## How to Apply These Results

- **Read the two numbers together.** A record tells you how often a team won; point differential tells you by how much. When they rank a team in a similar place, either one is a fair shorthand. When they rank it in very different places, look at both before judging the team.
- **Treat point differential as extra detail.** It adds the point margin that a record leaves out, while the schedule, injuries, and how close the games were stay outside both numbers.
- **Do not over-index a ranking or a model on one of these numbers.** A 15–2 record or a +59 point differential is a thin input for prediction. Using either as if it were team strength overstates what 17 games can support.

## Further Analysis

These are the next measurements this 2024 snapshot does not make. They are the natural follow-ons from the [presentation](presentation.md) implications slide.

- **More seasons, and opponent strength.** Repeat the two rankings across several years, and weight point differential by who the points came against, so a +20 against a weak team is not treated the same as +20 against a strong one.
- **Postseason.** Test whether a team's place on each list — record versus point differential — lines up with how it actually played in the playoffs.

## Limitations

!!! warning "What these numbers do not prove"
    This **describes** the finished 2024 regular season over 17 games per team. Both numbers leave out the opponent, injuries, one-score games, and points scored after a game is decided, so they measure results rather than underlying team quality. With 17 games per team, the sample is small, so the findings speak to 2024 alone.

**See also:** [presentation](presentation.md) · [exploratory data analysis](exploratory-data-analysis.md) · [data preparation and feature engineering](feature-engineering.md) · [reproduction pipeline](reproduction-pipeline.md) · [README](../README.md)
