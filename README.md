# Reverse First K Elements of a Queue (C++)

##  Problem Statement
Given a queue of integers and a number `k`, reverse the **first `k` elements** of the queue while keeping the remaining elements in the **same order**.

---

##  Approach
This solution uses:
- **Queue** (FIFO) to store elements
- **Stack** (LIFO) to reverse the first `k` elements

### Steps:
1. Remove the first `k` elements from the queue and push them into a stack  
2. Pop elements from the stack and push them back into the queue  
3. Move the remaining elements to the back to preserve their order  

---

##  Example

### Input
