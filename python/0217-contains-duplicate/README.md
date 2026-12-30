# 217. Contains Duplicate
## Problem
Given an integer array `nums`, return `true` if any value appears **at least twice** in the array, and return `false` if every element is distinct.

**Example 1:**
- Input: `nums = [1,2,3,1]`
- Output: `true`

**Example 2:**
- Input: `nums = [1,2,3,4]`
- Output: `false`

## How I Solved It
I used a `set` called `seen` to keep track of every number I've already looked at. Think of it like standing at a door with an empty checklist—as each number walks in:

- If it's **already** in `seen`, I know it's a duplicate and return `True` right away.
- Otherwise, I add it to `seen` and move on to the next number.
- If I finish the whole list without finding any repeats, I return `False`.

Checking a `set` is instant on average, so I only need to loop through the list once (`O(n)` time).

## Solution (Python 3)

```python
class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        seen = set()

        for num in nums:
            if num in seen:
                return True
            seen.add(num)

        return False