## Urban Heat Around LA28 Olympic Facilities

## About
Los Angeles will host the 2028 Summer Olympic and Paralympic Games (LA28) in July and August, during peak summer heat. This repository uses Landsat surface temperature to find which permanent LA28 competition facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole on a clear summer day, and by how much.

**Highlights of the analysis:**
- Searching the Microsoft Planetary Computer STAC catalog for nearly cloud-free Landsat scenes and checking which ones cover every facility
- Converting Landsat Collection 2 surface temperature values to °C using scale and offset from the STAC metadata
- Clipping a raster to the Census urban area and computing average temperatures within 500 m of each facility
- Visualizing each facility's difference from the urban average with a bar chart and a map over a satellite basemap


## Repository Structure
```
LA28-Urban-Heat-Analysis
│   README.md
│   .gitignore
│   olympics-heat-analysis.ipynb   # Full analysis: data exploration, STAC search, raster processing, results, discussion
│   olympics-heat-analysis.html    # Rendered HTML version of the notebook
│
├── olympics-heat-analysis_files   # Figures and supporting files for the HTML version
│   ├── figure-html/
│   └── libs/
│
└── data                           # Not tracked by git (see Data section)
    ├── la28-facilities.csv
    └── tl_2026_us_uac20/          # Census urban area shapefile
```



## Data
- Landsat Collection 2 Level-2 (landsat-c2-l2, lwir11 surface temperature asset) is accessed directly in the notebook from the Microsoft Planetary Computer STAC catalog. No download is needed.
- 2026 TIGER/Line urban areas can be downloaded from the U.S. Census Bureau (Urban Areas, tl_2026_us_uac20.zip). Unzip it into data/tl_2026_us_uac20/.
- LA28 facilities (la28-facilities.csv) are provided in the EDS 220 course data directory. Place the file in data/.

The data/ folder is listed in .gitignore, so it needs to be created locally before running the notebook.

## References
- Galaz García, C. (2026). EDS 220: Working with Environmental Datasets [Course materials]. Bren School of Environmental Science & Management, UC Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/
- LA28. (2026). 2028 Olympic and Paralympic competition venues. Retrieved December 5, 2026, from https://la28.org/en/games-plan/venues.html
- U.S. Census Bureau. (2026). 2026 TIGER/Line Shapefiles: Urban Areas [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html
- U.S. Geological Survey. (2026). Landsat Collection 2 Level-2 Science Products [Data set]. Accessed via Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2
- UCLA Luskin Center for Innovation. (2025, July 16). UCLA teams up with USC and civic partners to cool the Los Angeles region. UCLA Newsroom. https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles
- Wikipedia. (2026). Venues of the 2028 Summer Olympics and Paralympics. Retrieved December 5, 2026, from https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics
