# 07-23-2024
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
# 07-09-2024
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

[07-23-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-07-23-2024) <br />
[07-09-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-07-09-2024) <br />
[06-25-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-06-25-2024) <br />
[06-11-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-06-11-2024) <br />
[05-28-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-05-28-2024) <br />
[04-16-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-04-16-2024) <br />
[03-20-2024](https://github.com/ZephyrTransport/travel-diary-survey-tools/wiki/Notes-03-20-2024) <br />
