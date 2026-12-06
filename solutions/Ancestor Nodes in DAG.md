# Ancestor Nodes in DAG

**Difficulty:** Medium  
**Platform:** GeeksforGeeks

## Approach

- Calculate the indegree of each vertex.
- Perform topological sorting using Kahn's Algorithm.
- For every edge `u → v`, add `u` and all its ancestors to the ancestor set of `v`.
- Return the sorted ancestor sets for all vertices.

## Solution

```python
from collections import deque

class Solution:
    def findAncestors(self, adj: list[list[int]]) -> list[list[int]]:
        n = len(adj)
        indegree = [0] * n
        ancestors = [set() for _ in range(n)]

        for u in range(n):
            for v in adj[u]:
                indegree[v] += 1

        q = deque(i for i in range(n) if indegree[i] == 0)

        while q:
            u = q.popleft()

            for v in adj[u]:
                ancestors[v].add(u)
                ancestors[v].update(ancestors[u])

                indegree[v] -= 1
                if indegree[v] == 0:
                    q.append(v)

        return [sorted(a) for a in ancestors]
```

## Complexity Analysis

- **Time Complexity:** O(V + E × V + V² log V)
- **Space Complexity:** O(V²)

Where `V` is the number of vertices and `E` is the number of edges.
