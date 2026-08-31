# Class `MiP_Odometer`

Manages MiP's odometer tracking and distance measurement.

## Table of Contents

- [Public Functions](#public-functions)

---

## Public Functions

### `read`

**Signature:** `float read()`

**Summary:** Reads MiP's total distance travelled.

**Details:**

Queries MiP's wheel encoder ticks and converts the result to centimeters (at 48.5 ticks per centimeter). Performs a verified read with automatic retries on error.

**Returns:** float Accumulated distance in centimeters. Returns 0.0f on communication failure.

---

### `reset`

**Signature:** `void reset()`

**Summary:** Resets the odometer distance counter back to zero.

**Details:**

Sends the reset command, then reads the odometer back and verifies that the reported distance is essentially zero. Retries on failure.

---

### `readEncoders`

**Signature:** `void readEncoders(uint16_t &leftTicks, uint16_t &rightTicks)`

**Summary:** Reads MiP's raw left and right wheel encoder tick counts.

**Details:**

Undocumented command queries individual wheel encoder registers (command 0x87) over UART. Useful for custom dead-reckoning, differential steering, or turn tracking. Performs a verified read with automatic retries on communication error.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `leftTicks` | Receives raw tick count for the left wheel encoder (16-bit). |
| `rightTicks` | Receives raw tick count for the right wheel encoder (16-bit). |

---

### `resetEncoders`

**Signature:** `void resetEncoders()`

**Summary:** Undocumented command resets MiP's raw left and right wheel encoder tick counters to zero.

**Details:**

Sends command 0x88 over UART to zero out individual wheel encoder registers.

---

