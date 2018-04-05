# Quickstart
You can fit classification and regression problems from the `mlr` package and analyse possible interaction effects in the Shiny dasbhoard.

For quickstart we take the popular Boston Housing data, where we want to predict the median housing price in Boston.
```{r}
head(boston)
```

For using `imlplots` Shiny dashboard, three input arguments need to be specified

* `data` - the input data
* `task`- the learning task
* `models` - one or several trained models

We create a regression task with `medv` as target variable.
The task structure is determined by `mlr` package.
```
boston.task = makeRegrTask(data = boston, target = "medv")
```

The `imlplots` dashboard allows the comparison of multiple learning algorithms, therefore we fit two different models - first a random forest and second a SVM.
```
rf.mod = train("regr.randomForest", boston.task)
glm.mod = train("regr.glm", boston.task)
```

The input for the Shiny app is a list of learners.
```
mod.list = list(rf.mod, glm.mod)
```

Now the Shiny app can be used.
```
imlplots(data = boston, task = boston.task, models = mod.list)
```

## Code for Copy & Paste
```
boston.task = makeRegrTask(data = boston, target = "medv")

rf.mod = train("regr.randomForest", boston.task)
glm.mod = train("regr.glm", boston.task)
mod.list = list(rf.mod, glm.mod)

imlplots(data = boston, task = boston.task, models = mod.list)
```