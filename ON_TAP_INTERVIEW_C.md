# 30 Algorithm Problems for C Interviews

Practice one set each day. Spend 15–25 minutes on each problem. Read the question, describe a brute-force approach, and write your solution before opening the hints. If you're short on time, start with the 10 problems marked ★.

Use zero-based indexing. T denotes running time and S denotes auxiliary space, including the recursion stack but excluding output storage. Assume worst-case complexity unless otherwise stated.

## Day 1 · Arrays and Searching

1. ★ Find any index of x in an integer array sorted in nondecreasing order. Return -1 if x is absent. For `[1,2,5,5,6,9]` and x = 2, return 1.
2. ★ Find the first and last indices of x in a sorted array. For the array above and x = 5, return `[2,3]`. If x is absent, return `[-1,-1]`.
3. Reverse an array in place using a function called `swapData`. Test even-length, odd-length, and empty arrays.
4. Find the second-largest distinct value in one pass. For `[9,9,3]`, return 3. Report failure if all elements are equal.
5. ★ Find two distinct indices in an unsorted array whose values sum to k. For `[3,3]` and k = 6, return `[0,1]`.

<details><summary>Hints and complexity</summary>

1. Use binary search. Compute `mid = low + (high - low) / 2`. T O(log n), S O(1). If the `data` array in `main.c` is unsorted, searching for 2 may return -1 even if 2 is at index 1. Use a linear scan if you need the original index in an unsorted array.
2. Search the half-open range `[lo,hi)` for the first element ≥ x and the first element > x. Confirm that x exists before subtracting 1 from the upper bound. T O(log n), S O(1).
3. Swap the elements at opposite ends and move inward. T O(n), S O(1).
4. Track two values and a validity flag for each so that `INT_MIN` remains a valid input. T O(n), S O(1).
5. Look up `k - a[i]` before inserting `a[i]` into the hash table. Use a sufficiently wide type for the subtraction. Average T O(n), S O(n).

</details>

## Day 2 · Strings and Sliding Windows

6. ★ Check whether an ASCII string is a palindrome, ignoring case and nonalphanumeric characters. “A man, a plan, a canal: Panama” returns true.
7. Check whether each byte occurs equally often in two byte strings. “listen” and “silent” return true.
8. Move all zeros to the end while preserving the relative order of nonzero elements. `[0,1,0,3,2]` becomes `[1,3,2,0,0]`.
9. Find the maximum sum of exactly k consecutive elements. For `[-4,-1,-3]` and k = 2, return -4. Report an error if k is outside [1,n].
10. ★ Find the length of the longest contiguous substring with no repeated bytes. For “abba”, return 2.

<details><summary>Hints and complexity</summary>

All five solutions take T O(n), where n is the total input length, and S O(1) assuming 8-bit bytes.

6. Use two pointers. Cast each character to `unsigned char` before calling `isalnum` or `tolower`.
7. Increment a counter for each byte in the first string and decrement it for each byte in the second. Check that all counters end at zero.
8. Write nonzero values to the front in their original order, then fill the remaining positions with zeros.
9. Start with the sum of the first window. At each step, subtract the outgoing element and add the incoming one.
10. Store each byte's most recent index plus one. Never move the left boundary backward, even when you encounter the final “a” in “abba”.

</details>

## Day 3 · Sorting and Subarrays

11. Implement insertion sort in ascending order while preserving the relative order of equal keys. When does it run in linear time?
12. Merge two sorted arrays of lengths m and n into an output array. Keep all duplicates.
13. Implement merge sort for an integer array. How can you avoid allocating memory for every merge?
14. ★ Find the maximum sum of a nonempty contiguous subarray. For `[-2,1,-3,4,-1,2,1,-5,4]`, return 6.
15. Merge overlapping closed intervals. For `[[5,7],[1,3],[3,4]]`, return `[[1,4],[5,7]]`.

<details><summary>Hints and complexity</summary>

11. Shift only keys strictly greater than the key being inserted. T O(n²), best-case O(n) for an already sorted array, S O(1).
12. Take the smaller of the two front elements at each step, then copy any remaining elements. T O(m+n), S O(1).
13. Reuse a single buffer across all merges. T O(n log n), S O(n).
14. Use Kadane's algorithm. Either start a new subarray at `a[i]` or extend the best one ending at `i-1`. Initialize from `a[0]` to handle all-negative arrays. T O(n), S O(1).
15. Use merge sort to order intervals by their left endpoints. Scan once, extending each merged interval to the larger right endpoint. T O(n log n), S O(n).

