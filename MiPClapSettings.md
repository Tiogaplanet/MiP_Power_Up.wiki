# Class `MiPClapSettings`

Current clap detection settings.

## Detailed Description

Stores the current clap detection status (enabled or disabled) along with the minimum delay threshold configured between clap reports.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiPClapSettings`

**Signature:** `MiPClapSettings()`

**Summary:** Constructs a new MiPClapSettings object and initializes default values.

**Details:**

Automatically invokes clear() to reset state.

---

## Public Functions

### `clear`

**Signature:** `void clear()`

**Summary:** Resets settings to default (disabled, 0ms delay).

---

## Public Variables

### `enabled`

**Signature:** `MiPClapEnabled enabled`

**Summary:** Current clap detection status.

---

### `delay`

**Signature:** `uint16_t delay`

**Summary:** Minimum delay in milliseconds between clap reports.

---

