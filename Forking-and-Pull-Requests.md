In a collaborative environment, something the basic "push/pull" workflow isn't enough, especially if you are working on the same package. Additionally, many of the build features in iNZight build directly from the master branch of the repository, which means any changes&mdash;whether intended or not&mdash;will be pushed live onto the repository from which users update. For this reason, we'll try to use forks and pull requests (PR) to try avoid introducing major bugs.

## Forks

This is just a copy of the master repository on your own Github account. You can push to and pull from it as much as you like (predominantly, this means you can push incomplete code so you can work from multiple locations, although you should still use branches for development). The tricky part comes if someone else modifies the master repository! You'll need to pull these changes before you can submit your final PR.

### An example

* You're developing the package at `iNZightVIT/iNZightTS`
* You have a fork called `user123/iNZightTS`

In every day push/pull, you will use the following:
```{bash}
git pull origin master
git push origin master
```
While the `origin master` part can generally be omitted, it's good practice to use it.

* `origin`: this is just a name that tells git to use the remote URL corresponding to `origin` (in the example, it will be `https://github.com/user123/iNZightTS.git`). 
* `master`: this is the name of the branch. [[More here|Git Basics]]

So, you've been working on it for a while and you want to get ready to submit a pull request for a new feature you've added. Hmm, looks like someone else has been working on something else in the same package! No worries! Again, using the `iNZightTS` example:
```{bash}
git remote add upstream https://github.com/iNZightVIT/iNZightTS.git
git fetch
git merge upstream/master
```

If you haven't modified the same code, you should be OK. [More information here](https://help.github.com/articles/syncing-a-fork/). Now you should be ready to submit a pull request.


## Pull Requests

These are pretty easy if you've forked a repository. Just go to your forked copy of the repository (for example, https://github.com/user123/iNZightVIT) and click "Compare & Review". In most cases you'll just add some comments about what you've done, and click "Create Pull Request". If it's more complicated, [check this out](https://help.github.com/articles/using-pull-requests/).