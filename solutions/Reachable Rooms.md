# Reachable Rooms

**Difficulty:** Hard  
**Platform:** GeeksforGeeks

## Approach
- Construct the original and reversed directed graphs.
- Find a candidate room using DFS on the reversed graph.
- Verify whether every room can reach the candidate.
- Count all rooms in the candidate's strongly connected component.

## Complexity
- Time: `O(V + E)`
- Space: `O(V + E)`

## Solution

```python
class Solution:
    def reachableRooms(self, n: int, gates: list[list[int]]) -> int:
        adj = [[] for _ in range(n)]
        rev = [[] for _ in range(n)]

        for u, v in gates:
            adj[u - 1].append(v - 1)
            rev[v - 1].append(u - 1)

        def dfs(start, graph, visited):
            stack = [start]
            visited.add(start)

            while stack:
                u = stack.pop()
                for v in graph[u]:
                    if v not in visited:
                        visited.add(v)
                        stack.append(v)

        visited = set()
        candidate = 0

        for i in range(n):
            if i not in visited:
                dfs(i, rev, visited)
                candidate = i

        visited = set()
        dfs(candidate, rev, visited)

        if len(visited) != n:
            return 0

        visited = set()
        dfs(candidate, adj, visited)

        return len(visited)
```
