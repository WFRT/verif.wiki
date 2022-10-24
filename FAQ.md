### Does Verif support interpolation from grid to points?

*No, Verif requires the user to interpolate gridded forecasts to the observation points.*

###  Does Verif support spatial scores?
*No*

### How can I avoid the "double-penalty" problem with precipitation verification?

*Verif does not support spatial scores like fractions skill score, which can be used to alleviate the problem. The other option is to create Verif files where observations and forecasts have been aggregate in time. This will partially solve this issue. Check out https://github.com/WFRT/verif/wiki/Useful-scripts for a helper program to create aggregated Verif files.*