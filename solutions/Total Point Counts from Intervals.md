# Total Point Counts from Intervals

**Difficulty:** Easy  
**Platform:** GeeksforGeeks

## Approach

Used a difference array to perform range updates efficiently.
Added the count at index `l` and subtracted it at `r + 1`.
Finally, calculated the prefix sum to obtain the total count at each point.

## Solution

```python
class Solution:
    def pointCounts(self, n: int, intervals: list[list[int]]) -> list[int]:
        arr = [0] * (n + 1)

        for l, r, count in intervals:
            arr[l] += count
            arr[r + 1] -= count

        for i in range(1, n):
            arr[i] += arr[i - 1]

        return arr[:n]
```

## Complexity

- Time Complexity: `O(n + m)`
- Space Complexity: `O(n)`

Where `m` is the number of intervals.
