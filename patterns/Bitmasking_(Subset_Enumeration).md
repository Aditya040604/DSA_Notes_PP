### Pattern Notes: 

#### How the Pattern Works

The Bitmasking pattern represents each possible selection or state combination as an integer whose binary bits act as on/off (`1`/`0`) switches for each element in a collection of size `n`:

1. **State Space Size (`1 << n`):** For `n` items, there are $2^n$ (`1 << n`) distinct binary masks from `0` (`000...0`) to `(1 << n) - 1` (`111...1`).
    
2. **Bit Checking (`mask & (1 << i)`):** For a given `mask`, checking bit `i` determines whether item `i` is included (`!= 0`) or excluded (`== 0`) in that combination.
    
3. **Iterative Enumeration:** Looping `mask` from `0` to `(1 << n) - 1` visits every combination systematically without needing recursion or a call stack.
    

#### When It Can Be Used

- Generating **all subsets, power sets, or combinations** of a small set of items.
    
- **Subset selection / state-space search** where `n` is small (typically `n <= 20` so $2^n$ stays well within time and memory limits).
    
- Tracking **visited sets or active flags** compactly using a single integer instead of a boolean array or set.
    

#### What to Look For in Problems (Trigger Clues)

- Output asks for **all subsets**, combinations, or choice paths ("return all possible subsets").
    
- Input size constraint is **small** (e.g., `1 <= nums.length <= 10` or `<= 20`), signaling exponential ($2^n$) output size.
    
- Each element has a **binary choice** (include vs. exclude, pick vs. skip).


#### Problems:
1. [78.Subsets](../problems/78.Subsets) -- Generate all subsets of the given array
