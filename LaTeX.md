### Cross-referencing ...

`\usepackage{xr-hyper}`

`\externaldocument{phencc_supp}`

Don't forget you need aux files on both files for this to work.

### Adding S (or whatever) to tables, figures
`\renewcommand{\thetable}{S\arabic{table}}`

`\renewcommand{\thefigure}{S\arabic{figure}}`

### Cross reference your line numbers for revision letters!
Doing a second revision? You can remove your old references with this regexp `\\R{\w*}` 
 and you can check it works for you [using this regular expression builder](https://content.breatheco.de/en/lesson/regex-tutorial-regular-expression-examples#building-and-testing-regular-expressions)