# *braidlab* workflow

## General structure of repository and workflow

The *braidlab* repository is maintained following the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow:

* The `master` branch only contains releases, with tags `release-X.Y.Z`, etc.
* The `develop` branch is the main development trunk.
* Most new features get their own branch, with parent `develop`.  These are usually called `issXXX-<description>`, where `XXX` is the issue number.
* New features get [merged](#merging-a-feature-branch)
 into `develop` when ready.  Use `git merge --no-ff` to force a commit message.

## Before creating a release

* Any final issues that should be resolved?  Close resolved issues, move other issues to a different milestone.
* Is `CHANGELOG.md` up to date?  Review commit log.
* Should the copyright year or email addresses in `COPYING` be updated?  Use `devel/insertboiler` script.
* Any links to update in `README.md`?  Any years?  Any new contributors to thank?
* Should the instructions in the guide be updated?  Inspect examples in guide to make sure the output hasn't changed.
* Should any code in `extern` be updated?
* Run the testsuite, with and without the `'nomex'` option.
* Has the `develop` branch been pushed to GitHub?

## Creating a release

* From the `develop` branch, make sure `CHANGELOG.md` is up to date.  Update version number and release date.  (Leave unreleased section; it will be removed in the master branch.)
* Also update the links in `CHANGELOG.md` at the bottom giving differences between versions.
* Commit those changes to `CHANGELOG.md` in `develop`.
* From `develop`, hardwire the file `doc/getrelease.tex` to contains the explicit release number `X.Y.Z` instead of the `\input` statement.  Then from the `doc` folder run
```
make distclean; make
```
* Commit only `braidlab_guide.pdf` to `develop` (do not commit `getrelease.tex` yet, since we don't want the hardwired version in the `develop` branch).
* From develop, create release branch `release-X.Y.Z-branch`:
```
git checkout -b release-X.Y.Z-branch
```
* Commit the hardwired `doc/getrelease.tex` to `release-X.Y.Z-branch`.
* Remove the `[Unreleased]` section of `CHANGELOG.md`, commit to `release-X.Y.Z-branch`.
* Some more polish, as needed.
* Right before release, tag the last changeset with `makedist-release-X.Y.Z`:
```
git tag makedist-release-X.Y.Z
```
Then delete the `devel` folder in the branch `release-X.Y.Z-branch` in preparation for merging into `master`.  The tag is necessary to make the distribution later, since the `devel` folder contains the `makedist` script.
* Following these instructions, merge the branch `release-X.Y.Z-branch` into `master`, then tag `master` with `release-X.Y.Z`, and delete the release branch:
```
git checkout release-X.Y.Z-branch
git pull
git checkout master
git pull
git merge --no-ff release-X.Y.Z-branch  # might get merge conflict with doc/getrelease.tex
```
Resolve the merge conflicts (remember to delete all the `=====` -- it's easy to forget).  To continue:
```
git push
git tag -a release-X.Y.Z -m "Merge release-X.Y.Z-branch into master"
git push --tags
git branch -d release-X.Y.Z-branch             # we no longer need the release branch
git push origin --delete release-X.Y.Z-branch  # may not be necessary
```
The net result is that we have two tags: `release-X.Y.Z`, which is the actual release, and `makedist-release-X.Y.Z`, which is the same release but with the `devel` folder included.  The latter is used to make a zip/tarball of the release as described below.
* The only time we branch off `master` is for a hotfix (small but important bug fix).  The hotfix gets its own branch and is merged back into `master` and `develop`.
* To make a distribution binary, run from the project root
```
git checkout makedist-release-X.Y.Z
./devel/makedist
```
This will build the project binaries and create the file `braidlab.tar.gz` and `braidlab.zip`.

See also [this](http://nvie.com/posts/a-successful-git-branching-model/).

## Merging a feature branch

When merging a branch we typically follow [these steps](http://stackoverflow.com/questions/8614112/how-to-close-off-a-git-branch):
```
git checkout <feature-branch>
git pull
git checkout <release-branch>
git pull
git merge --no-ff <feature-branch>
git push
git tag -a branch-<feature-branch> -m "Merge <feature-branch> into <release-branch>"
git push --tags
git branch -d <feature-branch>
# For git >= 1.7:
git push origin --delete <feature-branch>
# For older git (less natural syntax):
#git push origin :<feature-branch>
```
Basically, you tag the branch and then delete it. Branches are only pointers, as are tags. The difference is that branches are also heads, and move with each commit.

## Merge commit when pulling

Usually helpful to avoid the "merge commit" when pulling by using `git pull --rebase origin master`.  See also [`git up`](https://pypi.python.org/pypi/git-up/1.2.1), which does this automatically.

## Roll back a commit

`git reset --hard`