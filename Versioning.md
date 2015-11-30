Version numbering is important. Especially when things happen when you change the version number. Such as "automatic" software updates (that require a user to click something ... super automatic!).

1. [Semantic Version Numbering](Versioning#semantic-version-numbering--x.y.z)
2. [R Packages](r-packages)

***

## Semantic Version Numbering: x.y.z

We try to use a three-component versioning system, where:

- **x**: the major version; if changes are **NOT** backwards compatible, then you increment this number.

- **y**: the minor version; if the changes are pretty substantial (new feature, obvious changes for users), but it is *still backwards compatible* with the previous version, then increment this number.

- **z**: the patch version; if you fix a bug, or something really small, you increase this number - there shouldn't be any changes to how things work.


### Backwards compatibility

The software works with everything else. Because most of what we do involves R packages, we always want changes to be backwards compatible! If not, everything breaks. So, the only time you'll increment the major version number is if you've made some really massive changes (for example, completely rewriting parts of it). It probably won't be backwards compatible. Or you can do what silly people do and create a whole new package .........

### Development version

If you are working on a development version (hopefully on a development branch!!) then you can give it the version `x.y.z-900`. This just makes it stand out as a development version, which makes it easier for me to make sure I'm pushing the correct things to the repository ... 


### Beta and Release versions

If the software is in beta, it has a version *less than 1* (i.e., `0.3.2`). However, once it's released to the public, you typically give it version `1.0.0`. Don't release something as version `0.1.0` or, worse, `0.0.1`!!!


### R Packages

In the `DESCRIPTION` file there is a version and a date - these get incremented when you change things. Remember, when you develop something, make a dev branch, add `-900` to the version, and then when you're ready to make it live, make sure it can be merged, increment the version number correctly, and make a pull request. Thanks.