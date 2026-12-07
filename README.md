[Open the Power BI report](https://drive.google.com/file/d/1kJ-plTeWdSHDbC-nnt11wF7r_WttYkuu/view?ts=6b0e9cb4)

[Download the dataset here]([PASTE-YOUR-LINK-HERE](https://drive.google.com/file/d/1Zc9pYI8SI9dRvnW-m1BL5rXE0zSiSIyc/view?usp=sharing))
# EV Demand Concentration, Range Profiles & Geographic Disparities (1999–2025)

**Course:** DSA 3050A – Business Intelligence & Data Visualization
**Project area:** 04. Electric Vehicles and Charging Infrastructure
**Tool:** Power BI Desktop (Power Query, DAX, star-schema model)

An interactive four-page Power BI report analysing 232,230 registered electric vehicles across 49 state/territory codes (model years 1999–2025). It shows where EV demand is concentrated, how Battery Electric Vehicles (BEV) and Plug-in Hybrids (PHEV) differ, and where charging-infrastructure planning should focus.

> **Live report:** _add your Power BI "Publish to web" / workspace link here_
> **Full write-up:** `docs/DSA_3050A_EV_Demand_and_Charging_Station_Analysis_v3.pdf`

---

## Business problem

EV adoption is very uneven across states, counties, cities and electric utilities. Raw registration counts do not separate BEVs (fully dependent on plug-in charging) from PHEVs (gasoline backup), and they say nothing about electric range. This project uses registration, vehicle type, range, geography and utility fields as **demand and charging-need proxies** to guide infrastructure decisions, while stating the limits of the data.

## Analytical questions

| # | Theme | Question |
|---|-------|----------|
| AQ1 | Adoption trajectory | How have total registrations and the BEV/PHEV mix changed across model years? |
| AQ2 | Geographic concentration | Which states, counties, cities, postal codes and census tracts hold the most EVs, and how steep is the gap? |
| AQ3 | BEV vs PHEV reliance | How does BEV vs PHEV share vary by state and county? |
| AQ4 | Range & data quality | How does recorded electric range vary, and what share of records has no range? |
| AQ5 | Utility exposure | Which electric utilities serve the most EVs and BEVs? |

## Dataset

- **Source file:** `Electric Vehicle Population Data.csv`
- **Size:** 232,230 records, 17 raw fields (expanded to 24 engineered fields)
- **Coverage:** 49 state/territory codes, model years 1999–2025
- The data is heavily weighted toward Washington State, particularly the Puget Sound region.

## Method

### 1. Power Query cleaning and feature engineering
- Promoted headers, enforced data types, profiled the **whole** dataset (not just the top 1,000 rows).
- Cleaned text, trimmed whitespace, and replaced nulls in categorical fields with `Unknown`.
- Added six engineered columns:

| Column | Purpose |
|--------|---------|
| `EV_Type_Short` | Shortens vehicle type to `BEV` / `PHEV` for cleaner labels and slicers |
| `Recorded_Range_Miles` | Turns unrecorded `0` range into null so averages are not distorted |
| `Range_Tier` | Short (<50 mi), Mid (50–199 mi), Long (200+ mi), Unrecorded |
| `MSRP_Status` | Flags the few records with a recorded base MSRP |
| `Longitude` / `Latitude` | Parsed from `POINT (lon lat)` text so map visuals work |
| `Primary_Electric_Utility` | First-listed utility, avoiding double counting of shared service areas |

### 2. Star-schema data model

```
Dim_Model_Year ──┐
                 │ 1:*
Dim_Geography ───┼──► Fact_EV_Registrations
                 │ 1:*
Dim_Vehicle ─────┘ 1:*
```

| Table | Type | Key |
|-------|------|-----|
| `Fact_EV_Registrations` | Fact | `Location_Key`, `Vehicle_Trim_Key`, `Model Year` |
| `Dim_Geography` | Dimension | `Location_Key` (state, county, city, postal code, tract, lat/long) |
| `Dim_Vehicle` | Dimension | `Vehicle_Trim_Key` (make, model, EV type, CAFV eligibility) |
| `Dim_Model_Year` | Dimension | `Model Year` (adoption era, year start date) |

All relationships are one-to-many with single-direction filtering, which avoids ambiguous filter paths.

### 3. DAX measures

| Measure | Definition |
|---------|-----------|
| Total Registered EVs | `COUNTROWS(Fact_EV_Registrations)` |
| BEV Count / PHEV Count | `CALCULATE([Total Registered EVs], Dim_Vehicle[EV_Type_Short] = "BEV"/"PHEV")` |
| BEV Share (%) / PHEV Share (%) | `DIVIDE([BEV Count], [Total Registered EVs], 0)` and the PHEV equivalent |
| Average Electric Range (Miles, > 0) | `AVERAGE(Fact_EV_Registrations[Recorded_Range_Miles])` |
| Unrecorded Range Share (%) | Share of records where `Recorded_Range_Miles` is blank |
| Model Year YoY Change (%) | Year-over-year growth using a `VAR` for the prior-year value |

## Dashboard pages

| Page | Focus | Answers |
|------|-------|---------|
| 1. **Executive Pulse** | KPI cards, BEV/PHEV by model year, top counties, range-tier donut | AQ1, AQ2, AQ4 |
| 2. **Segment and Geography** | Map, county scatter plot, top-10 utilities, state/county matrix | AQ2, AQ3, AQ5 |
| 3. **Trends and Diagnostics** | Range by model year, top makes, unrecorded-range audit | AQ1, AQ4 |
| 4. **Decisions and Action** | Priority county/utility table, top states, three recommendations | All |

_Add screenshots here, for example:_ `![Executive Pulse](images/page1_executive_pulse.png)`

## Key findings

- **Fleet size:** 232,230 registered EVs.
- **BEV share:** 79.26% overall (PHEV 20.74%).
- **Geographic concentration:** King County has about 117K EVs, followed by Snohomish (about 28K) and Pierce (about 19K). King and Snohomish are both above 81% BEV.
- **Average recorded range:** about 113.9 miles, using positive range records only.
- **Range data gap:** about 58.95% of records have no recorded range. The post-2020 dip in average range reflects missing data, not weaker batteries.
- **Makes:** Tesla leads with roughly 100K BEVs.
- **Utilities:** Puget Sound Energy and the Seattle/Tacoma utility areas carry the heaviest demand.

## Recommendations

1. **Geographic and utility focus:** review charging capacity in King, Snohomish and Pierce counties and the Puget Sound Energy, Seattle and Tacoma utility areas.
2. **Charging mix:** prioritise plug-in charging in high-BEV areas, using the roughly 114-mile average recorded range as a guide.
3. **Site and data audits:** check real charger availability before spending funds. Registrations are demand proxies, and more than half of range values are missing.

## Limitations

- Registrations are a **proxy** for charging demand, not measured charger usage.
- 58.95% of records lack a positive electric range, and only 3,277 records have a recorded MSRP.
- The data is concentrated in Washington State, so national conclusions should be drawn carefully.



## How to open the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download `EV_Demand_and_Charging_Analysis.pbix` using **Download raw file** on GitHub. Do not use "Download ZIP".
3. Open it in Power BI Desktop. If prompted, point the data source at your local copy of `Electric Vehicle Population Data.csv` under **Home > Transform data > Data source settings**.

## Team and contributions

| Member | Student No. | Contribution |
|--------|-------------|--------------|
| Rosamistica Ng’ang’a | 670699 | All Power Query work: profiling, cleaning, engineered columns, dimension and fact tables |
| Paul Kairo | 671936 | Problem framing and analytical questions; model loading and star-schema relationships |
| Collins Gichangi | 668983 | DAX measures and business logic |
| Adrian Kyuli | 672535 | Dashboard pages 1 and 2 (Executive Pulse, Segment and Geography) |
| Diana Maina | 667692 | Dashboard pages 3 and 4 (Trends and Diagnostics, Decisions and Action), final review and README |

_DSA 3050A · Semester/Year_
