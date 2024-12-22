The entries in the legend are by default set to the filename of the input files. These can be overridden using the ``-leg`` option:

.. code-block:: bash

   verif ECMWF.nc MEPS.nc -m obsfcst -leg ECMWF,MEPS

The legend strings provided will be applied to the files in the order they are listed. I.e., ECMWF.nc gets labeled ECMWF and MEPS.nc labeled MEPS.

Other legend-specific options are ``-legloc`` and ``-legfs``, which sets where on the graph to place the legend and what font-size to use respectively. ``-legloc`` supports "best", "upper_right", "upper_left", "lower_left", "lower_right", "right", "center_left", "center_right", "lower_center", "upper_center", "center".