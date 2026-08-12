# Class `MiPChestLED`

Chest LED color and flash timing configuration.

## Detailed Description

Encapsulates the 8-bit RGB color intensities (Red, Green, Blue) and flash timing intervals (onTime and offTime in milliseconds) for MiP's chest LED.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiPChestLED`

**Signature:** `MiPChestLED()`

**Summary:** Constructs a new MiPChestLED configuration object.

**Details:**

Automatically calls clear() to set all color intensity values and flash timing durations to zero (LED off).

---

## Public Functions

### `clear`

**Signature:** `void clear()`

**Summary:** Resets all RGB channel intensities and flash timing durations to zero.

---

## Public Variables

### `onTime`

**Signature:** `uint16_t onTime`

**Summary:** Flash ON duration in milliseconds.

---

### `offTime`

**Signature:** `uint16_t offTime`

**Summary:** Flash OFF duration in milliseconds.

---

### `red`

**Signature:** `uint8_t red`

**Summary:** Red channel intensity (0-255).

---

### `green`

**Signature:** `uint8_t green`

**Summary:** Green channel intensity (0-255).

---

### `blue`

**Signature:** `uint8_t blue`

**Details:**

Blue channel intensity (0-255; hardware truncates lower 2 bits).

---

