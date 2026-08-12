# Class `MiP_Weight`

Manages reading weight data measured by MiP.

## Table of Contents

- [Public Functions](#public-functions)

---

## Public Functions

### `read`

**Signature:** `int8_t read()`

**Summary:** Reads the current weight on MiP's weight sensor.

**Details:**

Uses cached weight data from a recent Out-Of-Band status event if available; otherwise performs a direct query with automatic retries on communication error.

**Returns:** int8_t Current payload weight in grams (signed), or 0 on error.

---

