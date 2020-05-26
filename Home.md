Welcome to the bes_policy_shift wiki!

## Project Overview

We seek to examine how the ________ affected the general election in May 2015 and the subsequent election of Jeremy Corbyn to leader of the Labour Party in September 2015. We will be using the British Election Study (BES) data, found [here](https://www.britishelectionstudy.com/data-objects/panel-study-data/).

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

## Variable Overview
The data is structured so that there is one row per respondent. The "wave" (e.g. `wave1`, `wave2`, etc.) variables are binary and indicate whether or not the respondent was surveyed in that wave.

Response variables are generally structured in sets of waves, such as `lr1W1W2W3W4W5`. In the given example, this variable name indicates that the respondent was asked the "lr1" question in the earliest wave (1 through 5) in which they were surveyed. Then, of course, there would be other variables for the "lr1" question for later waves, e.g. `lr1W6`. 

> ✅ Moving forward, we will use the following terminology:
>  * __Item__: The question asked, regardless of wave. Example: "lr1" is an item asked in various waves.
>  * __Wave__: A single wave, e.g. Wave 1.
>  * __Wave Cluster__: The wave grouping attached to an item, e.g. "W1W2W3W4W5".
>  * __Item Cluster__ or __Variable__: A specific item and wave cluster, e.g. "lr1W1W2W3W4W5".
>  * __Item Group__: The group of all item clusters for an item, e.g. [`lr1W1W2W3W4W5`, `lr1W6`, ...].

There are, however, some variables that don't follow this structure clearly. The codebook states that (specifically for weight columns):

> To avoid increasingly long variable names, from wave 10 onwards we adopt a new naming convention, which covers the start and end waves of the cumulative weights (e.g. wt_full_W1_W13, which covers respondents who have taken all waves between wave 1 and wave 13).

This would indicate that a variable using this underscore notation would follow the same principle, e.g. `educationW1_W6` is essentially `educationW1W2W3W4W5W6`. However, there are also separate `educationW2`, `educationW3`, `educationW4`, and `educationW6` variables. So, during cleaning, we require that all variable names strictly follow the "long" variable name notation, with each wave in which the question was asked explicitly included. There are two obvious scenarios for this underscore notation, that it encompasses all waves between or it does not. To rename variables according to those scenarios:

  1. If the "education" item was actually asked in all waves 1 through 6, `educationW1_W6` will need to be renamed to `educationW1W2W3W4W5W6` prior to processing. __NOTE__: `educationW1W2W3W4W5W6` would conflict with the separate `educationW2`, `educationW3`, `educationW4`, and `educationW6` variables, causing an error during processing. This is a real scenario with the Combined Wave16 dataset, so `educationW1_W6` is renamed `educationW1W5` for successful processing in the default configuration.
  2. If the "education" item was asked in wave 1 and then not asked again until wave 6, then `educationW1_W6` will need to be renamed to `educationW1W6` prior to processing. __NOTE__: `educationW1W6` would also conflict with the separate `educationW6` variable, causing an error during processing, but scenario #1 is used in the default configuration.

Finally, note that all variables with the prefix "profile_" come from the YouGov information, which according to the codebook:

> Profile variables (those with the prefix "profile_") are collected at intervals determined by YouGov and therefore should not be assumed to be measured at the time of a wave. Profile information with a wave identifier attached indicates that the profile data was the most up to date available at the time of that survey.

We also wanted continuous time rather than wave categories, so we mapped the waves to the actual time frame of when the surveys were conducted, using the middle of the time frame given by the codebook. See `src/config/wave-recoding.csv` for the mapping.

Some variables from similar item groups were coalesced to ensure we had as complete of data as possible. Also, the dataset was filtered down to respondents of working age, living in England, and having responded to all wave groups since the wave 1. To modify these filters, see [Ingesting Data](https://github.com/charraig/bes_policy_shift/wiki/2.-Ingesting-Data).
