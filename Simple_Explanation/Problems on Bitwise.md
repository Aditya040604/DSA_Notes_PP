
[← Go to Pattern](../patterns/Bitmasking_(Subset_Enumeration).md)
### 78.Subsets

1. [78.Subsets](../problems/78.Subsets) -- Generate all subsets of the given array
#### Explanation
Our goal is to generate all possible subsets of a set, known as the power set.
For the mechanism, I use bitmasking, treating numbers from zero to two to the power of n minus one as binary masks.
The logic involves iterating through these masks. For each one, an inner loop checks if the i-th bit is set by performing a bitwise AND with a shifted one. If the result is non-zero, it confirms the bit is on, and I include the corresponding element in the current subset.
Finally, this takes proportional time and space to the total number of subsets, which is n times two to the n, as we construct and store each one.

To be precise, the time complexity is O of n times two to the power of n, because we iterate through two to the power of n possible masks, and for each mask, we perform an inner loop of n steps to build the subset. The space complexity is also O of n times two to the power of n if we count the memory required to store all subsets in the result list, though the auxiliary space used during computation is just O of n to hold the current subset.