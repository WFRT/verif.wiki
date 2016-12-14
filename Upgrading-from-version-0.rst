There are several changes to version 1. If you have prepared input files tha tworked with v0.4.0,
then they should still work with v1.0.

However, several command-line options have changed as well as the definition of some metrics.

Changes to command-line options
-------------------------------
``-llrange`` has been changed to ``-latrange`` and ``-lonrange``
``-x locationLat`` has been changed cwtoby ``-x lat``
``-x locationLon`` has been changed to ``-x lon``
``-x locationElev`` has been changed to ``-x elev``
``-ct`` has been changed to ``-agg`
``-d start end`` has been changed to ``-d start:end`` or any other way to represent a list of
numbers in verif
``-sat`` has been changed to ``-maptype sat`` to allow for other types of map layers


Changes to metrics
------------------
``-m bias`` now means (obs - fcst), which is a more common convention than (fcst - obs).
``-m ef`` now shows fraction not percent
