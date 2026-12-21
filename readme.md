# Day 1
PROBLEM STATEMENT: Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target. You may assume that each input would have exactly one solution, and you may not use the same element twice.

DESCRIPTION: The twoSum function finds the indices of two numbers in the given array nums whose sum is equal to the given target. It uses a brute-force approach by checking every possible pair of elements in the array. If a pair whose sum equals the target is found, the function immediately returns their indices. If no such pair exists, it returns an empty vector.

ALGORITHM: STEP 1: Start from the first element of the array. STEP 2: Compare it with every element that comes after it. STEP 3: Add the two elements. STEP 4: If their sum is equal to the target, return their indices. STEP 5: If not, continue checking the next pair. STEP 6: Repeat this process until a matching pair is found. STEP 7: If no pair is found after checking all possible pairs, return an empty vector {}.
--------------------------------------------------------------------------------------
# Day 2 - Add Two Numbers
Description:
This solution traverses both linked lists simultaneously and adds corresponding digits along with any carry from the previous addition. A dummy node is used to simplify the creation of the result linked list. The process continues until all digits and any remaining carry are processed.

Algorithm:
Step 1: Create a dummy node to store the result.
Step 2: Initialize a pointer `current` to the dummy node and set `carry = 0`.
Step 3: Traverse both linked lists while either list has nodes or carry exists.
Step 4: Extract values from the current nodes (use 0 if a list has ended).
Step 5: Compute the sum of both values and carry.
Step 6: Store the digit `(sum % 10)` in a new node.
Step 7: Update carry as `(sum // 10)`.
Step 8: Move to the next nodes in both linked lists.
Step 9: Return the linked list starting from `dummy.next`.
--------------------------------------------------------------------------------------
# Day 3

Problem Statement:
Given a string `s`, find the length of the longest substring without repeating characters.

Approach:
Used the Sliding Window technique with a Hash Set to maintain unique characters within the current window. If a duplicate character is found, the left pointer moves forward until the duplicate is removed.

Algorithm:
1. Initialize an empty set.
2. Use two pointers (`left` and `right`) to represent the sliding window.
3. Expand the window by moving `right`.
4. If a duplicate character is found, shrink the window from the left.
5. Update the maximum length found.
6. Return the maximum length.
--------------------------------------------------------------------------------------
# Day 4 - Median of Two Sorted Arrays
DESCRIPTION: 
      Given two sorted arrays nums1 and nums2 of size m and n respectively, return the median of the two sorted arrays.

ALGORITHM:
    1. Merge nums1 and nums2.
    2.Sort the merged array.
    3.Find the total number of elements.
    4.If the count is odd, return the middle element.
    5.If the count is even, return the average of the two middle elements.  
---------------------------------------------------------------------------------------

# Day 5 - Longest Palindromic Substring
Problem Statement:
Given a string `s`, return the longest palindromic substring in `s`.

Approach:
Used the **Expand Around Center** technique. Consider each character as the center of a palindrome, expand in both directions for odd and even length palindromes, and keep track of the longest substring found.

Algorithm:
1. Initialize an empty string `res`.
2. Traverse each character in the string.
3. Expand around the current index for odd-length palindrome.
4. Expand around the gap between current and next index for even-length palindrome.
5. Update `res` if a longer palindrome is found.
6. Return the longest palindromic substring.
-----------------------------------------------------------------------------------------

# Day 6 - Zigzag Conversion

Description:
Given a string `s` and an integer `numRows`, arrange the string in a zigzag pattern and return the string read row by row.
Approach:
- Create a list for each row.
- Traverse the string character by character.
- Move downward through the rows, then upward.
- Append each character to the corresponding row.
- Join all rows to get the final result.

 Algorithm:
1. If `numRows` is 1 or greater than the string length, return the original string.
2. Create an array of empty strings for each row.
3. Add each character to the current row.
4. Change direction at the first and last rows.
5. Join all rows and return the result.
---------------------------------------------------------------------------------------------

# Day 7 - Reverse Integer

Problem:
Given a signed 32-bit integer `x`, return its digits reversed. If the reversed integer overflows the 32-bit signed integer range, return `0`.

Approach:
- Store the sign of the number.
- Reverse the absolute value using string slicing.
- Restore the sign.
- Return `0` if the result is outside the 32-bit signed integer range.

Algorithm:
1. Check the sign of `x`.
2. Reverse the digits of the absolute value.
3. Apply the original sign.
4. If the reversed number is outside `[-2³¹, 2³¹-1]`, return `0`.
5. Otherwise, return the reversed integer.
---------------------------------------------------------------------------------------------

