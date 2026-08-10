# Class `CircularQueue`

A lightweight circular queue (ring buffer) template.

## Detailed Description

Overwrites oldest data when the queue is full. Primarily used to buffer asynchronous events from the MiP robot.


ElementType


Type of elements stored in the queue. 




Size


Maximum number of elements the queue can hold.

## Public Members & Functions

### m_elements

**Signature:** `ElementType m_elements[Size]`

---

### m_count

**Signature:** `uint8_t m_count`

---

### m_readIndex

**Signature:** `uint8_t m_readIndex`

---

### m_writeIndex

**Signature:** `uint8_t m_writeIndex`

---

### CircularQueue

**Signature:** `CircularQueue()`

---

### clear

**Signature:** `void clear()`

---

### isEmpty

**Signature:** `bool isEmpty()`

---

### available

**Signature:** `uint8_t available()`

---

### push

**Signature:** `void push(const ElementType &element)`

---

### pop

**Signature:** `bool pop(ElementType &element)`

---

### advanceWriteIndex

**Signature:** `void advanceWriteIndex()`

---

### advanceReadIndex

**Signature:** `void advanceReadIndex()`

---

