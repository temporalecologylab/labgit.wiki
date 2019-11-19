### Cross-referencing ...

`\usepackage{xr-hyper}`

`\externaldocument{phencc_supp}`

Don't forget you need aux files on both files for this to work.

### Adding S (or whatever) to tables, figures
`\renewcommand{\thetable}{S\arabic{table}}`

`\renewcommand{\thefigure}{S\arabic{figure}}`
