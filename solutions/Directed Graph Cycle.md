# Directed Graph Cycle

**Difficulty:** Medium  
**Platform:** GeeksforGeeks

## Problem Statement

Given a directed graph represented by an adjacency list, determine whether it contains a cycle. Return `True` if a cycle exists, otherwise return `False`.

## Approach - Kahn's Algorithm (BFS)

1. Calculate the indegree of every vertex.
2. Add all vertices with zero indegree to a queue.
3. Process each vertex and decrease the indegree of its neighbours.
4. Add neighbours with zero indegree to the queue.
5. If the number of processed vertices is less than the total number of vertices, a cycle exists.

## Solution

```python
from collections import deque

class Solution:
    def isCyclic(self, adj: list[list[int]]) -> bool:
        V = len(adj)
        indegree = [0] * V

        for u in range(V):
            for v in adj[u]:
                indegree[v] += 1

        q = deque(i for i in range(V) if indegree[i] == 0)
        count = 0

        while q:
            u = q.popleft()
            count += 1

            for v in adj[u]:
                indegree[v] -= 1
                if indegree[v] == 0:
                    q.append(v)

        return count != V
```

## Complexity Analysis

- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V)

Where V is the number of vertices and E is the number of edges.
