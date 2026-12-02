# Frequentist vs Bayesian estimation of mixture models
 
This repository contains the R and Stan code for my bachelor's thesis *"Confronto tra approccio frequentista e bayesiano per modelli di mistura"* (Comparison between the frequentist and the Bayesian approach for mixture models). I wrote it for the degree in Scienze Statistiche ed Economiche at Università degli Studi di Milano–Bicocca (A.Y. 2024/2025), with Prof.ssa Sonia Migliorati as supervisor.
 
## What the project is about
 
Mixture models are useful when the population is made of different subgroups, but we don't know which group each observation comes from. Estimating their parameters is not trivial: the likelihood has a sum inside a product, so it can't be maximized analytically. In the thesis I compare the two standard ways of dealing with this:
 
- **Frequentist approach:** the EM algorithm. I used `normalmixEM` from `mixtools` for the univariate cases and `Mclust` from `mclust` for the bivariate ones.
- **Bayesian approach:** sampling from the posterior with MCMC. I used Stan through `cmdstanr`, which runs the No-U-Turn Sampler (NUTS). In the code and in the tables the Bayesian results are labelled "MCMC" to stay consistent with the thesis, even if "NUTS" would be more precise.
The simulation study tries to understand in which situations each method works better. I start from a simple base case and in each simulation I change one feature of the data (sample size, distance between the means, weights, variances, priors, number of components, dimension). This way it's easier to see what causes the differences between the two methods.
 
Each scenario is repeated R = 100 times. For every replication I fit both methods and save the estimates and the computation time. The Bayesian point estimate is the posterior mean, with 4 chains of 1000 warmup and 2000 sampling iterations each. The two methods are compared through bias, standard deviation and MSE of the estimates, and with boxplots. The components are sorted by their mean to limit the label switching problem.
 
## Simulations
 
| Sim | Components | n | Setting | Priors (Bayesian model) |
|---|---|---|---|---|
| 1 | 2 | 500 | Base case: μ = (2, 6), σ = (1, 1), p = (0.5, 0.5) | N(ȳ, 2), LogN(0, 0.5), Dir(2, 2) |
| 2 | 2 | 100 | Like sim 1 but with a smaller sample | Same as sim 1 |
| 3 | 2 | 500 | Overlapping components, μ = (4, 6) | Same as sim 1 |
| 4 | 2 | 100 | Overlapping components and small sample | Same as sim 1 |
| 5 | 2 | 500 | Unbalanced weights, p = (0.85, 0.15) | Same as sim 1 |
| 6 | 2 | 500 | Same data as sim 5 | Dir(1, 1) on the weights |
| 7 | 2 | 500 | Different variances, σ = (1, 3) | Same as sim 1 |
| 8 | 2 | 500 | Same data as sim 1 | Vague: N(ȳ, 3), LogN(1.3, 1), Dir(1, 1) |
| 9 | 3 | 750 | Well separated, μ = (1, 4, 7), equal σ and p | N(ȳ, 3), LogN(0, 0.5), Dir(2, 2, 2) |
| 10 | 3 | 300 | μ = (1, 6, 7), σ = (3, 1, 0.5), p = (0.15, 0.5, 0.35) | Means and weights centred on k-means results |
| 11 | 3 (bivariate) | 300 | Different covariance matrices, equal weights | Inverse-Wishart on Σ |
| 12 | 3 (bivariate) | 300 | Same data as sim 11 | LKJ on the correlations + lognormal on the scales |
 
In the thesis simulations 11 and 12 are presented together as "Simulazione 11".
 
## Main results
 
- **In the easy univariate cases (sims 1–4) MCMC is more accurate.** It has a lower MSE than EM for basically every parameter. For example, in sim 1 the MSE of μ1 is 0.0065 for MCMC and 0.109 for EM. The gap gets bigger when the sample is small and the components overlap: in sim 4 the MSE of the weights is 0.0018 for MCMC and 0.086 for EM.
- **Priors can help a lot but they can also ruin everything.** With unbalanced weights (sim 5) the Dir(2, 2) prior pulls the weights toward 0.5, and this makes all the other estimates wrong too (MSE of μ2 is 2.43 for MCMC and 0.119 for EM). Using a flat Dir(1, 1) prior (sim 6) doesn't fix the problem, and EM still does slightly better. In sim 7 the LogN(0, 0.5) prior makes MCMC underestimate σ2 = 3.
- **With easy data the priors don't matter much.** In sim 8 the vague priors give almost the same MSE as the informative ones of sim 1.
- **With three univariate components (sims 9 and 10) MCMC is still more accurate, but it's much slower.** A single fit takes 50–90 seconds for MCMC and about 0.1–0.2 seconds for EM.
- **In the bivariate case (sims 11 and 12) EM is clearly better** for the means and the covariance matrices. The Bayesian estimates suffer from label switching, and sorting the components wasn't enough to solve it. MCMC only does better on the weights. Between the two priors for the covariance matrix, LKJ gives slightly better estimates than the Inverse-Wishart.
To sum up, the Bayesian approach works better when good prior information is available and the model is univariate and not too complex. EM is much faster and more robust when the priors are wrong or missing, and in the multivariate case. So the choice depends on the problem, the data, the prior knowledge and the computational resources available.
 
## Repository structure
 
```
├── Appendice.R       # main script: functions, all the simulations, metrics and boxplots
├── Distribuzioni.R   # histograms and density plots of the simulated data
├── Stan/             # Stan models used in the simulations, ready to compile
└── Risultati/        # saved results of each simulation (simX_ris.csv)
```
 
## How to run the code
 
You need R with the packages `mixtools`, `mclust`, `tidyverse`, `mvtnorm` and `cmdstanr`, plus a working CmdStan installation (`cmdstanr::install_cmdstan()`).
 
- The Stan code is also copied inside `Appendice.R`, but there it's only for reading and can't be compiled. To compile the models use the `.stan` files in the `Stan/` folder.
- Each simulation in `Appendice.R` has two alternative lines: `read.csv(...)` loads the saved results from `Risultati/`, while `sim_2comp(...)` (or `sim_3comp(...)`) runs the simulation from scratch. Run only the one you need.
- Running a simulation from scratch takes a while, because Stan is called 100 times. For the three-component and bivariate cases this can take more than two hours.
- Comments and variable names in the code are in Italian (for example `Metodo` = method, `Stima` = estimate, `tempo` = time).
 
## Thesis

The full thesis (in Italian) is available here: [Tesi_Ravelli.pdf](Tesi_Ravelli.pdf). Chapters 1–4 cover the theory: the frequentist and Bayesian interpretations of probability, finite mixture models and identifiability, the EM algorithm, and MCMC methods. Chapter 5 contains the simulation study that this code implements.
 
