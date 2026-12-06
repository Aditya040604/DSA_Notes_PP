[← Go to Pattern](../patterns/Boyer_Moore_Voting_(Pairwise_Cancellation).md)
###  169.Majority_Element
[169. Majority Element](../problems/169.Majority_Element)
#### Explanation
To start, our goal is to identify the majority element, which is defined as the number appearing more than half the time in an array.
For the mechanism, I utilize the Boyer-Moore voting algorithm, which pairs up different elements to cancel them out, ensuring the majority element survives.
The logic involves iterating through the array; if the count is zero, I designate the current number as the candidate and set the count to one. For subsequent numbers, I increment the count if they match the candidate, or decrement it if they don't, effectively neutralizing opposing votes.
Finally, this achieves linear time complexity with constant space, as it requires only a single pass and uses only two variable trackers regardless of input size.
