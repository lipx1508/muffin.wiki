# Input

## Keyboard

### ``muffin::input::keyboard()``
Checks if there is input in the key specified, using ``MUFFIN_KEY_*`` macros or a scancode, example:
```cpp
bool pressed = muffin::input::keyboard(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```
**Arguments: ** unsigned int

### ``muffin::input::keyboardevent(unsigned int key)``
The same thing as ``muffin::input::keyboard``, but the checking is done with key events (suitable for menus, etc).
```cpp
bool pressed = muffin::input::keyboard(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```