# Minimum Subsets with Distinct

**Difficulty:** Easy | **Platform:** GeeksforGeeks

## Approach
The minimum number of subsets required is equal to the maximum frequency of any element in the array, since duplicate elements must belong to different subsets.

Use `Counter` to calculate element frequencies and return the maximum frequency.

## Solution

```python
from collections import Counter

class Solution:
    def minSubsets(self, arr: list[int]) -> int:
        return max(Counter(arr).values())
```

## Complexity
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)
