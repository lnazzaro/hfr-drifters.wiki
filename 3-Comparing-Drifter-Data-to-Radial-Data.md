# Comparing Drifter Data to Radial Data

Use [drifterVradials.m](https://github.com/lnazzaro/hfr-drifters/blob/master/stats_and_imagery/drifterVradials.m) to get statistics (N, RMSE, and r) and images for drifter data compared to one or more sets of radial data. We recommend, however, limiting plotting to no more than 2 or 3 sets of radial data to avoid overcrowding the plots. Plots include drifter track over specified time period (only if drifter data is provided) and line plots comparing nearest radial velocities at each timestamp (solid, thin lines, different color for each radial dataset) to matching rotated drifter velocities (thicker shaded lines). See function for options, including specifying radial dataset names, time range, colors, and bathymetry data. For example, to view measured radial velocities from four sites obtained from [drifter2hfr](https://github.com/lnazzaro/hfr-drifters/blob/master/drifter2hfr.m) as compared to drifter data, running

`stats = drifterVradials({radialMatches.SITE1.measured, radialMatches.SITE2.measured, radialMatches.SITE3.measured, radialMatches.SITE4.measured}, 'names', {'SITE1','SITE2','SITE3','SITE4'}, 'drifter',drifterData);`

would return a structured array (stats) with _N_, _RMSE_, and _r_ for both radial datasets, a map of the drifter track,
![drifterVradials_driftertrack](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_map.png)
a line plot over the covered time period,
![drifterVradials_lineplot](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_lineplot.png)
a line plot of the HFR minus drifter velocity component difference,
![drifterVradials_difference](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_diff.png)
and scatterplots for each set of radials comparing HFR to drifter velocity.
![drifterVradials_scatterplot](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_scatter.png)

Alternately, the two line plots can be viewed with each set of radial comparisons on its own subplot by running

`stats = drifterVradials({radialMatches.SITE1.measured, radialMatches.SITE2.measured, radialMatches.SITE3.measured, radialMatches.SITE4.measured}, 'names', {'SITE1','SITE2','SITE3','SITE4'}, 'drifter',drifterData, 'plottype','subplots');`

giving both velocity components through time
![drifterVradials_lineplot_subplot](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_lineplot_subplot.png)
and the difference through time
![drifterVradials_difference_subplot](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_diff_subplot.png)
