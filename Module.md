### Module Class

The Module class is contains a suite of functions that operate on lists corresponding to audio blocks. These may be sound sources (oscilators, generators), effects modules or utility modules.
An instance of the Module class is created during the initiation of the Patcher class.
It is however, possible to create your own custom PyAudio/wave instance and merely use a Module object without Patcher.

Usage:
```python
sampling_rate = 11000
module = Module(sampling_rate)
```
The Module class contains a number of [functions](https://github.com/reckoner165/soundmodular/wiki/Functions) that can be patched together to create a signal flow. 