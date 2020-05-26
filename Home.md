Welcome to the bes_policy_shift wiki!

## Project Overview

We seek to examine how the ________ affected the general election in May 2015 and the subsequent election of Jeremy Corbyn to leader of the Labour Party in September 2015. 

For the desired analysis, we seek questions that capture the following topics:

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

The data is structured so that there is one row per respondent. The "wave" (e.g. `wave1`, `wave2`, etc.) variables are binary and indicate whether or not the respondent was surveyed in that wave. 
