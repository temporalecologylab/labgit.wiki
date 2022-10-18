## Warnings and miscellaneous links

* Note on `adapt_delta` (from [Stan warnings](https://mc-stan.org/misc/warnings.html)), "adapt_delta parameter (see below for example code). This is the target average proposal acceptance probability during Stan’s adaptation period, and increasing it will force Stan to take smaller steps."[This](https://discourse.mc-stan.org/t/adapt-delta/7947/2) has a nice explanation of how acceptance and step size relate: 
> I’m still a beginner with Stan too, but as far as I understand, adapt_delta is the average probability of accepting a posterior draw. The probability of accepting a posterior draw is related to step size - how far the sampler “jumps” on each draw. To increase probability of acceptance, the sampler needs to decrease step size, and take smaller, more careful steps.

> If you imagine the posterior (or the typical set) as a tall hill in the middle of a flat plain, then what a Monte Carlo sampler does is it tries to map out the shape of the hill by taking random steps around the hill & measuring height at each step. Additionally, it only takes a step if the elevation is higher in the next location, or takes the step with probability = (next location elevation / current location elevation) when the elevation of the next location is lower. If the steps that the sampler takes are very big, it will often miss or “overshoot” the area of higher elevation, and as such it’s acceptance rate will be lower. If the sampler takes very small steps, its acceptance rate will be high but it will be very slow and take a long time to explore the hill.

[Cromwell's Rule](https://en.wikipedia.org/wiki/Cromwell%27s_rule)

`Variable definition base type mismatch, variable declared as base type real[ ] variable definition has base type vector error` -- Betancourt helpfully explains, "The problem is that the right hand side is a `vector` type in Stan, but you’re trying to define a `real[]` array on the left-hand side.  In `R` these are equivalent but Stan differentiates linear algebra vectors from containers of real numbers, hence the error message.  The easiest solution would be to use vector type on the left hand side..." `vector[N] mu = a_z + a[species] + ((b_z + b[species]))' * year; `

[Post on divergences](https://www.martinmodrak.cz/2018/02/19/taming-divergences-in-stan-models/)

[Useful post on how to plot divergences, and deal with divergences due to small values of sigma](https://discourse.mc-stan.org/t/help-reparameterize-gp-model-to-remove-divergent-transitions/26425/22)

Lizzie's write-up on the [Bayesian/Stan workflow](https://github.com/lizzieinvancouver/bayesforever/blob/master/misc/bayesworkflow_tempeco.pdf)

Making cool plots [like the eye ones Dan had](https://cran.r-project.org/web/packages/tidybayes/vignettes/tidybayes.html#intervals-with-posterior-violins-eye-plots-stat_eye)

[Good post on least squares versus Bayesian linear regression](https://towardsdatascience.com/introduction-to-bayesian-linear-regression-e66e60791ea7)

[Comparing partial pooling, no pooling and other models with shrinkage plots etc.](https://www.tjmahr.com/plotting-partial-pooling-in-mixed-effects-models/)

Dan Simpson on [conjugate priors](https://dansblog.netlify.app/posts/2021-10-14-priors2/) or, as he calls them, 'The crystal deoderant of Bayesian statistics'

## N effective

I used to aim for 10% of samples, but Betancourt explained, "Formally it depends on your inferential goals.  If you’re looking at broad summaries then an effective sample size of a few hundred for all relevant variables is often sufficient, but if you need really precise summaries, such an extreme tail probabilities or corresponding quantiles, then you might need thousands or even ten thousands.

A decent incremental effective sample size, n_eff / iteration of 0.10 or higher, indicates that the sampler is working pretty efficiently.  Conveniently it also means that for Stan’s default of 4000 iterations (1000 iterations from 4 Markov chains) the total effective sample size should hit the 100 heuristic needed for broad summaries."

## See also the Bayes repo

This covers Bayes reading groups 2018 (UBC) onward. Check out the [wiki](https://github.com/lizzieinvancouver/bayesforever/wiki)

This repo includes Faith's [lovely drawings of normal distributions](https://github.com/lizzieinvancouver/bayesforever/blob/master/Projects/Faith/NormalDistributions.png). More of her drawings on NCP, funnels etc. [one level up](https://github.com/lizzieinvancouver/bayesforever/blob/master/Projects/Faith)

## MCMC

Some good links that Lizzie has picked up along the way ... 
* [MCMC for Bayesian posteriors for dummies](https://twiecki.io/blog/2015/11/10/mcmc-sampling/) -- lots of places explain MCMC, this explains it for a posterior
* [A Practical Guide to MCMC](https://jellis18.github.io/post/2018-01-02-mcmc-part1/)
* [Code your own MCMC in R](http://eriqande.github.io/sisg_mcmc_course/s03-01-intro-mcmc-in-R.nb.html)
* Comparing algorithms? There's [my favorite comparison of samplers](https://chi-feng.github.io/mcmc-demo/) and [a big list](https://m-clark.github.io/docs/ld_mcmc/index_onepage.html)
* Best [brief explanation](https://arogozhnikov.github.io/2016/12/19/markov_chain_monte_carlo.html) of HMC that I have found 
* Betancourt [video explaining HMC](https://www.youtube.com/watch?v=jUSZboSq1zg)
