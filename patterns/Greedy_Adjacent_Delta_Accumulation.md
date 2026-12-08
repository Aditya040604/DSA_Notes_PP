
### Pattern Notes: Greedy Adjacent-Delta Accumulation (Telescoping Gains)

#### How the Pattern Works

The Greedy Adjacent-Delta Accumulation pattern solves multi-step optimization problems by decomposing any multi-index upward span into independent, single-step positive differences between adjacent elements:

1. **Decompose Global Spans into Local Steps:** Because any gain over a range $[a, b]$ telescopes into consecutive daily steps:
    
    $$arr[b] - arr[a] = \sum_{i=a+1}^{b} (arr[i] - arr[i - 1])$$
    
    holding across a rising sequence yields the exact same total as capturing every individual upward step (`arr[i] > arr[i - 1]`).
    
2. **Filter Out Non-Positive Steps:** Iterate from index `1` to `n - 1` and accumulate `arr[i] - arr[i - 1]` strictly when `arr[i] > arr[i - 1]`, ignoring drops and flat transitions (`arr[i] <= arr[i - 1]`).
    
3. **Avoid State Tracking Overhead:** When unlimited transitions are permitted with zero penalties (no transaction cap, cooldown, or fee), local greedy decisions never block future optimal gains, eliminating the need for DP state arrays or peak/valley pointers.
    

#### When It Can Be Used

- **Unlimited buy/sell or interval-gain problems** where same-index exit and re-entry are allowed without fees or cooldowns.
    
- **Maximizing cumulative upward change** across a time series or sequence where downward movements can be skipped freely.
    
- **Simplifying apparent DP problems** whenever the objective function is additive and adjacent steps are unconstrained.
    

#### What to Look For in Problems (Trigger Clues)

- Phrases like **"complete as many transactions as you like"** or **"unlimited operations"** with **no transaction fee or cooldown**.
    
- A sequence where **holding from valley to peak** equals summing every positive adjacent difference.
    
- Constraints up to $n = 10^5$ requiring **$O(n)$ time** and **$O(1)$ space**.
    

#### Solved Problems

- [122. Best Time to Buy and Sell Stock II](../problems/122.Best_Time_to_Buy_and_Sell_Stock_II)
- 