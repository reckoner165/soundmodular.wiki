Following are the currently available functions in Module.
- [[osc_tone()|https://github.com/reckoner165/soundmodular/wiki/Functions#osc_tone]]
- [[wnoise()|https://github.com/reckoner165/soundmodular/wiki/Functions#wnoise]]
- [[clip()|https://github.com/reckoner165/soundmodular/wiki/Functions#clip]]
- [[sinusoid_fm()|https://github.com/reckoner165/soundmodular/wiki/Functions#sinusoid_fm]]
- [[filterbank_22k()|https://github.com/reckoner165/soundmodular/wiki/Functions#filterbank_22k]]
- [[mix()|https://github.com/reckoner165/soundmodular/wiki/Functions#mix]]

***

#### osc_tone()
>Generates impulse response of a second order linear filter
```
osc_tone(duration, frequency)

    :param duration: Duration in seconds (int)
    :param frequency: Frequency in Hz (int)
    :return: Output audio block (list)
```

Usage:
```python
# Oscillator -> Out
tone = module.osc_tone(1, 440)
patcher.to_master(tone, 0.5, 0.5)
```

#### wnoise()
>White noise generator. Returns stereo interleaved list.  
```
wnoise(duration,decay,gain)

    :param duration: Duration in seconds (int)
    :param decay: Logarithmic decay time in seconds (int)
    :param gain: Initial gain (float)
    :return: Output audio block (list)
``` 
Usage:
```python
# Noise -> Out
noise = module.wnoise(1, 0.5, 0.5)
patcher.to_master(noise, 0.5, 0.5)
```

#### clip()
>Non-linear clipping. Works like a compressor.
```
clip(block,ratio,gain)

    :param block: Input audio block (list)
    :param ratio: Compression ratio (float)
    :param gain: Output gain (float)
    :return: Output audio block (list)
```

Usage:
```python
# Noise -> Compression -> Out
noise = module.wnoise(1, 0.5, 0.5)
comp = module.clip(noise, 0.5, 1)
patcher.to_master(comp, 0.5, 0.5)
```

#### sinusoid_fm()
>Produces vibrato effect using frequency modulation with a sinusoid LFO.
```
sinusoid_fm(block,freq_lfo, depth)

    :param block: Input audio block (list)
    :param freq_lfo: LFO frequency (int)
    :param depth:  LFO depth (float)
    :return: Output audio block (list)
```

Usage:
```python
# Oscillator -> Sinusoid_FM -> Out
tone = module.osc_tone(1, 0.5, 440)
fm = module.sinusoid_fm(tone, 10, 0.5)
patcher.to_master(fm, 0.5, 0.5)
```

#### filterbank_22k()
>A bank of bandpass filters. *The filters are operational only at 22000Hz sampling rate.*
```
filterbank_22k(block, filter_index, gain)

    :param block: Input audio block (list)
    :param filter_index: Index of filter in filterbank (int) Values can range from : 1-6
    :param gain: Output gain (float)
    :return: Output audio block (list)
```

Usage:
```python
# Noise -> Filter -> Out
noise = module.wnoise(0.7, 0.9, 1)
filt = module.filterbank_22k(noise, 3, 1)
patcher.to_master(filt, 0.5, 0.5)
```

#### mix()
>Adds two tracks and returns a block of the mix. This function does not normalize the output, hence it's recommended to use the clip() function to avoid overflow. Gain staging needs to be done before calling `mix()`.

```
mix(track1, track2)

    :param track1: Audio block track1 (list)
    :param track2: Audio block track2 (list)
    :return: Output audio block (list)
```

Usage:
```python
# Oscilator -> Vibrato (+)
# Noise -> Filterbank (+) Mix -> Out
osc = module.osc_tone(1, 0.5, 440)
vib = module.vibrato(osc, 30, 0.3)

noise = module.wnoise(1, 1.5, 1)
bass = module.filterbank_22k(noise, 3, 0.8)

out = module.mix(module.clip(0.5,1,vib),module.clip(0.6,1,bass))
patcher.to_master(out, 0.5, 0.5)
```

