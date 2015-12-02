As it is, iNZight is a single download which includes everything (basic iNZight, Time Series, Model Fitting, and Multiple Response). However, as we look to add more modules, the overall size of the iNZight installation will increase. To get around this, we need to implement a "modular" structure to these modules so they can be installed one-by-one as users want them.


## The Function of Modules

The idea behind each module will be to solve one more-or-less independent problem. For example, Time Series deals exclusively with Time Series data, Maps will deal with geographical data of some sort. The back-end functionality can therefore be retained in one or more (preferably as few as possible) R packages. The module GUI will simply make interaction with the package(s) intuitive and easy. **NOTE** the focus is not on implementing all of the functionality of the package, but just the most important ones.

The modules themselves should be as intuitive as possible, and mimic the base iNZight structure where possible. Any "set up" steps that are required by the module (e.g., selecting a Time Series variable, or the Location variable(s) in map data) should be presented as a one-time pop-up box that is clear and easy to work through. 
Once this initial set up is complete, the module should replace the default iNZight control panel, but be as similar and simple as possible.


## The Structure of Modules

Add on modules will consist of two parts:

__1. R package__  
The R package will either be written specific for the purpose of providing the functionality, or else it will consist mainly of wrappers for other package functions. The package should be named `iNZightX`, where `X` is the name of the module (for example, `iNZightTS`, `iNZightMaps`). 

Additionally, any example data sets for demonstration purposes should be included in the package's `data` folder.

__2. User Interface__  
The GUI is written in `gWidgets2` using Reference Classes, and added as a file to the `iNZightModules` package. The file name should be the same as the package name (`iNZightTS.R`, `iNZightMaps.R`, etc.).


## Integration with iNZight

We hope the integration to be an automated process. There are three parts to this:

__1. Adding to Advanced menu__  
The advanced menu will be built using a script that loops through the "functions" in the `iNZightModules` package and for each add an entry that calls the necessary function. 

__2. Download Modules__  
When a user selects an uninstalled module, iNZight will use the meta information to download the appropriate R package (e.g., `iNZightMaps`) from the `docker` repository. This will include all dependencies. 

__3. Integrated UI and Graphics__  
The UI for the module should swap out with the main control panel in iNZight. Any graphics produced should appear in the main window and all tool bar buttons should still work (Add to plot, Inference, etc. should be disabled when not needed).