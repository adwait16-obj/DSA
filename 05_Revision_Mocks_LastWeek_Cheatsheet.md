# SECTION 8 — WEEKLY REVISION SHEETS

## Week 1 Revision Sheet — Arrays, Hashing, Sorting, Binary Search, Two Pointers, Sliding Window

**Patterns covered:** Kadane's Algorithm, Hashing/Complement Lookup, Sorting-enabled techniques, Classic + Modified Binary Search, Binary Search on Answer, Two Pointers, Sliding Window (fixed & variable).

**Must-revisit problems (High priority):** Maximum Subarray, Two Sum, Group Anagrams, Product of Array Except Self, Search in Rotated Sorted Array, Median of Two Sorted Arrays, 3Sum, Container With Most Water, Trapping Rain Water, Longest Substring Without Repeating Characters, Minimum Window Substring, Koko Eating Bananas.

**Recurring mistakes to check against:**
- Initializing running-max/min trackers with 0 instead of the first element
- `mid = (lo+hi)//2` overflow habit
- Two pointers applied to unsorted data
- Forgetting to shrink the sliding window
- Off-by-one in window length (`right-left` vs `right-left+1`)

**Flashcards (front → back):**
1. "Contiguous subarray, maximum sum" → Kadane's Algorithm
2. "Pair sums to target, unsorted array" → Hashing (complement lookup)
3. "Pair sums to target, sorted array" → Two Pointers
4. "Minimize the maximum / find smallest X such that feasible(X)" → Binary Search on Answer
5. "Longest/shortest substring/subarray satisfying a condition" → Sliding Window
6. "Array is rotated + sorted" → Modified Binary Search (identify sorted half)

**Templates to have memorized cold:** Binary search (classic + on-answer), sliding window skeleton, two-pointer skeleton, Kadane's.

**Complexity table:**
| Technique | Time | Space |
|---|---|---|
| Kadane's | O(n) | O(1) |
| Hashing lookup | O(n) avg | O(n) |
| Two Pointers (post-sort) | O(n log n) | O(1) |
| Binary Search | O(log n) | O(1) |
| Binary Search on Answer | O(n log(range)) | O(1) |
| Sliding Window | O(n) | O(k) |

---

## Week 2 Revision Sheet — Strings, Recursion, Backtracking, Linked Lists, Stacks/Queues

**Patterns covered:** String sliding window, KMP/Rabin-Karp basics, pure recursion, backtracking (choose-explore-unchoose), fast-slow pointer, in-place list reversal, monotonic stack, queue/BFS prep.

**Must-revisit problems (High priority):** Longest Repeating Character Replacement, Longest Palindromic Substring, Generate Parentheses, Subsets, Permutations, Combination Sum, Word Search, N-Queens, Reverse Linked List, Linked List Cycle, LRU Cache, Merge k Sorted Lists, Valid Parentheses, Min Stack, Daily Temperatures, Largest Rectangle in Histogram.

**Recurring mistakes to check against:**
- Forgetting `path.pop()` in backtracking (corrupts later branches)
- Appending a reference (`path`) instead of a copy (`path[:]`) to results
- Losing the head pointer in linked list manipulation
- Missing null checks before `fast.next.next`
- Confusing stack vs. queue for the required processing order

**Flashcards:**
1. "All combinations/permutations/subsets" → Backtracking
2. "Detect cycle in linked list / find middle" → Fast-Slow Pointer
3. "Next greater/smaller element" → Monotonic Stack
4. "Recursive brute force keeps repeating identical subproblems" → switch to DP (preview for Week 4)

**Templates to have memorized cold:** Backtracking skeleton, fast-slow pointer, linked list reversal (iterative + recursive), monotonic stack.

**Complexity table:**
| Technique | Time | Space |
|---|---|---|
| Backtracking (subsets) | O(2ⁿ) | O(n) recursion depth |
| Backtracking (permutations) | O(n!) | O(n) |
| Fast-Slow Pointer | O(n) | O(1) |
| Monotonic Stack | O(n) | O(n) |
| KMP string matching | O(n+m) | O(m) |

---

## Week 3 Revision Sheet — Trees, BST, Heap, Trie, Greedy, Intervals

