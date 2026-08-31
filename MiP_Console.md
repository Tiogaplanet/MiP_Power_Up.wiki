# Class `MiP_Console`

Manages serial output to the PC console across multiple architectures.

## Detailed Description

Inherits from the Arduino Print class, providing access to standard print(), println(), and formatting functions. Automatically handles hardware UART multiplexing on AVR targets and routes to appropriate debug serial ports on ESP8266/ESP32 targets.

## Table of Contents

- [Public Functions](#public-functions)

---

## Public Functions

### `write`

**Signature:** `size_t write(uint8_t byte) override`

**Summary:** Writes a single byte to the PC console.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `byte` | The byte to send to the console. |

**Returns:** size_t Number of bytes written (1 on success).

---

### `write`

**Signature:** `size_t write(const uint8_t *buffer, size_t size) override`

**Summary:** Writes a buffer of bytes to the PC console.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `buffer` | Pointer to the array of bytes to send. |
| `size` | Number of bytes to send. |

**Returns:** size_t Number of bytes successfully written.

---

