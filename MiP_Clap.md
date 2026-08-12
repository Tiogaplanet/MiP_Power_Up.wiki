# Class `MiP_Clap`

Manages MiP's clap detection system.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiP_Clap`

**Signature:** `MiP_Clap(MiP &mip)`

**Summary:** Constructs the Clap system manager.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `mip` | A reference to the main MiP object to access core services. |

---

## Public Functions

### `processEvent`

**Signature:** `void processEvent(uint8_t clapCode)`

---

### `enableEvents`

**Signature:** `void enableEvents()`

**Summary:** Enables clap event reporting from the MiP robot.

**Details:**

This verified method sends the enable command and reads back settings to confirm success. It retries on failure.

---

### `disableEvents`

**Signature:** `void disableEvents()`

**Summary:** Disables clap event reporting from the MiP robot.

**Details:**

This verified method sends the disable command and reads back settings to confirm success. It retries on failure.

---

### `areEventsEnabled`

**Signature:** `bool areEventsEnabled()`

**Summary:** Checks if clap event reporting is currently enabled.

**Returns:** true if enabled, false otherwise.

---

### `availableEvents`

**Signature:** `uint8_t availableEvents()`

**Summary:** Returns the number of unread clap events in the queue.

**Details:**

Processes any pending serial data first to update the queue.

**Returns:** Number of available clap events.

---

### `readEvent`

**Signature:** `uint8_t readEvent()`

**Summary:** Reads the next available clap event from the queue.

**Details:**

Processes pending serial data first. If no event is available, sets last error to MIP_ERROR_NO_EVENT.

**Returns:** The clap event code, or 0 if none available.

---

### `readDelay`

**Signature:** `uint16_t readDelay()`

**Summary:** Reads the current clap delay setting.

**Returns:** The delay in milliseconds between clap events. Returns 0 on error.

---

### `writeDelay`

**Signature:** `void writeDelay(uint16_t delay)`

**Summary:** Sets the minimum delay between clap events.

**Details:**

Verified method: sends the new delay and confirms by reading back the settings. Retries automatically on mismatch or error.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `delay` | Delay in milliseconds between allowed clap reports. |

---

## Public Variables

### `MIP_CMD_ENABLE_CLAP`

**Signature:** `constexpr uint8_t MIP_CMD_ENABLE_CLAP`

**Summary:** MiP protocol command bytes used by the clap detection subsystem.

**Details:**

These values are placed in the first byte of requests sent to the MiP (and appear in the corresponding responses). See the official MiP BLE Protocol for the complete list.

---

### `MIP_CMD_CLAP_RESPONSE`

**Signature:** `constexpr uint8_t MIP_CMD_CLAP_RESPONSE`

---

### `MIP_CMD_SET_CLAP_DELAY`

**Signature:** `constexpr uint8_t MIP_CMD_SET_CLAP_DELAY`

---

### `MIP_CMD_GET_CLAP_SETTINGS`

**Signature:** `constexpr uint8_t MIP_CMD_GET_CLAP_SETTINGS`

---

