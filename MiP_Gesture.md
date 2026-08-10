# Class `MiP_Gesture`

Manages MiP's gesture subsystem.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `constexpr uint8_t MIP_CMD_GET_GESTURE_RADAR_MODENone` | MiP protocol command bytes used by the gesture subsystem. |
| `variable` | `constexpr uint8_t MIP_CMD_SET_GESTURE_RADAR_MODENone` |  |
| `variable` | `constexpr uint8_t MIP_CMD_GET_GESTURE_RESPONSENone` |  |
| `variable` | `MiP & m_mipNone` |  |
| `variable` | `CircularQueue< MiPGesture, 8 > m_gestureEventsNone` |  |
| `friend` | `class MiPNone` |  |
| `function` | `MiP_Gesture(MiP &mip)` | Constructs the gesture subsystem manager. |
| `function` | `void enable()` | Enables gesture detection mode on the MiP. |
| `function` | `void disable()` | Disables gesture detection mode. |
| `function` | `bool isEnabled()` | Checks whether gesture detection mode is currently active. |
| `function` | `uint8_t availableEvents()` | Returns the number of unread gesture events in the queue. |
| `function` | `MiPGesture readEvent()` | Reads the next available gesture event from the queue. |
| `function` | `bool areGestureAndRadarModesDisabled()` | Checks whether both gesture and radar modes are disabled. |
| `function` | `void processEvent(uint8_t gestureCode)` |  |
| `function` | `void clear()` |  |
| `function` | `void verifiedSet(MiPGestureMode desiredMode)` |  |
| `function` | `bool check(MiPGestureMode expectedMode)` |  |
| `function` | `void rawSet(MiPGestureMode mode)` |  |
| `function` | `int8_t rawGet(MiPGestureMode &mode)` |  |
