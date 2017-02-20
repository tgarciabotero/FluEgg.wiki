From Moriasi et al. (2007):

> Model evaluation refers to the applicable steps of sensitivity analysis, calibration, validation, uncertainty analysis, and application.

> We recommend that both graphical techniques
and quantitative statistics be used in model evaluation.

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

You should get a hydrograph with HEC-RAS outputs

## Formatting Observed data
The Observed data must be in an ASCII file as follows:
> A	->   ->	MARBLEHEAD  
> B	->   -> 29HRS </p>
> C	->   -> STAGE </p>

> E		</p>

> F	->   ->	NOAA </p>

> Units	->   ->	meters</p>

> Type	->   ->	INST-VAL</p>

> 1 ->	04Jun2015 ->  0000	174.333</p>

>2 ->	04Jun2015 ->  0006	174.325</p>
>3 ->	04Jun2015 ->  0012	174.328</p>
>4 ->	04Jun2015 ->  0018	174.336</p>
>5 ->	04Jun2015 ->  0024	174.331</p>
>...



# References
Moriasi, D. N., Arnold, J. G., Van Liew, M. W., Binger, R. L., Harmel, R. D., & Veith, T. L. (2007). Model evaluation guidelines for systematic quantification of accuracy in watershed simulations. Transactions of the ASABE, 50(3), 885–900. http://doi.org/10.13031/2013.23153



