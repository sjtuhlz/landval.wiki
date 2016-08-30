
## Market Value
* Question: Estimated the market value of any residential property at any given year.

* Data: County assessment records with latest sales price and transaction date and latest assessment value for each parcel (with substantial percentage of missing/erroneous data). 

* Method: A regression model of logarithm of sales price against logarithm of lot size, logarithm floor area, land use type, accessibility measures, age, city fixed effect, and year fixed effect

`xtreg lnp lnf lnl fsub cbd fwy ocean i.saleyr i.lu_08 if insample & !missing(saleyr), fe`


* Results:

Value per sq.ft of single-family houses
 ![Value per Sq.ft of single-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/vsq_mz_single.jpg)

Value per sq.ft of multi-family houses
![Value per Sq.ft of multi-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/vsq_mz_multi.jpg)


## Market Rent

* Question: Estimated rent-to-price ratio for major residential type, based on which imputed market rent for each residential parcel.

* Data: Census data on the self-reported value of owner-occupied housing units, the rents on rental housing units.
* Assumptions: 

Rent per Sq.ft of single-family houses
![Rent per Sq.ft of single-family houses](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/rsq_mz_single.jpg)

Rent per Sq.ft of multi-family houses

![Rent per Sq.ft of multi-family houses]
(https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Jan_2012/rsq_mz_multi.jpg)

