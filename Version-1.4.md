## Version 1.4

This is an unpublished release. This version allows ensemble data stored in files to be used by the metrics. This is an alternative to storing probabilistic forecasts on quantile and threshold probability form. The advantage of ensembles is that they can be aggregated in time with ``-T``.

**New metrics and diagrams**
- ``-m spreadskillratio``
- ``-m obsstddev`` Calculates the standard deviation of observations. Thanks to @mokrzesa.
- ``- m fcststddev`` Calculates the standard deviation of forecasts. Thanks to @mokrzesa.

**Updated metrics and diagrams**
- ``-m timeseries`` now shows individual ensemble members, if available

**Ensemble support**
- Verif now computed quantiles and threshold probabilities directly from the ensemble, if the quantile level or threshold is not available in the file