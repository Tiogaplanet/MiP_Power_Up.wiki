# Class `CircularQueue`

A lightweight circular queue (ring buffer) template.

## Detailed Description

Overwrites oldest data when the queue is full. Primarily used to buffer asynchronous events from MiP.


ElementType


Type of elements stored in the queue. 




Size


Maximum number of elements the queue can hold.

## Table of Contents

- [Constructors & Destructors](#constructors--destructors)
- [Public Functions](#public-functions)

---

## Constructors & Destructors

### `CircularQueue`

**Signature:** `CircularQueue()`

**Summary:** Constructs a new CircularQueue object and initializes internal state.

**Details:**

Calls clear() to reset read/write indices and set element count to zero.

---

## Public Functions

### `clear`

**Signature:** `void clear()`

**Summary:** Clears all elements from the queue.

**Details:**

Resets the element count and read/write indices to zero. Existing data in the internal array is logically invalidated but not overwritten.

---

### `isEmpty`

**Signature:** `bool isEmpty()`

**Summary:** Checks whether the queue contains no elements.

**Returns:** true if the queue is empty (count is 0), false otherwise.

---

### `available`

**Signature:** `uint8_t available()`

**Summary:** Returns the number of unread elements currently stored in the queue.

**Returns:** uint8_t Number of available elements (0 to Size).

---

### `push`

**Signature:** `void push(const ElementType &element)`

**Summary:** Pushes a new element into the back of the queue.

**Details:**

If the queue is full (count equals Size), the oldest element at the front of the queue is overwritten, and the read index is advanced to discard it.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `element` | Reference to the element value to store in the queue. |

---

### `pop`

**Signature:** `bool pop(ElementType &element)`

**Summary:** Pops and retrieves the oldest element from the front of the queue.

**Details:**

Removes the oldest element if available, copies it into element, advances the read index, and decrements the internal element count.

**Parameters:**

| Parameter | Description |
|:---|:---|
| `element` | Reference to a variable where the popped element value will be stored. |

**Returns:** true if an element was successfully popped, false if the queue was empty.

---

