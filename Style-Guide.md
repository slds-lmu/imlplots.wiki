We are following the mlr style guide:
https://github.com/rdatsci/PackagesInfo/wiki/R-Style-Guide

Naming conventions:

* Functions: camelCase (e.g. exampleFunction(...)
* Variables: separated by dot (e.g. feature.sliders). 
* Exception: Shiny variables are separated by '_' (e.g input$iceplot_centerpoint, output$zoomed_plot), because shiny throws errors with dot separated variable names 

Shiny conventions:

- always store inputs as reactive values before using them in a reactive context
- reactive programming can get messy, as data streams are asynchronous. Ensure that a function receives the right inputs before executing, e.g. waiting that the UI has finished rendering and providing the right values, by using the `req` function.

```
observeEvent({
  df$values},
  {
  shiny::req(!is.null(df$values))
  print(df$values)
  }
)
```

- outputs:

```
output$<output_name> = renderUI({ 
   ...
   ...
})
```

- observers / event reactive functions:
```
 observeEvent({
   <reactive_values>},
   ignoreNULL = FALSE,
   ... ,
   { 
    ...
   }
)
```