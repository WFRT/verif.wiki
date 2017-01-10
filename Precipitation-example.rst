Short-range precipitation forecasts from the MetCoOp-ensemble
-------------------------------------------------------------

The example files show forecast from the 10-member MetCoOp ensemble, which is based on the AROME
weather model at 2.5 km resolution. Observations and forecasts are available at a selection of
Norwegian measurement stations.

.. code-block:: bash

   verif -leg Raw,Calibrated examples/raw.nc examples/cal.nc -m reliability -r 0
