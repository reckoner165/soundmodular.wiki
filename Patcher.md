### Patcher Class

The Patcher Class attempts to imitate a patch bay. Each Patcher instance creates wave and PyAudio objects, hence setting up playback and recording.
The parameters are passed to the constructor in the form of an `options` dictionary.
```python
    options = {'format': pyaudio format (int),                      # Recommended to use PyAudio constants
               'channels' : number of channels (int),
               'sampling_rate' : sampling rate (int),
               'save_file' : path to save output audio (string)
               }
```
Usage:
```python
options = {
    'format': paInt16,
    'channels': 2,
    'sampling_rate': 22000,
    'save_file': 'testfile.wav'
}

patcher = Patcher(options)
```
The Patcher class by default creates its own instance of [Module](https://github.com/reckoner165/soundmodular/wiki/Module).