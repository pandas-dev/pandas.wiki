## Python
### Testing for versions

```python
In [1]: from distutils.version import LooseVersion
In [2]: LooseVersion(np.__version__)>='1.7.0'
Out[2]: True
```

### Skipping an entire file full of tests on a failed import of a module named `a_module`
```python
import nose

try:
    import a_module
except ImportError:
    raise nose.SkipTest
```

## Git
### add the pandas remote repository to your fork and name it upstream
```sh
git remote add upstream git://github.com/pydata/pandas
```

### pull in the latest upstream changes without merging
```sh
git fetch upstream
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
This tip allows you to rebase relative to `upstream/master` which allows you to do squash commits from the point at which your fork diverged from pandas upstream