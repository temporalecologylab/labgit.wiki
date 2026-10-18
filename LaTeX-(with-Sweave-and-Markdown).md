Some of the best refs are still on the [lab webpage](https://temporalecology.org/resources/). **So be sure to check the lab's resources webpage!**

### Cross-referencing ...

`\usepackage{xr-hyper}`<br/>
`\externaldocument{phencc_supp}`

Faith found [this link useful](https://tex.stackexchange.com/questions/41539/does-hyperref-work-between-two-files)

Don't forget you need aux files on both files for this to work.

Dan found that if you are compiling in RStudio, make sure to check your Preferences because there is a box you must uncheck to prevent RStudio from cleaning-up (IE not making) the necessary .aux files for cross-referencing. 

Also, Lizzie often forgets how to get hyperref to work with this package. You need to load it after the hyper-xr package (in both documents) ... for example:

`\usepackage{xr-hyper}`<br/>
`\externaldocument{bayesianflowsysupp}`<br/>
`\usepackage{hyperref}`

You need hyperref loaded in both documents! In January 2025, I found that I was missing it in the supp and that was causing weird stuff to print (either the entire caption or the word `figure' after the reference number). Here are [some other hints](https://texfaq.org/FAQ-crossref) when working with labels and cross-ref

### Adding S (or whatever) to tables, figures
`\renewcommand{\thetable}{S\arabic{table}}`<br/>
`\renewcommand{\thefigure}{S\arabic{figure}}`

## Wordcount?

Several options are covered on the [tex FAQ](https://texfaq.org/FAQ-wordcount) ... your text editor may also offer options (for example, for Sublime [see here](https://packagecontrol.io/packages/LaTeX%20Word%20Count#:~:text=Go%20to%20Tools%20%2D%3E%20Word%20Count,file%20if%20nothing%20is%20selected.))

There is also this website that gives the count per section:
https://app.uio.no/ifi/texcount/online.php

### Cross reference your line numbers for revision letters!
Use tex to save yourself from line number hell in revisions! We've been following [this guide](https://seananderson.ca/2013/04/28/cross-referencing-reviewer-replies-in-latex/) ... which is pretty simple. You set up this code in the preamble of letter and main text:

`\newcommand{\R}[1]{\label{#1}\linelabel{#1}}` <br/>
`\newcommand{\lr}[1]{line~\lineref{#1}}`

Use `\R{refline1}` in your main text and `\lr{refline1}` in your letter. Then you need to cross ref your files ... or you can paste your letter at the end of your main text (if you already cross ref your supp ... Lizzie has not checked if you can cross-ref multiple files). 

Here's an example of what my main text code looks like:

```
\usepackage{lineno}
\usepackage{xr-hyper}
\externaldocument{phenncc_supp}
% \externaldocument{letters/phencc/revision2/phencc_ELE_revletter2_p2} % Don't need to cross-reference letter.
% \usepackage{hyperref} % Don't use hyperref! It will screw things up. 
\newcommand{\R}[1]{\label{}\linelabel{#1}}
\newcommand{\lr}[1]{line~\lineref{#1}} % Not actually sure I needed this
```

And for the letter:

```
\usepackage{lineno}
\usepackage{xr-hyper}
\externaldocument{..//..//..//phencc}
\newcommand{\lr}[1]{line~\lineref{#1}}
```
Dan B found (in 2023): There is indeed some conflict with the `hyperref` package. And, even if you delete it in some of your documents, if it is present in any of your `\externaldoccument{}`, it will mess things up for all of them. 

Doing a second revision? You can remove your old references with this regexp `\\R{\w*}` 
 and you can check it works for you [using this regular expression builder](https://content.breatheco.de/en/lesson/regex-tutorial-regular-expression-examples#building-and-testing-regular-expressions). If you are using Sublime, remember to click on the [button](https://sublime-text-unofficial-documentation.readthedocs.io/en/latest/search_and_replace/search_and_replace_overview.html) so it searches RegExp. 

### Citations
Lots of people love [biblatex](https://en.wikibooks.org/wiki/LaTeX/Bibliographies_with_biblatex_and_biber). If you use it or end up using it, please add notes here on how to use it!

If, like Lizzie, you're are stuck with [natbib](https://gking.harvard.edu/files/natnotes2.pdf) here's a few hints:

* If you want the classic (author, year), for example: we know the earth is round (Galileo, 1600), then write: `we know the earth is round \citep{Galileo, 1600}`. 
* You can add details before or after the citation within the parentheses by adding square brackets to this command (you must add two sets in my experience) so `\citep[e.g.,][]{Galileo, 1600}` would give you (e.g., Galileo).
* If you want author (year), for example: Daru et al. (2019) said such and such .. then write: `\citet{daru2019} said such and such`

A bunch of small weird things Lizzie has had to change ...
* If you want to have a reference in your reference list that is not cited in your paper use `\nocite{}`
* Alternatively, if you want to have cited references, but no reference list ... then use `\usepackage{bibentry}` and `\nobibliography{}` where you would usually use `\bibliography{}`

**When journals accept tex files you generally need to embed your bibliography.** This is easy:
1. LaTeX your file and do NOT trash the extra files. You need the .bbl file. Find it, copy the contents.
2. Go to you tex file (journals do not take Sweave, so use your tex produced by Sweave) and find the line that builds the bibliography, for example: 
`\bibliography{..//..//refs/ospreebibplusminimal}`. Replace it with the stuff you just copied. 
3. Delete also your bibstyle line (e.g., `\bibliographystyle{/Users/Lizzie/Documents/EndnoteRelated/Bibtex/styles/gcb10authors}`).
4. Tex this file to check it works (it should).
5. Voila! That was easy.

### Citations common query: Where do I get style files?

You usually find one on the web. For example, I just googled and [found this handy website.](https://github.com/seananderson/bst), and [here is one more.](https://ctan.org/topic/bibtex-sty?lang=en). I also have included some of the bst files I use in datacodemgmt/latexresources

In Lizzie's install a lot of style files are automatically included and this [website has good info, here showing an example for Nature](https://www.bibtex.com/s/bibliography-style-nature-naturemag/).

### Diff your file
Sometimes journals want you to show all the changes you made on revision. They suggest color-coding your file or track changes. This is fairly straightforward in Latex. Here's how Lizzie does it:

1. Make a folder with a copy of your unrevised text and all figures. (I often end up putting the .tex files all in one folder, because otherwise the paths were annoying).  
2. I use this [this code](https://texblog.org/2018/08/14/track-changes-with-latexdiff/) which is ...

```
latexdiff oldfile.tex currentfile.tex > file_diff.tex
bibtex file_diff
pdflatex file_diff.tex
```

To get the ref lines not to wrap I just manually added breaks (`//`) as needed. Not pretty but worked. 

### I hate wrapfigure but I also need it from time to time ...

I still have no idea how to use wrapfigure successfully I do know that:
* It is really bad to use it around lists etc.
* It is best if you put it before a long paragraph of text since it is bad with paragraph breaks. 

Here's some code that runs:
```
\setlength{\intextsep}{6pt} 
\begin{wrapfigure}{r}{0.35\textwidth} % get the brackets right! I have messed this up before...
\centering
\includegraphics[width=0.33\textwidth]{figs/metree.png} % adding `width=` here should make it actually stay within the text margins, I think
\caption{An example of a tree.} 
\label{fig:onetree}
\end{wrapfigure}
```
And maybe you need the package, and you maybe want a smaller caption font...
```
\usepackage{wrapfig}
\usepackage[font=small,labelfont=bf]{caption}
```

### I always forget how to diff ...

You can make yourself a diff of two tex files in Terminal (or similar). Just do:

```
latexdiff old.tex new.tex > diff.tex
```

And then (critical step here) -- you **compile** the diff.tex file and you get very easy-to-see edits. 

### Other stuff ... 

`\renewcommand{\thesection}{\thechapter\arabic{section}.} % period after section numbers`

`\renewcommand{\figurename}{Fig.} % change figure names to Fig.`

`\usepackage[labelsep=period]{caption} % period instead of a colon after Table`


### To comment out large sections in LaTeX

```
\iffalse 
Here's
a
couple
lines 
I want to comment out.
\fi
```

### Non-ASCII character errors

You can either find and remove them (most text editors will do this I think, or try [this link](https://pages.cs.wisc.edu/~markm/ascii.html)) or you can declare an encoding ([more here](https://tug.org/TUGboat/tb39-3/tb123schulz-encoding.pdf)).

### Need Arial or similar?
Lizzie worked on this for a grant in 2026; the preamble I settled on was:
```
\usepackage[T1]{fontenc}
\usepackage[scaled=1.05]{helvet} % as close as physically possible to get to 11 pt Arial in LaTex (pdftex)
\renewcommand{\familydefault}{\sfdefault}
```

In the end I used `scaled=1.05` because it puts it closer to Word, but the goal is no more than 6 lines per inch (which I figured out later) so now I think `scaled=1` would have worked. Double check the guidelines and a print out.

Also, you can get Arial in other ways, especially if you use something other than pdftex, but this Helvetica looks the same as word Arial. 


### todo notes
[This page](https://tex.stackexchange.com/questions/9796/how-to-add-todo-notes) has nice formatting for todo notes.


### Beamer
Here's the [Beamer tutorial](https://www.lucidchart.com/techblog/2016/12/07/how-to-make-a-presentation-in-latex/) Lizzie has used


### Sweave
So you want to learn Sweave? Of course you do, it's the tweaked version of Tex that we use for most manuscripts in the lab! (For those interested, here is a [good comparison](https://mbutler808.github.io/rclass/posts/2023-01-26-intro-quarto/index.html) of Sweave versus Quarto etc.)

**Step 1** is to get Sweave installed on your machine and make sure it is working. Lizzie used to recommend Eli Holmes' intro to Sweave from a workshop she gave at ESA ([here's her list of workshop](http://faculty.washington.edu/eeholmes/workshops.shtml)). [The updated link she gave me is down](http://www.ecologybox.org/chinook/view_node.php?id=2123). Here's a few websites to try, if you use one and it works or not -- or you find a better website, please update this wiki!
* [This blog includes some notes on Sweave](https://www.alexandersavi.nl/blog/latex-osx/)
* [University of Arizona on installed LaTeX and Sweave](https://statlab.bio5.org/latexsweave)

**Step 2** is to try it out!
* I gave a talk on Sweave long ago, the example file I wrote is [located on demoweave repo here](https://github.com/lizzieinvancouver/demoSweave/tree/master/docs)
* [This repo has an example of a recent ms Lizzie wrote with Sweave](https://github.com/lizzieinvancouver/buds/tree/master/docs/ms) -- in particular check out SuppMat_Budburst.Rnw and Buburst.Rnw ... you'll see an example of an R file written with Stan and Sweave in mind [here](https://github.com/lizzieinvancouver/buds/blob/master/analyses/Pheno%20Budburst%20analysis.R)

_Do you wish the lab did not rely on Sweave for most manuscripts?_ You can always try to convince Lizzie to switch, but it's pretty straightforward to use if you know LaTeX so why not try it? It's also been more stable than R Markdown, so she may stick with it until it is not supported or the alternative becomes more stable. That said, if you can argue clear and big benefits to Quarto that could convince Lizzie to switch then you should tell her.

### Get Greek letters or other math formatting in your xtable
You can write them in R as you would in Latex with an extra `\` -- so usually you will have `\\` -- see some example code [here](https://github.com/lizzieinvancouver/ospree/blob/master/analyses/phylogeny/phylo_ospree_tables.R). You also need to then read it into Sweave properly, which usually means adding `sanitize.text.function = function(x){x}` to your print statement. Here's a [file](https://github.com/lizzieinvancouver/ospree/blob/master/docs/phylogeny/PhenoPhylo_SuppMat.rnw) where Lizzie recently had it working. 

### Rmarkdown
Sweave is pretty awesome, but everyone seems to be talking about Markdown and knitr, so maybe you want to learn about them too! (Update 2025: Everyone is moving to Quarto.) Consisting of a plain text file, R md (markdown) allows you to combine text, code chunks, and meta-data. Easily opened from Rstuido, Rmd files can also be written in many coding languages, including R and python. As with Sweave, rendering your file will create a document that embeds your code and compiles your figures allowing you to create html documentation, pdf's, slide presentations, or even word documents. 

**Step 1** Unlike with Sweave, getting started with R md is as easy as installing the package:

```
intall.packages("rmarkdown")
```

There are a lot of great resources to start and handy cheatsheets available, some resources you might want to review are:
* Rstudio's resources: [Introductory material and cheatsheet](https://rmarkdown.rstudio.com/lesson-1.html)
* Alex Douglas also has a great tutorial: [Introduction to R markdown](https://alexd106.github.io/intro2R/Rmarkdown_intro.html)
* Overleaf's: [Writing Markdown in LaTeX Documents](https://www.overleaf.com/learn/how-to/Writing_Markdown_in_LaTeX_Documents)
* Xie et al. (2022) also has a great [online book to reference.](https://bookdown.org/yihui/rmarkdown/)

Markdown has limited functionality, so you may need/want to also install Extended Markdown. Here is [info on how to do that in Sublime](https://packagecontrol.io/packages/Markdown%20Extended)

### knitr

Knitr is essentially the embedded package in Rmarkdown (the rendering button is called "knit" after all). But it can also be used to convert other document types with embedded text and code to generate dynamic reports. Knitr allows you to convert Rmarkdown files (.Rmd) to standard markdown files (.md), or Sweave files (.Rnw) to text files (.txt). For example using "knitr:knit2pdf", you can convert a .Rnw file to a handy .pdf.

### Collaborating
Lots of people use [Overleaf](https://www.overleaf.com/) though it costs money generally to share it well and supports knitr (but not clear it supports Swave); Lizzie also heard of [Trackdown](https://cran.r-project.org/web/packages/trackdown/vignettes/trackdown-workflow.html) in 2023. 

### Sublime
Faith likes to write her code in Sublime. She likes the colouring system, the navigation bar and how highlighting a word lets me search for every occurrence in the code. This helps with debugging. She also loves that she can do all her coding in the same place - Stan, Latex, Sweave, R, plain text. That said, getting set up in the first place is a was a bit of a headache. It took days of scouring the internet and trying things for her to get each language working. She does have a linux machine though, which always makes things harder.

Sublime works on packages. Faith tried a few different R options, in the end settling on sending her code to R studio to run. She had a quick look back at some walk through, and this looks like it might be useful. https://alberto-stefanelli.netlify.app/post/sublime_ride/ . Annoyingly the packages seem to get updated and have their names changed a lot (note any instructions mentioning R-Box are outdated, and R-IDE is now sublime-ide-r

Re Sweave, she thinks she used the SublimeREPL package (http://tomschenkjr.net/blog/using-sublime-text-2-for-r/). In her user defined setting she has only these lines:
{
"default_extend_env":{"PATH":"{PATH};\\usr\\bin\\R"}
}