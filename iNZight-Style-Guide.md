The following are ~~merely tips to help maintain your (and your successor's) sanity~~ useful if you want to keep your job. It is ~~not~~ intended to be a presumptuous list of suggestions to enforce my preferences on you (many others have already beaten me to this - e.g. [Google, 2013](https://google.github.io/styleguide/Rguide.xml#assignment)).

* Let operators breathe (to avoid introcular trauma).
```{r}
###  Example 1: OK
daxpy <- function(a, x, y) a * x + y

###  Example 2: NOT OK
daxpy<-function(a,x,y)a*x+y
```


* Try to use no more than 80 characters per line. ~~If you're developing Lite or CAS, go with 70 :+1:~~
```{r}
###  Example 1: OK
poly5 <- function(x, a, b, c, d, e) 
  a * x^5 + b * x^4 + c * x^3 + d * x^2 + e

###  Example 2: Bit hard to read, isn't it?
poly5 <- function(x, a, b, c, d, e) a * x^5 + b * x^4 + c * x^3 + d * x^2 + e * x
```

* Indent consistently - stick with your choice throughout the script (2 is best).
```{r}
###  Example 1: OK
if (1 > 2) {
  print("Boo")
} else {
  print("Hoo")
}

###  Example 2: NOT OK
if (1 > 2) {
  print("Boo")
} else {
    print("Hoo")
}
```

* Avoid repeating yourself - do the work once.
```{r}
### Example 1: OK
myDist <- function(x, y) sqrt(x^2 + y^2)
myDist(10, 20) + myDist(30, 40)

###  Example 2: NOT OK
sqrt(10^2 + 20^2) + sqrt(30^2 + 40^2)
```

* Avoid repeating others - be lazy. 
```{r}
### Example 1: Awesome
dist(c(10, 20)) + dist(c(30, 40))

### Example 2: Didn't do enough research.
myDist <- function(x, y) sqrt(x^2 + y^2)
myDist(10, 20) + myDist(30, 40)
```

* Stick with your choice of assignment operator.
```{r}
###  Example 1: For iNZight developers - especially when working with Reference Classes!
###             Because `<-` and `<<-` are both needed, so it's more consistent to use:
a <- 10
b <- 20
c <- a + b

### Example 2: For web-based developers (eh ...)
a = 10
b = 20
c = a + b

###  Example 3: Just don't do it this way.
a = 10
b <- 20
c = a + b
```
__A few notes on assignment operators:__
This applied to GUI development in iNZight, not sure about Shiny. The `<-` operator is preferred for a few reasons. If you are assignment a property, you __have__ to use `<<-`, so for consistency `<-` should be used for internal assignment. Second, many functions within a reference class are defined as part of a __list__, and so they must be "assigned" using `=`:
```{r}
stuff <- list(a = function() { ... },
              b = function() { ... })
```
Thus, by using `<-` it is easier to tell quickly whether a function is a __method__ of the object, or just a standalone function.

* Comment on your code - your successor and the future you will love you for it.
```{r}
###  Example 1: daxpy refers to double (variable type) a times x plus y.
daxpy <- function(a, x, y) a * x + y

###  Example 2: What the hell is daxpy? (worst case scenario)
daxpy<-function(a,x,y)a*x+y
```


* For the love of God and all that is dear to Emacs users, **don't use underscores**.
```{r}
###  Example 1: Acceptable.
myFunction <- function(x, ...)

###  Example 2: You're fired.
my_function <- function(x, ...)
``` 