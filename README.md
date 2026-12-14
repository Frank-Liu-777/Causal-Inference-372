# Causal-Inference-372



This project examines the causaul effect of education on the probability of an individul living in a metropolitan area. It also utilizes compulsory schooling laws as an instrumental variable for years of education.

The data comes from IPUMS USA using the file "usa_00003.dta" exported fron IPUMS, the ACS samples from 1980, 1990, 2000 and 2005-2010. 

The variables in this data are 
year
sample
sex
age
arst
birthyr
race
raced
hispan
hispand
educ
educd
bpl
bpld
metro
migrate1
migrate1d
hhwt
perwt

In conjunction with the "comp schooling laws.dta" with the legislative change in minimum school leaving ages by year and state, the ACS data paints a good picture on the effect of metropolitan status. 

The analysis is limited to individual born between 1906 to 1975 who were affected by the compulsory schooling laws. Their state of birth, birth year, and survey year are all measured in the regression.

To replicate this, one must obtain the same data sets, and run the do file code in stata

The following is the code for STATA

********************************************/

. 
. clear all

. set more off

. 
. global path "~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/Data Causal Inference/comp schooling laws.dta"

. 
. *1. Import ACS Data

. use "~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/Data Causal Inference/usa_00003.dta", clear


*2. merge
ren bpl stfips
merge m:1 stfips using "~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/Data Causal Inference/stlookup.dta"

*tab _merge
*tab stfips if _merge==1

keep if _merge==3

drop _merge

*3 Merge in CLSs
gen yearat14 = birthyr + 14
ren state state_org
ren postal state

merge m:1 state yearat14 using "~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/Data Causal Inference/comp schooling laws.dta"

keep if _merge==3

drop _merge

gen edu_years = .

*EDUC
* Years of completed education from IPUMS ACS EDUCD
gen educ_years = .

* No schooling, preschool, and kindergarten
replace educ_years = 0   if inlist(educd, 2, 11, 12)

* Elementary school
replace educ_years = 2   if educd == 10
replace educ_years = 2.5 if educd == 13
replace educ_years = 1   if educd == 14
replace educ_years = 2   if educd == 15
replace educ_years = 3   if educd == 16
replace educ_years = 4   if educd == 17

replace educ_years = 6.5 if educd == 20
replace educ_years = 5.5 if educd == 21
replace educ_years = 5   if educd == 22
replace educ_years = 6   if educd == 23
replace educ_years = 7.5 if educd == 24
replace educ_years = 7   if educd == 25
replace educ_years = 8   if educd == 26

* High school
replace educ_years = 9   if educd == 30
replace educ_years = 10  if educd == 40
replace educ_years = 11  if educd == 50
replace educ_years = 12  if inrange(educd, 60, 64)

* College, no degree
replace educ_years = 12.5 if educd == 65
replace educ_years = 13   if inlist(educd, 70, 71)
replace educ_years = 14.5 if educd == 71
replace educ_years = 14   if educd == 80
replace educ_years = 15   if educd == 90

* College degrees
replace educ_years = 14 if inrange(educd, 81, 83)
replace educ_years = 16 if inlist(educd, 100, 101)

* Graduate education
replace educ_years = 17 if educd == 110
replace educ_years = 18 if inlist(educd, 111, 114)
replace educ_years = 19 if educd == 112
replace educ_years = 20 if inlist(educd, 113, 115, 116)

* N/A, unknown, and missing remain missing
replace educ_years = . if inlist(educd, 0, 1, 999)

label variable educ_years "Years of completed education"
*Gender
gen female = sex-1

*Race
gen race_black = (race==2) if race!=.

gen race_other = (!inlist(race,1,2)) if race!=.

*Ethnicity
gen ethn_hisp = (hispan==0) if hispan!=.

*CSLs
gen csl_16 = (drop==16) if drop!=.
gen csl_g17 = (drop==17) if drop!=.

*Dependent Variable
gen moved_outstate = .
replace moved_outstate = 1 if migrate1 == 3
replace moved_outstate = 0 if migrate1 == 1

label define moved_lbl 0 "Same" 1 "Moved from another state"
label values moved_outstate moved_lbl

global path "~/Library/Mobile Documents/com~apple~CloudDocs/Desktop/Data Causal Inference"
cap log close
log using "$path/metro_log.log", text replace

cap ren drop dropage

* hispan 1-4 = Hispanic (hispan==0 means NOT Hispanic)
drop ethn_hisp
gen ethn_hisp = inrange(hispan,1,4) if hispan!=9 & hispan!=.

