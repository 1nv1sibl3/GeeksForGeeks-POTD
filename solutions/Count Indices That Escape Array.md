# Count Indices That Escape Array

**Difficulty:** Medium

## Approach

Use graph traversal with state tracking to determine whether
each index eventually escapes the array or enters a cycle.

Maintain four states for each index:
- `0` - Unvisited
- `1` - Currently visiting
- `2` - Good index
- `3` - Bad index

Follow the jumps until an index goes outside the array,
reaches an already processed index, or forms a cycle.
Mark all indices in the current path accordingly.

## Solution

```python
class Solution:
    def goodIndices(self, arr):
        n = len(arr)
        state = [0] * n
        count = 0

        for i in range(n):
            if state[i] != 0:
                continue

            path = []
            j = i

            while 0 <= j < n and state[j] == 0:
                state[j] = 1
                path.append(j)
                j += arr[j]

            good = j < 0 or j >= n or state[j] == 2

            for k in path:
                state[k] = 2 if good else 3
                if good:
                    count += 1

        return count
```

## Complexity

- **Time Complexity:** O(N)
- **Space Complexity:** O(N)
