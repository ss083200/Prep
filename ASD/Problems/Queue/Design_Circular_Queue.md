# Design Circular Queue — LC #622

**Pattern:** Array-based Queue  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #622](https://leetcode.com/problems/design-circular-queue/)

---

## 🔑 Hook
> "Fixed-size array with front and rear pointers. rear = (front + count) % capacity. Use count to distinguish full vs empty."

---

## Optimal — Array with Count — O(1) all ops

```cpp
class MyCircularQueue {
    vector<int> data;
    int front, count, capacity;
    
public:
    MyCircularQueue(int k) : data(k), front(0), count(0), capacity(k) {}
    
    bool enQueue(int value) {
        if (isFull()) return false;
        data[(front + count) % capacity] = value;
        count++;
        return true;
    }
    
    bool deQueue() {
        if (isEmpty()) return false;
        front = (front + 1) % capacity;
        count--;
        return true;
    }
    
    int Front() { return isEmpty() ? -1 : data[front]; }
    
    int Rear() { return isEmpty() ? -1 : data[(front + count - 1) % capacity]; }
    
    bool isEmpty() { return count == 0; }
    
    bool isFull() { return count == capacity; }
};
```

| Time | Space |
|------|-------|
| O(1) all operations | O(K) |

## Related Patterns
- [Stack and Queue](../../Patterns/07_Stack_Monotonic.md)
