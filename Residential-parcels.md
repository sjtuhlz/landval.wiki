
## Market Value


* Question: Estimated the market value of any residential property at any given year.

* Data: County assessment records with latest sales price and transaction date and latest assessment value for each parcel (with substantial percentage of missing/erroneous data). 

* Method: 

(1) For the sample without missing data, estimate a regression model of logarithm of sales price against logarithm of lot size, logarithm  of floor area, land use type, accessibility measures, city fixed effects, and year fixed effects; Then use the regression results to estimate the market value of any land/property parcel at any year.   

`xtreg lnp lnf lnl fsub cbd fwy ocean i.saleyr i.lu_08 if insample & !missing(saleyr), fe`

(2) Variable selection: Sales price or Assessed value?

Trade-off between data quality and the theoretical reasonableness of a variable. Sales price is a more reliable indicator of the market value of a property, but is more likely to be missing.

(3) Model selection: Run one model for each County? Or a big model for all Counties?


(4) Spatial correlation



* Results:

Value per sq.ft of single-family houses
 ![Value per Sq.ft of single-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/vsq_mz_single.jpg)

Value per sq.ft of multi-family houses
![Value per Sq.ft of multi-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/vsq_mz_multi.jpg)


## Market Rent

* Question: Estimated rent-to-price ratio for major residential type, based on which imputed market rent for each residential parcel.

* Data: Census data on the self-reported value of owner-occupied housing units, the rents on rental housing units.

* Method: Rent-to-Price ratio 

`rvs = (ros * pos + rrs * (1 - pos)) / (zeta * vos * pos + zeta * vrs`i' * (1 - pos))`

* Assumptions: 

1. Ros / Vos = Rom / Vom 
2. Rrs / Vrs = Rrm / Vrm
3. Rrs / Ros = 0.5
4. Vrs / Vos = 0.6 

* Results:

Rent per Sq.ft of single-family houses
![Rent per Sq.ft of single-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/rsq_mz_single.jpg)

Rent per Sq.ft of multi-family houses

![Rent per Sq.ft of multi-family houses]
(https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/rsq_mz_multi.jpg)

