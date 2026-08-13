# Constants and Defines

Global preprocessor macros and defines:

| Macro / Define | Value | Description |
|:---|:---|:---|
| `MIP_ASSERT` | `mipAssert((EXPRESSION), __LINE__, __FILE__)` |  |
| `MIP_DEBUG_ERROR` | `1` |  |
| `MIP_DEBUG_ERROR_PREFIX` |  |  |
| `MIP_DEBUG_ERROR_PRINT` |  |  |
| `MIP_DEBUG_ERROR_PRINTLN` |  |  |
| `MIP_DEBUG_INFO` | `3` |  |
| `MIP_DEBUG_INFO_PREFIX` |  |  |
| `MIP_DEBUG_INFO_PRINT` |  |  |
| `MIP_DEBUG_INFO_PRINTLN` |  |  |
| `MIP_DEBUG_LEVEL` | `MIP_DEBUG_NONE` |  |
| `MIP_DEBUG_NONE` | `0` |  |
| `MIP_DEBUG_WARN` | `2` |  |
| `MIP_DEBUG_WARN_PREFIX` |  |  |
| `MIP_DEBUG_WARN_PRINT` |  |  |
| `MIP_DEBUG_WARN_PRINTLN` |  |  |
| `MPU_D1_MINI_VERSION` | `"2.0.2"` |  |
| `MPU_D1_MINI_VERSION_MAJOR` | `2` |  |
| `MPU_D1_MINI_VERSION_MINOR` | `0` |  |
| `MPU_D1_MINI_VERSION_NUMBER` | `(MPU_D1_MINI_VERSION_MAJOR * 10000 + MPU_D1_MINI_VERSION_MINOR * 100 + MPU_D1_MINI_VERSION_PATCH)` |  |
| `MPU_D1_MINI_VERSION_PATCH` | `2` |  |
| `mDebug` | `{ \ if (debug.isActive(debug.ANY)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text unconditionally at ANY debug severity level. |
| `mDebugD` | `{ \ if (debug.isActive(debug.DEBUG)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the DEBUG debug severity level. |
| `mDebugE` | `{ \ if (debug.isActive(debug.ERROR)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the ERROR debug severity level. |
| `mDebugI` | `{ \ if (debug.isActive(debug.INFO)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the INFO debug severity level. |
| `mDebugP` | `{ \ if (debug.isActive(debug.PROFILER)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the PROFILER debug severity level. |
| `mDebugV` | `{ \ if (debug.isActive(debug.VERBOSE)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the VERBOSE debug severity level. |
| `mDebugW` | `{ \ if (debug.isActive(debug.WARNING)) debug.printf(__VA_ARGS__); \ }` | Logs formatted text at the WARNING debug severity level. |

