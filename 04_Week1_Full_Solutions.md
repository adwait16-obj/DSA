# SECTION 7 — EVERY PROBLEM SOLVED (WEEK 1 — FULL DEPTH TEMPLATE)

> **Scope note:** This file fully solves the core Week 1 problems (Days 1–5) end to end, in the exact depth format used for all 300 problems: problem summary → intuition → brute force → optimized approach → why the optimization works → algorithm → dry run → complexity → common mistakes → alternative methods → Python/C++/Java code → revision notes → pattern tags → interview follow-ups. Weeks 2–4 follow this identical template and are generated as a continuation (see closing note).

---

## DAY 1 — ARRAYS

### Problem 1: Maximum Subarray (LeetCode 53, Medium)

**Problem statement summary:** Given an integer array, find the contiguous subarray with the largest sum and return that sum.

**Intuition:** At each index, you're really asking: "Is it better to extend the subarray ending at the previous index, or start fresh here?" A running negative sum only hurts future sums, so you abandon it.

**Brute force approach:** Try every pair of start/end indices, sum each subarray, track the max. O(n²) (or O(n³) if you don't precompute running sums within the pair loop).

**Optimized approach:** Kadane's Algorithm — track `curr_sum` = best sum ending at the current index. `curr_sum = max(nums[i], curr_sum + nums[i])`. Track a running `best`.

**Why the optimization works:** This is DP in disguise: `dp[i] = max(nums[i], dp[i-1] + nums[i])`. Since `dp[i]` only depends on `dp[i-1]`, we don't need an array — just one rolling variable.

**Algorithm:**
1. Initialize `curr = best = nums[0]`.
2. For each subsequent number: `curr = max(num, curr + num)`.
3. `best = max(best, curr)`.
4. Return `best`.

**Dry run:** `nums = [-2,1,-3,4,-1,2,1,-5,4]`
| i | num | curr | best |
|---|---|---|---|
|0|-2|-2|-2|
|1|1|max(1,-1)=1|1|
|2|-3|max(-3,-2)=-2|1|
|3|4|max(4,2)=4|4|
|4|-1|max(-1,3)=3|4|
|5|2|max(2,5)=5|5|
|6|1|max(1,6)=6|6|
|7|-5|max(-5,1)=1|6|
|8|4|max(4,5)=5|6|

Answer: **6** (subarray `[4,-1,2,1]`).

**Complexity:** Time O(n), Space O(1).

**Common mistakes:** Initializing `best = 0` (fails if all numbers are negative — always seed with `nums[0]`); forgetting this reduces to a 1-variable DP and instead writing nested loops.

**Alternative methods:** Divide and conquer (O(n log n) — split array, recurse on each half, handle the cross-midpoint case); prefix-sum + minimum-prefix tracking (equivalent to Kadane algebraically).

**Python:**
```python
def maxSubArray(nums):
    curr = best = nums[0]
    for num in nums[1:]:
        curr = max(num, curr + num)
        best = max(best, curr)
    return best
```

**C++:**
```cpp
int maxSubArray(vector<int>& nums) {
    int curr = nums[0], best = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        curr = max(nums[i], curr + nums[i]);
        best = max(best, curr);
    }
    return best;
}
```

**Java:**
```java
public int maxSubArray(int[] nums) {
    int curr = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        curr = Math.max(nums[i], curr + nums[i]);
        best = Math.max(best, curr);
    }
    return best;
}
```

**Revision notes:** This is the canonical "1D running-state DP" problem — same shape reappears in Maximum Product Subarray (track running min AND max because negatives flip sign) and House Robber (track two rolling states).

**Pattern tags:** Kadane's Algorithm, 1D DP.

**Interview follow-ups:** "Return the actual subarray, not just the sum" (track start/end indices alongside curr); "What if the array is empty?" (clarify constraints — LeetCode guarantees non-empty); "Can you do it with divide and conquer?" (shows algorithmic range).

---

### Problem 2: Best Time to Buy and Sell Stock (LeetCode 121, Easy)

**Problem statement summary:** Given daily stock prices, find the maximum profit from one buy and one later sell.

**Intuition:** For each day (as a potential sell day), the best possible profit uses the *minimum price seen so far* as the buy day. Track the running minimum as you scan once.

**Brute force approach:** Try every pair (buy day i, sell day j > i), compute profit, track max. O(n²).

**Optimized approach:** Single pass, tracking `min_price_so_far` and `max_profit`.

**Why the optimization works:** You never need to reconsider a "worse" minimum once you've seen a better one — the optimal buy day for any future sell day is always the cheapest day before it, which a running minimum captures without recomputation.

**Algorithm:**
1. `min_price = prices[0]`, `max_profit = 0`.
2. For each price: `max_profit = max(max_profit, price - min_price)`; then `min_price = min(min_price, price)`.

**Dry run:** `prices = [7,1,5,3,6,4]`
| price | min_price | profit candidate | max_profit |
|---|---|---|---|
|7|7|0|0|
|1|1|0|0|
|5|1|4|4|
|3|1|2|4|
|6|1|5|5|
|4|1|3|5|

Answer: **5**.

**Complexity:** Time O(n), Space O(1).

**Common mistakes:** Updating `min_price` before computing profit on the same day (would allow buying and selling same day, which is fine here since profit=0 anyway, but breaks logic in variants); confusing this with the "multiple transactions allowed" variant (Best Time II), which is a greedy sum-of-positive-differences problem instead.

**Alternative methods:** This is also Kadane's algorithm on the array of day-to-day price differences (`prices[i] - prices[i-1]`) — maximum subarray sum of differences equals maximum single-transaction profit.

**Python:**
```python
def maxProfit(prices):
    min_price = prices[0]
    max_profit = 0
    for price in prices[1:]:
        max_profit = max(max_profit, price - min_price)
        min_price = min(min_price, price)
    return max_profit
```

**C++:**
```cpp
int maxProfit(vector<int>& prices) {
    int minPrice = prices[0], maxProfit = 0;
    for (int i = 1; i < prices.size(); i++) {
        maxProfit = max(maxProfit, prices[i] - minPrice);
        minPrice = min(minPrice, prices[i]);
    }
    return maxProfit;
}
```

**Java:**
```java
public int maxProfit(int[] prices) {
    int minPrice = prices[0], maxProfit = 0;
    for (int i = 1; i < prices.length; i++) {
        maxProfit = Math.max(maxProfit, prices[i] - minPrice);
        minPrice = Math.min(minPrice, prices[i]);
    }
    return maxProfit;
}
```

**Revision notes:** Base case for the entire "Buy/Sell Stock" DP family (I–IV, with cooldown, with fee). Master this one cold before Day 25–26 state-machine DP variants.

**Pattern tags:** Single-pass tracking, Kadane's-adjacent.

**Interview follow-ups:** "What if you can make two transactions?" (state-machine DP, Day 26); "What if there's a transaction fee?" (subtract fee at sell step).

---

## DAY 2 — HASHING

### Problem 3: Two Sum (LeetCode 1, Easy)

**Problem statement summary:** Given an array and a target, return indices of the two numbers that add up to target.

**Intuition:** For each number, its "partner" (target − number) is a fixed, computable value. Instead of searching for that partner with a nested loop, store seen numbers in a hash map for O(1) lookup.

**Brute force approach:** Nested loop checking every pair. O(n²) time, O(1) space.

**Optimized approach:** Single pass with a hash map storing `value → index`. For each number, check if its complement is already in the map.

**Why the optimization works:** Trades space for time — hashing turns "does this value exist among numbers I've seen" from an O(n) scan into an O(1) average lookup.

**Algorithm:**
1. Create empty map `seen`.
2. For each index i, value v: if `target - v` in `seen`, return `[seen[target-v], i]`.
3. Else, `seen[v] = i`.

**Dry run:** `nums=[2,7,11,15], target=9`. i=0,v=2: need 7, not in seen; seen={2:0}. i=1,v=7: need 2, in seen! Return [0,1].

**Complexity:** Time O(n), Space O(n).

**Common mistakes:** Using the same element twice (checking complement before adding current value avoids this); assuming multiple valid pairs need to be returned (problem guarantees exactly one solution).

**Alternative methods:** Sort + two pointers gives O(n log n) time, O(1) extra space, but loses original indices unless you store them alongside values before sorting.

**Python:**
```python
def twoSum(nums, target):
    seen = {}
    for i, v in enumerate(nums):
        if target - v in seen:
            return [seen[target - v], i]
        seen[v] = i
    return []
```

**C++:**
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int,int> seen;
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

**Java:**
```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer,Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (seen.containsKey(complement)) return new int[]{seen.get(complement), i};
        seen.put(nums[i], i);
    }
    return new int[]{};
}
```

**Revision notes:** The archetype hashing problem — every "complement lookup" problem (Two Sum variants, Four Sum II) is this exact idea generalized.

**Pattern tags:** Hashing, complement lookup.

**Interview follow-ups:** "What if the array is sorted?" (two pointers, O(1) space); "What if there are multiple valid answers, return all?" (need to handle duplicates carefully, possibly return pairs not indices).

---

### Problem 4: Group Anagrams (LeetCode 49, Medium)

**Problem statement summary:** Group an array of strings into sets of anagrams.

**Intuition:** Two strings are anagrams iff they have identical character frequency (or identical sorted form). Use that canonical form as a hash map key.

**Brute force approach:** For each string, compare against every group's representative via frequency check. O(n² · k) where k = string length.

**Optimized approach:** Map each string to a canonical key (sorted string, or a frequency-count tuple) and group by that key in a single pass.

**Why the optimization works:** Turns an O(n²) all-pairs comparison into an O(n) grouping problem by giving every anagram the exact same hashable signature.

**Algorithm:**
1. For each string, compute `key = ''.join(sorted(string))` (or a 26-length frequency tuple for O(k) instead of O(k log k)).
2. Append the string to `groups[key]`.
3. Return `groups.values()`.

**Dry run:** `["eat","tea","tan","ate","nat","bat"]`. Sorted keys: "aet"→[eat,tea,ate], "ant"→[tan,nat], "abt"→[bat]. Output: 3 groups.

**Complexity:** Time O(n · k log k) with sorted-string key (k = avg string length), or O(n · k) using a frequency-count key. Space O(n · k).

**Common mistakes:** Using a mutable list as a dict key (must convert frequency counts to an immutable tuple); assuming case-sensitivity/whitespace won't matter without checking constraints.

**Alternative methods:** Frequency-count key (26-tuple of character counts) avoids the sort, improving to O(k) per string — better for long strings.

**Python:**
```python
from collections import defaultdict
def groupAnagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        key = tuple(sorted(s))
        groups[key].append(s)
    return list(groups.values())
```

**C++:**
```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    for (auto& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        groups[key].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& [k, v] : groups) result.push_back(v);
    return result;
}
```

**Java:**
```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
```

**Revision notes:** Canonical-form hashing reappears constantly (Group Shifted Strings, Word Pattern). Practice recognizing "these items are equivalent under some transformation" → hash the canonical transformed form.

**Pattern tags:** Hashing, canonical signature.

**Interview follow-ups:** "Optimize for very long strings" (frequency-count key over sort); "What about Unicode?" (frequency map instead of fixed 26-array).

---

## DAY 3 — BINARY SEARCH

### Problem 5: Binary Search Template (LeetCode 704, Easy)

**Problem statement summary:** Given a sorted array and target, return its index or -1.

**Intuition:** Repeatedly eliminate half the remaining search space by comparing the middle element to the target.

**Brute force approach:** Linear scan, O(n).

**Optimized approach:** Classic binary search, O(log n).

**Why the optimization works:** Sorted order guarantees that if `arr[mid] < target`, the entire left half (including mid) can be discarded — same logic mirrored for the right half.

**Algorithm:**
1. `lo=0, hi=len(arr)-1`.
2. While `lo <= hi`: compute `mid`; compare; narrow the range.
3. Return -1 if not found.

**Dry run:** `arr=[-1,0,3,5,9,12], target=9`. lo=0,hi=5,mid=2(val 3)<9→lo=3. lo=3,hi=5,mid=4(val 9)==9→return 4.

**Complexity:** Time O(log n), Space O(1).

**Common mistakes:** `mid = (lo+hi)//2` risks overflow in fixed-width-integer languages — use `lo + (hi-lo)//2`; using `<` instead of `<=` in the while condition skips checking the final remaining candidate.

**Alternative methods:** Recursive binary search (same complexity, O(log n) extra space for call stack).

**Python:**
```python
def search(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

**C++:**
```cpp
int search(vector<int>& nums, int target) {
    int lo = 0, hi = nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

**Java:**
```java
public int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

**Revision notes:** This exact skeleton is the base for every binary search variant in this course — memorize it letter-perfect before Day 3 ends.

**Pattern tags:** Binary Search (classic).

**Interview follow-ups:** "Find first/last occurrence of target with duplicates" (boundary search variant — Problem 6).

---

### Problem 6: Search in Rotated Sorted Array (LeetCode 33, Medium)

**Problem statement summary:** A sorted array has been rotated at an unknown pivot. Find the target's index in O(log n).

**Intuition:** Even though the whole array isn't sorted, at least one half (left of mid or right of mid) always IS sorted. Determine which half is sorted, then check if the target lies within that half's range to decide which side to discard.

**Brute force approach:** Linear scan, O(n) — technically correct but violates the required complexity.

**Optimized approach:** Modified binary search with an extra "which half is sorted" check per iteration.

**Why the optimization works:** A rotated sorted array still has the property that splitting at any point leaves one contiguous sorted half — you just need to identify which one before applying standard binary-search elimination logic.

**Algorithm:**
1. `lo=0, hi=len(arr)-1`.
2. While `lo<=hi`: compute mid.
3. If `arr[mid]==target`: return mid.
4. If `arr[lo] <= arr[mid]` (left half sorted): if `arr[lo] <= target < arr[mid]`, search left (`hi=mid-1`), else search right (`lo=mid+1`).
5. Else (right half sorted): if `arr[mid] < target <= arr[hi]`, search right (`lo=mid+1`), else search left (`hi=mid-1`).

**Dry run:** `nums=[4,5,6,7,0,1,2], target=0`. lo=0,hi=6,mid=3(val7). Left half [4..7] sorted since arr[0]=4<=arr[3]=7. Is 4<=0<7? No → search right: lo=4. lo=4,hi=6,mid=5(val1). Left half [4..5] i.e. arr[4]=0<=arr[5]=1 sorted. Is 0<=0<1? Yes → search left: hi=4. lo=4,hi=4,mid=4(val0)==0 → return 4.

**Complexity:** Time O(log n), Space O(1).

**Common mistakes:** Using `<` instead of `<=` when checking `arr[lo] <= arr[mid]` (fails on 2-element sorted halves); forgetting this problem assumes **no duplicates** — with duplicates (LC 81), the sortedness check can be ambiguous and worst case degrades to O(n).

**Alternative methods:** Two-pass approach — first binary search to find the rotation pivot, then a standard binary search on the correct half. Works but is more code than the single-pass version above.

**Python:**
```python
def search(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:          # left half sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                              # right half sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

**C++:**
```cpp
int search(vector<int>& nums, int target) {
    int lo = 0, hi = nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

**Java:**
```java
public int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

**Revision notes:** The "identify the sorted half" trick generalizes to Find Minimum in Rotated Sorted Array and both rotated-array-with-duplicates variants.

**Pattern tags:** Binary Search (modified/rotated array).

**Interview follow-ups:** "What if there are duplicates?" (worst case becomes O(n) because you can't always tell which half is sorted when `arr[lo]==arr[mid]==arr[hi]`); "Find the rotation count" (equivalent to finding the index of the minimum element).

---

## DAY 4 — TWO POINTERS

### Problem 7: 3Sum (LeetCode 15, Medium)

**Problem statement summary:** Find all unique triplets in an array that sum to zero.

**Intuition:** Fix one number, then the problem reduces to Two Sum on the remaining sorted subarray, solvable with opposite-direction two pointers. Sorting first also makes duplicate-skipping straightforward.

**Brute force approach:** Three nested loops checking every triplet, O(n³), with a set to dedupe.

**Optimized approach:** Sort the array. For each index i (as the fixed first number), run two-pointer search on the remainder for pairs summing to `-nums[i]`.

**Why the optimization works:** Sorting converts the inner two-number search from O(n²) (brute nested loop) to O(n) (two pointers), and enables an easy adjacent-duplicate skip to avoid duplicate triplets without a hash set.

**Algorithm:**
1. Sort `nums`.
2. For i from 0 to n-3 (skip duplicate i's): set `left=i+1, right=n-1`.
3. While `left<right`: compute sum; if 0, record triplet and move both pointers inward (skipping duplicates); if sum<0, `left++`; if sum>0, `right--`.

**Dry run:** `nums=[-1,0,1,2,-1,-4]` → sorted `[-4,-1,-1,0,1,2]`. i=0(-4): left=1,right=5: -4-1+2=-3<0→left++. -4-1+2... continue; no triplet with -4 works to zero here. i=1(-1): left=2,right=5: -1-1+2=0 → record [-1,-1,2]; move left++,right--. left=3,right=4: -1+0+1=0 → record [-1,0,1]; move both. left=4,right=3, loop ends. i=2(-1) same as i=1 → skip (duplicate). i=3(0): left=4,right=5: 0+1+2=3>0→right--; loop ends. Result: `[[-1,-1,2],[-1,0,1]]`.

**Complexity:** Time O(n²) (O(n log n) sort + O(n) two-pointer scan per fixed i), Space O(1) extra (excluding output and sort space).

**Common mistakes:** Forgetting to skip duplicate values for `i`, `left`, and `right` (produces duplicate triplets); not sorting first (two pointers requires sorted order to work correctly).

**Alternative methods:** Hash-set based approach (fix two numbers with nested loop, hash-lookup the third) — O(n²) time but O(n) extra space and messier duplicate handling.

**Python:**
```python
def threeSum(nums):
    nums.sort()
    result = []
    n = len(nums)
    for i in range(n - 2):
        if i > 0 and nums[i] == nums[i-1]:
            continue
        left, right = i + 1, n - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left-1]:
                    left += 1
                while left < right and nums[right] == nums[right+1]:
                    right -= 1
            elif total < 0:
                left += 1
            else:
                right -= 1
    return result
```

**C++:**
```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    int n = nums.size();
    for (int i = 0; i < n - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;
        int left = i + 1, right = n - 1;
        while (left < right) {
            int total = nums[i] + nums[left] + nums[right];
            if (total == 0) {
                result.push_back({nums[i], nums[left], nums[right]});
                left++; right--;
                while (left < right && nums[left] == nums[left-1]) left++;
                while (left < right && nums[right] == nums[right+1]) right--;
            } else if (total < 0) left++;
            else right--;
        }
    }
    return result;
}
```

**Java:**
```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;
    for (int i = 0; i < n - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;
        int left = i + 1, right = n - 1;
        while (left < right) {
            int total = nums[i] + nums[left] + nums[right];
            if (total == 0) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                left++; right--;
                while (left < right && nums[left] == nums[left-1]) left++;
                while (left < right && nums[right] == nums[right+1]) right--;
            } else if (total < 0) left++;
            else right--;
        }
    }
    return result;
}
```

**Revision notes:** "Fix one, two-pointer the rest" generalizes directly to 3Sum Closest and 4Sum (fix two, two-pointer the remaining two).

**Pattern tags:** Two Pointers, Sorting.

**Interview follow-ups:** "Extend to 4Sum" (add another fixed loop, same two-pointer core, O(n³)); "What if you need the count, not the triplets?" (simplifies duplicate handling to counting instead of collecting).

---

### Problem 8: Container With Most Water (LeetCode 11, Medium)

**Problem statement summary:** Given heights at each index representing vertical lines, find two lines that, with the x-axis, form the container holding the most water.

**Intuition:** Water held is bounded by the *shorter* of the two lines: `area = min(h[l], h[r]) * (r - l)`. Starting with the widest possible container (both ends), the only way to potentially improve is to move the pointer at the *shorter* line inward — moving the taller one can never increase the area (width shrinks, height is capped by the same or a smaller minimum).

**Brute force approach:** Check every pair of lines, O(n²).

**Optimized approach:** Two pointers starting at both ends, always moving the shorter side inward.

**Why the optimization works:** Moving the taller line inward strictly decreases width while the limiting height either stays the same or gets worse (since the height is still capped by the now even-more-limiting shorter line) — so it can never produce a better area. Moving the shorter line is the only move that could possibly find a taller boundary and increase the area, so it's the only move worth making. This eliminates a huge portion of the O(n²) search space safely.

**Algorithm:**
1. `left=0, right=n-1, best=0`.
2. While `left<right`: `area = min(h[left],h[right]) * (right-left)`; update best; move the pointer at the shorter height inward.

**Dry run:** `height=[1,8,6,2,5,4,8,3,7]`. left=0(1),right=8(7): area=min(1,7)*8=8; best=8; move left (shorter). left=1(8),right=8(7): area=min(8,7)*7=49; best=49; move right (shorter). ... continues; final best remains **49**.

**Complexity:** Time O(n), Space O(1).

**Common mistakes:** Moving both pointers simultaneously (skips valid candidate configurations); moving the taller pointer instead of the shorter one (loses the correctness guarantee).

**Alternative methods:** None more efficient — O(n) two pointers is optimal since you must at least read every height once.

**Python:**
```python
def maxArea(height):
    left, right = 0, len(height) - 1
    best = 0
    while left < right:
        area = min(height[left], height[right]) * (right - left)
        best = max(best, area)
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return best
```

**C++:**
```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1, best = 0;
    while (left < right) {
        int area = min(height[left], height[right]) * (right - left);
        best = max(best, area);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return best;
}
```

**Java:**
```java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1, best = 0;
    while (left < right) {
        int area = Math.min(height[left], height[right]) * (right - left);
        best = Math.max(best, area);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return best;
}
```

**Revision notes:** The "move the pointer that's the limiting factor" proof pattern reappears in Trapping Rain Water — study these two back-to-back.

**Pattern tags:** Two Pointers (opposite-direction, greedy elimination).

**Interview follow-ups:** "Prove why moving the taller pointer is never useful" (interviewers frequently ask you to justify the greedy elimination, not just apply it); "Extend to Trapping Rain Water" (needs running max from both sides instead of a single min).

---

## DAY 5 — SLIDING WINDOW

### Problem 9: Longest Substring Without Repeating Characters (LeetCode 3, Medium)

**Problem statement summary:** Find the length of the longest substring without repeating characters.

**Intuition:** Grow a window to the right; the instant a duplicate character enters, shrink from the left until the duplicate is gone. A hash map tracking each character's most recent index lets you jump the left pointer directly instead of shrinking one step at a time.

**Brute force approach:** Check every substring for uniqueness, O(n³) (or O(n²) with a rolling set).

**Optimized approach:** Sliding window with a hash map of `char → last seen index`.

**Why the optimization works:** Instead of shrinking the window one character at a time until the duplicate is expelled, you can jump `left` directly to `last_seen[char] + 1`, since everything before that is guaranteed not to contain another instance of the offending character.

**Algorithm:**
1. `left=0, best=0, last_seen={}`.
2. For `right` in range(n): if `s[right]` in `last_seen` and `last_seen[s[right]] >= left`, set `left = last_seen[s[right]] + 1`.
3. Update `last_seen[s[right]] = right`.
4. `best = max(best, right-left+1)`.

**Dry run:** `s="abcabcbb"`. right=0('a'): last_seen={a:0}; best=1. right=1('b'): last_seen={a:0,b:1}; best=2. right=2('c'): best=3; last_seen={a:0,b:1,c:2}. right=3('a'): 'a' seen at 0>=left(0) → left=1; last_seen[a]=3; best=max(3,3)=3. right=4('b'): 'b' seen at1>=left(1)→left=2; last_seen[b]=4; best=3. right=5('c'): seen at2>=left(2)→left=3; last_seen[c]=5; best=3. right=6('b'): seen at4>=left(3)→left=5; best=max(3, 6-5+1=2)=3. right=7('b'): seen at6>=left(5)→left=7; best=max(3,1)=3. Final: **3**.

**Complexity:** Time O(n), Space O(min(n, alphabet size)).

**Common mistakes:** Forgetting the `last_seen[char] >= left` check (without it, you might move `left` backward using a stale index, which is incorrect); using `right - left` instead of `right - left + 1` for window length.

**Alternative methods:** Basic sliding window with a set (shrink one step at a time instead of jumping) — same O(n) amortized complexity but slightly more operations in the worst case; less elegant but easier to reason about first.

**Python:**
```python
def lengthOfLongestSubstring(s):
    last_seen = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best
```

**C++:**
```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char,int> lastSeen;
    int left = 0, best = 0;
    for (int right = 0; right < s.size(); right++) {
        if (lastSeen.count(s[right]) && lastSeen[s[right]] >= left) {
            left = lastSeen[s[right]] + 1;
        }
        lastSeen[s[right]] = right;
        best = max(best, right - left + 1);
    }
    return best;
}
```

**Java:**
```java
public int lengthOfLongestSubstring(String s) {
    Map<Character,Integer> lastSeen = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char ch = s.charAt(right);
        if (lastSeen.containsKey(ch) && lastSeen.get(ch) >= left) {
            left = lastSeen.get(ch) + 1;
        }
        lastSeen.put(ch, right);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Revision notes:** This is the reference implementation for the entire sliding-window family. Once this is second nature, Permutation in String and Longest Repeating Character Replacement are minor variations (fixed window / replacement-count condition instead of a "no duplicates" condition).

**Pattern tags:** Sliding Window (variable, jump-based shrink).

**Interview follow-ups:** "What if we only care about lowercase letters — can you use an array instead of a hashmap?" (yes, size-26 array, marginal constant-factor speedup); "Return the actual substring, not just its length" (track best start/length alongside).

---

### Problem 10: Minimum Window Substring (LeetCode 76, Hard)

**Problem statement summary:** Given strings `s` and `t`, find the smallest substring of `s` that contains every character of `t` (including duplicates).

**Intuition:** Expand the window until it contains all required characters (a "valid" window), then greedily shrink from the left to find the smallest valid window at that expansion point, recording the best seen. This is the "expand to find validity, then shrink to find optimality" sliding window shape — the mirror image of Problem 9.

**Brute force approach:** Check every substring for containing all of `t`'s characters, O(n² · |t|) or worse.

**Optimized approach:** Variable sliding window with a frequency-need counter.

**Why the optimization works:** Maintaining a single integer `have` (count of *distinct required characters* currently satisfied in the window) lets you check window validity in O(1) per step, instead of re-scanning the whole window's frequency map each time.

**Algorithm:**
1. Build `need` = frequency map of `t`. `required = len(need)` (distinct chars needed).
2. `window = {}`, `have = 0`, `left = 0`, `best = (infinity, None, None)`.
3. For `right` in range(len(s)): add `s[right]` to `window`; if it now matches `need[s[right]]` exactly, `have += 1`.
4. While `have == required`: update `best` if this window is smaller; then shrink from left — remove `s[left]` from window, decrement `have` if it drops below `need[s[left]]`, `left += 1`.

**Dry run (abridged):** `s="ADOBECODEBANC", t="ABC"`. Window grows until `"ADOBEC"` first satisfies A,B,C (have=3). Shrink: removing 'A' breaks validity → record `"ADOBEC"` (len 6) as current best, then continue expanding. Eventually the algorithm finds `"BANC"` (len 4) as the true minimum after further expand/shrink cycles.

**Complexity:** Time O(|s| + |t|) — each character in `s` is visited at most twice (once by `right`, once by `left`). Space O(|t|) for the frequency maps.

**Common mistakes:** Recomputing whether the window is "valid" by rescanning the whole frequency map each time instead of maintaining the `have`/`required` counters incrementally (turns O(n) into O(n·k)); off-by-one when extracting the final answer substring.

**Alternative methods:** None asymptotically better; this IS the optimal approach for this problem shape.

**Python:**
```python
from collections import Counter
def minWindow(s, t):
    if not s or not t:
        return ""
    need = Counter(t)
    required = len(need)
    window = {}
    have = 0
    left = 0
    best_len, best_left, best_right = float('inf'), 0, 0
    for right, ch in enumerate(s):
        window[ch] = window.get(ch, 0) + 1
        if ch in need and window[ch] == need[ch]:
            have += 1
        while have == required:
            if right - left + 1 < best_len:
                best_len = right - left + 1
                best_left, best_right = left, right
            left_ch = s[left]
            window[left_ch] -= 1
            if left_ch in need and window[left_ch] < need[left_ch]:
                have -= 1
            left += 1
    return "" if best_len == float('inf') else s[best_left:best_right+1]
```

**C++:**
```cpp
string minWindow(string s, string t) {
    if (s.empty() || t.empty()) return "";
    unordered_map<char,int> need, window;
    for (char c : t) need[c]++;
    int required = need.size(), have = 0;
    int left = 0, bestLen = INT_MAX, bestLeft = 0;
    for (int right = 0; right < s.size(); right++) {
        char c = s[right];
        window[c]++;
        if (need.count(c) && window[c] == need[c]) have++;
        while (have == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestLeft = left;
            }
            char lc = s[left];
            window[lc]--;
            if (need.count(lc) && window[lc] < need[lc]) have--;
            left++;
        }
    }
    return bestLen == INT_MAX ? "" : s.substr(bestLeft, bestLen);
}
```

**Java:**
```java
public String minWindow(String s, String t) {
    if (s.isEmpty() || t.isEmpty()) return "";
    Map<Character,Integer> need = new HashMap<>(), window = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);
    int required = need.size(), have = 0;
    int left = 0, bestLen = Integer.MAX_VALUE, bestLeft = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        if (need.containsKey(c) && window.get(c).intValue() == need.get(c).intValue()) have++;
        while (have == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestLeft = left;
            }
            char lc = s.charAt(left);
            window.put(lc, window.get(lc) - 1);
            if (need.containsKey(lc) && window.get(lc) < need.get(lc)) have--;
            left++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestLeft, bestLeft + bestLen);
}
```

**Revision notes:** This is the "hardest" sliding window shape (expand-until-valid, then shrink-while-valid). Once comfortable here, every other sliding window problem in the roadmap feels easier by comparison — deliberately revisit this one on Day 7's revision pass.

**Pattern tags:** Sliding Window (expand-then-shrink), Hashing.

**Interview follow-ups:** "What if t can contain characters not in s?" (algorithm naturally returns "" — `have` never reaches `required`); "Optimize further using an array instead of hashmap for ASCII-only input" (marginal constant-factor improvement).

---

## Continuation Note

Days 6–7 (Mixed Pattern Day, Timed Contest, Revision Day) reuse the problems above under time pressure rather than introducing new ones — see Section 2 for the exact daily structure and Section 9 for contest-format mock problems.

**Weeks 2, 3, and 4** (Strings/Recursion/Backtracking/Linked Lists/Stacks, Trees/BST/Heap/Trie/Greedy, Graphs/DP/Advanced) are built in this exact same format — problem summary, intuition, brute force, optimized approach with a *why*, algorithm steps, a hand-traced dry run, complexity, common mistakes, alternatives, full Python/C++/Java code, revision notes, pattern tags, and interview follow-ups for every problem in the Section 5 table.

To keep each deliverable focused and genuinely useful rather than truncated, say **"continue with Week 2"** (or Week 3 / Week 4) and the next batch will be generated in this identical depth.
