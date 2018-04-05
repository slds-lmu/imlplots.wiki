`imlplots ` is an R package that provide an interactive Shiny dashboard for three kinds of Interpretable Machine Learning (IML) plots
 
* Partial Dependence Plots (PDP)
* Individual Conditional Expectation (ICE) plots
* Accumulated Local Effect (ALE) plots

The package can be installed directly from github with devtools

```
# install.packages("devtools")
devtools::install_github('juliafried/imlplots')
library(imlplots)
```

The `imlplots` package must be used together with the `mlr` package, for more information visit [mlr-org](https://github.com/mlr-org/mlr). 

We provide three examples for introducing `imlplots`

* [Quickstart](https://github.com/juliafried/imlplots/wiki/Quickstart)
* [`imlplots` for regression tasks](https://github.com/juliafried/imlplots/wiki/imlplotsForRegression)
* [`imlplots` for classification tasks](https://github.com/juliafried/imlplots/wiki/imlplotsForClassification)