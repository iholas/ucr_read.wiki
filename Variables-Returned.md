	Age Groups:
	-----------
		Ju:	under 18
		18:	18 - 24
		25:	25 - 29
		30:	30+

	Variable names: 
	================
	2 Types: 
	-- by gender & age 
	-- by juv. status & race/eth. 

	Within each grouping "higher level" grouping aggregates across some of the groups (e.g. all women regardless of age), in this case, the variable denotes the ignored grouping level by underscores ('_'; example: M__1R94 is rate of males' personal crimes in 1994 regardless of age.

	By gender & age::
	------------------
	example: MJu1R
	M 	- gender [M | F] 
	Ju 	- age group [Ju (10 - 17) | 18 (18 - 24) | 25 (25 - 29) | 30 (30+)]
	1	- offese type  [1 | 2 | 3 | 4 | 5 - see above]
	R	- rate [R (rate) | C (count)]

	By juv. status & race/ethnicity
	---------------------------------
	example: JWh1C
	J	- status [J (juvenile) | A (adult)]
	Wh	- race ethnicity [Wh (White) | Bl (Black) | NA (Nat. Am.) | AA (API) | Hi (Latino) | NH (Not Latino)]
	1	- offese type  [1 | 2 | 3 | 4 | 5 - see above]
	R	- rate [R (rate) | C (count)]