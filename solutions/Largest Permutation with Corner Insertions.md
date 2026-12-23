# Largest Permutation with Corner Insertions

**Difficulty:** Easy  
**Platform:** GeeksforGeeks

## Approach

Use a greedy approach with a deque to construct the
lexicographically largest permutation.

- Traverse the array from left to right.
- If the deque is empty or the current element is greater
  than or equal to the first element, insert it at the front.
- Otherwise, insert it at the back.
- Return the deque as a list.

## Solution

```python
from collections import deque

class Solution:
    def largestPermutation(self, arr: list[int]) -> list[int]:
        res = deque()

        for x in arr:
            if not res or x >= res[0]:
                res.appendleft(x)
            else:
                res.append(x)

        return list(res)
```

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)
