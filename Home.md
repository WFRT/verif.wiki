About Verif
-----------

Verif is a command-line tool that lets you verify the quality of weather forecasts for point locations. It can also compare forecasts from different forecasting systems (that have different models, post-processing methods, etc).

The program reads files with observations and forecasts in a specific format (see "Input files" below). The input files contain information about dates, forecast lead times, and locations such that statistics can be aggregated across different dimensions. To ensure a fair comparison among files, Verif will discard data points where one or more forecast systems have missing forecasts. Since Verif is a command-line tool, it can be used in scripts to automatically create verification figures.

This tutorial will cover most of the metrics and options found in verif. Many of the metrics supported by verif are described in detail on the `WWRP/WGNE Joint Working Group on Forecast Verification Research website <http://www.cawcr.gov.au/projects/verification/>`_.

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