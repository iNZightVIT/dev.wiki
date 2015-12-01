If you're really keen, read this
- [The Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

If you're not really keen, read the important parts:
- [Cloning a repository](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository#Cloning-an-Existing-Repository)
- [Branches](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [SSH Keys](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key)


In short, your typical workflow will look something like:
```{bash}
git pull origin master
... make changes ...

git status
git commit -am 'Added an amazing new feature'
git pull origin master
git push origin master
```

That second `git pull` is there just in case something changes on the server, but don't worry, git will tell you if you try to push when this has happened.