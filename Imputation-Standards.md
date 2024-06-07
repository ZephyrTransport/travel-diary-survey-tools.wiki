## Imputation Standards

### Purpose / Need

The purpose of imputation in the travel survey context is to maximize the volume of usable data, and the quality of that data.  It is used to:
1. Fill in missing data.  Users may neglect certain survey answers, or select a "prefer not to answer" option. 
2. Correct bad data.  Users may make mistakes, for example selecting 'work' as the destination purpose for a work-to-home trip.  

### Data items and use cases

Agencies use travel survey data for many purposes.  Two primary uses cases are:
1. Travel demand model estimation and calibration
2. Travel behavior analysis and statistics

The data needs will depend on the intended use cases.  Table 1 identifies travel survey fields from the 2023 Bay Area Travel Survey used by SFCTA in model estimation and in common travel analysis and statistics, and whether it is imputable.  This is provided as an example, not a definitive list, as needs may vary by agency and survey.  Imputation should focus on fields that are important to the client agency's needs, and that are imputable.  For fields that cannot be reasonably imputed, all due care should be taken to make sure they are reported by the participant.  The vendor and client should identify these fields during survey design, and imputation as a task should be accounted for in scope and budget.  

**Table 1: Travel Survey Fields from the 2023 BATS used by SFCTA for which imputation may be appropriate**

table | derived field | model estimation | analysis / travel statistics
-- | -- | -- | --
hh | income_aggregate | 1 | 1
hh | income_detailed | 1 | 1
person | gender | 1 | 1
person | age | 1 | 1
person | can_drive | 1 | 1
person | transit_pass | 1 | 1
person | race_eth |   | 1
trip | o_purpose_category | 1 | 1
trip | d_purpose_category | 1 | 1
trip | mode_type | 1 | 1
trip | depart_time | 1 | 1
trip | arrive_time | 1 | 1



### Data structure

### Documentation

#### Methods

#### Reports