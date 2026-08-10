# Class `mip_detail::CircularQueue`

A lightweight circular queue (ring buffer) template for internal library use.

## Detailed Description

Overwrites oldest data when the queue is full. Primarily used to buffer asynchronous events from the MiP robot.


ElementType


Type of elements stored in the queue. 




Size


Maximum number of elements the queue can hold.

## Table of Contents

- [Public Functions](#public-functions)

---

## Public Functions

### `CircularQueue`

**Signature:** `CircularQueue()`

**Summary:** Constructs a new CircularQueue object and initializes internal state.

---

### `clear`

**Signature:** `void clear()`

**Summary:** Clears all elements from the queue.

---

### `isEmpty`

**Signature:** `bool isEmpty() const`

**Summary:** Checks whether the queue contains no elements.

**Returns:** true if the queue is empty (count is 0), false otherwise.

---

### `available`

**Signature:** `uint8_t available() const`

**Summary:** Returns the number of unread elements currently stored in the queue.

**Returns:** uint8_t Number of available elements (0 to Size).

---

### `push`

**Signature:** `void push(const ElementType &element)`

**Summary:** Pushes a new element into the back of the queue.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `element` | Reference to the element value to store in the queue. |

---

### `pop`

**Signature:** `bool pop(ElementType &element)`

**Summary:** Pops and retrieves the oldest element from the front of the queue.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `element` | Reference to a variable where the popped element value will be stored. |

**Returns:** true if an element was successfully popped, false if the queue was empty.

---

