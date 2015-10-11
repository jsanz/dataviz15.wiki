On this week I've been working on exploring the weather observations, continuing with work started [last week][weeklog 2].

## Run the program

On this course I'm using [IPython Notebook][ipython] to document and run my python code. This allows **way more** readability. This week assignment can be reviewed [here][ipython script].

There's also a normal script version available [here][python script]. That code is readable but I encourage to use the IPython version that shows the outputs nicely.

## Management decisions

Apart from all the management done previous to prepare the data, once it was loaded, I did this actions on the observations dataset in order to get a proper data frame to experiment:

* I created `id` column based on the `stn` and `wban` columns using a helper function `getId` defined previously
* I created `date` column based on `year` and `monthday` columns using a helper function `getDateTimeFromRow` defined previously
* I set up a multi-indexed data frame using those two columns
* I left zero padded the column `frshtt` in order to have all the flags for this column ready to be processed.
* I created this columns with domain `True/False` based on the `frshtt` column: `fog`, `rain`, `snow`, `hail`, `thunder` and `tornado`
* I created columns for `temp`, `max` and `min` with the `NaN` values  
* Then I set up the final values for the temperatures columns converting to numeric and dividing by 10 following the [codebook](codebook) guidelines.

## Frequency distributions

I've created the following frequency distributions:

* I've checked the frequency distributions (normalized) for the `koppen` column (climatic regions)
* I've checked the frequency of tornadoes and thunders for the whole dataset
* I've recoded the temperature column using quartiles
* Finally to get the cuts I've grouped by the recoded column and obtained the maximum value for the temperature.

## Summary

Except for the temperatures, the variables analysed the data seems correct, no missing values are present and further analysis can be made with different grouping approaches in order to detect differences over the climatic regions and the dates taken as a year range or grouping over different periods of the year. On the other hand, there's some problem not yet detected on the parsing of the temperatures because the values doesn't make sense. 

I'm still figuring out what's wrong with the data reading because the temperature range is too low but as for the assignment objectives, I think the results presented show the different procedures expected. The data-set is huge and not easy to manage, with more than a million of observations some caution needs to be taken to perform data in a reasonable amount of time.

[weeklog 2]: ./week-02:-running-first-program
[ipython]: http://ipython.org/notebook.html
[ipython script]: http://nbviewer.ipython.org/github/jsanz/dataviz15/blob/master/assignments/week03/EDA%202.ipynb#Getting-the-observations-for-the-selected-stations
[python script]: https://github.com/jsanz/dataviz15/blob/master/assignments/week03/EDA%202.py