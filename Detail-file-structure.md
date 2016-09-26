		input
		/*1 skipped*/
		state_n			2-3   	/*state code*/
		ORICode	  $	  	4-10    /*Originating Agency Identifier*/
		Group	  $	 	11-12   /*Group*/
		GeoDiv			13 	   	/*Division.*/
		Year 			14 - 15 /*Year.*/
		MSA				16-18	/*MSA*/
	
		Card1_id  19  			/*Card 1 Indicator.
									0 = No Adult Male Reported
									1 = Adult Male Reported*/
		Card2_id  20 			/*Card 2 Indicator.
									0 = No Adult Female Reported
									1 = Adult Female Reported*/
		Card3_id  21 			/*Card 3 Indicator.
									0 = No Juvenile Reported
									1 = Juvenile Reported*/
		Adj		  22 			/*Adjustment.
									0 = Age, Race, and Ethnic Origin Reported
									1 = No Age Reported
									2 = No Race Reported
									3 = No Ethnic Origin Reported
									4 = No Race or Ethnic Origin Reported
									5 = No Age or Ethnic Origin Reported
									6 = No Age or Race Reported*/
		Off 	23 - 25 		/*Offense Code.
									000 = If "000", it is the HEADER record
									011 = Murder and Non-Negligent Manslaughter
									012 = Manslaughter by Negligence
									020 = Forcible Rape
									030 = Robbery
									040 = Aggravated Assault
									050 = Burglary - Breaking or Entering
									060 = Larceny - Theft (except motor vehicle)
									070 = Motor Vehicle Theft
									080 = Other Assaults
									090 = Arson
									100 = Forgery and Counterfeiting
									110 = Fraud
									120 = Embezzlement
									130 = Stolen property - Buying, Receiving, Poss.
									140 = Vandalism
									150 = Weapons - Carrying, Possessing, etc.
									160 = Prostitution and Commercialized Vice
									170 = Sex Offenses (except forcible rape and prostitution)
									18 = Drug Abuse Violations (Total)
									180 = Sale/Manufacturing (Subtotal)
									181 = Opium and Cocaine, and their derivatives
									(Morphine, Heroin)
									182 = Marijuana
									183 = Synthetic Narcotics - Manufactured
									Narcotics which can cause true drug addiction
									(Demerol, Methadones)
									184 = Other Dangerous Non-Narcotic Drugs
									(Barbiturates, Benzedrine)
									185 = Possession (Subtotal)
									186 = same as 181
									187 = same as 182
									188 = same as 183
									189 = same as 184
									19 = Gambling (Total)
									191 = Bookmaking (Horse and Sport Book)
									192 = Number and Lottery
									193 = All Other Gambling
									200 = Offenses Against Family and Children
									210 = Driving Under the Influence
									220 = Liquor Laws
									230 = Drunkenness
									240 = Disorderly Conduct
									250 = Vagrancy
									260 = All Other Offenses (except traffic)
									270 = Suspicion
									280 = Curfew and Loitering Law Violations
									290 = Runaways*/
		/*26 - 40 A15 Not Used. Set to blanks. FBI uses these positions for internal
						use as follows:
						26 - 30: Packed current population for 18 - 19 breakdowns for
						sorted and summarized tapes.
						31 - 34: Packed previous population as above.
						35 : Breakdown offenses for 18-19
						0 = No
						1 = Yes
						36 - 38: Packed agency count for 18-19
						DETAIL (continued)
						POSITION TYPE DESCRIPTION
						26 - 40 A15 Not Used. (continued)
						39 : Breakdown Offense - 18
						0 = No
						1 = Yes
						40 : Breakdown Offense - 19
						0 = No
						1 = Yes
		/*41 - 238 N198 Male Totals by Age.*/
		M_10	41 -49 			/*Under 10*/
		M_10_12	50 - 58 		/*10 -12*/
		M_13_14	59 - 67 		/*13 -14*/
		M_15	68 - 76 		/*15*/
		M_16	77 - 85 		/*16*/
		M_17	86 - 94 		/*17*/
		M_18	95 -103 		/*18*/
		M_19	104-112 		/*19*/
		M_20	113-121 		/*20*/
		M_21	122-130 		/*21*/
		M_22	131-139 		/*22*/
		M_23	140-148 		/*23*/
		M_24	149-157 		/*24*/
		M_25_29	158-166 		/*25 - 29*/
		M_30_34	167-175 		/*30 - 34*/
		M_35_39	176-184 		/*35 - 39*/
		M_40_44	185-193 		/*40 - 44*/
		M_45_49	194-202 		/*45 - 49*/
		M_50_54	203-211 		/*50 - 54*/
		M_55_59	212-220 		/*55 - 59*/
		M_60_64 221-229			/*60 - 64*/
		M_65_on	230-238 		/*Over 64*/

		/*239-436 N198 Female Totals by Age.*/
		F_10	239-247			/*Under 10*/
		F_10_12	248-256 		/*10 -12*/
		F_13_14	257-265 		/*13 -14*/
		F_15	266-274 		/*15*/
		F_16	275-283 		/*16*/
		F_17	284-292 		/*17*/
		F_18	293-301 		/*18*/
		F_19	302-310 		/*19*/
		F_20	311-319 		/*20*/
		F_21	320-328 		/*21*/
		F_22	329-337 		/*22*/
		F_23	338-346 		/*23*/
		F_24	347-355 		/*24*/
		F_25_29	356-364 		/*25 - 29*/
		F_30_34	365-373 		/*30 - 34*/
		F_35_39	374-382 		/*35 - 39*/
		F_40_44	383-391 		/*40 - 44*/
		F_45_49	392-400 		/*45 - 49*/
		F_50_54	401-409 		/*50 - 54*/
		F_55_59	410-418 		/*55 - 59*/
		F_60_64 419-427			/*60 - 64*/
		F_65_on	428-436 		/*Over 64*/

	/*437-490 N54 Juvenile Totals by Race and Ethnic Origin.*/
		J_White		437-445 		/*Juvenile - White*/
		J_Black		446-454 		/*Juvenile - Black*/
		J_NatAm		455-463			/*Juvenile - Indian*/
		J_AsiAm		464-472 		/*Juvenile - Asian*/
		J_Hisp		473-481 		/*Juvenile - Hispanic*/
		J_NotHis	482-490 		/*Juvenile - Non-Hispanic*/

	/*491-544 N54 Adult Totals by Race and Ethnic Origin.*/
		A_White		491-499 		/*Adult - White*/
		A_Black		500-508 		/*Adult - Black*/
		A_NatAm		509-517			/*Adult - Indian*/
		A_AsiAm		518-526 		/*Adult - Asian*/
		A_Hisp		527-535 		/*Adult - Hispanic*/
		A_NotHis	536-544 		/*Adult - Non-Hispanic*/
		;
	end;
