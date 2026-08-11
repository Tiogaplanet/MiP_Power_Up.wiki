# Class `MiPStatus`

MiP's current stance position and battery voltage.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiPStatus`

**Signature:** `MiPStatus()`

**Summary:** Constructs a new MiPStatus object and resets values to default.

---

## Public Functions

### `clear`

**Signature:** `void clear()`

**Summary:** Resets battery voltage to 0.0V and position to default stance.

---

## Public Variables

### `battery`

**Signature:** `float battery`

**Summary:** Cached battery voltage in Volts (4.0V - 6.4V).

---

### `position`

**Signature:** `MiPPosition position`

**Summary:** Cached physical orientation stance.

---