**Patterns covered:** DFS/BFS tree traversal, bottom-up tree recursion, BST range validation, Top-K heap pattern, two-heap pattern, Trie construction, greedy exchange argument, merge intervals/sweep line.

**Must-revisit problems (High priority):** Diameter of Binary Tree, Maximum Path Sum, Lowest Common Ancestor (both variants), Construct Binary Tree from Preorder/Inorder, Validate BST, Kth Smallest in BST, Find Median from Data Stream, K Closest Points to Origin, Implement Trie, Word Search II, Merge Intervals, Non-overlapping Intervals, Jump Game II.

**Recurring mistakes to check against:**
- Recomputing subtree height repeatedly instead of returning it bottom-up
- Validating BST by checking only immediate children instead of a full valid range
- Using a heap of size n instead of size k for Top-K problems
- Applying greedy without checking the exchange argument
- Forgetting to sort intervals before merging

**Flashcards:**
1. "Kth largest/smallest, Top-K, running median" → Heap
2. "Path sum / diameter needs child info before parent decision" → Bottom-up (post-order) DFS
3. "Prefix/word lookup, autocomplete" → Trie
4. "Overlapping/merging ranges" → Sort + Sweep
5. "Local optimal choice, sorted by end time" → Greedy (interval scheduling)

**Templates to have memorized cold:** Tree DFS (all 3 orders) + BFS, bottom-up height/diameter pattern, BST range-validation, Top-K heap, Trie insert/search.

**Complexity table:**
| Technique | Time | Space |
|---|---|---|
| Tree DFS/BFS | O(n) | O(h) / O(w) |
| BST operations | O(h) (O(log n) balanced) | O(h) |
| Heap insert/extract | O(log n) | O(n) |
| Trie insert/search | O(L) | O(total chars) |
| Merge Intervals | O(n log n) | O(n) |

---

## Week 4 Revision Sheet — Graphs, DP, Advanced Topics

**Patterns covered:** Graph DFS/BFS, topological sort, Union-Find, Dijkstra/Bellman-Ford, 1D/2D DP, knapsack family, LCS family, MST, bitmask DP.

**Must-revisit problems (High priority):** Number of Islands, Course Schedule II, Word Ladder, Network Delay Time, Cheapest Flights Within K Stops, Climbing Stairs, House Robber, Coin Change, Longest Increasing Subsequence, Longest Common Subsequence, Edit Distance, 0/1 Knapsack, Partition Equal Subset Sum, Word Break, Unique Paths.

**Recurring mistakes to check against:**
- Using DFS when shortest path (BFS) is required
- Forgetting cycle detection before topological sort
- Skipping path compression / union by rank in Union-Find
- Using Dijkstra on graphs with negative weights
- Not deriving the recurrence relation from a brute-force recursion first
- Wrong DP table dimension order

**Flashcards:**
1. "Shortest path, unweighted graph" → BFS
2. "Shortest path, weighted, non-negative" → Dijkstra
3. "Shortest path, negative weights allowed" → Bellman-Ford
4. "Course prerequisites / build order" → Topological Sort
5. "Incremental connectivity queries" → Union-Find
6. "Count ways / min-max cost with overlapping subproblems" → DP (derive recurrence from brute force first)
7. "N ≤ 20, visit all subsets" → Bitmask DP

**Templates to have memorized cold:** Graph BFS/DFS, Kahn's topological sort, Union-Find with path compression, Dijkstra (heap-based), 1D DP skeleton, 2D DP skeleton (knapsack + LCS shapes).

**Complexity table:**
| Technique | Time | Space |
|---|---|---|
| Graph BFS/DFS | O(V+E) | O(V) |
| Topological Sort | O(V+E) | O(V) |
| Union-Find | O(α(n)) amortized | O(n) |
| Dijkstra (heap) | O((V+E) log V) | O(V) |
| Bellman-Ford | O(V·E) | O(V) |
| 1D/2D DP | O(states) | O(states) or O(row) optimized |
| Bitmask DP | O(2ⁿ · n) or O(2ⁿ · n²) | O(2ⁿ · n) |

---

