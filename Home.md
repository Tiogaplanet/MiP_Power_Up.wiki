Welcome to the MiP_ESP8266_Library wiki!

Here you will find all documentation for the MiP_ESP8266_Library.  This is a guide to install the required hardware and software and describe all function calls in the API.  Function calls are organized into 17 groups identified in the table below and explained in separate pages listed to the right.  Below are links to various [examples](#examples) which demonstrate how to use each function in the library. 

Table of contents
1. [Requirements](#requirements)
2. [Limitations](#limitations)
3. [Connecting the hardware](#connecting-the-hardware)
4. [Blink](#blink)
5. [Next steps](#next-steps)
6. [Functions](#functions)
7. [Examples](#examples)
   1. [Offline examples](#offline-examples)
   2. [Online examples](#online-examples)

## Requirements

### Hardware
* [4-pin ZH JST connector with wires](https://www.amazon.com/gp/product/B06XYNBPN5/ref=oh_aui_search_detailpage?ie=UTF8&psc=1).
* The [Wemos D1 mini](https://wiki.wemos.cc/products:d1:d1_mini) or a compatible board.
* Optional: The [D1 mini Pack](https://github.com/Tiogaplanet/MiP_D1-mini-Pack) unless you intend to put the D1 mini in MiP's head.
   * 4-pin ZH JST female connector (these come with the JST wires linked above).
   * 2x machined female headers, 8-pin.
   * Right-angle female pin header, 2-pin.
* An FTDI adapter.

## Software
* [Arduino IDE](https://www.arduino.cc/en/Main/Software).
* The esp8266 [Arduino](https://github.com/esp8266/Arduino) library.
* [Python](https://www.python.org/) - The guide provided by esp8266 will walk you through the process of installing Python and [performing over-the-air (OTA) updates](https://github.com/esp8266/Arduino/tree/master/doc/ota_updates).
* Your favorite telnet program.

## Limitations
MiP is a unique robot in that it must expend energy to stay upright.  This unique quality can at times make it difficult to program and debug via serial cable, especially while MiP is moving around.  Therefore, in addition to providing debugging over serial line, I have integrated JoaoLopesF's [RemoteDebug](https://github.com/JoaoLopesF/RemoteDebug) library which enables debugging over wireless telnet.  However, the debugging library in turn is limited to offering output from the Arduino `loop()` function only.  Judiciously using both serial and telnet debugging will aid in the development of your sketch.  An [example](#online-examples) is provided for debugging using telnet.

## Connecting the hardware
There are a few excellent guides available on opening MiP and tapping its UART port.  

* SparkFun's [Hacking the MiP](https://learn.sparkfun.com/tutorials/hacking-the-mip---proto-pack) - No need to create a hole in MiP's body (step 6).  The D1 mini will fit entirely inside MiP's otherwise empty head once it is connected.
* Macetech's [Quick tear-down guide](http://macetech.com/blog/node/126).
* Adamgreen's post, [What's inside my MiP](https://github.com/adamgreen/MiP#whats-inside-my-mip).

The [MiP D1 mini Pack](https://github.com/Tiogaplanet/MiP_D1-mini-Pack) makes outfitting MiP with a D1 mini a snap.  If you are going to use it, follow the directions provided to install it.  If you are going to simply pop the D1 mini into MiP's head, read on.

MiP's operating voltage ranges from 4.8 volts using the [recharge kit](http://store.wowwee.com/mip-recharge-kit.html) or rechargeable AAA batteries or up to 6 volts using standard alkaline AAA batteries.  The D1 mini operates at 3.3 volts.  Fortunately, there is an [ME6211](https://datasheet.lcsc.com/szlcsc/ME6211C33M5G-N_C82942.pdf) onboard that can regulate voltage from a rated maximum of 6 volts down to the 3.3 volts the D1 mini requires.  If you are concerned that 6 volts is too high, consider placing a power resistor between MiP and the D1 mini.  I use NiMh rechargeable batteries which keep the voltage at a safe maximum of 4.8 volts.

Using the 4-pin JST connector, connect MiP and the D1 mini using the following table.  Be sure to note that MiP's transmit line needs to be connected to the D1 mini's receive line and vice versa.  Connection on the D1 mini end can be made using solder or pin headers.

MiP UART | D1 mini or compatible
---------|----------------------
GND | GND
RX | D8 (TXD2)
TX | D7 (RXD2)
VCC6V | 5V

**Note**: _You may be wondering why we don't connect MiP to the RX and TX pins.  They are shared with the USB port which we  want to use for programming and power.  The API uses `Serial.swap()` to send commands to and receive responses from MiP using RXD2 and TXD2_.

Until OTA updates are enabled, leave the D1 mini outside MiP's case to program the D1 mini using the USB port.  During development I leave an arm off and pass the JST cable through the arm hole.  Once OTA updates are enabled you can tuck the D1 mini into MiP's head and reassemble MiP, but be careful! OTA support needs to be included with every sketch you upload to MiP.  The first time you forget to include the OTA code, you'll need to open MiP again and re-program the D1 mini using its USB connector.

We'll need a way to read MiP's debug output via serial port.  The D1 mini provides one full UART which we've already connected to MiP.  It also provides the transmit-only half of another UART which is intended for debugging.  We'll use it for such here and connect an FTDI adapter to read the output back to your workstation.  Consider leaving a pigtail loose through the hole you cut in the battery compartment as described in SparkFun's MiP hacking guide.  If you don't, you can still debug MiP but it will be a little more challenging.  You won't be able to observe any debug output in `setup()` and what you observe in `loop()` will be via telnet only.

FTDI | D1 mini or compatible
---------|----------------------
GND | GND
RX | D4

Now that the hardware is connected to MiP, connect the D1 mini to your development workstation using a micro USB cable.

![My MiP connected to the D1 mini.](https://github.com/Tiogaplanet/Experimenting-with-the-MiP/raw/master/images/IMG_1858.JPG)

## Blink
We're all set to program the D1 mini.  Launch Arduino IDE, make sure the port number for the D1 mini is selected from `Tools->Port` and upload the blink sketch from Arduino IDE's examples.

```
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

Working?  Great!  Now we do the fun stuff.  Let's modify the blink sketch to enable Internet-connectivity.  While esp8266's guide offers a robust implementation for performing OTA, presented here is the bare minimum sketch to connect MiP to wifi.  Be sure to edit the sketch with the access point and password for the network you will connect to.  Launch the serial monitor using the COM port for the FTDI adapter that is connected to the D1 mini's debug port prior to programming it so that we can observe the results of the next sketch.

```
#include <ESP8266WiFi.h> // These three headers are necessary to enable wifi
#include <ESP8266mDNS.h>
#include <WiFiUdp.h>

#include <ArduinoOTA.h> // This header enables OTA

const char* ssid = "............."; // Fill in the SSID for your wifi network
const char* password = "............."; // Fill in the password for your wifi network

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);

  Serial1.begin(74880);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  while (WiFi.waitForConnectResult() != WL_CONNECTED) {
    Serial1.println(F("Connection Failed! Rebooting..."));
    delay(5000);
    ESP.restart();
  }

  ArduinoOTA.begin();
  Serial1.println(F("Ready"));
  Serial1.print(F("IP address: "));
  Serial1.println(WiFi.localIP());
}

// the loop function runs over and over again forever
void loop() {
  ArduinoOTA.handle();
  
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

If everything works the serial monitor will show the IP address assigned to MiP.  If you have access to your wifi router, check your DHCP assignments.  You should see the IP address that was reported in the serial monitor assigned to a device with a name like "ESP_9337DA."

## Next steps

That's it!  MiP is now a cloud-connected robot.  Next it is time to start reviewing the [examples](#examples) provided below, especially the [BareMinimumWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/BareMinimumWifi/BareMinimumWifi.ino) example which is tailored to configure MiP for our environment and is a good place to start your own sketch.  Be sure to read the documentation for the API.  Good luck!

## Functions
Group | Function
----- | --------
Initialization  | [MiP()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Initialization#mip)
<br>            | [begin()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Initialization#begin)
<br>            | [end()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Initialization#end)
<br>            | [sleep()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Initialization#sleep)
<br>            | [isInitialized()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Initialization#isinitialized)
Radar           | [enableRadarMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Radar#enableradarmode)
<br>            | [disableRadarMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Radar#disableradarmode)
<br>            | [isRadarModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Radar#isradarmodeenabled)
<br>            | [areGestureAndRadarModesDisabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Radar#aregestureandradarmodesdisabled)
<br>            | [readRadar()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Radar#readradar)
Gesture         | [enableGestureMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#enablegesturemode)
<br>            | [disableGestureMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#disablegesturemode)
<br>            | [isGestureModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#isgesturemodeenabled)
<br>            | [areGestureAndRadarModesDisabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#aregestureandradarmodesdisabled)
<br>            | [availableGestureEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#availablegestureevents)
<br>            | [readGestureEvent()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Gesture#readgestureevent)
Chest LED       | [writeChestLED()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Chest-LED#writechestled)
<br>            | [readChestLED()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Chest-LED#readchestled)
<br>            | [unverifiedWriteChestLED()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Chest-LED#unverifiedwritechestled) 
Head LEDs       | [writeHeadLEDs()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Head-LEDs#writeheadleds)
<br>            | [readHeadLEDs()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Head-LEDs#readheadleds)
<br>            | [unverifiedWriteHeadLEDs()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Head-LEDs#unverifiedwriteheadleds) 
Motion          | [continuousDrive()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#continuousdrive)
<br>            | [distanceDrive()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#distancedrive)
<br>            | [turnLeft()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#turnleft)
<br>            | [turnRight()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#turnright)
<br>            | [driveForward()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#driveforward)
<br>            | [driveBackward()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#drivebackward)
<br>            | [stop()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#stop)
<br>            | [fallForward()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#fallforward)
<br>            | [fallBackward()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#fallbackward)
<br>            | [getUp()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Motion#getup)
Sound           | [playSound()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#playsound)
<br>            | [beginSoundList()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#beginsoundlist)
<br>            | [addEntryToSoundList()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#addentrytosoundlist)
<br>            | [playSoundList()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#playsoundlist)
<br>            | [writeVolume()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#writevolume)
<br>            | [readVolume()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Sound#readvolume)
Odometer        | [readDistanceTravelled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Odometer#readdistancetravelled)
<br>            | [resetDistanceTravelled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Odometer#resetdistancetravelled)
Battery level   | [readBatteryVoltage()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Battery#readbatteryvoltage)
Position        | [readPosition()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#readposition)
<br>            | [isOnBack()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#isonback)
<br>            | [isFaceDown()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#isfacedown)
<br>            | [isUpright()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#isupright)
<br>            | [isPickedUp()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#ispickedup)
<br>            | [isHandStanding()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#ishandstanding)
<br>            | [isFaceDownOnTray()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#isfacedownontray)
<br>            | [isOnBackWithKickstand()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Position#isonbackwithkickstand)
Weight          | [readWeight()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Weight#readweight)
Clap            | [enableClapEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#enableclapevents)
<br>            | [disableClapEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#disableclapevents)
<br>            | [areClapEventsEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#areclapeventsenabled)
<br>            | [writeClapDelay()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#writeclapdelay)
<br>            | [readClapDelay()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#readclapdelay)
<br>            | [availableClapEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#availableclapevents)
<br>            | [readClapEvent()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Clap#readclapevent)
Shake           | [hasBeenShaken()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Shake#hasbeenshaken)
Version info    | [readSoftwareVersion()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Version-info#readsoftwareversion)
<br>            | [readHardwareInfo()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Version-info#readhardwareinfo)
Game modes      | [enableAppMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enableappmode)
<br>            | [enableCageMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enablecagemode)
<br>            | [enableDanceMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enabledancemode)
<br>            | [enableStackMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enablestackmode)
<br>            | [enableTrickMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enabletrickmode)
<br>            | [enableRoamMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#enableroammode)
<br>            | [isAppModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#isappmodeenabled)
<br>            | [isCageModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#iscagemodeenabled)
<br>            | [isDanceModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#isdancemodeenabled)
<br>            | [isStackModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#isstackmodeenabled)
<br>            | [isTrickModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#istrickmodeenabled)
<br>            | [isRoamModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Game-modes#isroammodeenabled)
EEPROM          | [setUserData()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/EEPROM#setuserdata)
<br>            | [getUserData()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/EEPROM#getuserdata)
Infrared        | [enableMiPDetectionMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#enablemipdetectionmode)
<br>            | [disableMiPDetectionMode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#disablemipdetectionmode)
<br>            | [isMiPDetectionModeEnabled()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#ismipdetectionmodeenabled)
<br>            | [readDetectedMiP()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#readdetectedmip)
<br>            | [availableDetectedMiPEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#availabledetectedmipevents)
<br>            | [sendIRDongleCode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#sendirdonglecode)
<br>            | [readIRDongleCode()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#readirdonglecode)
<br>            | [availableIRCodeEvents()](https://github.com/Tiogaplanet/MiP_ESP8266_Library/wiki/Infrared#availableircodeevents)

## Examples
These examples are organized into two sections.  The first section contains the original, "offline" examples taken from the original ProMini Pack library and describe how to use the API.  The second section contains examples illustrating how to employ the wifi capabilities of the D1 mini.

### Offline examples
Try the examples below in any order to learn how to use the API.
* [ChestLED](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ChestLED/ChestLED.ino): Take control of the RGB LED in the chest of the MiP.
* [Clap](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Clap/Clap.ino): Send descriptive messages to the Arduino IDE about each clap event deteced by the MiP robot.
* [ContinuousDrive](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ContinuousDrive/ContinuousDrive.ino): You want to control the motion of the MiP in real time? This is the example for you.
* [DisconnectApp](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/DisconnectApp/DisconnectApp.ino): Disconnect all apps, including this sketch and any app that may be connected to Bluetooth.
* [DistanceDrive](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/DistanceDrive/DistanceDrive.ino): Tell the MiP robot exactly how far to travel and forget about it.
* [DriveForwardBackward](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/DriveForwardBackward/DriveForwardBackward.ino): Tell the MiP robot how long to drive forward/backward and forget about it.
* [EnableGameMode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/EnableGameMode/EnableGameMode.ino): Cycle through each of the game modes available.
* [EnableMiPDetectionMode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/EnableMiPDetectionMode/EnableMiPDetectionMode.ino): Allow your MiP to be discovered by others.
* [FallDown](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/FallDown/FallDown.ino): Tired of standing around? Command MiP to fall flat on his face.
* [Gesture](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Gesture/Gesture.ino): Use your hand to make gestures to MiP. Send descriptive messages about each detected gesture.
* [GestureRadarMode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/GestureRadarMode/GestureRadarMode.ino): Want to learn more about how to enable/disable IR based gesture and radar measurements? Check out this example.
* [GetUp](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/GetUp/GetUp.ino): If MiP falls down, learn how to have him try getting back up on his wheels.
* [HeadLEDs](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/HeadLEDs/HeadLEDs.ino): Take control of the four individual eye LEDs in MiP's head.
* [Odometer](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Odometer/Odometer.ino): How far has MiP been traveling around your personal robot laboratory? This example shows you how to find out and reset its measurement.
* [PlaySound](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/PlaySound/PlaySound.ino): Learn how to get MiP robot vocalizing under your control!
* [Radar](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Radar/Radar.ino): Is there anything in front of MiP? This example sends descriptive messages when it detects changes in the obstacles around it.
* [RawSendReceive](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/RawSendReceive/RawSendReceive.ino): You found a command in WowWee's protocol specification that isn't supported by this library? This example shows you how to experiment with these new commands.
* [ReadWriteEeprom](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ReadWriteEeprom/ReadWriteEeprom.ino): Read and write your own data to MiP's EEPROM. This is useful for storing data across power cycles. See also [ZeroEeprom](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ZeroEeprom/ZeroEeprom.ino).
* [ReadIRDongleCode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ReadIRDongleCode/ReadIRDongleCode.ino): Reads IR code sent from another MiP. See also [SendIRDongleCode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/SendIRDongleCode/SendIRDongleCode.ino).
* [SendIRDongleCode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/SendIRDongleCode/SendIRDongleCode.ino): Sends IR signals to another MiP. See also [ReadIRDongleCode](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ReadIRDongleCode/ReadIRDongleCode.ino).
* [SRSdemo](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/SRSdemo/SRSdemo.ino): MiP made an appearance at the [Seattle Robotics Society](http://www.seattlerobotics.org) meeting on April 21st, 2018. This is a cloud-enabled modification of the original code [adamgreen](https://github.com/adamgreen) demonstrated at the meeting.
* [Shake](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Shake/Shake.ino): Is someone shaking poor little MiP? This example shows you how to detect such rudeness and report it.
* [SoftwareHardwareVersion](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/SoftwareHardwareVersion/SoftwareHardwareVersion.ino): This example shows you how to peek under the covers and see what hardware / software is running inside MiP.
* [Status](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Status/Status.ino): Detect changes in MiP's battery level or pose and report them.
* [Stop](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Stop/Stop.ino): Danger! Danger! Stop your MiP robot in its tracks before it gets itself into more trouble.
* [TurnLeftRight](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/TurnLeftRight/TurnLeftRight.ino): Tell MiP exactly how many degrees to turn and forget about it.
* [Volume](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Volume/Volume.ino): MiP is too loud? Turn down the volume with this example.
* [Weight](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/Weight/Weight.ino): Detect weight changes in what MiP is carrying and report them.
* [ZeroEeprom](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ZeroEeprom/ZeroEeprom.ino): Write zeroes to each available byte in EEPROM. See also [ReadWriteEeprom].(https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/ReadWriteEeprom/ReadWriteEeprom.ino).

### Online examples
These examples are designed to walk you through connecting MiP to the cloud.  I recommend following them in order.
1. [BareMinimumWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/BareMinimumWifi/BareMinimumWifi.ino): This is the bare minimum sketch you need to get MiP connected to wifi.  There is a lot going on in this example but it's all necessary to get connected.
2. [TelnetDebug](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/TelnetDebug/TelnetDebug.ino): Learn how to debug your wifi sketches using a serial monitor and telnet.
3. [TimeWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/TimeWifi/TimeWifi.ino): Turn MiP into a clock! After reading Network Time Protocol (NTP), MiP flashes the time, one digit at a time, using its head LEDs.
4. [SPIFFS](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/SPIFFS/SPIFFS.ino): The last three examples showed how to connect MiP to the cloud, send debug messages to telnet and download and report the time.  Let's now take a break from the wifi stuff and learn how to use the SPI flash file system (SPIFFS).  This example writes a password to a file in SPIFFS and then reads in back.  If the data that is read from the file matches what was written, MiP's chest LED will turn a violet color.
5. [WeatherStationWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherStationWifi/WeatherStationWifi.ino): For this example and for each of the next weather station examples I've included a couple files from [ThingPulse's](https://github.com/ThingPulse) [esp8266-weather-station](https://github.com/ThingPulse/esp8266-weather-station) library to turn MiP into a weather station.  The files included from ThingPulse require [sqix78's](https://github.com/squix78) [json-streaming-parser](https://github.com/squix78/json-streaming-parser) so make sure it's installed in your Arduino IDE. 
 The ESP8266 makes use of ThingPulse's OpenWeatherMap API and sets MiP's chest LED to a color indicating the temperature and animates the eyes in conditions of rain.
6. [WeatherStationSerialWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherStationSerialWifi/WeatherStationSerialWifi.ino): In the WeatherStationWifi example above, we downloaded a lot of weather data but only used the temperature and weather description data to illuminate MiP's chest and eyes.  In this example, all downloaded weather data is written to the ESP8266's debug serial port.
7. [WeatherStationTelnetWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherStationTelnetWifi/WeatherStationTelnetWifi.ino): The above example was just a warm-up.  This example is very similar to WeatherStationSerialWifi but this time, the weather data will be written to telnet using the library's remote debugging features.  Keep your debug serial port monitor open for this one - you'll need the IP address written to the serial port to connect via telnet and view the weather data.
8. [WeatherStationWebWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherStationWebWifi/WeatherStationWebWifi.ino): Here is yet another method of viewing the weather data.  This time, the weather data is presented in HTML, viewable from your web browser.  Just use your browser to navigate to MiP's IP address to view the data.
9. [WeatherStationFinalWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherStationFinalWifi/WeatherStationFinalWifi.ino): This last weather station example brings several concepts together to present a so-called "production" version sketch to turn MiP into a full-fledged weather person.  As in some real production versions of software, the remote debugging feature is removed. Minimal diagnostic data, such as the IP address, mDNS name and MiP baud rate are written to the serial port.  The weather data, meant for the user's consumption is nicely displayed in a dynamic HTML page and accessible using either the IP address, or better yet, the mDNS name. MiP's eyes and chest can be turned on or off with a single clap and if MiP is set upright, it switches into a custom roaming mode.
10. [GmailNotifierWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/GmailNotifierWifi/GmailNotifierWifi.ino) Let's take a break from reading the weather and check e-mail instead.  This sketch checks a Gmail account once every minute.  If you receive new emails, MiP starts flashing his chest LED.  With a little modification MiP could check your inbox at other email providers too.  For the sake of simplicity this example relies on the relaxing of a couple security precautions, such as changing your Gmail settings to allow access from less secure apps and bypassing a check for the server certificate fingerprint, but it demonstrates MiP's ability to act as an email notifier.
11. [WeatherEmailFinalWifi](https://github.com/Tiogaplanet/MiP_ESP8266_Library/blob/master/examples/WeatherEmailFinalWifi/WeatherEmailFinalWifi.ino) This examples brings the Gmail notification and weather together into one sketch, adding capability to MiP as your personal information assistant.