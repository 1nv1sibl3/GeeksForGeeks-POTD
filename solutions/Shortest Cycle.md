# Shortest Cycle

**Difficulty:** Hard

## Approach
- Perform BFS from every vertex.
- Maintain distance and parent arrays to track visited vertices.
- If an already visited neighbour is not the parent,
  calculate the cycle length using `dist[u] + dist[v] + 1`.
- Keep track of the minimum cycle length.
- Return 3 immediately if a triangle is found.
- Return -1 if no cycle exists.

```py
from collections import deque

class Solution:
    def shortCycle(self, adj: list[list[int]]) -> int:
        n = len(adj)
        ans = float('inf')

        for start in range(n):
            dist = [-1] * n
            parent = [-1] * n
            dist[start] = 0
            q = deque([start])

            while q:
                u = q.popleft()

                for v in adj[u]:
                    if dist[v] == -1:
                        dist[v] = dist[u] + 1
                        parent[v] = u
                        q.append(v)
                    elif parent[u] != v:
                        ans = min(ans, dist[u] + dist[v] + 1)

            if ans == 3:
                return 3

        return ans if ans != float('inf') else -1
```

## Complexity
- Time Complexity: O(V × (V + E))
- Space Complexity: O(V)