# SECTION 9 — MOCK INTERVIEW PREPARATION

## General Evaluation Rubric (used across all mock lengths)

| Dimension | What "Strong" looks like |
|---|---|
| Clarification | Asks about input size, edge cases, duplicates, constraints before coding |
| Communication | Narrates thought process continuously, doesn't go silent for >60s while stuck |
| Brute force | States a correct brute force and its complexity within the first few minutes |
| Optimization | Explains *why* the optimized approach is faster, not just what it is |
| Coding | Clean, mostly bug-free on first pass; reasonable variable names |
| Testing | Dry-runs on an example and checks edge cases before declaring done |
| Complexity | States time/space complexity unprompted at the end |
| Recovery | If stuck, tries a different angle rather than freezing |

## 30-Minute Mock (Screening simulation)
- **Format:** 1 Medium problem
- **Question combinations to rotate through:** Two Sum family / Valid Parentheses family / Best Time to Buy-Sell Stock family
- **Expected thinking:** Reach optimized approach within ~12 minutes, coded and tested by ~28 minutes
- **Communication tips:** Talk while reading the problem — restate it in your own words out loud
- **Hints (if truly stuck at 15 min):** "What data structure gives O(1) lookup?" or "What happens if you sort first?"
- **Evaluation focus:** Speed + correctness (screening rounds are pass/fail on baseline competence)

## 45-Minute Mock (Standard onsite round)
- **Format:** 1 Medium problem + 1 follow-up twist
- **Question combinations:** Sliding Window (Longest Substring family) + "now return the substring, not just length" follow-up; or Trees (Diameter/Path Sum family) + "now do it iteratively" follow-up
- **Expected thinking:** Brute force by minute 10, optimized approach identified by minute 20, working code by minute 35, testing + follow-up discussion in remaining time
- **Communication tips:** When the interviewer adds a follow-up, restate how it changes your approach before touching code
- **Hints:** Interviewer nudges toward the pattern's "recognition signal" phrase, not the solution
- **Evaluation focus:** Full rubric, weighted toward optimization reasoning and code quality

## 60-Minute Mock (Deeper technical round)
- **Format:** 1 Medium + 1 Hard, OR 1 Medium with 2 follow-up extensions
- **Question combinations:** Graphs (Course Schedule → "now also return one valid order" → "now detect which specific courses form the cycle"); or DP (House Robber → House Robber II → "what if it's a binary tree of houses?" i.e. House Robber III)
- **Expected thinking:** First problem solved and tested within 25 minutes, leaving room for the harder extension
- **Communication tips:** When moving to the harder variant, explicitly state what changes and what stays the same from your first solution
- **Hints:** Progressively more direct if the candidate is stuck beyond 10 minutes on any sub-part
- **Evaluation focus:** Depth under sustained pressure, ability to build on prior work rather than starting from scratch

## 90-Minute Mock (Full simulated interview loop / contest format)
- **Format:** 3 problems spanning Easy → Medium → Hard, OR 2 Mediums + 1 Hard, time-boxed strictly
- **Question combinations:** One array/hashing problem, one tree/graph problem, one DP problem — deliberately spanning 3 different weeks' material to test breadth
- **Expected thinking:** ~20 min / ~35 min / ~35 min allocation; recognize early if a problem is taking too long and make a call to move on and return later
- **Communication tips:** Practice explicitly time-boxing yourself out loud ("I'll spend 5 more minutes on this approach, then pivot")
- **Hints:** None during a true contest simulation — this mode trains independence
- **Evaluation focus:** Time management and prioritization as much as raw problem-solving

---

# SECTION 10 — LAST 5-DAY REVISION PLAN (BEFORE INTERVIEWS)

This plan assumes you've completed the 30-day roadmap and have an interview scheduled in the near future. Pull directly from your personal error log built throughout Section 3's workflow.

### Day -5: Full Pattern Audit
- Re-read Section 6 (Pattern Playbook) top to bottom — 3 hours
- For each pattern, self-rate confidence 1–5 (reuse your Day 30 self-assessment as a starting point)
- Re-solve 2 problems from each pattern rated below "4," cold, timed — 4 hours

