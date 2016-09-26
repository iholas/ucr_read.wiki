		state_n			 2-3   /*Numeric State Code. 
								Range is 01-62. Data records are in order by
								ORI code within numeric state code. The values are:
								50 = AK - Alaska
								01 = AL - Alabama
								03 = AR - Arkansas
								54 = AS - American Samoa
								02 = AZ - Arizona
								04 = CA - California
								05 = CO - Colorado
								06 = CT - Connecticut
								52 = CZ - Canal Zone
								08 = DC - District of Columbia
								07 = DE - Delaware
								09 = FL - Florida
								10 = GA- Georgia
								55 = GM - Guam
								51 = HI - Hawaii
								14 = IA - Iowa
								11 = ID - Idaho
								12 = IL - Illinois
								13 = IN - Indiana
								15 = KS - Kansas
								16 = KY - Kentucky
								17 = LA - Louisiana
								20 = MA - Massachusetts
								19 = MD - Maryland
								18 = ME - Maine
								21 = MI - Michigan
								22 = MN - Minnesota
								24 = MO - Missouri
								23 = MS - Mississippi
								25 = MT - Montana
								26 = NE - Nebraska
								32 = NC - North Carolina
								33 = ND - North Dakota
								28 = NH - New Hampshire
								29 = NJ - New Jersey
								30 = NM - New Mexico
								27 = NV - Nevada
								31 = NY - New York
								34 = OH - Ohio
								35 = OK - Oklahoma
								36 = OR - Oregon
								37 = PA - Pennsylvania
								53 = PR - Puerto Rico
								38 = RI - Rhode Island
								39 = SC - South Carolina
								40 = SD - South Dakota
								41 = TN - Tennessee
								42 = TX - Texas
								43 = UT - Utah
								62 = VI - Virgin Islands
								45 = VA - Virginia
								44 = VT - Vermont
								46 = WA - Washington
								48 = WI - Wisconsin
								47 = WV - West Virginia
								49 = WY - Wyoming*/
		ORICode	  $	  4-10     /*Originating Agency Identifier*/
		Group	  $	 11-12     /*Group 
								Group 0 is possessions; 
								1-7 are cities, 
								8-9 are counties.
								Sub-Group (position 12) is blank when not used. 
								All populations are inclusive. 
								Values are:
									0 = Possessions (Puerto Rico, Guam, Canal Zone, Virgin
									Islands, and American Samoa)
									1 = All cities 250,000 or over:
									1A= Cities 1,000,000 or over
									1B= Cities from 500,000 thru 999,999
									1C= Cities from 250,000 thru 499,999
									2 = Cities from 100,000 thru 249,000
									3 = Cities from 50,000 thru 99,000
									4 = Cities from 25,000 thru 49,999
									5 = Cities from 10,000 thru 24,999
									11 - 12 A2 Group (continued)
									6 = Cities from 2,500 thru 9,999
									7 = Cities under 2,500
									8 = Non-MSA Counties:
									8A= Non-MSA counties 100,000 or over
									8B= Non-MSA counties from 25,000 thru 99,999
									8C= Non-MSA counties from 10,000 thru 24,999
									8D= Non-MSA counties under 10,000
									8E= Non-MSA State Police
									9 = MSA Counties:
									9A= MSA counties 100,000 or over
									9B= MSA counties from 25,000 thru 99,999
									9C= MSA counties from 10,000 thru 24,999
									9D= MSA counties under 10,000
									9E= MSA State Police*/

		GeoDiv			13 	   /*Division. Geographic division in which the state is located 
								(from 1 thru 9). Possessions are coded "0". The states comprising 
								each division are as follows. The divisions are listed within region:
								POSESSIONS
								0 = Possessions
									54 American Samoa	52 Canal Zone	55 Guam	53 Puerto Rico	62 Virgin Islands
								REGION I - NORTHEAST
								1 = New England
	 								06 Connecticut	18 Maine	20 Massachusetts	28 New Hampshire	38 Rhode Island
									44 Vermont
								2 = Middle Atlantic
									29 New Jersey	31 New York	37 Pennsylvania	
								REGION II - NORTH CENTRAL
								3 = East North Central
									12 Illinois	13 Indiana	21 Michigan	34 Ohio	48 Wisconsin	
								4 = West North Central
									14 Iowa	15 Kansas	22 Minnesota	24 Missouri	26 Nebraska 33 North Dakota
									40 South Dakota
								REGION III - SOUTH
								5 = South Atlantic
									07 Delaware	08 District of Columbia 09 Florida 10 Georgia 19 Maryland 
									32 North Carolina 39 South Carolina	45 Virginia 47 West Virginia 
								6 = East South Central
									01 Alabama	16 Kentucky	23 Mississippi	41 Tennessee	
								7 = West South Central
									03 Arkansas	17 Louisiana	35 Oklahoma	42 Texas	
								REGION IV - WEST
								8 = Mountain
									02 Arizona	05 Colorado	11 Idaho	25 Montana	27 Nevada
									30 New Mexico	43 Utah	49 Wyoming
								9 = Pacific	
									50 Alaska	04 California	51 Hawaii	36 Oregon	46 Washington*/
		Year 		14 - 15 	  /*Year. Last two digits of the year the data reflects, 
									e.g., "85" =1985*/
		MSA			16-18		  /*MSA - 
									Metropolitan Statistical Area (MSA) number in which the
									city is located, if any. Blank if not used.*/
		Suburban	19				/*A "suburban" agency is an MSA city with less than
									50,000 population (groups 4 - 7) together with MSA counties
									(group 9).
									1 = Suburban
									0 = Non-Suburban*/
		/*20 Not Used.*/
		rep_j_a		21		  /* Report Indication.
									0 = Juvenile and Adult Reported
									1 = Juvenile Only Reported
									2 = Adult Only Reported
									3 = Not Reported*/
		rep_adj		22 			  /*Adjustment.
									0 = Age, Race, and Ethnic Origin Reported
									1 = No Age Reported
									2 = No Race Reported
									3 = No Ethnic Origin Reported
									4 = No Race or Ethnic Origin Reported
									5 = No Age or Ethnic Origin Reported
									6 = No Age or Race Reported*/
		/* 23 - 25 skipped*/
		city_n 28 - 32 			  /*Sequence Number. 
									A five-digit number which places all cities in
									alphabetic order, regardless of state. This field is blank for groups
									0, 8, and 9.*/
		County_n 33 - 35 			  /*County. Three-digit numeric code for the county in which the
									agency is located.*/
		/*36 - 39 A4 Not Used.*/
		CurPop	41 - 50 		  /*Current Population. Total population for the agency for the
									year reported.*/
		/*51 -109 A59 Not Used. NOTE: FBI uses positions 51 through 100 to store
					  	the first previous year's population through the fifth previous
					  	year's population.*/

		/*110 A1 Agency Count. Used to accumulate "agencies used" totals in
						various tabulations. This field is normally "1" but will be "0" for
						the U.S. Park Police and all State Police agencies whose ORI code
						ends in "SP" (or "99" in California).*/
		Agency	$ 111-135 		  /*Agency Name.*/
		State	$ 136-141 		  /*State Name*/
		/*142-564 A423 Not Used. NOTE: FBI uses positions 151 - 230 to store the
						populations from the sixth previous year's population through the
						thirteenth previous year's population.*/
