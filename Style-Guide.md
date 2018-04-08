We are following the mlr style guide:
https://github.com/rdatsci/PackagesInfo/wiki/R-Style-Guide

Naming conventions:

* Functions: camelCase (e.g. exampleFunction(...)
* Variables: separated by dot (e.g. feature.sliders). 
* Exception: Shiny variables are separated by '_' (e.g input$iceplot_centerpoint, output$zoomed_plot), because shiny throws errors with dot separated variable names 