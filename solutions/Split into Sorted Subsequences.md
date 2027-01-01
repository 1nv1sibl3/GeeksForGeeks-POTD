# Split into Sorted Subsequences

**Difficulty:** Medium

## Approach

Used a greedy approach with binary search to maintain the 
last elements of strictly decreasing subsequences.

For every element, find the smallest element in `tails` 
that is strictly greater than it using `bisect_right()`.

If found, replace it with the current element. Otherwise, 
create a new subsequence.

The final size of `tails` gives the minimum number of 
strictly decreasing subsequences required.

## Solution

```python
from bisect import bisect_right

class Solution:
    def minDecreasingSub(self, arr):
        tails = []

        for x in arr:
            i = bisect_right(tails, x)

            if i == len(tails):
                tails.append(x)
            else:
                tails[i] = x

        return len(tails)
```

## Complexity

- Time Complexity: O(n log n)
- Space Complexity: O(n)
