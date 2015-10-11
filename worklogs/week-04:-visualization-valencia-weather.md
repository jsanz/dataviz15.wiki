On this week I've been working on exploring the visualization of the weather of one of the stations I've been working on, continuing the work of my [previous week][weeklog 3].

## Run the program

On this course I'm using [IPython Notebook][ipython] to document and run my python code. This allows **way more** readability. This week assignment can be reviewed [here][ipython script].

There's also a normal script version available [here][python script]. That code is readable but I encourage to use the IPython version that shows the outputs nicely.

## Visualize univariate graphs

### Quantitative variables

I've selected temperatures (mean, max and min) to render as bar charts. They were all centered and with simillar spreads but of course different mean values. I also used a different `seaborn` graph type to render those three variables together.

![](http://i.imgur.com/zW2RVnJ.png)

Looking for a variable with a different distribution, I visualized the maximum daily wind speed, that it's skewed to the left around the mean value at 12 knots (Valencia hosted the America's cup for a reason).

### Qualitative variables

I've visualized some `True/False` variables to count the rainy and foggy days. We have a nice weather here, almost to foggy days and only 1/4 of our days are rainy.

![](http://i.imgur.com/FsuRA4f.png)

## Visualize bivariate graphs

### Quantitative to qualitative

I've compared rainy days to temperature, sea level pressure and visibility. There's no correlation with the sea level pressure (we have a mild weather here without really strong sea level pressure changes) and as one could expect, rainy days have lower temperatures and lower visibility.

![](http://i.imgur.com/DyNF6XA.png)

### Quantitative to quantitative

I've tried to find correlation between seal level pressure and temperature and precipitation without success. Actually the lack of correlation of the precipitation and sea level confirms the categorical variable for rainy days.

On the other hand the comparison of precipitation and visibility confirmed the conclusion extracted from the categorical variable.

![](http://i.imgur.com/hBUCS0G.png)

[weeklog 3]: ./week-03:-data-decisions
[ipython]: http://ipython.org/notebook.html
[ipython script]: http://nbviewer.ipython.org/github/jsanz/dataviz15/blob/master/assignments/week04/vizs.ipynb#Univariate-visualization
[python script]: https://github.com/jsanz/dataviz15/blob/master/assignments/week04/vizs.py