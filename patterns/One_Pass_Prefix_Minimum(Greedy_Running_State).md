
### Pattern Notes: One-Pass Prefix Minimum / Greedy Running State

#### How the Pattern Works

The One-Pass Prefix Minimum (or Greedy Running State) pattern scans a sequence once from left to right while maintaining the best candidate seen so far in the prefix (`0..i-1`) to evaluate the optimal decision at index `i`:

1. **Track Prefix State:** Maintain a running best value from earlier indices (such as `min_price = float("inf")` for the lowest historical buy price).
    
2. **Update Running Best & Evaluate Current Choice:** At each element `x`, either update the running prefix state if `x` improves it (`x < min_price`), or compute the candidate result against the prefix state (`x - min_price`) and update the global optimum (`max_profit`).
    
3. **Preserve Temporal Ordering:** Because the prefix state only reflects indices strictly before or at the current index, causal ordering (buy before sell) is automatically guaranteed in a single $O(n)$ scan without nested loops.
    

#### When It Can Be Used

- Finding the **maximum difference `arr[j] - arr[i]` with `i < j`** (single buy/sell transaction, maximum gain over time).
    
- Problems where the optimal decision at index `j` depends only on a **single running aggregate** (minimum, maximum, or running sum) over the prefix `0..j`.
    
- Reducing brute-force $O(n^2)$ pair comparisons (`i < j`) down to $O(n)$ time and $O(1)$ space.
    

#### What to Look For in Problems (Trigger Clues)

- A **chronological or directional constraint** (`buy before sell`, `i < j`) where sorting the input is forbidden.
    
- Optimizing a **single pair** (`max(prices[j] - prices[i])` for `j > i`) rather than multiple transactions or subarrays.
    
- Constraints up to $n = 10^5$ requiring **$O(n)$ time** and **$O(1)$ extra space**.
    

#### Solved Problems

- [121. Best Time to Buy and Sell Stock](../problems/121.Best_Time_to_Buy_and_Sell_Stock)
- 