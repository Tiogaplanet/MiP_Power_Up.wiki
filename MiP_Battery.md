# Class `MiP_Battery`

Manages MiP's battery monitoring.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)

---

## Constructors & Destructors

### `MiP_Battery`

**Signature:** `MiP_Battery(MiP &mip)`

**Summary:** Constructs the battery manager.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `mip` | A reference to the main MiP object to access core services. |

---

## Public Functions

### `readVoltage`

**Signature:** `float readVoltage()`

**Summary:** Reads the current battery voltage of the MiP robot.

**Details:**

Reads the most recent cached value of MiP's battery voltage.

**Returns:** Battery voltage, typically 4.0V (low) to 6.4V (full).

---

