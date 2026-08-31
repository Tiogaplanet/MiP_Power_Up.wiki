# Class `MiP_Serial`

Manages low-level UART transport and OOB event demuxing for MiP.

## Table of Contents

- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Public Functions

### `rawSend`

**Signature:** `void rawSend(const uint8_t request[], size_t requestLength)`

**Summary:** Sends a raw command to MiP without waiting for a response (fire-and-forget).

**Parameters:**

| Parameter | Description |
|:---|:---|
| `request` | Buffer containing the raw byte array command to send to MiP. |
| `requestLength` | Number of bytes in the request buffer. |

---

### `rawReceive`

**Signature:** `uint8_t rawReceive(const uint8_t request[], size_t requestLength, uint8_t responseBuffer[], size_t responseBufferSize, size_t &responseLength)`

**Summary:** Sends a raw command to MiP and blocks until the expected response is received or times out.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `request` | Buffer containing the raw byte command. |
| `requestLength` | Number of bytes in the request buffer. |
| `responseBuffer` | Buffer where received response data from MiP will be written. |
| `responseBufferSize` | Maximum capacity of the response buffer. |
| `responseLength` | Reference receiving the actual number of response bytes written. |

**Returns:** uint8_t Status code (returns MIP_ERROR_NONE on success).

---

### `processAllResponseData`

**Signature:** `bool processAllResponseData()`

**Summary:** Processes all incoming UART data from MiP in the serial receive buffer.

**Details:**

Parses incoming hex-ASCII character pairs into binary payload bytes, matching expected command responses or routing out-of-band events (e.g., radar, clap, gesture) to MiP.

**Returns:** true if an expected command response was successfully found and processed.

---

## Public Variables

### `MIP_MAX_RETRIES`

**Signature:** `constexpr uint8_t MIP_MAX_RETRIES`

**Summary:** Maximum number of retry attempts for verified command operations.

---

### `MIP_RETRY_WAIT`

**Signature:** `constexpr uint16_t MIP_RETRY_WAIT`

**Summary:** Delay in milliseconds to pause between command retries.

---

