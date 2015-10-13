# Visualizing weather conditions of Valencia, Spain

On this week I've been working on exploring the visualization of the weather of one of the stations I've been working on, continuing the work of my [previous week][weeklog 3].

This week I've got from the dataset only the weather observations for the station of Valencia. That's around 13000 observations from 1973 to 2009.

## Run the program

On this course I'm using [IPython Notebook][ipython] to document and run my python code. This allows **way more** readability. This week assignment can be reviewed [here][ipython script].

There's also a normal script version available [here][python script]. That code is readable but I encourage to use the IPython version that shows the outputs nicely.

## Visualize univariate graphs

### Quantitative variables

I've selected temperatures (mean, max and min) to render as bar charts. They were all bimodal and with simillar spreads but of course different mean values. I also used a different `seaborn` graph type to render those three variables together.

![](http://i.imgur.com/ClOJNZR.png)

Looking for a variable with a different distribution, I visualized the maximum daily wind speed, that it's skewed to the right around the mean value at 12 knots (Valencia hosted the America's cup for a reason).

![](http://i.imgur.com/vXZ44vZ.png)

### Qualitative variables

I've visualized some `True/False` variables to count the rainy and foggy days. We have a nice weather here, almost to foggy days and only 1/4 of our days are rainy.

![](http://i.imgur.com/t22vlRd.png)

## Visualize bivariate graphs

### Quantitative to qualitative

I've compared rainy days to temperature, sea level pressure and visibility. There's no correlation with the sea level pressure (we have a mild weather here without really strong sea level pressure changes) and as one could expect, rainy days have lower temperatures and lower visibility.

![](http://i.imgur.com/XaXs2fo.png)

### Quantitative to quantitative

The amount of data is reasonable (more than 13K observations) so the scatter plots look packed but still they show a clear tendency for the relation between temperature and sea level pressure and precipitation and sea level pressure.

![](http://i.imgur.com/4xqAp91.png)

On the other hand there's no correlation between the amount of precipitation and the visibility.

![](http://i.imgur.com/XV1xkeb.png)

Finally I've also tried a different bivariate plot for the mean temperature and the sea level pressure that was more informative about the distribution of both variables and the 'density' of their occurrence on this big dataset.

![](http://i.imgur.com/U8W2wt2.png)

I really recommend to take a look at the [seaborn] website and browse the gallery and the API documentation for all the parameters that these functions accept.

[weeklog 3]: ./week-03:-data-decisions
[ipython]: http://ipython.org/notebook.html
[ipython script]: http://nbviewer.ipython.org/github/jsanz/dataviz15/blob/master/assignments/week04/vizs.ipynb#Univariate-visualization
[python script]: https://github.com/jsanz/dataviz15/blob/master/assignments/week04/vizs.py
[seaborn]: https://stanford.edu/~mwaskom/software/seaborn/