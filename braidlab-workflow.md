# *braidlab* workflow

## General structure of repository and workflow

The *braidlab* repository is maintained following the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow:

* The `master` branch only contains releases, with tags `release-X.Y.Z`, etc.
* The `develop` branch is the main development trunk.
* Most new features get their own branch, with parent `develop`.  These are usually called `issXXX-<description>`, where `XXX` is the issue number.
* New features get [merged](#merging-a-feature-branch)
 into `develop` when ready.  Use `git merge --no-ff` to force a commit message.

## Creating a release

* From develop, make sure `CHANGELOG` is up to date.  Update version number and release date.
* From develop, create release branch `release-X.Y.Z-branch` when getting ready for release (feature freeze, polish):
```
git checkout -b release-X.Y.Z-branch
```
* In that branch, hardwire the file `doc/getrelease.tex` to contains the explicit release number.  Also update the guide by running `make clean; make` from the `doc` folder.  Commit these changes.
* Right before release, the commit is tagged `makedist-release-X.Y.Z`.  Then the `devel` folder is deleted and the branch is merged into `master`.  The tag is necessary to make the distribution later, since the `devel` folder contains the `makedist` script.
* Merge the branch `release-X.Y.Z-branch` into master, then tag `master` with `release-X.Y.Z`, and delete the release branch:
```
git checkout release-X.Y.Z-branch
git pull
git checkout master
git pull
git merge --no-ff release-X.Y.Z-branch
git push
git tag -a release-X.Y.Z -m "Merge release-X.Y.Z-branch into master"
git push --tags
git branch -d release-X.Y.Z-branch
git push origin --delete release-X.Y.Z-branch
```
* The only time we branch off `master` is for a hotfix (small but important bug fix).  The hotfix gets its own branch and is merged back into `master` and `develop`.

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
