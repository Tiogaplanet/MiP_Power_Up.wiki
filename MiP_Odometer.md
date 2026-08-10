# Class `MiP_Odometer`

Manages MiP's odometer tracking and distance measurement.

## Table of Contents

- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Public Functions

### `read`

**Signature:** `float read()`

**Summary:** Reads the total distance travelled by the MiP.

**Details:**

Queries MiP's wheel encoder ticks and converts the result to centimeters (at 48.5 ticks per centimeter). Performs a verified read with automatic retries on error.

**Returns:** float Accumulated distance in centimeters. Returns 0.0f on communication failure.

---

### `reset`

**Signature:** `void reset()`

**Summary:** Resets the odometer distance counter back to zero.

**Details:**

Sends the reset command to the MiP robot to zero out internal wheel tick registers.

---

## Public Variables

### `MIP_CMD_READ_ODOMETER`

**Signature:** `constexpr uint8_t MIP_CMD_READ_ODOMETER`

**Summary:** MiP protocol command byte to read the accumulated wheel tick odometer count.

---

### `MIP_CMD_RESET_ODOMETER`

**Signature:** `constexpr uint8_t MIP_CMD_RESET_ODOMETER`

**Summary:** MiP protocol command byte to reset the odometer wheel tick counter to zero.

---

