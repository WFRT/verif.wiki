Quantile metrics assess quantiles of the probability distribution. The quantile level can be set using ``-q``.

## Inverse reliability diagram

The reliability diagram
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