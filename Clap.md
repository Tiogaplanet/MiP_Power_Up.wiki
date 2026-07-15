Interact with and control MiP using claps.

* [enableClapEvents()](#enableclapevents)
* [disableClapEvents()](#disableclapevents)
* [areClapEventsEnabled()](#areclapeventsenabled)
* [writeClapDelay()](#writeclapdelay)
* [readClapDelay()](#readclapdelay)
* [availableClapEvents()](#availableclapevents)
* [readClapEvent()](#readclapevent)

---
### enableClapEvents()
```void enableClapEvents()```
#### Description
Enable MiP to detect user claps. Once this is enabled, your code can call [availableClapEvents()](#availableclapevents) and [readClapEvent()](#readclapevent) to determine when clap events have been detected by MiP.

#### Parameters
None

#### Returns
Nothing

#### Notes
* MiP defaults to having the clap detection feature disabled after the MPU: D1 mini attaches.

#### Example
```c++
  Serial1.println(F(" Calling enableClapEvents()"));
  mip.enableClapEvents();
  isEnabled = mip.areClapEventsEnabled();
  Serial1.print(F(" areClapEventsEnabled() returns "));
  if (isEnabled) {
    Serial1.println(F("true - pass"));
  } else {
    Serial1.println(F("false - fail"));
  }
```


---
### disableClapEvents()
```void disableClapEvents()```
#### Description
Disables MiP's ability to detect user claps.

#### Parameters
None

#### Returns
Nothing

#### Notes
* MiP defaults to having the clap detection feature disabled after the ESP8266 attaches.

#### Example
```c++
  Serial.println(F("Calling disableClapEvents()"));
  mip.disableClapEvents();
  bool isEnabled = mip.areClapEventsEnabled();
  Serial.print(F("areClapEventsEnabled() returns "));
  if (isEnabled) {
    Serial.println(F("true - fail"));
  } else {
    Serial.println(F("false - pass"));
  }
```


---
### areClapEventsEnabled()
```bool areClapEventsEnabled()```
#### Description
Returns whether MiP's clap detection feature is currently enabled.

#### Parameters
None

#### Returns
* **true** if MiP was successfully placed in clap detection mode with a previous call to [enableClapEvents()](#enableclapevents).
* **false** if it is not in clap detection mode.

#### Example
```c++
  Serial.println(F("Calling enableClapEvents()"));
  mip.enableClapEvents();
  isEnabled = mip.areClapEventsEnabled();
  Serial.print(F("areClapEventsEnabled() returns "));
  if (isEnabled) {
    Serial.println(F("true - pass"));
  } else {
    Serial.println(F("false - fail"));
  }
```


---
### writeClapDelay()
```void writeClapDelay(uint16_t delay)```
#### Description
Sets the expected delay between user claps.

#### Parameters
* **delay** is the new delay to be used for clap detection.

#### Returns
Nothing

#### Notes
* *I don't know what the units are for this setting.  Maybe milliseconds?*
* MiP defaults to having the clap delay set to 500 after the application first connects.

#### Example
```c++
  Serial.println(F("Calling writeClapDelay(501)"));
  mip.writeClapDelay(501);
  uint16_t delay = mip.readClapDelay();
  Serial.print(F("readClapDelay() returns "));
  Serial.println(delay);
```


---
### readClapDelay()
```uint16_t readClapDelay()```
#### Description
Read MiP’s current clap delay.

#### Parameters
None

#### Returns
The current setting of the delay expected between claps.  It defaults to 500.

#### Example
```c++
  Serial.println(F("Calling writeClapDelay(501)"));
  mip.writeClapDelay(501);
  uint16_t delay = mip.readClapDelay();
  Serial.print(F("readClapDelay() returns "));
  Serial.println(delay);
```


---
### availableClapEvents()
```uint8_t  availableClapEvents()```
#### Description
Returns the number of clap detection events that the library currently has sitting in its queue, ready to be read by calling [readClapEvent()](#readclapevent). MiP must have already been placed in clap detection mode via a call to [enableClapEvents()](#enableclapevents) for new clap detection events to be added to this queue.

#### Parameters
None

#### Returns
* **0** if there are currently no clap detection events ready for reading. Calling [readClapEvent()](#readclapevent) now would retun 0.
* **Non-zero** value indicates the number of readClapEvent() calls that can be made and successfully return a valid clap detection event.

#### Notes
* The maximum number of clap detection events that can be queued up between calls to readClapEvent() is 8. If this count is exceeded, the oldest events will be overwritten.

#### Example
```c++
void loop() {
  while (mip.availableClapEvents() > 0) {
    uint8_t clapCount = mip.readClapEvent();
    Serial.print(F("Detected "));
      Serial.print(clapCount);
      Serial.println(F(" claps"));
  }
}
```


---
### readClapEvent()
```uint8_t  readClapEvent()```
#### Description
Returns a clap detection event from the library's queue. They will be returned in the order that MiP detected them. MiP must have already been placed in clap detection mode via a call to [enableClapEvents()](#enableclapevents) for new clap detection events to be added to this queue.

#### Parameters
None

#### Returns
* **0** if the clap detection event queue is empty. [availableClapEvents()](availableclapevents) would return 0 in this scenario.
* The number of claps detected in this event (ie. 2 for a double clap).


#### Notes
* The maximum number of clap detection events that can be queued up between calls to readClapEvent() is 8. If this count is exceeded, the oldest events will be overwritten.

#### Example
```c++
void loop() {
  while (mip.availableClapEvents() > 0) {
    uint8_t clapCount = mip.readClapEvent();
    Serial1.print(F(" Detected "));
      Serial1.print(clapCount);
      Serial1.println(F(" claps"));
  }
}
```
