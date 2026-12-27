# ACEEL climate activity explorer

A free, interactive page that shows which activities release greenhouse gases in each African country. Demo version.

Made by Francisca Zacharia John, founder of [ACEEL, the African Climate and Energy Evidence Lab](https://www.aceel.org/). Contact: aceel.info@gmail.com

## Files

- `index.html`: the whole page
- `data.csv`: the figures used, one row per country
- `policies.csv`: the policy list and national emissions targets, with sources
- `preview.png`: picture for the website

## Data sources

- Activities, totals, per-person figures and first land estimate: EDGAR_2026_GHG, © European Union, European Commission, Joint Research Centre, CC BY 4.0. https://edgar.jrc.ec.europa.eu/report_2026
- Second land estimate: Global Carbon Budget, through Our World in Data, CC BY 4.0. https://github.com/owid/co2-data
- Climate vulnerability: ND-GAIN Country Index, University of Notre Dame. https://gain-new.crc.nd.edu/ranking/vulnerability

- Promises: national climate plans sent to the UN and national energy plans, linked in `policies.csv`. The targets for Mozambique and Sierra Leone come from a published summary: https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1816888/full
- Electricity made in each country, by source: Our World in Data, from Ember and the Energy Institute, CC BY 4.0. https://github.com/owid/energy-data

## Changes made to the data

Greenhouse gases were added together for each activity. Activity names were simplified. Land figures are averages for 2021 to 2025. Sudan and South Sudan are combined, as in EDGAR.

## Limits

These are estimates and can differ from national reports. The sliders are simple arithmetic and leave out cost, time and links between activities.

The policy list isn't complete. Policies for transport, farming, forests, industry and waste cover all 54 countries, but we didn't add every measure in every plan. National targets cover all 54 too. The UN's list of active plans doesn't show Libya's 2026 plan. The column "Checked in the plan" shows which entries were read in the original document.

## Use and credit

© 2026 ACEEL.

You're free to use, share and change this tool for non-commercial purposes under the Creative Commons Attribution-NonCommercial 4.0 licence (CC BY-NC 4.0): https://creativecommons.org/licenses/by-nc/4.0/

For commercial use, write to aceel.info@gmail.com.

Please credit it like this, link to the licence, and say if you changed anything:

> ACEEL (2026). Climate Activity Explorer. www.aceel.org. CC BY-NC 4.0

This licence covers our own code, text and design. It doesn't cover the ACEEL name and logo. Data from other publishers keeps its own terms, listed under the data sources above. Don't suggest that ACEEL supports your work or your changes.
