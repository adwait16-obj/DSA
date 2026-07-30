# SECTION 5 — THE COMPLETE 300-PROBLEM ROADMAP

Sourced from LeetCode, Striver's A2Z, NeetCode 150, Blind 75, and LeetCode Top Interview 150, de-duplicated and arranged in learning order. **Importance** and **Interview Frequency** are rated 1 (rare) to 5 (extremely common). **Revision Priority** flags whether a problem belongs in your weekly/monthly spaced-repetition set.

Legend: **E** = Easy, **M** = Medium, **H** = Hard | Rev. Priority: **H**igh / **M**ed / **L**ow

---
## TOPIC 1 — ARRAYS (Days 1, 6, 7)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Best Time to Buy and Sell Stock | E | Blind75/NC150 | Array scan | Single-pass tracking | 5 | 15m | H | 5 | None |
| 2 | Maximum Subarray | M | Blind75/LC150 | Prefix/Running sum | Kadane's Algorithm | 5 | 20m | H | 5 | None |
| 3 | Maximum Product Subarray | M | NC150 | Running product | Kadane variant (track min & max) | 4 | 25m | H | 4 | #2 |
| 4 | Contains Duplicate | E | Blind75 | Set lookup | Hashing | 5 | 10m | M | 4 | None |
| 5 | Product of Array Except Self | M | Blind75/LC150 | Prefix/Suffix product | Prefix Sum variant | 5 | 25m | H | 5 | None |
| 6 | Find Minimum in Rotated Sorted Array | M | Blind75 | Rotated array | Binary Search | 5 | 20m | H | 5 | Binary search basics |
| 7 | Search in Rotated Sorted Array | M | Blind75/LC150 | Rotated array | Modified Binary Search | 5 | 25m | H | 5 | #6 |
| 8 | 3Sum | M | Blind75/LC150 | Sorted array + pointers | Two Pointers | 5 | 30m | H | 5 | Sorting |
| 9 | Container With Most Water | M | Blind75/LC150 | Two-end scan | Two Pointers | 5 | 20m | H | 5 | None |
| 10 | Trapping Rain Water | H | Blind75/NC150 | Prefix max/min | Two Pointers / Prefix arrays | 5 | 35m | H | 5 | #9 |
| 11 | Merge Intervals (array warm-up) | M | LC150 | Interval sort | Sorting + Sweep | 4 | 20m | M | 4 | Sorting |
| 12 | Rotate Array | M | LC150 | In-place manipulation | Reversal trick | 3 | 15m | L | 3 | None |
| 13 | Next Permutation | M | NC150 | In-place manipulation | Greedy scan from right | 3 | 25m | M | 3 | None |
| 14 | Find All Duplicates in an Array | M | NC150 | In-place marking | Index-as-hash trick | 3 | 20m | L | 2 | Hashing |
| 15 | Set Matrix Zeroes | M | LC150 | 2D array | In-place marker trick | 4 | 20m | M | 4 | None |

## TOPIC 2 — HASHING (Day 2)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 16 | Two Sum | E | Blind75/LC150 | Complement lookup | Hashing | 5 | 10m | H | 5 | None |
| 17 | Group Anagrams | M | Blind75/NC150 | Frequency signature | Hashing | 5 | 20m | H | 5 | Strings |
| 18 | Valid Anagram | E | Blind75 | Frequency count | Hashing | 4 | 10m | M | 3 | None |
| 19 | Top K Frequent Elements | M | Blind75/NC150 | Frequency + bucket sort | Hashing + Heap/Bucket Sort | 5 | 25m | H | 5 | Heap intro |
| 20 | Longest Consecutive Sequence | M | Blind75/NC150 | Set-based scan | Hashing | 5 | 25m | H | 4 | None |
| 21 | Subarray Sum Equals K | M | NC150 | Prefix sum + hash | Prefix Sum + Hashing | 5 | 25m | H | 5 | Prefix sum |
| 22 | Four Sum II | M | NC150 | Pair-sum hashing | Hashing | 3 | 20m | L | 2 | #16 |
| 23 | Isomorphic Strings | E | LC150 | Bidirectional mapping | Hashing | 3 | 15m | L | 2 | None |
| 24 | Word Pattern | E | LC150 | Bidirectional mapping | Hashing | 3 | 15m | L | 2 | #23 |
| 25 | Ransom Note | E | LC150 | Frequency count | Hashing | 2 | 10m | L | 2 | None |
| 26 | Happy Number | E | NC150 | Cycle detection via set | Hashing / Fast-Slow Ptr | 3 | 15m | L | 2 | None |
| 27 | Insert Delete GetRandom O(1) | M | NC150 | Hash + array combo | Hashing (design) | 3 | 25m | M | 3 | None |

## TOPIC 3 — SORTING (Day 3 warm-up)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 28 | Merge Sorted Array | E | LC150 | Merge technique | Two Pointers (back-to-front) | 4 | 15m | M | 4 | None |
| 29 | Sort Colors (Dutch National Flag) | M | Blind75/LC150 | 3-way partition | Sorting / Two Pointers | 5 | 20m | H | 4 | None |
| 30 | Merge Two Sorted Lists (array analogy) | E | LC150 | Merge | Two Pointers | 3 | 15m | L | 3 | None |
| 31 | Kth Largest Element in an Array | M | Blind75/NC150 | Quickselect | Sorting / Heap | 5 | 25m | H | 5 | Sorting basics |
| 32 | Largest Number | M | NC150 | Custom comparator | Sorting | 3 | 20m | L | 2 | None |
| 33 | Meeting Rooms | E | Blind75 | Interval sort | Sorting + Greedy | 4 | 15m | M | 3 | None |
| 34 | Meeting Rooms II | M | Blind75/NC150 | Interval sort + heap | Sweep Line / Heap | 5 | 25m | H | 4 | #33 |
| 35 | H-Index | M | LC150 | Sorting-based counting | Sorting | 3 | 20m | L | 2 | None |