* instruments with base at 16
cap drop csl_16 csl_g17
gen csl_le15 = (dropage<=15) if dropage!=.
gen csl_17   = (dropage==17) if dropage!=.
gen csl_18   = (dropage==18) if dropage!=.
global ivs csl_le15 csl_17 csl_18

*Dependent variable in a metropolitan area
tab metro year
tab metro, nolabel
label list METRO
gen lives_metro = .
replace lives_metro = 1 if inlist(metro,3,4,5)
replace lives_metro = 0 if metro==1
label define metro_lbl 0 "Not in metro area" 1 "In metro area", replace
label values lives_metro metro_lbl

* labels
label variable lives_metro "Lives in metro area"
label variable female "Female"
label variable race_black "Black"
label variable race_other "Other race"
label variable ethn_hisp "Hispanic"
label variable csl_le15 "Leaving age <= 15"
label variable csl_17 "Leaving age = 17"
label variable csl_18 "Leaving age = 18"
label variable age "Age"

*Sample restrictions 
count
keep if age>=25 & age<=64
count
keep if birthyr>=1906 & birthyr<=1975
count
drop if lives_metro==. | educ_years==. | csl_le15==. | csl_17==. | csl_18==.
drop if female==. | race_black==. | race_other==. | ethn_hisp==.
count

global controls female race_black race_other ethn_hisp
global fe absorb(stfips birthyr year)

*Variation
gen decade14 = floor(yearat14/10)*10
tab decade14 dropage, row
tab dropage
tab year

*Descriptive talbe 1
summ lives_metro educ_years female race_black race_other ethn_hisp csl_le15 csl_17 csl_18 age
tabstat educ_years lives_metro, by(dropage) statistics(mean n)
eststo clear
estpost summarize lives_metro educ_years female race_black race_other ethn_hisp csl_le15 csl_17 csl_18 age
esttab using "$path/table1_metro_summary.rtf", replace cells("mean(fmt(3)) sd(fmt(3)) count(fmt(0))") nonumber label

*Fig 1 education by cohort and leaving age
preserve
gen dropgrp = 16
replace dropgrp = 15 if dropage<=15
replace dropgrp = 17 if dropage==17
replace dropgrp = 18 if dropage==18
collapse (mean) educ_years, by(yearat14 dropgrp)
twoway (line educ_years yearat14 if dropgrp==15) (line educ_years yearat14 if dropgrp==16) (line educ_years yearat14 if dropgrp==17) (line educ_years yearat14 if dropgrp==18), legend(order(1 "15 or less" 2 "16" 3 "17" 4 "18")) xtitle("Year turned 14") ytitle("Mean years of education")
graph export "$path/fig1_metro_educ_cohort.png", replace
restore

*Main models FE: birth state, birth cohort, survey year cluster by birth state
eststo clear
reghdfe educ_years $ivs $controls, $fe vce(cluster stfips)
test $ivs
eststo fs
reghdfe lives_metro $ivs $controls, $fe vce(cluster stfips)
eststo rf
reghdfe lives_metro educ_years $controls, $fe vce(cluster stfips)
eststo ols
ivreghdfe lives_metro $controls (educ_years = $ivs), $fe cluster(stfips) first
estadd scalar kpf = e(widstat)
eststo iv
esttab fs rf ols iv using "$path/table2_metro_main.rtf", replace b(4) se(4) star(* 0.10 ** 0.05 *** 0.01) keep($ivs educ_years) label scalars("kpf KP F" "N Obs") sfmt(%9.2f %12.0fc) mtitles("First stage" "Reduced form" "OLS" "2SLS")

*Table 3
ivreghdfe lives_metro $controls (educ_years = $ivs) if birthyr>=1920 & birthyr<=1960, $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r1
ivreghdfe lives_metro $controls (educ_years = $ivs), absorb(stfips birthyr year stfips#c.birthyr) cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r2
ivreghdfe lives_metro female (educ_years = $ivs) if race_black==0 & race_other==0, $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r3
ivreghdfe lives_metro female (educ_years = $ivs) if race_black==1, $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r4
ivreghdfe lives_metro (educ_years = $ivs) if female==0, $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r5
ivreghdfe lives_metro (educ_years = $ivs) if female==1, $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r6
ivreghdfe lives_metro $controls (educ_years = dropage), $fe cluster(stfips)
estadd scalar kpf = e(widstat)
eststo r7
esttab r1 r2 r3 r4 r5 r6 r7 using "$path/table3_metro_robust.rtf", replace b(4) se(4) star(* 0.10 ** 0.05 *** 0.01) keep(educ_years) label scalars("kpf KP F" "N Obs") sfmt(%9.2f %12.0fc) mtitles("1920-60" "State trends" "White" "Black" "Men" "Women" "Leaving age")

log close
