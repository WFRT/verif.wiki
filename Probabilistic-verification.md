[Reliability diagram](#reliability-diagram) &#x2022;
[Brier score and its decomposition](#Brier-score-and-its-decomposition) &#x2022;
[Brier skill score](#Brier-skill-score) &#x2022;
[Economic value](#Economic-value) &#x2022;
[Spread-skill diagram](#Spread-skill-diagram) &#x2022;
[Discrimination diagram](#Discrimination-diagram) &#x2022;
[Murphy diagram](#Murphy-diagram) &#x2022;
[PIT-histogram](#PIT-histogram) &#x2022;
[CRPS](#CRPS)

Probabilistic verification requires the input files to have fields that represent forecast uncertainty, which there are three ways:
- ensemble members
- exceedance probabilities for thresholds
- quantile forecasts

Having ensemble members is the most flexible approach, and will allow you to generate any of the probabilistic scores. However, ensemble members typically make the verif files larger and slows down the computation of scores. An alternative is to pre-compute exceedance probabilisties for a specific set of thresholds. The disadvantage is that these thresholds cannot be chosen on the fly. If you have ensemble members, scores for any threshold or quantile level can be computed on the fly.

To see which thresholds and quantiles are available in your input files, use:

```bash
verif ECMWF.nc MEPS.nc --list-thresholds --list-quantiles
```

The following metrics and diagrams require one or more thresholds or quantiles, which are specified using ``-r`` and ``-q`` respectively.

Reliability diagram
-------------------

The reliability diagram requires a single threshold, which must be specified using ``-r``.  To see a reliability diagram for the 2 mm threshold, use:

```bash
verif ECMWF.nc MEPS.nc -m reliability -r 10.8
```

[[images/reliability.png]]

As mentioned earlier, ``-b below`` can be used to show the reliability diagram for observations below the threshold instead. To create a simpler graph that does not show the bin frequency and the uncertainty bands, use ``-simple``. To set what probability bins are shown, use ``-q`` (for example ``-q 0:0.05:1``).

Brier score and its decomposition
-----------

```bash
verif ECMWF.nc MEPS.nc -m bs
```

[[images/brier2.png]]

If no thresholds are specified, then all thresholds available as CDFs in the input files are used. 

The Brier score decomposed into reliability, resolution, and uncertainty terms can be computed using:

```bash
verif ECMWF.nc MEPS.nc -m bsrel -r 10.8
verif ECMWF.nc MEPS.nc -m bsres -r 10.8
verif ECMWF.nc MEPS.nc -m bsunc -r 10.8
```

These  components can be visualized in a Brier score decomposition diagram. It plots the reliability component on the x-axis, and the resolution component on the y-axis. The diagonal lines represents the total Brier score. The yellow line represents the uncertainty. Forecasts below the yellow lines do not have any skill relative to climatology.

```bash
verif ECMWF.nc MEPS.nc -m bsdecomp -r 10.8 
```

[[images/bsdecomp.png]]


Brier skill score
-----------------

The Brier skill score is the fractional improvement of the Brier score relative to a climatological reference
forecast (we have used the uncertainty for this):

```bash
verif ECMWF.nc MEPS.nc -m bss
```

[[images/brier_skill_score.png]]

The contribution of reliability and resolution to the brier skill score can be computed using:

```bash
verif ECMWF.nc MEPS.nc -m bssrel -r 10.8
verif ECMWF.nc MEPS.nc -m bssres -r 10.8
```

Economic value
--------------

```bash
verif ECMWF.nc MEPS.nc -m economicvalue -r 10.8
```

[[images/economic.png]]

Spread-skill diagram
--------------------

The spread of a forecast's distribution should be an indicator of how skillful the (median of the) forecast is. A narrow distribution should correspond to forecasts that are more skilled. To check this, the spreadskill diagram can be used:

```bash
verif ECMWF.nc MEPS.nc -m spreadskill -sp
```

[[images/spread_skill.png]]

Verif uses the quantile information in the files. As spread it will use the width of the largest quantiles available. In this case it is the width between the 10th and 90th percentile. As skill, Verif uses the RMSE of the median of the distribution. To change which quantiles are used, use ``-q``. As with some other metrics, this diagram bins the x-axis, and the edges can be specified using ``-r``.

The ideal line (``-sp``) shows the expected RMSE of a Gaussian variable with the given width.

Discrimination diagram
----------------------

```bash
verif ECMWF.nc MEPS.nc -m discrimination -r 10.8
```

[[images/discrimination2.png]]

Murphy diagram
--------------
Available in v1.3. See https://arxiv.org/abs/2301.10803 for more details.

```bash
verif ECMWF.nc MEPS.nc -m murphy -r 10.8
```

[[images/murphy.png]]

PIT-histogram
-------------

The PIT histogram shows if the observation tends to fall evenly across different quantiles in the forecast distributions. It is analogous to the rank histogram for ensembles. Use the ``-m pithist`` to plot the PIT-histogram. The example dataset does not contain the PIT values and therefore this diagram cannot be shown. The ``-r`` option sets the edges for the bins.

CRPS
----

The continuous ranked probability score can be computed in two ways.

1. Precompute CRPS on your own and include it as a variable in the input files. If the field is called 'crps', then use the following:

```bash
verif file.nc -m crps
```

Any name can be used for these pre-computed fields, but it has to match the name used after ``-m`` and it cannot be the name of an existing metric (e.g. rmse).

2. Use the Brier score for multiple thresholds. 
