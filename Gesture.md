These functions implement MiP's gesture mode.

* [enableGestureMode()](#enablegesturemode)
* [disableGestureMode()](#disablegesturemode)
* [isGestureModeEnabled()](#isgesturemodeenabled)
* [areGestureAndRadarModesDisabled()](#aregestureandradarmodesdisabled)
* [availableGestureEvents()](#availablegestureevents)
* [readGestureEvent()](#readgestureevent)

---
### enableGestureMode()
```void enableGestureMode()```
#### Description
Switches MiP's head mounted IR sensors into gesture detection mode. Once this mode is enabled, you can call [availableGestureEvents()](#availablegestureevents) and [readGestureEvent()](#readgestureevent) to read gesture events as MiP detects them.

#### Parameters
None

#### Returns
Nothing

#### Notes
* When enableGestureMode() is called, radar mode will be disabled. If you later enable radar mode, gesture mode will be disabled.

#### Example
```c++
  Serial1.println(F("Waiting for robot to be standing upright."));
  while (!mip.isUpright()) {
    // Waiting
  }
  mip.enableGestureMode();
```


---
### disableGestureMode()
```void disableGestureMode()```
#### Description
Switches MiP's head mounted IR sensors out of gesture detection mode.

#### Parameters
None

#### Returns
Nothing

#### Notes
* Calling disableGestureMode() actually disables all IR sensing so it will also shutdown radar mode as well.

#### Example
```c++
  Serial1.println(F("Calling mip.disableGestureMode()"));
  mip.disableGestureMode();
  Serial1.print(F("mip.isGestureModeEnabled() = "));
  if (mip.isGestureModeEnabled()) {
    Serial1.println(F("true - Failed"));
  } else {
    Serial1.println(F("false - Pass"));
  }
```


---
### isGestureModeEnabled()
```bool isGestureModeEnabled()```
#### Description
Returns whether MiP's head mounted IR sensors are in gesture detection mode.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in gesture detection mode with a previous call to [enableGestureMode()](#enablegesturemode).
* **false** if MiP is not in gesture detection mode.

#### Example
```c++
  Serial1.println(F("Calling mip.enableGestureMode()"));
  mip.enableGestureMode();
  Serial1.print(F("mip.isGestureModeEnabled() = "));
  if (mip.isGestureModeEnabled()) {
    Serial1.println(F("true - Pass"));
  } else {
    Serial1.println(F("false - Failed"));
  }
```


---
### availableGestureEvents()
```uint8_t availableGestureEvents()```
#### Description
Returns the number of gesture detection events that the library currently has sitting in its queue, ready to be read by calling [readGestureEvent()](#readgestureevent). MiP must have already been placed in gesture detection mode via a call to [enableGestureMode()](#enablegesturemode) for new gesture detection events to be added to this queue.

#### Parameters
None

#### Returns
* **0** if there are currently no gesture detection events ready for reading. Calling [readGestureEvent()](#readgestureevent) now would retun MIP_GESTURE_INVALID.
* **Non-zero** value indicates the number of readGestureEvent() calls that can be made and successfully return a valid gesture detection event.

#### Notes
* These gesture detection events will be suppressed while MiP is executing long running commands. Shorter commands like mipContinuousDrive() do allow MiP to make the gesture detections.
* These gesture detection events will only be sent when MiP is actively balancing. They will be suppressed if MiP is laying back on its kickstand for example.
* The maximum number of gesture detection events that can be queued up between calls to readGestureEvent() is 8. If this count is exceeded, the oldest events will be overwritten.

#### Example
```c++
  while (mip.availableGestureEvents() > 0) {
    MiPGesture gesture = mip.readGestureEvent();
    Serial1.print(F("Detected "));
    switch (gesture) {
      case MIP_GESTURE_LEFT:
        Serial1.println(F("Left gesture!"));
        break;
      case MIP_GESTURE_RIGHT:
        Serial1.println(F("Right gesture!"));
        break;
    }
```


---
### readGestureEvent()
```MiPGesture readGestureEvent()```
#### Description
Returns a gesture detection event from the library's queue. They will be returned in the order that MiP detected them. MiP must have already been placed in gesture detection mode via a call to [enableGestureMode()](#enablegesturemode) for new gesture detection events to be added to this queue.

#### Parameters
None

#### Returns
* **MIP_GESTURE_INVALID** if the gesture detection event queue is empty. [availableGestureEvents()](#availablegestureevents) would return 0 in this scenario.

| Other Valid Return Values       |
| ------------------------------- |
| MIP_GESTURE_LEFT                |
| MIP_GESTURE_RIGHT               |
| MIP_GESTURE_CENTER_SWEEP_LEFT   |
| MIP_GESTURE_CENTER_SWEEP_RIGHT  |
| MIP_GESTURE_CENTER_HOLD         |
| MIP_GESTURE_FORWARD             |
| MIP_GESTURE_BACKWARD            |


#### Notes
* These gesture detection events will be suppressed while MiP is executing long running commands. Shorter commands like mipContinuousDrive() do allow MiP to make the gesture detections.
* These gesture detection events will only be sent when MiP is actively balancing. They will be suppressed if MiP is laying back on its kickstand for example.
* The maximum number of gesture detection events that can be queued up between calls to readGestureEvent() is 8. If this count is exceeded, the oldest events will be overwritten.

#### Example
```c++
  while (mip.availableGestureEvents() > 0) {
    MiPGesture gesture = mip.readGestureEvent();
    Serial1.print(F("Detected "));
    switch (gesture) {
      case MIP_GESTURE_LEFT:
        Serial1.println(F("Left gesture!"));
        break;
      case MIP_GESTURE_RIGHT:
        Serial1.println(F("Right gesture!"));
        break;
    }
```