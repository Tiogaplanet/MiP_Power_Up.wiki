# Class `MiP_Mode`

Manages MiP's modes.

## Public Members & Functions

### MIP_CMD_SET_GAME_MODE

**Signature:** `constexpr uint8_t MIP_CMD_SET_GAME_MODE`

MiP protocol command bytes used by the mode subsystem.

**Details:**

These values are placed in the first byte of requests sent to the MiP (and appear in the corresponding responses). See the official MiP BLE Protocol for the complete list.

---

### MIP_CMD_GET_GAME_MODE

**Signature:** `constexpr uint8_t MIP_CMD_GET_GAME_MODE`

---

### MiP_Mode

**Signature:** `MiP_Mode(MiP &mip)`

Constructs the mode manager.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `mip` | A reference to the main MiP object to access core services. |

---

### enableApp

**Signature:** `void enableApp()`

Switches MiP into App Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### enableCage

**Signature:** `void enableCage()`

Switches MiP into Cage Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### enableDance

**Signature:** `void enableDance()`

Switches MiP into Dance Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### enableStack

**Signature:** `void enableStack()`

Switches MiP into Stack Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### enableTrick

**Signature:** `void enableTrick()`

Switches MiP into Trick Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### enableRoam

**Signature:** `void enableRoam()`

Switches MiP into Roam Mode.

**Details:**

Verified operation (command sent + state read back with retry).

---

### isAppEnabled

**Signature:** `bool isAppEnabled()`

Checks if App Mode is currently active.

**Returns:** true if in App Mode.

---

### isCageEnabled

**Signature:** `bool isCageEnabled()`

Checks if Cage Mode is currently active.

**Returns:** true if in Cage Mode.

---

### isDanceEnabled

**Signature:** `bool isDanceEnabled()`

Checks if Dance Mode is currently active.

**Returns:** true if in Dance Mode.

---

### isStackEnabled

**Signature:** `bool isStackEnabled()`

Checks if Stack Mode is currently active.

**Returns:** true if in Stack Mode.

---

### isTrickEnabled

**Signature:** `bool isTrickEnabled()`

Checks if Trick Mode is currently active.

**Returns:** true if in Trick Mode.

---

### isRoamEnabled

**Signature:** `bool isRoamEnabled()`

Checks if Roam Mode is currently active.

**Returns:** true if in Roam Mode.

---

