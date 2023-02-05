# ``muffin::init()``

## Description
Inits muffin with the desired backend (NOT WORKING FOR NOW).

## Example
```cpp
muffin::init(MUFFIN_BACKEND_SDL2); // Inits using SDL2
```

## Arguments
* ``unsigned int``

# ``muffin::config()``

## Description
Configures window.

## Example
```cpp
muffin::config("muffin example", 800, 800, false); // Sets the window title to "muffin example", with the size of 800x800 and without fullscreen
```

## Arguments
* ``const char``
* ``unsigned int``
* ``unsigned int``
* ``bool``

# ``muffin::poll()``

## Description
Polls events and checks if the window should be kept open.

## Example
```cpp
while (muffin::poll()) {
    muffin::update();
}
```

# ``muffin::update()``

## Description
Updates window backends, suitable for using inside a loop.

## Example
```cpp
while (muffin::poll()) {
    muffin::update();
}
```