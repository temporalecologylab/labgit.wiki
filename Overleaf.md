This page is for people collaborating with the lab (not people in the lab generally) who are using Overleaf. Overleaf is an online platform that makes it easier for newbies to use LaTeX. 

## Getting started 
You should see an invitation to join the Overleaf project. Join! Or suggest a better email address if you use a different one for Overleaf. 

When you arrive at Overleaf you will generally see the WHOLE repo, so be sure to click on <xxxx.tex> on the left side that someone mentioned to you -- that's the file you need to edit (you may need to navigate some folders to find it). 

I also recommend you click on 'Visual editor' instead of 'Code editor' mostly (it's just to the right of the left-side menu, towards the top). You can move the middle-page slider around so you see more or less of the PDF. See screenshot of how it should look. 

Visual Editor view looks like the below (note the selected file from the left hand menu):
![OverleafScreenshotGrephonVisualEditor](https://github.com/temporalecologylab/labgit/assets/2153556/6ff6109a-9e72-4406-bec1-d74e81538041)


Every time you arrive at Overleaf and every time you finish work for the day, you need to PULL and PUSH from Github. See below. 

## Pulling and pushing to GitHub

We need to make sure changes show up and go to GitHub. 

So, every time you start working on this *and* every time you stop working on it, please go to to the top left 'Menu' and scroll down to GitHub. At most you'd see two blue boxes (see below) -- you need to click on each in turn. This will pull any edits I have made and (second blue box) send any edits you make to me. 
![OverleafScreenshotGithub](https://github.com/temporalecologylab/labgit/assets/2153556/4d9f76f5-4029-4d8d-b152-c13bf3ee25ff)

## Misc 

Things after a percent sign (%) are comments or stuff I have commented out. 

## Adding references

You can add references while in the `Code Editor' mode, so switch off `Visual Editor' and into `Code Editor.' It should now look like this:

![OverleafScreenshotGithub](https://github.com/temporalecologylab/labgit/assets/2153556/56b7cd51-9e96-410c-acf4-6c1a842e9cab)

The steps are as follows:

1. You need bibtex formatted references. You can export to bibtex from ANY reference software, or you can find your references in Google Scholar (shown in the video). Bibtex formatter references look like (one entry shown):
```
@article{goldanskii1973quantum,
  title={Quantum low-temperature limit of a chemical reaction rate},
  author={Goldanskii, Vitalii I and Frank-Kamenetskii, MD and Barkalov, IM},
  journal={Science},
  volume={182},
  number={4119},
  pages={1344--1345},
  year={1973},
  publisher={American Association for the Advancement of Science}
}
```

You need to grab the text after the first `{` but before the comma. Here that would be: `goldanskii1973quantum'

2. Now, in the code editor, find where you want the ref to be and add your special text (`goldanskii1973quantum`) with `\citep{}` around it. In this example: `\citep{goldanskii1973quantum}` This will give you the ref in parentheses. If you want the name year written out then use `\citet{}` You can have multiple references inside a `\citet{}` or `citep{}`, for example: `\citep{wolkovich2014aob,memegan2021}` 

3. Remember to add your bibtex entries to the ref file!

Here's a quick video of how to do it. But it's pretty blurry, you can download a better example [here](https://github.com/lizzieinvancouver/grephon/blob/main/notes/presentations/OverleafAddingRefsLong.mov) (click on 'View raw' to download the file and then watch it).

https://github.com/temporalecologylab/labgit/assets/2153556/62f9eca2-63d5-4f45-9ec7-a9a7fc2cf632


**And just to reiterate that citation formatting **... Use `\citet{}` for in-text citations. `\citet{Chesson2020} found that ...' will end up: Chesson 2020 found that ... Use `\citep{}` for parenthetical, so `the storage effect is da bomb for coexistence theory in the 2000s \citep{Chesson2020}' would end up as: the storage effect is da bomb for coexistence theory in the 2000s (Chesson 2020). 

And you can have multiple citations inside one citep{}, so don't use:

`(\citet{stearns1998evolution},  \citet{adler2014functional}, \citet{westoby2002plant}) `

Instead, use: `\citep{stearns1998evolution,adler2014functional,westoby2002plant}`

For more details and examples, please see [our lab wiki on Latex citations](https://github.com/temporalecologylab/labgit/wiki/LaTeX#citations)

