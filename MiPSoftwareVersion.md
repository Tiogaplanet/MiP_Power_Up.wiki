# Class `MiPSoftwareVersion`

Stores MiP's firmware build release date and unique version numbers.

## Detailed Description

Encapsulates the 4-digit build year, 2-digit month, 2-digit day, and internal unique version identifier returned by MiP's software version query.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiPSoftwareVersion`

**Signature:** `MiPSoftwareVersion()`

**Summary:** Constructs a new MiPSoftwareVersion instance.

**Details:**

Automatically calls clear() to set all version fields to zero.

---

## Public Functions

### `clear`

**Signature:** `void clear()`

**Summary:** Resets all software version fields to zero.

---

## Public Variables

### `year`

**Signature:** `uint16_t year`

**Summary:** Firmware build year (e.g. 2014).

---

### `month`

**Signature:** `uint8_t month`

**Summary:** Firmware build month (1-12).

---

### `day`

**Signature:** `uint8_t day`

**Summary:** Firmware build day (1-31).

---

### `uniqueVersion`

**Signature:** `uint8_t uniqueVersion`

**Summary:** Internal unique version/revision number.

---

