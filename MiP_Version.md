# Class `MiP_Version`

Manages reading the MiP robot's hardware and software versions.

## Public Members & Functions

### MIP_CMD_GET_SOFTWARE_VERSION

**Signature:** `constexpr uint8_t MIP_CMD_GET_SOFTWARE_VERSION`

MiP protocol command bytes used by the version tracking subsystem.

**Details:**

These values are placed in the first byte of requests sent to the MiP (and appear in the corresponding responses). See the official MiP BLE Protocol for the complete list.

---

### MIP_CMD_GET_HARDWARE_INFO

**Signature:** `constexpr uint8_t MIP_CMD_GET_HARDWARE_INFO`

---

### MiP_Version

**Signature:** `MiP_Version(MiP &mip)`

Constructs the Version manager.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `mip` | A reference to the main MiP object for core services. |

---

### readSoftware

**Signature:** `void readSoftware(MiPSoftwareVersion &software)`

Reads the MiP's software version information.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `software` | Reference to a struct to be filled with version data. |

---

### readHardware

**Signature:** `void readHardware(MiPHardwareInfo &hardware)`

Reads the MiP's hardware information.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `hardware` | Reference to a struct to be filled with hardware data. |

---

### readMPUString

**Signature:** `const char * readMPUString() const`

Returns the semver string of this Arduino library (e.g. "2.0.1").

---

### readMPUNumber

**Signature:** `uint32_t readMPUNumber() const`

Returns the encoded integer version number (e.g. 20001 for 2.0.1).

---

