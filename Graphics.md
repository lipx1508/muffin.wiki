# ``muffin::graphics::loadimage()``

## Description
Loads an image into memory.

## Example
```cpp
unsigned int sprite = muffin::graphics::loadimage("sprite.png"); // Loads an image and returns it's ID
```

## Arguments
* ``const char *``

## Returns
* ``unsigned int``

# ``muffin::graphics::loadfont()``

## Description
Loads a font into memory.

## Example
```cpp
unsigned int font = muffin::graphics::loadfont("font.ttf"); // Loads a font and returns it's ID
```

## Arguments
* ``const char *``
* ``unsigned int``

## Returns
* ``unsigned int``

# ``muffin::graphics::setcolor()``

## Description
Sets the current color using RGBA arguments, going from 0 to 255.

## Example
```cpp
muffin::graphics::setcolor(255, 0, 0, 255); // Current color now is now an opaque red
```

## Arguments
* ``unsigned char``
* ``unsigned char``
* ``unsigned char``
* ``unsigned char``

# ``muffin::graphics::setcolorhex()``

## Description
Sets the current color using HEX, going from 0x00000000 to 0xFFFFFFFF.

## Example
```cpp
muffin::graphics::setcolorhex(0xFF0000FF); // Current color now is now an opaque red
```

## Arguments
* ``unsigned long``

# ``muffin::graphics::setscale()``

## Description
Sets the renderer drawing scale.

## Example
```cpp
muffin::graphics::setscale(2); // All artifacts will be 2x larger now
```

## Arguments
* ``unsigned int``

# ``muffin::graphics::clear()``

## Description
Clears the renderer buffer, use it before drawing anything to avoid clearing things you weren't supposed to clear.

# ``muffin::graphics::drawdot()``

## Description
Draws a dot.

## Arguments
* ``int``
* ``int``

# ``muffin::graphics::drawrect()``

## Description
Draws a outlined rectangle.

## Arguments
* ``int``
* ``int``
* ``int``
* ``int``

# ``muffin::graphics::drawfillrect()``

## Description
Draws a filled rectangle.

## Arguments
* ``int``
* ``int``
* ``int``
* ``int``

# ``muffin::graphics::drawline()``

## Description
Draws a line.

## Arguments
* ``int``
* ``int``
* ``int``
* ``int``

# ``muffin::graphics::drawimage()``

## Description
Draws an image.

## Example
```cpp
muffin::graphics::drawimage(0, 0, 5, 16, 16, false, 0, 0, 16, 16); // Draws the image with ID 0, at x = 0, y = 5, with size 16x16, not flipped, and with 16x16 source size
```

## Arguments
* ``unsigned int``
* ``int``
* ``int``
* ``int``
* ``int``
* ``bool``
* ``int``
* ``int``
* ``int``
* ``int``

# ``muffin::graphics::drawtext()``

## Description
Draws an text using the desired font.

## Example
```cpp
muffin::graphics::drawtext(0, "Hello", 0, 0, 2, 0); // Draws the text "Hello", with an ID 0 font, at x = 0, y = 0, 2x it's size, and unwrapped
```

## Arguments
* ``unsigned int``
* ``const char *``
* ``int``
* ``int``
* ``double size``
* ``unsigned int``