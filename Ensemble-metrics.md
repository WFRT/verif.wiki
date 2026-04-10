UNDER CONSTRUCTION

[PIT-histogram](#PIT-histogram) &#x2022;
[Fair CRPS](#Fair-CRPS)

PIT-histogram
-------------

The PIT histogram shows if the observation tends to fall evenly across different quantiles in the forecast distributions. It is analogous to the rank histogram for ensembles. Use the ``-m pithist`` to plot the PIT-histogram. The example dataset does not contain the PIT values and therefore this diagram cannot be shown. The ``-r`` option sets the edges for the bins.

Fair CRPS
---------

The fair continuous ranked probability score requires input files to have ensembles available. This is a "fair" version of the CRPS that takes into account the sampling uncertainty related to a limited number of ensemble members. It can be computed using:

```bash
verif IFS.nc MEPS.nc -m fcrps
```