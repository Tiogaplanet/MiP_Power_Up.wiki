# Class `MiP_Debug`

Telnet and Serial debug server for real-time remote diagnostics.

## Detailed Description

The MiP_Debug class inherits from Arduino's Print class, enabling full support for standard output formatting methods (print, println, printf, write). It acts as a lightweight TCP Telnet server running on port 23 that streams log output wirelessly to connected Telnet terminals.

Key Features:

Multi-Level Filtering: Filters output dynamically by severity (PROFILER, VERBOSE, DEBUG, INFO, WARNING, ERROR).
Interactive Terminal Commands: Allows changing logging levels, viewing free heap, switching CPU clock speeds (80/160 MHz), or resetting the controller remotely over Telnet.
Performance Profiling: Tracks execution time delta (in milliseconds) between log messages to identify slow code blocks or blocking loops.
Dual Output Mode: Can route log output simultaneously over WiFi Telnet and Hardware Serial (Serial1).




Typical Usage Example:
```
#include<MiP_Power_Up_-_D1_mini.h>
#include<MPU_Debug.h>

MiP_Debugdebug;

voidsetup(){
//ConnecttoWiFifirst,thenstartdebugserver
WiFi.begin("SSID","PASSWORD");
while(WiFi.status()!=WL_CONNECTED){delay(500);}

debug.begin("MiP-DebugTerminal",MiP_Debug::INFO);
debug.setResetCmdEnabled(true);
mDebugI("SystemstartedsuccessfullyonIP:%s\n",WiFi.localIP().toString().c_str());
}

voidloop(){
debug.handle();//Mustbecalledfrequentlyinloop()toprocessTelnetconnections
mDebugD("Loopexecutionactive...\n");
delay(1000);
}```

## Table of Contents

- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Public Functions

### `begin`

**Signature:** `void begin(const String &hostname, uint8_t startingDebugLevel=VERBOSE)`

**Summary:** Initializes and starts the Telnet debug server.

**Details:**

Binds the TCP Telnet server to port 23, configures internal socket transmit buffers, sets the device broadcast hostname, and establishes the initial minimum severity threshold.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `hostname` | Broadcast hostname string displayed in the Telnet welcome header. |
| `startingDebugLevel` | Minimum active severity threshold required for messages to print (default: VERBOSE). |

---

### `stop`

**Signature:** `void stop()`

**Summary:** Stops the Telnet debug server and closes all active client connections.

**Details:**

Disconnects any currently attached Telnet terminal client and shuts down the background TCP server listener socket.

---

### `handle`

**Signature:** `void handle()`

**Summary:** Maintains Telnet network sessions and processes incoming terminal commands.

**Details:**

Handles incoming client connection requests, monitors client inactivity timeouts, parses interactive Telnet terminal commands (e.g., ?, v, d, i, w, e, m, reset, cpu160), and flushes buffered transmit packets over the network.

---

### `setSerialEnabled`

**Signature:** `void setSerialEnabled(bool enable)`

**Summary:** Enables or disables echoing debug output to Hardware Serial (Serial1).

**Details:**

When enabled, log output is printed simultaneously to the Telnet network terminal and Hardware Serial (Serial1). When disabled, output routes to Telnet clients only.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `enable` | Set to true to mirror log output to Serial; false for Telnet only. |

---

### `setResetCmdEnabled`

**Signature:** `void setResetCmdEnabled(bool enable)`

**Summary:** Configures whether Telnet clients can remotely reboot the controller.

**Details:**

Controls whether issuing the reset command in a connected Telnet terminal triggers an immediate hardware restart (ESP.restart()).

**Parameters:**

| Parameter | Description |
|:---|:---|
| `enable` | Set to true to allow remote reboot commands; false to disallow (default). |

---

### `setHelpProjectsCmds`

**Signature:** `void setHelpProjectsCmds(const String &help)`

**Summary:** Registers custom help documentation for sketch-specific Telnet commands.

**Details:**

Defines custom project command help descriptions displayed when a user types ? or help in the Telnet terminal.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `help` | Formatting string detailing project-specific commands and descriptions. |

---

### `setCallBackProjectCmds`

**Signature:** `void setCallBackProjectCmds(void(*callback)())`

**Summary:** Registers a callback function to handle custom sketch/project Telnet commands.

**Details:**

Registers a user-defined function executed when an unrecognized command string is received from a connected Telnet client. Use getLastCommand() inside the callback to inspect the received command.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `callback` | Function pointer to a void functionName() callback. |

---

### `getLastCommand`

**Signature:** `String getLastCommand() const`

**Summary:** Retrieves the last command string received from the connected Telnet client.

**Returns:** String containing the raw command string typed by the user.

---

### `clearLastCommand`

**Signature:** `void clearLastCommand()`

**Summary:** Clears the internal last-command buffer string.

**Details:**

Resets the stored command buffer to an empty string. Recommended after handling a custom command in a callback.

---

### `showTime`

