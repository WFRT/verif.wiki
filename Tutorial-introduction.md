This tutorial aims to cover most of the command-line flags in Verif.

Download example files
-------------
To do the tutorial you need to download two example files: A [[raw|https://github.com/WFRT/verif/raw/example/examples/raw.nc]] and [[calibrated|https://github.com/WFRT/verif/raw/example/examples/cal.nc]] file.

About the dataset
-----------------

The example files include precipitation forecasts and observations for 147 stations across Norway. The forecasts are from the operational weather models used by the Norwegian Meteorological Institute (MET) and Swedish Meteorological and Hydrological Institute (SMHI). Forecasts are from the 10-member MetCoOp ensemble, which is based on the AROME weather model at 2.5 km resolution. Observations come from a subset of MET's weather stations across Norway. The dataset includes 6 hour precipitation for the Oct-Dec 2016 time period and for forecast lead-times 6 to 36 hours.

The dataset contains both deterministic and probabilistic forecasts, which will allow you to test many features of Verif. 
The map below shows what locations are included in the dataset.
[[images/map.jpg]]

Raw and calibrated files
------------------------

The raw.nc file are direct model output. The deterministic forecast is the ensemble median and probabilistic forecast are computed using the fraction of ensemble members above each threshold. cal.nc uses a zero-adjusted Gamma distribution, where its three parameters are set by:
- mean = a + b * ensemble_mean^(1/3)
- variance = c + d * ensemble_mean
- Pr[Precip = 0] = e + f * ensemble_mean + g * ensemble_fraction + h * ensemble_mean^(1/3)

Coefficients a-h are constant throughout the country, but vary with leadtime. They have been optimized to produce optimal results for the stations in the dataset. We will use Verif to investigate the performance of this calibration scheme against the raw forecasts.