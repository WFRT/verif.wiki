[Rank histogram](#Rank-histogram) &#x2022;
[Fair CRPS](#Fair-CRPS) &#x2022;
[Spread skill](#Spread-skill) &#x2022;
[Spread skill ratio](#Spread-skill-ratio)

Rank histogram
-------------

The rank histogram shows between which ensemble members the observation tends to fall between. For each case, the ensemble is sorted and the observation is given a rank based on where it ranks relative to the members:

[[images/rankhist.png]]

This plot shows that the observation too often fall in the lower and upper ranks of the ensembles. Both ensemble systems likely have too little spread. It is worth noting that a reason for this is that we are evaluating against point observations, which for wind speed in particular have very local characteristics that we do not expect a gridded model to capture.

Fair CRPS
---------

The fair continuous ranked probability score requires input files to have ensembles available. This is a "fair" version of the CRPS that takes into account the sampling uncertainty related to a limited number of ensemble members. It can be computed using:

```bash
verif IFS.nc MEPS.nc -m fcrps
```

[[images/fcrps.png]]

Spread skill
------------

This diagram shows the skill of the model (RMSE of the ensemble mean) as a function of spread (ensemble standard deviation). Use `-sp`to show the 1-to-1 line, indicating that spread matches skill on average.

```bash
verif IFS.nc MEPS.nc -m spreadskill -sp
```

[[images/spreadskill.png]]

Spread skill ratio
------------------

This diagram plots the ratio of spread to skill. Ideally, this should be 1.

```bash
verif IFS.nc MEPS.nc -m spreadskillratio
```

[[images/spreadskillratio.png]]

Note that from this and the previous figure, it is clear that both models have too little spread.
