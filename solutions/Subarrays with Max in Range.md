# Subarrays with Max in Range

**Difficulty:** Medium  
**Platform:** GeeksforGeeks  
**Language:** Python  
**Date:** 02-01-2027

## Problem Statement

Given an integer array `arr[]` and two integers `l` and `r`,
find the number of contiguous subarrays whose maximum
element lies in the range [l, r] (inclusive).

## Approach

Instead of generating every possible subarray, I used
a single traversal of the array.

I maintained two variables:

- `last_invalid`: Index of the last element greater than r.
- `last_valid`: Index of the last element within [l, r].

Any element greater than r makes a subarray invalid.
Every valid subarray must contain at least one element
within the given range and no element greater than r.

For each index, the number of valid subarrays ending
at that position is:

`max(0, last_valid - last_invalid)`

Adding these values throughout the traversal gives
the required answer.

## Code

```python
class Solution:
    def countSubarrays(self, arr: list[int], l: int, r: int) -> int:
        ans = 0
        last_invalid = -1
        last_valid = -1

        for i in range(len(arr)):
            if arr[i] > r:
                last_invalid = i

            if l <= arr[i] <= r:
                last_valid = i

            ans += max(0, last_valid - last_invalid)

        return ans
```

## Example

Input:
```
arr = [3, 1, 6, 4]
l = 3
r = 6
```

Output:
```
9
```

## Dry Run

| Index | Element | Last Invalid | Last Valid | Count | Total |
|-------|---------|--------------|------------|-------|-------|
| 0     | 3       | -1           | 0          | 1     | 1     |
| 1     | 1       | -1           | 0          | 1     | 2     |
| 2     | 6       | -1           | 2          | 3     | 5     |
| 3     | 4       | -1           | 3          | 4     | 9     |

Final Answer: 9

## Complexity Analysis

- Time Complexity: O(n)
- Auxiliary Space Complexity: O(1)

The array is traversed only once, and no additional
data structures are required.
