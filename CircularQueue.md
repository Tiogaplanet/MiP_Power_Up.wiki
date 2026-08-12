# Class `CircularQueue`

A lightweight circular queue (ring buffer) template.

## Detailed Description

Overwrites oldest data when the queue is full. Primarily used to buffer asynchronous events from the MiP robot.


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

---

## Public Functions

### `clear`

**Signature:** `void clear()`

---

### `isEmpty`

**Signature:** `bool isEmpty()`

---

### `available`

**Signature:** `uint8_t available()`

---

### `push`

**Signature:** `void push(const ElementType &element)`

---

### `pop`

**Signature:** `bool pop(ElementType &element)`

---

