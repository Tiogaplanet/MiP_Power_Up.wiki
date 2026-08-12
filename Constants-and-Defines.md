# Constants and Defines

Global preprocessor macros and defines:

| Macro / Define | Value | Description |
|:---|:---|:---|
| `BUFFER_PRINT` | `150` |  |
| `COLOR_BACKGROUND_BLACK` | `"\x1B[40m"` |  |
| `COLOR_BACKGROUND_BLUE` | `"\x1B[44m"` |  |
| `COLOR_BACKGROUND_CYAN` | `"\x1B[46m"` |  |
| `COLOR_BACKGROUND_GREEN` | `"\x1B[42m"` |  |
| `COLOR_BACKGROUND_MAGENTA` | `"\x1B[45m"` |  |
| `COLOR_BACKGROUND_RED` | `"\x1B[41m"` |  |
| `COLOR_BACKGROUND_WHITE` | `"\x1B[47m"` |  |
| `COLOR_BACKGROUND_YELLOW` | `"\x1B[43m"` |  |
| `COLOR_BLACK` | `"\x1B[0;30m"` |  |
| `COLOR_BLUE` | `"\x1B[0;34m"` |  |
| `COLOR_CYAN` | `"\x1B[0;36m"` |  |
| `COLOR_DARK_BLACK` | `"\x1B[1;30m"` |  |
| `COLOR_DARK_BLUE` | `"\x1B[1;34m"` |  |
| `COLOR_DARK_CYAN` | `"\x1B[1;36m"` |  |
| `COLOR_DARK_GREEN` | `"\x1B[1;32m"` |  |
| `COLOR_DARK_MAGENTA` | `"\x1B[1;35m"` |  |
| `COLOR_DARK_RED` | `"\x1B[1;31m"` |  |
| `COLOR_DARK_WHITE` | `"\x1B[1;37m"` |  |
| `COLOR_DARK_YELLOW` | `"\x1B[1;33m"` |  |
| `COLOR_GREEN` | `"\x1B[0;32m"` |  |
| `COLOR_MAGENTA` | `"\x1B[0;35m"` |  |
| `COLOR_RED` | `"\x1B[0;31m"` |  |
| `COLOR_RESET` | `"\x1B[0m"` |  |
| `COLOR_WHITE` | `"\x1B[0;37m"` |  |
| `COLOR_YELLOW` | `"\x1B[0;33m"` |  |
| `ESP8266_DEBUG_BAUD_RATE` | `74880` |  |
| `MAX_TIME_INACTIVE` | `3600000` |  |
| `MIP_ASSERT` | `mipAssert((EXPRESSION), __LINE__, __FILE__)` |  |
| `MIP_BEGIN_RETRY_WAIT` | `500` |  |
| `MIP_DEBUG_ERROR` | `1` |  |
| `MIP_DEBUG_ERROR_PRINT` |  |  |
| `MIP_DEBUG_ERROR_PRINTF` |  |  |
| `MIP_DEBUG_ERROR_PRINTLN` |  |  |
| `MIP_DEBUG_INFO` | `3` |  |
| `MIP_DEBUG_INFO_PRINT` |  |  |
| `MIP_DEBUG_INFO_PRINTF` |  |  |
| `MIP_DEBUG_INFO_PRINTLN` |  |  |
| `MIP_DEBUG_LEVEL` | `MIP_DEBUG_NONE` |  |
| `MIP_DEBUG_NONE` | `0` |  |
| `MIP_DEBUG_WARN` | `2` |  |
| `MIP_DEBUG_WARN_PRINT` |  |  |
| `MIP_DEBUG_WARN_PRINTF` |  |  |
| `MIP_DEBUG_WARN_PRINTLN` |  |  |
| `MIP_FAST_BAUD_RATE` | `115200` |  |
| `MIP_MAX_BEGIN_RETRIES` | `5` |  |
| `MIP_SLOW_BAUD_RATE` | `9600` |  |
| `MPU_D1_MINI_VERSION` | `"2.0.1"` |  |
| `MPU_D1_MINI_VERSION_MAJOR` | `2` |  |
| `MPU_D1_MINI_VERSION_MINOR` | `0` |  |
| `MPU_D1_MINI_VERSION_NUMBER` | `(MPU_D1_MINI_VERSION_MAJOR * 10000 + MPU_D1_MINI_VERSION_MINOR * 100 + \ MPU_D1_MINI_VERSION_PATCH)` |  |
| `MPU_D1_MINI_VERSION_PATCH` | `1` |  |
| `TELNET_PORT` | `23` |  |
| `VERSION` | `"2.0.1"` |  |
| `mDebug` | `{ \ if (debug.isActive(debug.ANY)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugD` | `{ \ if (debug.isActive(debug.DEBUG)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugE` | `{ \ if (debug.isActive(debug.ERROR)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugI` | `{ \ if (debug.isActive(debug.INFO)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugP` | `{ \ if (debug.isActive(debug.PROFILER)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugV` | `{ \ if (debug.isActive(debug.VERBOSE)) \ debug.printf(__VA_ARGS__); \ }` |  |
| `mDebugW` | `{ \ if (debug.isActive(debug.WARNING)) \ debug.printf(__VA_ARGS__); \ }` |  |

