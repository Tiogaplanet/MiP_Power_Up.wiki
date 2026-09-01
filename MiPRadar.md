# Enum `MiPRadar`

Categorical distance ranges returned by MiP's IR radar sensor.

## Enumerator Values

| Enumerator | Value | Description |
|:---|:---|:---|
| `MIP_RADAR_NONE` | `= 0x01` | No object detected within range. |
| `MIP_RADAR_10CM_30CM` | `= 0x02` | Object detected between 10cm and 30cm (Distant). |
| `MIP_RADAR_0CM_10CM` | `= 0x03` | Object detected between 0cm and 10cm (Near). |
| `MIP_RADAR_INVALID` | `= 0xFF` | Sentinel value indicating an invalid or empty reading. |

