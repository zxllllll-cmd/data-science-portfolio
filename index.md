---
layout: default
---

# Liu Zixuan — Data Science Portfolio

I am a Master's student at the University of Macau (student ID mc64181), developing
skills in Python, data analysis, visualization, and reproducible research. My work
turns research questions into clear analyses and communicates findings through charts
that anyone can read.

## About Me

- **Programme:** Data-science coursework, University of Macau
- **Interests:** exploratory data analysis, data visualization, real-time data systems
- **Email:** mc64181@um.edu.mo

## Technical Skills

- Python: pandas, NumPy, scikit-learn
- Visualization: Matplotlib, Seaborn, Plotly, Leaflet, ECharts
- Data engineering: Kafka, Spark Structured Streaming, MySQL, Redis, Docker Compose
- Web & APIs: FastAPI, WebSocket, Dash, GitHub Pages
- Workflow: Jupyter Notebook, Git, GitHub, reproducible documentation

## Featured Project 1: What Factors Influence Restaurant Tips?

**Research question:** Do total bill amount, day of week, and smoking status meaningfully
influence tip size?

**Approach:** I loaded the public Seaborn `tips` dataset (244 records), computed
descriptive statistics, then compared average bills by day and plotted tip amount
against total bill, split by smoking status.

**Visualization 1 — Average total bill by day**

![Bill by Day](https://raw.githubusercontent.com/zxllllll-cmd/data-science-project/main/bill_by_day.png)

*Weekend diners consistently spend more on average.*

**Visualization 2 — Tip vs total bill, smoker vs non-smoker**

![Tip Scatter](https://raw.githubusercontent.com/zxllllll-cmd/data-science-project/main/tip_scatter.png)

*The scatter plot reveals wider tip variance among smokers, suggesting behavioral
differences worth deeper study.*

**Findings:** Average bills are higher on Saturday and Sunday. Smokers show greater
variance in tip relative to bill size, although the observational data cannot support
a causal claim.

**Limitation:** The dataset has only 244 rows from a single restaurant, so the results
should not be generalized to other settings.

- 📂 [View project repository](https://github.com/zxllllll-cmd/data-science-project)
- 🏷️ Status: **completed**

---

## Featured Project 2: Xiamen Shared-Bike Tidal Analysis

**Research question:** How do shared bikes accumulate and move across Xiamen during the
morning peak, and how can this be shown in real time?

**Approach:** I replayed 220,675 real bike orders through Kafka into Spark Structured
Streaming, matched them to 14,071 electronic geofences with a grid-indexed point-in-
polygon method, aggregated net inflow in 30-minute windows into MySQL, and pushed the
results to a Leaflet/ECharts dashboard via FastAPI and WebSocket.

**Visualization — live tidal dashboard**

![Shared-bike dashboard](https://raw.githubusercontent.com/zxllllll-cmd/bike-tidal-analysis/main/docs/screenshots/dashboard.png)

*Map of Xiamen with geofence net-inflow points (red = surplus, blue = shortage) and
the city-wide tidal index over time.*

**Findings:** At the 2020-12-25 09:30 window, 4,054 rentals and 6,142 returns produced a
net inflow of +2,088 bikes across 2,712 active geofences; the tidal index reached 68.3%.

**Limitation:** The data cover five weekday mornings in December 2020 in one city, so
the pattern may not generalize to other seasons or cities.

- 📂 [View project repository](https://github.com/zxllllll-cmd/bike-tidal-analysis)
- 🏷️ Status: **completed**

---

## Bonus Work

- [Assignment 01 repository](https://github.com/zxllllll-cmd/CISC7204-mc64181-2026GitHub)
- [Assignment 02 repository](https://github.com/zxllllll-cmd/cisc7204-Assgn02-2026-mc64181)

## Feedback and Improvement

**Peer feedback received:** "The How to Run section is empty, so a classmate cannot
repeat the analysis from the repository alone."

**Improvement made:** Added tested installation and execution steps to the project
README, together with an explicit statement of dataset source and permissions.

**Corresponding commit:** `24b2d63` — *Document reproduction steps in project README*
(view on [GitHub](https://github.com/zxllllll-cmd/data-science-project/commit/24b2d63)).

---

> Built with GitHub Pages · Last updated December 2026
