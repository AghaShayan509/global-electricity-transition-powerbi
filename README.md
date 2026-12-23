# Aurelia Energy | Global Electricity Atlas
**Power BI • real public energy data • desktop and phone layouts**

![Aurelia desktop design preview](Assets/01-atlas-desktop-preview.png)

*Design preview generated from actual source data; not a Power BI-rendered screenshot.*

## Purpose
Explore how the world's electricity system changes through time, compare national generation and renewable shares, and assess grid carbon intensity. The charcoal-and-brass interface combines native charts, interactive filters, maps and DAX-driven callouts.

| 2024 world snapshot | Value |
|---|---:|
| Electricity generation | 30,930.23 TWh |
| Renewable generation | 9,877.61 TWh |
| Renewable share | 31.94% |
| Carbon intensity | 471.08 gCO₂/kWh |
| National reporting coverage | 196 geographies |

## Report pages
- **Atlas:** annual metrics, generation mix, map and country leaders
- **Transition:** 2000–2025 electricity, wind, solar and intensity trends
- **Countries:** leaders, geographic analysis and national scorecard
- **Data model:** transparent source lineage, keys and relationships

![Transition design preview](Assets/02-transition-desktop-preview.png)
![Country intelligence design preview](Assets/03-countries-desktop-preview.png)

![Data model report page design preview](Assets/04-model-desktop-preview.png)

## Data model
![Dimensional model](Assets/model-diagram.png)

The semantic model contains a country dimension, time dimension, separate country-year and published world-year facts, and a disconnected snapshot-year selector. Reported blank values remain blank.

## Mobile layout
Native phone layouts on all report pages use the same visuals and DAX data model with mobile-specific positions; review in Power BI Desktop's Mobile layout.

![Mobile design preview](Assets/05-atlas-mobile-preview.png)

## Open the project
Extract or clone the full project. Open `AureliaEnergy.pbip` in current Power BI Desktop and refresh. The selected data snapshot is portable and embedded in Power Query, requiring no data connection credentials. Azure Maps may be controlled by your tenant's settings. Desktop refresh/render has not been tested on this Linux build environment.

**Validation:** Power BI report-authoring CLI reported 0 errors and 1 unreachable-schema warning; see [validation results](Documentation/validation.json). [Data-quality audit](Documentation/audit.json).

## Sources
Our World in Data's [legacy Energy dataset](https://github.com/owid/energy-data), obtained directly from the upstream publisher on 23 December 2026. Data uses [Ember Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/) (CC BY 4.0) and Energy Institute Statistical Review of World Energy (2025). Country and year observations, coverage, provenance, source dictionary and independent audit are provided in [Documentation](Documentation/README.md).

The design preview geographically uses public-domain Natural Earth boundaries. Raw datasets and derived data retain their source attribution. No private employer data or personal data is included.
