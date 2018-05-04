Impact diagram
--------------

When a forecast system is upgraded (i.e. better models or better post-processing) it can be useful to see what impact the new forecasts have. This reasons for improvements can be difficult to be gleaned from basic  scores such as mean absolute error. The impact diagram helps reveal how a new system is getting better fotecasts. Are the improvements caused by better forecasts at low temperatures? Are improvements due to a reduction in a few really large errors?

.. code-block:: bash

   verif raw.nc cal.nc -m impact sp -r 0:0.5:10

[[images/impact.png]]
