Welcome to the steam-config wiki!


# Trine 2

in ``.frozenbytes/trine2/UserBinds`` in all wizards, thiefs and warriors .txt config files, invert the axis 4,5,6 of the controller by adding the respective three lines as follows [[see also here](http://forums.steampowered.com/forums/showthread.php?t=2287549)]:

```
Inside the folder User Binds change the wizard and GUI binds (1st and 4th)

[Controller]

IDNumber = 1
IDString = MotioninJoy Virtual Game Controller [3088888-0000-0000-0000-504944564944ID5]
ControllerType = 3
ControllerSubType = 6
EmulatedElement = Pointer, Axis ZDirectionalAxis 2, Axis XDirectionalAxis 3
EmulatedElement = Axis, POVHat JoystickPOVHat 0
EmulatedElement = Pointer, Axis ZDirectionalAxis 5, Axis XDirectionalAxis 3
... here add the inverted axis commands:

InvertAxis = JoystickAxis4
InvertAxis = JoystickAxis5
InvertAxis = JoystickAxis6

[Bindings]
...
```