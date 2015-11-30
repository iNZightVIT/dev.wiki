The following are ~~merely tips to help maintain your (and your successor's) sanity~~ useful if you want to keep your job. It is ~~not~~ intended to be a presumptuous list of suggestions to enforce my preferences on you (many others have already beaten me to this).

* Let operators breathe (to avoid introcular trauma).
```{r}
###  Example 1: OK
daxpy <- function(a, x, y) a * x + y

###  Example 2: NOT OK
daxpy<-function(a,x,y)a*x+y
```


* Try to use no more than 75 characters per line. If you're developing Lite or CAS, go with 70 :+1: 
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

* Avoid repeating others - be lazy. **LIKE**
```{r}
### Example 1: Awesome
dist(c(10, 20)) + dist(c(30, 40))

### Example 2: Didn't do enough research.
myDist <- function(x, y) sqrt(x^2 + y^2)
myDist(10, 20) + myDist(30, 40)
```

* Stick with your choice of assignment operator. **WARNING** which ever you choose to stick to will be wrong.
```{r}
###  Example 1: For iNZight developers.
a <- 10
b <- 20
c <- a + b

### Example 2: For web-based developers.
a = 10
b = 20
c = a + b

###  Example 3: Just don't do it this way.
a = 10
b <- 20
c = a + b
```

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

###  Example 3: 100% Wrong. Dots are for variables, not functions.
my.function = function(x, ...)

###  Example 4: For tell029.
my_func.tion=function(arg_1,arg_2,...)
```
(Note in the above how Github's syntax highlighting proves that the `<-` should be used for assignment)
(Note that most programming languages aren't insane enough to have two separate operators for assignment)
(Note also that `<-` is also the quickest route carpel tunnel)