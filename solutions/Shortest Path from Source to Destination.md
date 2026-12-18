# Shortest Path from Source to Destination

**Difficulty:** Medium  
**Platform:** GeeksforGeeks  
**Language:** Python  
**Topics:** Graph, Dijkstra's Algorithm, Greedy, Priority Queue

## Problem Statement

Given an undirected weighted graph with vertices numbered from 1 to V, find the shortest path between the given source and destination vertices.

If multiple shortest paths exist with the same total weight, return the lexicographically smallest path.

If no path exists, return `[-1]`.

## Examples

### Example 1

**Input:**
- src = 1
- dest = 5

**Output:**
```text
[1, 4, 3, 5]
```

The shortest path has a total weight of 5.

### Example 2

**Input:**
- src = 1
- dest = 6

**Output:**
```text
[1, 2, 4, 6]
```

Among the shortest paths with equal weights, the lexicographically smallest path is returned.

## Approach

1. Run Dijkstra's algorithm from the destination vertex.
2. Calculate the minimum distance of every vertex from the destination.
3. If the source is unreachable, return `[-1]`.
4. Starting from the source, select the smallest neighbouring vertex satisfying:

   `dist[u] = weight(u, v) + dist[v]`

5. Repeat until the destination is reached.

Since all edge weights are positive, the remaining distance strictly decreases at every step. Selecting the smallest valid neighbour ensures that the resulting shortest path is lexicographically smallest.

## Solution

```python
import heapq

class Solution:
    def shortestPath(self, adj: list[list[list[int]]], src: int, dest: int) -> list[int]:
        n = len(adj)
        dist = [float('inf')] * (n + 1)
        dist[dest] = 0

        pq = [(0, dest)]

        while pq:
            d, u = heapq.heappop(pq)

            if d > dist[u]:
                continue

            for v, w in adj[u - 1]:
                if d + w < dist[v]:
                    dist[v] = d + w
                    heapq.heappush(pq, (dist[v], v))

        if dist[src] == float('inf'):
            return [-1]

        path = [src]
        curr = src

        while curr != dest:
            next_node = min(
                v for v, w in adj[curr - 1]
                if dist[curr] == w + dist[v]
            )

            path.append(next_node)
            curr = next_node

        return path
```

## Complexity Analysis

- **Time Complexity:** O(V + E log(E + 1))
- **Auxiliary Space Complexity:** O(V + E)

Where V is the number of vertices and E is the number of edges.

For simple graphs, the time complexity is commonly expressed as O((V + E) log V).

## Key Takeaways

- Dijkstra's algorithm efficiently handles positive-weighted graphs.
- Running Dijkstra from the destination simplifies path reconstruction.
- Greedy selection ensures the lexicographically smallest shortest path.
- Storing complete paths in the priority queue is unnecessary.
