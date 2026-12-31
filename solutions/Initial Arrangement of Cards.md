# Initial Arrangement of Cards

**Difficulty:** Medium  
**Approach:** Deque (Reverse Simulation)

## Approach

Instead of finding the arrangement directly, we simulate the process in reverse.

- Iterate from `n` to `1`.
- Insert the current card at the front of the deque.
- Reverse the rotations by moving cards from the back to the front.
- Return the final arrangement as a list.

## Solution

```python
from collections import deque

class Solution:
    def rotation(self, n: int) -> list[int]:
        dq = deque()

        for k in range(n, 0, -1):
            dq.appendleft(k)
            dq.rotate(k % len(dq))

        return list(dq)
```

## Complexity Analysis

- **Time Complexity:** O(n²) worst case
- **Space Complexity:** O(n)

## Example

**Input:** `n = 4`  
**Output:** `[2, 1, 4, 3]`
