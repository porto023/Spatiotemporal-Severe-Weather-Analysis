# Spatiotemporal Severe Weather Analysis using NOAA Severe Weather Data Inventory (SWDI) Data

### Alaina Portoghese

This project was created as a final project for GEOG 8294. It showcases analysis of severe weather frequency and severity in the United States from 2000-2025. The script takes location and detail CSVs from NOAA's SWDI for multiple years and analyzes yearly spatiotemporal patterns at a county scale. 

## Overview

One of the effects of a changing climate is an increase in damaging severe weather events. These weather events have many downstream consequences, including detrimental health effects to humans and animals, and rapid changes to physical landscapes. As **[Ebi et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC9013542/)** explain, "risks from extreme weather and climate events arise from the intersection of the physical hazard (e.g., wind and rain), the extent of exposure to the hazard, the vulnerability of individuals and communities, and the capacity to prepare for, manage, and recover from extreme events."

#### Read more about severe weather and climate change:

* **[Extreme Weather and Climate Change: Population Health and Health System Implications](https://pmc.ncbi.nlm.nih.gov/articles/PMC9013542/)**
* **[Climate change increases risk of extreme rainfall following wildfire in the western United States](https://www.science.org/doi/10.1126/sciadv.abm0320)**
* **[The impact of climate change and extreme weather conditions on cardiovascular health and acute cardiovascular diseases](https://www.mdpi.com/2077-0383/13/3/759)**
* **[Influence of climate change and extreme weather events on an estuarine fish community](https://www.sciencedirect.com/science/article/pii/S0048969722012827?via%3Dihub)**

There is a plethora of raw data available in NOAA's SWDI spanning back a considerable number of years. However, this data can be difficult to parse when looking at the raw data tables. This project was born out of a desire to visualize that data in a digestible way by performing spatiotemporal analyses to identify spatial and temporal trends. 

#### Problem Statement:

As the climate changes, it can be complicated to visualize how and where changes that affect the natural/built environment and human lives are occurring. By analyzing the frequency of severe weather events and visualizing where they are taking place year by year, there is potential to identify and visualize patterns which would otherwise be difficult to pick out. 

## Methodology

#### Data:

The data used for this project included **[2020 census county boundaries](https://services.arcgis.com/P3ePLMYs2RVChkJx/ArcGIS/rest/services/USA_Census_Counties/FeatureServer)** and storm event location & detail CSVs downloaded from **[NOAA's SWDI](https://www.ncei.noaa.gov/maps/swdi/)**. Examining the data, the best and most complete SWDI data seems to begin in 1996. With this in mind (considering that this project was initiated Fall 2026, so 2026 would have still been incomplete), only data from 2000 to 2025 were used in the analysis. Sample pre-downloaded SWDI data tables for 2024 & 2025 are available in the "sample_data" folder. Note that these files are compressed due to file size and must be decompressed prior to being used in the script. 

#### Procedure:

The script was created for use as a notebook within an ArcGIS Pro project. The project should have a map open prior to running the script. If the entire script is run, it will result in:

* A map feature layer containing storm data aggregated into county geometry for all years. This layer can be using time to show the data one year at a time in a ArcGIS Pro timeline animation.
* Map feature layers showing county-by-county trends of storm frequency, total monetary cost, and total fatalities resulting from severe storm events.
* Map feature layers showing emerging hotspot analyses of storm frequency, total cost, and total fatalities.
* Map feature layers showing time series clustering of storm frequency, total cost, and total fatalities.
* A space-time cube NetCDF file containing spatiotemporal data for all years (located in workspace folder)

Intermediate data is kept and can be located in the user-specified geodatabase if data examination is preferred. 

Initially, the storm location data for all years are loaded into the map as points. Then the county data is pulled into the project from Living Atlas. Once all location and county data is in the project, the storm data years are iterated through one by one to fully produce a unique county layer with compiled county storm data for one year at a time. Once county storm data is produced for all years, those layers are merged into one large feature layer, which is then used to create a space-time cube. Finally, the resulting cube is used for county trend analysis, emerging hotspot analysis, and time series clustering data for storm frequency, total cost, and total fatalities. 

#### Flow Diagram:

![Flow diagram image](/assets/flow_chart.png)

## Results

When analyzing the data from 2000 to 2025, the analyses produced a range of results, some of which were very interesting, and some less so. Overall, it seemed like the clustering analyses struggled with the cost and fatality data. At a glance (based on the raw data animations), these appear to be much less clustered than the frequency to begin with, so it would stand to reason that the clustering algorithms may not produce compelling results with those data.

#### Raw data visualization:

The raw county data shows a simple series of maps for each variable. Although there were some outliers which posed challenges for effectively visualizing the data, the frequency and cost maps show some promising patterns when examined at the surface level.

*In these visualizations, the total data from all years combined have been classified using quantiles.*

##### Frequency:

![Raw county frequency data gif](/assets/frequency.gif)

##### Yearly Cost:

![Raw county cost data gif](/assets/cost.gif)

##### Yearly fatalities:

![Raw county fatality data gif](/assets/fatalities.gif)

#### Trend Analysis:

These maps show each county's individual trends without considering neighbors or clusters. This allows for visualization of very specific trends which may be hidden by other analyses.

![Frequency trend analysis](/assets/trends_frequency.jpg)

![Cost trend analysis](/assets/trends_cost.jpg)

![Fatality Trend analysis](/assets/trends_fatalities.jpg)

#### Emerging Hotspot Analysis:

The emerging frequency hotspot map is very interesting, generally showing various cold spots over the western United States, but hot spots along the central east coast. However, the cost and fatality emerging hotspot maps are fairly lackluster, with very limited hot and cold spots of any kind.

![Frequency hotspot analysis](/assets/eha_freq.jpg)

![Cost hotspot analysis](/assets/eha_cost.jpg)

![Fatality hotspot analysis](/assets/eha_fatalities.jpg)

#### Time Series Clustering:

It could be argued that this analysis does not need to be included, considering how limited the results turned out. The analysis should cluster counties based on similar spatiotemporal patterns over time, but it seems that there were very few patterns to match.

![Frequency time series clustering](/assets/tsc_freq.jpg)

![Cost time series clustering](/assets/tsc_cost.jpg)

![Fatality time series clustering](/assets/tsc_fatalities.jpg)

## Limitations

Limitations for this project include:

* Incomplete data - because the data has been compiled from various sources, there are some spatial and spatiotemporal data holes across certain parts of the dataset which likely caused some error in the analyses.
* The dataset does not include wildfires - this makes sense, but because of climate differences across the country, it could be beneficial to add information about wildfire and its effects.
* Spatial error - the dataset marks each storm event as a single point. However, storm events may cover large swaths of land, so point locations do not tell the whole story.
* Temporal limitations - although the temporal coverage of the dataset is impressive, from a climatological standpoint, 26 years is quite short. Because of this, patterns could be difficult to identify.

## Next Steps

* Normalizing the cost (with amount of crop/infrastructure present) and fatality data (with population) to potentially produce more meaningful results.
* Consider other parameters for the temporal space-time cube analyses to optimize and compare results.

## Final Thoughts

While some of the analyses performed did not yield very interesting results, the emerging hotspot frequency map, the trend maps, and the raw county data animations provided fairly compelling visuals to show some of the spatiotemporal patterns which are difficult to discern from the raw data tables. Some of the less-clustered raw data made for flat, ineffective cluster analyses, but the overall trends are very interesting to look at on a county-by-county basis. 
