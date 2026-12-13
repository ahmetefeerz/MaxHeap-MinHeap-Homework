# Max-Heap and Min-Heap in Java

Generic, array-based binary heap implementations written for a data structures course.

## Overview

| File | Contents |
|---|---|
| `MaxHeapInterface.java`, `MinHeapInterface.java` | Heap ADT: `add`, `removeMax`/`removeMin`, `getMax`/`getMin`, `isEmpty`, `getSize`, `clear` |
| `MaxHeap.java`, `MinHeap.java` | Implementations for any `T extends Comparable<T>` |
| `Test.java` | Driver that inserts sample values and removes them in priority order |

## Implementation notes

- **1-indexed array:** the root is at index 1, the children of `i` are at `2i` and `2i + 1`, and its parent is at `i / 2`.
- **`add`:** appends the value and sifts it up, O(log n).
- **`removeMax` / `removeMin`:** moves the last element to the root and sifts it down, O(log n). Returns `null` on an empty heap.
- **Resizing:** `add` doubles the backing array when it is full, so amortized insertion stays O(log n).
- **Building from a list:** the `List<T>` constructor copies the elements and heapifies bottom-up from `size / 2` down to 1, which is O(n) rather than O(n log n) for repeated inserts.

## Running

```bash
javac *.java
java Test
```

Expected output: the heap size, the largest entry, then the entries removed in descending order.

## Notes

- The backing array starts at 50 slots and doubles when full (index 0 stays unused).
- `Test.java` exercises only the max-heap.

## License

[EPL-2.0](LICENSE)
