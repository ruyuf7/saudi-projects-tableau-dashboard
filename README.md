# Saudi Development Projects: Tableau Dashboard

An interactive Tableau dashboard of **1,530 development projects** across Saudi Arabia's 13 regions: where they are, their status, and which are at risk.

![Dashboard](screenshots/dashboard.png)

## Problem

The source data has one row per **project and sector**, so a mixed-use project appears once for each sector. Region names were also written in many different ways. Counting rows gave wrong totals and wrong regional rankings.

## What I did

1. **Data quality audit** in Python ([notebook](notebooks/01_data_quality_audit.ipynb)): duplicates, region names, missing values and sector coverage.
2. **Cleaning:**
   - Merged 652 repeated rows into one row per project (2,182 rows → 1,530 projects); the sectors are kept in a separate table.
   - Mapped 26 region values (spelling variants and city names) to the 13 administrative regions.
   - Added English labels for region, status and sector.
3. **Tableau dashboard:**
   - 4 KPI cards.
   - Projects by region, with the at-risk share by region next to it in the same order.
   - A map with a tooltip showing the region, its number of projects and its share of all projects.
   - Projects by status and by start year.
   - Region and Status filters; clicking a region on the map filters the other charts.

## Tableau calculations

| Field | Formula | Purpose |
|---|---|---|
| Projects | `COUNT([project_id])` | Number of unique projects |
| Under Construction % | `SUM(IIF([status_en]='Under construction',1,0)) / COUNT([project_id])` | Share of projects under construction |
| At Risk % | `SUM(IIF([status_en]='Delayed' OR [status_en]='Stalled' OR [status_en]='Cancelled',1,0)) / COUNT([project_id])` | Share of delayed, stalled or cancelled projects |
| Status Group | `IIF([status_en]='Delayed' OR [status_en]='Stalled' OR [status_en]='Cancelled','At risk','All other statuses')` | Colors at-risk statuses in the status chart |
| Start Year | `IF [year_start] >= 2005 THEN INT([year_start]) END` | Start year for the trend chart (from 2005) |
| Share of Projects | `COUNT([project_id]) / TOTAL(COUNT([project_id]))` | Table calculation: each region's share of all projects, shown in the map tooltip |
| Median budget | `MEDIAN([project_budget_million])` | Typical project budget, less affected by mega-projects than the mean |

Interactivity: a filter action from the map to the other charts, shared Region and Status filters, and custom tooltips.

## What changed after cleaning

| | Before (raw rows) | After (unique projects) |
|---|---:|---:|
| Total | 2,182 rows | **1,530 projects** |
| Region values | 26 | **13** |
| Riyadh | 681 | **489** |
| Makkah | 566 + 135 (two spellings) | **480** |

Counting rows made Riyadh look clearly ahead. After cleaning, Riyadh and Makkah are almost equal.

## Key insights

- **33%** of projects are under construction, and **18%** are delayed, stalled or cancelled.
- Among regions with 40+ projects, **Qassim** has the highest at-risk share (33% of 48 projects).
- Regions with very few projects show extreme shares. Northern Borders is 45%, but that is from only 11 projects.
- The **median budget is 303M SAR**, against a mean of 4,118M SAR: a few mega-projects pull the mean up. Only 38% of projects have a budget.
- Start years peak in **2014** (123 projects) and fall after that. This may reflect gaps in the data for newer projects rather than fewer projects.

## Data limitations

- **Time coverage:** projects that started between 1971 and 2020, with 97% of known start years between 2005 and 2020. Statuses (such as "under construction") reflect the time the data was collected, not today.
- One project (Beach Towers, King Abdullah Economic City) appears twice with conflicting statuses (stalled and completed). Both records are kept, so the true count may be 1,529.
- The budget is missing for 62% of projects, and the start year for 45%.
- The source reports 902 commercial projects, but only 500 are in the file.

## Tools

Python (pandas, matplotlib) · Jupyter · Tableau Desktop

## Repository structure

```
data/raw/          starting dataset (prepared from Kaggle)
data/clean/        projects_clean.csv, project_sectors.csv
notebooks/         01_data_quality_audit.ipynb
dashboard/         Saudi_Projects_Dashboard.twb + projects_clean.csv
screenshots/       dashboard.png
```

## How to open

Open `dashboard/Saudi_Projects_Dashboard.twb` in Tableau Desktop. Keep `projects_clean.csv` in the same folder.

## Data source

[Saudi Projects Dataset](https://www.kaggle.com/datasets/ghadahaltwalah/saudi-projects-dataset/data) on Kaggle. `data/raw/` holds the version prepared from that dataset, which is the starting point of this project.
