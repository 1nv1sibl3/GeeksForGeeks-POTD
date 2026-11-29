# Minimum Edges Between Two Vertices

## Approach
Used Breadth-First Search (BFS) to find the shortest path
between two vertices in an undirected graph.

- Start BFS from vertex `u` with distance `0`.
- Traverse unvisited neighbours and increment the distance.
- Return the distance when vertex `v` is reached.
- Return `-1` if no path exists.

## Solution

```python
from collections import deque

class Solution:
    def minEdges(self, adj: list[list[int]], u: int, v: int) -> int:
        q = deque([(u, 0)])
        visited = {u}

        while q:
            node, dist = q.popleft()

            if node == v:
                return dist

            for neighbour in adj[node]:
                if neighbour not in visited:
                    visited.add(neighbour)
                    q.append((neighbour, dist + 1))

        return -1
```

## Complexity
- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V)

Where V is the number of vertices and E is the number of edges.
