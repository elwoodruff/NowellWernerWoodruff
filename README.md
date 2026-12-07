# NowellWernerWoodruff
## ENV 712 project

**Team Name:** WoodruffWernerNowell

**Team Members:**
Ella Woodruff
Gwynn Nowell
Nick Werner

**Scope:**
Our project aims to look at the factors that impact the destruction, scale and speed of fires in California from variables such as cause and location. We want our project to be an accessable dashboard that has a target audience of non-academic residents of California to spread awareness of what actually leads to these fires.

# Data Access:
Data for this project was obtained from the California Department of Forestry and Fire Protection website. Both data sets were obtained from the available downled geodatabse and either utilized as shapefiles for geospatial analyses or converted to csv's for statistical analysis.

https://www.fire.ca.gov/


# Data dictionary:
## Fire 25
YEAR_: describes what year the fire occurred
d_AGENCY: who is responsible for the land/containing the fire
d_UNIT_ID: location of the fire
FIRE_NAME: name of fire
INC_NUM: unique coding for the specific incident
ALARM_DATE: what day the fire was discovered
CONT_DATE: what day the fire was contained
GIS_ACRES: area the fire covered (acres)
d_CAUSE: cause of the fire
d_OBJECTIVE: what is the objective of the fire management (wild fire suppression, controlled wildfire burn)
COMMENTS: comments about the fire
d_C_METHOD: containment method

## Rx Burn
YEAR_: year of the burn
d_AGENCY: who is responsible for the land/containing the fire
d_UNIT_ID: location of the fire
d_TREATMENT_TYPE: what type of burn was used for the prescribed burn
START_DATE: day fire started
END_DATE: day fire ended
GIS_ACRES: area the fire covered (acres)
d_PRE_CON_CLASS: metric describing how much an ecosystem has departed from its historical natural fire regime, measured prior to the prescribed burn
d_POST_CON_CLASS: metric describing how much an ecosystem has departed from its historical natural fire regime, measured following the prescribed burn
d_RX_CONSUM: how much fuel a prescibed burn consumed
TREATMENT_ID: unique ID for the prescribed burn treatment

# Final Scripts
## dataimport.ipynb
Data import script for initial df configuration and cleaning
## _quality.ipynb
Quality checks for fire and rxburn datasets
## spatialanalysis.ipynb
Geospatial analysis to compare rxburn to fire overlap.
## dataanalysis.ipynb
Project data analysis scripts, figure creation, and validity checks.

# Instructions for Recreating Analysis
Coding Environment Includes:
pandas, geopandas, seaborn, PathsLib, statsmodels, shiny
1. Mantain all folder and file structure
2. Run dataanalisis.ipynb, first clearing all outputs and running all cells
3. For geospatial anlysis (though unnecessary with included cleaned fire_rxbrun_25.csv), external download of fire25 and rxburn shapefiles is necessary. Then run spatialanalysis.ipynb

# Instructions for Opening Dashboard
1. Download the ZIP File with all of the data and the app in it
2. Unzip the file and be sure to keep everything formatted in the way it was 
3. Make sure you have the Shiny extension installed on VSCode
4. Open the file in VSCode and open the app.py file, from there just click the play button drop down that choose “Debug Shiny App”, it should pop up in a different window of VSCode and have two widgets with a dropdown and year selector each along with two figures with summary tables below 

# AI Use Log
**This log is for recording use of AI throughout the duration of the project.**
**Week 3**
- Monday 11/2/2026: Utilized Claude to vibe code template dashboard (html file currently in the scripts folder labeled dashboard_template.html).
- Friday 11/6/2026: Utilized Claude and inline Copilot assist to code geospatial/geopandas workflow to spatially join and temporally filter rxburn vs fire data sets
**Week 4**
-Monday 11/9/2026: Utilized Claude to debug shiny app code and improving layout once code was completed
**Week 5**
- Sunday 11/15/2026: Utilized Claude to assist with interactive map implementation to dashboard
- Monday 11/16/2026: Utilized Claude to help with deugging of spatial analysis issue finding that we filtered for perscribed burns after fires and to help build out code for specific statistical testing (chi-square, two-sided exact binomial, Welch t test)
-Tuesday 11/17/2026: Utilized Claude to improve labeling on the dashboard and debug issues with adding new figures to dashboard