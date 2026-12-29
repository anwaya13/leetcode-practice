# 2. Add Two Numbers

**Difficulty:** Medium  
**Language:** Python  
**Code File:** [solution.py](./solution.py)

## Problem
You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

**Example 1:**
- Input: `l1 = [2,4,3]`, `l2 = [5,6,4]`
- Output: `[7,0,8]`
- Explanation: `342 + 465 = 807`

**Example 2:**
- Input: `l1 = [0]`, `l2 = [0]`
- Output: `[0]`

**Example 3:**
- Input: `l1 = [9,9,9,9,9,9,9]`, `l2 = [9,9,9,9]`
- Output: `[8,9,9,9,0,0,0,1]`

## How I Solved It
Since the numbers are already in reverse order, I just added them the same way we do on paper—starting from the ones place and moving forward.

- I used a fake starting node (`dummy`) just to make building the new list easier.
- At each step, I add the digits from both lists plus any leftover `carry` from the previous step. If one list runs out of numbers early, I just treat it as `0`.
- The last digit of that sum (`total % 10`) goes into the new list, and the rest (`total // 10`) becomes the new `carry`.
- I keep going until both lists are done and there's no `carry` left (this catches cases like `99 + 1 = 100` where you need an extra digit at the end).
- Finally, I return everything after the fake starting node.

## Solution (Python 3)

```python
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0)
        curr = dummy
        carry = 0

        while l1 or l2 or carry:
            v1 = l1.val if l1 else 0
            v2 = l2.val if l2 else 0

            total = v1 + v2 + carry
            carry = total // 10
            curr.next = ListNode(total % 10)

            curr = curr.next
            if l1:
                l1 = l1.next
            if l2:
                l2 = l2.next

        return dummy.next