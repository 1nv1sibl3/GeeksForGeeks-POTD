# Longest Common Substring

**Difficulty:** Medium

## Approach
Use Dynamic Programming (DP) to find the longest common contiguous substring.
If two characters match, extend the previous substring length; otherwise, reset it to 0.
Store only the current and previous DP rows to optimize space.

## Solution

```python
class Solution:
    def longCommSubstr(self, s1: str, s2: str) -> int:
        if len(s1) < len(s2):
            s1, s2 = s2, s1

        n = len(s2)
        dp = [0] * (n + 1)
        ans = 0

        for a in s1:
            curr = [0] * (n + 1)

            for j in range(1, n + 1):
                if a == s2[j - 1]:
                    curr[j] = dp[j - 1] + 1
                    ans = max(ans, curr[j])

            dp = curr

        return ans
```

## Complexity
- **Time:** O(n × m)
- **Space:** O(min(n, m))
