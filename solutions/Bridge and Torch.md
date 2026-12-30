# Bridge and Torch

**Difficulty:** Medium  
**Platform:** GeeksforGeeks  
**Approach:** Greedy + Sorting  
**Date:** 30-12-2026

## Approach

First, sort the array according to crossing times.

For every two slowest remaining people, compare two strategies:

- Use the two fastest people to transfer the torch.
  Cost: `a + 2*b + z`
- Use only the fastest person to transfer the torch.
  Cost: `2*a + y + z`

Choose the strategy with the minimum cost and repeat until
three or fewer people remain.

Handle the remaining people separately and return the total time.

## Solution

```python
class Solution:
    def minTime(self, times: list[int]) -> int:
        times.sort()
        n = len(times)
        ans = 0

        while n > 3:
            a = times[0]
            b = times[1]
            y = times[n - 2]
            z = times[n - 1]

            ans += min(a + 2 * b + z, 2 * a + y + z)
            n -= 2

        if n == 3:
            ans += times[0] + times[1] + times[2]
        elif n == 2:
            ans += times[1]
        else:
            ans += times[0]

        return ans
```

## Complexity

- Time Complexity: `O(n log n)` due to sorting.
- Auxiliary Space: `O(n)` due to Python's built-in sorting.
- Space excluding sorting: `O(1)`.
