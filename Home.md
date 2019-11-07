# Welcome to the ucr_read wiki
![ucr seal](https://ucr.fbi.gov/image/ucr-seal)


**General Info**: 
*ucr_read* is a SAS macro for processing the [FBI Uniform Crime Reporting](https://ucr.fbi.gov/) data. This macro was used in preparing data for a project at The University of Texas at Austin, Department of Human development and Family Sciences.  

*ucr_read* takes in raw UCR data, cleans them, and aggregates into state-level. In the process, the macro also aggregates from the individual offense categories to top-level "offense groups." See [the dedicated section](https://github.com/iholas/ucr_read/wiki/FBI-Offense-Classification) for more. 

A version of this macro was successfully used to process UCR data ranging from 1961 to 2011. 

**Maintainer**: Igor Holas (github.com/iholas)

## Required parameters:  
* **ucr_filepath** is the full path and file name for the raw data from FBI
* **out_data** is the output SAS data 

## Variables returned
In total **370 variables are returned**, plus a state identifier. See [this page](https://github.com/iholas/ucr_read/wiki/Variables-returned) for more details on the variables returned, and the variable naming convention. 

## Relevant Reference
This macro was developed as part of my work on this book:  

*Corporal Punishment in U.S. Public Schools:Legal Precedents, Current Practices, and Future Policy*<br/>
Gershoff, Elizabeth, Purtell, Kelly M., Holas, Igor<br/>
[Publisher link](http://www.springer.com/us/book/9783319148175)