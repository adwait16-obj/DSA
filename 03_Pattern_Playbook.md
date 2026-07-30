# SECTION 6 — EVERY PATTERN EXPLAINED

Each pattern below follows the same structure: **Intuition → Recognition Signs → Template → Dry Run → Complexity → Common Mistakes → Optimization Notes → Variants → Interview Tips.**

---

## 6.1 Sliding Window

**Intuition:** Imagine a physical window sliding over an array/string. Instead of recomputing a sum/count/frequency from scratch for every possible window (O(n²) or worse), you *maintain* it incrementally: add the new element entering the window, remove the element leaving it. The window's right edge always moves forward; the left edge moves forward only when a constraint is violated.

**Recognition signs:** "contiguous subarray/substring," "longest/shortest/maximum/minimum window satisfying condition," constraints like "at most K distinct," "no repeating characters."

**Template (variable window):**
```python
def sliding_window(s):
    left = 0
    window_state = {}   # or a running sum/count
    best = 0
    for right in range(len(s)):
        # 1. Add s[right] into window_state
        window_state[s[right]] = window_state.get(s[right], 0) + 1

        # 2. Shrink from the left while window is invalid
        while window_is_invalid(window_state):
            window_state[s[left]] -= 1
            if window_state[s[left]] == 0:
                del window_state[s[left]]
            left += 1

        # 3. Update the answer using the now-valid window [left, right]
        best = max(best, right - left + 1)
    return best
```

**Dry run:** `s = "abcabcbb"` (Longest Substring Without Repeating Characters). right=0..3 window grows to "abca" → invalid (duplicate 'a') → shrink left until "bca" → valid, length 3. Continue: window becomes "bcab" invalid → shrink to "cab" → etc. Best ends up 3 ("abc").

**Complexity:** O(n) time (each element enters and leaves the window at most once), O(k) space for the window state (k = alphabet/distinct elements).

**Common mistakes:** Forgetting to shrink after adding; recomputing window sum from scratch each step (defeats the point); off-by-one in window length (`right - left + 1`, not `right - left`).

**Optimization notes:** For "at most K" style constraints, compute `atMost(K) - atMost(K-1)` to get "exactly K" — a very common trick (see Subarrays with K Different Integers).

**Variants:** Fixed-size window (window length is given), variable-size window (window grows/shrinks based on a condition), two simultaneous windows (rare, e.g. sliding window median with two heaps).

**Interview tips:** Say out loud: "Since we need a *contiguous* subarray/substring with a monotonic condition (adding an element never makes things easier), sliding window applies." That sentence alone signals strong pattern recognition to an interviewer.

---

## 6.2 Fast-Slow Pointer (Floyd's Cycle Detection)

**Intuition:** Two runners on a track, one twice as fast as the other. If the track is a loop, the fast runner eventually laps the slow one — they meet. If there's no loop, the fast runner simply finishes first (hits null).

**Recognition signs:** Linked list problems mentioning "cycle," "middle of list," "happy number," anything where you need the midpoint without knowing length in advance.

