## Stan 

Spelled with only one capital letter, despite what else you may see.

We use the Stan language for many of our models in the lab. To use it you need both programming expertise and stats knowledge.

## How to get started?

_This 'how to get started' part is in development, if you can help improve it, please do!_

So a first step is to get Stan running and -- if you have time -- read up a little on it. Here are some resources to do that:

[Stan](https://mc-stan.org/)
[Stan Discourse (forum)](https://discourse.mc-stan.org/)

[Get rstan running on your machine](https://mc-stan.org/users/interfaces/rstan) (if you have issues, review Discourse above, and if it's not answered there consider posting).

If you have more time, you could read up a little on the langauge. There's lots of intros to Stan out there, which I have not fully perused, so if you find a better one (or one you like more), please let me know. For now, here's one that seems fine:
https://bookdown.org/marklhc/notes_bookdown/brief-introduction-to-stan.html

Mike Betancourt has great writing on Stan:
https://betanalpha.github.io/assets/case_studies/stan_intro.html -- An Introduction to Stan
Though it is more math focused than other overviews of Stan it is very good; so try not to be overwhelmed by the math and see what you can learn from it.

There's also an in-progress book that introduces Stan and has some good info (but some parts of the book are not done, so it's definitely pretty hit or miss): http://www.stat.columbia.edu/~gelman/workflow_book/bayes-workflow-book-master/_book/introduction.html 

Mike's other resources:
https://betanalpha.github.io/writing/
https://betanalpha.github.io/assets/case_studies/modeling_and_inference.html Probabilistic Modeling and Statistical Inference (tricky)

Mike also runs a great Discord server on generative modeling. Ask Lizzie for the link.

Bob Carpenter has a [Getting Started page for Bayesian Statistics](https://bob-carpenter.github.io/stan-getting-started/stan-getting-started.html) with a focus on Stan

When you start, we are note going to be asking you to write models de novo, we'll be asking for your help running models, so things to focus on reading up on are diagnostics of Stan models. Some reading on that:
https://betanalpha.github.io/assets/case_studies/identifiability.html
https://mc-stan.org/misc/warnings.html

https://github.com/temporalecologylab/labgit/wiki/Stats-books-and-links

https://github.com/lizzieinvancouver/bayesforever/wiki/Useful-links

Lizzie (or someone) need to make a Sweave file to show others how to understand rstanarm output. I do have some notes [here](https://github.com/lizzieinvancouver/localadaptclim/blob/main/Analyses/script_stan_glmer.R) for now.

## Warnings and miscellaneous links

* Note on `adapt_delta` (from [Stan warnings](https://mc-stan.org/misc/warnings.html)), "adapt_delta parameter (see below for example code). This is the target average proposal acceptance probability during Stan’s adaptation period, and increasing it will force Stan to take smaller steps."[This](https://discourse.mc-stan.org/t/adapt-delta/7947/2) has a nice explanation of how acceptance and step size relate: 
> I’m still a beginner with Stan too, but as far as I understand, adapt_delta is the average probability of accepting a posterior draw. The probability of accepting a posterior draw is related to step size - how far the sampler “jumps” on each draw. To increase probability of acceptance, the sampler needs to decrease step size, and take smaller, more careful steps.

> If you imagine the posterior (or the typical set) as a tall hill in the middle of a flat plain, then what a Monte Carlo sampler does is it tries to map out the shape of the hill by taking random steps around the hill & measuring height at each step. Additionally, it only takes a step if the elevation is higher in the next location, or takes the step with probability = (next location elevation / current location elevation) when the elevation of the next location is lower. If the steps that the sampler takes are very big, it will often miss or “overshoot” the area of higher elevation, and as such it’s acceptance rate will be lower. If the sampler takes very small steps, its acceptance rate will be high but it will be very slow and take a long time to explore the hill.

[Cromwell's Rule](https://en.wikipedia.org/wiki/Cromwell%27s_rule)

`Variable definition base type mismatch, variable declared as base type real[ ] variable definition has base type vector error` -- Betancourt helpfully explains, "The problem is that the right hand side is a `vector` type in Stan, but you’re trying to define a `real[]` array on the left-hand side.  In `R` these are equivalent but Stan differentiates linear algebra vectors from containers of real numbers, hence the error message.  The easiest solution would be to use vector type on the left hand side..." `vector[N] mu = a_z + a[species] + ((b_z + b[species]))' * year; `

[Post on divergences](https://www.martinmodrak.cz/2018/02/19/taming-divergences-in-stan-models/)

[Useful post on how to plot divergences, and deal with divergences due to small values of sigma](https://discourse.mc-stan.org/t/help-reparameterize-gp-model-to-remove-divergent-transitions/26425/22)

[Good post on least squares versus Bayesian linear regression](https://towardsdatascience.com/introduction-to-bayesian-linear-regression-e66e60791ea7)

Lizzie's write-up on the [Bayesian/Stan workflow](https://github.com/lizzieinvancouver/bayesforever/blob/master/misc/bayesworkflow_tempeco.pdf)

Making cool plots [like the eye ones Dan had](https://cran.r-project.org/web/packages/tidybayes/vignettes/tidybayes.html#intervals-with-posterior-violins-eye-plots-stat_eye)

[Comparing partial pooling, no pooling and other models with shrinkage plots etc.](https://www.tjmahr.com/plotting-partial-pooling-in-mixed-effects-models/)

Dan Simpson on [conjugate priors](https://web.archive.org/web/20220516085032/https://dansblog.netlify.app/posts/2021-10-14-priors2/) or, as he calls them, 'The crystal deoderant of Bayesian statistics' (okay, this link is no longer working but I loved the post so am leaving the ref here for posteriority and in hopes I find a new version of it or any old version on the way back machine or such). *Link updated from archive*

About to start plotting density plots? Check out our notes on histograms instead [here](https://github.com/temporalecologylab/labgit/wiki/R-resources-(starting-up-plus))

[What is lp in Stan output](https://www.jax.org/news-and-insights/jax-blog/2015/october/lp-in-stan-output#)

## N effective

I used to aim for 10% of samples, but Betancourt explained, "Formally it depends on your inferential goals.  If you’re looking at broad summaries then an effective sample size of a few hundred for all relevant variables is often sufficient, but if you need really precise summaries, such an extreme tail probabilities or corresponding quantiles, then you might need thousands or even ten thousands.

A decent incremental effective sample size, n_eff / iteration of 0.10 or higher, indicates that the sampler is working pretty efficiently.  Conveniently it also means that for Stan’s default of 4000 iterations (1000 iterations from 4 Markov chains) the total effective sample size should hit the 100 heuristic needed for broad summaries."

## Distribution

A good tool to [explore distributions](https://distribution-explorer.github.io).
In particular, the PDF and CDF plots for each distribution can help set priors based on domain expertise. \
"_I want a Beta distribution whose mass is mostly concentrated between 0.5 and 0.9_" and the like.

## See also the Bayes repo 

This covers Bayes reading groups 2018-2021 (UBC). Check out the [wiki](https://github.com/lizzieinvancouver/bayesforever/wiki)

This repo includes Faith's [lovely drawings of normal distributions](https://github.com/lizzieinvancouver/bayesforever/blob/master/Projects/Faith/NormalDistributions.png). More of her drawings on NCP, funnels etc. [one level up](https://github.com/lizzieinvancouver/bayesforever/blob/master/Projects/Faith)

It also has [my ultra-short four-step workflow explanation](https://github.com/temporalecologylab/bayes2020to2021/blob/master/misc/bayesworkflow_tempeco.pdf)

And the OG repo, has some [vocab](https://github.com/lizzieinvancouver/gelmanhill/wiki/Vocabulary)


## MCMC

Some good links that Lizzie has picked up along the way ... 
* [MCMC for Bayesian posteriors for dummies](https://twiecki.io/blog/2015/11/10/mcmc-sampling/) -- lots of places explain MCMC, this explains it for a posterior
* [A Practical Guide to MCMC](https://jellis18.github.io/post/2018-01-02-mcmc-part1/)
* [Code your own MCMC in R](http://eriqande.github.io/sisg_mcmc_course/s03-01-intro-mcmc-in-R.nb.html)
* Comparing algorithms? There's [my favorite comparison of samplers](https://chi-feng.github.io/mcmc-demo/) and [a big list](https://m-clark.github.io/docs/ld_mcmc/index_onepage.html)
* Best [brief explanation](https://arogozhnikov.github.io/2016/12/19/markov_chain_monte_carlo.html) of HMC that I have found 
* Betancourt [video explaining HMC](https://www.youtube.com/watch?v=jUSZboSq1zg)

## Gaussian processes

> Gaussian processes are a powerful approach for modeling functional behavior

Betancourt
> [GPs] are a flexible class of models for which any finite-dimensional marginal distribution is Gaussian, and which can be viewed as a potentially infinite-dimensional generalization of Gaussian distribution

From _Bayesian Data Analysis_ which also says that setting them up as your "prior distribution [for the regression function has] some distinct computational and theoretical advantages."

Want to read more? 
* Check out Chapter 21 of Gelman et al.'s book `Bayesian Data Analysis' (Third edition), there's an online copy through UBC library.
* Read Mike Betancourt's [Robust Gaussian Process Modeling](https://betanalpha.github.io/assets/case_studies/gaussian_processes.html)

You may need to back up in the book or in [Mike's writing which is basically structured as an organized book](https://betanalpha.github.io/writing/) to follow this fully. 
