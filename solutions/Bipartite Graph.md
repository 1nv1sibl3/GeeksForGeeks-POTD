## **Bipartite Graph**

**Approach:** BFS + Graph Coloring

Color each vertex with either `0` or `1`. Every adjacent vertex must have the opposite color. If two adjacent vertices have the same color, the graph is not bipartite. Handles disconnected components as well.

**Python Solution:**

```py
class Solution:
    def isBipartite(self, adj: list[list[int]]) -> bool:
        n = len(adj)
        color = [-1] * n

        from collections import deque

        for i in range(n):
            if color[i] == -1:
                q = deque([i])
                color[i] = 0

                while q:
                    node = q.popleft()

                    for nei in adj[node]:
                        if color[nei] == -1:
                            color[nei] = 1 - color[node]
                            q.append(nei)
                        elif color[nei] == color[node]:
                            return False

        return True
```

**Complexity:**

- Time: `O(V + E)`
- Space: `O(V)`

**Key Concept:** A graph is bipartite if and only if it contains no odd-length cycle.
