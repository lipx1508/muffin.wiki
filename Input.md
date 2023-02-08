# ``muffin::input::loadjoystick()``

## Description
Checks if the controller at the specified port is connected, and then loads it's data internally.

## Example
```cpp
bool connected = muffin::input::loadjoystick(0); // Will become true if the first controller is connected
```

## Arguments
* ``unsigned int``

## Returns
* ``bool``

# ``muffin::input::joystick()``

## Description
Checks if there is input in the joystick button specified, using button ID numbers. Please note that 0 is defined as a unknown button.

## Example
```cpp
bool pressed = muffin::input::joystick(0, 1); // Will become true if the button 0 is pressed on the first controller
```

## Arguments
* ``unsigned int``
* ``unsigned int``

## Returns
* ``bool``

# ``muffin::input::joystickevent()``

## Description
The same thing as ``muffin::input::joystick``, but the checking is done with events (suitable for menus, etc).

## Example
```cpp
bool pressed = muffin::input::joystickevent(1); // Will become true if the button 0 is pressed on the controller
```

## Arguments
* ``unsigned int``

## Returns
* ``bool``

# ``muffin::input::keyboard()``

## Description
Checks if there is input in the key specified, using ``MUFFIN_KEY_*`` macros or a scancode number.

## Example
```cpp
bool pressed = muffin::input::keyboard(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```

## Arguments
* ``unsigned int``

## Returns
* ``bool``

# ``muffin::input::keyboardevent()``

## Description
The same thing as ``muffin::input::keyboard``, but the checking is done with events (suitable for menus, etc).

## Example
```cpp
bool pressed = muffin::input::keyboardevent(MUFFIN_KEY_SPACE); // Will become true if space is pressed
```

## Arguments
* ``unsigned int``

## Returns
* ``bool``