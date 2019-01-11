# Package deployment with Travis and AppVeyor

[Travis](travis-ci.org) and [AppVeyor](appveyor.com) allow continuous package checking every time you commit to GitHub. Not only does this help to prevent introduction of bugs early on, but also allows testing the packages on multiple operating systems (Linux and macOS on Travis, Windows on AppVeyor). 

Part of the checking process involves building the binaries for the OS (Mac and Windows), which can then be uploaded and attached to GitHub Releases using the Deploy service. This provides an automated way to build package binaries, which can be bundled with the Windows and Mac Installers using a similar process. 


## Triggering a deployment

R packages should be using the `git flow` workflow, which involves working on a `dev` branch. When ready for a release, use `git flow release start NEXT_VERSION`, finalise the release, and push to github (`git flow release publish`). Be sure to update the package version in `DESCRIPTION`.

Now over on GitHub, create two new Pull Requests:
- `master` :arrow_left: `release/NEXT_VERSION`
- `dev` :arrow_left: `release/NEXT_VERSION`

Once CI checks have passed, merge and close these, and then create the package release by going to the "Releases" page on the package repository and clicking on "Draft a new release". Set the tag version correctly (i.e., `NEXT_VERSION`), and make sure the target is set to master. Release title should be "PackageName NEXT_VERSION", and the description can be empty for now. Once ready, publish the release.

Now the magic happens! AppVeyor and Travis will see the new tag and run deployment, automatically uploading the binaries to the release. Once finished, go back and set the release description by copying and pasting the change log for the version from `NEWS.md`.