# Day 8 - String to Integer

Problem:
Convert a string to a 32-bit signed integer (`atoi`) by:
- Ignoring leading spaces
- Handling `+` or `-` signs
- Reading digits until a non-digit character
- Clamping the result to the 32-bit signed integer range

 Approach:
- Remove leading whitespace.
- Determine the sign.
- Traverse the string and build the integer.
- Stop at the first non-digit character.
- Clamp the result to the range `[-2³¹, 2³¹ - 1]`.

 Algorithm:

1. Remove leading whitespaces from the string.
2. Check for an optional `+` or `-` sign.
3. Read digits one by one and form the integer.
4. Stop when a non-digit character is encountered.
5. Apply the sign to the integer.
6. Clamp the result to the 32-bit signed integer range:
   - Minimum: `-2^31`
   - Maximum: `2^31 - 1`
7. Return the final integer.
---------------------------------------------------------------------------------------------

# Day 9 - Palindrome Number

 Problem:
Given an integer `x`, return `true` if `x` is a palindrome, and `false` otherwise.

Algorithm:
1. If the number is negative, return `False`.
2. Convert the number to a string.
3. Reverse the string.
4. Compare the original string with the reversed string.
5. If both are equal, return `True`; otherwise, return `False`.
-------------------------------------------------------

# Day 10 - Regular Expression Matching

# Regular Expression Matching

## Problem Statement
Given an input string `s` and a pattern `p`, implement regular expression matching with support for:

- `.` Matches any single character.
- `*` Matches zero or more of the preceding element.

The matching should cover the entire input string.

## Algorithm
1. Create a recursive function `dp(i, j)` where:
   - `i` is the current index in the string.
   - `j` is the current index in the pattern.
2. If the pattern is completely processed, return whether the string is also fully processed.
3. Check if the current characters match.
4. If the next pattern character is `*`:
   - Skip the `character*`.
   - Or use the `*` to match one or more characters.
5. Otherwise, move to the next character in both the string and the pattern.
6. Save computed results in a memoization dictionary.
7. Return the final matching result.
----------------------------------------------------------------

# Day 12 - Integer to Roman

# PROBLEM TITLE:
    Container With Most Water
# PROBLEM EXPLANATION:
    -Initialize two pointers: left at the beginning and right at the end of the array.
    -Calculate the water area using width × min(height[left], height[right]).
    -Update max_water if the current area is larger than the previous maximum.
    -Move the pointer with the shorter height inward, since only that can potentially increase the area.
    -Repeat until the pointers meet, then return max_water.
   -------------------------------------------------------------
# Day 13 - Roman to Integer

Problem :
Convert a Roman numeral into its corresponding integer value.

Algorithm:
1. Create a dictionary for Roman numeral values.
2. Initialize `total = 0`.
3. Traverse the string.
4. Subtract the current value if it is smaller than the next value; otherwise, add it.
5. Return `total`.
----------------------------------------------------------------
# Day 14 - Longest Common Prefix

Problem Description :
Find the longest common prefix string among an array of strings. If there is no common prefix, return an empty string.

Algorithm :
1. Check if the array is empty.
2. Set the first string as the prefix.
3. Compare the prefix with each string in the array.
4. Shorten the prefix until it matches the beginning of the current string.
5. Return the longest common prefix.
----------------------------------------------------------------

# Day 15 - 3Sum
Problem Description :
Given an integer array `nums`, return all the unique triplets `[nums[i], nums[j], nums[k]]` such that:
- `i != j`
- `i != k`
- `j != k`
- `nums[i] + nums[j] + nums[k] == 0`

The solution set must not contain duplicate triplets.


Algorithm :
1. Sort the input array.
2. Traverse the array with index `i`.
3. Skip duplicate values for `i`.
4. Use two pointers to search for pairs whose sum equals `-nums[i]`.
5. Add unique triplets to the result and return them.
--------------------------------------------------------------------------------------------

# Day 16 - Valid Parenthesis
Problem Description :
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
 
Problem Explanation :
1.Given a string containing (), {}, and [].
2.Check whether all brackets are properly matched.
3.Opening brackets must be closed by the same type.
4.Brackets must be closed in the correct order.
5.If all brackets are matched correctly, return True.
6.Otherwise, return False.
-------------------------------------------------------------------------------------------
# Day 17 - length of last word
Problem Description :
Given a string s consisting of words and spaces, return the length of the last word in the string.

A word is a maximal substring consisting of non-space characters only.

Problem Explanation :

