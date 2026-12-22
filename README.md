# Tutorial MNLFA in JASP: Supplementary Materials

accompanying the article:
A Tutorial on Assessing Measurement Invariance with Moderated (Non-)Linear Factor Analysis in JASP

Authors: Henrik R. Godmann, Dylan Molenaar, Matthias Ziegler, Julius M. Pfadt

Correspondence concerning this supplementary material or the main manuscript should be addressed to Henrik R. Godmann, Department of Psychological Methods, University of Amsterdam, Nieuwe Achtergracht 129, Amsterdam, The Netherlands. E-Mail: hrgodmann@gmail.com / h.r.godmann@uva.nl.

## Contents

- `ParaBeliefsDataGit.csv`: the data of the running example (14 items, Age z-standardized, Male; N = 2,608), from Hoogeveen et al. (2024).
- `ParaBeliefsDataJASPmnlfa.jasp`: the JASP file with the analyses of the article.
- `MNLFA_in_R.Rmd`: the same analyses in R (lavaan for the pre-configural check, MoFIA for the MNLFA models).
- `AppendixA_SoftwareComparison.pdf`: Online Appendix A, which compares the MNLFA analysis in JASP and its R package MoFIA with Mplus on three real and six simulated data sets.

## MoFIA

The MNLFA analysis in JASP uses the R package [MoFIA](https://github.com/hrgodmann/MoFIA) (Moderated Factor and Item Analysis) as its estimation engine. The results in Appendix A were obtained with MoFIA 0.2.0. All files of that comparison (data, R scripts, Mplus inputs and outputs) are installed with MoFIA in the folder `examples/comparisons` (on GitHub: [`inst/examples/comparisons`](https://github.com/hrgodmann/MoFIA/tree/main/inst/examples/comparisons)):

```r
# install.packages("remotes")
remotes::install_github("hrgodmann/MoFIA")
system.file("examples", "comparisons", package = "MoFIA")
```
