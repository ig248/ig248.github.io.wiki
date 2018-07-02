# Customisation & Add-ons
## Themes
Easy theme selection/styling: https://github.com/dunovank/jupyter-themes

## Hide Code
for producing polished reports/slides
https://github.com/kirbs-/hide_code

# Testing and Profiling
## Unittests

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

## Performance Profiling
### Timing
`%%time` for single execution, `%%timeit` for multiple

### Profiling
```
pip install line-profiler
```

#### Function profiling
`%prun`, `%%prun`

#### Line profiling
```
%load_ext line_profiler
%lprun -f module.class.function_to_profile code_using_function_to_profile()
```
### Memory
```
pip install memory_profiler
```
#### Memory profiling overall
`%memit` - usage as in `%timeit`

#### Memory profiling by line
`%mprun` - usage as in `%lprun`

# Other Magics
## Auto-reload modules
Should work for modules being edited externally
```
%load_ext autoreload
%autoreload 2
```
A more convenient option is to add these lines to your IPython config file, in `~/.ipython/profile_default/ipython_config.py`:
```
c.InteractiveShellApp.extensions = ['autoreload']     
c.InteractiveShellApp.exec_lines = ['%autoreload 2']
```

# Export and Convert
Auto-generate reports etc. from command line:
```
jupyter nbconvert --to hide_code_html --execute Dashboard_Notebook.ipynb
```