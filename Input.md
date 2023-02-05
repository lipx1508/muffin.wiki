# Input

## ``muffin::input::keyboard()``

### Description
Checks if there is input in the key specified, using ``MUFFIN_KEY_*`` macros or a scancode

### Example
```cpp
bool pressed = muffin::input::keyboard(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```

### Arguments 
* unsigned int

### Returns
* bool

## ``muffin::input::keyboardevent(unsigned int key)``

### Description
The same thing as ``muffin::input::keyboard``, but the checking is done with key events (suitable for menus, etc).

### Example
```cpp
bool pressed = muffin::input::keyboardevent(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```

### Arguments 
* unsigned int

### Returns
* bool