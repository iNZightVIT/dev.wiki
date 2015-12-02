In the distant, distant future....maybe consider a switch from GTK to Qt. Main win is [portability](https://www.wikivs.com/wiki/GTK_vs_Qt#Portability), which is a biggie.

And... there's already an R interface (written by the author of RGTk2): [qtbase](https://cran.r-project.org/web/packages/qtbase/index.html). To try it out:

```{bash}
sudo apt-get install qt4-dev-tools libqt4-dev libqt4-opengl cmake git
git clone http://github.com/ggobi/qtbase.git
R CMD INSTALL qtbase
```
