## Contents

* [Introduction](#introduction)
* [Dataset selection](#dataset-selection)
* [Codebook](#codebook)
* [Research question, hypothesis and other topics](#research-question-hypothesis-and-other-topics)
* [Literature](#literature)
* [Feedback from peer reviews](#feedback-from-peer-reviews)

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

Please check my [codebook](codebook) for the list of variables that I plan to use. I will also have to review the distribution and number of years covered for each station before deciding which ones will be used for my study.

## Research question, hypothesis and other topics.

I will try to find patterns that conclude a clear change in temperature descriptors (maximum, mínimum, etc) over the years on different key stations distributed over the world. 

My hypothesis then, following current beliefs is that **temperature is raising steadily over the years**.

As as second topic, I will try to find **correlations between those changes and other weather variables** like precipitation (rain or snow) and storms (thunders or tornados).

![](http://i.imgur.com/x0ZbxmU.jpg)
_Politicians discussing global warming in Berlin, by Isaac Cordal_

## Literature

I'm not an expert on weather or geography so the literature I will review can only be a first approach to this problem that will improve over the duration of the course if needed.

The search terms used to find these articles were `Climate Change`, `weather stations` and `NCDC`.


* [GSOD]: The main page of this dataset from the USA National Climatic Data Center.
* [Houghton01]: Climate Change 2001: The Scientific Basis. Houghton, JT and Ding, Y and Griggs, DJ and Noguer, M and van der Linden, PJ and Dai, X and Maskell, K and Johnson, CA, eds. (2001) Climate Change 2001: The Scientific Basis. The Press Syndicate of the University of Cambridge.
* [Hijmans05]: Very High Resolution Interpolated Climate Surfaces For global Land Areas. Robert J. Hijmans, Susan E. Cameron, Juan L. Parra, Peter G. Jones and Andy Jarvis
* [Deschenes07]: Climate Change, Mortality, And Adaptation: evidence From Annual Fluctuations In Weather In The US. Olivier Deschênes and Michael Greenstone
* [Peterson08]: Changes in North American extremes derived from daily weather data
* [Hansen10]: Global Surface Temperature Change. J. Hansen, R. Ruedy, M. Sato and K. Lo


A review of the references cited are supportive of the hypothesis of my exercise, including it's effect on household energy consumption and mortality rates in the US ([Deschenes07]). At [Peterson08] a noticeable increase on precipitations has been also detected in the US, I will try to confirm this for other weather stations. Similarly [Hansen10] states a clear worldwide rise in temperatures.


[GSOD]: http://www7.ncdc.noaa.gov/CDO/cdoselect.cmd?datasetabbv=GSOD&countryabbv=&georegionabbv=
[Houghton01]: http://cedadocs.badc.rl.ac.uk/981/
[Hijmans05]: http://bio.research.ucsc.edu/~barrylab/classes/climate_change/HijmansIJC2005.pdf
[Deschenes07]: http://www.nber.org/papers/w13178.pdf
[Peterson08]: http://onlinelibrary.wiley.com/doi/10.1029/2007JD009453/full
[Hansen10]: http://onlinelibrary.wiley.com/doi/10.1029/2010RG000345/full


## Feedback from peer reviews

This is the feedback I received from my reviewers with a 6/8 points achieved.

### Reviewer 1

> While like you, I don't know much about weather data, I would have liked to see a brief summary of the articles you cited.

Well I did an overview after the citations.

> I gave one point in the question "Has the learner clearly stated a research question and hypothesis? " because there was no hypothesis stated in your blog.

It's in bold and after the section with *hypothesis* on the title.

### Reviewer 2

> I write with a little hesitation as you have clearly more experience with complex datasets than I do but I'll give you my thoughts anyway:
> I think a research question should be as specific as possible and you should avoid terms like [etc.], [different key stations] and [other variables like precipations] The research question could be improved by specificly indicating which temperature descriptors you will analyse, over what years and from what stations. 

About being specific, fair enough, that's good advice indeed.

Regarding the temperature, it's on the codebook the variables I will use. And finally, regarding the stations, well there's 9000 I will use course tools and lessons to extract the ones I want to use, nothing I can do on my first week.

### Reviewer 3

> Is there a pattern to changes in temperature descriptors over the years as recorded at different key weather stations around the world?

That's the hypothesis and it's also stated on the literature overview.