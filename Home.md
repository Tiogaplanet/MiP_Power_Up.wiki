Welcome to the MiP_ESP8266_Library wiki!

Here you will find all documentation for the MiP_ESP8266_Library.  This is a guide to all functions calls in the API.  Functions calls are organized into 17 groups identified in the table below and explained in separate pages listed to the right.  Below are links to various [examples](#examples) which demonstrate how to use each function in the library. 

## Functions
Group | Function
----- | --------
Initialization  | [MiP()](#mip)
<br>            | [begin()](#begin)
<br>            | [end()](#end)
<br>            | [sleep()](#sleep)
<br>            | [isInitialized()](#isinitialized)
Radar           | [enableRadarMode()](#enableradarmode)
<br>            | [disableRadarMode()](#disableradarmode)
<br>            | [isRadarModeEnabled()](#isradarmodeenabled)
<br>            | [areGestureAndRadarModesDisabled()](#aregestureandradarmodesdisabled)
<br>            | [readRadar()](#readradar)
Gesture         | [enableGestureMode()](#enablegesturemode)
<br>            | [disableGestureMode()](#disablegesturemode)
<br>            | [isGestureModeEnabled()](#isgesturemodeenabled)
<br>            | [areGestureAndRadarModesDisabled()](#aregestureandradarmodesdisabled)
<br>            | [availableGestureEvents()](#availablegestureevents)
<br>            | [readGestureEvent()](#readgestureevent)
Chest LED       | [writeChestLED()](#writechestled)
<br>            | [readChestLED()](#readchestled)
Head LEDs       | [writeHeadLEDs()](#writeheadleds)
<br>            | [readHeadLEDs()](#readheadleds)
Motion          | [continuousDrive()](#continuousdrive)
<br>            | [distanceDrive()](#distancedrive)
<br>            | [turnLeft()](#turnleft)
<br>            | [turnRight()](#turnright)
<br>            | [driveForward()](#driveforward)
<br>            | [driveBackward()](#drivebackward)
<br>            | [stop()](#stop)
<br>            | [fallForward()](#fallforward)
<br>            | [fallBackward()](#fallbackward)
<br>            | [getUp()](#getup)
Sound           | [playSound()](#playsound)
<br>            | [beginSoundList()](#beginsoundlist)
<br>            | [addEntryToSoundList()](#addentrytosoundlist)
<br>            | [playSoundList()](#playsoundlist)
<br>            | [writeVolume()](#writevolume)
<br>            | [readVolume()](#readvolume)
Odometer        | [readDistanceTravelled()](#readdistancetravelled)
<br>            | [resetDistanceTravelled()](#resetdistancetravelled)
Battery Level   | [readBatteryVoltage()](#readbatteryvoltage)
Position        | [readPosition()](#readposition)
<br>            | [isOnBack()](#isonback)
<br>            | [isFaceDown()](#isfacedown)
<br>            | [isUpright()](#isupright)
<br>            | [isPickedUp()](#ispickedup)
<br>            | [isHandStanding()](#ishandstanding)
<br>            | [isFaceDownOnTray()](#isfacedownontray)
<br>            | [isOnBackWithKickstand()](#isonbackwithkickstand)
Weight          | [readWeight()](#readweight)
Clap            | [enableClapEvents()](#enableclapevents)
<br>            | [disableClapEvents()](#disableclapevents)
<br>            | [areClapEventsEnabled()](#areclapeventsenabled)
<br>            | [writeClapDelay()](#writeclapdelay)
<br>            | [readClapDelay()](#readclapdelay)
<br>            | [availableClapEvents()](#availableclapevents)
<br>            | [readClapEvent()](#readclapevent)
Shake           | [hasBeenShaken()](#hasbeenshaken)
Version Info    | [readSoftwareVersion()](#readsoftwareversion)
<br>            | [readHardwareInfo()](#readhardwareinfo)
Game Modes      | [enableAppMode()](#enableappmode)
<br>            | [enableCageMode()](#enablecagemode)
<br>            | [enableDanceMode()](#enabledancemode)
<br>            | [enableStackMode()](#enablestackmode)
<br>            | [enableTrickMode()](#enabletrickmode)
<br>            | [enableRoamMode()](#enableroammode)
<br>            | [isAppModeEnabled()](#isappmodeenabled)
<br>            | [isCageModeEnabled()](#iscagemodeenabled)
<br>            | [isDanceModeEnabled()](#isdancemodeenabled)
<br>            | [isStackModeEnabled()](#isstackmodeenabled)
<br>            | [isTrickModeEnabled()](#istrickmodeenabled)
<br>            | [isRoamModeEnabled()](#isroammodeenabled)
EEPROM          | [setUserData()](#setUserData)
<br>            | [getUserData()](#getUserData)
Infrared        | [enableMiPDetectionMode()](#enableMiPDetectionMode)
<br>            | [disableMiPDetectionMode()](#disableMiPDetectionMode)
<br>            | [isMiPDetectionModeEnabled()](#isMiPDetectionModeEnabled)
<br>            | [readDetectedMiP()](#readDetectedMiP)
<br>            | [sendIRDongleCode()](#sendIRDongleCode)
<br>            | [readIRDongleCode()](#readIRDongleCode)

## Examples
* [ChestLED](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ChestLED/ChestLED.ino): Take control of the RGB LED in the chest of the MiP.
* [Clap](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Clap/Clap.ino): Send descriptive messages to the Arduino IDE about each clap event deteced by the MiP robot.
* [ContinuousDrive](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ContinuousDrive/ContinuousDrive.ino): You want to control the motion of the MiP in real time? This is the example for you.
* [DisconnectApp](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/DisconnectApp/DisconnectApp.ino): Disconnect all apps, including this sketch and any app that may be connected to Bluetooth.
* [DistanceDrive](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/DistanceDrive/DistanceDrive.ino): Tell the MiP robot exactly how far to travel and forget about it.
* [DriveForwardBackward](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/DriveForwardBackward/DriveForwardBackward.ino): Tell the MiP robot how long to drive forward/backward and forget about it.
* [EnableGameMode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/EnableGameMode/EnableGameMode.ino): Cycle through each of the game modes available.
* [EnableMiPDetectionMode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/EnableMiPDetectionMode/EnableMiPDetectionMode.ino): Allow your MiP to be discovered by others.
* [FallDown](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/FallDown/FallDown.ino): Tired of standing around? Command MiP to fall flat on his face.
* [Gesture](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Gesture/Gesture.ino): Use your hand to make gesture to your MiP robot. Send descriptive messages to the Arduio IDE about each gesture event detected.
* [GestureRadarMode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/GestureRadarMode/GestureRadarMode.ino): Want to learn more about how to enable/disable IR based gesture and radar measurements? Check out this example.
* [GetUp](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/GetUp/GetUp.ino): If your MiP robot falls down, learn how to have him try getting back up on his ~~feet~~wheels.
* [HeadLEDs](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/HeadLEDs/HeadLEDs.ino): Take control of the 4 individual eye LEDs on the MiP robot's head.
* [Odometer](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Odometer/Odometer.ino): How far has your MiP robot been traveling around your personal robot laboratory? This example shows you how to find out and reset its measurement.
* [PlaySound](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/PlaySound/PlaySound.ino): Learn how to get the MiP robot vocalizing under your control!
* [Radar](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Radar/Radar.ino): Is there anything in front of your MiP robot? This example sends descriptive text to the Arduino IDE when it detects changes in the obstacles around it.
* [RawSendReceive](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/RawSendReceive/RawSendReceive.ino): You found a command in WowWee's Protocol Specification that isn't supported by this library? This example shows you how to experiment with these new commands.
* [ReadWriteEeprom](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ReadWriteEeprom/ReadWriteEeprom.ino): Read and write your own data to MiP's EEPROM. This is useful for storing data across power cycles. See also [ZeroEeprom](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ZeroEeprom/ZeroEeprom.ino).
* [ReadIRDongleCode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ReadIRDongleCode/ReadIRDongleCode.ino): Reads IR signals sent from another MiP. See also [SendIRDongleCode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/SendIRDongleCode/SendIRDongleCode.ino).
* [SendIRDongleCode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/SendIRDongleCode/SendIRDongleCode.ino): Sends IR signals to another MiP. See also [ReadIRDongleCode](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ReadIRDongleCode/ReadIRDongleCode.ino).
* [SRSdemo](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/SRSdemo/SRSdemo.ino): The MiP robot made an appearance at the [Seattle Robotics Society](http://www.seattlerobotics.org) meeting on April 21st, 2018. This is what he was running!
* [Shake](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Shake/Shake.ino): Is someone shaking your poor little MiP robot? This example shows you how to detect such rudeness and report it to the Arduino IDE.
* [SoftwareHardwareVersion](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/SoftwareHardwareVersion/SoftwareHardwareVersion.ino): This example shows you how to peek under the covers and see what hardware / software is running inside your MiP robot.
* [Status](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Status/Status.ino): Detect changes in the MiP robot's battery level or pose and report them to the Arduino IDE.
* [Stop](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Stop/Stop.ino): Danger! Danger! MiP Robot! Stop your MiP robot in its tracks before it gets itself into more trouble.
* [TurnLeftRight](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/TurnLeftRight/TurnLeftRight.ino): Tell the MiP robot exactly how many degrees to turn and forget about it.
* [Volume](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Volume/Volume.ino): Your MiP robot is too loud? Turn down the volume with this example.
* [Weight](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/Weight/Weight.ino): Detect weight changes in what the MiP is carrying and report them to the Arduino IDE.
* [ZeroEeprom](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ZeroEeprom/ZeroEeprom.ino): Write zeroes to each available byte in EEPROM. See also [ReadWriteEeprom](https://github.com/adamgreen/MiP_ProMini-Pack/blob/master/Arduino/MiP_ProMini_Pack_Library/examples/ReadWriteEeprom/ReadWriteEeprom.ino).

