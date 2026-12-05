# Count Strongly Connected Components

## Approach
- Perform DFS and store vertices in order of their finishing time.
- Reverse all edges of the graph.
- Perform DFS on the reversed graph in reverse finishing order.
- Each new DFS traversal represents one strongly connected component.

## Complexity
- Time Complexity: `O(V + E)`
- Space Complexity: `O(V + E)`

## Solution
```python
import sys
sys.setrecursionlimit(10**6)

class Solution:
    def countSCC(self, adj):
        n = len(adj)
        visited = [False] * n
        stack = []

        def dfs(u):
            visited[u] = True
            for v in adj[u]:
                if not visited[v]:
                    dfs(v)
            stack.append(u)

        for i in range(n):
            if not visited[i]:
                dfs(i)

        rev = [[] for _ in range(n)]
        for u in range(n):
            for v in adj[u]:
                rev[v].append(u)

        visited = [False] * n

        def dfs2(u):
            visited[u] = True
            for v in rev[u]:
                if not visited[v]:
                    dfs2(v)

        count = 0
        while stack:
            u = stack.pop()
            if not visited[u]:
                dfs2(u)
                count += 1

        return count
```