1. Get the input string s.
2. Use split() to separate the string into words.
3. Use [-1] to get the last word.
4. Use len() to find the length of the last word.
5. Return the length as the output.
-------------------------------------------------------------------------------------------
# Day 18 - Add Binary
Problem Description :
Given two binary strings a and b, return their sum as a binary string.
Problem Explanation :
1. Convert binary string into decimal using int(a,2)
2. Convert binary string b into decimal using int(b, 2).
3. Add both decimal numbers.
4. Convert the result back into binary using bin().
5. Use [2:] to remove the 0b prefix.
6. Return the final binary string.
-------------------------------------------------------------------------------------------
# Day 19 - Remove Element
Problem description :
Given an integer array nums and an integer val, remove all occurrences of val in nums in-place. The order of the elements may be changed. Then return the number of elements in nums which are not equal to val.

Consider the number of elements in nums which are not equal to val be k, to get accepted, you need to do the following things:

Change the array nums such that the first k elements of nums contain the elements which are not equal to val. The remaining elements of nums are not important as well as the size of nums.
Return k.

Problem Explanation :
1. Initialize k = 0 to store the count of elements not equal to val.
2. Check each element in the array.
3. If the element is not equal to val, store it at nums[k].
4. Increase k by 1.
5. Elements equal to val are skipped.
6. Finally, return k.
7. The first k elements contain all elements that are not equal to val.
-------------------------------------------------------------------------------------------
# Day 20 - 3Sum Closest
Problem Description :
Given an integer array nums of length n and an integer target, find three integers at distinct indices in nums such that the sum is closest to target.

Return the sum of the three integers.

You may assume that each input would have exactly one solution.

Problem Explanation :
1. First, sort the array.
2. Choose one element using i.
3. Use two pointers: left and right.
4. Calculate the sum of three elements.
5. Compare the sum with target.
6. If the sum is closer, update closest.
7. If sum is smaller than target, move left forward.
8. If sum is greater than target, move right backward.
9. If sum equals target, return it immediately.
10. Finally, return the closest sum.
----------------------------------------------------------------------------------------------------
# Day 21 - Find the index of the first occurence in a string
Problem Description :
Given two strings needle and haystack, return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

Problem Explanation :
1. haystack – The main string in which we search.
2. needle – The string we want to find.
3. find() searches for the first occurrence of needle.
4. If found, it returns the index of the first occurrence.
5. If not found, it returns -1.
---------------------------------------------------------------------------------------------------
# Day 22 - Merge two sorted list
Problem Description :
You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists into one sorted list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.

Problem Explanation :

1. Given two **sorted linked lists**.
2. Merge both lists into **one sorted linked list**.
3. Compare the values of both lists.
4. Add the **smaller value** to the merged list.
5. Continue until all nodes are added.
6. Return the **head of the merged list**.
---------------------------------------------------------------------------------------------------

# Day 23 - Search Insert Position
Problem Description :
Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You must write an algorithm with O(log n) runtime complexity.

Problem Explanation:
1. Use Binary Search.
2. Find the middle element.
3. If target == nums[mid], return mid.
4. If target is bigger, search the right side.
5. If target is smaller, search the left side.
6. If target is not found, left gives the correct insertion position.
---------------------------------------------------------------------------------------------------
# Day 24 - Merge sorted array
Problem Description :
You are given two integer arrays nums1 and nums2, sorted in non-decreasing order, and two integers m and n, representing the number of elements in nums1 and nums2 respectively.

Merge nums1 and nums2 into a single array sorted in non-decreasing order.

The final sorted array should not be returned by the function, but instead be stored inside the array nums1. To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged, and the last n elements are set to 0 and should be ignored. nums2 has a length of n.

Problem Explanation :
1. nums1 already has extra space for nums2.
2. Copy all elements of nums2 into the empty spaces of nums1.
3.  Use sort() to arrange everything in ascending order.
4. The final result is stored directly in nums1.
---------------------------------------------------------------------------------------------------
# Day 25 - Plus one
Problem Description :
You are given a large integer represented as an integer array digits, where each digits[i] is the ith digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading 0's.

Increment the large integer by one and return the resulting array of digits.
Problem Explanation :
1. Given a number as an array of digits.
2. Add 1 to the number.
3. If the last digit is not 9, increase it by 1.
4. If it is 9, handle the carry.
5. Return the result as an array.
---------------------------------------------------------------------------------------------------
# Day 26 - Remove Duplicates from sorted array
Problem Description:
Given an integer array nums sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same.

Consider the number of unique elements in nums to be k​​​​​​​​​​​​​​. After removing duplicates, return the number of unique elements k.

