
To show how you can use the `imlplots` Shiny app for regression tasks we use fire data, where the burned area of forests due to fires should be analyzed.

``` r
head(fire)
```

    ##   month day FFMC  DMC    DC  ISI temp RH wind rain area
    ## 1     3   5 86.2 26.2  94.3  5.1  8.2 51  6.7  0.0    0
    ## 2    10   2 90.6 35.4 669.1  6.7 18.0 33  0.9  0.0    0
    ## 3    10   6 90.6 43.7 686.9  6.7 14.6 33  1.3  0.0    0
    ## 4     3   5 91.7 33.3  77.5  9.0  8.3 97  4.0  0.2    0
    ## 5     3   7 89.3 51.3 102.2  9.6 11.4 99  1.8  0.0    0
    ## 6     8   7 92.3 85.3 488.0 14.7 22.2 29  5.4  0.0    0

The target variable is `area`, which is between 0.00 and 1090.84 ha.

``` r
summary(fire$area)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    0.00    0.00    0.52   12.85    6.57 1090.84

We create a regression task with target variable `area`.

``` r
fire.task = makeRegrTask(data = fire, target = "area")
```

Next we train some `mlr` models and create a list of models. Note: The order in your model list will determine the model order in the Shiny dashboard.

``` r
fire.rf = train("regr.randomForest", fire.task)
fire.glm = train("regr.glm", fire.task)

fire.models = list(fire.rf, fire.glm)
```

No we can open the `imlplots` Shiny app.

``` r
imlplots(data = fire, task = fire.task, models = fire.models)
```

The Shiny dashboard contains four tabs

-   Data
-   Settings
-   Plots
-   Learner Summary

The `Data` tab shows your used input data. This data is taken to generate IML plots. If you want to check how changes in the data effect your plot, you can simply filter in the `Data` tab.

<img src="pictures/data.PNG" width="100%" />

For filtering two options are given

1.  Plot all sampled observations: In this setting you can filter via the filters beneath the column titles and all rows will be used for plotting.
2.  Plot indiviudal observations: In this setting after using the filters, you have to manually select specific rows.

The next tab `Settings` contains all possible plot settings and the selected IML plot.

<img src="pictures/settings1.PNG" width="100%" />

There are various settings

1.  `Select graphics package`: You can select the graphics package - we offer `ggplot2` and `plotly`. Use `ggplot2` if your computer is not the fastest one.
2.  `Choose predictive model`: Choose one of your fitted models. The order in the dropdown is the order of your list.
3.  `Choose plot type`: We offer PDP, ICE and ALE plots If you select ICE plot, you will get a new selection field. Possible are `centered` and `regular` ICE plots
4.  `Variable of interest`: This dropdown will determine the x-axis of your plot

On the right side of the dashboard page, the selected plot is shown.

To check out effects, you can turn on `Select adjustable features`. This option allows you to set one of the variables to a specifc value.

<img src="pictures/settings2.PNG" width="100%" />

It is also possible to change the number of knots and lines (individual observations) with the shown sliders.

The ICE plot contains all sampled, individual observations in blue. The red line is from PDP.

<img src="pictures/settings3.PNG" width="100%" />

As described above, you can select between `Regular` and `Centered` ICE plots.

<img src="pictures/settings4.PNG" width="100%" />

The ALE plot can be selected, too. Please keep in mind, that the ALE plot has a different y-axis than the PDP and ICE plot.

<img src="pictures/settings5.PNG" width="100%" />

The third tab `Plots` shows the IML plot in full screen via the sub-tab `Zoomed plot`. The sub-tab `Scatterplot` shows the filtered and unfiltered scatterplot between the `variable of interest` and the `target` variable of the model.

In the `Data` tab we filtered for a high value of burned area and selected three individual observations.

<img src="pictures/plots1.PNG" width="100%" />

The filtered data scatterplot shows the selected high area values and also the three individual observations (in red).

<img src="pictures/plots2.PNG" width="100%" />

The unfiltered data scatterplot shows all data points and also the three individual observations (in red).

The fourth tab `Learner summary` shows the currently selected learner summary. If you want to see another summary, you have to select another model in the `Settings` tab.

<img src="pictures/learner1.PNG" width="100%" />

### Code for Copy & Paste

``` r
fire.task = makeRegrTask(data = fire, target = "area")

fire.rf = train("regr.randomForest", fire.task)
fire.lm = train("regr.lm", fire.task)
fire.glm = train("regr.glm", fire.task)

fire.models = list(fire.rf, fire.lm, fire.glm)

imlplots(data = fire, task = fire.task, models = fire.models)
```
