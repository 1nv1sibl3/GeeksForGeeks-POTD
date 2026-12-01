# Undirected Graph Cycle

**Difficulty:** Medium  
**Platform:** GeeksforGeeks

## Approach (BFS)

- Maintain a visited array to track visited vertices.
- Traverse each connected component using BFS.
- Store each node along with its parent.
- If an adjacent node is already visited and is not the parent, a cycle exists.
- Return `False` if no cycle is found.

## Solution

```python
from collections import deque

class Solution:
    def isCycle(self, adj: list) -> bool:
        visited = [False] * len(adj)

        for i in range(len(adj)):
            if visited[i]:
                continue

            queue = deque([(i, -1)])
            visited[i] = True

            while queue:
                node, parent = queue.popleft()

                for nei in adj[node]:
                    if not visited[nei]:
                        visited[nei] = True
                        queue.append((nei, node))
                    elif nei != parent:
                        return True

        return False
```

## Complexity

- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V)

Where V is the number of vertices and E is the number of edges.
