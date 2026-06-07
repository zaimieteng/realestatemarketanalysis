# Singapore Real Estate Market Analysis

Database and exploratory analysis of Singapore's HDB and private
property market from 1990 to 2022, examining price trends over time,
regional price differences by district, and HDB flat type fluctuations.

## Problem Statement
Singapore's real estate market is globally recognised for its stability,
but property prices vary significantly across regions and property types.
This project investigates price trends for HDB and private properties,
regional differences across 28 postal districts, and which flat types
show the most price volatility.

## Key Findings
- Both HDB and private property price indexes have risen over time,
  with notable dips during the 1997 Asian Financial Crisis and the
  2008 Subprime Crisis
- Government cooling measures (ABSD, LTV, TDSR) have been effective
  in stabilising the market
- Central/South districts have the highest prices — District 6 averages
  SGD $32,983 per sqm for private properties; District 2 leads HDB
  at $7,838 per sqm
- Multi-Generation HDB units experienced the most price fluctuation,
  especially post-COVID due to increased demand for larger home spaces
- 3 and 4-room flats are the most popular HDB unit types

## Tools Used
MySQL</br>
R — RMySQL, ggplot2 </br>
Tableau </br>
Excel — VLOOKUP

## Methodology
1. Retrieved 5 datasets from data.gov.sg and ura.gov.sg
2. Pre-processed data in Excel — added postal district attribute to
   private property dataset using VLOOKUP
3. Stored and queried data using MySQL with a local database server
4. Connected MySQL to RStudio for analysis and Tableau for visualisation
5. Built a custom polygon map in CBI Studio for district-level heat maps

## Data Sources
All datasets sourced from official Singapore government portals:
- [HDB Property Information](https://data.gov.sg)
- [HDB Resale Price Index](https://data.gov.sg)
- [Resale Flat Prices](https://data.gov.sg)
- [URA Private Property Transactions](https://www.ura.gov.sg)
- [Private Property Price Index](https://beta.data.gov.sg/collections/1818/view)
