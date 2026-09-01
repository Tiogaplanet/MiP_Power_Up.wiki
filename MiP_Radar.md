# Class `MiP_Radar`

Manages MiP's IR proximity radar sensor.

## Table of Contents

- [Public Functions](#public-functions)

---

## Public Functions

### `enable`

**Signature:** `void enable()`

**Summary:** Enables continuous radar proximity detection.

**Details:**

When enabled, MiP will actively scan for objects and send Out-Of-Band (OOB) notifications over UART whenever the distance category changes.

---

### `disable`

**Signature:** `void disable()`

**Summary:** Disables continuous radar proximity detection.

**Details:**

Stops MiP from scanning and sending background OOB radar notifications.

---

### `isEnabled`

**Signature:** `bool isEnabled()`

**Summary:** Checks if continuous radar detection is currently enabled.

**Returns:** true if enabled, false otherwise.

---

### `read`

**Signature:** `MiPRadar read()`

**Summary:** Reads the last cached radar event from the background queue.

**Details:**

Returns the most recent radar detection event received from MiP. This relies on enable() having been called previously. Once read, the cached event is cleared until a new one arrives.

**Returns:** MiPRadar The detected distance category, or MIP_RADAR_INVALID if no new event exists.

---

### `ping`

**Signature:** `MiPRadar ping()`

**Summary:** Performs a one-shot radar ping to get the current distance instantly.

**Details:**

Undocumented command (0x0B). Forces an immediate IR proximity query and blocks until MiP returns the current distance category. This allows you to check the radar distance without enabling continuous background polling.

**Returns:** MiPRadar The detected distance category, or MIP_RADAR_INVALID on communication failure.

---

