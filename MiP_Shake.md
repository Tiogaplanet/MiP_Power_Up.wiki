# Class `MiP_Shake`

Manages whether MiP has been shaken.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `constexpr uint8_t MIP_CMD_SHAKE_RESPONSENone` | MiP protocol command bytes used by the shake-detection subsystem. |
| `variable` | `MiP & m_mipNone` |  |
| `function` | `MiP_Shake(MiP &mip)` | Constructs the shake manager. |
| `function` | `bool read()` | Checks whether the MiP has been shaken since the last call. |
