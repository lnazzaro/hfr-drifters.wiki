# Processing Drifter Data

Before processing data, make sure raw drifter data is in netcdf format, structured in a similar way to the included cdl [template](https://github.com/lnazzaro/hfr-drifters/tree/master/templates). By default, data is mapped to hourly timesteps, on the hour, and removes any successive drifter locations separated by over 300 cm/s. If QC is available in raw data file, bad data, whether potentially correctable or not (flags 3 and 4) are removed before processing. See [function](https://github.com/lnazzaro/hfr-drifters/blob/master/processDrifterFiles.m) for additional options.

To output processed drifter data to a structured array in MATLAB using default options, run
`Data = processDrifterFiles(rawFileName);`

Data output will include time, lon, lat, u, and v at standard timesteps, as well as settings used for processing.

If you choose to output the processed data to a netcdf file within this function, an empty netcdf file, generated using the same cdl as was used to generate the raw data file before data was added, must already exist. The file name must be the same as well, with '-processed' appended to the end. Providing the directory containing the empty netcdf file to the function will write all processed data to that netcdf file, as in
`Data = processDrifterFiles(rawFileName, ’outputDir’, directoryWithEmptyNc);`
