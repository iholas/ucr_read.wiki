The macro returns 370 variables + geographic descriptors. Given the large number of variables, I follow a naming convention. 

##Variable groupings
UCR allows for two grouping hierarchies:
* by gender and age-group
* by adult/juvenile split and race/ethnicity

##Age Groups in the UCR data  

* Ju:	under 18
* 18:	18 - 24
* 25:	25 - 29
* 30:	30`+

##Variable naming convention: 

**General note**   
Within each grouping "higher level" grouping aggregates across some of the groups (e.g. all women regardless of age), in this case, the variable denotes the ignored grouping level by underscores ('_'; example: M__1R94 is rate of males' personal crimes in 1994 regardless of age.

	By gender & age & offense::
	------------------
	example: MJu1R
	M 	- gender [M | F] 
	Ju 	- age group [Ju (10 - 17) | 18 (18 - 24) | 25 (25 - 29) | 30 (30+)]
	1	- offese type  [1 | 2 | 3 | 4 | 5 - see above]
	R	- rate [R (rate per 1,000 residents) | C (count)]

	By juv. status & race/ethnicity & offense::
	---------------------------------
	example: JWh1C
	J	- status [J (juvenile) | A (adult)]
	Wh	- race ethnicity [Wh (White) | Bl (Black) | NA (Nat. Am.) | AA (API) | Hi (Latino) | NH (Not Latino)]
	1	- offese type  [1 | 2 | 3 | 4 | 5 - see above]
	R	- rate [R (rate per 1,000 residents) | C (count)]