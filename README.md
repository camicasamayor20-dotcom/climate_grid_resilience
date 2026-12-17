Extreme Weather and Power Outages Across U.S. Counties

Capstone project for the YSE Environmental Data Science Certificate.
Author: Camila Casamayor

**Project Description**

Climate-related hazards such as heavy precipitation and high winds can damage electric power infrastructure and leave customers without service. This project examines historical relationships between extreme weather and power outages, as a first step toward understanding infrastructure vulnerabilities and informing climate resilience and adaptation planning for electric grids.

The analysis focuses on matching electricity outage records with severe weather observations from 2014 to 2022.

**Research Questions**

What is the relationship between extreme weather conditions, such as heavy precipitation and high winds, and power outage frequency?

How does outage frequency vary across geographic areas and time periods experiencing different weather conditions?

If suitable data are available, are extreme weather conditions associated with unusually high utility repair or maintenance expenditures?

**Objectives**

Combine electricity outage records with severe weather event data for the same geographic areas and time periods (2014–2022).

Compare outage frequency during severe weather events with outage frequency during other periods.

Map and visualize the geographic and temporal distribution of outages and their relationship with extreme weather.

Identify areas where weather hazards and frequent outages coincide.

If suitable data are found, explore whether extreme weather is associated with higher utility repair or maintenance spending.

Build a foundation for future work connecting observed vulnerabilities with climate projections and utility adaptation planning.

**Scope**

Geography: Initially, the analysis considered the entire United States at the county level. During the initial data exploration, the scope was refined to focus on five states: California, Texas, Florida, New York, and Michigan.

Time period: 2014–2022, matching the coverage of the outage dataset.

Geographic resolution: County level, where data availability allows.

The selection of five states is intended to make the analysis more manageable while allowing for comparisons across different geographic and climatic conditions.

**Data**

EAGLE-I Recorded Electricity Outages (2014–2022)

Description: County-level estimates of customers without power at 15-minute intervals, including county identifiers (FIPS) and timestamps.

Source: EAGLE-I Recorded Electricity Outages 2014–2022

NOAA Storm Events Database

Description: Significant weather events, including storms, floods, and high winds, with event type, date, location, and reported impacts.

Source: NOAA Storm Events Database

EM-DAT International Disaster Database

Description: Major disasters, including floods, storms, and wildfires, with event type, location, date, impacts, and estimated economic damages. The annual cost data may be used in a later stage of the project to explore the economic impacts of climate-related disasters.

Source: EM-DAT International Disaster Database

**Project Progress and Scope Refinement**

Initial data cleaning and exploratory data analysis (EDA) were conducted using datasets covering the United States. During this process, it became clear that narrowing the geographical scope would make the analysis more manageable and allow for a more focused comparison across states.

The study will therefore focus on five states: California, Texas, Florida, New York, and Michigan.

A preliminary exploratory analysis was completed before this decision. The resulting plot was saved in the outputs/ folder and is retained as a record of the initial analysis. These results represent the exploratory work conducted before refining the study scope and are not part of the final state-specific analysis.

Another important finding during data exploration involved the NOAA Storm Events dataset. The CZ_TYPE variable identifies the type of geographic location associated with a weather event. Records with CZ_TYPE = "C" correspond to counties, while other values represent different geographic levels. This distinction makes it possible to filter county-level weather records and match them with the county-level electricity outage data, enabling a more granular analysis.

**Known Data Issues and Considerations**

*EM-DAT: The geographic resolution is too coarse for the intended county-level analysis. The location column may contain multiple states in a single record, making it difficult to match events with individual counties. However, the economic damage/cost data may still be useful for a supplementary analysis of annual disaster-related economic impacts.

*NOAA Storm Events: The CZ_TYPE variable must be used to identify county-level records before matching weather events with outage data.

*Geographic coverage: The final analysis will be limited to the five selected states, subject to data availability and consistency across datasets.

**Repository Structure**

climate_grid_resilience/
│
├── README.md
├── raw_data/       # Original datasets, never edited
├── scripts/        # Notebooks, numbered in execution order
├── clean_data/     # Cleaned datasets
├── metadata/       # Dataset metadata
├── outputs/        # Maps, plots, and tables
└── archive/        # Previous versions of files

**How to Run the Code**

All scripts are Google Colab notebooks written in R. Run them in numerical order

**Expected Results**

Maps and charts showing the geographic and temporal distribution of outages.

Comparisons of outage frequency during severe weather events versus other periods.

Identification of areas where weather hazards and frequent outages coincide.

Comparisons across the five selected states.

Potential supplementary analysis of annual economic damages associated with major disasters, using EM-DAT data.

**Status and Next Steps**

- [x] Set up the project folder and GitHub repository.
- [x] Download raw datasets (EAGLE-I, NOAA Storm Events, EM-DAT).
- [x] Complete initial data cleaning.
- ~~[x] Conduct preliminary exploratory data analysis using the initial U.S.-wide scope.~~
- [ ] Return to the data cleaning stage and filter datasets to California, Texas, Florida, New York, and Michigan.
- [ ] Identify and retain county-level NOAA weather records.
- [ ] Repeat exploratory data analysis using the refined geographical scope.
- [ ] Combine outage and weather datasets.
- [ ] Compare outage frequency during severe weather versus other periods.
- [ ] Assess the availability of utility repair and maintenance expenditure data (Research Question 3).
- [ ] Explore the potential use of EM-DAT annual economic damage data.

**AI Disclosure**

I used Claude Opus 5.5 as a writing aid to organize and edit the README. The research questions, dataset selection, research direction, and data cleaning decisions are my own.
