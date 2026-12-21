# Original Array from Prefix Sums

**Difficulty:** Easy

## Approach

The first element of the original array is the same as
the first element of the prefix sum array.

For every remaining element, subtract the previous prefix
sum from the current prefix sum.

- `arr[0] = presum[0]`
- `arr[i] = presum[i] - presum[i - 1]`

## Solution

```python
class Solution:
    def decodeArray(self, presum: list[int]) -> list[int]:
        arr = [presum[0]]

        for i in range(1, len(presum)):
            arr.append(presum[i] - presum[i - 1])

        return arr
```

## Complexity

- **Time Complexity:** O(N)
- **Space Complexity:** O(N) for the output array
- **Auxiliary Space:** O(1)
