Since version 1.2.2, the tweaked lectern controller (obtained by placing a tweaked controller on a lectern) can be used as a CC:Tweaked peripheral.  
You can connect it directly to a computer, or to a network like any other peripheral.  
The peripheral's name is "**tweaked_controller**".
  
# Functions
  
| Function                      | Description                                                |
|-------------------------------|------------------------------------------------------------|
| [hasUser()](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#hasuser)                     | Returns whether or not a player is using the controller.   |
| [getUserUUID()](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#getuseruuid)                 | Returns the UUID of the player using the controller.       |
| [getButton(index)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#getbuttonindex)              | Returns the value of the button at the given index.        |
| [getAxis(index)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#getaxisindex)                | Returns the value of the axis at the given index.          |
| [setFullPrecision(precision)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#setfullprecisionprecision)   | Change the axis precision mode.                            |
| [isFullPrecision()](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#isfullprecision)             | Returns whether or not the controller uses full precision. |

----

### hasUser()
  
&nbsp;&nbsp;&nbsp;
Returns whether or not a player is using the controller.
  
&nbsp;&nbsp;&nbsp;
**Returns**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_boolean_ - Whether or not a player is using the controller.

----

### getUserUUID()
  
&nbsp;&nbsp;&nbsp;
Returns the UUID of the player using the controller.
  
&nbsp;&nbsp;&nbsp;
**Returns**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_[string](https://www.lua.org/manual/5.1/manual.html#5.4) | nil_ - The UUID of the player using the controller, or _nil_ if not in use.

----

### getButton(index)
  
&nbsp;&nbsp;&nbsp;
Returns the value of the button at the given index.
See [Gamepad buttons](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#gamepad-buttons) for a list of all buttons
  
&nbsp;&nbsp;&nbsp;
**Parameters**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_index : number_ - The index of the button to read value from.
  
&nbsp;&nbsp;&nbsp;
**Returns**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_boolean_ - The state of the button.
  
&nbsp;&nbsp;&nbsp;
**Throws**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
If _index_ is outside of the range [1-15]

----

### getAxis(index)
  
&nbsp;&nbsp;&nbsp;
Returns the value of the axis at the given index.
See [Gamepad axis](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#gamepad-axis) for a list of all axis
  
&nbsp;&nbsp;&nbsp;
**Parameters**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_index : number_ - The index of the axis to read value from.
  
&nbsp;&nbsp;&nbsp;
**Returns**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_number_ - The value of the axis.
  
&nbsp;&nbsp;&nbsp;
**Throws**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
If _index_ is outside of the range [1-6]

----

### setFullPrecision(precision)
  
&nbsp;&nbsp;&nbsp;
Change the axis precision mode. By default, the precision will be the same used for redstone output which limits the joystick positions to 15 in each axis.  
&nbsp;&nbsp;&nbsp;
With the full precision mode the output is what the controller receives, allowing to fully use the joysticks and triggers.  
  
&nbsp;&nbsp;&nbsp;
It is worth noting that the full precision mode use more bandwidth.  
&nbsp;&nbsp;&nbsp;
It requires sending 6*4 bytes of data each time the controller is updated, in contrast to the 4 bytes send in default mode.
  
&nbsp;&nbsp;&nbsp;
**Parameters**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_precision : boolean_ - Whether or not to use full precision mode.

----

### isFullPrecision()
  
&nbsp;&nbsp;&nbsp;
Returns whether or not the controller is using full precision mode. See [setFullPrecision(precision)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#setfullprecisionprecision) for more info.
  
&nbsp;&nbsp;&nbsp;
**Returns**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_boolean_ - Whether or not the controller is using full precision mode.

# Events

| Event                         | Description                                                      |
|-------------------------------|------------------------------------------------------------------|
| [controller_start_using](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#controller_start_using)        | Fired when a player starts using the Tweaked Lectern Controller. |
| [controller_stop_using](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#controller_stop_using)         | Fired when a player stops using the Tweaked Lectern Controller.  |

----

### controller_start_using
  
&nbsp;&nbsp;&nbsp;
Fired when a player starts using the Tweaked Lectern Controller.
  
&nbsp;&nbsp;&nbsp;
**Parameters**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_uuid : [string](https://www.lua.org/manual/5.1/manual.html#5.4)_ - The UUID of the player who started using the controller.

----

### controller_stop_using
  
&nbsp;&nbsp;&nbsp;
Fired when a player stops using the Tweaked Lectern Controller.
  
&nbsp;&nbsp;&nbsp;
**Parameters**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_uuid : [string](https://www.lua.org/manual/5.1/manual.html#5.4)_ - The UUID of the player who stopped using the controller.

# Gamepad buttons

Below are the mappings between the controller's buttons and the peripheral's [getButton(index)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#getbuttonindex) IDs.

<img src="https://github.com/user-attachments/assets/1c88296c-c3ab-49c4-b5e7-57d6c0bb71cd" height="400" />

| Button ID | Button Name        |
|-----------|--------------------|
| 1         | Face Button Down   |
| 2         | Face Button Right  |
| 3         | Face Button Left   |
| 4         | Face Button Up     |
| 5         | Left Bumper        |
| 6         | Right Bumper       |
| 7         | Back               |
| 8         | Start              |
| 9         | Guide              |
| 10        | Left Stick         |
| 11        | Right Stick        |
| 12        | D-Pad Up           |
| 13        | D-Pad Right        |
| 14        | D-Pad Down         |
| 15        | D-Pad Left         |

# Gamepad axis

Below are the mappings between the controller's axisand the peripheral's [getAxis(index)](https://github.com/getItemFromBlock/Create-Tweaked-Controllers/wiki/ComputerCraft-integration#getaxisindex) IDs.

<img src="https://github.com/user-attachments/assets/de0702b2-d6cc-4ff9-a817-04d8ee8ffd01" height="400" />

| Axis ID | Axis Name        |
|---------|------------------|
| 1       | Left Joystick X  |
| 2       | Left Joystick Y  |
| 3       | Right Joystick X |
| 4       | Right Joystick Y |
| 5       | Left Trigger     |
| 6       | Right Trigger    |