### Day -4: Weak Pattern Deep Dive
- Spend the full day on your 2–3 lowest-rated patterns only
- Solve 8–10 problems per weak pattern, mixing difficulty
- End with a 45-minute mock focused specifically on those patterns

### Day -3: High-Frequency Problem Sweep
- Re-solve every problem tagged **Interview Freq 5** across the entire 300-problem list, cold, timed
- Target: complete each within its "Est. Time" from Section 5, or faster
- Flag any that still take too long — these get one more repetition tomorrow

### Day -2: Full Mock Interview Day
- Run the 45-minute mock in the morning, 60-minute mock in the afternoon (Section 9)
- Debrief each thoroughly: what pattern-recognition delay happened, what communication gaps happened
- Light review only in the evening — no new problem-solving

### Day -1: Light Review + Rest
- Skim the Section 11 Cheat Sheet only — no active problem-solving
- Re-read your personal error log once, front to back, without solving anything
- Review your 3-5 "signature" problems you feel most confident narrating end-to-end (useful as a mental warm-up before the interview)
- Prioritize sleep and rest over cramming — pattern recognition built over 30 days does not degrade in 24 hours, but fatigue actively hurts live performance

**Golden rule for the final 5 days:** No new patterns. No new topics. Pure consolidation and speed-under-pressure practice only.

---

# SECTION 11 — THE ULTIMATE DSA CHEAT SHEET

## 11.1 Master Complexity Table

| Data Structure / Operation | Average | Worst |
|---|---|---|
| Array access | O(1) | O(1) |
| Array search (unsorted) | O(n) | O(n) |
| Array search (sorted, binary search) | O(log n) | O(log n) |
| Hash map insert/lookup/delete | O(1) | O(n) |
| Balanced BST insert/lookup/delete | O(log n) | O(log n) |
| Heap insert/extract-min/max | O(log n) | O(log n) |
| Heap peek | O(1) | O(1) |
| Linked list insert/delete (at known node) | O(1) | O(1) |
| Linked list search | O(n) | O(n) |
| Trie insert/search (length L) | O(L) | O(L) |
| Union-Find (with optimizations) | O(α(n)) | O(α(n)) |
| Sorting (comparison-based) | O(n log n) | O(n log n) (merge/heap) or O(n²) (quicksort worst case) |

## 11.2 Sorting Algorithms Summary

| Algorithm | Time (avg) | Time (worst) | Space | Stable? | Notes |
|---|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n) | Yes | Reliable worst-case, good for linked lists |
| Quick Sort | O(n log n) | O(n²) | O(log n) | No | Fastest in practice with good pivot choice |
| Heap Sort | O(n log n) | O(n log n) | O(1) | No | In-place, guaranteed O(n log n) |
| Insertion Sort | O(n²) | O(n²) | O(1) | Yes | Fast for nearly-sorted/small data |
| Counting/Bucket/Radix | O(n+k) | O(n+k) | O(n+k) | Depends | Only for bounded/integer-like keys |

## 11.3 Python Built-ins Cheat Sheet

```python
# Sorting
sorted(arr, key=lambda x: x[1], reverse=True)
arr.sort()  # in-place

# Hashing
from collections import defaultdict, Counter
d = defaultdict(list)
c = Counter(arr)          # frequency map
c.most_common(k)          # top-k frequent

# Heaps (min-heap by default)
import heapq
heapq.heappush(heap, val)
heapq.heappop(heap)
heapq.heapify(list_)
heapq.nlargest(k, arr)
heapq.nsmallest(k, arr)

# Deque (O(1) both ends — use for BFS & monotonic queue)
from collections import deque
dq = deque()
dq.append(x); dq.appendleft(x)
dq.pop(); dq.popleft()

# Bisect (binary search helpers)
import bisect
bisect.bisect_left(arr, target)
bisect.bisect_right(arr, target)
bisect.insort(arr, val)

# itertools
from itertools import permutations, combinations, product
```

## 11.4 Graph Templates (Reference)

