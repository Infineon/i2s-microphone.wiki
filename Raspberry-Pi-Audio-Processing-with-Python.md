In this tutorial you learn how to do basic audio processing with our I2S microphones and Python.

## Requirements
The first step is to go through [this guide](Raspberry-Pi-Getting-Started) and make sure that I2S is running on your Raspberry Pi.

For communication between our microphone and Python we use the [python-sounddevice](https://python-sounddevice.readthedocs.io/) library. It can be installed using the following command:
```
python3 -m pip install --user sounddevice
```

To be able to write our audio segments to wav files we need to install [SciPy](https://www.scipy.org/):
```
python3 -m pip install --user scipy
```