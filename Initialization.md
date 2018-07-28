Use these functions to initialize the MiP.

* [MiP()](#mip)
* [begin()](#begin)
* [end()](#end)
* [sleep()](#sleep)
* [isInitialized()](#isinitialized)

---
### MiP()
```MiP()```
#### Description
This MiP constructor is used to create an instance of a MiP object, whose name you need to provide as in the example below. Only one MiP object should be created in your sketch.

You still need to call [begin()](#begin) to initialize communication with the MiP before calling any other MiP functions.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
// Include the MiP library so that you can use its functions.
#include <mip.h>

// Setup new MiP object.
MiP     mip;
```


---
### begin()
```bool MiP::begin()```
#### Description
Initializes the MiP robot to be controlled by the Arduino instead of Bluetooth Low Energy. The LED on the chest of the MiP robot will switch from blue to green once this switch has been made. The MiP robot requires a power reset to switch out of serial mode and accept Bluetooth Low Energy connections again.

Calling another MiP function before begin() has successfully been called will typically generate an error message and your program will be halted so that you can diagnose and correct the problem.

[isInitialized()](#isinitialized) can be called to determine if begin() has been successfully called or not.

#### Parameters
None

#### Returns
* **true** if the MiP robot was successfully initialized.
* **false** if begin() failed to properly initialize the MiP robot.

#### Example
```c++
// Include the MiP library so that you can use its functions.
#include <mip.h>

// Setup new MiP object.
MiP     mip;

void setup() {
  // Call begin() to initialize the MiP robot.
  // Returns false if it fails to initialize the MiP robot.
  bool connectResult = mip.begin();
  if (!connectResult) {
    Serial.println(F("Failed connecting to MiP!"));
    return;
  }

  // ...
}

void loop() {
  // ...
}
```


---
### end()
```void end()```
#### Description
Disconnects from the MiP, disables serial communication, and allows the Serial Rx/Tx pins and serialSelectPin to be used for general input/output.

[isInitialized()](#isinitialized) will return false after end() has been called.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.end();
```


---
### sleep()
```void sleep()```
#### Description
Puts the MiP to sleep. The MiP robot will need to be shut off and back on to wake it from this sleep. Calling [begin()](#begin) will not wake it.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
#include <mip.h>

MiP     mip;

void setup() {
  bool connectResult = mip.begin();
  if (!connectResult) {
    Serial.println(F("Failed connecting to MiP!"));
    return;
  }

  Serial.println(F("Sleep.ino - Shows begin()/end()/sleep() functionality."));
  Serial.println(F("Chest LED should be green to indicate UART connection."));

  delay(5000);
  Serial.println(F("Disconnecting from MiP. Chest LED should revert to blue."));
  mip.end();

  delay(5000);
  Serial.println(F("Attempting to reconnect to MiP. Chest LED should turn green again."));
  connectResult = mip.begin();
  if (!connectResult) {
    Serial.println(F("Failed reconnecting to MiP!"));
    return;
  }

  delay(5000);
  Serial.println(F("Putting MiP to sleep. Will require power cycle before it will accept UART connections again."));
  mip.sleep();
}

void loop() {
}
```


---
### isInitialized()
```bool isInitialized()```
#### Description
Returns whether [begin()](#begin) has been called successfully yet or not.

#### Parameters
None

#### Returns
* **true** if the MiP robot was successfully initialized.<br>
* **false** if begin() failed to properly initialize the MiP robot or [end()](#end) has been called since the successful begin().

#### Example
```c++
  if (!mip.isInitialized()) {
    // Handle the fact that the MiP robot hasn't been initialized yet.
  }
```
