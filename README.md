# Project-6101
Veterans earnings compared to non veterans

DATS 6101 final project by Ciaran Canales. I compare the wages of post-9/11, pre-9/11, and both-era veterans to non-veterans of the same age in Virginia, using the 2024 ACS PUMS data from the Census Bureau.

## Files
- report.Rmd - the code and report
- report.html - the knitted report
- data/psam_p51.csv.gz - the Virginia PUMS person file (compressed, R reads it as is)

## How to run
1. Install these R packages:
   install.packages(c("dplyr", "survey", "ggplot2", "knitr", "rmarkdown", "tidyr"))
2. Download the repo and keep report.Rmd and the data folder together.
3. Open report.Rmd in RStudio and click Knit. It takes about a minute.

Data source: https://www.census.gov/programs-surveys/acs/microdata.html
