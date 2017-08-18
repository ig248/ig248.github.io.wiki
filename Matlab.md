# MATLAB
## multicore notes
```
>> feature('numCores')
MATLAB detected: 2 physical cores.
MATLAB detected: 4 logical cores.
MATLAB was assigned: 4 logical cores by the OS.
MATLAB is using: 2 logical cores.
MATLAB is not using all logical cores because hyper-threading is enabled.

ans =

     2
```

```
>> str2num(getenv('NUMBER_OF_PROCESSORS'))

ans =

4
```