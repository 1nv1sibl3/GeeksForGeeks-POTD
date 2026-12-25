# Nth Term of Product Sequence

**Difficulty:** Medium

## Approach – Sliding Window

Instead of calculating the product of the previous `k` terms repeatedly, maintain a sliding window product.

- Calculate the product of the first `k` elements.
- Use the current product as the next term.
- Remove the oldest element using its modular inverse.
- Multiply the product by the newly generated term.
- Repeat until the nth term is reached.

## Solution

```python
from collections import deque

class Solution:
    def findNthTerm(self, n: int, arr: list[int]) -> int:
        MOD = 10**9 + 7
        k = len(arr)
        window = deque(arr)
        prod = 1

        for x in arr:
            prod = (prod * x) % MOD

        for i in range(k, n + 1):
            curr = prod
            old = window.popleft()

            prod = (prod * pow(old, MOD - 2, MOD)) % MOD
            prod = (prod * curr) % MOD

            window.append(curr)

        return curr
```

## Complexity

- **Time Complexity:** O(k + (n - k + 1) log MOD)
- **Space Complexity:** O(k)

## Key Concept

Modular division is performed using Fermat's Little Theorem:

`a / b ≡ a × b^(MOD - 2) (mod MOD)`

Since MOD is prime and all initial elements are positive and smaller
than MOD, their modular inverses always exist.
