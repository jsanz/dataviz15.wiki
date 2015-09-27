This week the task was related with doing some statistics with my dataset. My [selected dataset][worklog 1] was not ready to be used directly as with course proposed ones so I had to do quite a bit of coding to get it, probably going ahead of some of the course contents.

## Run the program

On this course I'm using [IPython Notebook][ipython] to document and run my python code. This allows **way more** readability. This week assignment can be reviewed [here][ipython script].

There's also a normal script version available [here][python script]. That code is readable but I encourage to use the IPython version that shows the outputs nicely.

## Run the frequency tables

On the [ipython script] there are three frequency tables executed:

* *By country*: that is, get the number of selected stations by country. A filter to show only those with more than 20 stations is applied.

* *By climate category*: The stations are on [classified climate regions], some on more than one so a frequency table to show where they are has been calculated. This will be useful to select or group by different climate conditions, even all of them are on warm areas.

* *By year count*: Not all stations have the same data, this frequency table shows how many years have been the weather stations monitoring data. This will be useful to select those with more data available.

## Summary

* By country, the country with more stations are USA, China, Japan and India, all of them with more than 50 stations on their territory. There's no null data on this column.

* By climate category: most of the data are at `Cfa` climate region, that is *Warm temperature, full humid with a hot summer*. The second most common climate region is `Cfb` *Warm temperature, full humid and warm summer*. There's no null data on this column.

* By count we see that most of the data are around 40 and 50 years (as a reminder, the stations were previously filtered to have a count over 40 years). There's no null data on this column.

## Annex

On this week assignment I had to perform some data frames filtering, new columns calculations, join between data frames, etc. All that work can be reviewed on the sections before the assignment task.

The CartoDB map is available [here][map] and the [stations] and [climate regions] datasets are public. To perform the intersection of the climate regions and the stations locations I used a Spatial SQL query that is documented on the [ipython script].

Comments and questions are welcome.

[worklog 1]: ./week-01:-bootstrap
[ipython]: (http://ipython.org/notebook.html)
[ipython script]: http://nbviewer.ipython.org/github/jsanz/dataviz15/blob/master/assignments/week02/EDA.ipynb#Descriptors-for-the-preferred-stations-data-frame
[python script]: https://github.com/jsanz/dataviz15/blob/master/assignments/week02/EDA.py
[map]: https://team.cartodb.com/u/jsanz/viz/bd9456f8-6530-11e5-b18a-0e0c41326911/public_map
[stations]: https://team.cartodb.com/u/jsanz/tables/stations/public
[climate regions]: https://team.cartodb.com/u/jsanz/tables/climate_regions/public
[classified climate regions]: http://koeppen-geiger.vu-wien.ac.at/pics/1901-1925.jpg