# Longest Equal Subarray with K Increments

**Difficulty:** Medium

## Approach

- Use a sliding window and maintain its sum.
- Use a monotonic deque to track the maximum element.
- Calculate the required increments using:
  `max_element * window_size - window_sum`
- Shrink the window whenever the required increments exceed `k`.
- Keep track of the maximum valid window length.

## Solution

```python
from collections import deque

class Solution:
    def longestEqualK(self, arr: list[int], k: int) -> int:
        q = deque()
        left = total = ans = 0

        for right in range(len(arr)):
            total += arr[right]

            while q and arr[q[-1]] <= arr[right]:
                q.pop()

            q.append(right)

            while arr[q[0]] * (right - left + 1) - total > k:
                total -= arr[left]

                if q[0] == left:
                    q.popleft()

                left += 1

            ans = max(ans, right - left + 1)

        return ans
```

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)