```python
# Adjacency list build
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)  # omit for directed graphs

# DFS (recursive)
def dfs(node, visited):
    if node in visited: return
    visited.add(node)
    for neighbor in graph[node]:
        dfs(neighbor, visited)

# BFS
def bfs(start):
    visited = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# Dijkstra
def dijkstra(graph, start, n):
    dist = [float('inf')] * n
    dist[start] = 0
    heap = [(0, start)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]: continue
        for neighbor, weight in graph[node]:
            nd = d + weight
            if nd < dist[neighbor]:
                dist[neighbor] = nd
                heapq.heappush(heap, (nd, neighbor))
    return dist
```

## 11.5 Tree Templates (Reference)

```python
# DFS traversals
def inorder(root, result):
    if not root: return
    inorder(root.left, result)
    result.append(root.val)
    inorder(root.right, result)

# BFS / level order
def level_order(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result

# Bottom-up height/diameter pattern
def diameter(root):
    best = [0]
    def height(node):
        if not node: return 0
        left = height(node.left)
        right = height(node.right)
        best[0] = max(best[0], left + right)
        return 1 + max(left, right)
    height(root)
    return best[0]
```

## 11.6 DP Templates (Reference)

```python
# 1D DP skeleton
def dp_1d(n):
    dp = [0] * (n + 1)
    dp[0] = base_case
    for i in range(1, n + 1):
        dp[i] = transition(dp[i-1], ...)
    return dp[n]

# 2D DP skeleton (e.g., LCS)
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(1, m+1):
        for j in range(1, n+1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]

# 0/1 Knapsack skeleton
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0]*(capacity+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for w in range(capacity+1):
            dp[i][w] = dp[i-1][w]
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w], dp[i-1][w-weights[i-1]] + values[i-1])
    return dp[n][capacity]
```

## 11.7 Binary Search Templates (Reference)

```python
# Classic
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target: return mid
        elif arr[mid] < target: lo = mid + 1
        else: hi = mid - 1
    return -1

# On answer (find smallest feasible value)
def binary_search_on_answer(lo, hi, feasible):
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid): hi = mid
        else: lo = mid + 1
    return lo
```

## 11.8 Recursion, Math & Bit Manipulation Formulas

```python
# Fast exponentiation
def power(x, n):
    if n == 0: return 1
    half = power(x, n // 2)
    return half * half * (x if n % 2 else 1)

# GCD / LCM
import math
math.gcd(a, b)
lcm = a * b // math.gcd(a, b)

# Bit tricks
n & (n - 1)      # clears lowest set bit (useful for counting set bits)
n & (-n)         # isolates lowest set bit
n ^ n == 0       # XOR self-cancellation (Single Number pattern)
1 << k           # 2^k
n >> k & 1       # check if bit k is set
```

## 11.9 Recognition Flowchart (Quick Reference)

```
Is it about a CONTIGUOUS subarray/substring with a condition?
   → Sliding Window

Is the array/list SORTED (or sortable) and you need pairs/triplets?
   → Two Pointers

Do you need "smallest/largest X such that a condition holds," and
feasibility is monotonic?
   → Binary Search on Answer

Do you need O(1) lookups for "have I seen this" / "what's the complement"?
   → Hashing

Do you need ALL combinations/permutations/subsets, or to satisfy
constraints via trial and error?
   → Backtracking

Does your brute-force recursion recompute identical (state) many times?
   → Dynamic Programming (memoization → tabulation)

Is it a tree, and do you need info from children before deciding at
the parent?
   → Bottom-up (post-order) DFS

Do you need the SHORTEST path in an unweighted graph, or level-by-level
processing?
   → BFS

Do you need to explore ALL paths / check connectivity / detect cycles?
   → DFS

Do you have prerequisites/dependencies and need a valid order?
   → Topological Sort

Do you have incremental "are these connected" queries?
   → Union-Find

Do you need the running Kth largest/smallest, or a running median?
   → Heap / Two-Heap Pattern

Do you need prefix/word lookups?
   → Trie

Are intervals overlapping/merging?
   → Sort + Sweep Line

Is N ≤ ~20 and you need to consider all subsets of items?
   → Bitmask DP
```

---

*End of playbook. Return to Section 2 for your Day 1 starting point, and to Section 3 for the exact 12-step workflow to apply to every problem from here forward.*
