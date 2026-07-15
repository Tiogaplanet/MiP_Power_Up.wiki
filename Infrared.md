MiP's infrared sensors can not only detect obstructions and gestures, they can be used for interacting with other MiPs.

* [enableMiPDetectionMode()](#enablemipdetectionmode)
* [disableMiPDetectionMode()](#disablemipdetectionmode)
* [isMiPDetectionModeEnabled()](#ismipdetectionmodeenabled)
* [readDetectedMiP()](#readdetectedmip)
* [availableDetectedMiPEvents()](#availabledetectedmipevents)
* [sendIRDongleCode()](#sendirdonglecode)
* [readIRDongleCode()](#readirdonglecode)
* [availableIRCodeEvents()](#availableircodeevents)

---
### enableMiPDetectionMode()
```void enableMiPDetectionMode(uint8_t id, uint8_t txPower);```
#### Description
Allows MiP to be discovered by another MiP using IR.  MiP broadcasts a user-defined identification number for another MiP to read.

#### Parameters
* **id** is the user-defined identification number to send to another MiP.  A user-defined value cannot be zero.
* **txPower** is the IR transmission power.  Valid values are 1 to 120 for about 1-300cm.

#### Returns
Nothing

#### Example
```c++
  mip.enableMiPDetectionMode(MIP_ID_NO, MIP_IR_TX_POWER);

  if (mip.isMiPDetectionModeEnabled()) {
    Serial1.println(F("Now I can be discovered."));
  }
```



---
### disableMiPDetectionMode()
```void disableMiPDetectionMode();```
#### Description
Prevents MiP from being discovered by another MiP using IR.

#### Parameters
None

#### Returns
Nothing

#### Example
```c++
  mip.disableMiPDetectionMode();
  
  if (!mip.isMiPDetectionModeEnabled()) {
    Serial1.println(F("I am not discoverable."));
  }
```



---
### isMiPDetectionModeEnabled()
```bool isMiPDetectionModeEnabled()```
#### Description
Checks whether MiP is broadcasting an identification number using IR.

#### Parameters
None

#### Returns
* **true** if MiP is broadcasting its identification number.

#### Example
```c++
  if (mip.isMiPDetectionModeEnabled()) {
    Serial1.println(F("Now I can be discovered."));
  }
```



---
### readDetectedMiP()
```uint8_t readDetectedMiP()```
#### Description
Reads the identification number of a detected MiP.

#### Parameters
None
#### Returns
* The identification number of the detected MiP.

#### Notes
Zero is a valid identifier. Call [availableIRCodeEvents()](#availableircodeevents) before calling readDetectedMiP() to prevent interpreting an empty answer with a MiP with an identification number of zero.

#### Example
```c++
void loop() {
  if (mip.availableDetectedMiPEvents()) {
    Serial1.print(F("I detected MiP with ID number ")); Serial1.println(mip.readDetectedMiP(), HEX);
  }
}
```



---
### availableDetectedMiPEvents()
```uint8_t availableDetectedMiPEvents()```
#### Description
Provides the number of other MiPs that MiP has detected.

#### Parameters
None

#### Returns
* The number of MiPs that MiP has detected.

#### Example
```c++
void loop() {
  if (mip.availableDetectedMiPEvents()) {
    Serial1.print(F("I detected MiP with ID number ")); Serial1.println(mip.readDetectedMiP(), HEX);
  }
}
```



---
### sendIRDongleCode()
```void sendIRDongleCode(uint16_t sendCode, uint8_t transmitPower)```
#### Description
Sends a two-byte code to another MiP using IR.

#### Parameters
* **sendCode** contains a two-byte code to send to another MiP. 
* **txPower** is the IR transmission power.  Valid values are 1 to 120 for about 1-300cm.

#### Returns
Nothing

#### Example
```c++
void loop() {
  uint16_t dongleCode;

  char formattedOutput[14];
  
  // Try different codes for dongleCode.
  dongleCode = 0x45;
  dongleCode <<= 8;
  dongleCode |= 0x67;

  sprintf(formattedOutput, "Sending 0x%04X", dongleCode);

  Serial1.println(formattedOutput);

  mip.sendIRDongleCode(dongleCode, MIP_IR_TX_POWER);

  delay(1000);
}
```



---
### readIRDongleCode()
```uint32_t readIRDongleCode()```
#### Description
Reads code sent by another MiP using IR.

#### Parameters
None

#### Returns
* A 32-bit value containing the data received via IR.
* **0** if no data was received.

#### Example
```c++
void loop() {
  uint32_t receiveCode;

  if (mip.availableIRCodeEvents()) {
    receiveCode = mip.readIRDongleCode();

    Serial1.print(F("Received "));
    Serial1.print(((receiveCode >> 28) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print(((receiveCode >> 16) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print(((receiveCode >> 8) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print((receiveCode & 0xFF), HEX);
    Serial1.println();
  }
}
```



---
### availableIRCodeEvents()
```uint8_t availableIRCodeEvents()```
#### Description
Returns the number of IR code events that the library currently has sitting in its queue, ready to be read by calling [readIRCodeEvent()](#readircodeevent).

#### Parameters
None

#### Returns
* The number of available code events that MiP has detected.

#### Example
```c++
void loop() {
  uint32_t receiveCode;

  if (mip.availableIRCodeEvents()) {
    receiveCode = mip.readIRDongleCode();

    Serial1.print(F("Received "));
    Serial1.print(((receiveCode >> 28) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print(((receiveCode >> 16) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print(((receiveCode >> 8) & 0xFF), HEX);
    Serial1.print(F(" "));
    Serial1.print((receiveCode & 0xFF), HEX);
    Serial1.println();
  }
}
```