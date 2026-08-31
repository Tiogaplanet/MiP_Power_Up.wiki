# Class `MiP`

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Constructors & Destructors

### `MiP`

**Signature:** `MiP()`

---

### `~MiP`

**Signature:** `~MiP()`

---

## Public Functions

### `begin`

**Signature:** `bool begin()`

---

### `end`

**Signature:** `void end()`

---

### `sleep`

**Signature:** `void sleep()`

---

### `isInitialized`

**Signature:** `bool isInitialized() const`

---

### `lastCallResult`

**Signature:** `int8_t lastCallResult() const`

---

### `didLastCallFail`

**Signature:** `bool didLastCallFail() const`

---

### `printLastCallResult`

**Signature:** `void printLastCallResult()`

---

### `getBaudRate`

**Signature:** `uint32_t getBaudRate() const`

---

## Public Variables

### `MIP_ERROR_NONE`

**Signature:** `constexpr uint8_t MIP_ERROR_NONE`

**Summary:** Operation succeeded.

---

### `MIP_ERROR_TIMEOUT`

**Signature:** `constexpr uint8_t MIP_ERROR_TIMEOUT`

**Details:**

Timed out waiting for response.

---

### `MIP_ERROR_NO_EVENT`

**Signature:** `constexpr uint8_t MIP_ERROR_NO_EVENT`

**Details:**

No event has arrived yet.

---

### `MIP_ERROR_BAD_RESPONSE`

**Signature:** `constexpr uint8_t MIP_ERROR_BAD_RESPONSE`

**Details:**

Unexpected response received.

---

### `MIP_ERROR_MAX_RETRIES`

**Signature:** `constexpr uint8_t MIP_ERROR_MAX_RETRIES`

**Details:**

Exceeded maximum retries.

---

### `battery`

**Signature:** `MiP_Battery battery`

---

### `chestLED`

**Signature:** `MiP_ChestLED chestLED`

---

### `clap`

**Signature:** `MiP_Clap clap`

---

### `console`

**Signature:** `MiP_Console console`

---

### `eeprom`

**Signature:** `MiP_EEPROM eeprom`

---

### `gesture`

**Signature:** `MiP_Gesture gesture`

---

### `headLEDs`

**Signature:** `MiP_HeadLEDs headLEDs`

---

### `infrared`

**Signature:** `MiP_Infrared infrared`

---

### `mode`

**Signature:** `MiP_Mode mode`

---

### `motion`

**Signature:** `MiP_Motion motion`

---

### `odometer`

**Signature:** `MiP_Odometer odometer`

---

### `position`

**Signature:** `MiP_Position position`

---

### `radar`

**Signature:** `MiP_Radar radar`

---

### `serial`

**Signature:** `MiP_Serial serial`

---

### `shake`

**Signature:** `MiP_Shake shake`

---

### `sound`

**Signature:** `MiP_Sound sound`

---

### `version`

**Signature:** `MiP_Version version`

---

### `weight`

**Signature:** `MiP_Weight weight`

---

