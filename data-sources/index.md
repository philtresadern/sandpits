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

# UK Benefits / Social Security Claims – Data Sources

A curated list of publicly available data sources for UK benefits and social security claims research (Universal Credit, State Pension, disability benefits, tax credits, and related welfare statistics). Access type notation is the same as above.

## Official UK Statistics Bodies

### [DWP Stat-Xplore](https://stat-xplore.dwp.gov.uk/webapi/jsf/login.xhtml)
The Department for Work and Pensions' interactive data exploration tool for benefit claims and caseload statistics, covering Universal Credit, State Pension, PIP, Attendance Allowance, Carer's Allowance, Housing Benefit and more, broken down by geography, age, sex and other characteristics.
**Access:** Both (interactive web download plus a free [Open Data API](https://stat-xplore.dwp.gov.uk/webapi/online-help/Open-Data-API.html) — JSON REST, requires a free API key; R client available via [`dwpstat`](https://github.com/evanodell/dwpstat))

### [DWP benefit statistics (GOV.UK collection)](https://www.gov.uk/government/collections/dwp-statistical-summaries)
GOV.UK's collection of official DWP statistical summaries and releases, including monthly/quarterly benefit statistics (e.g. "DWP benefits statistics"), housing benefit caseload statistics, and benefit cap statistics.
**Access:** Table/Database download (CSV/XLSX/ODS)

### [Claimant Count (CLA01) – ONS](https://www.ons.gov.uk/employmentandlabourmarket/peoplenotinwork/outofworkbenefits/datasets/claimantcountcla01/current)
Monthly count of people claiming benefits principally for the reason of being unemployed (Jobseeker's Allowance plus out-of-work Universal Credit claimants), published by ONS using DWP administrative data.
**Access:** Table/Database download (CSV/XLSX)

### [Claimant Count – Nomis](https://www.nomisweb.co.uk/sources/cc)
Local authority, parliamentary constituency and ward-level claimant count data, updated monthly, sourced from DWP administrative systems via the ONS/Nomis partnership.
**Access:** Both (download and API — see main Nomis API above)

### [Social Security Scotland – Statistics](https://www.socialsecurity.gov.scot/about-statistics)
Official statistics and management information on devolved Scottish benefits (e.g. Scottish Child Payment, Adult Disability Payment, Pension Age Disability Payment, Scottish Welfare Fund), published quarterly.
**Access:** Table/Database download (CSV/XLSX via [gov.scot publications](https://www.gov.scot/collections/social-security-scotland-stats-publications/))

### [NISRA – Claimant Count](https://www.nisra.gov.uk/statistics/work-pay-and-benefits/claimant-count)
Northern Ireland–specific claimant count statistics, published monthly by the Northern Ireland Statistics and Research Agency.
**Access:** Table/Database download

## Tax Credits & HMRC

### [HMRC statistics (GOV.UK)](https://www.gov.uk/government/organisations/hm-revenue-customs/about/statistics)
HMRC's official statistics hub, including Child Benefit, Child and Working Tax Credits statistics, and other benefit/credit administrative data collected by HMRC.
**Access:** Table/Database download (CSV/XLSX)

### [data.gov.uk – Tax Credits: Net payments](https://www.data.gov.uk/dataset/f3ecb942-7483-4b18-b86a-dd6fd63d2b94/tax_credits-net_payments)
Historical monthly/annual records of tax credit net payments, hosted on the UK's central open data portal.
**Access:** Table/Database download

### [HMRC Datalab datasets: Tax credits](https://www.gov.uk/guidance/tax-credits-dataset)
Detailed administrative tax credit award data (2008/09–2013/14) available to approved researchers via HMRC's secure Datalab environment; not open download, but documents dataset structure and access process.
**Access:** Table/Database download (restricted — requires accreditation/secure environment access)

## Survey & Microdata Sources

### [Family Resources Survey (FRS) – GOV.UK](https://www.gov.uk/government/statistics/family-resources-survey-financial-year-2024-to-2025/family-resources-survey-financial-year-2024-to-2025)
An annual continuous household survey collecting detailed information on income, benefits receipt and household circumstances for a representative sample of UK households; underpins DWP policy analysis and the Households Below Average Income (HBAI) series. Recent releases incorporate linked DWP administrative benefits data to reduce under-reporting.
**Access:** Table/Database download (summary tables on GOV.UK; full microdata via UK Data Service, registration required)

### [Households Below Average Income (HBAI) – GOV.UK](https://www.gov.uk/government/statistics/households-below-average-income-for-financial-years-ending-1995-to-2025/households-below-average-income-an-analysis-of-the-uk-income-distribution-fye-1995-to-fye-2025)
Annual analysis of the UK income distribution derived from the FRS, including the proportion of households/individuals receiving income-related benefits, published back to financial year ending 1995. Also explorable via [Stat-Xplore](https://www.gov.uk/government/publications/households-below-average-income-statistics-on-stat-xplore-user-guide/households-below-average-income-statistics-on-stat-xplore-user-guide).
**Access:** Both (download plus Stat-Xplore API)

### [UK Data Service – Family Resources Survey series](https://ukdataservice.ac.uk/)
Full FRS microdata (individual and benefit-unit level), including HBAI back series, available for research use.
**Access:** Table/Database download (registration required)

## Summary Table

| Source | Coverage | Download | API |
|---|---|---|---|
| [DWP Stat-Xplore](https://stat-xplore.dwp.gov.uk/webapi/jsf/login.xhtml) | UK/GB, most DWP benefits | ✅ | ✅ (key required) |
| [DWP benefit statistics (GOV.UK)](https://www.gov.uk/government/collections/dwp-statistical-summaries) | UK/GB | ✅ | — |
| [Claimant Count (ONS, CLA01)](https://www.ons.gov.uk/employmentandlabourmarket/peoplenotinwork/outofworkbenefits/datasets/claimantcountcla01/current) | UK | ✅ | — |
| [Claimant Count (Nomis)](https://www.nomisweb.co.uk/sources/cc) | UK, down to LA/ward level | ✅ | ✅ |
| [Social Security Scotland Statistics](https://www.socialsecurity.gov.scot/about-statistics) | Scotland (devolved benefits) | ✅ | — |
| [NISRA Claimant Count](https://www.nisra.gov.uk/statistics/work-pay-and-benefits/claimant-count) | Northern Ireland | ✅ | — |
| [HMRC Statistics](https://www.gov.uk/government/organisations/hm-revenue-customs/about/statistics) | UK, tax credits/Child Benefit | ✅ | — |
| [data.gov.uk Tax Credits: Net payments](https://www.data.gov.uk/dataset/f3ecb942-7483-4b18-b86a-dd6fd63d2b94/tax_credits-net_payments) | UK | ✅ | — |
| [HMRC Datalab: Tax credits](https://www.gov.uk/guidance/tax-credits-dataset) | UK | ✅ (restricted) | — |
| [Family Resources Survey](https://www.gov.uk/government/statistics/family-resources-survey-financial-year-2024-to-2025/family-resources-survey-financial-year-2024-to-2025) | UK, household survey | ✅ | — |
| [Households Below Average Income](https://www.gov.uk/government/statistics/households-below-average-income-for-financial-years-ending-1995-to-2025/households-below-average-income-an-analysis-of-the-uk-income-distribution-fye-1995-to-fye-2025) | UK | ✅ | ✅ (via Stat-Xplore) |
| [UK Data Service FRS series](https://ukdataservice.ac.uk/) | UK, microdata | ✅ (registration) | — |

---

*Compiled 2026-07-22. Benefits/social security section added 2026-07-23. Data source availability and URLs may change over time — verify links before relying on them for production use.*