The first k elements of nums should contain the unique numbers in sorted order. The remaining elements beyond index k - 1 can be ignored.
Problem Explanation:
1. Given a **sorted integer array**.
2. The array may contain **duplicate elements**.
3.  Remove duplicates **in-place**.
4.  Each unique element should appear **only once**.
5.  Maintain the **original sorted order**.
6. Return the number of unique elements as **`k`**.
7.  The first `k` elements should contain the unique values.
---------------------------------------------------------------------------------------------------
# Day 27 - Same Tree
Problem Description :
Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.
Problem Explanation :
1. We are given the roots of two binary trees, p and q.
2. We need to check whether both trees are exactly the same.
3. Two trees are the same when:
4. Their structure is identical.
5. Corresponding nodes have the same values.
6. If both trees are the same, return True.
7. Otherwise, return False.
---------------------------------------------------------------------------------------------------
# Day 28 - Remove duplicates from sorted list
Problem Description :
Given the head of a sorted linked list, delete all duplicates such that each element appears only once. Return the linked list sorted as well.
Problem Explanation :
1. The linked list is already **sorted**.
2. So, duplicate values will always be **next to each other**.
3. Start from the `head` node.
4. Compare the current node with the next node.
5. If both values are same, **remove the duplicate node**.
6. If values are different, move to the next node.
7. Continue until the end of the list.
8. Return the updated linked list.
---------------------------------------------------------------------------------------------------
# Day 29 - Symmetric Tree
Problem Description :
Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).
Problem Explanation:
1. We are given the root of a binary tree
2.  We need to check whether the tree is symmetric around its center.
3.  A tree is symmetric if its left and right subtrees are mirror images
4.  Compare the left node of one subtree with the right node of the other.
5.  Their values must be equal.
6.  Recursively compare:

  * Left of left subtree ↔ Right of right subtree.
  * Right of left subtree ↔ Left of right subtree.
7.  If all corresponding nodes match, return True
8.  Otherwise, return False.
---------------------------------------------------------------------------------------------------
# Day  30 - Binary Tree Inorder Traversal
Problem Description :
Given the root of a binary tree, return the inorder traversal of its nodes' values.
Problem Explanation:
1. We are given the root of a binary tree.
2. We need to return the nodes in inorder traversal.
3. Inorder follows this order:
4. Left → Root → Right
5. First, visit the left subtree.
6. Then, visit the root node.
7. Finally, visit the right subtree.
8. Continue until all nodes are visited.
---------------------------------------------------------------------------------------------------
# Day 31 - Convert Sorted array to Binary search Tree
Problem description :
Given an integer array nums where the elements are sorted in ascending order, convert it to a height-balanced binary search tree.
Algorithm:
1. Start.
2. Check whether the array is empty. If empty, return None.
3. Find the middle element of the array.
4. Create a root node using the middle element.
5. Recursively create the left subtree using the left half of the array.
6. Recursively create the right subtree using the right half of the array.
7. Return the root node.
8. Stop.
---------------------------------------------------------------------------------------------------
# Leetcode(118) - Pascal's Triangle
Problem description:
You are given an integer numRows.
Return the first numRows of Pascal's triangle.
Algorithm:
### **Algorithm – Pascal's Triangle (LeetCode 118)**

1. Start.
2. Create an empty list called `result`.
3. Repeat the loop for the given number of rows.
4. Create a row with all elements initialized to 1.
5. Use another loop to calculate the middle elements.
6. Add the two numbers from the previous row to get the middle element.
7. Append the current row to the result list.
8. Return the result list.
9. Stop.
---------------------------------------------------------------------------------------------------
# Leetcode(104) - Maximum Depth of Binary Tree
Problem Description:
Given the root of a binary tree, return its maximum depth.
A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
Algorithm:
1. Check whether the root is empty,if empty return 0
2. Calculate the maximum depth of left root and right root
3. Add 1 to the max depth of left and right roots
4. Return the result.
---------------------------------------------------------------------------------------------------
# Leetcode(110) - Balanced Bonary Tree
Problem Description:
Given a binary tree, determine if it is height-balanced.
Algorithm:
1. Check whether the root is empty,if empty return True.
2. Find the height of left and right trees.
3. Calculate the difference between the two trees, if it is greater than 1 , return False.
4. Check both the subtrees
5. If balanced, return True
---------------------------------------------------------------------------------------------------
# Leetcode(111) - Minimum Depth of Binary Tree
Problem Description:
Given a binary tree, find its minimum depth.
Algorithm:
1. Check whether the root is empty , if empty return 0.
2. If left child is empty , calculate right child.
3. If right child is empty , calculate left child.
4. calculate the both subtrees.
5. Add 1 for the current root node.
6. Return the result.