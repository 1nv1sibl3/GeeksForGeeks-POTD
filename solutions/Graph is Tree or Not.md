# Graph is Tree or Not

**Difficulty:** Medium

## Approach - DFS

An undirected graph is a tree if:
- It contains exactly V - 1 edges.
- All vertices are connected.

Use iterative DFS from vertex 0 to check whether all vertices
are reachable. If both conditions are satisfied, return True.
This also handles self-loops and multiple edges.

## Solution

```python
class Solution:
    def isTree(self, V: int, edges: list[list[int]]) -> bool:
        if len(edges) != V - 1:
            return False

        adj = [[] for _ in range(V)]

        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        visited = {0}
        stack = [0]

        while stack:
            node = stack.pop()

            for neighbour in adj[node]:
                if neighbour not in visited:
                    visited.add(neighbour)
                    stack.append(neighbour)

        return len(visited) == V
```

## Complexity

- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V + E)
