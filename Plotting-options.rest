Lines in the graph can be customized

**Legend**

The entries in the legend are by default set to the filename of the input files. These can be overridden using the -leg option:

.. code-block:: bash

   verif examples/raw.nc examples/cal.nc -m obsfcst -leg Raw,Calibrated

The legend strings provided will be applied to the files in the order they are listed.

Other legend-specific options are -legloc and -legfs, which sets where on the graph to place the legend and what font-size to use respectively.

**Line colors and styles**
The lines are cycled through a set of predefined colors and styles. These can be overridden using -lc (line colors) and -ls (line styles), for example:

.. code-block:: bash

   verif examples/raw.nc examples/cal.nc -m obsfcst -lc red,[0.1,0.1,0.9] -ls *-,s

Colors can be specified by name, a red/green/blue triplet, or a number between 0 and 1 (gives various shades of grey). For line styles, both a marker and line can be specified. o- means a solid line with a circle, s-- means squares on a dashed line. If no line is provided then only the marker will appear (e.g. s means just a square).

