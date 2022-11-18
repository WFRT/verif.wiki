This version was released XXXX, XXXX.

New features
------------
- ``-m obsfcst`` now allows -q to plot quantiles together with obs and fcst
- ``-m fss`` now allows -x leadtime to plot fractions skill score in time
- ``-gc`` sets the color of the grid lines
- ``-gs`` sets the style of the grid lines
- ``-gw`` sets the width of the grid lines
- ``-P``, ``-Pagg``, and ``-Px`` pre-aggregates observations and forecasts across time or leadtimes

New metrics/diagrams
--------------------
- ``-m spread`` to show the spread between two quantiles
- ``-m quantilecoverage`` to measure fraction of observations within quantile bands
- ``-m quantile`` to plot specific forecast quantiles
- ``-m threshold`` to plot specific threshold probabilities