# Class `MiP_Clap`

Manages MiP's clap detection system.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `constexpr uint8_t MIP_CMD_ENABLE_CLAPNone` | MiP protocol command bytes used by the clap detection subsystem. |
| `variable` | `constexpr uint8_t MIP_CMD_CLAP_RESPONSENone` |  |
| `variable` | `constexpr uint8_t MIP_CMD_SET_CLAP_DELAYNone` |  |
| `variable` | `constexpr uint8_t MIP_CMD_GET_CLAP_SETTINGSNone` |  |
| `variable` | `MiP & m_mipNone` |  |
| `variable` | `CircularQueue< uint8_t, 8 > m_clapEventsNone` |  |
| `friend` | `class MiPNone` |  |
| `function` | `MiP_Clap(MiP &mip)` | Constructs the Clap system manager. |
| `function` | `void processEvent(uint8_t clapCode)` |  |
| `function` | `void enableEvents()` | Enables clap event reporting from the MiP robot. |
| `function` | `void disableEvents()` | Disables clap event reporting from the MiP robot. |
| `function` | `bool areEventsEnabled()` | Checks if clap event reporting is currently enabled. |
| `function` | `uint8_t availableEvents()` | Returns the number of unread clap events in the queue. |
| `function` | `uint8_t readEvent()` | Reads the next available clap event from the queue. |
| `function` | `uint16_t readDelay()` | Reads the current clap delay setting. |
| `function` | `void writeDelay(uint16_t delay)` | Sets the minimum delay between clap events. |
| `function` | `void clear()` |  |
| `function` | `void checkedEnableEvents(MiPClapEnabled enabled)` |  |
| `function` | `int8_t readSettings(MiPClapSettings &settings)` |  |
| `function` | `void rawEnable(MiPClapEnabled enabled)` |  |
| `function` | `void rawSetDelay(uint16_t delay)` |  |
| `function` | `int8_t rawGetSettings(MiPClapSettings &settings)` |  |