## TOPIC 4 — BINARY SEARCH (Day 3)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 36 | Binary Search (template) | E | LC150 | Classic BS | Binary Search | 5 | 10m | H | 5 | None |
| 37 | Search Insert Position | E | LC150 | Boundary search | Binary Search | 3 | 10m | M | 3 | #36 |
| 38 | Find First and Last Position of Element | M | Blind75/LC150 | Boundary search | Binary Search (lower/upper bound) | 5 | 20m | H | 5 | #36 |
| 39 | Search a 2D Matrix | M | LC150 | Matrix as 1D | Binary Search | 4 | 15m | M | 4 | #36 |
| 40 | Search a 2D Matrix II | M | LC150 | Staircase search | Binary Search variant | 4 | 20m | M | 3 | None |
| 41 | Find Peak Element | M | NC150 | Local maxima | Binary Search on Answer | 4 | 20m | M | 3 | #36 |
| 42 | Koko Eating Bananas | M | Blind75/NC150 | Feasibility check | Binary Search on Answer | 5 | 25m | H | 5 | #41 |
| 43 | Capacity to Ship Packages in D Days | M | NC150 | Feasibility check | Binary Search on Answer | 5 | 25m | H | 4 | #42 |
| 44 | Split Array Largest Sum | H | NC150 | Feasibility check | Binary Search on Answer | 4 | 30m | M | 3 | #43 |
| 45 | Median of Two Sorted Arrays | H | Blind75/LC150 | Partition search | Binary Search (advanced) | 5 | 40m | H | 5 | #36 |
| 46 | Find Minimum in Rotated Sorted Array II (dupes) | H | NC150 | Rotated + dupes | Binary Search | 3 | 25m | L | 2 | #6 |
| 47 | Search in Rotated Sorted Array II | M | NC150 | Rotated + dupes | Binary Search | 3 | 25m | L | 2 | #7 |
| 48 | Time Based Key-Value Store | M | NC150 | BS on timestamps | Binary Search (design) | 3 | 25m | M | 3 | None |
| 49 | Aggressive Cows (max-min spacing) | M | Striver | Feasibility check | Binary Search on Answer | 4 | 25m | M | 3 | #42 |

## TOPIC 5 — STRINGS (Days 8, 9)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 50 | Valid Palindrome | E | Blind75/LC150 | Two-end scan | Two Pointers | 4 | 10m | M | 3 | None |
| 51 | Longest Substring Without Repeating Characters | M | Blind75/LC150 | Variable window | Sliding Window | 5 | 20m | H | 5 | Hashing |
| 52 | Longest Repeating Character Replacement | M | Blind75/NC150 | Variable window | Sliding Window | 5 | 25m | H | 4 | #51 |
| 53 | Minimum Window Substring | H | Blind75/NC150 | Variable window | Sliding Window | 5 | 35m | H | 5 | #51 |
| 54 | Valid Anagram (string variant) | E | Blind75 | Frequency count | Hashing | 3 | 10m | L | 2 | None |
| 55 | Encode and Decode Strings | M | Blind75/NC150 | Delimiter design | String manipulation | 3 | 20m | M | 2 | None |
| 56 | Longest Palindromic Substring | M | Blind75/NC150 | Expand around center | DP / Two Pointers | 5 | 25m | H | 5 | None |
| 57 | Palindromic Substrings (count) | M | NC150 | Expand around center | DP / Two Pointers | 4 | 20m | M | 3 | #56 |
| 58 | Group Shifted Strings | M | Misc | Normalization | Hashing | 2 | 15m | L | 1 | None |
| 59 | String to Integer (atoi) | M | LC150 | Parsing | Simulation | 3 | 20m | L | 3 | None |
| 60 | Longest Common Prefix | E | LC150 | Prefix scan | Vertical scan / Trie | 3 | 15m | L | 3 | None |
| 61 | Zigzag Conversion | M | LC150 | Simulation | Index math | 2 | 15m | L | 1 | None |
| 62 | Repeated DNA Sequences | M | NC150 | Fixed window hashing | Sliding Window + Hashing | 3 | 20m | L | 2 | #51 |
| 63 | Implement strStr() (Naive + KMP) | E/H | LC150 | Pattern matching | KMP | 4 | 30m | M | 3 | None |
| 64 | Longest Happy Prefix | H | Misc | Prefix function | KMP (failure function) | 3 | 30m | L | 2 | #63 |
| 65 | Rabin-Karp Substring Search | M | Striver | Rolling hash | Rabin-Karp | 3 | 25m | L | 2 | Hashing |

## TOPIC 6 — RECURSION (Day 10)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 66 | Fibonacci Number (recursive → memo) | E | LC150 | Base recursion | Recursion → Memoization | 5 | 10m | H | 3 | None |
| 67 | Climbing Stairs | E | Blind75/LC150 | Base recursion | Recursion → DP | 5 | 15m | H | 5 | #66 |
| 68 | Power(x, n) | M | LC150 | Divide & conquer | Fast exponentiation | 3 | 15m | M | 3 | None |
| 69 | Reverse a String/Array recursively | E | Misc | In-place recursion | Two Pointer recursion | 2 | 10m | L | 1 | None |
| 70 | Sqrt(x) recursive/BS hybrid | E | LC150 | Search recursion | Binary Search | 2 | 10m | L | 2 | #36 |
| 71 | Generate Parentheses (intro) | M | Blind75 | Choice tree | Recursion → Backtracking | 5 | 20m | H | 4 | None |
| 72 | Tower of Hanoi | M | Striver | Classic recursion | Divide & Conquer | 3 | 15m | L | 2 | None |
| 73 | Count Good Numbers | M | NC | Fast exponentiation | Math recursion | 2 | 15m | L | 1 | #68 |

