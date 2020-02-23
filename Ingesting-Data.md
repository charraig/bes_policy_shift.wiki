There are a few ways to get the data that you need to run this analysis pipeline end-to-end, detailed below. Each method assumes you are using the BES Election Survey, Panel Data, Combined Waves, including open-ended questions STATA data set found (here)[https://www.britishelectionstudy.com/data-objects/panel-study-data/].

1. If you want Waves 1-16, down-selected to only those respondents who live in England AND responded to the panel of left-right questions in the wave groups surrounding the 2015 general election, and with only the following columns:
    * id
1. For anything else, download the raw dataset from the link above, and modify `ingest_data.R` and/or `config.R`:
    * `ingest_data.R` to modify the row-level filters applied
    * `config.R` to modify the selected columns (and how to process them -- see Cleaning Data wiki page)