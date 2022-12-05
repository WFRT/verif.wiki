**Note: Under development**

Here is a list of datasets that can be used with Verif and what they contain. They are fully described below. If you have an interesting dataset that you would like to contribute, contact Thomas at thomasn "at" met "dot" no.

|Dataset|Parameter|Provider|Leadtimes|Links|
|-|-|-|-|-|
|[Nordic forecasts](#nordic)|6h precipitation|MET Norway|1-60h|[raw.nc](raw.nc) [cal.nc](cal.nc)|
|[Crowdsourced observations](#crowdsources-observations)|1h precipitation| MET Norway|0h|[raw.nc](raw.nc) [cal.nc](cal.nc)|
|[Nowcasting](#nowcasting)|1h precipitation|MET Norway|1-2h|nwp.nc, radar_advection.nc, persistence.nc|

L=Number of locations, LT=number of leadtimes, D=includes deterministic forecasts, P=includes probabilistic forecasts.

## Nordic

Short-range 6h accumulated precipitation forecasts over Norway. Includes 254 locations, 60 leadtimes, and 2 years of data. The dataset consists data from a high resolution weather model (MetCoOp Ensemble, MEPS) and post-processed forecasts from the ECMWF.

## Crowdsourced observations

This dataset allows you to assess the accuracy of crowdsource weather measurements from Netatmo. It contains precipitation measurements from Netatmo as the "forecast" and measurements from WMO-complient stations as the "observed".

## Nowcasting

This dataset gives you the chance to evaluate MET Norway's precipitation nowcast. It is a data-driven model based on advecting radar-derived precipitation. A comparison forecast is also provided from MET Norway's operational NWP modelling system (MEPS).