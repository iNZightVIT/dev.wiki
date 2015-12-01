Note that all the points from the [R Style Guide](https://github.com/iNZightVIT/dev/wiki/iNZight-Style-Guide) apply too. The suggestions here are simply specific to `shiny`.

* Consistent style: Stick with your choice throughout your script.
```{r}
###  Example 1: OK
output$boo = renderText({
  "Boo"
})

output$hoo = renderText({
  "Hoo"
})

###  Example 2: Also (but less) OK 
output$boo = 
  renderText({
    "Boo"
  })

output$hoo = 
  renderText({
    "Hoo"
  })

###  Example 3: NOT OK
output$boo = 
  renderText({
    "Boo"
  })

output$hoo = renderText({
  "Hoo"
})
```
* Static parameters: Define all your non-reactive global parameters ONCE in a separate file, and source it ONCE in `app.R` or `server.R`.
```{r}
###  Example 1: OK
###
###  utils.R
update = "December 25, 2015" 
...

###  server.R / app.R
source("utils.R")
server = 
  function(input, output, session) {
    output$update = renderText({
      update
    })
   ...
  }

###  Example 2: NOT OK
###
###  utils.R
update = "December 25, 2015" 
...
###  ui.R
update = "December 25, 2015" 
ui = 
  function(...) {
  ...
  }

###  server.R
update = "December 25, 2015" 
server = 
  function(...) {
    output$update = renderText({
      update
    })
   ...
  }
```
* Reactive containers: Handle dynamic/reactive parameters using reactive containers (`reactiveValues`) rather than polluting the top level.
* Isolate reactivity: Use `isolate` with `observe` liberally to avoid unnecessary reactive overhead. 
* Check inputs: Perform input checks religiously using `validate`.





