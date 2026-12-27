# Lexicographically Largest Bitonic Sequence

**Difficulty:** Easy  
**Platform:** GeeksforGeeks

## Approach
- Check if constructing a bitonic sequence of length `n` is possible.
- Use `r` as the peak element.
- Minimize the increasing part to maximize the starting element.
- Append the remaining elements in strictly decreasing order.
- Return `[-1]` if construction is impossible.

## Solution

```python
class Solution:
    def bitonicArray(self, n: int, l: int, r: int) -> list[int]:
        if n > 2 * (r - l) + 1:
            return [-1]

        inc = max(2, n - (r - l))
        dec = n - inc

        return list(range(r - inc + 1, r + 1)) + list(range(r - 1, r - dec - 1, -1))
```

## Complexity
- Time Complexity: `O(n)`
- Auxiliary Space: `O(n)`