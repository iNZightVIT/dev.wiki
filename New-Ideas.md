We have loads of new ideas that we want to implement in iNZight. Here are some of the main ones that should fit into a fairly "self-contained" project.

- [[More advanced data loading|Data Loading/Importing]] - underway
- [[Maps module|Visualising Map Data]] - underway
- [[New Time Series module|Time Series Update]] - underway
- [[Multiple Response module|Multiple Response Module]] - underway
- [[Add-on modules|Modules]]
- [[Interactive Graphics]] - underway
 

__Writing R Code History__  
We would like as much of the stuff within iNZight to keep a log of R function calls that users can access. This has started in the Model Fitting module, but nowhere else. Keep this in mind when writing GUI's: anywhere you call a function, "history" should be saved. 

***

Some related projects:

__Online VIT module__  
Either something implemented in Shiny that outputs an SVG that can be animated by javascript, or just a javascript page that loads data into memory, and generates the plots and animates them, all without sending any requests off to the server.


Some very unlikely projects:

__[[GTK to Qt]]__ (for portability) - would require a complete rewrite, which&mdash;if ever done&mdash;wont be done in R.