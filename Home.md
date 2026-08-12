# An R client for BioSIM Web API

by Mathieu Fortin, Jean-François Lavoie and Rémi Saint-Amant, Canadian Forest Service

## Documentation and references

Fortin, M. and R. Saint-Amant. 2022. Package BioSIM. Version 1.0.1. [PDF documentation](https://github.com/RNCan/BioSimClient_R/files/8371334/BioSIM_1.0.1.pdf)

Fortin, M., J.-F. Lavoie, J. Régnière and R. Saint-Amant. 2022. A Web API for weather generation and pest development simulation in North America. Environmental Modelling & Software 157: 105476 doi: [10.1016/j.envsoft.2022.105476](https://doi.org/10.1016/j.envsoft.2022.105476) (Open Access)

## Status of the Web API

From time to time, the Web API has to go offline for maintenance. Please visit https://github.com/RNCan/BioSimClient_CSharp/wiki#news to get aware of planned maintenance windows as well as the current status of the Web API. 

## Introduction

The BioSIM package is meant to provide a connection to a Web API that implements the [BioSIM](https://cfs.nrcan.gc.ca/projects/133) application developed by the Canadian Forest Service. This package is the front-end of a [Java client](https://github.com/RNCan/BioSimClient_Java/wiki) which is implemented in the biosimclient.jar Java library that comes with the R package.  

The news regarding the Web API are available at [https://github.com/RNCan/BioSimClient_CSharp/wiki#news](https://github.com/RNCan/BioSimClient_CSharp/wiki#news).

## Requirements

To properly work, the BioSIM package requires the installation of the J4R package, which ensures the connection to Java. Please see the [J4R](https://github.com/CWFC-CCFB/J4R/wiki) webpage for more information about the [installation](https://github.com/CWFC-CCFB/J4R/wiki#how-to-install-the-j4r-package) of J4R and its [requirements](https://github.com/CWFC-CCFB/J4R/wiki#requirements). 

## How to get the sources

Enter the following line in a command line to clone the repository in a subfolder "biosimclient":

~~~
git clone https://github.com/RNCan/BioSimClient_R biosimclient
~~~

## How to install the BioSIM package in R

### Install releases from SourceForge (preferred) 

The BioSIM package relies on the [J4R](https://github.com/CWFC-CCFB/J4R/wiki) package. To make it work you will have to go through the following steps:

**1- Install the J4R package by copying this line in your R console:**

~~~R 
install.packages("https://sourceforge.net/projects/repiceasource/files/latest/download", repos = NULL,  type="source")
~~~

**2- Then, install the BioSIM package by copying this line in your R console:**

~~~R
install.packages("https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/latest/download", repos = NULL,  type="source")
~~~

**IMPORTANT**: With R version 4.6.0, the installation of the two packages may trigger a warning of this type:

~~~
Warning messages:
1: In system(cmd, intern = TRUE) :
  running command 'tar.exe -tf "https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/latest/download"' had status 1
2: In min(n) : no non-missing arguments to min; returning Inf
3: In untar(packagePath, files = descPath, exdir = tmpdir) :
  ‘tar.exe -xf "https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/latest/download" -C "C:/myTempFile"’ returned error code 1
~~~

Do not pay attention to this warning. The installation should be successful. 


### Install latest version from GitHub (alternative)

Alternatively, the latest version of the BioSIM package can be installed from GitHub:

~~~R
require(remotes)
install_github("RNCan/BioSimClient_R")
~~~

## Examples

The package includes two locations in a data.frame object called twoLocationsInSouthernQuebec. These two locations can be accessed as follows:

~~~R
library(BioSIM)
locations <- BioSIM::twoLocationsInSouthernQuebec
print(locations)
~~~

~~~R
  KeyID   Name Latitude Longitude Elevation
1     1 Quebec    46.87    -71.25       114
2     2  Sorel    46.03    -73.12        15
>
~~~

They will be used in the following examples.

### Getting the normals

For normals, the main function in called getNormals(). The signature of the function is this one:

~~~R
getNormals(
  period,
  id,
  latDeg,
  longDeg,
  elevM,
  averageOverTheseMonths,
  rcp = "RCP45",
  climModel = "RCM4"
)
~~~

with the following arguments:

* period: a character string representing the period. It is either "1951_1980", "1961_1990", "1971_2000", "1981_2010" up to "2071_2100" by 30-yr period.
* id: a vector with the ids of the plots
* latDeg: the latitudes of the plots
* longDeg: the longitudes of the plots
* elevM: the elevations of the plots (can contain some NA, in which case BioSim relies on a digital elevation model)
* averageOverTheseMonths a vector with some months if there is a need for aggregating the climate varibles
* rcp an representative concentration pathway (either "RCP45" or "RCP85"). By default, the RCP is set to "RCP45". This parameter has no effect for periods prior to 1991-2020.
*  climModel: a climatic model (either "RCM4", "GCM4" or "Hadley"). By default, the climatic model is set to "RCM4". This parameter has no effect for periods prior to 1991-2020. arguments in order:

Getting the normals over the 1981-2010 period for some months goes as follows:

~~~R
summerMean <- getNormals("1981_2010", locations$Name, locations$Latitude, locations$Longitude, locations$Elevation, c("June", "July", "August"))
~~~

The variables of interest are first defined in the vector variables. Then, the function getNormals is called. Note that the arguments rcp and climModel are set to the default values here. Anyway, the 1981-2010 period comes before the 1991-2020 period and consequently, these rcp and climModel arguments have no influence on the results.

The result of the above call to the function is:

~~~R
> summerMean
      id latDeg longDeg elevM       TN       TX     P
1 Quebec  46.87  -71.25   114 12.52065 23.38587 363.7
2  Sorel  46.03  -73.12    15 14.74891 25.24674 302.9
> 
~~~

The functions getMonthlyNormals and getAnnualNormals provide similar results for each month and the whole year, respectively. In both cases, the argument averageOverTheseMonths is omitted as in: 

~~~R
monthlyMeans <- getMonthlyNormals("1981_2010", locations$Name, locations$Latitude, locations$Longitude, locations$Elevation)
~~~

and

~~~R
annualNormals <- getAnnualNormals("1981_2010", locations$Name, locations$Latitude, locations$Longitude, locations$Elevation)
~~~

~~~R
> annualNormals
      id latDeg longDeg elevM         TN        TX      P
1 Quebec  46.87  -71.25   114 -0.1383562  9.331781 1319.0
2  Sorel  46.03  -73.12    15  1.6958904 11.370411 1033.4
> 
~~~

### Getting other variables in BioSIM

#### List of available models

The BioSIM application provides a large array of variables derived from the basic climate variables such as temperature and precipitation. The function getModelList() provides the list of the models that can be used in BioSIM to retrieve these derived climate variables. The function requires no argument and is simply called as follows:

~~~R 
getModelList()
~~~

~~~R
 [1] "ASCE_ETc_Daily"                                     
 [2] "ASCE_ETcEx_Daily"                                   
 [3] "ASCE_ETsz_Daily"                                    
 [4] "BlueStainVariables"                                 
 [5] "BudBurst"                                           
 [6] "CCBio_Annual"                                       
 [7] "CCBio_Monthly"                                      
 [8] "Climate_Moisture_Index_Monthly"                     
 [9] "Climate_Mosture_Index_Annual"                       
[10] "Climatic_Annual"                                    
[11] "Climatic_Daily"                                     
[12] "Climatic_Monthly"                                   
[13] "ClimaticEx_Daily"                                   
[14] "ClimaticQc_Annual"                                  
[15] "ClimaticWind_Annual"                                
[16] "ClimaticWind_Monthly"                               
[17] "DegreeDay_Annual"        
[18] "DegreeDay_Daily"                                    
[19] "DegreeDay_Monthly"                                  
[20] "EmeraldAshBorer"                                    
[21] "EmeraldAshBorerColdHardiness_Annual"                
[22] "EuropeanElmScale"                                   
[23] "FallCankerworms"                                    
[24] "FWI_Annual"                                         
[25] "FWI_Daily"                                          
[26] "FWI_Monthly"                                        
[27] "FWI_Drought_Code_Daily"                             
[28] "FWI_Drought_Code_Monthly"                           
[29] "FWI_Drought_Code_Fixe_Daily"                        
[30] "FWI_Drought_Code_Fixe_Monthly"                      
[31] "GrowingSeason"                                      
[32] "Gypsy_Moth_Seasonality"                             
[33] "HemlockLooper"                                      
[34] "HemlockLooperRemi"                                  
[35] "HemlockWoollyAdelgid_Annual"                        
[36] "HemlockWoollyAdelgid_Daily"                         
[37] "Jackpine_Budworm"                                   
[38] "LaricobiusNigrinus"                                 
[39] "MPB_Cold_Tolerance_Annual"                          
[40] "MPB_Cold_Tolerance_Daily"                           
[41] "MPB_SLR"                                            
[42] "ObliqueBandedLeafroller"                            
[43] "PlantHardinessCanada"                               
[44] "PlantHardinessUSA"                                  
[45] "Potential_Evapotranspiration_Annual"                
[46] "Potential_Evapotranspiration_Daily"                 
[47] "Potential_Evapotranspiration_Monthly"               
[48] "Potential_Evapotranspiration_Ex_Annual"             
[49] "Potential_Evapotranspiration_Ex_Daily"              
[50] "Potential_Evapotranspiration_Ex_Monthly"            
[51] "ReverseDegreeDay_Annual"                            
[52] "SnowMelt_Monthly"                                   
[53] "Soil_Moisture_Index_Annual"                         
[54] "Soil_Moisture_Index_Daily"                          
[55] "Soil_Moisture_Index_Monthly"                        
[56] "Soil_Moisture_Index_QL_Annual"                      
[57] "Soil_Moisture_Index_QL_Daily"                       
[58] "Soil_Moisture_Index_QL_Monthly"                     
[59] "SpringCankerworms"                                  
[60] "Spruce_Budworm_Biology_Annual"                      
[61] "Spruce_Budworm_Biology"                             
[62] "Spruce_Budworm_Manitoba"                            
[63] "SpruceBeetle"                                       
[64] "Standardised_Precipitation_Evapotranspiration_Index"
[65] "TminTairTmax_Daily"                                 
[66] "Tranosema_OBL_SBW_daily"                            
[67] "VaporPressureDeficit_Annual"                        
[68] "VaporPressureDeficit_Daily"                         
[69] "VaporPressureDeficit_Monthly"                       
[70] "Western_Spruce_Budworm_annual"                      
[71] "Western_Spruce_Budworm"                             
[72] "WhitemarkedTussockMoth"                             
[73] "WhitePineWeevil"                                    
[74] "Yellowheaded_Spruce_Sawfly"                   
> 
~~~

#### Description of a particular model

A description of any model available in BioSIM is available through the getModelHelp function. For instance, with the DegreeDay_Annual model, this function returns:

~~~R
getModelHelp("DegreeDay_Annual")
~~~

~~~R
Documentation for model:	Degree-Day
Copyright:	
Model input extension:	.dd
Description:
Versatile degree-day model

Weather Input Variables:	TN T TX

Input:
	Method:	Method of degree-day computation.See documentation.
	LowerThreshold:	The temperature below which accumulation stops.
	UpperThreshold:	The temperature above which the rate of growth or development begins to decrease or stop as determined by the cutoff method.
	Cutoff:	A modification in relation to the threshold. See documentation.
	FirstDate:	First date (mm/dd) of accumlation for each years
	LastDate:	Last date (mm/dd) of accumlation for each years
	SummationType:	Cumulative or not.
	DDSummation:	For reverse degree-day compatibility

Output type:	Annual

Output:
	DD (°C·d):	Degree-day. See documentation. []

Credit:
>
~~~

#### Model default parameters 

Most models have input parameters, which are set to default values. The default values can be checked using the getModelDefaultParameters function. For the DegreeDay_Annual model, the function produces this output in the console:

~~~R
getModelDefaultParameters("DegreeDay_Annual")
~~~

~~~R
 Method LowerThreshold UpperThreshold         Cutoff      FirstDate       LastDate  SummationType    DDSummation 
           "0"            "0"          "999"            "0"        "01/01"        "12/31"            "1"            "0" 
>
~~~

#### Getting the degree-days

##### For version 1.0.0

More specific climate information can be retrieved using the generateWeather function which has this signature:

~~~R
generateWeather(
    modelNames,
    fromYr,
    toYr,
    id,
    latDeg,
    longDeg,
    elevM = rep(NA, length(longDeg)),
    rep = 1,
    repModel = 1,
    rcp = "RCP45",
    climModel = "RCM4",
    additionalParms = NULL
)
~~~

with the following arguments:

* modelNames: a vector of characters. Should be one or many models listed in the available models (see Section ["List of available models"](https://github.com/RNCan/BioSimClient_R/wiki#list-of-available-models))
* fromYr: the starting date (yr) of the period (inclusive)
* toYr: the ending date (yr) of the period (inclusive)
* id: a vector with the ids of the plots
* latDeg: the latitudes of the plots
* longDeg: the longitudes of the plots
* elevM: the elevations of the plots (can contain some NA, or can be null, in which cases BioSim relies on a digital elevation model)
* isEphemeral a logical. If set to true, the generated climate is not stored on the server, which implies a greater computational burden and inconsistencies if different models are applied on the same locations. By default, the ephemeral mode is on.
* rep: number of replicates of generated climate (is set to 1 by default)
* rcp: an representative concentration pathway (either "RCP45" or "RCP85"). It is set to "RCP45" by default.
* climModel: a climatic model (either "RCM4", "GCM4" or "Hadley"). It is set to "RCM4" by default.
* additionalParms: a list of named vectors standing for the additional parameters. The default values for each model can be checked using the getModelDefaultParameters function.

Compared to previous implementations, the generateWeather function allows for multiple models to be called at once. For example, getting the degree-days above 5°C and the growing season for the 2017-2021 period based on the RCP 8.5 and the GCM4 climate model goes like this:

~~~R
addParms <- c("LowerThreshold"=5)  ### only for degree-days
myClimate <- generateWeather(c("DegreeDay_Annual","GrowingSeason"), 2017, 2021, locations$Name, locations$Latitude, locations$Longitude, locations$Elevation, rcp = "RCP85", climModel = "GCM4", additionalParms = list(addParms, NULL))
myClimate$DegreeDay_Annual
~~~

~~~R
    KeyID Latitude Longitude Elevation Rep Year      DD            DataType
1  Quebec    46.87    -71.25       114   0 2017 1797.15           Real_Data
2  Quebec    46.87    -71.25       114   0 2018 1781.00           Real_Data
3  Quebec    46.87    -71.25       114   0 2019 1603.50           Real_Data
4  Quebec    46.87    -71.25       114   0 2020 1780.70           Real_Data
5  Quebec    46.87    -71.25       114   0 2021 2044.10 Real_Data/Simulated
6   Sorel    46.03    -73.12        15   0 2017 2396.45           Real_Data
7   Sorel    46.03    -73.12        15   0 2018 2390.85           Real_Data
8   Sorel    46.03    -73.12        15   0 2019 2163.70           Real_Data
9   Sorel    46.03    -73.12        15   0 2020 2371.65           Real_Data
10  Sorel    46.03    -73.12        15   0 2021 2593.25 Real_Data/Simulated
> 
~~~

The first line sets the LowerThreshold parameter to 5 instead of its default value of 0. Note that the additionalParms argument is a list instance. We store the additional parameter for the degree-days in this list and we add a null value for the second slot since we do not want any additional parameters for the growing season. The return type is a list with two slots: one for the degree-days and one for the growing season. The DataType column specifies whether the degree-days were calculated from real or simulated data. In this case,, the simulation was run during the growing period of 2021 so that the degree-days for the years prior to 2021 are based on real data. The year 2021 is hybrid in the sense that it is based on real data up to the current date and simulated data for the rest of the year. IMPORTANT: BioSIM databases are updated on a daily basis. 


##### For versions prior to 1.0.0

More specific climate information can be retrieved using the generateModelOutput function which has this signature:

~~~R
generateModelOutput(
  modelName,
  fromYr,
  toYr,
  id,
  latDeg,
  longDeg,
  elevM = rep(NA, length(longDeg)),
  isEphemeral = T,
  rep = 1,
  rcp = "RCP45",
  climModel = "RCM4",
  additionalParms = NULL
)
~~~

with the following arguments:

* modelName: a character. Should be one of the models listed in the available models (see Section ["List of available models"](https://github.com/RNCan/BioSimClient_R/wiki#list-of-available-models))
* fromYr: the starting date (yr) of the period (inclusive)
* toYr: the ending date (yr) of the period (inclusive)
* id: a vector with the ids of the plots
* latDeg: the latitudes of the plots
* longDeg: the longitudes of the plots
* elevM: the elevations of the plots (can contain some NA, or can be null, in which cases BioSim relies on a digital elevation model)
* isEphemeral a logical. If set to true, the generated climate is not stored on the server, which implies a greater computational burden and inconsistencies if different models are applied on the same locations. By default, the ephemeral mode is on.
* rep: number of replicates of generated climate (is set to 1 by default)
* rcp: an representative concentration pathway (either "RCP45" or "RCP85"). It is set to "RCP45" by default.
* climModel: a climatic model (either "RCM4", "GCM4" or "Hadley"). It is set to "RCM4" by default.
* additionalParms: a set of additional parameters required by the model if relevant. The parameters are listed as input in the description of the model. The default values can be checked using the getModelDefaultParameters function.

**IMPORTANT: Note that function getModelOutput is now deprecated since package version 0.3.0-40 because the signature could cause some issues.** 

Getting the degree-days above 5°C for the 2017-2021 period based on the RCP 8.5 and the GCM4 climate model goes like this:

~~~R
addParms <- c("LowerThreshold"=5)
degreeDays <- generateModelOutput("DegreeDay_Annual", 2017, 2021, locations$Name, locations$Latitude, locations$Longitude, locations$Elevation, rcp = "RCP85", climModel = "GCM4", additionalParms = addParms)
degreeDays
~~~

~~~R
    KeyID Latitude Longitude Elevation Rep Year      DD            DataType
1  Quebec    46.87    -71.25       114   0 2017 1789.10           Real_Data
2  Quebec    46.87    -71.25       114   0 2018 1774.20           Real_Data
3  Quebec    46.87    -71.25       114   0 2019 1595.50           Real_Data
4  Quebec    46.87    -71.25       114   0 2020 1793.00 Real_Data/Simulated
5  Quebec    46.87    -71.25       114   0 2021 1989.80           Simulated
6   Sorel    46.03    -73.12        15   0 2017 2396.45           Real_Data
7   Sorel    46.03    -73.12        15   0 2018 2390.85           Real_Data
8   Sorel    46.03    -73.12        15   0 2019 2180.45           Real_Data
9   Sorel    46.03    -73.12        15   0 2020 2372.20 Real_Data/Simulated
10  Sorel    46.03    -73.12        15   0 2021 2474.60           Simulated
> 
~~~

The first line sets the LowerThreshold parameter to 5 instead of its default value of 0. This additional parameter is passed to the function which returns the degree-days by year for the two locations. The DataType column specifies whether the degree-days were calculated from real or simulated data. In this case,, the simulation was run during the growing period of 2020 so that the degree-days for the years prior to 2020 are based on real data, whereas those for 2021 are based on simulated data. The year 2020 is hybrid in the sense that it is based on real data up to the current date and simulated data for the rest of the year. IMPORTANT: BioSIM databases are updated on a daily basis. In 2021, the degree-days for 2020 will rely on real data only. 


### An example of script for spruce budworm development stages
 
 The file [ExampleSpruceBudworm.r](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM-R/attachment/ExampleSpruceBudworm.r) contains a script that retrieves the development stages of spruce budworms and plots the results on a graph:
 
<img src="https://user-images.githubusercontent.com/50317186/157569661-2e0b21c7-396d-424d-8a7c-e72d1374ec85.png" alt="spruceBudwormExampleWithTitle" width="500"/>

### Generating temperatures and precipitation for past periods

By default, the generateWeather function retrieves the observed climate variables up to the current date and generates climate variables based on the normals for future dates . It may happen that generating climate variables for past dates is necessary. The biosimclient.config function makes it possible to enable this feature. Here is an example:

~~~R
biosimclient.config(forceClimateGenerationEnabled = T)
ClimaticQc_Annual <- generateWeather("ClimaticQc_Annual",
                                    1981, 
                                    2010,
                                    locations$Name,
                                    locations$Latitude,
                                    locations$Longitude,
                                    locations$Elevation,
                                    rep=10)$ClimaticQc_Annual
biosimclient.config()
~~~

The first call to the biosimclient.config function enables the weather generation for past periods. Then, the generateWeather function is called on the 1981-2010 period. Instead of relying on observations, the function generates the climate variables for the period and then applies the ClimaticQc_Annual model on these variables. The final call to the biosimclient.config function resets the configuration so that observed climate variables are used by default for past periods. 

### Past and future relative humidity in BC

BioSIM can be used for retrieving the information on past climate as well as for predicting future climate. In this example, we are interested in the relative humidity in an area close to Kamloops, BC. The code sample is this one:

~~~R
require(BioSIM)
getModelHelp("Climatic_Monthly")
Weather <- generateWeather("Climatic_Monthly", fromYr = 1950, toYr = 2100, id = "Around_Kamloops", latDeg = 51, longDeg = -120)
Climatic_Monthly <- Weather$Climatic_Monthly
require(ggplot2)
ggplot() +
  geom_point(aes(y=MeanRelH, x=Year), Climatic_Monthly[which(Climatic_Monthly$Month==7),]) +
  geom_vline(xintercept = 2023) +
  ggtitle("Observed and predicted mean relative humidity in July") +
  ylab("Mean relative humidity (%)") +
  ylim(40,80)
~~~

The generateWeather function produces a list with a single entry whose name is that of the model "Climatic_Monthly". This entry is actually a data.frame instance with the monthly means from 1950 to 2100. In the call to the ggplot function, the condition "Climatic_Monthly$Month==7" produces a subset of climatic means for the month of July. The code yields this graph:

![RelHBC](https://github.com/RNCan/BioSimClient_R/assets/50317186/97c9f17d-cc31-4fb4-ac9f-6dcde8746cd7)

## Known issues 

1. The client sends http requests to BioSIM Web API. These requests are not encrypted, so that they can be visible to a third party. If the network policy of your organization does not allow for http requests (as in the NRCAN network), the client will not work. We are currently working on the implementation of secured (https) requests.

# Version history

Date | Version released | Features and bugs fixed | Comments
---------- | ---------- | ---------- | ------ 
2024-08-12 | [1.0.5](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.5.tar.gz/download) | Bug [#BioSimJava2](https://github.com/RNCan/BioSimClient_Java/issues/2)
2023-06-15 | [1.0.4](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.4.tar.gz/download) | Bug [#GH5](https://github.com/RNCan/BioSimClient_R/issues/5) | Server message is no longer displayed after each function call.
2023-06-11 | [1.0.3](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.3.tar.gz/download) | Bug [#GH2](https://github.com/RNCan/BioSimClient_R/issues/2) and Feature [#GH3](https://github.com/RNCan/BioSimClient_R/issues/3) | Observed normals for 1991-2020 are now available. Using citation("BioSIM") now provides the appropriate reference for citation.
2022-02-10 | [1.0.0](https://github.com/RNCan/BioSimClient_R/releases/download/v1.0.0/BioSIM_1.0.0.tar.gz) | Bugs [#40](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/40/), [#41](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/41/) | Refactoring to comply with the new server implementation in C#
2021-10-28 | [0.3.0-41](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.3.0-41.tar.gz/download) | Bug [#39](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/39/) | Deprecating function getModelOutput and creating new generateModelOutput function with better signature.
2021-06-07 | [0.3.0-38](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.3.0-38.tar.gz/download) | Features [#13](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/13/), [#15](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/15/), [#16](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/16/), [#18](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/18/), [#21](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/21/), [#22](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/22/), [#23](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/23/), [#25](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/25/), [#26](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/26/), [#30](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/30/), [#37](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/37/) and Bugs [#19](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/19/), [#24](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/24/), [#31](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/31/), [#34](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/34/) | Internal handling of the variables, adding a configuration function, adding a replication argument for the model in the modelOutput function. Now depends on J4R 1.1.0.
2020-08-27 | [0.2.0](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.2.0-13.tar.gz/download)  | Features [#4](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/4/), [#5](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/5/), [#6](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/6/), [#7](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/7/), [#8](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/8/), [#9](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/9/), [#10](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/10/), and [#11](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/11/) and Bug [#12](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/12/) | 
2020-05-06 | 0.1.0  | | First stable version


