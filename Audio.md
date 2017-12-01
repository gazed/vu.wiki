1. [Audio](#audio)
1. [Audio Devices](#audioDevices)

## Audio <a name="audio" />

Audio is added to 3D applications either as background music or
as UI feedback. If it makes sense for something in a 3D app to have
caused a noise, then a noise should happen.

3D audio is the ability to play sound at a virtual location.
The one listener also has a virtual location and will hear more or less
of depending on the distance of the listener to the played sound.

Audio is recorded and stored in a digital format. The vu engine recognizes
the [WAV](https://en.wikipedia.org/wiki/WAV) format.
The engine is responsible for loading audio files and presenting them
to an audio device hardware.

Sounds are added directly to the engine
using [AddSound](https://godoc.org/github.com/gazed/vu#Eng).
The 3D application is reponsible for loading the sound asset and
telling the engine where to play the sound on an entity that has a
position and orientation in virtual space.
See [PlaySound](https://godoc.org/github.com/gazed/vu#Ent.PlaySound).

The 3D application must also place the sound listener at a specific location
by assigning the listener to a specific PoV.
See [PlaySound](https://godoc.org/github.com/gazed/vu#Ent.PlaySound).
See [SetListener](https://godoc.org/github.com/gazed/vu#Ent.SetListener).

## Audio Devices <a name="audioDevices" />

Sounds are played on device specific audio hardware. Specificaly sounds are
played to a device layer API which then does the hard work of playing the sound
by interfacing with the audio hardware.

The vu engine supports supports the [OpenAL](https://www.openal.org) audio API.
