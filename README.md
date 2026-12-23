# Global Electricity & Energy

**Power BI • source-backed global power analysis • desktop and phone layouts**

![Premium Atlas design preview](Assets/01-atlas-desktop-preview.png)

*Source-backed design preview, not a Power BI-rendered screenshot. Data and native report are included.*

## Business questions
How much electricity is generated, where does it come from, and how is the energy mix changing? Compare national producers and examine renewable shares, grid intensity and annual movements.

### 2024 world snapshot
| Metric | Value |
|---|---:|
| Generation | 30,930.23 TWh |
| Renewable generation | 9,877.61 TWh |
| Renewable share | 31.94% |
| Grid intensity | 471.08 gCO₂/kWh |
| Reporting national geographies | 196 |

## Report
- **Atlas:** DAX radial gauge with 120 tick marks, live callouts, metric switch, Azure Maps and ranked country leaders.
- **Transition:** native line charts with fuel mix, wind/solar and grid intensity trends.
- **Countries:** native country ranking, clickable map and country comparison table.
- **Data model:** source lineage and dimensional relationships.
- **Country detail:** hidden drillthrough page, reached from a selected country in a map or table.

![Transition design preview](Assets/02-transition-desktop-preview.png)
![Country intelligence design preview](Assets/03-countries-desktop-preview.png)

![Country detail design preview](Assets/05-country-detail-desktop-preview.png)

## Semantic model
![Dimensional model](Assets/model-diagram.png)

[Data model page preview](Assets/04-model-desktop-preview.png)

Country-year and published world-year facts; single-direction relationships from Country and Year. Snapshot year and Trend metric are disconnected selectors. Blank source observations remain blank.

## Mobile
![Atlas mobile design preview](Assets/06-atlas-mobile-preview.png)

Additional phone previews: [Transition](Assets/07-transition-mobile-preview.png) · [Countries](Assets/08-countries-mobile-preview.png) · [Data model](Assets/09-model-mobile-preview.png) · [Country detail](Assets/10-detail-mobile-preview.png).

Five native report pages contain phone-specific placements. Same semantic model, slicers, charts, SVG measures, and country drillthrough page.

## Open
Extract or clone the full project. Open the `.pbip` project in current Power BI Desktop, then Refresh. Embedded compressed CSV snapshot requires no external credentials. Azure Maps may be controlled by tenant settings and requires internet. Use View → Mobile layout to review phone pages. This Linux build was schema-checked; actual Desktop rendering and runtime interactivity remain to be verified on Windows before publishing.

## Data and validation
The source is [Our World in Data's legacy energy dataset](https://github.com/owid/energy-data/), retrieved from the publisher on 23 December 2026; Ember and Energy Institute electricity sources are credited. Default report snapshot 2024; 2025 national reporting coverage is incomplete. See [source codebook and reproducibility notes](Documentation/README.md), embedded snapshot audit and report validation for details. Natural Earth geographic boundaries are used in the design preview only.
