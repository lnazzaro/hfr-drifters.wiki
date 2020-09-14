Welcome to the hfr-drifters wiki!

**Introduction**

This toolbox uses drifter data in netcdf format, structured as in the cdl included as a [template](https://github.com/lnazzaro/hfr-drifters/tree/master/templates). If the raw data is available in this format, [processDrifterFiles.m](https://github.com/lnazzaro/hfr-drifters/blob/master/processDrifterFiles.m) will read the data in from that file and calculate locations and velocities at timestamps matching HF radar data, with the option to add them to a separate netcdf file.

The output from processDrifterFiles.m can be fed to [drifter2hfr.m](https://github.com/lnazzaro/hfr-drifters/blob/master/drifter2hfr.m) to collect HFR radials and/or totals data at matching locations and timestamps to the processed drifter data. This can be run multiple times for different datasets, for example to compare different levels of quality control.

Functions included in [stats_and_imagery](https://github.com/lnazzaro/hfr-drifters/tree/master/stats_and_imagery) subdirectory generate statistics and imagery for one or more comparisons of drifter data paired with radial datasets, or drifter data paired with totals datasets.

Other requirements: [HFR-Progs](https://github.com/rowg/hfrprogs) (https://github.com/rowg/hfrprogs)
