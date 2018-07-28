Take control of MiP's chest LED.

* [writeChestLED()](#writechestled)
* [readChestLED()](#readchestled)

---
### writeChestLED()
```void writeChestLED(uint8_t red, uint8_t green, uint8_t blue)```<br>
```void writeChestLED(uint8_t red, uint8_t green, uint8_t blue, uint16_t onTime, uint16_t offTime)```<br>
```void writeChestLED(const MiPChestLED& chestLED)```
#### Description
Sets the colour and flashing period of the RGB LED in the MiP robot's chest.

#### Parameters
* **red** is the intensity of the red colour channel (0 - 255).
* **green** is the intensity of the green colour channel (0 - 255).
* **blue** is the intensity of the blue colour channel (0 - 255). The MiP robot actually clears the lower 2 bits of the blue colour channel to treat it as a 6-bit value.
* **onTime** is the time in milliseconds that the LED should remain on with the specified colour. This parameter can be set to a value between 0 and 5100 milliseconds.
* **offTime** is the time in milliseconds that the LED should remain off before turning on again with the specified colour. This parameter can be set to a value between 0 and 5100 milliseconds.
* **chestLED** is an object which contains red, green, blue, onTime, and offTime fields for setting the LED colour and flashing period.
```c++
class MiPChestLED
{
    // ...
    uint16_t onTime;
    uint16_t offTime;
    uint8_t  red;
    uint8_t  green;
    uint8_t  blue;
};
```

#### Returns
Nothing

#### Notes
* The MiP only supports a granularity of 20 milliseconds for the onTime and offTime parameters.
* The ```void writeChestLED(uint8_t red, uint8_t green, uint8_t blue)``` version can only set the LED to a solid colour with no flashing.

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

  Serial.println(F("ChestLED.ino - Set Chest LED to different colors.\n"));

  Serial.println(F("Set chest LED to magenta."));
  uint8_t red = 0xff;
  uint8_t green = 0x01;
  uint8_t blue = 0xfe;
  mip.writeChestLED(red, green, blue);
  printCurrentChestLEDSetting();
  delay(1000);

  Serial.println(F("Set chest LED to blink red."));
  red = 0xff;
  green = 0x01;
  blue = 0x05;
  const uint16_t onTime = 990;
  const uint16_t offTime = 989;
  mip.writeChestLED(red, green, blue, onTime, offTime);
  printCurrentChestLEDSetting();
  delay(4000);

  Serial.println(F("Set chest LED back to green."));
  MiPChestLED chestLED;
  chestLED.red = 0x00;
  chestLED.green = 0xff;
  chestLED.blue = 0x00;
  chestLED.onTime = 0;
  chestLED.offTime = 0;
  mip.writeChestLED(chestLED);
  printCurrentChestLEDSetting();
  delay(1000);

  Serial.println();
  Serial.println(F("Sample done."));
}

void loop() {
}

static void printCurrentChestLEDSetting() {
  MiPChestLED chestLED;
  mip.readChestLED(chestLED);

  Serial.println(F("Current Chest LED Setting"));
  Serial.print(F("    red: "));
    Serial.println(chestLED.red);
  Serial.print(F("    green: "));
    Serial.println(chestLED.green);
  Serial.print(F("    blue: "));
    Serial.println(chestLED.blue);
  Serial.print(F("    on time: "));
    Serial.print(chestLED.onTime);
    Serial.println(F(" milliseconds"));
  Serial.print(F("    off time: "));
    Serial.print(chestLED.offTime);
    Serial.println(F(" milliseconds"));
  Serial.println();
}
```


---
### readChestLED()
```void readChestLED(MiPChestLED& chestLED)```
#### Description
Reads the current setting for the colour and flashing period of the RGB LED in the MiP robot's chest.

#### Parameters
* **chestLED** is an object which contains red, green, blue, onTime, and offTime fields to be filled in with the current LED colour and flashing period.
```c++
class MiPChestLED
{
    // ...
    uint16_t onTime;
    uint16_t offTime;
    uint8_t  red;
    uint8_t  green;
    uint8_t  blue;
};
```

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

  Serial.println(F("ChestLED.ino - Set Chest LED to different colors.\n"));

  Serial.println(F("Set chest LED to magenta."));
  uint8_t red = 0xff;
  uint8_t green = 0x01;
  uint8_t blue = 0xfe;
  mip.writeChestLED(red, green, blue);
  printCurrentChestLEDSetting();
  delay(1000);

  Serial.println(F("Set chest LED to blink red."));
  red = 0xff;
  green = 0x01;
  blue = 0x05;
  const uint16_t onTime = 990;
  const uint16_t offTime = 989;
  mip.writeChestLED(red, green, blue, onTime, offTime);
  printCurrentChestLEDSetting();
  delay(4000);

  Serial.println(F("Set chest LED back to green."));
  MiPChestLED chestLED;
  chestLED.red = 0x00;
  chestLED.green = 0xff;
  chestLED.blue = 0x00;
  chestLED.onTime = 0;
  chestLED.offTime = 0;
  mip.writeChestLED(chestLED);
  printCurrentChestLEDSetting();
  delay(1000);

  Serial.println();
  Serial.println(F("Sample done."));
}

void loop() {
}

static void printCurrentChestLEDSetting() {
  MiPChestLED chestLED;
  mip.readChestLED(chestLED);

  Serial.println(F("Current Chest LED Setting"));
  Serial.print(F("    red: "));
    Serial.println(chestLED.red);
  Serial.print(F("    green: "));
    Serial.println(chestLED.green);
  Serial.print(F("    blue: "));
    Serial.println(chestLED.blue);
  Serial.print(F("    on time: "));
    Serial.print(chestLED.onTime);
    Serial.println(F(" milliseconds"));
  Serial.print(F("    off time: "));
    Serial.print(chestLED.offTime);
    Serial.println(F(" milliseconds"));
  Serial.println();
}
```
