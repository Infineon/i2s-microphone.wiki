In this tutorial you learn how to do basic audio processing with our I2S microphones and Python.

## Requirements
The first step is to go through [this guide](Raspberry-Pi-Getting-Started) and make sure that I2S is running on your Raspberry Pi.

### Pip Packages

For communication between our microphone and Python we use the [python-sounddevice](https://python-sounddevice.readthedocs.io/) library. It can be installed using the following command:
```
python3 -m pip install --user sounddevice
```

To be able to write our audio segments to wav files we need to install [SciPy](https://www.scipy.org/):
```
python3 -m pip install --user scipy
```

### PortAudio
[PortAudio](http://www.portaudio.com/) needs to be installed as requirement of [python-sounddevice](https://python-sounddevice.readthedocs.io/).
For this the ALSA SDK is recommended. You can install it by typing
```
sudo apt-get install libasound-dev
```

Afterwards PortAudio can be installed as follows:

Download the source files:
```
wget http://files.portaudio.com/archives/pa_stable_v190700_20210406.tgz
```
or check manually for the newest version [here](http://files.portaudio.com/download.html).

Unpack the source files:
```
tar -xf pa_stable_v190700_20210406.tgz
```

And execute these steps for installation:
```
cd portaudio
./configure && make
sudo make install
```