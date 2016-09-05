## A Non-parametric approach to estimating the effects of access to amenities on housing prices


Non-parametric estimation method stands out most compared to parametric methods when there are potential _mis-specification errors_ in parametric models. 


The non-parametric estimation results indicate that:

* The effects of _fsub_ and _fwy_ on housing price can be modeled well by a log-linear model: lgp ~ fsub + fwy
* The effects of _cbd_ on housing price is interesting: within around 65 miles of radius from the CBD, prices drop as houses locate further from the CBD. However, outside of the 65-mile radius, the trend reverses. It suggests the metropolitan area could have more than one centers. 


Notations: 
* lgp: natural log of sales price of a house
* lgf: natural log of floor area
* lgl: natural log of lot size
* fsub: distance to the nearest employment subcenters
* cbd: distance to the central business district (in downtown L.A.)
* fwy: distance to the nearest major roads
* ocean: distance to the nearest coast 


![NP_Fitted](https://dl.dropboxusercontent.com/u/12996791/sample%20code%20and%20writeup/Course%20Projects/NP_fitted.png)

Figure: fitted value components of log sales price against log floor space, log lot size, and four accessibility measures in Non-Parametric regression. 