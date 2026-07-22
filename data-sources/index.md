# UK Population Demographics – Data Sources

A curated list of publicly available data sources for UK population demographics research. For each source, an access type is noted:

- **Table/Database download** – data can be downloaded directly as files (CSV, XLSX, ZIP, etc.)
- **API** – data can be accessed programmatically
- **Both** – both download and API access are available

---

## Official UK Statistics Bodies

### [Office for National Statistics (ONS) – Population estimates](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates)
The primary source for national and subnational mid-year population estimates for the UK and its constituent countries, broken down by administrative area, age and sex. Includes components of population change, median age and population density. Historical UK population estimates are available back to 1971.
**Access:** Both (XLSX/CSV/ZIP downloads and API)

### [ONS – Population estimates time series dataset](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/populationestimatestimeseriesdataset)
A single dataset consolidating UK population estimates over time, from 1838 (UK total) and 1971 (detailed breakdowns) to the most recent mid-year estimate.
**Access:** Table/Database download (XLSX/CSV)

### [ONS Developer Hub](https://developer.ons.gov.uk/)
The ONS's developer portal providing documentation and guidance for accessing ONS statistical datasets programmatically, including population, economic and social data.
**Access:** API (no key required, open and unrestricted)

### [ONS API Catalogue listing (api.gov.uk)](https://www.api.gov.uk/ons/statistics/)
A catalogue entry describing the ONS statistics API, which allows filtering of datasets and retrieval of specific data points via HTTP.
**Access:** API

### [ONS – Population projections](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationprojections)
National population projections showing future population size and age/sex structure based on assumed fertility, mortality and migration trends. Includes methodology guides.
**Access:** Table/Database download (XLSX/CSV)