## TOPIC 7 — BACKTRACKING (Day 11)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 74 | Subsets | M | Blind75/LC150 | Include/exclude | Backtracking | 5 | 20m | H | 5 | Recursion |
| 75 | Subsets II (with duplicates) | M | NC150 | Include/exclude + skip dupes | Backtracking | 4 | 20m | M | 3 | #74 |
| 76 | Permutations | M | Blind75/LC150 | Choose-explore-unchoose | Backtracking | 5 | 20m | H | 5 | #74 |
| 77 | Permutations II (with duplicates) | M | NC150 | Choose + skip dupes | Backtracking | 4 | 25m | M | 3 | #76 |
| 78 | Combination Sum | M | Blind75/LC150 | Choice tree with reuse | Backtracking | 5 | 25m | H | 5 | #74 |
| 79 | Combination Sum II | M | NC150 | Choice tree, no reuse, skip dupes | Backtracking | 4 | 25m | M | 3 | #78 |
| 80 | Word Search | M | Blind75/NC150 | Grid DFS + backtrack | Backtracking | 5 | 25m | H | 5 | Grid DFS |
| 81 | Palindrome Partitioning | M | Blind75/NC150 | Partition choice tree | Backtracking | 4 | 25m | M | 4 | #56 |
| 82 | N-Queens | H | Blind75/NC150 | Constraint placement | Backtracking + Pruning | 5 | 35m | H | 4 | #74 |
| 83 | Sudoku Solver | H | NC150 | Constraint placement | Backtracking + Pruning | 4 | 35m | M | 3 | #82 |
| 84 | Letter Combinations of a Phone Number | M | Blind75/LC150 | Choice tree (mapping) | Backtracking | 4 | 20m | M | 4 | #74 |
| 85 | Generate Parentheses (full) | M | Blind75/LC150 | Constrained choice tree | Backtracking | 5 | 20m | H | 4 | #71 |

## TOPIC 8 — LINKED LISTS (Day 12)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 86 | Reverse Linked List | E | Blind75/LC150 | In-place reversal | Pointer manipulation | 5 | 15m | H | 5 | None |
| 87 | Merge Two Sorted Lists | E | Blind75/LC150 | Merge technique | Two Pointers | 5 | 15m | H | 5 | None |
| 88 | Linked List Cycle | E | Blind75/NC150 | Cycle detection | Fast-Slow Pointer | 5 | 15m | H | 5 | None |
| 89 | Linked List Cycle II (find start) | M | NC150 | Cycle detection | Fast-Slow Pointer | 4 | 20m | M | 3 | #88 |
| 90 | Reorder List | M | Blind75/NC150 | Split + reverse + merge | Fast-Slow + Reversal | 4 | 25m | M | 3 | #86, #88 |
| 91 | Remove Nth Node From End of List | M | Blind75/LC150 | Two-pointer gap | Two Pointers | 5 | 15m | H | 5 | None |
| 92 | Copy List with Random Pointer | M | Blind75/NC150 | Interleaving/hashmap | Hashing / Pointer tricks | 4 | 25m | M | 3 | Hashing |
| 93 | Add Two Numbers | M | Blind75/LC150 | Digit-wise simulation | Simulation | 5 | 20m | H | 5 | None |
| 94 | LRU Cache | M | Blind75/NC150 | Design | Hashing + Doubly Linked List | 5 | 30m | H | 5 | #86 |
| 95 | LFU Cache | H | NC150 | Design | Hashing + Doubly Linked List | 3 | 35m | L | 2 | #94 |
| 96 | Merge k Sorted Lists | H | Blind75/NC150 | Divide & conquer / heap | Heap / Merge | 5 | 30m | H | 5 | #87, Heap |
| 97 | Reverse Nodes in k-Group | H | NC150 | Group reversal | Pointer manipulation | 4 | 30m | M | 3 | #86 |
| 98 | Palindrome Linked List | E | LC150 | Fast-slow + reverse | Fast-Slow Pointer | 4 | 20m | M | 3 | #86, #88 |
| 99 | Flatten a Multilevel Doubly Linked List | M | LC150 | DFS on list | Recursion / Stack | 3 | 20m | L | 2 | None |

## TOPIC 9 — STACKS (Day 13)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 100 | Valid Parentheses | E | Blind75/LC150 | Matching pairs | Stack | 5 | 10m | H | 5 | None |
| 101 | Min Stack | M | Blind75/NC150 | Design | Stack (auxiliary tracking) | 5 | 20m | H | 4 | None |
| 102 | Evaluate Reverse Polish Notation | M | Blind75/NC150 | Expression eval | Stack | 4 | 20m | M | 3 | None |
| 103 | Daily Temperatures | M | Blind75/NC150 | Next greater element | Monotonic Stack | 5 | 20m | H | 5 | None |
| 104 | Next Greater Element I & II | E/M | LC150 | Next greater element | Monotonic Stack | 4 | 20m | M | 4 | #103 |
| 105 | Largest Rectangle in Histogram | H | Blind75/NC150 | Boundary via monotonic stack | Monotonic Stack | 5 | 30m | H | 5 | #103 |
| 106 | Maximal Rectangle | H | NC150 | Histogram extension | Monotonic Stack | 4 | 30m | M | 3 | #105 |
| 107 | Car Fleet | M | NC150 | Sorting + stack | Monotonic Stack | 3 | 20m | L | 2 | None |
| 108 | Basic Calculator I/II | H | LC150 | Expression eval | Stack | 4 | 30m | M | 3 | #102 |
| 109 | Decode String | M | Blind75/NC150 | Nested structure | Stack | 4 | 20m | M | 3 | None |

