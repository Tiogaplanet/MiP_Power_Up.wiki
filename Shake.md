Read whether MiP has been shaken (robot abuse!).

* [hasBeenShaken()](#hasbeenshaken)

---
### hasBeenShaken()
```bool hasBeenShaken()```
#### Description
Returns whether the MiP robot has been shaken since the previous call.

#### Parameters
None

#### Returns
* **true** if the MiP robot has been shaken by the user since the previous call.
* **false** otherwise.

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

  Serial.println(F("Shake.ino - Detect shakes."));
}

void loop() {
  if (mip.hasBeenShaken()) {
    Serial.println(F("Shake detected!"));
  }
}
```
