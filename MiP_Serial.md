# Class `MiP_Serial`

Manages low-level UART transport and Out-Of-Band (OOB) event demultiplexing.

## Detailed Description

Handles serial transmission delays, command-response pairing, hex-ASCII parsing, and dispatching asynchronous event notifications received from the MiP robot.

## Table of Contents

- [Public Functions](#public-functions)
- [Public Variables & Constants](#public-variables)

---

## Public Functions

### `rawSend`

**Signature:** `void rawSend(const uint8_t request[], size_t requestLength)`

**Summary:** Sends a raw command buffer to MiP without waiting for a response (fire-and-forget).

**Details:**

Used internally by non-verified commands and higher-level driver methods. Enforces the minimum MIP_REQUEST_DELAY before writing data to the hardware serial port.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `request` | Pointer to the array of command bytes to transmit. |
| `requestLength` | Number of bytes in the request array. |

---

### `rawReceive`

**Signature:** `uint8_t rawReceive(const uint8_t request[], size_t requestLength, uint8_t responseBuffer[], size_t responseBufferSize, size_t &responseLength)`

**Summary:** Sends a raw command and blocks until the expected response is received or times out.

**Details:**

Transmits the request buffer over UART, waits for the corresponding command response byte, converts incoming hex-ASCII payload characters to binary, and populates the response buffer.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `request` | Pointer to the array of command bytes to transmit. |
| `requestLength` | Number of bytes in the request array. |
| `responseBuffer` | Pointer to the buffer where the received response will be stored. |
| `responseBufferSize` | Maximum capacity of the response buffer in bytes. |
| `responseLength` | Receives the actual number of bytes written into responseBuffer. |

**Returns:** uint8_t MIP_ERROR_NONE on success, or MIP_ERROR_TIMEOUT on response timeout.

---

### `processAllResponseData`

**Signature:** `bool processAllResponseData()`

**Summary:** Reads and processes all incoming data available in the hardware serial receive buffer.

**Details:**

Decodes incoming hex-ASCII command pairs. If the command byte matches an expected synchronous response, it populates the response buffer. Otherwise, it treats the data as an Out-Of-Band (OOB) notification and dispatches it to MiP::dispatchEvent().

**Returns:** true if the expected synchronous response was found during buffer processing, false otherwise.

---

## Public Variables

### `MIP_REQUEST_DELAY`

**Signature:** `constexpr uint8_t MIP_REQUEST_DELAY`

**Summary:** Minimum inter-command delay in milliseconds required between consecutive UART transmissions.

---

### `MIP_RESPONSE_TIMEOUT`

**Signature:** `constexpr uint8_t MIP_RESPONSE_TIMEOUT`

**Summary:** Maximum duration in milliseconds to wait for a synchronous command response from MiP.

---

### `MIP_EXPECT_NO_RESPONSE`

**Signature:** `constexpr uint8_t MIP_EXPECT_NO_RESPONSE`

**Summary:** Flag passed to transportSendRequest() indicating no response is expected (fire-and-forget).

---

### `MIP_EXPECT_RESPONSE`

**Signature:** `constexpr uint8_t MIP_EXPECT_RESPONSE`

**Summary:** Flag passed to transportSendRequest() indicating a synchronous response is expected.

---

### `MIP_REQUEST_MAX_LEN`

**Signature:** `constexpr size_t MIP_REQUEST_MAX_LEN`

**Summary:** Maximum buffer size in bytes required to store the longest MiP protocol request.

---

### `MIP_RESPONSE_MAX_LEN`

**Signature:** `constexpr size_t MIP_RESPONSE_MAX_LEN`

**Summary:** Maximum buffer size in bytes required to store the longest MiP protocol response.

---

### `MIP_MAX_RETRIES`

**Signature:** `constexpr uint8_t MIP_MAX_RETRIES`

**Summary:** Maximum number of retry attempts for verified read and write operations.

---

### `MIP_RETRY_WAIT`

**Signature:** `constexpr uint16_t MIP_RETRY_WAIT`

**Summary:** Duration in milliseconds to wait between retry attempts.

---

