# Themes
Easy theme selection/styling: https://github.com/dunovank/jupyter-themes

# Unittests

Write and run unittests without leaving Jupyter:

```python
import unittest

class Test_MyTestCase(unittest.TestCase):
    def test_something(self):
        assert 1==1

suite = unittest.TestLoader().loadTestsFromTestCase(Test_MyTestCase)
unittest.TextTestRunner().run(suite)
```

Or, to run tests from outside files, simply run
```
!nosetests
```