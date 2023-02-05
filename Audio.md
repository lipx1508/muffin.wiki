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
muffin::audio::playmusic(0); // Plays the music with ID 0
```

## Arguments
* ``unsigned int``