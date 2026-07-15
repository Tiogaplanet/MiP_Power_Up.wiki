These functions allow access to MiP's built-in game modes.

* [enableAppMode()](#enableappmode)
* [enableCageMode()](#enablecagemode)
* [enableDanceMode()](#enabledancemode)
* [enableStackMode()](#enablestackmode)
* [enableTrickMode()](#enabletrickmode)
* [enableRoamMode()](#enableroammode)
* [isAppModeEnabled()](#isappmodeenabled)
* [isCageModeEnabled()](#iscagemodeenabled)
* [isDanceModeEnabled()](#isdancemodeenabled)
* [isStackModeEnabled()](#isstackmodeenabled)
* [isTrickModeEnabled()](#istrickmodeenabled)
* [isRoamModeEnabled()](#isroammodeenabled)

---
### enableAppMode()
```void enableAppMode()```
#### Description
Place MiP in app mode. The chest LED will turn green.  App mode allows MiP to interface with applications running on either the UART port or via Bluetooth.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableAppMode();
  if (mip.isAppModeEnabled()) {
    Serial1.println(F("App mode enabled."));
  }
```


---
### enableCageMode()
```void enableCageMode()```
#### Description
Place MiP in cage mode.  The chest LED will turn white and the MiP will try to escape from you.  Place your hand in front of MiP's eyes to block its path.  MiP moves faster as the game progesses and makes victory sounds if it escapes from you.  To restart the game, clap twice.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableCageMode();
  if (mip.isCageModeEnabled()) {
    Serial1.println(F("Cage mode enabled."));
  }
```


---
### enableDanceMode()
```void enableDanceMode()```
#### Description
Place MiP in dance mode.  The chest LED will turn turquoise and MiP will dance around and play music.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableDanceMode();
  if (mip.isDanceModeEnabled()) {
    Serial1.println(F("Dance mode enabled."));
  }
```


---
### enableStackMode()
```void enableStackMode()```
#### Description
Place MiP in stack mode.  The chest LED will turn pink and MiP will play the stack game with you.  You will have only a few seconds to stack a heavy object or many light objects on top of the tray. If it can balance correctly, MiP will add additional time for you to stack. If you fail to reset the timer and the clock runs out, MiP spins around, tossing all the stacked items off the tray.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableStackMode();
  if (mip.isStackModeEnabled()) {
    Serial1.println(F("Stack mode enabled."));
  }
```


---
### enableTrickMode()
```void enableTrickMode()```
#### Description
Place MiP in trick mode.  The chest LED will flash red.  While the chest LED is flashing MiP will record your hand gestures.  MiP will signal each successful gesture by saying "OK" and lighting up its eyes.  You can record up to 50 gestures.  When complete, clap twice and MiP will replay the movements given by your gestures.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableTrickMode();
  if (mip.isTrickModeEnabled()) {
    Serial1.println(F("Trick mode enabled."));
  }
```


---
### enableRoamMode()
```void enableRoamMode()```
#### Description
Place MiP in roam mode.  The chest LED will turn yellow and roam freely, avoiding obstacles detected by the IR sensors.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.enableRoamMode();
  if (mip.isRoamModeEnabled()) {
    Serial1.println(F("Roam mode enabled."));
  }
```


---
### isAppModeEnabled()
```bool isAppModeEnabled()```
#### Description
Returns whether MiP is in app mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in app mode with a previous call to [enableAppMode()](#enableappmode).
* **false** if MiP is not in app mode.

#### Example
```c++
  mip.enableAppMode();
  if (mip.isAppModeEnabled()) {
    Serial1.println(F("App mode enabled."));
  }
```


---
### isCageModeEnabled()
```bool isCageModeEnabled()```
#### Description
Returns whether MiP is in cage mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in cage mode with a previous call to [enableCageMode()](#enablecagemode).
* **false** if MiP is not in cage mode.

#### Example
```c++
  mip.enableCageMode();
  if (mip.isCageModeEnabled()) {
    Serial1.println(F("Cage mode enabled."));
  }
```


---
### isDanceModeEnabled()
```bool isDanceModeEnabled()```
#### Description
Returns whether the MiP is in dance mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in dance mode with a previous call to [enableDanceMode()](#enabledancemode).
* **false** if MiP is not in dance mode.

#### Example
```c++
  mip.enableDanceMode();
  if (mip.isDanceModeEnabled()) {
    Serial1.println(F("Dance mode enabled."));
  }
```

---
### isStackModeEnabled()
```bool isStackModeEnabled()```
#### Description
Returns whether MiP is in stack mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in stack mode with a previous call to [enableStackMode()](#enablestackmode).
* **false** if MiP is not in stack mode.

#### Example
```c++
  mip.enableStackMode();
  if (mip.isStackModeEnabled()) {
    Serial1.println(F("Stack mode enabled."));
  }
```


---
### isTrickModeEnabled()
```bool isTrickModeEnabled()```
#### Description
Returns whether MiP is in trick mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in trick mode with a previous call to [enableTrickMode()](#enabletrickmode).
* **false** if MiP is not in trick mode.

#### Example
```c++
  mip.enableTrickMode();
  if (mip.isTrickModeEnabled()) {
    Serial1.println(F("Trick mode enabled."));
  }
```


---
### isRoamModeEnabled()
```bool isRoamModeEnabled()```
#### Description
Returns whether MiP is in roam mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in roam mode with a previous call to [enableRoamMode()](#enableroammode).
* **false** if MiP is not in roam mode.

#### Example
```c++
  mip.enableRoamMode();
  if (mip.isRoamModeEnabled()) {
    Serial1.println(F("Roam mode enabled."));
  }
```
