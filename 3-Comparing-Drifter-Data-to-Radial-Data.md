# Comparing Drifter Data to Radial Data

Use [drifterVradials.m](https://github.com/lnazzaro/hfr-drifters/blob/master/stats_and_imagery/drifterVradials.m) to get statistics (N, RMSE, and r) and images for drifter data compared to one or more sets of radial data. We recommend, however, limiting plotting to no more than 2 or 3 sets of radial data to avoid overcrowding the plots. Plots include drifter track over specified time period (only if drifter data is provided) and line plots comparing nearest radial velocities at each timestamp (solid, thin lines, different color for each radial dataset) to matching rotated drifter velocities (thicker shaded lines). See function for options, including specifying radial dataset names, time range, colors, and bathymetry data. For example, to compare ideal vs measured radial velocities obtained from [drifter2hfr](https://github.com/lnazzaro/hfr-drifters/blob/master/drifter2hfr.m) as compared to drifter data, running

`stats = drifterVradials({radialMatches.LOVE.ideal, radialMatches.LOVE.measured}, 'names', {'ideal','measured'}, 'drifter',drifterData);`

would return a structured array (stats) with _N_, _RMSE_, and _r_ for both radial datasets, a map of the drifter track,
![drifterVradials_driftertrack](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_ex1.png)
and a line plot over the covered time period (note that because the comparison is for the same site but different types of radials, the nearest point and rotation angle is the same for each dataset and one drifter line is hidden behind the other).
![drifterVradials_lineplot](https://marine.rutgers.edu/~nazzaro/github/hfr-drifters-wiki/drifterVradials_ex2.png)
