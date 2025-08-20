## Making pretty graphics and talks 
* There are a number of free vector files (e.g. in .svg or .ai format) available to download in different websites (https://www.freepik.com/vectors/illustrations and similar ones). I tend to search for the topic or silhouette I'm interested in and then download those without copyright and usually modify them after in illustrator. 
* Dan suggested [Creazilla](https://creazilla.com/) for images also.
* I use mostly Inkscape fod my figures, which is the freecode version of Adobe creator/Illustrator. The icons and image usually I do myself in inkscape too (having a stylus touch screen helps).
* In 2024, Justin made amazing images and wrote: I use a drawing programme called Krita (free!) which is basically like Photoshop or ClipStudio but without the cost of subscription, along with a drawing tablet.

* For my figures, I use R with the ggplot2 package. Once I have the backbone, I use the program GIMP to change the colors and distribution if I place multiple graphs in one figure. I use this program because it is free, but photoshop or illustrator can do the same. For the presentations, I only use power point with lots of photos. Sometimes having inspiration helps to know how to present data (see below links):
* [This is a good guideline for graphs in R (using ggplot or base R)](https://r-graph-gallery.com/index.html)
* [This has lots of color palettes that you can use in your figures](https://colorpalettes.net/category/orange/page/5/)
* [This is a good way to find the best way to present your data accordingly to what you have.](https://datavizproject.com/)

### Finding some nice color palettes!
https://www.color-hex.com/color-palettes/

https://colorhunt.co/



## Phylogenetics!
[Luke Harmon and Liam Revell wrote a book that explains it all](https://bio.libretexts.org/Bookshelves/Evolutionary_Developmental_Biology/Phylogenetic_Comparative_Methods_(Harmon))

## Finding articles not available through UBC library
* [SciHub](https://sci-hub.live/)
* [Request via UBC document delivery](https://ill-docdel.library.ubc.ca/login)

## Reviewing
There's likely good info online. Some of the discussion [here](https://dynamicecology.wordpress.com/2025/06/10/youre-probably-why-it-takes-so-long-for-your-paper-to-get-reviewed-and-your-excuses-are-bad/) is good IMHO (says Lizzie), most especially:

"As an editor, the things I wanted out of a review were:
- A brief recap of what the reviewer thinks the paper says
- An assessment of novelty and importance
- A description of any major flaws (i.e. broken science)
- Some helpful feedback on how to improve the paper (primarily to communicate better or make the results more convincing)

That is probably a more focused list than a lot of people do. I have in a few cases gotten back a document that was edited and marked up as if it was a PhD adviser giving edits of a student’s first draft. Not only is that too much work, but that is actually inappropriate and outside the role of peer review."

## Bud/leaf temp R function

My friend Alana Chin says, "This might be a really nice tool to add leaf/bud temp into phenology models. From Matthew Gilbert, who would calculate it right if anyone could." GitHub - MatthewGilbertUCD/RefTleaf: A R function to calculate a Reference Leaf Temperature given environmental inputs https://github.com/MatthewGilbertUCD/RefTleaf 

## Travis

Someday we could want to want [Travis](https://travis-ci.org/), Will P says "I'm not sure I would use it for anything other than package development, but I find it (combined with something like coveralls for tests) tremendously useful when doing group projects. I have a "I won't merge unless it all passes" rule, which is extremely helpful given GitHub automatically incorporates all that stuff."

Travis recs from Carl B. -- For Travis, I probably ought to have better getting started guide.  The `usethis::use_travis()` function (from the usethis package) will automate the setup from R for you for the most part; though it is geared to checking full-blown R packages.  I use travis in my class & research group in a more lightweight way, just making sure that any .Rmd notebooks it finds can render successfully.  Here's an example template repo for my class: https://github.com/espm-157/climate-template .  Not sure if that is much help.  

The official travis docs: https://docs.travis-ci.com/user/languages/r/ are an okay reference, but not very beginner friendly.  Hadley's book also has a bit of info, but again more aimed at full packages.  http://r-pkgs.had.co.nz/check.html#travis 

## Stats courses
[Recommended Coursera basic stats class](https://www.coursera.org/learn/stanford-statistics?action=enroll)

## Icebreaker questions
[A giant list, thanks to Dorris Scott for pointing me to this.](https://museumhack.com/list-icebreakers-questions/)

## Climate stuff
_Temporal versus spatial scales in climate requested from Ben Cook in fall 2020:_

You mean something like the figure 10.24 from here:
	https://www.eoas.ubc.ca/books/Practical_Meteorology/prmet102/Ch10-forces_winds-v102b.pdf

It’s from here (a free, excellent algebra based introduction to atmospheric science):
	https://www.eoas.ubc.ca/books/Practical_Meteorology/


_Is spring and fall climate linear? I asked Ben, and he replied:_

So, I’m not sure if I’ve seen any references for that. I have seen people approximate the full seasonal cycle in temperatures using a simple sinusoidal model to test certain hypotheses. For example (see their Figure 2):
	https://journals.ametsoc.org/jcli/article/13/24/4229/29443

The descending/ascending limbs of a sinusoid can be closely approximated as linear (depending where you start or end), so maybe that’s enough? I guess if you really wanted to push back on this critique, if they were really hard core about it, is you could compare your linear model in the figures you sent against something more complex and use the fit and information criteria to show that a linear model really is the best approximation. 