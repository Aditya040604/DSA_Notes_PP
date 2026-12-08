### Pattern Notes: Greedy Reachability Horizon (Max-Reach Tracking)

#### How the Pattern Works

The Greedy Reachability Horizon pattern answers whether a target index can be reached across variable-length forward jumps without exploring branching paths or building a DP table:

1. **Maintain a Contiguous Reachable Prefix:** Because each position `i` allows landing on any index in `[i, i + nums[i]]`, the set of reachable indices never has holes—it always forms a contiguous interval `[0, farthest]`.
    
2. **Detect Gaps Early (`i > farthest`):** While scanning left to right, if the current index `i` exceeds `farthest`, no prior position can bridge the gap to `i` (or beyond), so reachability fails immediately.
    
3. **Extend the Horizon:** At every reachable index `i`, update `farthest = max(farthest, i + nums[i])` to expand the outer boundary as far right as possible.
    

#### When It Can Be Used

- **Reachability verification** across an array of maximum jump lengths or step capacities (`can reach end?`).
    
- **Interval coverage problems** where intervals `[i, i + nums[i]]` must cover a contiguous range `[0, n - 1]` without gaps.
    
- Replacing $O(n^2)$ Dynamic Programming or BFS/DFS graph traversal with a single $O(n)$ linear scan.
    

#### What to Look For in Problems (Trigger Clues)

- Each index `i` grants a **maximum jump length** (`0` to `nums[i]`) rather than a single forced jump offset.
    
- Boolean feasibility output (**"return `true` if you can reach the last index, or `false` otherwise"**).
    
- Zero-value traps (`nums[i] == 0`) that block progress unless an earlier index can jump strictly past them.
    

#### Solved Problems

- [55. Jump Game](../problems/55.Jump_Game.md)
- 