**NOTE: This is available in Verif 1.3**

Verif can aggregate scores in time. This can be useful if you have hourly data and want to verify 24 hour aggregated forecasts. Use the `-T` to specify how many hours to aggregate and `-Tagg` to specify how to aggregate the hours. Aggregation functions are described [here](Basic-usage#specifying-aggregating-function).

It typically makes sense to exclude the leadtimes that are shorter than the aggregation period (using -o).

```bash
verif ECMWF.nc MEPS.nc -m mae -T 24 -Tagg max -o 24:48
```

![](images/aggregate.png)

By default, aggregation is performed across leadtimes, however you can also aggregate across times using `-Tx time`.

Change in time
--------------
`-Tagg` additionally supports ``change``, which computes the change in value between the last and first value in the time interval. If the file has 6 hours timesteps, then `-T 12 -Tagg change` effectively gives you the 6 hour rate of change. This may be confusing, but the point is that there are only two timesteps within that time period, and therefore it becomes a 6 hour rate of change.

A particularly useful verification metric for temperature in 6-hour files is `-T 30 -Tagg change`, as this rate of change is not affected by diurnal signals, and measures how good the forecasting system is at forecasting how different tomorrow's weather is than today's.

``-Tagg abschange`` gives the absolute value of change in time.