## Version 1.0
There are several changes to version 1. If you have prepared input files that worked with v0.4,
then they should still work with v1.0.

However, several command-line options have changed as well as the definition of some metrics.

**Changes to command-line options**

- ``-x date`` has been changed to ``-x time``
- ``-llrange`` has been changed to ``-latrange`` and ``-lonrange``
- ``-x locationLat`` has been changed to ``-x lat``
- ``-x locationLon`` has been changed to ``-x lon``
- ``-x locationElev`` has been changed to ``-x elev``
- ``-x locationId`` has been changed to ``-x location`` (replacing the old -x location)
- ``-ct`` has been changed to ``-agg``
- ``-d start end`` has been changed to ``-d start:end`` or any other way to represent a list of numbers in Verif
- ``-sat`` has been changed to ``-maptype sat`` to allow for other types of map layers

**Changes to metrics**
- ``-m bias`` now means (fcst - obs), which is a more conventional than (obs - fcst).
- ``-m ef`` now shows fraction not percent

**New metrics**

- -m alphaindex
- -m performance
- -m discrimination
- -m dscore
- -m leps
- -m nsec

**New Features**

- Added a new Netcdf-based input format
- Allow forecasts to be initialized at times other than 00 UTC
- -ls to specify line styles
- -maptype to specify background map
- -xticklabels to set x-axis tick labels
- -xticks to set x-axis tick positions
- -yticklabels to set y-axis tick labels
- -yticks to set y-axis tick positions
- -type csv to output comma-separated values
- -aspect to set the aspect ratio of the axes
- -x week to aggregate data by week
- -lx to remove location ids
- -q to specify quantiles (in -m invreliability for example)

## Version 0.4
**New metrics**

- -m alphaindex
- -m performance
- -m discrimination
- -m dscore
- -m leps
- -m nsec

**New features**

- Added -cmap to specify colormap
- Added -elevrange
- Added -lc to specify line colours
- Added -legloc to specify legend location
- Added -logx and -logy to logx logarithmic axes
- Added -sat to show satellite image on maps
- Added -simple to ask for a simpler diagram, when possible
- Better handling of legend entries

## Version 0.3
**New features**

- Added -x month and -x year
- Added -m meteo
- Added -m roc
- Added -m economicvalue
- Added -m quantilescore
- Better date support:
    - Dates can be parsed in -xlim
    - Nicer date labels on the x-axis
- Prefer 3h, 6h, 12h, 24h gridline increments