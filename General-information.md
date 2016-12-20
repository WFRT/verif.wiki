
Fair comparison
---------------

For any given plot, only cases where all inputs have forecasts available will be used. This means that the same locations, forecast dates, and forecast lead times are used in the comparison. This prevents any input from getting an advantage by including certain locations, dates, lead times that are more predictable.

How do threshold-based metrics (such as ETS) work?
--------------------------------------------------
Scores such as the equitable threat score (ETS), use data from a 2x2 contingency table.

To set the threshold, use the -r flag. Threshold-based metrics plot thresholds along the x-axis by default (instead of lead time). That is one score is computed for each threshold specified by -r. If -r is not specified, verif will automatically create thresholds based on the range of the forecasts.

Some probabilistic scores, such as the Brier score, also requires thresholds to be specified. In order to use a specific threshold, the input file must contain the CDF at that threshold. One is therefore not free to specify any threshold using -r (note that this is only true probabilistic scores, since any threshold can be used for deterministic scores like ETS). Again, if -r not specified, verif will check what thresholds are available in the file and use those.

Text or Netcdf?
---------------
While it is simpler to write your data into the text format, it is significantly slower for verif to read. This should not be a problem for small verification files (less  than 10,000 lines of data) however for larger datasets the long processing times can be irritating.