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