**Template:**
```python
def has_cycle(head):
    slow, fast = head, head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

**Dry run:** List `1→2→3→4→2` (cycle back to node value 2). slow moves 1 step, fast moves 2 steps per iteration. They eventually land on the same node inside the loop — cycle confirmed.

**Complexity:** O(n) time, O(1) space — this is the entire reason this pattern exists (a hash-set visited-check would also work but costs O(n) space).

**Common mistakes:** Checking `fast.next.next` without first confirming `fast.next` isn't null (crash); confusing "find middle" (stop when `fast` or `fast.next` is null) with "find cycle start" (needs a second pointer reset to `head` after first meeting).

**Variants:** Finding the start of a cycle (reset one pointer to head, advance both by 1 until they meet again — mathematically guaranteed to meet at the cycle start), finding the middle of a list, detecting cycles in functional graphs (Happy Number).

**Interview tips:** If asked to solve with O(1) space, fast-slow pointer is almost always the intended answer over a hash set.

---

## 6.3 Two Pointers

**Intuition:** When data is sorted (or can be sorted), you can often avoid nested loops by starting pointers at both ends and moving them based on a comparison, eliminating a whole search space per step instead of one element per step.

**Recognition signs:** "sorted array," "pair/triplet with sum," "palindrome check," "merge two sorted structures," "in-place partition."

**Template (opposite-direction):**
```python
def two_pointer(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        curr = arr[left] + arr[right]
        if curr == target:
            return [left, right]
        elif curr < target:
            left += 1     # need a bigger sum
        else:
            right -= 1    # need a smaller sum
    return [-1, -1]
```

**Dry run:** `arr = [2,7,11,15], target=9`. left=0,right=3: 2+15=17>9 → right-- . left=0,right=2: 2+11=13>9 → right--. left=0,right=1: 2+7=9 → found.

**Complexity:** O(n) time after an O(n log n) sort (if not already sorted), O(1) extra space.

**Common mistakes:** Applying two pointers to unsorted data expecting correctness; not handling duplicate values causing repeated identical results (need explicit dedup logic in problems like 3Sum).

**Variants:** Same-direction (slow/fast writer-reader, e.g. Remove Duplicates), opposite-direction (Two Sum II, Container With Most Water), three-pointer (3Sum built on top of two-pointer inside a loop).

**Interview tips:** Always ask/confirm "is the array sorted, or can I sort it?" before committing to two pointers — sorting changes complexity and can change output order requirements.

---

## 6.4 Prefix Sum / Difference Array

**Intuition:** If you need repeated range-sum queries, precompute cumulative sums once so any range sum becomes a subtraction: `sum(i,j) = prefix[j] - prefix[i-1]`. The difference array is the inverse trick: for repeated *range updates*, mark only the boundaries and reconstruct via prefix sum at the end.

**Recognition signs:** "subarray sum equals K," "range sum queries," "number of subarrays with property X," repeated interval increment operations.

**Template (prefix sum + hashmap for subarray count):**
```python
def subarray_sum_equals_k(nums, k):
    prefix_sum = 0
    count = 0
    seen = {0: 1}  # prefix_sum 0 occurs once (before array starts)
    for num in nums:
        prefix_sum += num
        count += seen.get(prefix_sum - k, 0)
        seen[prefix_sum] = seen.get(prefix_sum, 0) + 1
    return count
```

**Dry run:** `nums=[1,1,1], k=2`. prefix sums: 1,2,3. At prefix=2, we look for `2-2=0` in seen (yes, count 1) → count=1. At prefix=3, look for `3-2=1` (yes, seen once) → count=2. Answer: 2 (subarrays [1,1] at index 0-1 and 1-2).

**Complexity:** O(n) time, O(n) space for the hashmap version; O(1) extra space for pure range-sum-query prefix arrays.

**Common mistakes:** Forgetting to seed `seen = {0: 1}` (misses subarrays starting at index 0); off-by-one when converting between 0-indexed prefix arrays and inclusive ranges.

**Variants:** 2D prefix sum (image/matrix range sums), difference arrays for range-update problems, prefix XOR for XOR-based subarray problems.

---

## 6.5 Monotonic Stack

**Intuition:** Maintain a stack that is always increasing or always decreasing. When a new element violates the order, you know exactly which earlier elements it "resolves" (e.g., "this is the next greater element for everything I just popped").

**Recognition signs:** "next greater/smaller element," "daily temperatures," "largest rectangle in histogram," "span" problems.

**Template (next greater element):**
```python
def next_greater(nums):
    result = [-1] * len(nums)
    stack = []  # stores indices, values decreasing bottom to top
    for i, num in enumerate(nums):
        while stack and nums[stack[-1]] < num:
            idx = stack.pop()
            result[idx] = num
        stack.append(i)
    return result
```

**Dry run:** `nums=[2,1,2,4,3]`. i=0: stack=[0]. i=1 (1<2): stack=[0,1]. i=2 (2): pop idx1(1<2→result[1]=2), top idx0 val2 not<2 stop; stack=[0,2]. i=3(4): pop idx2(2<4→result[2]=4), pop idx0(2<4→result[0]=4); stack=[3]. i=4(3): 4 not<3; stack=[3,4]. Result: [4,2,4,-1,-1].

**Complexity:** O(n) time — each element is pushed and popped at most once. O(n) space.

**Common mistakes:** Storing values instead of indices when you need positions/distances; using `<` vs `<=` incorrectly (changes behavior on duplicate values).

**Variants:** Monotonic increasing stack (for "next smaller"), monotonic queue (sliding window max/min — same idea but elements can also expire from the front).

---

## 6.6 Monotonic Queue (Deque)

**Intuition:** Extension of monotonic stack for sliding window problems: you need the max/min of a moving window, but elements also need to *expire* when they fall outside the window — a stack alone can't remove from the back.

**Recognition signs:** "sliding window maximum/minimum."

**Template:**
```python
from collections import deque
def sliding_window_max(nums, k):
    dq = deque()  # stores indices, values decreasing
    result = []
    for i, num in enumerate(nums):
        while dq and nums[dq[-1]] < num:
            dq.pop()
        dq.append(i)
        if dq[0] <= i - k:      # expire out-of-window index
            dq.popleft()
        if i >= k - 1:
            result.append(nums[dq[0]])
    return result
```

**Complexity:** O(n) time, O(k) space.

**Common mistakes:** Expiring by value instead of index (can't tell which occurrence expired); forgetting to check expiry before recording the answer.

---

## 6.7 Heap / Priority Queue

**Intuition:** When you repeatedly need "the current min/max" while inserting arbitrary new elements, a heap gives O(log n) insert/remove-extreme, versus O(n) for a sorted list re-insertion.

**Recognition signs:** "kth largest/smallest," "top K frequent," "merge K sorted lists," "median of a stream," any greedy scheduling with "always pick the smallest/largest available."

**Template (Top-K using a min-heap of size K):**
```python
import heapq
def top_k_frequent(nums, k):
    freq = {}
    for n in nums:
        freq[n] = freq.get(n, 0) + 1
    heap = []
    for num, count in freq.items():
        heapq.heappush(heap, (count, num))
        if len(heap) > k:
            heapq.heappop(heap)
    return [num for count, num in heap]
```

**Complexity:** O(n log k) time (much better than O(n log n) full sort when k << n), O(k) space.

**Common mistakes:** Using a heap of size n (sorting) when size-k heap solves it faster; Python only has min-heap, so max-heap behavior needs negation of values.

**Variants:** Two-heap pattern (median of stream: a max-heap for the lower half, min-heap for the upper half, kept balanced).

---

## 6.8 Greedy

**Intuition:** At each step, make the locally optimal choice, trusting (and ideally *proving*, via an exchange argument) that local optimality composes into global optimality. Not all problems allow this — greedy requires the "greedy choice property" and "optimal substructure."

**Recognition signs:** "maximum/minimum number of," "schedule/interval," "can you reach," phrased as a single pass with no need to reconsider past decisions.

**Exchange argument sanity check:** Before coding, ask: "If I swap my greedy choice with any other valid choice, does the answer get worse or stay the same, never better?" If yes, greedy is safe.

**Template (interval scheduling, max non-overlapping):**
```python
def max_non_overlapping(intervals):
    intervals.sort(key=lambda x: x[1])   # sort by END time
    count = 0
    last_end = float('-inf')
    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end
    return count
```

**Why sort by end, not start:** Ending earliest leaves maximum room for future intervals — this is the exchange argument in one sentence.

**Complexity:** O(n log n) (dominated by sort), O(1) extra space.

**Common mistakes:** Assuming greedy works without checking the exchange argument (many students apply greedy to problems that actually require DP); sorting by the wrong key (start vs. end vs. duration).

---

## 6.9 Merge Intervals / Sweep Line

**Intuition:** Sort events by position, then sweep left to right maintaining running state (active count, merged boundaries). This converts 2D interval overlap reasoning into a 1D linear scan.

**Recognition signs:** "merge intervals," "meeting rooms," "employee free time," "skyline problem."

**Template (merge):**
```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

**Complexity:** O(n log n) time, O(n) space.

**Common mistakes:** Forgetting to sort first; using `<` instead of `<=` for the overlap check (changes whether touching intervals merge).

---

## 6.10 Binary Search (Classic + On Answer)

**Intuition (classic):** Repeatedly halve a *sorted* search space by comparing the midpoint to the target.

**Intuition (on answer):** Many optimization problems ("minimum X such that condition holds") have a **monotonic feasibility function** — once a value of X works, every larger (or smaller) value also works. You binary search over the *answer space*, not the input array, using a feasibility check as your comparison.

**Recognition signs (on-answer specifically):** "minimize the maximum," "maximize the minimum," "smallest value such that you can...," feasibility can be checked in O(n) or O(n log n).

**Template (classic):**
```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

**Template (on answer):**
```python
def binary_search_on_answer(lo, hi, feasible):
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid          # mid works, try smaller
        else:
            lo = mid + 1      # mid doesn't work, need bigger
    return lo
```

**Dry run (Koko Eating Bananas):** feasible(speed) = "can Koko eat all bananas in h hours at this speed?" Binary search speed between 1 and max(piles). At each mid speed, compute hours needed; if ≤ h, shrink hi; else raise lo. Converges to minimum feasible speed.

**Complexity:** O(log n) for classic; O(n log(range)) for on-answer (n for each feasibility check, log(range) iterations).

**Common mistakes:** `mid = (lo+hi)//2` can overflow in other languages (use `lo + (hi-lo)//2`); infinite loops from not shrinking the search space (`hi = mid` vs `hi = mid - 1` must match your invariant exactly); off-by-one when the answer could equal `lo` or `hi`.

---

## 6.11 DFS (Depth-First Search)

**Intuition:** Go as deep as possible along one branch before backtracking — natural fit for recursion and the call stack. Good for exploring all paths, detecting structure (cycles, connectivity), and problems phrased "does there exist a path."

**Recognition signs:** Trees (any traversal), "number of islands," "all paths," "can you reach," connectivity questions.

**Template (grid DFS):**
```python
def dfs(grid, r, c, visited):
    if r < 0 or r >= len(grid) or c < 0 or c >= len(grid[0]):
        return
    if (r, c) in visited or grid[r][c] == 0:
        return
    visited.add((r, c))
    for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
        dfs(grid, r+dr, c+dc, visited)
```

**Complexity:** O(V+E) for graphs, O(n) for trees (n = nodes). Space O(H) for recursion stack (H = height/depth).

**Common mistakes:** Missing boundary checks before recursing (index errors); forgetting the visited set (infinite recursion on cycles); stack overflow on very deep/skewed trees — consider iterative DFS with an explicit stack for very large inputs.

---

## 6.12 BFS (Breadth-First Search)

**Intuition:** Explore level by level using a queue — guarantees the *shortest path* in an unweighted graph, because you exhaust all distance-1 nodes before any distance-2 node.

**Recognition signs:** "shortest path" (unweighted), "minimum number of steps/moves," "level order," "rotting oranges"-style multi-source spread.

**Template:**
```python
from collections import deque
def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    distance = {start: 0}
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)
    return distance
```

**Complexity:** O(V+E) time, O(V) space.

**Common mistakes:** Using DFS when shortest path is required (DFS doesn't guarantee shortest); marking visited when *popped* instead of when *pushed* (causes duplicate queue entries and wasted work); forgetting multi-source BFS starts with ALL sources in the queue simultaneously, not one at a time.

---

## 6.13 Topological Sort

**Intuition:** Order nodes so every directed edge u→v has u before v. Only possible on a DAG (Directed Acyclic Graph) — if a cycle exists, no valid ordering exists, which doubles as a cycle-detection technique.

**Recognition signs:** "course prerequisites," "build order," "task scheduling with dependencies," "alien dictionary."

**Template (Kahn's algorithm, BFS-based):**
```python
from collections import deque
def topo_sort(n, edges):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1
    queue = deque([i for i in range(n) if indegree[i] == 0])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)
    return order if len(order) == n else []  # empty = cycle detected
```

**Complexity:** O(V+E) time and space.

**Common mistakes:** Not detecting a cycle (always check `len(order) == n` at the end); building the graph in the wrong direction (prerequisite → course, not course → prerequisite, or vice versa depending on problem phrasing — always re-derive from the problem statement).

---

## 6.14 Union-Find (Disjoint Set Union)

**Intuition:** Maintain groups of connected elements. `find(x)` tells you which group x belongs to (via its "representative"); `union(x,y)` merges two groups. With path compression and union by rank, both operations become nearly O(1) amortized.

**Recognition signs:** "number of connected components," "redundant connection," "accounts merge," any incremental connectivity question ("are these two eventually connected after all these union operations?").

**Template:**
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False  # already connected -> this edge creates a cycle
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True
```

**Complexity:** O(α(n)) per operation amortized (α = inverse Ackermann, effectively constant), O(n) space.

**Common mistakes:** Forgetting path compression (degrades to O(n) per find on skewed trees); forgetting union by rank/size (same issue).

---

## 6.15 Trie (Prefix Tree)

**Intuition:** A tree where each path from root to a node represents a prefix. Enables O(L) prefix/word lookup (L = word length) regardless of how many words are stored — far better than scanning a word list.

**Recognition signs:** "prefix," "autocomplete," "word search with dictionary," "implement a dictionary/spell-checker."

**Template:**
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end
```

**Complexity:** O(L) per insert/search (L = word length), O(total characters stored) space.

**Common mistakes:** Not marking `is_end` correctly (confuses "prefix exists" with "word exists"); using a fixed-size array of 26 children when the alphabet is larger/unknown (use a dict instead).

---

## 6.16 Backtracking

**Intuition:** Systematic trial-and-error: build a partial solution, and the moment it becomes invalid (or you've explored it fully), undo the last choice and try the next option. This explores the full solution space of combinations/permutations while pruning invalid branches early.

**Recognition signs:** "all possible," "all combinations/permutations/subsets," "N-Queens," "Sudoku," constraint satisfaction.

**Template:**
```python
def backtrack(path, choices, result):
    if is_complete(path):
        result.append(path[:])   # copy!
        return
    for choice in choices:
        if not is_valid(path, choice):
            continue
        path.append(choice)          # choose
        backtrack(path, remaining_choices(choices, choice), result)  # explore
        path.pop()                   # un-choose (backtrack)
```

**Complexity:** Typically exponential (O(2ⁿ) for subsets, O(n!) for permutations) — backtracking's value is in *pruning* this space early, not eliminating the exponential nature.

**Common mistakes:** Forgetting `path.pop()` (corrupts subsequent branches); appending `path` instead of `path[:]` (stores a reference that later mutates); not pruning early when a partial state is already invalid (wastes huge amounts of time).

---

## 6.17 Memoization vs. Tabulation (Dynamic Programming)

**Intuition:** Both solve problems with **overlapping subproblems** and **optimal substructure**. Memoization = recursion + a cache (top-down, "lazy" — only computes what's needed). Tabulation = iterative array-filling (bottom-up, "eager" — computes every subproblem in dependency order).

**Recognition signs:** A brute-force recursive solution that recomputes the same `(state)` many times; "count the number of ways," "minimum/maximum cost to reach," "can you achieve X."

**How to find the recurrence (the actual skill):** Write the brute-force recursion FIRST. Identify what changes between recursive calls — that's your "state." Identify the recursive relationship between a state and smaller states — that's your recurrence.

**Template (top-down memoization — Coin Change):**
```python
def coin_change(coins, amount, memo={}):
    if amount == 0:
        return 0
    if amount < 0:
        return float('inf')
    if amount in memo:
        return memo[amount]
    best = float('inf')
    for coin in coins:
        result = coin_change(coins, amount - coin, memo)
        if result != float('inf'):
            best = min(best, result + 1)
    memo[amount] = best
    return best
```

**Template (bottom-up tabulation — same problem):**
```python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], dp[a - coin] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

**Complexity:** Both O(states × transitions) time. Tabulation typically has better constant factors (no recursion overhead) and lets you optimize space (rolling array) more easily.

**Common mistakes:** Wrong dimension order in multi-dimensional DP tables; forgetting base cases; not identifying that a problem even IS a DP problem (missing the "overlapping subproblems" signal and instead trying pure greedy or brute force).

---

## 6.18 State Compression / Bitmask DP

**Intuition:** When a subproblem's state includes "which subset of a small set (N ≤ ~20) has been used/visited," represent that subset as a bitmask (integer). This turns a set of exponentially many states into array indices you can DP over directly.

**Recognition signs:** N ≤ 20 explicitly in constraints, "visit all," "assign each," Traveling-Salesman-style problems.

**Template (skeleton, TSP-style):**
```python
def tsp(n, dist):
    dp = [[float('inf')] * n for _ in range(1 << n)]
    dp[1][0] = 0  # start at city 0, only city 0 visited
    for mask in range(1 << n):
        for u in range(n):
            if not (mask & (1 << u)) or dp[mask][u] == float('inf'):
                continue
            for v in range(n):
                if mask & (1 << v):
                    continue
                new_mask = mask | (1 << v)
                dp[new_mask][v] = min(dp[new_mask][v], dp[mask][u] + dist[u][v])
    return min(dp[(1 << n) - 1][u] + dist[u][0] for u in range(n))
```

**Complexity:** O(2ⁿ × n²) — only tractable for N ≤ ~20.

**Common mistakes:** Attempting bitmask DP for N > ~22 (state space explodes, TLE guaranteed); off-by-one errors in bit indexing.

---

## 6.19 Kadane's Algorithm

**Intuition:** For "maximum subarray sum," track the best sum *ending exactly at the current index*. At each step, decide: extend the previous subarray, or start fresh here (if the running sum has gone negative, it's dragging you down — abandon it).

**Template:**
```python
def max_subarray(nums):
    best = curr = nums[0]
    for num in nums[1:]:
        curr = max(num, curr + num)
        best = max(best, curr)
    return best
```

**Complexity:** O(n) time, O(1) space.

**Common mistakes:** Initializing `best = 0` instead of `nums[0]` (fails on all-negative arrays); forgetting this is really a 1D DP problem in disguise (`dp[i] = max(nums[i], dp[i-1]+nums[i])`).

---

## 6.20 KMP / Z-Algorithm / Rabin-Karp (String Matching)

**Intuition:** Naive substring search re-checks characters it's already seen after a mismatch, costing O(n·m). These algorithms precompute information about the pattern itself so mismatches let you skip ahead intelligently instead of restarting.

- **KMP:** Precomputes a "failure function" — for each prefix of the pattern, the length of the longest proper prefix that's also a suffix. On mismatch, jump using this table instead of restarting from scratch.
- **Z-Algorithm:** Computes, for every position in a string, the length of the longest substring starting there that matches the string's prefix. Useful for pattern matching by concatenating `pattern + separator + text`.
- **Rabin-Karp:** Uses a rolling hash to compare pattern hash against every window's hash in O(1) per shift, verifying full match only on hash collision.

**Recognition signs:** "find all occurrences of a pattern in a text," "longest prefix which is also suffix," constraints too large for naive O(n·m) matching.

**Complexity:** All three achieve O(n+m) time versus naive O(n·m).

**Common mistakes:** Off-by-one in failure function construction (KMP); hash collisions not verified with actual string comparison (Rabin-Karp) — always double check on hash match, don't trust the hash alone.

**Interview tips:** These are lower-frequency in interviews than the patterns above. Prioritize understanding *what problem they solve and why they're faster* over memorizing full implementations — most interviewers accept "I'd use KMP here because..." with a correct high-level explanation plus a working (even if not fully optimized) solution.

---

## 6.21 LCA, Euler Tour, Segment Tree, Fenwick Tree (Advanced/Supplementary)

These appear in a minority of interviews (mostly senior/staff-level or company-specific, e.g., some quant/infra teams) but are worth recognizing:

- **LCA (Lowest Common Ancestor):** Given a tree, find the deepest node that is an ancestor of two given nodes. Basic approach: bottom-up DFS (see Section 5, Topic 15). Advanced approach for many repeated queries: binary lifting (precompute 2^k-th ancestors) for O(log n) per query.
- **Euler Tour:** Flatten a tree into an array via DFS entry/exit timestamps, turning subtree queries into range queries — often paired with a Segment Tree or Fenwick Tree.
- **Segment Tree:** A binary tree over an array supporting O(log n) range queries (sum/min/max) AND O(log n) point/range updates — use when the array is *mutable* and you need repeated range queries (prefix sums alone fail once updates are required).
- **Fenwick Tree (Binary Indexed Tree):** A more memory/implementation-light structure than a segment tree, typically used for prefix-sum-with-updates.

**Interview tips:** For a 30-day, interview-focused plan these are the *lowest priority* content — the roadmap places them at the very end (Day 27, supplementary) deliberately. Recognize the trigger ("range query + point update" → Fenwick/Segment Tree) and know the high-level idea; deep implementation mastery is optional unless targeting a company/team known for testing this explicitly.

---

## 6.22 Recursion → Backtracking → DP: How They Relate (Summary Mental Model)

This is the single most important mental model tying together Sections 6.16–6.18:

```
Plain Recursion
     │  (explore every branch, don't need to keep valid partial state around)
     ▼
Backtracking
     │  (same recursion tree, but same subproblem never repeats meaningfully →
     │   nothing to cache; OR different problem entirely: overlapping subproblems appear)
     ▼
Memoization (top-down DP)
     │  (convert to iterative, fill in dependency order)
     ▼
Tabulation (bottom-up DP)
     │  (if only the last row/few states are needed)
     ▼
Space-Optimized DP (rolling array)
```

When you sit down to a new problem and your brute force is recursive, always ask: **"Do identical (state) arguments recur across different branches of my recursion tree?"** If yes → DP applies, move top-down first, then convert to bottom-up. If no (every path through the tree is genuinely unique) → it's pure backtracking/exhaustive search, and DP will not help.
