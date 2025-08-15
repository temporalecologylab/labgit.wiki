[Get started with Swirl](https://swirlstats.com/students.html) (this includes info on installing RStudio)

[Recommended beginner Swirl courses](https://github.com/swirldev/swirl_courses#swirl-courses)

[Rstudio](https://rstudio.com/products/rstudio/download/) (we use the free version!, but see some [notes](https://github.com/temporalecologylab/labgit/wiki/R-resources-(starting-up-plus)#some-notes-on-rstudio) below)

Software Carpentry's [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder/) -- list (with links) of their courses to take

While many find they really like the Hadleyverse (tidyverse, dplyr, ggplot2 and on and on) Lizzie is actually not a big fan, nor is Geoff who recommends [this excellent overview](https://github.com/matloff/TidyverseSkeptic/blob/master/README.md) of some issues in the Hadleyverse. Maybe once reading it you too will be [all about that base](https://www.youtube.com/watch?v=yKWGUPy3n3Q) R.

[Dolph maintains a friendly website on how to get started in R](https://www.zoology.ubc.ca/~schluter/R/)

Want to learn more about why open source and its history? Check out the [Revolution OS documentary](https://www.youtube.com/watch?v=k0RYQVkQmWU&t=1s)

**Highly recommended:** This SWC (Software Carpentry) [overview of debugging](https://swcarpentry.github.io/python-novice-inflammation/11-debugging/index.html) is technically for Python, but has very little Python and code and generally applies to R.

oma, mfrow and mar [all explained here](https://www.r-graph-gallery.com/74-margin-and-oma-cheatsheet.html)

I wrote the basic steps of [making interaction plots in this issue (on 13 May 2022) ... we could organize this elsewhere and better someday.](https://github.com/lizzieinvancouver/localadaptclim/issues/16)

## How to write readable R code
These are rules according to Lizzie, they may seem anal-retentive and in some ways they are, but these formatting rules are standard for R and make your code easier to read; they communicate to others that you care about making your code readable (more info [here](https://www.khanacademy.org/computing/computer-programming/programming/writing-clean-code/pt/readable-code) and [here](https://www.freecodecamp.org/news/the-junior-developers-guide-to-writing-super-clean-and-readable-code-cd2568e08aae/)).
1. Use the assign key (<-) when appropriate instead of using the equals (=) key too much.
2. Use space where appropriate and consistently. For example use one white space after and before assign, before commas, etc..
`new.dataframe <- old.dataframe`
not ...
`new.dataframe<-old.dataframe`
3. Do not reference rows or columns by numbers, reference by names or logical subsets (this is both easier to read and much safer).
4. Don't use `T' as a shorthand for TRUE.
5. Indent four spaces for a line that wraps (or two spaces, or just something consistent).
6. Comment your code.
7. Be consistent in using underscores or dots to separate things (old.dataframe or old_dataframe), do not use both in the same file or project if you can manage it (I am bad at this, but I hope to get better).
8. Put sensible things together. For example, introduce all the variables you're about to use together versus as you think of them.

See also [SWC's Best Practices for Writing R Code](http://swcarpentry.github.io/r-novice-inflammation/06-best-practices-R/)

## R info/starting new scripts 
(Thanks for Faith for typing this up.)

Every time you make a new R file, please add a description of what is does in the README file (should be one in the folder, if not -- add one). Also when you make an R file Please annotate at the top:

* who started the script
* when it was started
* what it is for
* extra info that might be useful
* Also do some housekeeping (clear working directory and set stringsasfactors = false) before running any other code. For example, here is the start of one of R r scripts

```
# Started December 29th, but heavily based on a pervious code called TrialOneLayer that got too messy
# Started by Faith during a very cold winter break (-7C and snow)
# Napa Climate analysis code

# Questions relate to climate, and what climate variables are important for winegrapes, so I
# can ask if there has been important changes in the Nappa valley recently

# This code either runs on Midge, where is uses the larger Napa extent that runs to the coast, or it runs a small trial on
# Faith's local computer using a smaler definition of Napa Valley. The Midge version saves all the output stacks
# as .nc files, wherease the local computer version reads in an rData file. You will need to either run this code
# on Midge first or get a copy of the .nc files from someone who has.
# Either type requires tiles of min and max temps extracted from Daymet.

# housekeeping
rm(list = ls())
options(stringsAsFactors = FALSE)

# libraries
```
## Graph gallery

See [R Graph Gallery](https://r-graph-gallery.com/)

## Visualizing histograms

From Mike Betancourt:
When trying to compare two histograms with different numbers of total counts you can always just normalize by the total counts!  In fact if you normalize by the total counts * bin_width then the histogram becomes a crude density estimator in the sense that as the bin width goes to zero the bin heights will converge to the local density values.  For finite bin widths, however, you get the benefit of having an interpretable histogram.

You can get the counts from an R histogram with:
```
counts <- hist(x, breaks=breaks)$counts
counts <- counts / sum(counts)
```
if you want to use base R graphics then just call
```
hist(x, breaks=bins, prob=T)
```
The `prob=T` argument normalizes each bin by the total length of `x` and the individual bin width.  If the bins all have the same width then this is basically equivalent to normalizing by the total counts.

In the limit that the bin widths go to zero the `prob=T` histogram will converge to a probability density function, but for finite bin widths it’s really just a scaled histogram.  One _can_ interpret the scaled histogram as a density function estimator but at the same time one doesn’t _have_ to bring in this baggage and just enjoy a nice looking normalized histogram.  :-)
I’ve used transparency to decent effect for comparing two histograms — see for example the last figure in Section 4.3 of https://betanalpha.github.io/assets/case_studies/factor_modeling.html#43_Overlapping_Factor_Models_in_Action, but I don’t think that it scales well to more than two histograms.

What about overlapping a bunch Lizzie asked and Mike replied:

If I had to compare more than two histograms I would probably try to work with unfilled histograms with the common borders also removed.  See for example the output of the “line_hist_comp” function in the second figure of Section 2.2.4 in https://betanalpha.github.io/assets/case_studies/general_taylor_models.html#224_BinaryLogitLogistic_Regression.  Without removing the lines in between the bins I think that it’s too hard to differentiate the histograms without fill colors.

At the same time once you start trying to overlap more than two histograms I think that it may be useful to step back and ask what you’re actually trying to achieve in the figure.  Are you comparing all of the individual histograms to each other?  Or is there a natural baseline to which the histograms can be compared?  For example if you really want to compare different histograms of x_n values to a common baseline histogram of x_baseline values then you can create histograms of differences (x_n - x_baseline) values.  Or if there’s a natural baseline value, for example zero, then you can plot each histogram separately and then fill in the bins above (or below) zero which will quickly communicate how much each histogram is above (or below) that baseline value.

## Shiny
See also [Google Charts](https://developers.google.com/chart)

## Some notes on RStudio
I generally recommend RStudio because it provide a decent interface for R, including a structured way for you to manage your windows (and for Matlab people, it will look familiar).  That said, I see the following bad habits developing from it. If you are developing these, I encourage you to try to unlearn them now (some may be avoided/fixed by using RStudio on a larger monitor):
* Typing a ton of random code in your saved .R files. This is my biggest complaint and happens because the actual R session is a tiny rectangle in your lower left screen and so people avoid using it. But stuff like `head(df)` and other statements that just let you inspect items or check something should be in your R session and not in your .R file. Your .R file should be clean executable code.
* Visually looking at your datafiles (shown in your top right window) instead of learning how to inspect them and make sure their sizes and contents are correct (e.g., `dim(df), mode(columnname)` etc.)
* Tiny graphics that you cannot get a good look at, because they are in that tiny window. Try using RStudio on a larger monitor to avoid this problem. 
