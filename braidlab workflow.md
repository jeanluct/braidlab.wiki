# *braidlab* workflow

## General structure of repository and workflow

The *braidlab* repository is maintained following the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow:

* The `master` branch only contains releases, with tags `release-X.Y.Z`, etc.
* The `develop` branch is the main development trunk.
* Most new features get their own branch, with parent `develop`.  These are usually called `issXXX-<description>`, where `XXX` is the issue number.
* New features get [merged](#merging-a-feature-branch)
 into `develop` when ready.  Use `git merge --no-ff` to force a commit message.
* Create release branch `release-X.Y.Z-branch` when getting ready for release (feature freeze, polish).  Right before release, the commit is tagged `makedist-release-X.Y.Z`.  Then the `devel` folder is deleted and the branch is merged into `master`.
* Tag `master` with `release-X.Y.Z`.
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

