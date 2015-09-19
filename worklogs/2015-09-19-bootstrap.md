## Dataset selection

I decided to use a different dataset from the proposed ones from the course. Last year I did a [climate visualization] where I worked with an interesting dataset: [Daily Global Weather Measurements, 1929-2009 (NCDC, GSOD)][weathermeasurements].

This dataset is *way more* complex than the typical just one CSV files of the course proposal. To download this dataset you need to set up an Amazon EC2 server instance and attach to it an EBS volume (like a hard disk in the cloud) so you get access to a file structure. Once I set up the server and mounted this volume, I downloaded all the files and stored on my own work station. The dataset is formed by 404.871 files (around 16GB of data) so this won't be trivial to process.

If uploaded to the [data folder] of the repo the documents that describe the dataset, being of special interest the [readme] file that describes the variables (columns) of data available for every station.

It's actually possible to retrieve even more updated data using directly the [NOAA] web application so I will double check because in theory the Amazon dataset has been curated and improved by [infochimps]


[climate visualization]: http://climate-viz.jorgesanz.net/
[weathermeasurements]: https://aws.amazon.com/datasets/daily-global-weather-measurements-1929-2009-ncdc-gsod/?tag=datasets%23keywords%23climate
[data folder]: https://github.com/jsanz/dataviz15/tree/master/data/ncdc
[readme]: https://github.com/jsanz/dataviz15/blob/master/data/ncdc/readme.txt
[NOAA]: http://www7.ncdc.noaa.gov/CDO/cdoselect.cmd?datasetabbv=GSOD&countryabbv=&georegionabbv=
[infochimps]: http://www.infochimps.com/

## Codebook

I will start my [codebook](codebook) reviewing the stations distribution and then extract from the file system a final dataset that filters only the stations and variables I will use on my research question.

## Research question

I will try to find patterns that conclude a clear change in temperature descriptors (maximum, mínimum, etc) over the years on different key stations distributed over the world. I will try to find correlations between those changes and other variables like precipitation (rain or snow) and storms (thunders or tornados).


