#### How the Pattern Works

The Two Pointers technique uses two index variables (pointers) to traverse a linear data structure (like an array or string) simultaneously instead of using nested loops. Depending on the problem, the pointers move in one of three ways:

1. **Opposite Ends (Converging):** One pointer starts at the beginning (`left = 0`) and the other at the end (`right = n - 1`), moving toward each other based on a comparison until they meet or cross.
    
2. **Same Direction (Fast & Slow):** Both pointers start at the beginning and move forward at different speeds or conditions (e.g., one pointer tracks the write position while the other scans ahead).
    
3. **Parallel Arrays / Reverse Merge:** One pointer is assigned to each of two input arrays (starting at index `0` or at the end `m - 1`, `n - 1`), advancing whichever pointer satisfies the problem's ordering condition.
    

By eliminating redundant comparisons, it reduces brute-force $O(n^2)$ nested scans down to $O(n)$ or $O(m + n)$ linear time while using $O(1)$ extra space.

#### When It Can Be Used

- Comparing pairs, triplets, or subarrays in a **sorted** array or string.
    
- Merging or comparing **two sorted sequences** in-place or into a single sequence.
    
- **In-place array modifications** (removing duplicates, partitioning elements, moving zeros) without allocating a second array.
    
- Checking **palindromes** or symmetrical properties from both ends.
    
- **Linked list cycle detection** or finding the middle node (fast/slow pointers).
    

#### What to Look For in Problems (Trigger Clues)

- The input array/string is **already sorted** (or sorting it first won't break the required output).
    
- Constraints ask for **$O(1)$ extra space** / **in-place** updates alongside **$O(n)$ time**.
    
- You need to find a **pair or combination** that meets a target sum, difference, or condition.
    
- You are given **two sorted arrays** with extra buffer space at the end of one of them (a strong signal for **reverse/right-to-left** two pointers).
#### Problem links
* [88. Merge Sorted Array](../problems/88.Merge_sorted_arrays.md) — Reverse two-pointer in-place merge
* [27. Remove Element](../problems/27.Remove_Element.md) — Two pointers at opposite sides of array
* [26. Remove Duplicates from sorted array](../problems/26.RemoveDuplicatesfromSortedArray) — Two pointers - slow and fast
* [80. Remove Duplicates from sorted array 11](../problems/80.Remove_Duplicates_from_Sorted_Array_II) -- Two pointers with a counter to count consecutive repeats. Each duplicate can only repeat at most twice.
* 