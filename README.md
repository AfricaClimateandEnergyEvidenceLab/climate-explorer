# ACEEL climate activity explorer

A free, interactive page that shows which activities release greenhouse gases in each African country. Demo version.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://aceelafrica.blogspot.com/). Contact: aceel.info@gmail.com

## Files

- `index.html`: the whole page
- `data.csv`: the figures used, one row per country
- `preview.png`: picture for the website

## Data sources

- Activities, totals, per-person figures and first land estimate: EDGAR_2026_GHG, © European Union, European Commission, Joint Research Centre, CC BY 4.0. https://edgar.jrc.ec.europa.eu/report_2026
- Second land estimate: Global Carbon Budget, through Our World in Data, CC BY 4.0. https://github.com/owid/co2-data
- Climate vulnerability: ND-GAIN Country Index, University of Notre Dame. https://gain-new.crc.nd.edu/ranking/vulnerability

## Changes made to the data

Greenhouse gases were added together for each activity. Activity names were simplified. Land figures are averages for 2021 to 2025. Sudan and South Sudan are combined, as in EDGAR.

## Limits

These are estimates and can differ from national reports. The sliders are simple arithmetic and leave out cost, time and links between activities.
