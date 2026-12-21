# 01 — Hash Maps & Sets

This section contains my JavaScript solutions to Hash Map and Hash Set problems from LeetCode.

The objective is to understand frequency counting, key-value storage, prefix sums, grouping, and efficient lookup techniques.

---

## 1. Group Anagrams

- **LeetCode:** [Problem 49](https://leetcode.com/problems/group-anagrams/)
- **Difficulty:** Medium
- **Topic:** Hash Map, String, Sorting

### Problem Statement

Given an array of strings, group together all strings that are anagrams of each other. The groups can be returned in any order.

Two strings are anagrams if they contain the same characters with the same frequencies.

### Example 1

**Input:**
```text
strs = ["eat","tea","tan","ate","nat","bat"]
```

**Output:**
```text
[["eat","tea","ate"],["tan","nat"],["bat"]]
```

### Example 2

**Input:**
```text
strs = [""]
```

**Output:**
```text
[[""]]
```

### Approach

1. Create a Hash Map.
2. Sort each string alphabetically.
3. Use the sorted string as the key.
4. Store the original strings under the same key.
5. Return all grouped values.

### Complexity Analysis

- Time Complexity: O(n × k log k)
- Space Complexity: O(n × k)

**Solution File:** `group-anagrams.js`

---

## 2. Top K Frequent Elements

- **LeetCode:** [Problem 347](https://leetcode.com/problems/top-k-frequent-elements/)
- **Difficulty:** Medium
- **Topic:** Hash Map, Frequency Counting, Sorting

### Problem Statement

Given an integer array `nums` and an integer `k`, return the `k` elements that appear most frequently in the array.

You may return the answer in any order.

### Example 1

**Input:**
```text
nums = [1,1,1,2,2,3]
k = 2
```

**Output:**
```text
[1,2]
```

### Example 2

**Input:**
```text
nums = [1]
k = 1
```

**Output:**
```text
[1]
```

### Approach

1. Create a Hash Map to count the frequency of each number.
2. Convert the map entries into an array.
3. Sort the entries by frequency in descending order.
4. Select the first `k` elements.
5. Return the selected numbers.

### Complexity Analysis

- Time Complexity: O(n log n)
- Space Complexity: O(n)

**Solution File:** `top-k-frequent-elements.js`

---

## 3. Longest Consecutive Sequence

- **LeetCode:** [Problem 128](https://leetcode.com/problems/longest-consecutive-sequence/)
- **Difficulty:** Medium
- **Topic:** Hash Set, Array

### Problem Statement

Given an unsorted array of integers, find the length of the longest sequence of consecutive numbers.

The algorithm must run in O(n) time.

### Example 1

**Input:**
```text
nums = [100,4,200,1,3,2]
```

**Output:**
```text
4
```

**Explanation:**

The longest consecutive sequence is `[1,2,3,4]`, which has a length of 4.

### Example 2

**Input:**
```text
nums = [0,3,7,2,5,8,4,6,0,1]
```

**Output:**
```text
9
```

### Approach

1. Convert the array into a Hash Set.
2. Iterate through the unique numbers.
3. Check whether the previous number exists.
4. If it does not exist, start counting a new sequence.
5. Continue while consecutive numbers exist.
6. Track and return the maximum sequence length.

### Complexity Analysis

- Time Complexity: O(n) average
- Space Complexity: O(n)

**Solution File:** `longest-consecutive-sequence.js`

---

## 4. Subarray Sum Equals K

- **LeetCode:** [Problem 560](https://leetcode.com/problems/subarray-sum-equals-k/)
- **Difficulty:** Medium
- **Topic:** Hash Map, Prefix Sum, Array

### Problem Statement

Given an integer array `nums` and an integer `k`, return the total number of continuous subarrays whose sum is equal to `k`.

### Example 1

**Input:**
```text
nums = [1,1,1]
k = 2
```

**Output:**
```text
2
```

**Explanation:**

The two continuous subarrays are `[1,1]` and `[1,1]`.

### Example 2

**Input:**
```text
nums = [1,2,3]
k = 3
```

**Output:**
```text
2
```

**Explanation:**

The two subarrays are `[1,2]` and `[3]`.

### Approach

1. Maintain a running prefix sum.
2. Use a Hash Map to store previously encountered prefix sums and their frequencies.
3. For every position, calculate `currentSum - k`.
4. Check how many times that prefix sum has appeared.
5. Add its frequency to the answer.
6. Store the current prefix sum in the Hash Map.

### Complexity Analysis

- Time Complexity: O(n) average
- Space Complexity: O(n)

**Solution File:** `subarray-sum-equals-k.js`

---

## 5. Valid Sudoku

- **LeetCode:** [Problem 36](https://leetcode.com/problems/valid-sudoku/)
- **Difficulty:** Medium
- **Topic:** Hash Set, Matrix, Validation

### Problem Statement

Determine whether a partially filled 9 × 9 Sudoku board is valid.

The board must follow these rules:

1. Every row must contain no repeated digits from 1 to 9.
2. Every column must contain no repeated digits from 1 to 9.
3. Each of the nine 3 × 3 sub-boxes must contain no repeated digits from 1 to 9.

Empty cells represented by `.` are allowed.

Only the filled cells need to be validated. The board does not need to be completely solvable.

### Example 1

**Input:**
```text
board = 
[["5","3",".",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]
```

**Output:**
```text
true
```

### Example 2

**Input:** A board containing a repeated digit in the same 3 × 3 sub-box.

**Output:**
```text
false
```

### Approach

1. Create three sets of tracking structures for rows, columns, and 3 × 3 boxes.
2. Traverse every cell of the board.
3. Skip cells containing `.`.
4. Check whether the digit already exists in its row, column, or box.
5. If a duplicate exists, return false.
6. Otherwise, add the digit to all three tracking structures.
7. If the entire board passes validation, return true.

### Complexity Analysis

- Time Complexity: O(1) for a fixed 9 × 9 board.
- Space Complexity: O(1) for a fixed 9 × 9 board.

**Solution File:** `valid-sudoku.js`

---

## Concepts Learned

| Concept | Application |
|---|---|
| Hash Map | Key-value storage and grouping |
| Hash Set | Unique values and fast lookup |
| Frequency Counting | Counting repeated elements |
| Sorting | Grouping anagrams |
| Prefix Sum | Finding subarrays with a target sum |
| Matrix Traversal | Validating Sudoku |

---

## Progress Tracker

| # | Problem | Difficulty | Status |
|---|---|---|---|
| 1 | Group Anagrams | Medium | Pending |
| 2 | Top K Frequent Elements | Medium | Pending |
| 3 | Longest Consecutive Sequence | Medium | Pending |
| 4 | Subarray Sum Equals K | Medium | Pending |
| 5 | Valid Sudoku | Medium | Pending |

*Status will be updated after successful LeetCode submissions.*

---

**Language:** JavaScript (ES6+)

**Platform:** LeetCode

**Repository:** [JavaScript-DSA-LeetCode](https://github.com/AniveshGupta/JavaScript-DSA-LeetCode)
