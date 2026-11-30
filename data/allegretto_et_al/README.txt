ALLEGRETTO, DUBE, REICH, AND ZIPPERER (2017)
COUNTY-PAIR MINIMUM WAGE DATA
==============================================

SOURCE
------
Allegretto, S., Dube, A., Reich, M., and Zipperer, B. 2017. "Credible
Research Designs for Minimum Wage Studies: A Response to Neumark, Salas,
and Wascher." ILR Review 70(3): 559-592.

The authors extend the Card and Krueger (1994) cross-border comparison
between New Jersey and Pennsylvania to ALL contiguous county pairs in
the continental US that are separated by a state border. For each such
county pair, counties in states that did not raise their minimum wage
at a given time serve as the control for counties in states that did.

The dataset combines the Quarterly Census of Employment and Wages
(QCEW) restaurant-sector series (NAICS 722) with a panel of state-level
minimum wages (1990-2014). The version in this folder (ardz.csv) has
been pre-processed so that it is ready to be used directly in feols()
for the paper's main two-way fixed effects specification.


STRUCTURE
---------
Unit of observation:        county x year-quarter x county-pair
Rows:                       120,900
Unique counties:            568  (all border counties)
Time span:                  1990 Q1 - 2014 Q4  (100 year-quarters)
County-pair x year-quarter: 85,600 unique combinations

"Stacked" panel: a single county can appear in multiple rows within the
same year-quarter because it has more than one cross-border neighbor.
This is the standard Dube-Lester-Reich county-pair design: each border
pair is its own DiD "experiment," and counties are replicated as needed.


VARIABLES
---------
county_fips            integer    5-digit county FIPS code (panel unit ID).
year                   integer    Calendar year, 1990-2014.
quarter                integer    Calendar quarter, 1-4.
yr_qtr                 numeric    Year-quarter as a decimal
                                  (e.g., 2005.3 = Q3 of 2005). Use this
                                  as the TIME fixed effect.
county_pair_fips       character  Identifier for a unique cross-border
                                  county pair, formatted "fipsA-fipsB"
                                  where A and B are neighboring counties.
county_pair_fips_date  character  Identifier for a unique county-pair
                                  x year-quarter cell, formatted
                                  "fipsA-fipsB:yr_qtr". Use this as the
                                  county-pair x time fixed effect
                                  (gamma_pt in the paper).
logemp                 numeric    log of quarterly employment in the
                                  county's restaurant sector (NAICS 722).
logearn                numeric    log of average quarterly earnings per
                                  worker in the county's restaurant
                                  sector.
mw                     numeric    Effective minimum wage in the county's
                                  state for that quarter (the larger of
                                  the federal and state minimum, in
                                  nominal dollars).
logmw                  numeric    Natural log of mw.
logpop                 numeric    log of total county population (control
                                  variable).
logemp_private         numeric    log of total private-sector employment
                                  in the county (control variable).
mw_change              0/1        Treatment indicator: equals 1 in a
                                  quarter in which the county's state
                                  raised its effective minimum wage
                                  (mw is higher than in the previous
                                  quarter), and 0 in every other
                                  quarter, including the quarters after
                                  an increase. A typical county has
                                  about 11 such quarters in 1990-2014;
                                  the average increase is about 7%.
                                  This is the main right-hand-side
                                  regressor of interest.


THE PREFERRED SPECIFICATION
---------------------------
The "credible" DiD specification in Allegretto et al. (2017) is:

    y_it = b1 * mw_change_it + b2 * logpop_it + b3 * logemp_private_it
           + alpha_i + tau_t + gamma_pt + mu_it

where alpha_i is a county FE (county_fips), tau_t is a year-quarter FE
(yr_qtr), and gamma_pt is a county-pair x year-quarter FE
(county_pair_fips_date). The gamma_pt term is what makes this design
"local" -- it forces the identifying variation to come only from
within-pair, within-quarter comparisons of neighboring counties that
happen to straddle a state border.

In R with fixest:

    feols(logemp ~ mw_change + logpop + logemp_private |
            county_fips + yr_qtr + county_pair_fips_date,
          vcov = "HC1",
          data = ardz)


NOTES AND CAVEATS
-----------------
- Because the same county is repeated across its several border pairs,
  a plain heteroskedasticity-robust standard error understates the true
  variability. The published paper clusters standard errors two-way on
  both state and border segment. Problem Set 3 starts with
  vcov = "HC1" and then clusters by state (part 3f).
- 503 of the 856 county pairs have only one of their two counties in
  the data. With the county-pair x year-quarter fixed effect, fixest
  drops these rows as "fixed-effect singletons" (50,300 observations).
- This panel only contains border counties. Non-border counties have
  been dropped by construction.
- mw_change is the authors' treatment indicator and does NOT vary
  within a county-quarter; it is a function of the state the county
  sits in.


COUNTY COVARIATES (county_cov.csv)
----------------------------------
A second file, county_cov.csv, has one row for each of the 568 counties
in ardz.csv. It is used in Problem Set 3, part 3h (IPW-DiD), and merges
onto ardz.csv by county_fips.

county_fips     integer    5-digit county FIPS code (same as ardz.csv).
county_name     character  County name.
state_name      character  State name.
region          character  Census region: Northeast, Midwest, South, West.
dem_share_2004  numeric    Democratic (Kerry) share of all votes cast for
                           president in the county in 2004 (0 to 1).
pov_rate_2004   numeric    Percent of people in poverty, all ages, 2004.

Sources:
- dem_share_2004: MIT Election Data and Science Lab, "County Presidential
  Election Returns 2000-2016," Harvard Dataverse, doi:10.7910/DVN/VOQCHQ
  (2016 release, via github.com/MEDSL/county-returns).
- pov_rate_2004: U.S. Census Bureau, Small Area Income and Poverty
  Estimates (SAIPE), 2004 state and county estimates.
- region: U.S. Census Bureau regions (as coded in the Census Bureau's
  2000-2010 intercensal county population estimates).


SUGGESTED CITATION
------------------
If you use this data in coursework or research, please cite the
original Allegretto, Dube, Reich, and Zipperer (2017) paper.
