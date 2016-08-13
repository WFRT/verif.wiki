* Use ``--option`` instead of ``-option`` for multicharacter options
* Change definition of bias to (fcst - obs) instead of (obs - fcst)
* Find a way to pass plot-specific options (that only some plots need)
* Flip the red-white-blue colorscheme for bias such that blue are the lower values (better for temperature)
* Add a verbose option -v to show debugging information

Done
* Use ``-d start,end`` instead of ``-d start end``
* Rename ``Common.py`` to ``Util.py``
* Use ``-x lat`` instead of ``-x locationLat`` (same for lon and elev)