### [Nomis – Official Census and Labour Market Statistics](https://www.nomisweb.co.uk/)
A free service run by the University of Durham on behalf of the ONS, providing detailed UK population, census, employment and labour market data at national, regional, local authority and ward level. Includes current and historical census data, subnational population projections, and internal migration statistics.
**Access:** Both (web download interface and API — [API docs](https://www.nomisweb.co.uk/api/v01/help); R client available via the [`nomisr`](https://docs.ropensci.org/nomisr/) package)

### [UK Census Data (ONS portal)](https://www.ons.gov.uk/census/planningforcensus2021/ukcensusdata)
Portal describing access to results from the 2021/2022 UK censuses, covering England, Wales (2021, run by ONS), Northern Ireland (2021, run by NISRA) and Scotland (2022, run by NRS).
**Access:** Table/Database download

### [National Records of Scotland (NRS) – Scotland's Census](https://www.scotlandscensus.gov.uk/)
Scotland-specific census data (2022 census) and population/demography statistics, including annual population and household estimates for Scotland.
**Access:** Table/Database download

### [Northern Ireland Statistics and Research Agency (NISRA) – Census 2021](https://www.nisra.gov.uk/statistics/census-2021-background/uk-harmonisation)
Northern Ireland's 2021 census results and demographic/population statistics, including harmonised UK-wide comparisons.
**Access:** Table/Database download

### [Unified UK Census Data (2021/2) – Geographic Data Service](https://data.geods.ac.uk/dataset/unified-uk-census-data)
A harmonised, small-area dataset combining census data from all three UK census agencies (ONS for England & Wales, NRS for Scotland, NISRA for Northern Ireland) into a single comparable release.
**Access:** Table/Database download

### [Census-based statistics UK: 2021 – UK Data Service](https://statistics.ukdataservice.ac.uk/dataset/census-based-statistics-uk-2021)
UK-wide harmonised census statistics combining England, Wales and Northern Ireland 2021 totals with estimated equivalents for Scotland (2022 census).
**Access:** Table/Database download

---

## Cross-Government / Open Data Portals

### [data.gov.uk](https://www.data.gov.uk/)
The UK Government's central open data portal (CKAN-based), hosting 47,000+ datasets across government departments, including a dedicated [population estimates collection](https://www.data.gov.uk/collections/people/population-estimates).
**Access:** Both (direct downloads plus a REST/CKAN [API](https://guidance.data.gov.uk/get_data/api_documentation/) for dataset metadata and search)

### [awesome-gov-datasets (i-dot-ai)](https://github.com/i-dot-ai/awesome-gov-datasets)
A community-curated GitHub list of useful UK government datasets, useful as a jumping-off point for finding demographic and other official data.
**Access:** N/A (index/reference only, links to underlying sources)

---

## Survey & Microdata Sources

### [UK Data Service](https://ukdataservice.ac.uk/)
The UK's largest collection of economic, social and population research data, providing access (often requiring free registration) to survey microdata including the Labour Force Survey and Understanding Society.
**Access:** Table/Database download (registration required for most microdata)

### [Labour Force Survey (LFS) – UK Data Service catalogue](https://datacatalogue.ukdataservice.ac.uk/series/series/2000026)
A quarterly household survey providing detailed labour market and demographic data for the UK population, including household-level and longitudinal datasets.
**Access:** Table/Database download (registration required)

### [Understanding Society](https://www.understandingsociety.ac.uk/)
The UK Household Longitudinal Study, following around 40,000 households since 2009, capturing detailed demographic, social and biosocial data over time. Successor to the British Household Panel Survey (BHPS).
**Access:** Table/Database download (via UK Data Service, registration required)

---

## International Sources (UK Data Included)

### [World Bank Open Data – Population, total (UK)](https://data.worldbank.org/indicator/SP.POP.TOTL?locations=GB)
World Bank's World Development Indicators database, including UK total population and related demographic indicators going back over 50 years. Bulk download (Excel/CSV) or API.
**Access:** Both (no API key required — e.g. `https://api.worldbank.org/v2/country/GB/indicator/SP.POP.TOTL`)

### [UN Population Division – Data Portal](https://population.un.org/dataportal/)
United Nations population estimates and projections, including UK-specific data, covering indicators such as total population, fertility, mortality and age structure.
**Access:** Both (UI download plus [Data Portal API](https://population.un.org/dataportalapi/index.html), no key required)

---

## Summary Table

| Source | Coverage | Download | API |
|---|---|---|---|
| [ONS Population Estimates](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates) | UK, national/subnational | ✅ | ✅ |
| [ONS Developer Hub](https://developer.ons.gov.uk/) | UK statistics (general) | — | ✅ |
| [ONS Population Projections](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationprojections) | UK, national | ✅ | — |
| [Nomis](https://www.nomisweb.co.uk/) | UK, down to ward/LA level | ✅ | ✅ |
| [UK Census Data (ONS)](https://www.ons.gov.uk/census/planningforcensus2021/ukcensusdata) | England & Wales (2021) | ✅ | — |
| [Scotland's Census (NRS)](https://www.scotlandscensus.gov.uk/) | Scotland (2022) | ✅ | — |
| [NISRA Census 2021](https://www.nisra.gov.uk/statistics/census-2021-background/uk-harmonisation) | Northern Ireland (2021) | ✅ | — |
| [Unified UK Census Data](https://data.geods.ac.uk/dataset/unified-uk-census-data) | Whole UK, small-area | ✅ | — |
| [Census-based statistics UK: 2021 (UK Data Service)](https://statistics.ukdataservice.ac.uk/dataset/census-based-statistics-uk-2021) | Whole UK | ✅ | — |
| [data.gov.uk](https://www.data.gov.uk/) | UK, all government data | ✅ | ✅ |
| [UK Data Service](https://ukdataservice.ac.uk/) | UK, survey microdata | ✅ | — |
| [Labour Force Survey](https://datacatalogue.ukdataservice.ac.uk/series/series/2000026) | UK, labour market/demographic | ✅ | — |
| [Understanding Society](https://www.understandingsociety.ac.uk/) | UK, household longitudinal | ✅ | — |
| [World Bank Open Data](https://data.worldbank.org/indicator/SP.POP.TOTL?locations=GB) | UK (part of global dataset) | ✅ | ✅ |
| [UN Population Division Data Portal](https://population.un.org/dataportal/) | UK (part of global dataset) | ✅ | ✅ |

---

*Compiled 2026-07-22. Data source availability and URLs may change over time — verify links before relying on them for production use.*
