It can be a touchy subject - ask for MiP's weight.

* [readWeight()](#readweight)

---
### readWeight()
```int8_t readWeight()```
#### Description
Read the MiP robot's current estimate of how much weight it is carrying.

#### Parameters
None

#### Returns
A signed integer representing how much it is tilted to keep its center of mass directly over the wheels. A positive value if it is front heavy and a negative value if it is back heavy.

#### Notes
* The MiP robot weight updates may be lost if you are spending too much time sending output back to the Arduino IDE's serial monitor. See [Limitations](#limitations) section above.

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

  Serial.println(F("Weight.ino - Use weight update functions."));
}

void loop() {
  static int8_t lastWeight = -128;
  int8_t currentWeight = mip.readWeight();

  if (currentWeight != lastWeight) {
    Serial.print(F("Weight = "));
      Serial.println(currentWeight);
    lastWeight = currentWeight;
  }
}
```