</details>

## Day 4 · Linked Lists, Stacks, and Queues

16. ★ Reverse a singly linked list in place. Return a pointer to the new head.
17. ★ Detect a cycle in a singly linked list. If one exists, find its entry node.
18. Find the middle node in one pass. For 1 → 2 → 3 → 4, return node 3.
19. ★ Given a string containing only parentheses, square brackets, and braces, check whether they are properly nested. `([])` is valid and `([)]` is invalid.
20. Implement a circular queue that holds exactly k integers, where k > 0. Report an error when removing from an empty queue or adding to a full one.

<details><summary>Hints and complexity</summary>

16. Save `next` before redirecting the current link to `prev`. T O(n), S O(1).
17. Use Floyd's cycle detection algorithm. Once the fast and slow pointers meet, reset one to the head. Advance both one step at a time until they meet again. T O(n), S O(1).
18. Move the fast pointer two steps and the slow pointer one. Check both `fast` and `fast->next` before advancing. T O(n), S O(1).
19. Push opening brackets onto a stack. For each closing bracket, check and pop the matching opener. The stack must be empty at the end. T O(n), S O(n).
20. Track `head`, `tail`, and `count`. Wrap indices modulo k. T O(1) per operation, O(k) queue storage.

</details>

## Day 5 · Bit Manipulation and C Exercises

21. ★ Check whether a `uint32_t` value is a power of two. Test 0, 1, 3, and `0x80000000u`.
22. Count the set bits in a `uint32_t` without using built-in functions.
23. Find the value that appears once when every other value appears exactly twice. For `[4,1,4,2,2]`, return 1.
24. Reverse the order of all 32 bits. Input 1 should produce `0x80000000u`.
25. Write a function that copies n bytes like `memmove`, handling overlapping regions within the same array. Assume both offsets are valid and there is enough space.

<details><summary>Hints and complexity</summary>

21. Test `x != 0 && (x & (x - 1u)) == 0`. T O(1).
22. Repeat `x &= x - 1u` until x reaches zero. The loop runs once per set bit, at most 32 times.
23. XOR all elements together. Each pair cancels because `x ^ x` equals zero. T O(n).
24. Extract the least significant bit, shift the result left by one, and append the extracted bit. Use unsigned types. T O(1) for 32 iterations.
25. Copy backward if the destination offset is greater than the source offset. Otherwise, copy forward. T O(n). All five solutions use S O(1).

</details>

## Day 6 · Trees, Graphs, and Dynamic Programming

26. Compute the height of a binary tree as the number of nodes on its longest root-to-leaf path. An empty tree has height 0.
27. Print the nodes of a binary tree one level at a time, from left to right.
28. Count the islands in a grid of zeros and ones using only horizontal and vertical connections. Two isolated ones touching only at a corner count as separate islands.
29. Find the minimum number of edges from s to t in an unweighted graph represented by an adjacency list. Return -1 if t is unreachable.
30. How many ways can you climb n stairs if each move covers one or two steps? For n = 4, there are 5 ways. By convention, there is 1 way for n = 0.

<details><summary>Hints and complexity</summary>

26. Use depth-first search (DFS). For each non-null node, return `1 + max(left_height, right_height)`. T O(n), S O(h), where h is the tree height.
27. Use breadth-first search (BFS) with a queue. Record the queue size at the start of each level. T O(n), S O(w), where w is the maximum tree width.
28. Each time you find unvisited land, increment the count and traverse the entire island. Both T and S are O(rows × cols) with an explicit stack or queue.
29. Use BFS and mark vertices as visited when you enqueue them. T O(V+E), S O(V).
30. Start with `f(0) = f(1) = 1`. Add the two previous results and keep only the latest two values. T O(n), S O(1) with fixed-width integers. Check for overflow before adding.

</details>

## Self-Check After Each Problem

- Explain what remains true after every loop iteration and why the algorithm terminates.
- Trace one typical example and one edge case by hand. Consider empty arrays, duplicates, all-negative values, or inputs with no solution.
- Check for out-of-bounds access, subtracting 1 from a zero-valued `size_t`, integer overflow, and ownership of allocated memory.
- State T and S. Explain how your solution would change if you had to preserve the original input.
