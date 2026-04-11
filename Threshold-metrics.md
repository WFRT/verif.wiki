[Reliability diagram](#reliability-diagram) &#x2022;
[Brier score and its decomposition](#Brier-score-and-its-decomposition) &#x2022;
[Brier skill score](#Brier-skill-score) &#x2022;
[Economic value](#Economic-value) &#x2022;
[Discrimination diagram](#Discrimination-diagram) &#x2022;
[Murphy diagram](#Murphy-diagram) &#x2022;

Threshold metrics look at the probability of exceeding a given threshold (e.g probability of no rain). To specify the threshold, use ``-r``. By default, the event is defined as exceeding the threshold. Use ``-b below`` to define the event as not exceeding the threshold.

Reliability diagram
-------------------

The reliability diagram requires a single threshold, which must be specified using ``-r``.  To see a reliability diagram for the 2 mm threshold, use:

```bash
verif IFS.nc MEPS.nc -m reliability -r 10.8
```

[[images/reliability.png]]

As mentioned earlier, ``-b below`` can be used to show the reliability diagram for observations below the threshold instead. To create a simpler graph that does not show the bin frequency and the uncertainty bands, use ``-simple``. To set what probability bins are shown, use ``-q`` (for example ``-q 0:0.05:1``).

Brier score and its decomposition
-----------

```bash
verif IFS.nc MEPS.nc -m bs -r 0:30
```

[[images/brier2.png]]

If no thresholds are specified, then all thresholds available as CDFs in the input files are used. 

The Brier score decomposed into reliability, resolution, and uncertainty terms can be computed using:

```bash
verif IFS.nc MEPS.nc -m bsrel -r 10.8
verif IFS.nc MEPS.nc -m bsres -r 10.8
verif IFS.nc MEPS.nc -m bsunc -r 10.8
```

These  components can be visualized in a Brier score decomposition diagram. It plots the reliability component on the x-axis, and the resolution component on the y-axis. The diagonal lines represents the total Brier score. The yellow line represents the uncertainty. Forecasts below the yellow lines do not have any skill relative to climatology.

```bash
verif IFS.nc MEPS.nc -m bsdecomp -r 10.8 
```

[[images/bsdecomp.png]]


Brier skill score
-----------------

The Brier skill score is the fractional improvement of the Brier score relative to a climatological reference
forecast (we have used the uncertainty for this):

```bash
verif IFS.nc MEPS.nc -m bss -r 0:30
```

[[images/brier_skill_score.png]]

The contribution of reliability and resolution to the brier skill score can be computed using:

```bash
verif IFS.nc MEPS.nc -m bssrel -r 10.8
verif IFS.nc MEPS.nc -m bssres -r 10.8
```

Economic value
--------------

```bash
verif IFS.nc MEPS.nc -m economicvalue -r 10.8
```

[[images/economic.png]]

Discrimination diagram
----------------------

```bash
verif IFS.nc MEPS.nc -m discrimination -r 10.8
```

[[images/discrimination2.png]]

Murphy diagram
--------------
Available in v1.3. See https://arxiv.org/abs/2301.10803 for more details.

```bash
verif IFS.nc MEPS.nc -m murphy -r 10.8
```

[[images/murphy.png]]
