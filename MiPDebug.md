# Class `MiPDebug`

## Table of Contents

- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Public Functions

### `begin`

**Signature:** `void begin(String hostname, uint8_t startingDebugLevel=VERBOSE)`

---

### `stop`

**Signature:** `void stop()`

---

### `handle`

**Signature:** `void handle()`

---

### `setSerialEnabled`

**Signature:** `void setSerialEnabled(bool enable)`

---

### `setResetCmdEnabled`

**Signature:** `void setResetCmdEnabled(bool enable)`

---

### `setHelpProjectsCmds`

**Signature:** `void setHelpProjectsCmds(String help)`

---

### `setCallBackProjectCmds`

**Signature:** `void setCallBackProjectCmds(void(*callback)())`

---

### `getLastCommand`

**Signature:** `String getLastCommand()`

---

### `clearLastCommand`

**Signature:** `void clearLastCommand()`

---

### `showTime`

**Signature:** `void showTime(bool show)`

---

### `showProfiler`

**Signature:** `void showProfiler(bool show, uint32_t minTime=0)`

---

### `showDebugLevel`

**Signature:** `void showDebugLevel(bool show)`

---

### `showColors`

**Signature:** `void showColors(bool show)`

---

### `autoProfilerLevel`

**Signature:** `void autoProfilerLevel(uint32_t millisElapsed)`

---

### `setFilter`

**Signature:** `void setFilter(String filter)`

---

### `setNoFilter`

**Signature:** `void setNoFilter()`

---

### `isActive`

**Signature:** `bool isActive(uint8_t debugLevel=DEBUG)`

---

### `write`

**Signature:** `size_t write(uint8_t)`

---

### `write`

**Signature:** `size_t write(const uint8_t *buffer, size_t size)`

---

### `expand`

**Signature:** `String expand(String string)`

---

## Public Variables

### `PROFILER`

**Signature:** `const uint8_t PROFILER`

---

### `VERBOSE`

**Signature:** `const uint8_t VERBOSE`

---

### `DEBUG`

**Signature:** `const uint8_t DEBUG`

---

### `INFO`

**Signature:** `const uint8_t INFO`

---

### `WARNING`

**Signature:** `const uint8_t WARNING`

---

### `ERROR`

**Signature:** `const uint8_t ERROR`

---

### `ANY`

**Signature:** `const uint8_t ANY`

---

