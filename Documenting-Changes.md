This is a very important aspect of collaborative development, as well as something our users often want to be able to look at. For example, teachers using iNZight in the classes will want to know what's changed so they can decide on updating the version they use, and how this will affect their teaching material.


## When to Document Changes

When developing, because we are using `git`, the first thing to do is __use informative commit messages__. For example,
```{bash}
git commit -m "Fixes a bug that that caused a black hole to form in the user's study"
```
as opposed to
```{bash}
git commit -m "Improvements + bug fixes"
```
which doesn't help future reference.

The second step is to make a list (somewhere) of things you __are going__ to fix/implement/do. For example, you can use Github Issues (this should be the go-to, and hopefully will be in future). This way any comments and discussions, and relevant commits, are all collected together and can easily be referenced and looked back on in the future.

Third, keep the `inst/NEWS.Rd` file up-to-date as you code. When you add a new feature, add it to the `NEWS` file (it doesn't have to be correct, you can just add comments at the top and format these later when it comes to release time). The same goes for bug fixes and so on. 


## How to Document Changes

To make changes accessible, there are two potential formats (for R package development):

1. A `NEWS.Rd` file - this is the standard format, and has been around for ages,
2. A `NEWS.Md` file - this takes advantage of the more recent Markdown format, which is easy to read in its raw form, and is well supported on Github. However, R doesn't know how to present this as "NEWS" information.

Most of our users will be accessing iNZight via GUI, so having a NEWS file that can be displayed to them would be of great advantage. The `Rd` format is good for this:
```{R}
news(package = "iNZight")
```
will display the information (specific versions can be requested, so a GUI for the latest version(s) could be provided). However, maintaining an `Rd` file is a nuisance.

Pick one, and stick with it - the website currently only takes `Rd` files, and all of the current NEWS files are in `Rd` format - if you prefer to use Markdown, go ahead, just make sure you keep everything tidy:

```
# Version 2.5 - 2016-01-12

## Major Changes
- a brand new feature
- another feature was modified fairly significantly

## Minor Changes
- changes some of the wording
- slightly better positioning of buttons

## Bug Fixes
- fixes a catastrophic bug that produced a black hole in the user's dining room
- also fixes a bug that prevents the user from drinking coffee whilst doing analyses

# Version 2.4.4 - 2016-01-08

# Bug Fixes
- fixes an issue that blah blah blah ... 
```

Always put new releases at the __top of the file__. And remember the versioning rules! The headings should be related to the version number, X.Y.Z:

- _X_ - when this changes, you'll probably (definitely) have some __Major Changes__
- _Y_ - when this changes, you'll mostly have __Minor Changes__ and __Bug Fixes__, but maybe a Major Change if it's not too major ...
- _Z_ - this should just be __Bug Fixes__. Only minor changes if that's how the bug was fixed, but even then it should probably result in a minor version increment, not a patch number. 


More in [[Versioning]]