## TOPIC 10 — QUEUES (Day 13 extension)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 110 | Implement Queue using Stacks | E | LC150 | Design | Stack/Queue duality | 3 | 15m | L | 2 | #100 |
| 111 | Sliding Window Maximum | H | Blind75/NC150 | Monotonic deque | Monotonic Queue | 5 | 30m | H | 5 | Sliding Window |
| 112 | Design Circular Queue | M | LC150 | Design | Queue (array-based) | 2 | 20m | L | 1 | None |
| 113 | Number of Recent Calls | E | LC150 | Fixed window count | Queue | 2 | 10m | L | 1 | None |
| 114 | Task Scheduler | M | Blind75/NC150 | Frequency + greedy | Heap / Queue simulation | 4 | 25m | M | 3 | Heap |
| 115 | Design Hit Counter | M | Misc | Time window count | Queue | 2 | 15m | L | 1 | None |

## TOPIC 11 — SLIDING WINDOW (Day 5)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 116 | Best Time to Buy/Sell Stock (window view) | E | Blind75 | Fixed window analogy | Sliding Window | 3 | 15m | L | 3 | #1 |
| 117 | Maximum Average Subarray I | E | LC150 | Fixed window | Sliding Window | 3 | 10m | L | 2 | None |
| 118 | Fruit Into Baskets | M | NC150 | Variable window | Sliding Window | 4 | 20m | M | 3 | #51 |
| 119 | Permutation in String | M | Blind75/NC150 | Fixed window + frequency | Sliding Window | 5 | 20m | H | 4 | #51 |
| 120 | Find All Anagrams in a String | M | NC150 | Fixed window + frequency | Sliding Window | 4 | 20m | M | 4 | #119 |
| 121 | Max Consecutive Ones III | M | NC150 | Variable window | Sliding Window | 4 | 20m | M | 3 | #52 |
| 122 | Subarrays with K Different Integers | H | NC150 | "At most K" trick | Sliding Window | 4 | 30m | M | 3 | #121 |
| 123 | Minimum Size Subarray Sum | M | Blind75/LC150 | Variable window | Sliding Window | 5 | 20m | H | 4 | None |
| 124 | Longest Subarray of 1's After Deleting One Element | M | NC150 | Variable window | Sliding Window | 3 | 20m | L | 2 | #121 |
| 125 | Sliding Window Median | H | Misc | Two-heap + window | Heap + Sliding Window | 3 | 35m | L | 2 | Heap |

## TOPIC 12 — TWO POINTERS (Day 4)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 126 | Two Sum II (sorted array) | M | LC150 | Opposite-direction | Two Pointers | 5 | 10m | H | 4 | Sorting |
| 127 | 3Sum Closest | M | LC150 | Opposite-direction | Two Pointers | 4 | 20m | M | 3 | #8 |
| 128 | 4Sum | M | LC150 | Nested two-pointer | Two Pointers | 4 | 25m | M | 3 | #8 |
| 129 | Remove Duplicates from Sorted Array | E | LC150 | Same-direction | Two Pointers | 3 | 10m | L | 3 | None |
| 130 | Move Zeroes | E | Blind75/LC150 | Same-direction | Two Pointers | 4 | 10m | M | 4 | None |
| 131 | Sort Colors (2-pointer view) | M | Blind75 | 3-way partition | Two Pointers | 4 | 20m | M | 3 | #29 |
| 132 | Boats to Save People | M | NC150 | Opposite-direction greedy | Two Pointers + Greedy | 3 | 15m | L | 2 | None |
| 133 | Is Subsequence | E | LC150 | Same-direction | Two Pointers | 3 | 10m | M | 3 | None |
| 134 | Valid Palindrome II | E | NC150 | Opposite-direction + skip | Two Pointers | 3 | 15m | L | 2 | #50 |
| 135 | Squares of a Sorted Array | E | LC150 | Opposite-direction merge | Two Pointers | 3 | 10m | L | 2 | None |

## TOPIC 13 — GREEDY & INTERVALS (Day 19–20)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 136 | Jump Game | M | Blind75/NC150 | Reachability | Greedy | 5 | 20m | H | 4 | None |
| 137 | Jump Game II | M | Blind75/NC150 | Min steps | Greedy | 4 | 25m | M | 4 | #136 |
| 138 | Gas Station | M | Blind75/NC150 | Circular feasibility | Greedy | 4 | 20m | M | 3 | None |
| 139 | Merge Intervals | M | Blind75/LC150 | Sort + merge | Merge Intervals | 5 | 20m | H | 5 | Sorting |
| 140 | Insert Interval | M | Blind75/LC150 | Sort + merge | Merge Intervals | 5 | 20m | H | 4 | #139 |
| 141 | Non-overlapping Intervals | M | Blind75/NC150 | Sort by end | Greedy + Intervals | 5 | 20m | H | 4 | #139 |
| 142 | Minimum Number of Arrows to Burst Balloons | M | NC150 | Sort by end | Greedy + Intervals | 4 | 20m | M | 3 | #141 |
| 143 | Partition Labels | M | Blind75/NC150 | Last-occurrence greedy | Greedy | 4 | 20m | M | 3 | None |
| 144 | Candy | H | LC150 | Two-pass greedy | Greedy | 3 | 25m | L | 2 | None |
| 145 | Hand of Straights | M | NC150 | Frequency + greedy | Greedy + Hashing | 3 | 20m | L | 2 | Hashing |
| 146 | Maximum Units on a Truck | E | Misc | Sort + greedy | Greedy | 2 | 10m | L | 1 | None |
| 147 | Meeting Rooms II (revisit) | M | Blind75 | Sweep line | Sweep Line + Heap | 4 | 25m | M | 4 | #34 |

