# ``muffin::audio::loadaudio()``

## Description
Loads an audio wave into memory.

## Example
```cpp
unsigned int audio = muffin::graphics::loadaudio("boing.ogg"); // Loads an audio wave and returns it's ID
```

## Arguments
* ``const char *``

## Returns
* ``unsigned int``

# ``muffin::audio::loadmusic()``

## Description
Loads a music into memory.

## Example
```cpp
unsigned int music = muffin::graphics::loadmusic("maxwellcat_theme.wav"); // Loads a music and returns it's ID
```

## Arguments
* ``const char *``

## Returns
* ``unsigned int``

# ``muffin::audio::playaudio()``

## Description
Plays an audio wave. Please note that this only needs to be called one single time!

## Example
```cpp
muffin::audio::playaudio(0); // Plays the audio wave with ID 0
```

## Arguments
* ``unsigned int``

# ``muffin::audio::playmusic()``

## Description
Plays a music. Please note that this only needs to be called one single time!

## Example
```cpp
muffin::audio::playmusic(0, false); // Plays the music with ID 0, without loop
```

## Arguments
* ``unsigned int``
* ``bool``

# ``muffin::audio::pauseaudio()``

## Description
Pauses the current audios.

# ``muffin::audio::pausemusic()``

## Description
Pauses the current music.

# ``muffin::audio::resumeaudio()``

## Description
Resumes the current audio.

# ``muffin::audio::resumemusic()``

## Description
Resumes the current music.

# ``muffin::audio::volumeaudio()``

## Description
Sets the audios volume.

## Example
```cpp
muffin::audio::volumeaudio(50); // Sets volume to 50 (max. 128)
```

## Arguments
* ``unsigned char``

# ``muffin::audio::volumemusic()``

## Description
Sets the musics volume.

## Example
```cpp
muffin::audio::volumemusic(50); // Sets volume to 50 (max. 128)
```

## Arguments
* ``unsigned char``