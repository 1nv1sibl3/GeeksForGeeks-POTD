# M-Coloring Problem

**Approach:** Backtracking

Try assigning each vertex a color from `1` to `m`. Before assigning a color, check whether any adjacent vertex already has that color. If no valid color is available, backtrack and try another combination.

**Python Solution:**

```py
class Solution:
    def graphColoring(self, adj, m):
        V = len(adj)
        color = [0] * V

        def isSafe(node, c):
            for neighbor in adj[node]:
                if color[neighbor] == c:
                    return False
            return True

        def solve(node):
            if node == V:
                return True

            for c in range(1, m + 1):
                if isSafe(node, c):
                    color[node] = c

                    if solve(node + 1):
                        return True

                    color[node] = 0

            return False

        return solve(0)
```

**Complexity Analysis:**

- **Time Complexity:** \\(O(m^V \times V)\\) — explores possible color assignments, checking adjacent vertices.
- **Space Complexity:** \\(O(V)\\) — color array and recursion stack.

**Key Concept:** Backtracking explores valid color assignments and reverses a choice whenever it leads to a dead end.