## TOPIC 14 — TREES (Days 15–16)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 148 | Binary Tree Inorder Traversal | E | LC150 | Traversal | DFS | 5 | 10m | H | 4 | Recursion |
| 149 | Binary Tree Preorder/Postorder Traversal | E | LC150 | Traversal | DFS | 4 | 10m | M | 3 | #148 |
| 150 | Binary Tree Level Order Traversal | M | Blind75/LC150 | Traversal | BFS | 5 | 20m | H | 5 | Queues |
| 151 | Maximum Depth of Binary Tree | E | Blind75/LC150 | Height | Bottom-up DFS | 5 | 10m | H | 4 | #148 |
| 152 | Balanced Binary Tree | E | Blind75/NC150 | Height check | Bottom-up DFS | 4 | 15m | M | 4 | #151 |
| 153 | Diameter of Binary Tree | E | Blind75/NC150 | Path via height | Bottom-up DFS | 5 | 20m | H | 5 | #151 |
| 154 | Invert Binary Tree | E | Blind75/NC150 | Mirror | DFS | 5 | 10m | H | 4 | #148 |
| 155 | Same Tree | E | Blind75/LC150 | Structural comparison | DFS | 3 | 10m | L | 3 | #148 |
| 156 | Subtree of Another Tree | E | Blind75/NC150 | Structural comparison | DFS | 4 | 15m | M | 3 | #155 |
| 157 | Maximum Path Sum | H | Blind75/NC150 | Path via height | Bottom-up DFS | 5 | 30m | H | 5 | #153 |
| 158 | Construct Binary Tree from Preorder/Inorder | M | Blind75/NC150 | Construction | Recursion + Hashing | 5 | 25m | H | 4 | Hashing |
| 159 | Construct Binary Tree from Inorder/Postorder | M | NC150 | Construction | Recursion + Hashing | 3 | 25m | M | 2 | #158 |
| 160 | Right Side View of Binary Tree | M | Blind75/NC150 | Level-order variant | BFS | 4 | 15m | M | 4 | #150 |
| 161 | Zigzag Level Order Traversal | M | LC150 | Level-order variant | BFS | 3 | 20m | M | 3 | #150 |
| 162 | Count Good Nodes in Binary Tree | M | NC150 | Path tracking | DFS | 3 | 15m | L | 2 | #148 |
| 163 | Serialize and Deserialize Binary Tree | H | Blind75/NC150 | Design | DFS/BFS | 4 | 30m | M | 4 | #150 |
| 164 | Vertical Order Traversal | H | LC150 | Coordinate mapping | BFS/DFS + Sorting | 3 | 30m | L | 2 | #150 |
| 165 | Path Sum I / II | E/M | LC150 | Root-to-leaf path | DFS | 4 | 20m | M | 3 | #148 |
| 166 | Sum Root to Leaf Numbers | M | LC150 | Path accumulation | DFS | 3 | 15m | L | 2 | #165 |
| 167 | Binary Tree Maximum Width | M | Misc | Level-order + indexing | BFS | 2 | 20m | L | 1 | #150 |

## TOPIC 15 — BINARY SEARCH TREE (Day 17)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 168 | Validate Binary Search Tree | M | Blind75/NC150 | Range validation | DFS + BST property | 5 | 20m | H | 5 | Trees |
| 169 | Insert into a BST | M | LC150 | BST property | Recursion | 3 | 15m | L | 3 | None |
| 170 | Delete Node in a BST | M | Blind75/NC150 | BST property | Recursion | 4 | 25m | M | 3 | #169 |
| 171 | Kth Smallest Element in a BST | M | Blind75/NC150 | Inorder = sorted | DFS (inorder) | 5 | 15m | H | 4 | Trees |
| 172 | Lowest Common Ancestor of a BST | M | Blind75/LC150 | BST property | Recursion | 5 | 15m | H | 4 | None |
| 173 | Lowest Common Ancestor of Binary Tree (general) | M | Blind75/LC150 | General LCA | Bottom-up DFS | 5 | 20m | H | 5 | #172 |
| 174 | Convert Sorted Array to BST | E | LC150 | Construction | Divide & Conquer | 3 | 15m | L | 2 | None |
| 175 | Two Sum IV - Input is a BST | E | LC150 | Inorder + hashing | DFS + Hashing | 2 | 15m | L | 1 | Hashing |
| 176 | Binary Search Tree Iterator | M | Blind75/NC150 | Design | Stack (controlled inorder) | 4 | 25m | M | 3 | #171 |
| 177 | Trim a Binary Search Tree | M | Misc | BST property | Recursion | 2 | 15m | L | 1 | #169 |

## TOPIC 16 — HEAP / PRIORITY QUEUE (Day 18)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 178 | Kth Largest Element in a Stream | E | Blind75/NC150 | Fixed-size heap | Heap (Top-K) | 4 | 15m | M | 3 | None |
| 179 | Last Stone Weight | E | Blind75/NC150 | Max-heap simulation | Heap | 3 | 10m | L | 2 | None |
| 180 | K Closest Points to Origin | M | Blind75/NC150 | Fixed-size heap | Heap (Top-K) | 5 | 20m | H | 4 | None |
| 181 | Task Scheduler (heap view) | M | Blind75/NC150 | Frequency + cooldown | Heap + Greedy | 4 | 25m | M | 3 | Greedy |
| 182 | Find Median from Data Stream | H | Blind75/NC150 | Balanced heaps | Two-Heap Pattern | 5 | 30m | H | 5 | None |
| 183 | Kth Largest Element in an Array (heap view) | M | Blind75/NC150 | Fixed-size heap | Heap (Top-K) | 4 | 20m | M | 4 | #31 |
| 184 | Top K Frequent Words | M | LC150 | Heap + custom comparator | Heap | 3 | 20m | M | 3 | #19 |
| 185 | Merge k Sorted Lists (heap view) | H | Blind75/NC150 | k-way merge | Heap | 5 | 30m | H | 5 | #96 |
| 186 | Reorganize String | M | NC150 | Max-heap greedy | Heap + Greedy | 3 | 20m | L | 2 | None |
| 187 | Design Twitter | M | NC150 | Heap + hashing design | Heap + Hashing | 3 | 30m | L | 2 | Hashing |

