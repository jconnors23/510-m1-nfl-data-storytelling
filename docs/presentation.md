---
hide:
  - toc
---

# Presentation

The eight-slide deck used for the Module 1 talk. Watch the recording, download the PDF, or read the slides below. Charts on slides 4–6 are the versions shown in the talk; the [feature engineering](feature-engineering.md) and [exploratory data analysis](exploratory-data-analysis.md) pages have the current site figures.

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/sqv3Oi22v5w" title="NFL Data Storytelling presentation" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

If the video does not load, [watch it on YouTube](https://www.youtube.com/watch?v=sqv3Oi22v5w). Download the deck: [presentation-slides.pdf](assets/presentation-slides.pdf).

## The deck

<figure class="slide" markdown="1">
![Title slide: 2024 NFL Record vs Point Differentials. Josiah Connors, Duke AIPI 510, 9/25/2026. Illustration of a football between a win-loss card and a point-differential chart.](assets/slides/slide-01.png)
<figcaption>Slide 1 — Title</figcaption>
</figure>

<figure class="slide" markdown="1">
![Question slide: which ranking gauges team strength, record or point differential? Audience is NFL fans, sports media, and prediction firms. Significance is incomplete data points. Illustration of an 8-2 record, a scale, and a 100-80 scoreboard.](assets/slides/slide-02.png)
<figcaption>Slide 2 — Question and audience</figcaption>
</figure>

<figure class="slide" markdown="1">
![Data slide: every completed 2024 regular-season game from nflverse, 32 teams, 17 games each, 272 games. Record measures only the outcome; point differential treats all points as equal.](assets/slides/slide-03.png)
<figcaption>Slide 3 — Data, metrics, and limits</figcaption>
</figure>

<figure class="slide" markdown="1">
![Feature slide showing the six engineered columns with Kansas City 2024 as the example: point differential +59, 1st by record, 11th by point differential, gap of 10, mismatch yes.](assets/slides/slide-04.png)
<figcaption>Slide 4 — Engineered features (Kansas City example). Live version: [feature engineering](feature-engineering.md).</figcaption>
</figure>

<figure class="slide" markdown="1">
![Bar chart of ranking gaps across 32 teams. Most teams sit at a gap of 0–5; five teams are at 6 or more. Average gap 2.9.](assets/slides/slide-05.png)
<figcaption>Slide 5 — Ranking-gap distribution. Live version: [exploratory data analysis](exploratory-data-analysis.md).</figcaption>
</figure>

<figure class="slide" markdown="1">
![Scatter of win percentage versus season point differential, with the five mismatch teams labeled. Kansas City is 15-2 but only 11th in point differential; Detroit is 15-2 and 1st on both lists.](assets/slides/slide-06.png)
<figcaption>Slide 6 — Key takeaway scatter. Live version: [exploratory data analysis](exploratory-data-analysis.md).</figcaption>
</figure>

<figure class="slide" markdown="1">
![Implications slide. Metric gaps: point differential treats all points as equal, record treats a win as a win, 17 games is a small sample. Ethical concerns: oversimplifying, over-indexing for prediction, lack of responsible framing. Further analysis: multi-season data, opponent strength, and postseason correlation.](assets/slides/slide-07.png)
<figcaption>Slide 7 — Implications and further analysis. Written up in [conclusions](conclusions.md).</figcaption>
</figure>

<figure class="slide" markdown="1">
![Sources slide listing the GitHub repository, the documentation site, the nflverse schedules release, and clip-art credit to GPT-6 Sol and Gemini 3.8 Flash.](assets/slides/slide-08.png)
<figcaption>Slide 8 — Sources</figcaption>
</figure>
