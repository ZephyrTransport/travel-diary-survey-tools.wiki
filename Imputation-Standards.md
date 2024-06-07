## Imputation Standards

### Purpose / Need

The purpose of imputation in the travel survey context is to maximize the volume of usable data, and the quality of that data.  It is used to:
1. Fill in missing data.  Users may neglect certain survey answers, or select a "prefer not to answer" option. 
2. Correct bad data.  Users may make mistakes, for example selecting 'work' as the destination purpose for a work-to-home trip.  

### Data items and use cases

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/drew/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/drew/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


table | derived field | field | model estimation | analysis / travel statistics
-- | -- | -- | -- | --
hh | num_vehicles | num_vehicles | 1 | 1
hh | num_adults | num_adults | 1 | 1
hh | num_children | num_children | 1 | 1
hh | num_people | num_people | 1 | 1
hh | num_workers | num_workers | 1 | 1
hh | income_aggregate | income_aggregate | 1 | 1
hh | income_detailed | income_detailed | 1 | 1
hh | home_lat | home_lat | 1 | 1
hh | home_lon | home_lon | 1 | 1
person | gender | gender | 1 | 1
person | age | age | 1 | 1
person | employment | employment | 1 | 1
person | student | student | 1 | 1
person | can_drive | can_drive | 1 | 1
person | telework_freq | telework_freq | 1 | 1
person | work_lat | work_lat | 1 | 1
person | work_lon | work_lon | 1 | 1
person | school_lat | school_lat | 1 | 1
person | school_lon | school_lon | 1 | 1
person | transit_pass | transit_pass | 1 | 1
person | has_proxy | has_proxy | 1 |  
person | work_park | work_park | 1 | 1
person | race_eth | race_1 |   | 1
person | race_eth | race_2 |   | 1
person | race_eth | race_3 |   | 1
person | race_eth | race_4 |   | 1
person | race_eth | race_5 |   | 1
person | race_eth | race_997 |   | 1
person | race_eth | ethnicity_1 |   | 1
person | race_eth | ethnicity_2 |   | 1
person | race_eth | ethnicity_3 |   | 1
person | race_eth | ethnicity_4 |   | 1
person | race_eth | ethnicity_997 |   | 1
day | telecommute_time | telecommute_time | 1 | 1
trip | o_purpose_category | o_purpose_category | 1 | 1
trip | d_purpose_category | d_purpose_category | 1 | 1
trip | mode_type | mode_type | 1 | 1
trip | depart_time | depart_hour | 1 | 1
trip | depart_time | depart_minute | 1 | 1
trip | depart_time | depart_second | 1 | 1
trip | arrive_time | arrive_hour | 1 | 1
trip | arrive_time | arrive_minute | 1 | 1
trip | arrive_time | arrive_second | 1 | 1
trip | o_lat | o_lat | 1 | 1
trip | o_lon | o_lon | 1 | 1
trip | d_lat | d_lat | 1 | 1
trip | d_lon | d_lon | 1 | 1



</body>

</html>

### Data structure

### Documentation

#### Methods

#### Reports