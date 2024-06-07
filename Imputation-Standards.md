## Imputation Standards

### Purpose / Need

The purpose of imputation in the travel survey context is to maximize the volume of usable data, and the quality of that data.  It is used to:
1. Fill in missing data.  Users may neglect certain survey answers, or select a "prefer not to answer" option. 
2. Correct bad data.  Users may make mistakes, for example selecting 'work' as the destination purpose for a work-to-home trip.  

### Data items and use cases

Agencies use travel survey data for many purposes.  Two primary uses cases are:
1. Travel demand model estimation and calibration
2. Travel behavior analysis and statistics

Each use case has different needs, and in particular the data needs for travel behavior analysis may vary widely depending on the specific application.  Table 1 identifies travel survey fields from the 2023 Bay Area Travel Survey used by SFCTA in model estimation and in common travel analysis and statistics, and whether it is imputable.  This is provided as an example, not a definitive list, as needs may vary by agency and survey.  Imputation should focus on fields that are important to the client agency's needs, and that are imputable.  For fields that cannot be reasonably imputed, all due care should be taken to make sure they are reported by the participant.  The vendor and client should identify these fields during survey design, and imputation as a task should be accounted for in scope and budget.  

**Table 1: BATS 2023 Travel Survey Fields used by SFCTA by Use Case**

table | derived field | model estimation | analysis / travel statistics | imputable | notes
-- | -- | -- | -- | -- | --
hh | num_vehicles | 1 | 1 |   |  
hh | num_adults | 1 | 1 |   |  
hh | num_children | 1 | 1 |   |  
hh | num_people | 1 | 1 |   |  
hh | num_workers | 1 | 1 |   |  
hh | income_aggregate | 1 | 1 | 1 |  
hh | income_detailed | 1 | 1 | 1 |  
hh | home_lat | 1 | 1 |   |  
hh | home_lon | 1 | 1 |   |  
person | gender | 1 | 1 | 1 |  
person | age | 1 | 1 | 1 |  
person | employment | 1 | 1 |   |  
person | student | 1 | 1 |   |  
person | can_drive | 1 | 1 | 1 |  
person | telework_freq | 1 | 1 |   |  
person | work_lat | 1 | 1 |   |  
person | work_lon | 1 | 1 |   |  
person | school_lat | 1 | 1 |   |  
person | school_lon | 1 | 1 |   |  
person | transit_pass | 1 | 1 | 1 |  
person | has_proxy | 1 |   |   |  
person | work_park | 1 | 1 |   |  
person | race_eth |   | 1 | 1 | derived from detailed race/ethnicity reporting
day | telecommute_time | 1 | 1 |   |  
trip | o_purpose_category | 1 | 1 | 1 |  
trip | d_purpose_category | 1 | 1 | 1 |  
trip | mode_type | 1 | 1 | 1 |  
trip | depart_time | 1 | 1 | 1 | derived from depart_hour, depart_minute, depart_second
trip | arrive_time | 1 | 1 | 1 | derived from arrive_hour, arrive_minute, arrive_second
trip | o_lat | 1 | 1 |   |  
trip | o_lon | 1 | 1 |   |  
trip | d_lat | 1 | 1 |   |  
trip | d_lon | 1 | 1 |   |  


### Data structure

### Documentation

#### Methods

#### Reports