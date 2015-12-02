Originally, nobody actually cared about proper package development and so the current set up is a complete mess. Unfortunately we have users using the software so we can't easily fix it. A work in progress, perhaps.


## Packages

* `iNZight` - the main application

* `iNZightPlots` - the powerhouse behind the graphics

* `iNZightModules` - functions for the additional "Advanced Modules"

* `iNZightTools` - tools that are not unique to `iNZight` (i.e., used in Lite too)

* `iNZightTS` - a Time Series package that needs loads of work

* `iNZightMR` - a package for analysing multiple response data

* `iNZightRegression` - a package for doing regression analysis a little more simply

* `iNZightMaps` (underway) - for plotting geographical data


## Internal Dependency Structure

This structure excludes additional packages developed outside of iNZightVIT.

```
iNZightTools  --------->  iNZight  <---------  iNZightModules
                            ^                    ^
                            |                    |----->  iNZightMaps
                            |                    |----->  iNZightTS
                          iNZightPlots  ---------+----->  iNZightRegression
                            ^*-------------------+----->  iNZightMR
```

\* the `iNZightPlots/iNZightMR` issue is that each imports the other. However, they do have specific roles so they cannot be merged into a single package. Two possible solutions are:

1. to make `iNZightMR` have a default plot, and use the `iNZightPlots` one if the `iNZightPlots` package is available.
2. `iNZightPlots` is unable to do comparison intervals unless the `iNZightMR` package is installed.

The former is probably the best option.
