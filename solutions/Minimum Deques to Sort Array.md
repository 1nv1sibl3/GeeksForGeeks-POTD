# Minimum Deques to Sort Array

**Difficulty:** Medium | **Platform:** GeeksforGeeks

## Approach
- Store the original index of each element and sort the array.
- Traverse the elements in sorted order.
- Within a valid deque, original indices must first decrease and then increase.
- Whenever the indices start decreasing after an increasing sequence, start a new deque.

## Solution

```python
class Solution:
    def minDeques(self, arr: list[int]) -> int:
        indices = sorted(range(len(arr)), key=lambda i: arr[i])
        count = 1
        increasing = False

        for i in range(1, len(indices)):
            if indices[i] > indices[i - 1]:
                increasing = True
            elif increasing:
                count += 1
                increasing = False

        return count
```

## Complexity
- **Time:** O(n log n)
- **Space:** O(n)
