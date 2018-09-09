For a well-done graphical introduction to Git, check this out:

http://pcottle.github.io/learnGitBranching/

### Create a fork and a local clone

You will need your own fork to work on the code. Go to the https://github.com/pandas-dev/pandas and hit the ``Fork`` button (top-right). The repository is forked under your account. Then, move to your account page and forked repository. You can clone your fork to your machine using URL displayed in ``SSH clone url`` on right. Note that URL must include your account name rather than ``pandas-dev`` in below example:

```sh
git clone git@github.com:pandas-dev/pandas.git
```

### add the pandas remote repository to your fork and name it upstream

```sh
git remote add upstream git://github.com/pandas-dev/pandas
```

### pull in the latest upstream changes without merging
```sh
git fetch upstream master
```

### fetch changes from upstream and rebase off of latest upstream/master changes
```sh
git fetch upstream
git rebase upstream/master
```

### fetch and then rebase interactively to squash, reword, fix, otherwise change some commits 
```sh
git fetch upstream
git rebase --interactive upstream/master
```
This tip allows you to rebase relative to `upstream/master` which allows you to do squash commits from the point at which your fork diverged from pandas upstream.  This can also be done with
```sh
git rebase -i HEAD~#
```
where # is the number of previous commits to combine.

### Pushing your changes and create a Pull Request (PR)

Push your commits to your own fork:

```sh
git push origin
```

To create a PR from there, see https://help.github.com/articles/creating-a-pull-request

To push subsequent commits to the remote repository from that branch use:
```sh
git push -f 
```

### working on top of a branch that might be rebased
**NOTE: This *only* applies if you are working on a branch *other* than master, which could be rebased by its current owner.** If you're working off of a topic branch that might be rebased by others, you might want to keep closer track of where you started and the end of your commits so you can rebase painlessly.

When you checkout the branch initially, tag it as a base commit, e.g. (assuming `upstream` is a remote):
```bash
git checkout upstream/some-branch
# tag base of branch
git tag some-branch_base some-branch
git checkout -b my-working-branch
```

Then, when you want to put your commits on top of the updated branch (whether rebased or not), you can do:
```bash
git fetch upstream # update remote
git checkout upstream/some-branch # results in detached HEAD
# put your commits on top
git cherry-pick some-branch_base..my-working-branch
# delete previous branch and put your changes into the new branch
git branch -D my-working-branch
git checkout -b my-working-branch
# update the tag to refer to the new base
git tag -d some-branch_base
git tag some-branch_base some-branch
```

## Making your `git` life easier when hacking on `pandas`
### list your global `git` config values
```sh
git config --list --global
```

### don't clobber file permissions
```sh
git config --global core.filemode false
```

### keep the line endings the same as the input file, i.e., don't convert them to *your* platform
```sh
git config --global core.autocrlf input
```