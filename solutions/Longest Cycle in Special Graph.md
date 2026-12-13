# Longest Cycle in Special Graph

**Difficulty:** Hard  
**Platform:** GeeksforGeeks

## Approach
- Traverse each unvisited vertex and assign it a timestamp.
- If a vertex is revisited in the same traversal, a cycle exists.
- Calculate the cycle length using the difference between timestamps.
- Return the maximum cycle length or `-1` if no cycle exists.

## Solution

```python
class Solution:
    def longestCycle(self, adj: list[list[int]]) -> int:
        n = len(adj)
        visited = [0] * n
        ans = -1
        time = 1

        for i in range(n):
            if visited[i]:
                continue

            start = time
            node = i

            while node != -1 and not visited[node]:
                visited[node] = time
                time += 1
                node = adj[node][0] if adj[node] else -1

            if node != -1 and visited[node] >= start:
                ans = max(ans, time - visited[node])

        return ans
```

## Complexity
- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(N)`
