Figure title
------------

To set the title of the figure, use ``-title``.

Font sizes
----------

There are three types of font sizes that can be specified:

- ``-legfs`` is used for the legend
- ``-labfs`` is used for the x and y axis labels
- ``-tickfs`` is used for the axis tick labels

.. code-block:: bash

   verif ECMWF.nc MEPS.nc -m obsfcst -legfs 20 -labfs 8 -tickfs 15

Mathematical expression in labels
---------------------------------
Verif supports the use of Latex expressions in all labeling (-title, -xlabel, -ylabel, -leg). Simply wrap the expression with $ signs. Here is an example:

.. code-block:: bash

   verif ECMWF.nc MEPS.nc -m obsfcst -title "Example title $\sum_{i=0}^3$"

