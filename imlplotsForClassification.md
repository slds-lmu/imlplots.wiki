
For the classification example only the differences to the regression example will be explained. We use the titanic data set from [kaggle](https://www.kaggle.com/c/titanic) for this example.

Again we create a task. This time we only fit one random forest. Afterwards we open the app.

``` r
titanic.task = makeClassifTask(data = titanic, target = "Survived")
titanic.rf = train("classif.randomForest", titanic.task)
imlplots(data = titanic, task = titanic.task, titanic.rf)
```

This time it is useful to select `plotly` in the `Select graphics package` dropdown.

<img src="pictures/settings6.PNG" width="100%" />

This allows you to deselect single classes to increase the visability of individual lines, which is very useful for ICE plot.

<img src="pictures/settings7.PNG" width="80%" />

<img src="pictures/settings8.PNG" width="80%" />
