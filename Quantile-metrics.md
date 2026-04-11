Quantile metrics assess quantiles of the probability distribution. The quantile level can be set using ``-q``.

## Inverse reliability diagram

The  [[reliability diagram|Threshold-metrics#reliability-diagram]] looks at exceedance probabilities for a specific threshold. The inverse reliability diagram on the other hand looks at the frequency of observations that are below a specific quantile level, as a function of threshold.

```bash
verif IFS.nc MEPS.nc -m invreliability -q 0.9
```

[[images/invreliability.png]]

## Quantile score

```bash
verif IFS.nc MEPS.nc -m quantilescore -q 0.1:0.1:0.9 -x threshold
```

[[images/quantile_score.png]]

The quantile score for quantile level 0.5 equals the half of the mean absolute error.