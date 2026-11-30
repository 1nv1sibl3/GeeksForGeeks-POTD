# Count Paths Between Two Vertices

**Difficulty:** Medium

## Approach

Use Topological Sorting (Kahn's Algorithm) with Dynamic Programming.

- Calculate the in-degree of every vertex.
- Initialize `dp[u] = 1`, representing the starting vertex.
- Traverse the graph in topological order.
- For every edge `x -> y`, update `dp[y] = (dp[y] + dp[x]) % MOD`.
- Return `dp[v]`, which stores the total number of distinct paths.

## Solution

```python
from collections import deque

class Solution:
    def countPaths(self, adj: list[list[int]], u: int, v: int) -> int:
        MOD = 10**9 + 7
        n = len(adj)
        indegree = [0] * n
        dp = [0] * n

        for neighbors in adj:
            for node in neighbors:
                indegree[node] += 1

        q = deque(i for i in range(n) if indegree[i] == 0)
        dp[u] = 1

        while q:
            x = q.popleft()

            for y in adj[x]:
                dp[y] = (dp[y] + dp[x]) % MOD
                indegree[y] -= 1

                if indegree[y] == 0:
                    q.append(y)

        return dp[v]
```

## Complexity Analysis

- **Time Complexity:** `O(V + E)`
- **Space Complexity:** `O(V)`

Where `V` is the number of vertices and `E` is the number of edges.
