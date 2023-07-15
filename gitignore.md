Here's what Lizzie usually adds to her .gitignore files:

```
*.RData
*.Rda
*.rds
*.rda
*.Rds
*.Rhistory
*.Rapp.history

*.DS_Store
*.DS_store

*.key
*.xlsx
*.docx
*.doc
*.xls

*synctex.gz
*.log
*.aux
*.blg
*.bbl
*.out

\notposting
```
This gets rid of usually large R output files, some nuisance files for R (Rhistory) and LaTeX output and also some files git cannot track so they should not generally be on git anyway (MS office files). It also will ignore everything in a folder called 'notposting.'

You can still add these files to git if you need, you just need to read the git hints on how to do it (usually add `-f` to override). 