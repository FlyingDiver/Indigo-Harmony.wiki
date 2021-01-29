Scripting the Harmony Hub plugin is a little complicated, because the arguments to the action methods all depend on the actual devices you have the hub configured to control.  I'll give an example based on a user's configuration that was sent to me.

There's a menu command to print the "Formatted Hub Config" to the log. You need that to get the actual names of the commands to send.  Execute that menu command, then look in the log output for the device you want to control.  Here's an example:

```
 Device: Fireplace, id: 73501101, type: ClimateControl, Manufacturer: Classic Flame, Model: 26II042FGL
     Control Group Home:
         Function PowerToggle: label = 'Power Toggle', action: {"command":"PowerToggle","type":"IRCommand","deviceId":"73501101"}
     Control Group Miscellaneous:
         Function Flame: label = 'Flame', action: {"command":"Flame","type":"IRCommand","deviceId":"73501101"}
         Function FlameIntensity: label = 'FlameIntensity', action: {"command":"FlameIntensity","type":"IRCommand","deviceId":"73501101"}
         Function FlameSpeed: label = 'FlameSpeed', action: {"command":"FlameSpeed","type":"IRCommand","deviceId":"73501101"}
         Function Heater: label = 'Heater', action: {"command":"Heater","type":"IRCommand","deviceId":"73501101"}
         Function Light: label = 'Light', action: {"command":"Light","type":"IRCommand","deviceId":"73501101"}
         Function TempDown: label = 'TempDown', action: {"command":"TempDown","type":"IRCommand","deviceId":"73501101"}
         Function TempUp: label = 'TempUp', action: {"command":"TempUp","type":"IRCommand","deviceId":"73501101"}
         Function Timer: label = 'Timer', action: {"command":"Timer","type":"IRCommand","deviceId":"73501101"}`
```
