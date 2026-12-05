### Pattern Notes: 

#### How the Pattern Works

The Boyer–Moore Voting technique finds a majority element in a single linear pass by pairing off and cancelling out elements of different values using two state variables:

1. **`candidate`:** Tracks the element currently holding the net lead.
    
2. **`count`:** Tracks the net balance of occurrences for the current `candidate` after local cancellations.
    

When scanning elements one by one:

- If `count == 0`, there is no active candidate, so the current element becomes the new `candidate` with `count = 1`.
    
- If the current element equals `candidate`, `count` increments by `1`.
    
- If the current element differs from `candidate`, `count` decrements by `1` (cancelling one occurrence against one occurrence of `candidate`).
    

Because every cancellation removes one vote for `candidate` and one vote against it, any element appearing strictly more than half the time cannot be completely eliminated and finishes with `count >= 1` and `candidate` equal to the majority value.

#### When It Can Be Used

- Finding an element that appears **strictly more than `n // 2` times** in an array or stream.
    
- Stream or memory-constrained environments where storing frequency counts in a hash map ($O(n)$ space) or sorting ($O(n \log n)$ time) is undesirable.
    
- Generalized to finding elements appearing more than `n // k` times by tracking up to `k - 1` candidate/count pairs.
    

#### What to Look For in Problems (Trigger Clues)

- A **strict majority threshold** such as **more than half (`> n // 2`)** of the elements.
    
- Constraints requiring **$O(n)$ time** and **$O(1)$ extra space**.
    
- A guarantee that a majority element exists (or an explicit follow-up verification pass if existence is not guaranteed).

#### Problems
1. [169.Majority_Element](../problems/169.Majority_Element) -- majority element appears more than n // 2 times. It is guaranteed that only element can exist more than n // 2 times.
2. 