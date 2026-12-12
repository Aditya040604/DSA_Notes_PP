
### 189. Rotate Array
[189. Rotate array](../problems/189.Rotate_Array)
##### Explanation
To start, our goal is to rotate the array in-place by k steps.
For the mechanism, I use cyclic replacements, hopping elements directly to their final positions using modulo arithmetic to wrap around.
The logic involves tracking a starting point and a counter. As I jump through indices, I swap elements to place them correctly, using the counter to ensure every element moves exactly once, even when loops divide into smaller cycles. Finally, this achieves linear time complexity with constant space, as the space remains optimal regardless of the array size.

### 121. Best Time to Buy and Sell Stock
[121. Best Time to Buy and Sell Stock](../problems/121.Best_Time_to_Buy_and_Sell_Stock.md)
##### Explanation
To start, our goal is to find the maximum profit from a single transaction given an array of daily stock prices.
For the mechanism, I use a one-pass approach tracking the minimum price seen so far.
The logic involves iterating through the prices; if the current price is lower, I update the minimum, otherwise I calculate the potential profit and update the maximum profit if it exceeds the current best.
Finally, this achieves linear time complexity with constant space, as it requires only a single pass and uses just two variables regardless of input size.

### 122. Best Time to Buy and Sell Stock II
[121. Best Time to Buy and Sell Stock](../problems/122.Best_Time_to_Buy_and_Sell_Stock_II.md)
#### Explanation
Since we can make unlimited transactions as long as we sell before buying again, we don't actually need to track distant valleys and peaks. Instead, I'll use a greedy, one-pass approach that captures every upward price movement between consecutive days.

Starting from the second day, if today's price is higher than yesterday's, I add that positive difference directly to `total_profit` and ignore any drops. Mathematically, summing consecutive daily gains gives the exact same total profit as buying at a local minimum and selling at a local maximum.

This runs in $O(n)$ time since we only scan the array once, and $O(1)$ space since we only maintain a single variable to accumulate the profit.

**When to bring up the LeetCode 121 comparison:** Don't volunteer the comparison unless the interviewer asks a follow-up (like _"How would this change if you could only make one transaction?"_). If they do ask, keep it brief: _"With a single transaction limit, we can't just sum consecutive gains; we'd switch to tracking the global minimum price seen so far and updating a single maximum profit variable against it."_


### 55.Jump_Game
[Jump Game](../problems/55.Jump_Game)
#### Explanation
To check if we can reach the last index, I'll track the `farthest` index we can reach as we iterate from left to right. At each index `i`, if `i` is greater than `farthest`, it means we couldn't reach this spot—usually because of zeros along the way—so we return `False`. Otherwise, we expand `farthest` using `i + nums[i]`, and if it reaches or passes the last index, we can return `True` right away. This takes $O(n)$ time and $O(1)$ space.

