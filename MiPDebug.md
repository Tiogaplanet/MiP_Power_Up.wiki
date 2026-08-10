# Class `MiPDebug`

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `const uint8_t PROFILER` |  |
| `variable` | `const uint8_t VERBOSE` |  |
| `variable` | `const uint8_t DEBUG` |  |
| `variable` | `const uint8_t INFO` |  |
| `variable` | `const uint8_t WARNING` |  |
| `variable` | `const uint8_t ERROR` |  |
| `variable` | `const uint8_t ANY` |  |
| `function` | `void begin(String hostname, uint8_t startingDebugLevel=VERBOSE)` |  |
| `function` | `void stop()` |  |
| `function` | `void handle()` |  |
| `function` | `void setSerialEnabled(bool enable)` |  |
| `function` | `void setResetCmdEnabled(bool enable)` |  |
| `function` | `void setHelpProjectsCmds(String help)` |  |
| `function` | `void setCallBackProjectCmds(void(*callback)())` |  |
| `function` | `String getLastCommand()` |  |
| `function` | `void clearLastCommand()` |  |
| `function` | `void showTime(bool show)` |  |
| `function` | `void showProfiler(bool show, uint32_t minTime=0)` |  |
| `function` | `void showDebugLevel(bool show)` |  |
| `function` | `void showColors(bool show)` |  |
| `function` | `void autoProfilerLevel(uint32_t millisElapsed)` |  |
| `function` | `void setFilter(String filter)` |  |
| `function` | `void setNoFilter()` |  |
| `function` | `bool isActive(uint8_t debugLevel=DEBUG)` |  |
| `function` | `size_t write(uint8_t)` |  |
| `function` | `size_t write(const uint8_t *buffer, size_t size)` |  |
| `function` | `String expand(String string)` |  |
