# Minimum Height Roots

**Difficulty:** Medium  
**Topic:** Graph, BFS, Topological Sort

## Approach

The roots that produce the minimum height are the center nodes of the tree.

- Calculate the degree of every vertex.
- Add all leaf nodes (degree 1) to a queue.
- Remove leaf nodes layer by layer and update the degrees of their neighbours.
- Continue until at most two vertices remain.
- Return the remaining vertices as the answer.

## Solution

```python
from collections import deque

class Solution:
    def minHeightRoot(self, adj: list[list[int]]) -> list[int]:
        n = len(adj)

        if n <= 2:
            return list(range(n))

        degree = [len(node) for node in adj]
        q = deque(i for i in range(n) if degree[i] == 1)

        remaining = n

        while remaining > 2:
            size = len(q)
            remaining -= size

            for _ in range(size):
                node = q.popleft()

                for neighbour in adj[node]:
                    degree[neighbour] -= 1

                    if degree[neighbour] == 1:
                        q.append(neighbour)

        return list(q)
```

## Complexity

- **Time Complexity:** O(V)
- **Space Complexity:** O(V)

Each vertex and edge is processed at most a constant number of times.
