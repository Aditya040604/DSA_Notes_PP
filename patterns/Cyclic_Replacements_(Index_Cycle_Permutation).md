### Pattern Notes: 

#### How the Pattern Works

The Cyclic Replacements pattern applies an in-place permutation to an array by following jumping index chains `(curr + step) % n` until a cycle closes back on its starting index, then advancing to the next unplaced index until all `n` elements are positioned:

1. **Normalize the Step:** Reduce shifts modulo `n` (`k %= n`) and handle `k == 0` early so full periods do not run redundant passes.
    
2. **Trace a Single Cycle:** Start at `start`, hold `prev = nums[start]`, and step `next_index = (curr + k) % n`. Write `prev` into `nums[next_index]` while saving the overwritten value as the new `prev`, advance `curr = next_index`, and increment `count += 1`.
    
3. **Close and Advance Cycles:** Stop the inner loop when `curr == start`. When `n` and `k` share common factors (`gcd(n, k) > 1`), a single cycle visits only `n // gcd(n, k)` indices; incrementing `start += 1` while `count < n` covers the remaining disjoint cycles.
    

#### When It Can Be Used

- **In-place array rotations or cyclic shifts** where each element moves to a deterministic index offset `(i + k) % n` in $O(1)$ extra space.
    
- **Applying fixed permutations or index mappings** to an array in-place without allocating a copy or visited boolean array.
    
- **Problems requiring single-write-per-element movement** when extra memory is strictly bounded to $O(1)$.
    

#### What to Look For in Problems (Trigger Clues)

- **In-place rearrangement** with a clear index-mapping formula (such as `(i + k) % n` or a permutation array `perm[i]`).
    
- **Strict $O(1)$ space constraint** alongside **$O(n)$ time**.
    
- **Periodic or modular index jumps** where `n` and the step size may share a greatest common divisor (`gcd(n, k) > 1`), creating multiple sub-cycles.
    

#### Solved Problems

- [189. Rotate Array](../problems/189.Rotate_Array) (Cyclic Replacements variant)