# UNDER CONSTRUCTION!

We're in the process of pushing and refining some new features and a large redesign of the project's code. The tutorial is now outdated. Please be patient. We should have everything updated Summer 2015.

# Simple tutorial

This is a brief tutorial to get you started with the basic features of fhxR.

I am going to assume that you, already have a [recent version of R](http://www.r-project.org) installed and are more-or-less familiar with what's what. You also need the packages `ggplot2` and `reshape2` to your R installation. Other than that, this simple tutorial assumes you have no elite hacking skills.

If you are not familiar with R, hit Google with the search "R stat tutorial", or some variation there of. You will find a plethora of useful learning material and helpful people from a wide array of backgrounds.

This tutorial describes the general capabilities for dealing with FHX fire history data in R. The code for this is found largely found in the "firehistory.R" file. You should download the [fhxR files from Github](https://github.com/ltrr-arizona-edu/fhxR/archive/master.zip) and unzip them. I will show you how to read this code into your R session below.

I suggest you open a terminal and follow along as you read this.

## General capabilities

### Reading and writing fire history data in R

To begin, open your script or R session and type:

    source("firehistory.R")

This loads the fire history code into your R session. If you are having trouble, see the "Help!" section, below.

Next, load the desired .fhx file.

    d <- read.fhx("./example_data/test_site.fhx")

"test_site.fhx" is included when I packaged this. It is nonsense data used just for this exercise. We are load this file into an `fhx` instance in R and assign it to the `d` variable.

We can also write simple FHX files from an `fhx` object in R:

    write.fhx(d, fname = "notacreativeoutputfilename.fhx")

### Manipulating fhx objects

A recent addition to this code gives us the ability to concatenate or combine `fhx` objects. So, lets say we want to combine the data from the "test_site.fhx" file with another data file. Continuing from our work above, this is a fairly straight-forward:

    other <- read.fhx("./example_data/another_test_site.fhx")
    all.fhx <- d + other

This is a deceptively simple operation. Behind the curtain, each series' observation is checked for duplicates. If a conflict pops up, R will attempt to resolve it in a reasonable manner.

It is important to keep in mind that there is a system to deal with duplicate or even conflicting results. It can be helpful, but has the potential to be frustrating, especially when dealing with unique or unclean data. In general, I've tried to create a system that will lean towards the safety of uncertainty. For example, if one file says that 1580 has an "early firescar", and the other file says 1580 has a "dormant firescar", R will then conclude that 1580 has had an "unknown firescar". Conflict between any type of scar and injury results in an "unknown injury". Estimation rings to account for pith override any type of event and in the case of conflicting outer/inner dates and bark/pith, the out/inner will be used. Given this complexity and the relative youth of this concatenating code, if you run into trouble or bugs, this may be one of the first places you should check.

As I'm sure you've noticed by now, concatenation is also very slow, especially with larger datasets. This is because no attempt has been made to vectorize the function, or better yet, implement it in C. ...It really should be written in C.

### Basic plotting

Now that we have FHX fire history data in R we can put this information to use. To plot we use the `plot()` command.

    plot(d)

![A basic plot of the d object.](http://i.imgur.com/sUJr1UG.png)

This plot gives us a "new-age" interpretation of the classic fire history plot. Solid circles indicate "solid" starting and stopping dates (i.e. "pith-date", "bark-date"). Triangles indicate any kind of fire event. You will also notice that solid lines in a series are periods when the tree is sensitive to fire events. The dotted-line indicates periods when the tree is not sensitive to fire events. Previously, inner and outer years had been plotted for each of the series. Here, we simply let the dotted and solid line segments end. It is evident enough that this is the first or last year of the series. This gives us a little more plotting space to work with. If the distance to pith is estimated, it is shown as a faint, thin line leading to a solid circle (not shown here).

#### Vertical lines on fire events

We can draw vertical lines across recorded fire events to highlight clustered fire events.

    plot(d, vline = TRUE)

![A basic plot of the d object with vlines.](http://i.imgur.com/LrO4Gl6.png)

Each fire event is given a transparent gray strip. When multiple fire events occur in the same year or in relatively close succession, the gray strip becomes progressively darker with each event. You can change the alpha level of this line by passing `plot()` the `vlinealpha` argument. The default value is 0.05.

#### "I don't like the way `ggplot2` plots"

This project uses `ggplot2` for all plotting. If you don't like the way things are plotted by default, or  you don't like the default color palette, that's okay. `ggplot2` plots are easy to modify if you have the plot object. For example, if we want to use `ggplot2`'s black and white theme, instead of the default grey theme:

```
p <- ggplot.fhx(d)
p + theme_bw()
```
`ggplot.fhx()` is secretly called whenever we use `plot()` on a `fhx` object. Here we are using `ggplot.fhx()` but we're catching the output plot object in the `p` variable. We can then chain this plot object with other `ggplot2` functions to modify it. In this case, with `theme_bw()`. The result should be a rethemed plot output to your screen.

![Rethemed plot of the d object.](http://i.imgur.com/WTrXlPk.png)

Cool, huh? You can learn more about `ggplot2` themes [here](http://docs.ggplot2.org/dev/vignettes/themes.html).

## How do I really get to my data?

You've loaded your FHX data into R and an `fhx` object. But, you're wondering how you actually get to the *data*. Where are the data frames, vectors, and numbers?

Check out `d`, the `fhx` object we've carried through this tutorial.

```
names(d)
```

This gives you a couple of names as output. These are more-or-less self-explanatory. Let's take a closer look at `rings`.

```
str(d$rings)
```

`str()` displays the basic structure of objects in R. It's telling us that `d$rings` is a `data.frame` with three columns. Again, I tried to make this self-explanatory, but this `data.frame` gives the type of observation recorded for each year and each series in the FHX data. Chances are good that this is what you are looking for.

## Help!

### What if I want to export these plots to certain specs?

Let's review the basics of R plotting.

Luckily, R is pretty good at this. Lets say you want a 5 in by 5 in PNG at 300 DPI (because low resolution and image compression are for chumps).

    png("filename.png", width = 5, height = 5, res = 300, units = "in")
    plot(d)
    dev.off()

But what if you want to edit this in vector image editing software? We can do something similar for SVG images. Need another format? This can be done with PDF, EPS, MBP or likely whatever other open format your heart desires. Just check the R man page for each function (e.g. `?svg').

### Trouble loading the firehistory.R script

If loading the R scrip is creating trouble it could be one of a few things. First, be sure that you have the `ggplot2` and `reshape2` packages installed. You can do this with:

    install.packages("ggplot2", dependencies = TRUE)
    install.pakcages("reshape2", dependencies = TRUE)

and follow the on-screen instructions.

Another possiblity is that you do not have the script within your R path, or the current working directory (CWD). `getwd()` will return R's CWD. We can then change R's CWD with `setwd()`.

### When (not "if") you find a bug...

If you do run into a problem, [file a bug report](https://github.com/ltrr-arizona-edu/fhxR/issues) or at the very least, write me a nice email. In either case be sure to describe exactly what you did, what happened and what you expected to happen. It also would be a good idea to include your data, if you can.