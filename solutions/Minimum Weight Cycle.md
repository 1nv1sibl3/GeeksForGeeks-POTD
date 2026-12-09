# Minimum Weight Cycle

## Approach
Used a modified Floyd-Warshall algorithm to find the
minimum weight cycle in an undirected weighted graph.

Before updating shortest paths through vertex `k`,
check for cycles formed using vertices `i`, `j` and `k`.

## Solution

```python
class Solution:
    def findMinCycle(self, adj: list[list[list[int]]]) -> int:
        n = len(adj)
        inf = float('inf')
        graph = [[inf] * n for _ in range(n)]

        for u in range(n):
            for v, w in adj[u]:
                graph[u][v] = min(graph[u][v], w)

        dist = [row[:] for row in graph]

        for i in range(n):
            dist[i][i] = 0

        ans = inf

        for k in range(n):
            for i in range(k):
                for j in range(i + 1, k):
                    ans = min(ans, dist[i][j] + graph[i][k] + graph[k][j])

            for i in range(n):
                for j in range(n):
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

        return ans
```

## Complexity
- Time: `O(V³)`
- Space: `O(V²)`
