# Sum of Subarray Ranges

**Platform:** GeeksforGeeks  
**Difficulty:** Medium  
**Language:** Python  
**Topic:** Arrays, Monotonic Stack

## Problem

Find the sum of the differences between the maximum and minimum elements of all possible non-empty subarrays.

## Approach

Instead of generating every subarray, I used a monotonic stack to calculate the contribution of each element as a maximum and minimum.

For each element, its contribution is calculated using the number of possible subarray boundaries on its left and right.

The final answer is obtained by subtracting the sum of minimum contributions from the sum of maximum contributions.

## Example

Input: `[1, 2, 3]`

Output: `4`

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)
