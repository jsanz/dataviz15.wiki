This is the codebook for the course. 

## Variables

The observations are stored on a structure like this:

- For every year there's a folder ranging from 1929 to 2009
- On every folder there's a file for every station with records
- Observations are stored on a text file with values of fix width so some processing will be needed to read them

So far, these will be the variables used for the analysis.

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

## Stations description

The stations are stored on a CSV, text and XLS formats on the [data folder].

<pre>
"USAF","WBAN","STATION NAME","CTRY","FIPS","STATE","CALL","LAT","LON","ELEV(.1M)"
"000000","99999","NYGGBUKTA GREENLAND- STA","GL","GL","","","+73483","+021567","+00030"
"000010","99999","JAN HAYEN","NO","NO","","","+70983","-007700","+00229"
"000020","99999","ISFJORD RADIO SPITZBERGEN","NO","NO","","","+78067","+013633","+00079"
"000030","99999","BJORNOYA BARENTS SEA","NO","NO","","","+74467","+019283","+00290"
...
</pre>

The columns variables described below:

<pre>
USAF = Air Force Datsav3 station number
WBAN = NCDC WBAN number
CTRY = WMO historical country ID, followed by FIPS country ID
ST = State for US stations
CALL = ICAO call sign
LAT = Latitude in thousandths of decimal degrees
LON = Longitude in thousandths of decimal degrees
ELEV = Elevation in tenths of meters
</pre>

[data folder]: https://github.com/jsanz/dataviz15/tree/master/data/ncdc