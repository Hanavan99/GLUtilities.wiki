# Audio System
The audio system is located in the `com.glutilities.audio` package, and makes the loading and playback of sounds using OpenAL much easier.

## Primary Classes
A description of the important classes is listed here for those who want to read it.

The `AudioBuffer` class is just a class that stores raw audio data for a sound. The constructor takes in a OpenAL audio format (specified in the `AL10` class) which describes the internal data format of the sound inside the buffer. If you want to play a sound that is located somewhere in 3D space, the sound __MUST__ be one of the mono sound formats.

The `AudioSource` class represents a movable source for audio. Both mono and stereo sounds can be played using this class, but stereo sounds cannot have a position in the world.

The `AudioSystem` class controls the main functionality of OpenAL. This class is used to select audio devices and create contexts for these devices. You __MUST__ create an OpenAL context in order to use any sound-related code.

The `AudioUtils` class has only a few uses, mainly to convert stereo sounds into mono sounds.

The `Listener` class is also static, and represents the position of the listener in 3D space.

## Playing Sounds
To play a simple sound, you have to first initialize an instance of OpenAL by calling the `create()` method inside of the `AudioSystem` class. This creates a device context based on the selected audio device. If `create()` is called without setting a preferred audio device, OpenAL will look to the operating system to determine the best audio device to play sound to. The example code below shows how to create a context with the specified device.
```
String[] devices = AudioSystem.getDevices(); // gets the supported devices that OpenAL can use
AudioSystem.selectDevice(devices[2]); // selects device 2 out of the device list
AudioSystem.create(); // creates a static audio context for the entire program using the selected device

// ... other code ...

AudioSystem.destroy(); // destroys this audio context
```

Once OpenAL has been initialized, we need to load a sound to play. To do so, we can either use Java's terrible audio library to load it, or we can use a library provided by LWJGL. The STBVorbis class can be used to load OGG Vorbis audio files manually, or you can use `AudioUtils.load()` to load them.

```
AudioBuffer sound = AudioUtils.load("sound.ogg", AL10.AL_FORMAT_STEREO16, 44100);
// loads a sound from a file with 16 bit floating point stereo channels and a sample rate of 44,100Hz.
```

Next, we need a way to play the sound. For this the `AudioSource` class is used. This class allows you to specify the position, velocity, pitch, and gain of an "object" in 3D space to play the sound from.