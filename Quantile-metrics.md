Quantile metrics assess quantiles of the probability distribution. The quantile level can be set using ``-q``.

## Quantile score

```bash
verif IFS.nc MEPS.nc -m quantilescore -r 0.1:0.1:0.9 -x threshold
```

[[images/quantile_score.png]]