# Class `CircularQueue`

A lightweight circular queue (ring buffer) template.

## Detailed Description

Overwrites oldest data when the queue is full. Primarily used to buffer asynchronous events from the MiP robot.


ElementType


Type of elements stored in the queue. 




Size


Maximum number of elements the queue can hold.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `function` | `CircularQueue()` |  |
| `function` | `void clear()` |  |
| `function` | `bool isEmpty()` |  |
| `function` | `uint8_t available()` |  |
| `function` | `void push(const ElementType &element)` |  |
| `function` | `bool pop(ElementType &element)` |  |
