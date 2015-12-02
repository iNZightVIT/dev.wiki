It's 2015 - static graphs are a thing of the past. Perhaps the best course of action is to produce a plot using **iNZightPlots** then exporting it as a SVG file and adding interactivity using JS code...

If someone clever wants to write a, I dunno, `iNZight2JS` package* (or just a new function in iNZightPlots?) that goes:
```{r}
iNZightJS(x, y, ...) {
  p <- iNZightPlot(x, y, ...)
  grid.export(file = somefilelocation)
  
  # some fancy stuff to add JS interactivity to the SVG object exported ...
  browse("file:///path/to/output.html")

  return("path/to/output.html")
}
```
... then users can "click a button" on the main iNZight GUI that opens the plot as an interactive SVG in their browser.



__Footnotes__

\* Of course it could just be a new suite of functions, but there will be a lot of them! Methods for different types of plots, methods for adding interactivity widgets, etc. Again, it will potentially import a bunch of packages and we don't want to introduce these anywhere they aren't needed (Lite?). 