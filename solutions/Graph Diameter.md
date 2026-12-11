# Graph Diameter

**Difficulty:** Medium

## Approach

Since the graph is connected and contains no cycles, it is a tree.

- Perform BFS from vertex 0 to find the farthest vertex.
- Perform another BFS from that vertex.
- The maximum distance obtained is the diameter of the graph.

## Solution

```python
from collections import deque

class Solution:
    def diameter(self, adj: list) -> int:
        def bfs(start):
            q = deque([(start, 0)])
            visited = {start}

            while q:
                node, dist = q.popleft()

                for v in adj[node]:
                    if v not in visited:
                        visited.add(v)
                        q.append((v, dist + 1))

            return node, dist

        farthest, _ = bfs(0)
        _, diameter = bfs(farthest)

        return diameter
```

## Complexity

- Time Complexity: O(V)
- Space Complexity: O(V)

Two BFS traversals are performed, each visiting every
vertex once.
