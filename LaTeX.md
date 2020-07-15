### Cross-referencing ...

`\usepackage{xr-hyper}`<br/>
`\externaldocument{phencc_supp}`

Don't forget you need aux files on both files for this to work.

### Adding S (or whatever) to tables, figures
`\renewcommand{\thetable}{S\arabic{table}}`<br/>
`\renewcommand{\thefigure}{S\arabic{figure}}`

### Cross reference your line numbers for revision letters!
Use tex to save yourself from line number hell in revisions! We've been following [this guide](https://seananderson.ca/2013/04/28/cross-referencing-reviewer-replies-in-latex/) ... which is pretty simple. You set up this code in the preamble of letter and main text:

`\newcommand{\R}[1]{\label{#1}\linelabel{#1}}` <br/>
`\newcommand{\lr}[1]{line~\lineref{#1}}`

Use `\R{refline1}` in your main text and `\lr{refline1}` in your letter. Then you need to cross ref your files ... or you can paste your letter at the end of your main text (if you already cross ref your supp ... Lizzie has not checked if you can cross-ref multiple files). 

Doing a second revision? You can remove your old references with this regexp `\\R{\w*}` 
 and you can check it works for you [using this regular expression builder](https://content.breatheco.de/en/lesson/regex-tutorial-regular-expression-examples#building-and-testing-regular-expressions).

### Beamer
Here's the [Beamer tutorial](https://www.lucidchart.com/techblog/2016/12/07/how-to-make-a-presentation-in-latex/) Lizzie has used

### todo notes
[This page](https://tex.stackexchange.com/questions/9796/how-to-add-todo-notes) has nice formatting for todo notes.