**Signature:** `void showTime(bool show)`

**Summary:** Toggles prepending timestamp prefixes to log lines.

**Details:**

When enabled, prepends (t:XXXXms) containing the current millis() timestamp to the start of each log line.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `show` | Set to true to prepend timestamps; false to omit. |

---

### `showProfiler`

**Signature:** `void showProfiler(bool show, uint32_t minTime=0)`

**Summary:** Configures execution profiler timing prefixes between log messages.

**Details:**

When enabled, measures and prepends the elapsed time delta (p:^XXXXms) between consecutive log calls, making it easy to identify blocking operations or slow code sections.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `show` | Set to true to display profiler time deltas; false to omit. |
| `minTime` | Minimum elapsed duration in milliseconds required to trigger profiler display (default: 0). |

---

### `showDebugLevel`

**Signature:** `void showDebugLevel(bool show)`

**Summary:** Toggles prepending severity level indicators to log outputs.

**Details:**

When enabled, prepends severity tags ((v), (d), (i), (w), (e)) to each log line.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `show` | Set to true to show level tags (default); false to omit. |

---

### `showColors`

**Signature:** `void showColors(bool show)`

**Summary:** Configures ANSI color formatting in Telnet terminals.

**Details:**

Prepends ANSI color escape codes to highlight log tags based on severity (e.g., Red background for ERROR, Yellow for WARNING, Green for DEBUG).

**Parameters:**

| Parameter | Description |
|:---|:---|
| `show` | Set to true to enable ANSI terminal colors; false for plain text. |

---

### `autoProfilerLevel`

**Signature:** `void autoProfilerLevel(uint32_t millisElapsed)`

**Summary:** Sets an automatic threshold to temporarily switch to PROFILER mode if loop time exceeds a limit.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `millisElapsed` | Threshold duration in milliseconds between handle() calls that triggers PROFILER mode. |

---

### `setFilter`

**Signature:** `void setFilter(const String &filter)`

**Summary:** Filters log outputs to lines containing a specific substring.

**Details:**

Applies a case-insensitive text filter. Only log lines containing the specified filter string will be printed to active debug outputs.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `filter` | Substring filter text to match. |

---

### `setNoFilter`

**Signature:** `void setNoFilter()`

**Summary:** Disables any active text filter string.

**Details:**

Removes the filter applied by setFilter(), allowing all messages meeting the severity threshold to print.

---

### `isActive`

**Signature:** `bool isActive(uint8_t debugLevel=DEBUG)`

**Summary:** Evaluates whether logging is active for a given severity level.

**Details:**

Evaluates if debugLevel meets or exceeds the current minimum severity threshold AND at least one output destination (Telnet client or Hardware Serial) is connected/enabled.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `debugLevel` | Target severity level to test (default: DEBUG). |

**Returns:** true if output will be printed for the specified level; false if suppressed.

---

### `write`

**Signature:** `size_t write(uint8_t byte) override`

**Summary:** Writes a single character byte to active debug outputs.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `byte` | Character byte to output. |

**Returns:** size_t Number of bytes written (1 on success).

---

### `write`

**Signature:** `size_t write(const uint8_t *buffer, size_t size) override`

**Summary:** Writes a character array buffer to active debug outputs.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `buffer` | Pointer to character array buffer. |
| `size` | Number of bytes in buffer to write. |

**Returns:** size_t Number of bytes successfully written.

---

### `expand`

**Signature:** `String expand(const String &string)`

**Summary:** Utility function to expand carriage return and line feed control characters into visible string literals.

**Details:**

Converts raw \r and \n characters into literal "\r" and "\n" text representations for clean terminal display.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `string` | Input string containing raw control characters. |

**Returns:** String with expanded control character representations.

---

## Public Variables

### `PROFILER`

**Signature:** `constexpr uint8_t PROFILER`

**Summary:** Profiler mode: records execution timing between consecutive log calls.

---

### `VERBOSE`

**Signature:** `constexpr uint8_t VERBOSE`

**Summary:** Verbose level: outputs all granular diagnostic messages.

---

### `DEBUG`

**Signature:** `constexpr uint8_t DEBUG`

**Summary:** Debug level: outputs standard debugging statements.

---

### `INFO`

**Signature:** `constexpr uint8_t INFO`

**Summary:** Info level: outputs general status and informational messages.

---

### `WARNING`

**Signature:** `constexpr uint8_t WARNING`

**Summary:** Warning level: outputs non-fatal warnings and unexpected states.

---

### `ERROR`

**Signature:** `constexpr uint8_t ERROR`

**Summary:** Error level: outputs critical error reports only.

---

### `ANY`

**Signature:** `constexpr uint8_t ANY`

**Summary:** Any level: forces output unconditionally regardless of active threshold.

---

### `TELNET_PORT`

**Signature:** `constexpr uint16_t TELNET_PORT`

**Summary:** Default TCP port used by the Telnet debug server (Port 23).

---

