## Introduction

This is the first post on the [worklogs](worklogs) for the [Data Management and Visualization][dmv] course. On this first post I will describe the dataset I've selected for the course, the research question I will try to solve and the literature I've found interesting to prepare myself for the research.

[dmv]: https://www.coursera.org/learn/data-visualization

## Dataset selection

I decided to use a different dataset from the proposed ones from the course. Last year I did a [climate visualization] where I worked with an interesting dataset: [Daily Global Weather Measurements, 1929-2009 (NCDC, GSOD)][weathermeasurements] and I've found this one more challenging and variated as well as better related with my area of expertise which is Geographical Information Systems and mapping.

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

I will start my [codebook](codebook) reviewing the stations distribution and then extract from the file system or the NOAA website a final dataset that filters only the stations and variables I will use on my research question.

The main variables to use will be:

<pre>

FIELD   DESCRIPTION

STN---  Station number (WMO/DATSAV3 number)
        for the location.

WBAN    WBAN number where applicable--this is the
        historical "Weather Bureau Air Force Navy"
        number - with WBAN being the acronym.

YEAR    The year.

MODA    The month and day.

TEMP    Mean temperature for the day in degrees
        Fahrenheit to tenths.  Missing = 9999.9
        (Celsius to tenths for metric version.)

Count   Number of observations used in 
        calculating mean temperature.

SLP     Mean sea level pressure for the day
        in millibars to tenths.  Missing =       
        9999.9
Count   Number of observations used in 
        calculating mean sea level pressure.

WDSP    Mean wind speed for the day in knots
        to tenths.  Missing = 999.9 
        (Meters/second to tenths for metric version.)
Count   Number of observations used in 
        calculating mean wind speed.

MXSPD   Maximum sustained wind speed reported 
        for the day in knots to tenths.
        Missing = 999.9
        (Meters/second to tenths for metric version.)

GUST    Maximum wind gust reported for the day
        in knots to tenths.  Missing = 999.9
        (Meters/second to tenths for metric version.)

MAX     Maximum temperature reported during the 
        day in Fahrenheit to tenths--time of max 
        temp report varies by country and        
        region, so this will sometimes not be    
        the max for the calendar day.  Missing = 
        9999.9     
        (Celsius to tenths for metric version.)
Flag    Blank indicates max temp was taken from the
        explicit max temp report and not from the              
        'hourly' data.  * indicates max temp was 
        derived from the hourly data (i.e., highest
        hourly or synoptic-reported temperature).

MIN     Minimum temperature reported during the 
        day in Fahrenheit to tenths--time of min 
        temp report varies by country and        
        region, so this will sometimes not be  
        the min for the calendar day.  Missing = 
        9999.9
        (Celsius to tenths for metric version.)
Flag    Blank indicates min temp was taken from the
        explicit min temp report and not from the              
        'hourly' data.  * indicates min temp was 
        derived from the hourly data (i.e., lowest
        hourly or synoptic-reported temperature).

PRCP    Total precipitation (rain and/or melted
        snow) reported during the day in inches
        and hundredths; will usually not end 
        with the midnight observation--i.e., 
        may include latter part of previous day.
        .00 indicates no measurable              
        precipitation (includes a trace).        
        Missing = 99.99
        (For metric version, units = millimeters
        to tenths & missing = 999.9.)
        Note:  Many stations do not report '0' on
        days with no precipitation--therefore,  
        '99.99' will often appear on these days.
        Also, for example, a station may only
        report a 6-hour amount for the period 
        during which rain fell.
        See Flag field for source of data.
Flag    A = 1 report of 6-hour precipitation 
            amount.
        B = Summation of 2 reports of 6-hour 
            precipitation amount.
        C = Summation of 3 reports of 6-hour 
            precipitation amount.
        D = Summation of 4 reports of 6-hour 
            precipitation amount.
        E = 1 report of 12-hour precipitation
            amount.
        F = Summation of 2 reports of 12-hour
            precipitation amount.
        G = 1 report of 24-hour precipitation
            amount.
        H = Station reported '0' as the amount
            for the day (eg, from 6-hour reports),
            but also reported at least one
            occurrence of precipitation in hourly
            observations--this could indicate a
            trace occurred, but should be considered
            as incomplete data for the day.
        I = Station did not report any precip data
            for the day and did not report any
            occurrences of precipitation in its hourly
            observations--it's still possible that
            precip occurred but was not reported.

SNDP    Snow depth in inches to tenths--last     
        report for the day if reported more than
        once.  Missing = 999.9
        (Centimeters to tenths for metric version.)
        Note:  Most stations do not report '0' on
        days with no snow on the ground--therefore,
        '999.9' will often appear on these days.

FRSHTT  Indicators (1 = yes, 0 = no/not          
        reported) for the occurrence during the 
        day of:
        Fog ('F' - 1st digit).
        Rain or Drizzle ('R' - 2nd digit).
        Snow or Ice Pellets ('S' - 3rd digit).
        Hail ('H' - 4th digit).
        Thunder ('T' - 5th digit).
        Tornado or Funnel Cloud ('T' - 6th       
        digit).
</pre>

## Research question

I will try to find patterns that conclude a clear change in temperature descriptors (maximum, mínimum, etc) over the years on different key stations distributed over the world. My hypothesis, as following current beliefs is that temperature is raising steadily over the years.

I will try to find correlations between those changes and other variables like precipitation (rain or snow) and storms (thunders or tornados).

## Literature

I'm not an expert on weather or geography so the literature I will review can only be a first approach to this problem that will improve over the duration of the course if needed.

The search terms used to find these articles were `Climate Change`, `weather stations` and `NCDC`.


* [GSOD]: The main page of this dataset from the USA National Climatic Data Center.
* [Houghton01]: Climate Change 2001: The Scientific Basis. Houghton, JT and Ding, Y and Griggs, DJ and Noguer, M and van der Linden, PJ and Dai, X and Maskell, K and Johnson, CA, eds. (2001) Climate Change 2001: The Scientific Basis. The Press Syndicate of the University of Cambridge.
* [Hijmans05]: Very High Resolution Interpolated Climate Surfaces For global Land Areas. Robert J. Hijmans, Susan E. Cameron, Juan L. Parra, Peter G. Jones and Andy Jarvis
* [Deschenes07]: Climate Change, Mortality, And Adaptation: evidence From Annual Fluctuations In Weather In The US. Olivier Deschênes and Michael Greenstone
* [Peterson08]: Changes in North American extremes derived from daily weather data
* [Hansen10]: Global Surface Temperature Change. J. Hansen, R. Ruedy, M. Sato and K. Lo

[GSOD]: http://www7.ncdc.noaa.gov/CDO/cdoselect.cmd?datasetabbv=GSOD&countryabbv=&georegionabbv=
[Houghton01]: http://cedadocs.badc.rl.ac.uk/981/
[Hijmans05]: http://bio.research.ucsc.edu/~barrylab/classes/climate_change/HijmansIJC2005.pdf
[Deschenes07]: http://www.nber.org/papers/w13178.pdf
[Peterson08]: http://onlinelibrary.wiley.com/doi/10.1029/2007JD009453/full
[Hansen10]: http://onlinelibrary.wiley.com/doi/10.1029/2010RG000345/full