Welcome to the bes_policy_shift wiki!

## Project Overview
We seek to examine how acceptance and resistance to elite-level changes in political discourse regarding redistributive policies are affected by personal material interest, focusing on the general election in May 2015 and the subsequent election of Jeremy Corbyn to leader of the Labour Party in September 2015. We will be using the British Election Study (BES) data, found [here](https://www.britishelectionstudy.com/data-objects/panel-study-data/).

For the desired analysis, we seek questions from the survey that capture the following topics:

  * Age
  * Gender
  * Social class (service, intermediate, self-employed, lower sales service, technicians, or manual workers)
  * Housing status (mortgage, social, rented, or owner)
  * Education level (primary or still student, low secondary-vocational, high secondary-vocational, higher vocational, or tertiary degree)
  * Income level
  * Objective level of financial hardship
     * Increase or decrease of 25% of previous income
     * Losing or finding a job
  * Subjective level of financial hardship
     * Reported job security
     * Evaluation of financial security
  * Placement on the "left-right" spectrum (outcome variable)

Therefore, we went through and identified any variables that might apply to one of the topics above. See the spreadsheet in the docs folder (`docs/bes_variables.xlsx`) for more details.

## Dataset Overview

The BES survey data was conducted in waves (16 waves as of June 2019). Some notable waves are:

  * Wave 1: Feb - March 2014
  * Wave 5: Conducted immediately prior to the May 7, 2015 general election
  * Wave 6: Conducted immediately after the May 7, 2015 general election (but before Corbyn was elected the Labour Party leader in September 2015)
  * Wave 7: Conducted in April and May 2016 after Corbyn had been the Labour Party leader for 8 - 9 months.
  * Wave 16: May - June 2019

The data is structured so that there is one row per respondent. The "wave" (e.g. `wave1`, `wave2`, etc.) columns are binary and indicate whether or not the respondent was surveyed in that wave. Columns containing question responses are generally structured with sets of waves, such as `lr1W1W2W3W4W5`. In the given example, this column name indicates that the respondent was asked the "lr1" question in the earliest of the listed waves in which they were surveyed. Then, of course, there would be other columns for the "lr1" question for later waves, e.g. `lr1W6`. 

> ✅ Moving forward, we will use the following terminology:
> * __Item__: The question asked, regardless of wave. Example: "lr1" is an item asked in various waves.
> * __Wave__: A single wave, e.g. Wave 1.
> * __Wave Cluster__: The wave grouping attached to an item, e.g. "W1W2W3W4W5".
> * __Item Cluster__: A specific item and wave cluster, e.g. "lr1W1W2W3W4W5".
> * __Item Group__: The group of all item clusters for an item, e.g. [`lr1W1W2W3W4W5`, `lr1W6`, ...].
> * __Variable__: Generic name for a column in a data set.

There are, however, some variable names that don't follow this structure clearly. In particular, some variable names use underscore wave notation, e.g. `educationW1_W6`. To avoid confusion, we require that all variable names strictly follow the traditional "long" variable name notation, with each wave in which the question was asked explicitly included. See [Configuration](https://github.com/charraig/bes_policy_shift/wiki/2.-Configuration) for more details.

## Repo Overview
The repo is constructed with the following directories:
* `src`: all the project code resides here
* `data`: will need to be added after cloning the repo locally, where the BES dta file should go. Also acts as the cache.
* `docs`: project documentation, including the variable workbook (`bes_variables.xlsx`) and the survey codebook.
