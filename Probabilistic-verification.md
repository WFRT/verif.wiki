
Probabilistic verification requires the input files to have fields that represent forecast uncertainty. There are three ways to provide this in Verif:
- As probabilities of exceeding a given threshold (e.g probability of no rain)
- As quantiles of the forecast distribution (e.g. 90th percentile)
- As ensemble members

Having ensemble members is the most flexible approach, and will allow you to generate any of the probabilistic scores. However, ensemble members typically make the verif files larger and slows down the computation of scores. An alternative is to pre-compute exceedance probabilisties for a specific set of thresholds. The disadvantage is that these thresholds cannot be chosen on the fly. If you have ensemble members, scores for any threshold or quantile level can be computed on the fly.

To see which thresholds and quantiles are available in your input files as pre-computed fields, use:

```bash
verif IFS.nc MEPS.nc --list-thresholds --list-quantiles
```

