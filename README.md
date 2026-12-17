<!-- SCREENSHOT: paste the dashboard screenshot here, e.g. ![IPL Analysis dashboard](ipl-dashboard.png) -->

# IPL Analysis 2008-2025 (Power BI)

A single-page Power BI season summary for the Indian Premier League, covering 2008 to 2025. Pick a season on the slicer and the page fills in with that season: the winner and runner-up, the Orange and Purple Cap holders, the team standings and the season's batting totals.

## What this project does

Season numbers are spread across scorecards, points tables and record pages. This report puts one season on a single screen, with a slicer to switch seasons, so a season can be read at a glance and any two seasons compared by switching the slicer.

## Data

- Two tables: `ipl_matches_data` (match-level data by season) and `teams_data` (team names and logo image URLs).
- Several IPL datasets were combined into the one model. The source files are not in this repository, but the data is stored inside the .pbix, so the report opens and works as it is.

## How it was built

All work is in `Ipl Analysis.pbix` (Power BI):

1. Combined the match and team datasets into a two-table model and set up the relationships.
2. Wrote the DAX measures in an `All Measures` table for the season figures: total matches, teams and venues, 4s, 6s, centuries and half-centuries, matches played, won, lost, tied and no result, total points, and the season winner, runner-up, Orange Cap and Purple Cap holders with their runs, wickets and team names.
3. Built the page as a season summary: a season slicer, the KPI cards across the top, the player cards with photos, the standings table, and buttons linking out to the IPL site and its social accounts.

## What the dashboard shows

- **Season slicer:** switches the whole page between seasons.
- **Season KPI cards:** IPL season, total matches, total teams, total venues, total 4s, total 6s, centuries and half-centuries.
- **Season winner and runner-up** with team logos.
- **Orange Cap** (leading run-scorer, with runs and team) and **Purple Cap** (leading wicket-taker, with wickets and team), each with the player's photo.
- **Top fours and top sixes:** the leading players with their counts and teams.
- **Team standings table:** every team with its logo, matches played, won, lost, tied, no result and total points.
- **Link buttons** to iplt20.com, X, YouTube, Instagram, Facebook, Cricbuzz and ESPNcricinfo.

## Tools

Power BI: data model, DAX measures, image rendering, slicer, table and KPI cards.

## Files

- `Ipl Analysis.pbix`: Power BI report (open with Power BI Desktop).

Related: [IPL-Data-Analysis](https://github.com/Yogesh250799/IPL-Data-Analysis), a Python (Pandas) exploratory analysis of IPL player statistics.