## TOPIC 17 — TRIE (Day 19)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 188 | Implement Trie (Prefix Tree) | M | Blind75/NC150 | Construction | Trie | 5 | 20m | H | 5 | None |
| 189 | Design Add and Search Words Data Structure | M | Blind75/NC150 | Wildcard search | Trie + DFS | 4 | 25m | M | 3 | #188 |
| 190 | Word Search II | H | Blind75/NC150 | Trie + grid DFS | Trie + Backtracking | 5 | 35m | H | 4 | #188, #80 |
| 191 | Replace Words | M | LC150 | Prefix lookup | Trie | 2 | 15m | L | 1 | #188 |
| 192 | Longest Word in Dictionary | M | Misc | Prefix chain | Trie | 2 | 15m | L | 1 | #188 |
| 193 | Maximum XOR of Two Numbers in an Array | M | NC150 | Bitwise trie | Trie (bitwise) | 3 | 30m | L | 2 | Bit manipulation |

## TOPIC 18 — GRAPHS (Days 22–24)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 194 | Number of Islands | M | Blind75/NC150 | Grid connectivity | DFS/BFS | 5 | 20m | H | 5 | None |
| 195 | Max Area of Island | M | NC150 | Grid connectivity | DFS/BFS | 4 | 20m | M | 4 | #194 |
| 196 | Clone Graph | M | Blind75/NC150 | Graph copy | DFS + Hashing | 5 | 25m | H | 4 | Hashing |
| 197 | Pacific Atlantic Water Flow | M | Blind75/NC150 | Multi-source DFS/BFS | DFS/BFS | 4 | 30m | M | 3 | #194 |
| 198 | Surrounded Regions | M | Blind75/NC150 | Boundary-first DFS | DFS/BFS | 4 | 25m | M | 3 | #194 |
| 199 | Rotting Oranges | M | Blind75/NC150 | Multi-source BFS | BFS | 5 | 25m | H | 5 | #194 |
| 200 | Walls and Gates | M | NC150 | Multi-source BFS | BFS | 3 | 20m | L | 2 | #199 |
| 201 | Course Schedule | M | Blind75/NC150 | Cycle detection | Topological Sort | 5 | 25m | H | 5 | None |
| 202 | Course Schedule II | M | Blind75/NC150 | Ordering | Topological Sort | 5 | 25m | H | 4 | #201 |
| 203 | Number of Connected Components | M | Blind75/NC150 | Component count | Union-Find / DFS | 5 | 20m | H | 4 | None |
| 204 | Graph Valid Tree | M | Blind75/NC150 | Cycle + connectivity | Union-Find | 4 | 20m | M | 3 | #203 |
| 205 | Redundant Connection | M | NC150 | Cycle detection | Union-Find | 4 | 20m | M | 3 | #204 |
| 206 | Accounts Merge | M | NC150 | Grouping | Union-Find + Hashing | 4 | 30m | M | 3 | #204 |
| 207 | Word Ladder | H | Blind75/NC150 | Shortest transformation | BFS | 5 | 30m | H | 4 | BFS |
| 208 | Word Ladder II | H | NC150 | Shortest transformation (all paths) | BFS + Backtracking | 3 | 40m | L | 2 | #207 |
| 209 | Pacific Atlantic (revisit) | M | NC150 | Multi-source DFS | DFS/BFS | 3 | 25m | L | 2 | #197 |
| 210 | Graph BFS/DFS Shortest Path (unweighted) | M | Striver | Shortest path | BFS | 4 | 20m | M | 4 | None |
| 211 | Network Delay Time | M | Blind75/NC150 | Weighted shortest path | Dijkstra's Algorithm | 5 | 25m | H | 4 | Heap |
| 212 | Cheapest Flights Within K Stops | M | Blind75/NC150 | Constrained shortest path | Bellman-Ford | 5 | 30m | H | 4 | #211 |
| 213 | Path with Minimum Effort | M | NC150 | Modified shortest path | Dijkstra / Binary Search | 4 | 30m | M | 3 | #211 |
| 214 | Swim in Rising Water | H | NC150 | Modified shortest path | Dijkstra / Binary Search | 3 | 30m | L | 2 | #213 |
| 215 | Is Graph Bipartite? | M | Blind75/NC150 | 2-coloring | DFS/BFS | 4 | 20m | M | 3 | None |
| 216 | Reconstruct Itinerary | H | NC150 | Eulerian path | DFS (Hierholzer's) | 3 | 30m | L | 2 | None |
| 217 | Minimum Height Trees | M | NC150 | Topological trimming | BFS (layered) | 3 | 25m | L | 2 | #203 |

## TOPIC 19 — DYNAMIC PROGRAMMING (Days 25–26)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 218 | Climbing Stairs (DP view) | E | Blind75/LC150 | 1D DP | Tabulation | 5 | 15m | H | 5 | Recursion |
| 219 | House Robber | M | Blind75/NC150 | 1D DP | Tabulation | 5 | 20m | H | 5 | #218 |
| 220 | House Robber II (circular) | M | Blind75/NC150 | 1D DP variant | Tabulation | 4 | 20m | M | 3 | #219 |
| 221 | Coin Change | M | Blind75/NC150 | 1D DP (unbounded) | Tabulation | 5 | 25m | H | 5 | #218 |
| 222 | Coin Change II | M | NC150 | 1D DP (counting) | Tabulation | 4 | 25m | M | 3 | #221 |
| 223 | Longest Increasing Subsequence | M | Blind75/NC150 | 1D DP + Binary Search | DP + Binary Search | 5 | 25m | H | 5 | #36 |
| 224 | Maximum Subarray (DP view) | M | Blind75 | 1D DP | Kadane's (DP form) | 4 | 15m | M | 4 | #2 |
| 225 | Word Break | M | Blind75/NC150 | 1D DP | Tabulation | 5 | 25m | H | 4 | Hashing |
| 226 | Decode Ways | M | Blind75/NC150 | 1D DP | Tabulation | 4 | 20m | M | 3 | None |
| 227 | Perfect Squares | M | NC150 | 1D DP (unbounded) | Tabulation | 3 | 20m | M | 2 | #221 |
| 228 | Combination Sum IV | M | NC150 | 1D DP (counting) | Tabulation | 3 | 20m | L | 2 | #222 |
| 229 | Unique Paths | M | Blind75/NC150 | 2D grid DP | Tabulation | 5 | 15m | H | 5 | None |
| 230 | Unique Paths II (obstacles) | M | NC150 | 2D grid DP | Tabulation | 3 | 15m | L | 2 | #229 |
| 231 | Minimum Path Sum | M | LC150 | 2D grid DP | Tabulation | 4 | 15m | M | 3 | #229 |
| 232 | Longest Common Subsequence | M | Blind75/NC150 | 2D DP (strings) | Tabulation | 5 | 25m | H | 5 | None |
| 233 | Longest Palindromic Subsequence | M | NC150 | 2D DP (strings) | Tabulation | 4 | 20m | M | 3 | #232 |
| 234 | Edit Distance | H | Blind75/NC150 | 2D DP (strings) | Tabulation | 5 | 30m | H | 5 | #232 |
| 235 | Distinct Subsequences | H | NC150 | 2D DP (strings) | Tabulation | 3 | 30m | L | 2 | #232 |
| 236 | Interleaving String | M | NC150 | 2D DP (strings) | Tabulation | 3 | 25m | L | 2 | #232 |
| 237 | 0/1 Knapsack (classic) | M | Striver | 2D DP | Tabulation | 5 | 25m | H | 5 | None |
| 238 | Partition Equal Subset Sum | M | Blind75/NC150 | Knapsack variant | Tabulation | 5 | 20m | H | 4 | #237 |
| 239 | Target Sum | M | Blind75/NC150 | Knapsack variant | Tabulation | 4 | 25m | M | 3 | #237 |
| 240 | Subset Sum (existence) | M | Striver | Knapsack variant | Tabulation | 4 | 20m | M | 3 | #237 |
| 241 | Last Stone Weight II | M | NC150 | Knapsack variant | Tabulation | 3 | 20m | L | 2 | #237 |
| 242 | Ones and Zeroes | M | NC150 | 2D Knapsack | Tabulation | 3 | 25m | M | 2 | #237 |
| 243 | Best Time to Buy/Sell Stock with Cooldown | M | Blind75/NC150 | State-machine DP | Tabulation | 4 | 25m | M | 3 | #218 |
| 244 | Best Time to Buy/Sell Stock III | H | LC150 | State-machine DP | Tabulation | 4 | 30m | M | 3 | #243 |
| 245 | Best Time to Buy/Sell Stock IV | H | NC150 | State-machine DP | Tabulation | 3 | 30m | L | 2 | #244 |
| 246 | Maximum Product Subarray (DP view) | M | Blind75 | 1D DP | Tabulation | 3 | 20m | L | 3 | #3 |
| 247 | Palindrome Partitioning II (min cuts) | H | NC150 | 1D + 2D DP combo | Tabulation | 3 | 30m | L | 2 | #81, #233 |
| 248 | Regular Expression Matching | H | Blind75/NC150 | 2D DP (strings) | Tabulation | 4 | 35m | M | 4 | #234 |
| 249 | Wildcard Matching | H | NC150 | 2D DP (strings) | Tabulation | 3 | 30m | L | 2 | #248 |
| 250 | Burst Balloons | H | Blind75/NC150 | Interval DP | Tabulation | 4 | 35m | M | 3 | #237 |
| 251 | Matrix Chain Multiplication | H | Striver | Interval DP | Tabulation | 3 | 30m | L | 2 | #250 |
| 252 | Minimum Cost to Cut a Stick | H | Striver | Interval DP | Tabulation | 3 | 30m | L | 1 | #251 |
| 253 | Maximal Square | M | Blind75/NC150 | 2D grid DP | Tabulation | 4 | 20m | M | 3 | #229 |
| 254 | Triangle | M | LC150 | 2D DP (bottom-up) | Tabulation | 3 | 20m | L | 2 | #229 |
| 255 | Dungeon Game | H | NC150 | 2D DP (reverse direction) | Tabulation | 3 | 25m | L | 2 | #231 |
| 256 | Cherry Pickup | H | NC150 | 3D DP | Tabulation | 2 | 40m | L | 1 | #255 |
| 257 | Number of Longest Increasing Subsequence | M | NC150 | 1D DP (counting) | Tabulation | 3 | 25m | L | 2 | #223 |

## TOPIC 20 — ADVANCED GRAPHS (Day 27)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 258 | Min Cost to Connect All Points | M | Blind75/NC150 | MST | Prim's / Kruskal's | 4 | 30m | M | 3 | Union-Find |
| 259 | Connecting Cities With Minimum Cost | M | NC150 | MST | Kruskal's | 3 | 25m | L | 2 | #258 |
| 260 | Number of Provinces | M | LC150 | Component count | Union-Find | 3 | 20m | M | 2 | Union-Find |
| 261 | Critical Connections in a Network | H | NC150 | Bridge finding | Tarjan's / DFS timestamps | 3 | 35m | L | 2 | Graphs |
| 262 | Alien Dictionary | H | Blind75/NC150 | Ordering from constraints | Topological Sort | 4 | 30m | M | 3 | #202 |
| 263 | Evaluate Division | M | Blind75/NC150 | Weighted graph query | DFS / Union-Find (weighted) | 3 | 25m | M | 2 | Graphs |
| 264 | Find the City With the Smallest Number of Neighbors | M | NC150 | All-pairs shortest path | Floyd-Warshall | 3 | 25m | L | 2 | None |
| 265 | Number of Ways to Arrive at Destination | M | Misc | Shortest path counting | Dijkstra variant | 2 | 25m | L | 1 | #211 |

## TOPIC 21 — ADVANCED DP & BIT MANIPULATION (Day 27)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 266 | Number of 1 Bits | E | LC150 | Bit counting | Bit Manipulation | 3 | 10m | L | 2 | None |
| 267 | Counting Bits | E | Blind75/NC150 | Bit DP | DP + Bit Manipulation | 4 | 15m | M | 3 | #266 |
| 268 | Single Number | E | Blind75/LC150 | XOR trick | Bit Manipulation | 4 | 10m | M | 3 | None |
| 269 | Single Number II | M | NC150 | Bit counting mod 3 | Bit Manipulation | 3 | 20m | L | 1 | #268 |
| 270 | Missing Number | E | Blind75/LC150 | XOR / sum trick | Bit Manipulation | 3 | 10m | L | 2 | None |
| 271 | Sum of Two Integers (no + operator) | M | Blind75/NC150 | Bitwise addition | Bit Manipulation | 3 | 20m | L | 2 | None |
| 272 | Reverse Bits | E | Blind75/NC150 | Bit manipulation | Bit Manipulation | 2 | 15m | L | 1 | None |
| 273 | Partition to K Equal Sum Subsets | M | NC150 | Bitmask DP / Backtracking | Bitmask DP | 4 | 30m | M | 2 | Backtracking |
| 274 | Traveling Salesman (small N) | H | Striver | Bitmask DP | Bitmask DP | 3 | 35m | L | 2 | #273 |
| 275 | Shortest Path Visiting All Nodes | H | NC150 | Bitmask BFS | Bitmask DP + BFS | 3 | 35m | L | 1 | #274 |
| 276 | Matchsticks to Square | M | NC150 | Bitmask DP / Backtracking | Bitmask DP | 2 | 25m | L | 1 | #273 |

## SUPPLEMENTARY / DESIGN & MISC (spread across Weeks 3–4 as time allows)

| # | Problem | Diff | Platform | Subtopic | Pattern | Importance | Est. Time | Rev. Priority | Interview Freq | Prerequisites |
|---|---|---|---|---|---|---|---|---|---|---|
| 277 | Design Add and Search Word (revisit) | M | Blind75 | Design | Trie + DFS | 3 | 25m | L | 2 | #188 |
| 278 | Implement Queue Using Two Stacks | E | Misc | Design | Stack | 2 | 10m | L | 1 | #100 |
| 279 | Design Underground System | M | Misc | Design | Hashing | 2 | 20m | L | 1 | Hashing |
| 280 | Random Pick with Weight | M | NC150 | Prefix sum + Binary Search | Binary Search on Answer | 3 | 20m | M | 2 | #36 |
| 281 | Kth Smallest Element in a Sorted Matrix | M | Blind75/NC150 | Matrix + heap/BS | Heap / Binary Search on Answer | 4 | 25m | M | 3 | #178 |
| 282 | Longest Consecutive Sequence (revisit, union-find variant) | M | NC150 | Union-Find alternative | Union-Find | 2 | 20m | L | 1 | #20 |
| 283 | Minimum Window Subsequence | H | Misc | Two-pointer greedy | Two Pointers | 2 | 30m | L | 1 | #53 |
| 284 | Sliding Puzzle | H | NC150 | State-space BFS | BFS | 2 | 30m | L | 1 | #207 |
| 285 | Word Break II | H | NC150 | Backtracking + memo | Backtracking + DP | 3 | 30m | L | 2 | #225 |
| 286 | Design File System / Autocomplete | M | Misc | Trie design | Trie | 2 | 25m | L | 1 | #188 |
| 287 | Count of Smaller Numbers After Self | H | NC150 | Merge sort / BIT | Fenwick Tree / Merge Sort | 3 | 35m | L | 1 | Sorting |
| 288 | Range Sum Query - Immutable | E | LC150 | Prefix sum | Prefix Sum | 3 | 10m | L | 2 | None |
| 289 | Range Sum Query 2D - Immutable | M | LC150 | 2D prefix sum | Prefix Sum | 3 | 15m | L | 2 | #288 |
| 290 | Range Sum Query - Mutable | M | NC150 | Fenwick Tree | Fenwick Tree | 2 | 30m | L | 1 | #288 |
| 291 | Kth Smallest in a BST via Segment Tree (alt.) | H | Misc | Segment Tree intro | Segment Tree | 2 | 35m | L | 1 | #171 |
| 292 | Lowest Common Ancestor via Binary Lifting | H | Striver | LCA optimization | Binary Lifting / Euler Tour | 2 | 35m | L | 1 | #173 |
| 293 | Sum of Subarray Minimums | M | NC150 | Monotonic stack (contribution) | Monotonic Stack | 3 | 25m | L | 2 | #103 |
| 294 | Asteroid Collision | M | Blind75/NC150 | Simulation via stack | Stack | 3 | 20m | M | 3 | #100 |
| 295 | Basic Calculator III | H | Misc | Nested expression eval | Stack | 2 | 30m | L | 1 | #108 |
| 296 | Design Snake Game | M | Misc | Simulation | Queue + Hashing | 2 | 25m | L | 1 | Queues |
| 297 | Employee Free Time | H | Misc | Interval merging | Sweep Line + Heap | 2 | 25m | L | 1 | #139 |
| 298 | Text Justification | H | LC150 | String simulation | Greedy | 2 | 25m | L | 1 | None |
| 299 | Integer to English Words | H | LC150 | String simulation | Recursion | 2 | 25m | L | 1 | None |
| 300 | Random Pick Index (Reservoir Sampling) | M | Misc | Sampling | Math / Reservoir Sampling | 2 | 15m | L | 1 | None |

---

### How to use this table day-to-day
1. Cross-reference the **Day** in Section 2 with the **Topic number** here.
2. Solve in the listed order within a topic — earlier rows are prerequisite-light, later rows compound difficulty.
3. Anything marked **Rev. Priority: H** goes into your Week Revision Day and the Last-5-Day Plan (Section 10) without exception.
4. **Interview Freq 4–5** problems are non-negotiable — these represent the actual observed distribution of real interview questions across FAANG+ companies.
