The following are merely tips to help maintain your (and your successor's) sanity. It is not intended to be a presumptuous list of suggestions to enforce my preferences on you (many others have already beaten me to this).

1. Let operators breathe (to avoid introcular trauma).
```{r}
###  Example 1: OK
daxpy = function(a, x, y) a * x + y

###  Example 2: NOT OK
daxpy=function(a,x,y)a*x+y
```

2. Try to use no more than 75 characters per line.
```{r}
###  Example 1: OK
poly5 = 
  function(x, a, b, c, d, e) 
    a * x^5 + b * x^4 + c * x^3 + d * x^2 + e

###  Example 2: Bit hard to read, isn't it?
poly5 = function(x, a, b, c, d, e) a * x^5 + b * x^4 + c * x^3 + d * x^2 + e * x
```

3. Indent consistently - stick with your choice throughout the script.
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

4. Avoid repeating yourself - do the work once.
```{r}
### Example 1: OK
dist = function(x, y) sqrt(x^2 + y^2)
dist(10, 20) + dist(30, 40)

###  Example 2: NOT OK
sqrt(10^2 + 20^2) + sqrt(30^2 + 40^2)
```

5. Stick with your choice of assignment operator. 
```{r}
###  Example 1: OK
a <- 10
b <- 20
c <- a + b

###  Example 2: NOT OK
a = 10
b <- 20
c = a + b
```

6. Comment on your code - your successor will love you for it.
```{r}
### daxpy refers to double (variable type) a times x plus y.
daxpy = function(a, x, y) a * x + y
```


