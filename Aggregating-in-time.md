**NOTE: This is available in Verif 1.3**

Verif can aggregate scores in time. This can be useful if you have hourly data and want to verify 24 hour aggregated forecasts. Use the `-T` to specify how many hours to aggregate

```bash
verif ECMWF.nc MEPS.nc -m mae -T 24

```