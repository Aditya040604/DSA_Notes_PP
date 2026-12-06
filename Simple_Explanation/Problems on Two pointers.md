[← Go to Pattern](../patterns/Two_Pointers.md)

### 26.Remove Duplicates from sorted array
[26. Remove Duplicates from sorted array](../problems/26.RemoveDuplicatesfromSortedArray) — Two pointers - slow and fast
#### Explanation
To start, our goal is to modify the array in-place to remove all duplicates, keeping the remaining elements sorted. I use a two-pointer approach: a slow pointer tracks the position of the last unique value, while a fast runner scans ahead. Whenever the fast runner finds a new distinct value, I advance the slow pointer and copy that value over, finally returning the slow pointer's index plus one for the new length.

## 80.Remove_Duplicates_from_Sorted_Array_II
[80. Remove Duplicates from sorted array 11](../problems/80.Remove_Duplicates_from_Sorted_Array_II)
#### Explanation
Our goal is to modify a sorted array in-place so each duplicate appears at most twice.
We use a slow pointer to track the valid position and a fast runner to scan the array.
As we check each number, we count consecutive repeats. Whenever a number appears for the first or second time, we advance the slow pointer to the next open slot and copy that value over. Once the loop finishes scanning, you simply return slow plus one. That gives the exact count of valid elements remaining in your array.


