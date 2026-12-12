### Pattern Notes: Greedy Level-by-Level Windowing (Implicit BFS)

#### How the Pattern Works

The Greedy Level-by-Level Windowing pattern computes the minimum number of steps/jumps to cross an array of variable step capacities by simulating Breadth-First Search (BFS) levels in $O(1)$ space:

1. **Treat Each Jump as a Contiguous BFS Layer:** Starting from index `0` (`current_end = 0`, `jumps = 0`), every index inside the current window `[prev_end + 1, current_end]` is reachable in the exact same number of jumps (`jumps`).
    
2. **Expand the Next Layer's Horizon:** While scanning `i` across the current window, track the furthest index reachable on the next jump via `farthest = max(farthest, i + nums[i])`. No jump is charged while scanning intermediate indices.
    
3. **Commit Only at Window Exhaustion (`i == current_end`):** Once `i` reaches `current_end`, every candidate launchpad in the current layer has been evaluated. Increment `jumps += 1`, advance `current_end = farthest`, and terminate early as soon as `current_end >= n - 1`.
    

#### When It Can Be Used

- **Minimum jumps / minimum steps** across a 1D array where each position `i` can reach any index in `[i, i + nums[i]]`.
    
- **Minimum interval coverage** problems (e.g., Video Stitching, Minimum Number of Taps to Open to Water a Garden) where intervals are sorted by start point and you greedily pick the interval extending the right boundary furthest.
    
- Replacing $O(n)$ space BFS queues or $O(n^2)$ time Dynamic Programming with a single $O(n)$ time, $O(1)$ space scan.
    

#### What to Look For in Problems (Trigger Clues)

- Phrases like **"minimum number of jumps"**, **"fewest steps"**, or **"minimum intervals to cover `[0, target]`"**.
    
- Each position grants a **range** of reachable indices (`0` to `nums[i]`) rather than a single fixed offset.
    
- Constraints up to $n = 10^4$ or $10^5$ where an $O(n^2)$ DP approach risks Time Limit Exceeded (TLE).
    

#### Solved Problems

- [45. Jump Game II](https://www.google.com/search?q=./45-jump-game-ii.md)