# Minimum Spanning Tree (Prim's Algorithm)

**Difficulty:** Medium

## Approach
- Start from vertex 0 with an initial weight of 0.
- Use a min-heap to select the minimum-weight edge.
- Skip already visited vertices to avoid cycles.
- Add the selected edge's weight to the total.
- Repeat until all vertices are visited.

## Solution

```python
import heapq

class Solution:
    def primMST(self, adj: list[list[list[int]]]) -> int:
        visited = [False] * len(adj)
        pq = [(0, 0)]
        total = 0

        while pq:
            weight, node = heapq.heappop(pq)

            if visited[node]:
                continue

            visited[node] = True
            total += weight

            for v, w in adj[node]:
                if not visited[v]:
                    heapq.heappush(pq, (w, v))

        return total
```

## Complexity
- **Time Complexity:** O(E log E)
- **Space Complexity:** O(V + E)

Where V is the number of vertices and E is the number of edges.
