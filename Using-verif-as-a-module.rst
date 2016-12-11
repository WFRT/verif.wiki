verif can also be used as a module within python.

Reusing metrics
---------------

Example computing ETS for a set of observations and forecasts exceeding 2.0:

.. code-block:: python

   import numpy as np
   import verif.data
   import verif.input
   import verif.interval
   import verif.metric

   # Set up random forecasts and observations
   obs = np.random.randn(100,20,5)
   fcst = obs + np.random.randn(100,20,5)*0.2 + 0.3

   metric = verif.metric.Ets()
   # Set up the interval [2.0, infinity]
   interval = verif.interval.Interval(2.0, np.inf, True, True)

   ets = metric.compute_from_obs_fcst(obs, fcst, interval)

This will work for any metric class that is a subclass of Contingency

Reusing plots
-------------

.. code-block:: python

   import numpy as np
   import verif.data
   import verif.input
   import verif.metric
   import verif.variable

   # Set up random forecasts and observations
   obs = np.random.randn(100,20,5)
   fcst = obs + np.random.randn(100,20,5)*0.2 + 0.3
   variable = verif.variable.Variable("Temperature", "Degrees C")
   input = verif.input.Fake(obs, fcst, variable=variable)
   data = verif.data.Data(input)

   # Create output
   metric = verif.metric.Ets()
   output = verif.output.Standard(metric)
   output.axis = verif.axis.Threshold()
   output.thresholds = range(-5,6)
   output.plot(data)
