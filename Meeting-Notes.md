## 07-23-2024
- Data quality issues observed in NYCDOT 2022 data
  - Trip start timestamp copied from previous trip end.  Timestamps are also duplicated in the location records
  - Unlinked trips have all attributes copied except for purpose set to change-mode
  - Both issues appear pervasive and have been observed by multiple agencies
  - In the past, RSG has extrapolated trip departure times based on average speed.  This is necessary because there is frequently a "lag" before rMove identifies that a trip has started.
  - Both cases are pipeline processing issues.  Partners felt that these would be best addressed by the vendor.
  - It would be ideal to update task order language to articulate expectations for outcomes from vendors' data processing pipelines
- Tools for transit routing
  - travel model path builders
  - [R5](https://ipeagit.github.io/r5r) open source software in R and Python 
- Tools for reviewing survey data
  - Tableaux
  - Jupyter notebooks
  - R Shiny
  - Prospector survey visualizer
    - [Prospector](https://github.com/sfcta/prospector)
    - [Prospector documentation](https://github.com/sfcta/prospector/wiki)
    - [2023 Survey Visualizer source](https://github.com/sfcta/prospector/tree/master/prospector-frontend/src/survey2023)
- Survey data guide would be extremely useful
  - provide guidance on dealing with multiday vs singleday users, weekday vs weekends, and various associated weights
  - could be a logical extension of the data dictionary
  - has not previously been requested as a deliverable, but could be 

To do:
 - Circulate Prospector survey visualizer resources.

## 07-09-2024

- updates on setting up mailing list / drive
  - Joe set up mailing list (traveldiarysurvey@zephyrtransport.org) and [shared drive](https://drive.google.com/drive/u/0/folders/1rVsEmxxD1bkDhDdVGROR53Izt5kuRYcd) through Zephyr
- imputation standards discussion
  - Race and ethnicity allow text-based responses.  How should those be handled in imputation?
  - Tables 1 and 2 identify fields important for model estimation and data analysis, and segment them into fields that should and should not be imputed.  The reasons for the inclusion of these fields and how they ended up in each table should be described clearly in the document.
  - What about standards for inclusion/exclusion of participants based on the amount of non-response?  Should we be including people if we have to impute all their demographics?
  - Imputation confidence.  In what cases can this be assessed, and should confidence levels be included as fields in the data delivery?  Could be complicated, hard to interpret and implement, and may differ significantly based on imputation methods
- NYC DOT upcoming RFP
  - Seeking advisory (non-voting) reviewers for upcoming travel survey RFP.  Please contact Eliza if you're interested in participating
- Next steps / priorities

To do:
 - Please leave any additional comments/suggestions on the [imputation document](https://docs.google.com/document/d/1dqwl9Y2TuVAYjrw1Wc66DkVJHYyM_zlnzMntdnbpbqU/edit?usp=sharing).  DC will review and revise for next meeting
 - For discussion next meeting: data cleaning

## 06-25-2024

 - mailing list - joe will set up google drive ml through zephyr
 - share drive - joe will set up google drive with public / private subdirectories
 - imputation - will re-agendize next meeting.  
 - weighting 
   - 2019 and 2022 surveys
   - don't have current year ACS, use prior year ACS
   - used demographic and transportation-behavior targets
   - 2022 used 2021 ACS, had concerns about 2021 as too covid-influenced
   - RSG suggest cyclists and transit riders are more likely to participate in travel survey
   - Considered reweighting? Would be ideal to reweight to 2022 survey to 2022 ACS now that it's available.
   - NYC doesn't have reweighting in the contract, but plan to include as a future contract requirement
   - Weighted with and without and there were some differences, particularly around vehicle ownership and mode share
   - Weights for multiple waves of survey over time
   - discern change in behavior
   - use same weighting scheme across waves for consistency
   - MTC will share weighting code with NYC.  Intent is to make it public.
   - NYC survey has 3000-participant target.
     - fell a little short in 2022, so re-invited 2019 participants
     - way under ~2200 in 2024, re-inviting a few hundred 2019 participants
     - agencies have had different experiences in completion rates among reinvitees
     - In some ways this is like a convenience sample, but it's also different because of the original probabilistic selection
     - in the 80s/90s PSRC did a long-running panel survey
     - there are papers and dissertations that came out of this
     - Survey fatigue?
     - Comparisons of re-invites to fresh invites in the 2022 survey?
       - haven't done, but think this is a good idea.  
       - could also do an estimation using re-invite flag and see if it's significant
       - NYC will share findings at future meeting
   - alternative methods
     - MTC/SFCTA have not pursued CBO approaches due to methodological issues of convenience sampling
     - SANDAG has 20% of sample non-probabilistic and recruited through CBOs
     - Met council has had limited success with CBO based outreach
     - There are challenges with this, needs to be done carefully if at all
     - Consultants talked about convenience/panel sampling during RFP process.  Not a lot of info on best practices

## 06-11-2024

- Welcome to new NYDOT participants.  Discussed their agency role and use of survey data to track trends in travel behavior
- Conducted surveys in 2019 and 2022 each of ~3,000 households
- Encountered data quality issues similar to other agencies
- Walked through imputation standards doc
- Discussed completion standards.  Some agencies have defined completion standards but most don't.  These are generally not contract requirements.  Completion standards need to acknowledge the limitations of the knowledge of survey participants (i.e. a person might not know their household income) or willingness to respond (i.e. ~12% of respondents prefer not to answer race or ethnicity).
- Imputation should consider non-response bias
- Imputation methods may vary widely in terms of complexity and in terms of how well the methodology is established and accepted.  
- RAND reportedly had success with race and ethnicity imputation
- Would be good to collect resources on imputation methods and standards to inform our evaluation of methods used by survey vendors
- Discussed the need to have platform for sharing documents (that should allow for non-public docs) and a group mailing list
- MTC could host docs with Box, or Zephyr with Drive.  Zephyr could set up and manage mailing list.  

Next meeting's agenda:
 - Mailing list
 - Document sharing
 - Imputation standards

## 05-28-2024
### New stuff
 - PSRC is working on tools for on-the-fly data review and manual recoding
 - MTC is working on tools for map matching

### Basic processing
 - It's important to do weighting at the end, because if weighting is done first then data gets dropped in subsequent processing, now the weights don't match their target totals any more
 - We have certain requirements in the modeling context that may be relaxed when we develop survey-based data products for other uses.  For example, concurrent days for household activity scheduling, complete tours, days starting and ending at home, dropping out-of-region travel.  
 - Multi-day data informs how processing is done because, in part, it provides more information about overnight, non-home activities

### Imputation
 - Largely done by vendor.  Would benefit from increased transparency
 - Imputation of demographics, modes, purposes is common, may be done for almost any part of survey data.  
 - PSRC does some of their own imputation.  MTC also did some work on imputation with the CHTS 2012 and may still have useful processes (in SAS).
 - Methods might be heuristic or probabilistic.  There should be well-developed literature about imputation that includes quality assessment.
 - Need to know what is imputed, and what methods are used
 - Need the data structure to clearly identify what is imputed
 - Should there be an imputation quality report?
 - What is the goal of imputation?
 - Where does basic "cleaning" fit in?  Each processing step might have different requirements that leads to data being dropped, so this may run through all steps.  
 - We often need to re-join processed data back to original survey data for some analysis.  How should this be handled?  How should this be documented?

 
### Trip Linking
 - The purpose it to get complete end-to-end trips with access and egress handled consistently from raw survey data which may be linked, unlinked, or a mix of both.  
 - In rMove data, the initial data appears to be unlinked but not clear whether this is uniform, or consistent with past data.
 - Most commonly this is done for transit to uniformly hand access, egress, and transfer
 - But drive trips may have access/egress through a parking lot separate from the ultimate origin/destination.  Bikes (especially bikeshare) can also have access/egress components.  How is this handled in model-oriented survey data?  What about other analyses?

### To do:
 - DC to write up document describing for survey vendor requirements for survey imputation including: identifying what is imputed and what methods are used, structuring data to clearly identify what is imputed, scripts used, and documentation of outcomes (including quality assessment if appropriate)

## 04-16-2024

* In attendance MTC, Met Council, SFCTA, PSRC: Shimon, Flavia, Lisa, Jonathan, Joe, Drew, Chun Ho, Suzanne, Brian, Brice

* Shimon described updates to Wiki that are intended: TNC imputation and weighting scripts repo along with accompanying memos

* Drew provided detail about SFCTA's process/products from TNC Survey, including model estimation work. Estimation might be done decennially, could recalibrate work-at-home shares, etc. post-pandemic, market research on TDM strategies. Weight adjustments are done for day of week, etc. Up to 25% of trips are dropped, weights need to be updated in such processes. A "naive" weight correction approach was used last time. 

* A lot of discussion about bias in data reporting. Likely that a lot of people with complicated travel patterns are more likely to be thrown out than individuals/households with simpler travel patterns.

* Proposal to document projects where we're intending to apply the data - on the wiki. 

* Identifying tasks for this pipeline (on the wiki) might also be helpful.

* Developing best practice ideas for good imputation is a goal. 

* Brian suggests a page on the Wiki about tasks/themes by agency of ideas we want to explore, answer, etc. Could be one page with three columns for buckets - task level, project level, high-level research questions, wish list (fourth column)? Could be "gold standard" inclusive, but not essential. Write something down for iteration, discussion, 

* Drew nominated as project facilitator. 
    
* Suzanne and Brian discussed their presentation on work-at-home data. Concerns about having comparable numerators and denominators. Are data comparable? A lot of background discussion was required. Metadata for each chart will be useful. ACS data is hard to weave into these questions, in terms of assuring comparability. 

## 03-20-2024

In attendance MTC, Met Council, SFCTA, PSRC
Shimon, Flavia, Lisa, Jonathan, Drew, Chun Ho, Suzanne, Brian, Brice

**Outcome** - 

by weekly meeting for better collaboration on our similar products

**PSRC**

* some topic agency priorities for - race, ethnicity, safety, demographics
* best practice gathering, standards for data reliability, e.g. sample size appropriate for summarization
* suggests taking a tool inventory

**Met Council**

* need to defining the deliverables, modeling dataset, planning dataset

* data standardization
* Standardized Instrument with a public spec (Met Council and SFCTA said this)
* Standardization of Evolving Demographic Categorization, Census is not enough for our agencies

* integrity of the time field


**MTC**

* Need for process transparency for survey work
* open source processes desired
* expanded data uses and equity implications
* Best practices for data imputation
* Best practices for when to drop survey records

**SFCTA**
* Need for error checking, data integrity
* has a data cleaning visualization tool, trip traces
* Weighting should be public
* More transparency on cleaning