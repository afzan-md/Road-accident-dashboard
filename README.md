# Road Accident Dashboard

An Excel-based interactive dashboard analyzing road accident and casualty
data across the UK (2019–2022), built on pivot tables/charts with
slicers for year, urban/rural area, weather, and wind conditions.

## Dashboard Preview

![Dashboard Screenshot](Accident_Dashboard.png)

## Purpose of the Project

Road safety agencies and analysts need a fast way to see where and how
accidents are happening — which road types, weather conditions, and
areas carry the highest casualty counts — so resources (signage,
patrols, road maintenance) can be prioritized accordingly. This
dashboard consolidates raw accident-level records into a single-page
report so patterns (e.g. accident severity by road surface, or the
year-over-year casualty trend) can be spotted at a glance, filtered
live by year, region, weather, and wind conditions.

## File

- `Road_Accident_Dashboard.xlsx` — Excel Workbook (Pivot Tables +
  Dashboard)

## Sheets

| Sheet | Description |
|---|---|
| **Dashboard** | Main interactive report — KPIs, charts, and slicers described below |
| **DataSet** | Raw accident-level records — Accident Severity, Accident Date, Year, Light Conditions, Number of Casualties, Number of Vehicles, Road Surface Conditions, Road Type, Urban/Rural Area, Weather Conditions, Wind Conditions, Vehicle Type |
| **KPI Calculation** | Supporting calculations behind the dashboard's KPI cards |

## Analysis / What the Dashboard Shows

- **Headline KPI**
  - **700,802** total number of casualties (2019–2021)

- **Casualties by severity**
  - **Fatal**: 13,628 (1.94%)
  - **Serious**: 102,391 (14.61%)
  - **Slight**: 584,783 (83.44%)
  - Shown as donut charts with severity share highlighted.

- **Car casualties** — **539,058** casualties involved cars, shown
  alongside the severity KPIs as a headline figure (76.92% of vehicle
  casualties, see vehicle breakdown below).

- **Total casualties by vehicle type** — Car (539,058) is by far the
  largest contributor, followed by Motorbike (60,101), HGV/Heavy Goods
  Vehicle (62,070), Bus (28,870), Tractor (2,214), and Pedal Cycle/Other
  (8,489).

- **CY vs PY casualties monthly trend** — Line chart comparing monthly
  casualty counts across 2019, 2020, and 2021, showing seasonal
  fluctuation month to month across the three years.

- **Casualties by road type** — Bar chart showing **Single carriageway**
  as the dominant road type (517,096 casualties), followed by **Dual
  carriageway** (114,960), **Roundabout** (43,401), **One way street**
  (12,672), **Slip road** (7,803), and **Unknown** (4,870).

- **Casualties by road surface** — Treemap comparing **Dry** vs **Wet**
  (and other/snow) surface conditions, with Dry conditions accounting
  for the majority of casualties.

- **Casualties by Urban/Rural area** — Donut chart splitting casualties
  between Urban and Rural areas.

- **Casualties by light condition** — Donut chart splitting casualties
  between **Daylight** and **Darkness**.

- **Year range filter (2019–2023)** — A timeline slider/selector lets
  you scope the whole dashboard to a specific year range (currently set
  to 2019–2021, since that's the range covered by the data).

- **Slicers** — Interactive filters for **Urban_or_Rural_Area**,
  **Weather_Conditions** (Fine, Fog, Other, Raining, Snowing), and
  **Wind_Conditions** (High Winds, Mist, No High Winds, Unknown) let you
  filter every chart and KPI on the dashboard simultaneously.

## Requirements

- Microsoft Excel (pivot tables, slicers, and a timeline filter used
  throughout).

## Usage

1. Download `Road_Accident_Dashboard.xlsx`
2. Open in Excel
3. Use the **slicers** (Urban/Rural, Weather, Wind Conditions) and the
   **year timeline** on the Dashboard sheet to filter all KPIs and
   charts to the segment you want to review

## License
