# Class `MiP_Weight`

Manages reading the MiP robot's weight sensor.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `constexpr uint8_t MIP_CMD_GET_WEIGHT` | MiP protocol command bytes used by the weight detection subsystem. |
| `function` | `MiP_Weight(MiP &mip)` | Constructs the Weight manager. |
| `function` | `void processEvent(int8_t weightValue)` |  |
| `function` | `int8_t read()` | Reads the current weight on the MiP's weight sensor. |
