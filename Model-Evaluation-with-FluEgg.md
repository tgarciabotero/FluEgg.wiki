From Moriasi et al. (2007):

> Model evaluation refers to the applicable steps of sensitivity analysis, calibration, validation, uncertainty analysis, and application.

> We recommend that both graphical techniques and quantitative statistics be used in model evaluation.

# Graphical Method: Hydrographs comparison

Provides an initial overview of the model performance against observed data and are essential to appropriate model evaluation (Moriasi et al., 2007)

## How to Load Observed Data
FluEgg > Load river input File > **Model Evaluation**
1. Click _Load HEC-RAS project file..._ button and navigate to your Hec-Ras project (_\*.prj_)
2. Click _Load Observed Data_ button and navigate to your tab-delimited file containing observed data
3. Select the variable of interest: _Flow_ or _Water Depth_
3. Select the _River, Reach, River Station_ and _Plan_ for comparison with observed data
4. Click _Import TS_ button
5. Click _Plot_ button

You should get a hydrograph with HEC-RAS outputs as the following

![Stage Hydrograph](https://1drv.ms/i/s!Aru39zhFjDhDijrYeW1HBrJHCU6b)

## Formatting Observed data
The Observed data must be in a tab-delimited (->) ASCII file as follows:
> A	->   ->	MARBLEHEAD  
> B	->   -> 29HRS  
> C	->   -> STAGE  
> E  
> F	->   ->	NOAA  
> Units	->   ->	meters  
> Type	->   ->	INST-VAL  
>1 ->	04Jun2015 ->  0000	174.333  
>2 ->	04Jun2015 ->  0006	174.325  
>3 ->	04Jun2015 ->  0012	174.328  
>4 ->	04Jun2015 ->  0018	174.336  
>5 ->	04Jun2015 ->  0024	174.331  
>...

An easy way to obtain a formatted file is exporting a _DSS_ file using the _Tabulate in MS Excel_ in HEC-DSSVue 2.0.1.
This will automatically format the file for you. In MS Excel, save the file as Tab-delimited.

## An Example
[ADD URL TO EXAMPLE SCREENSHOT FROM FLUEG]

# Quantitative statistics
## Percent Bias (PBIAS)
PBIAS is a measured of the average tendency of the model to under-, or over- estimate the observations. It is defined as the percent ratio of the cumulative absolute error to the sum of the observations.

A value of PBIAS = 0.0, indicates an overall perfect match of the simulated data with the observations. Low-magnitude PBIAS are indicative of accurate model estimates (Moriasi et al., 2007).

# References
Moriasi, D. N., Arnold, J. G., Van Liew, M. W., Binger, R. L., Harmel, R. D., & Veith, T. L. (2007). Model evaluation guidelines for systematic quantification of accuracy in watershed simulations. Transactions of the ASABE, 50(3), 885–900. http://doi.org/10.13031/2013.23153



