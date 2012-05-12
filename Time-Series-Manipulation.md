# scikits.timeseries integration

It has been [agreed upon on the Mailing List](http://old.nabble.com/Status-of-TimeSeries-SciKit-to32139728.html), that functionality of the [TimeSeries Scikit](http://pytseries.sourceforge.net/) into Pandas.
This page shall list

* workflows in different fields of science
* required functionality
* link to already developed code as input

Maybe that needed functionality already exists with pandas.
In this case, useful examples are needed.

# Workflows
Please list your workflows below in order to enable fellow developers to consider your use case.

# Required Functionality from TimeSeries Scikit

The following functions from the scikit shall be ported to pandas:

* [Loading a TimeSeries from a text file](http://pytseries.sourceforge.net/core.timeseries.io.html#loading-a-timeseries-from-a-text-file) for conveniently read a timeseries from a ASCII file.
* [convert_to_annual](http://pytseries.sourceforge.net/generated/scikits.timeseries.extras.convert_to_annual.html#scikits-timeseries-extras-convert-to-annual). E.g. for easily taking annual averages considering leap days.
* Easy [save time series to HDF](http://pytseries.sourceforge.net/lib.database.html#pytables-hdf5)
* DONE [Plotting with automatic tick and label formatting](http://pytseries.sourceforge.net/lib.plotting.html)
* [Reporting ](http://pytseries.sourceforge.net/lib.report.html) that considers lag, offset, nodata, date formatting, leap year, aggregated years.

# Additional functionality

Following functionality could be added for convenient timeseries manipulation:

* support for aggregated series: e.g. long-term averages of hourly data