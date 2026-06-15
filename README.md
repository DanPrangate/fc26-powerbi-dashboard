# FC26 Under-21 Recruitment & Squad Development Dashboard

**Tool:** Power BI | **Dataset:** FC26 Database | **Focus:** U21 Player Scouting & Squad Investment Analysis

## Overview
An interactive two-page Power BI dashboard designed to simulate a real football recruitment analyst workflow — from identifying high-potential under-21 prospects through to comparing long-term squad development across multiple transfer budget tiers.

## Dashboard Pages

### Page 1 — Recruitment Analysis
- KPI cards: 4,743 U21 players tracked across 18,405 total players
- Player Development Matrix: scatter plot of current overall rating vs potential
- Donut chart: U21 vs Senior player split (74.23% vs 25.77%)
- Top U21 Prospects table ranked by custom potential score
- Average Potential by Age Group bar chart
- Highest Market Value U21 Players bar chart (€M)

### Page 2 — 5-Year Squad Development Simulator
- Four budget tiers compared side by side:
  - Best U21 XI (No Limit) — £289.9M
  - 100–150M Budget — £145.40M
  - 50–100M Budget — £99.50M
  - Moneyball 0–50M Budget — £49.10M
- Projected Team Ceiling by Budget
- 5-Year Development Trajectory line chart (rating growth per season per squad)
- Top Player Development Gains
- Squad Investment Comparison (€M)
- Filterable squad table: Position, Player, Age, Overall, Potential, Market Value

## Key Insight
> The Moneyball squad costs 83% less than the Elite Squad while achieving only 3.4 fewer overall points at peak development over a five-season period. These findings suggest that efficient scouting creates greater long-term value than transfer spending when recruiting U21 players.

## Screenshots
### Recruitment Analysis
![Recruitment Analysis](powerbipage1.PNG)

### 5-Year Squad Development Simulator
![5-Year Simulator](powerbipage2.PNG)

## Related Project
[This dashboard was built on top of the FC26 SQL scouting analysis — [view the SQL project here](https://github.com/DanPrangate/fc26-sql-scouting)](https://github.com/DanPrangate/fc26-sql-scouting)
