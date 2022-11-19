This version was released XXXX, XXXX.

New/updated metrics and diagrams
--------------------
- ``-m spread`` to show the spread between two quantiles
- ``-m quantilecoverage`` to measure fraction of observations within quantile bands
- ``-m quantile`` to plot specific forecast quantiles
- ``-m threshold`` to plot specific threshold probabilities
- ``-m obsfcst`` now allows -q to plot quantiles together with obs and fcst
- ``-m fss`` now allows -x leadtime to plot fractions skill score in time

New plotting options
--------------------
- ``-af`` sets which fields are shown in annotation
- ``-afs`` sets the font size of the annotation
- ``-gc`` sets the color of the grid lines
- ``-gs`` sets the style of the grid lines
- ``-gw`` sets the width of the grid lines

New data manipulation options
-----------------------------
- ``-T``, ``-Tagg``, and ``-Tx`` aggregates observations and forecasts across time or leadtimes