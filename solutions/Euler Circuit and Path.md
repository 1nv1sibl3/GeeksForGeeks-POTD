# Euler Circuit and Path

**Difficulty:** Medium

## Approach

- Count the vertices having an odd degree.
- Use DFS to check connectivity, ignoring isolated vertices.
- If all vertices have even degrees, return 2 (Eulerian Circuit).
- If exactly two vertices have odd degrees, return 1 (Eulerian Path).
- Otherwise, return 0.

## Solution

```python
class Solution:
    def isEulerCircuit(self, adj):
        n = len(adj)
        odd = sum(len(edges) % 2 for edges in adj)

        if odd not in (0, 2):
            return 0

        start = next((i for i in range(n) if adj[i]), -1)

        if start == -1:
            return 2

        visited = set([start])
        stack = [start]

        while stack:
            node = stack.pop()

            for v in adj[node]:
                if v not in visited:
                    visited.add(v)
                    stack.append(v)

        for i in range(n):
            if adj[i] and i not in visited:
                return 0

        return 2 if odd == 0 else 1
```

## Complexity

- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V)
