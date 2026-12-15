# Level of Node

**Difficulty:** Medium

## Approach
- Use BFS starting from vertex 0 with level 0.
- Maintain a visited array to avoid revisiting nodes.
- Increment the level while visiting adjacent nodes.
- Return the level when vertex x is found, otherwise return -1.

## Solution

```python
from collections import deque

class Solution:
    def nodeLevel(self, adj: list[list[int]], x: int) -> int:
        visited = [False] * len(adj)
        queue = deque([(0, 0)])
        visited[0] = True

        while queue:
            node, level = queue.popleft()

            if node == x:
                return level

            for neighbour in adj[node]:
                if not visited[neighbour]:
                    visited[neighbour] = True
                    queue.append((neighbour, level + 1))

        return -1
```

## Complexity
- Time Complexity: `O(V + E)`
- Space Complexity: `O(V)`
