EV rebates and EV sales, 2014-2023 (EC 325 Concept Check 11)
=============================================================

File: ev_rebates.csv
SIMULATED DATA: these are not real cities.
One row = one city in one year. 1,500 rows: 150 cities x 10 years.

49 cities started a rebate for buying a new electric vehicle (EV) in 2019;
the other 101 never did. The data were simulated so that the true effect of
the rebate is +1.5 percentage points on EVs' share of new cars.

Variables
---------
city_id        City identifier, 1 to 150
year           Year, 2014 to 2023
rebate         1 if the city started a rebate in 2019 (treated group), 0 otherwise
post           1 for 2019 and later, 0 otherwise
treat_post     rebate * post
ev_share       EVs as a percent of new cars registered in the city that year
dem_share      Democratic share of the city's 2016 presidential vote, in percent
median_income  Median household income in the city that year, in thousands of
               dollars
west           1 if the city is in the western U.S., 0 otherwise
