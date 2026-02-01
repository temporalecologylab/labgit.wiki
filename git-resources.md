## Where are all the lab resources for learning/using git?

Good question. Lizzie made some [notes here.](https://github.com/temporalecologylab/labgit/blob/master/datacodemgmt/gitresources_where.md)

## Links, etc. 

* **gitignore** best link [here, including how to remove and untrack files you never should have tracked in the first place](https://www.atlassian.com/git/tutorials/saving-changes/gitignore)
* [git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf) from git Education
* [Become a git pro in one blog](https://itnext.io/become-a-git-pro-in-just-one-blog-a-thorough-guide-to-git-architecture-and-command-line-interface-93fbe9bdb395)
* Recommended [happygitwithR](https://happygitwithr.com/)
* Software Carpentry's [Version Control with git](http://swcarpentry.github.io/git-novice/guide/)
* Good [starting tutorial for RStudio users](https://nceas.github.io/training-git-intro/getting-started-with-git-rstudio.html)
* Great [link](https://bobbyhadz.com/blog/git-you-have-not-concluded-your-merge-merge-head-exists) to solve problem with MERGE_HEAD! 
### Branches
* Apparently you can [clone a single branch](https://stackoverflow.com/questions/4811434/clone-only-one-branch/14930421#14930421)
* [Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
* [Basic branching tutorial](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
* [Atlassian tutorial on branches](https://www.atlassian.com/git/tutorials/using-branches)
* [Shows some useful branch code in action](https://uoftcoders.github.io/studyGroup/lessons/git/branches/lesson/)
* Relevant code for branches ...

`git checkout branchname # switch to the branch ...` here you do everything you would usually do ... edit files, commit, push etc. and it all happens ON THIS BRANCH 

`git log # see what branch you are on` ... you can also use `git log --oneline` either way you may need to type `q` to get out of the long list of commits

`git checkout master # get back on the master branch` all those changes you made on the branch are now gone (the file structure on your computer WILL change)

* What if you want to merge in just some files from your branch to master? Then be careful about your commits and you can use [git cherry-pick](https://git-scm.com/docs/git-cherry-pick)... See also [this helpful page](https://www.christianengvall.se/git-cherry-pick/)

Recommended tutorials
* Deirdre has tried and like this one [here](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners)
* [A non-programmer's introduction to git](https://blog.scottlowe.org/2015/01/14/non-programmer-git-intro/)

Cheat sheets etc.
* [cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf) by GitHub Education

## What your life in git in terminal may look like 

`git pull # get those changes from the main server! `

`git status # always check where you're at .. what branch, what files are edited etc.`

`git add <filename A> # add file A`
`git add <filename B> # add file B`

`git status # check -- do you see what you expect? In this case it would be two files staged for commit`

`git commit -m"added two critical files" # commit the files and include a commit message (example shown here)`

`git status # just to be safe`

`git pull # not a bad idea`

`git push # hopefully this goes well!`

## Some more git code you may need (totally, entirely NOT a complete list)
`git add -u # add all tracked files that are modified (be careful  with this, make sure you mean to add all files!)`

`git log # view the commit history`

`git rm # remove a file from git and your working directory (read more about this before using!)`

`git mv # renames a git file `

`git reset # should clean out your staging area`

## .gitignore files
All your repos should have one of these (in the MAIN folder, for example in ospree the .gitignore file is in the ospree folder, be careful to not start one in ospree/analyses or ospree/data or such as at that can get confusing. 

[This tutorial](https://coursework.vschool.io/create-a-gitignore/) has some good info, though I personally would use `nano` instead of `vim` ... (more info on [setting up your text editor](https://github.com/temporalecologylab/labgit/wiki/helpful-unix-stuff))

## Why can't I use a GUI or edit git from GitHub?

The lab uses git from terminal or bash (command line, basically). For one, knowing basic Unix is a life skill you will be happy to have, but more importantly are two reasons:
1. You get a ton of helpful info on what git is doing from using it on the command line. Read those messages! They are handy.
2. When things go wrong in git you have fix them via command line. It's really bad if you have no idea how to use command line git at this point. Which means these _friendly_ options are actually a little mean as they desert you in your time of need. 

# Leaving git?

Cam Webb told me in 2026: ... [the GitHub] the issues tracker system is truly very good. For code, I switched to https://sourcehut.org/ a few years ago. I really like it.