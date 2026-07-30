# THE 30-DAY DSA INTERVIEW MASTERY PLAYBOOK
### From Zero to Independently Solving LeetCode Medium/Hard Problems

---

# SECTION 1 — OVERVIEW

## 1.1 Why 300 Questions Works (And Why Not 1,000)

Interview problems are not infinite in variety. Underneath thousands of LeetCode questions sit roughly **25–30 core patterns**. Once you deeply understand a pattern, you can solve 10–20 "different" problems that are really the same idea wearing a costume.

300 is the number where two curves cross:

- **Below ~150 problems**: you haven't seen enough variation within each pattern to recognize it when it's disguised (different phrasing, different constraints, combined with a second pattern).
- **Above ~400 problems**: you get diminishing returns — you start re-drilling patterns you already recognize instantly, at the cost of depth (revision, timed practice, mock interviews) that actually builds speed and confidence.

300 well-chosen problems, each covered with brute force → optimal → why, gives you:
- 8–15 solid examples per pattern (enough for pattern-matching to become reflexive)
- Enough repetition for spaced revision to work
- A completable scope in 30 days without burning out

## 1.2 Why Pattern Recognition Beats Memorization

Memorizing "Problem 42 → solution X" fails the moment the interviewer changes one constraint. Real interview questions are frequently **existing patterns with a twist**:

- "Find two numbers that sum to target" (Two Sum) becomes "find three numbers," then "find a pair with sum closest to target," then "count pairs with sum less than target."
- The pattern (hashing / two-pointer-on-sorted-array) is identical. Only the output requirement changes.

If you memorize solutions, every twist looks like a brand-new problem. If you memorize **patterns and the conditions that trigger them**, every twist is a small modification to code you already understand at the logic level, not the syntax level.

## 1.3 How Interview Questions Repeat Patterns

Every coding interview question is built from three ingredients:
1. **A data structure** (array, string, tree, graph, etc.)
2. **A pattern/technique** (sliding window, DFS, DP, binary search, etc.)
3. **A twist** (extra constraint, extra output requirement, combination of two patterns)

Interviewers rarely invent new algorithms. They combine known ingredients in new ratios. Your job in 30 days is not to "know 300 answers" — it's to become fluent enough in ingredient #2 that you can assemble a solution live, under pressure, for a combination you've never seen before.

## 1.4 How to Think Like an Interviewer

When an interviewer designs or evaluates a question, they are checking for:

| What they watch | What it signals |
|---|---|
| Do you clarify the problem before coding? | Real-world requirement gathering |
| Do you state a brute force first? | Baseline correctness thinking |
| Do you identify *why* the brute force is slow? | Complexity awareness |
| Do you propose an optimization with reasoning (not guessing)? | Pattern recognition |
| Do you code cleanly without long silences? | Practical engineering ability |
| Do you test your own code (dry run / edge cases)? | Debugging discipline |
| Do you communicate while stuck? | Collaboration under pressure |

This playbook trains all seven — not just "getting the right answer."

## 1.5 How Companies Design Coding Rounds

- **Screening round (30–45 min):** 1 medium problem, sometimes 2 easy-medium. Tests baseline competence and communication.
- **Onsite/virtual onsite (45–60 min each, 3–5 rounds):** Usually 1 medium or 1 medium+follow-up per round. Later rounds skew toward trees/graphs/DP and system-design-adjacent coding (design a data structure, e.g., LRU Cache).
- **Bar-raiser / senior rounds:** Medium problem but heavy focus on edge cases, complexity tradeoffs, and code quality — not just "does it pass."
- **OA (Online Assessment):** 2–3 problems, autograded, time-boxed (60–90 min total), often includes one harder problem to differentiate top candidates.

Across all formats, the pattern-based Medium question is the dominant currency of the coding interview. This is why the roadmap is Medium-heavy with Hard problems introduced only after the underlying pattern is solid.

## 1.6 Expected Outcome After 30 Days

By Day 30, you will be able to:
- Recognize the correct pattern for an unseen Medium problem within 2–3 minutes of reading it, most of the time.
- Produce a working brute force immediately, and an optimized solution for the majority of Mediums within 25–35 minutes.
- Explain time/space complexity fluently and defend your approach under interviewer pushback.
- Attempt Hard problems by decomposing them into 2 combined patterns you already know.
- Perform confidently in a 45-minute mock interview with a stranger watching you think.

You will **not** yet be a competitive programmer, and that's not the goal. The goal is: interview-ready, pattern-fluent, confident.

---

# SECTION 2 — THE COMPLETE 30-DAY ROADMAP

## 2.0 Structure Rules (Applied Every Week)

Every 7-day week follows this fixed skeleton so patterns compound instead of evaporating:

| Day type | Purpose |
|---|---|
| **New Pattern Days** (4–5/week) | Learn 1–2 new patterns, 8–12 problems |
| **Revision Day** (1/week) | Re-solve prior week's hardest problems from scratch, no notes |
| **Mixed Pattern Day** (1/week) | Random problems spanning all patterns learned so far — trains recognition, not sequence-memory |
| **Timed Contest Day** (built into weekend) | 90-minute simulated contest, 3 problems, strict clock |
| **Weak Topic Day** (built into Week 4, and adaptively any week) | You personally choose based on your error log |
| **Reflection Day** (end of each week, 30–45 min) | Review error log, update flashcards, re-rank weak patterns |

**Daily time budget (6–8 hrs):** 1 hr pattern theory/template study, 4–5 hrs active problem solving, 1 hr review + notes, 30 min flashcard revision of older material.

**Daily goal, every single day:** Do not just finish problems — for each one, write a 2-line note: *"Pattern: ___. Trigger signal: ___."* This is what builds recognition.

---

## WEEK 1 — Foundations: Arrays, Hashing, Sorting, Binary Search, Two Pointers

### Day 1 — Arrays & Complexity Foundations
- **Topics:** Array traversal, in-place operations, prefix sum basics
- **Patterns to master:** Prefix Sum, Kadane's Algorithm (max subarray)
- **Questions:** 10 (6 Easy, 4 Medium)
- **Hours:** 7 (2 theory/templates, 4 solving, 1 review)
- **Revision:** N/A (Day 1)
- **Mock interview:** None yet
- **Mistakes to avoid:** Jumping to code before stating brute force out loud; ignoring integer overflow/negative number edge cases in prefix sum
- **Daily goal:** Be able to derive Kadane's algorithm from first principles (not recite it) by end of day

### Day 2 — Hashing
- **Topics:** HashMap/HashSet fundamentals, frequency counting, complement lookups
- **Patterns to master:** Hashing for O(1) lookup, frequency map pattern
- **Questions:** 12 (5 Easy, 7 Medium)
- **Hours:** 7
- **Revision:** 20 min — redo 2 Day-1 problems cold
- **Mock interview:** None
- **Mistakes to avoid:** Using nested loops (O(n²)) when a hash map gives O(n); forgetting hash map lookup is O(1) *average*, not worst case
- **Daily goal:** Solve Two Sum family (4 variants) without hints

### Day 3 — Sorting + Binary Search Fundamentals
- **Topics:** Sorting algorithms conceptually (merge/quick sort), binary search template mastery
- **Patterns to master:** Classic Binary Search, Binary Search on rotated/modified arrays
- **Questions:** 12 (5 Easy, 6 Medium, 1 Hard intro)
- **Hours:** 8
- **Revision:** 20 min on hashing problems
- **Mock interview:** None
- **Mistakes to avoid:** Off-by-one errors in `lo`/`hi`/`mid`; infinite loops from wrong boundary update
- **Daily goal:** Write the binary search template from memory, 3 times, with zero bugs

### Day 4 — Two Pointers
- **Topics:** Same-direction and opposite-direction two pointers
- **Patterns to master:** Two Pointers (sorted array), fast-slow pointer intro
- **Questions:** 10 (4 Easy, 6 Medium)
- **Hours:** 7
- **Revision:** 20 min binary search
- **Mock interview:** None
- **Mistakes to avoid:** Using two pointers on unsorted data without sorting first when required; not handling duplicate elements
- **Daily goal:** Recognize "sorted array + pair/triplet" as an instant two-pointer trigger

### Day 5 — Sliding Window (Fixed + Variable)
- **Topics:** Fixed-size window, variable-size window (expand/shrink)
- **Patterns to master:** Sliding Window
- **Questions:** 12 (4 Easy, 7 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 20 min two pointers
- **Mock interview:** None
- **Mistakes to avoid:** Forgetting to shrink the window when the condition breaks; recomputing window sum/count from scratch each iteration (defeats the purpose)
- **Daily goal:** Solve a new variable-window problem in under 15 minutes

### Day 6 — Mixed Pattern Day + Timed Contest
- **Topics:** All Week 1 patterns randomly mixed
- **Patterns to master:** Recognition speed
- **Questions:** 8 mixed + 3-problem 90-min timed contest
- **Hours:** 7
- **Revision:** Full Week 1 flashcard pass (15 min)
- **Mock interview:** None
- **Mistakes to avoid:** Trying to force a pattern you like onto every problem; not re-reading constraints before choosing approach
- **Daily goal:** Correctly identify the pattern for 7/8 mixed problems within 3 minutes each

### Day 7 — Revision Day + Reflection
- **Topics:** Full Week 1 re-drill
- **Patterns to master:** Consolidation
- **Questions:** Re-solve 10 hardest problems from the week, cold, no notes
- **Hours:** 6
- **Revision:** This IS the revision day
- **Mock interview:** None
- **Mistakes to avoid:** Peeking at old solutions before genuinely attempting; skipping the error log
- **Daily goal:** Update error log; rank your 3 weakest patterns going into Week 2

---

## WEEK 2 — Strings, Recursion, Backtracking, Linked Lists, Stacks/Queues

### Day 8 — Strings I
- **Topics:** String traversal, palindrome checks, anagram/frequency patterns
- **Patterns to master:** Sliding window on strings, hashing on strings
- **Questions:** 10 (5 Easy, 5 Medium)
- **Hours:** 7
- **Revision:** 15 min Week 1 flashcards
- **Mock interview:** None
- **Mistakes to avoid:** Treating strings as immutable when building solutions in languages where they are (Java/Python) — watch for O(n²) from repeated concatenation
- **Daily goal:** Solve longest-substring-without-repeat variants confidently

### Day 9 — Strings II + Pattern Matching Intro
- **Topics:** KMP intuition, Rabin-Karp intuition (conceptual, not full implementation mastery yet)
- **Patterns to master:** String matching basics
- **Questions:** 8 (3 Easy, 4 Medium, 1 Hard)
- **Hours:** 7
- **Revision:** 15 min
- **Mock interview:** None
- **Mistakes to avoid:** Over-investing in KMP implementation details before pattern-matching intuition is solid
- **Daily goal:** Explain in plain English why naive string matching is O(n·m) and what KMP avoids

### Day 10 — Recursion Fundamentals
- **Topics:** Base case, recursive case, recursion tree visualization, call stack
- **Patterns to master:** Pure recursion, recursion + memoization intro
- **Questions:** 10 (5 Easy, 5 Medium)
- **Hours:** 8
- **Revision:** 15 min strings
- **Mock interview:** 30-min mock #1 (Week 1 material)
- **Mistakes to avoid:** Missing/wrong base case causing infinite recursion; not tracing the recursion tree on paper before coding
- **Daily goal:** Draw the recursion tree for 3 problems by hand before coding them

### Day 11 — Backtracking
- **Topics:** Choose-explore-unchoose template, pruning
- **Patterns to master:** Backtracking (subsets, permutations, combinations)
- **Questions:** 10 (2 Easy, 7 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min recursion
- **Mock interview:** None
- **Mistakes to avoid:** Forgetting to "unchoose" (backtrack) after exploring a branch; not pruning early when a partial solution is already invalid
- **Daily goal:** Write the backtracking template from memory and adapt it to 2 new problem types same-day

### Day 12 — Linked Lists
- **Topics:** Traversal, reversal, dummy node technique, fast-slow pointer on lists
- **Patterns to master:** Fast-Slow Pointer (cycle detection, middle of list), in-place reversal
- **Questions:** 12 (5 Easy, 6 Medium, 1 Hard)
- **Hours:** 7
- **Revision:** 15 min backtracking
- **Mock interview:** None
- **Mistakes to avoid:** Losing the head reference; off-by-one in fast/slow pointer starting positions; not using a dummy node for edge cases at the head
- **Daily goal:** Reverse a linked list (iterative and recursive) from memory, then reverse-in-groups without looking anything up

### Day 13 — Stacks & Queues
- **Topics:** Stack/queue fundamentals, monotonic stack intro
- **Patterns to master:** Monotonic Stack, Queue-based BFS prep
- **Questions:** 10 (4 Easy, 5 Medium, 1 Hard)
- **Hours:** 7
- **Revision:** 15 min linked lists
- **Mock interview:** None
- **Mistakes to avoid:** Using a stack when you actually need a queue (or vice versa) for order-of-processing problems; not recognizing "next greater element" as a monotonic stack trigger
- **Daily goal:** Recognize monotonic stack instantly from the phrase "next greater/smaller element"

### Day 14 — Mixed Pattern Day + Timed Contest + Reflection
- **Topics:** All Week 2 patterns mixed
- **Patterns to master:** Recognition under time pressure
- **Questions:** 8 mixed + 90-min timed contest (3 problems)
- **Hours:** 7
- **Revision:** Full Week 2 flashcard pass
- **Mock interview:** None (mocks resume Week 3)
- **Mistakes to avoid:** Rushing communication during the contest — practice narrating your thought process even when timed
- **Daily goal:** Update error log; identify whether recursion/backtracking or linked lists is your weakest area

---

## WEEK 3 — Trees, BST, Heaps, Tries, Greedy, Intervals

### Day 15 — Binary Trees I
- **Topics:** Tree traversal (preorder/inorder/postorder, iterative + recursive), tree construction
- **Patterns to master:** DFS on trees, level-order (BFS) traversal
- **Questions:** 12 (5 Easy, 6 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min Week 2 flashcards
- **Mock interview:** None
- **Mistakes to avoid:** Confusing traversal orders; not handling null nodes correctly in recursive base cases
- **Daily goal:** Write all 3 DFS traversals + BFS traversal from memory, iterative and recursive

### Day 16 — Binary Trees II — Depth, Diameter, Paths
- **Topics:** Height/depth computation, diameter, root-to-leaf path problems, LCA intro
- **Patterns to master:** Bottom-up tree DP, top-down tree recursion
- **Questions:** 10 (3 Easy, 6 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min traversals
- **Mock interview:** 45-min mock #2 (Week 2 material)
- **Mistakes to avoid:** Recomputing height repeatedly (O(n²)) instead of returning it bottom-up in one pass (O(n))
- **Daily goal:** Solve diameter-of-binary-tree in one clean bottom-up pass, no brute force needed

### Day 17 — Binary Search Trees (BST)
- **Topics:** BST property, insert/delete/search, validate BST, inorder-gives-sorted-order insight
- **Patterns to master:** BST-specific optimizations over generic trees
- **Questions:** 10 (4 Easy, 5 Medium, 1 Hard)
- **Hours:** 7
- **Revision:** 15 min tree traversals
- **Mock interview:** None
- **Mistakes to avoid:** Treating BST problems like generic tree problems and missing the O(log n) opportunity; incorrect BST validation (only checking immediate children, not full range)
- **Daily goal:** Validate a BST using the range-passing technique without hints

### Day 18 — Heaps / Priority Queues
- **Topics:** Min-heap/max-heap mechanics, heapify, top-K pattern
- **Patterns to master:** Heap for Top-K, Two-Heap pattern (median finding)
- **Questions:** 10 (3 Easy, 6 Medium, 1 Hard)
- **Hours:** 7
- **Revision:** 15 min BST
- **Mock interview:** None
- **Mistakes to avoid:** Using a heap of size n when a heap of size k solves Top-K in better space/time; sign errors when simulating max-heap with Python's min-heap
- **Daily goal:** Recognize "kth largest/smallest," "top k frequent," "median of stream" as instant heap triggers

### Day 19 — Trie + Greedy
- **Topics:** Trie construction/search/prefix-search; greedy exchange-argument intuition
- **Patterns to master:** Trie, Greedy (activity selection style, interval scheduling)
- **Questions:** 10 (3 Easy, 6 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min heaps
- **Mock interview:** None
- **Mistakes to avoid:** Assuming greedy works without proving/sanity-checking the exchange argument; building a Trie node structure that doesn't scale to the required alphabet size
- **Daily goal:** Explain, in your own words, why sorting by end-time works for interval scheduling

### Day 20 — Merge Intervals + Mixed Pattern Day + Contest
- **Topics:** Interval merging, insertion, overlap counting
- **Patterns to master:** Merge Intervals, Sweep Line intro
- **Questions:** 8 mixed (trees/heap/trie/greedy/intervals) + 90-min contest
- **Hours:** 8
- **Revision:** Full Week 3 flashcard pass
- **Mock interview:** None
- **Mistakes to avoid:** Forgetting to sort intervals before merging; off-by-one in overlap boundary checks (`<` vs `<=`)
- **Daily goal:** Update error log; flag weakest topic for Day 21 focus

### Day 21 — Weak Topic Day + Reflection
- **Topics:** Your personal weakest topic from Weeks 1–3 (chosen from error log)
- **Patterns to master:** Whatever is weakest — this day is adaptive by design
- **Questions:** 8–10 targeted at the weak pattern, ranging Easy → Hard
- **Hours:** 7
- **Revision:** Full 3-week flashcard skim (20 min)
- **Mock interview:** None
- **Mistakes to avoid:** Avoiding your weak topic because it's uncomfortable — this day exists specifically to confront it
- **Daily goal:** Leave Week 3 with no pattern below "comfortable" confidence level

---

## WEEK 4 — Graphs, Dynamic Programming, Advanced Topics, Interview Simulation

### Day 22 — Graphs I — Representation & Traversal
- **Topics:** Adjacency list/matrix, DFS, BFS on graphs, connected components
- **Patterns to master:** Graph DFS, Graph BFS
- **Questions:** 10 (3 Easy, 6 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min Week 3 flashcards
- **Mock interview:** None
- **Mistakes to avoid:** Forgetting visited-set tracking (infinite loops on cyclic graphs); confusing when BFS (shortest path, unweighted) vs DFS (existence/exploration) is correct
- **Daily goal:** Convert between adjacency list and matrix representations fluently

### Day 23 — Graphs II — Topological Sort, Union-Find
- **Topics:** Topological sort (Kahn's + DFS-based), Union-Find (with path compression & union by rank)
- **Patterns to master:** Topological Sort, Union-Find
- **Questions:** 10 (2 Easy, 7 Medium, 1 Hard)
- **Hours:** 8
- **Revision:** 15 min graph traversal
- **Mock interview:** 45-min mock #3 (trees/heaps/graphs mixed)
- **Mistakes to avoid:** Not detecting cycles before attempting topological sort; forgetting path compression (kills Union-Find performance)
- **Daily goal:** Implement Union-Find with both optimizations from memory

### Day 24 — Graphs III — Shortest Path
- **Topics:** Dijkstra's algorithm, Bellman-Ford intuition, 0-1 BFS intro
- **Patterns to master:** Weighted shortest path
- **Questions:** 8 (1 Easy, 5 Medium, 2 Hard)
- **Hours:** 8
- **Revision:** 15 min topo sort/union-find
- **Mock interview:** None
- **Mistakes to avoid:** Using Dijkstra on graphs with negative weights (invalid — use Bellman-Ford); not marking nodes finalized correctly, causing reprocessing
- **Daily goal:** Explain when Dijkstra fails and Bellman-Ford is required

### Day 25 — Dynamic Programming I — 1D DP
- **Topics:** Memoization → tabulation transition, 1D DP (climbing stairs, house robber, coin change family)
- **Patterns to master:** Top-down → Bottom-up DP conversion
- **Questions:** 12 (2 Easy, 8 Medium, 2 Hard)
- **Hours:** 8
- **Revision:** 15 min graphs
- **Mock interview:** None
- **Mistakes to avoid:** Jumping straight to tabulation without first writing the recursive brute force (this is how you find the recurrence relation); off-by-one in DP array indexing
- **Daily goal:** Derive the recurrence relation for 3 new 1D DP problems independently before coding

### Day 26 — Dynamic Programming II — 2D DP
- **Topics:** Grid DP, Knapsack family, LCS/edit-distance family
- **Patterns to master:** 2D DP, state compression basics
- **Questions:** 10 (1 Easy, 7 Medium, 2 Hard)
- **Hours:** 8
- **Revision:** 15 min 1D DP
- **Mock interview:** 60-min mock #4 (DP-focused)
- **Mistakes to avoid:** Wrong dimension order in the DP table; not identifying overlapping subproblems (necessary condition for DP to apply)
- **Daily goal:** Solve a Knapsack-family and an LCS-family problem back to back, recognizing both within 2 minutes

### Day 27 — Advanced Graphs + Bitmask DP
- **Topics:** Minimum Spanning Tree (Kruskal/Prim conceptually), Bitmask DP intro
- **Patterns to master:** MST, Bitmask DP for small-N combinatorial problems
- **Questions:** 8 (0 Easy, 5 Medium, 3 Hard)
- **Hours:** 8
- **Revision:** 15 min 2D DP
- **Mock interview:** None
- **Mistakes to avoid:** Using Bitmask DP for large N (it only works when N ≤ ~20); forgetting Union-Find is the backbone of Kruskal's
- **Daily goal:** Recognize "N ≤ 20, visit all subsets" as an instant bitmask DP trigger

### Day 28 — Mixed Pattern Day + Full-Length Timed Contest
- **Topics:** All patterns from all 4 weeks, randomly mixed
- **Patterns to master:** Full recognition speed under pressure
- **Questions:** 4 mixed problems (Easy–Hard) + 90-min full contest (3 problems, mixed difficulty)
- **Hours:** 8
- **Revision:** Full-syllabus flashcard pass (30 min)
- **Mock interview:** None
- **Mistakes to avoid:** Panicking on unfamiliar-looking problems — pause, restate constraints, brute force first
- **Daily goal:** Correctly identify pattern for at least 80% of mixed problems within 3 minutes

### Day 29 — Full Mock Interview Day
- **Topics:** Simulated real interview loop
- **Patterns to master:** End-to-end interview performance (communication + code + complexity + testing)
- **Questions:** Two back-to-back 45-min mocks + one 60-min mock (simulating a 3-round onsite day)
- **Hours:** 7 (mocks + debrief)
- **Revision:** N/A — this day IS the assessment
- **Mock interview:** 3 full mocks (see Section 9)
- **Mistakes to avoid:** Going silent while stuck; not asking clarifying questions before coding; not testing code against edge cases at the end
- **Daily goal:** Complete all 3 mocks with clear communication throughout, regardless of whether every problem is fully solved

### Day 30 — Final Reflection + Weak Point Closure
- **Topics:** Full syllabus review
- **Patterns to master:** Consolidation and confidence calibration
- **Questions:** 8–10 targeted at any pattern still below "comfortable," pulled from the full error log
- **Hours:** 6
- **Revision:** Full cheat sheet read-through (Section 11)
- **Mock interview:** None (recovery/consolidation day)
- **Mistakes to avoid:** Trying to learn brand-new material on the last day instead of solidifying what you have
- **Daily goal:** Produce a written self-assessment: rank all ~28 patterns by confidence 1–5; this becomes your Day 1 input for the Last-5-Day Revision Plan (Section 10) if an interview is scheduled later

---

# SECTION 3 — LEARNING STRATEGY: THE 12-STEP WORKFLOW

Follow this workflow for **every single problem**, no exceptions, for the full 30 days. It feels slow on Day 1. By Day 10 it is automatic and fast.

1. **Read the problem twice.** First pass for gist, second pass for exact constraints (array size, value ranges, uniqueness guarantees).
2. **Understand input/output precisely.** State out loud: "Given ___, return ___." Write 1–2 example inputs/outputs yourself if none are obvious.
3. **Think independently — minimum 10–15 minutes, no hints.** This is the single highest-leverage rule in this playbook. Struggling productively is what builds pattern recognition; seeing the answer too fast builds false confidence.
4. **State a brute force.** Even an obviously slow O(n²) or O(2ⁿ) approach. Say its complexity out loud.
5. **Optimize.** Ask: "What is the brute force repeating unnecessarily?" (recomputation → memoization; scanning again → hashing/two pointers; trying all subsets → DP/pruning). This question is the bridge from brute force to optimal for almost every pattern in this course.
6. **Dry run on paper** with a small example (3–6 elements) before coding. Catch logic errors here, where they're cheap, not in the IDE.
7. **Code.** Write clean, working code without over-optimizing prematurely.
8. **Debug** against the dry-run example and 2–3 edge cases (empty input, single element, all-duplicates, negative numbers, already-sorted, reverse-sorted).
9. **State complexity** (time and space) explicitly, out loud or in writing.
10. **Learn the pattern**, not just the solution: write down which pattern this was and the *signal* that should have triggered it.
11. **Add notes** to your pattern log (template shown in Section 8).
12. **Revisit** on the scheduled revision day — solve cold, without looking at your notes first.

## 3.1 Decision Trees

### "When should I stop thinking and look at a hint?"
```
Have you spent 15+ minutes with zero progress
(no valid brute force, no partial idea)?
        │
   ┌────┴────┐
   NO        YES
   │           │
Keep going   Look at ONE hint only
(you're        (not the full solution)
 making            │
 progress)     Try again for 10 more min
                    │
              Still stuck? → look at approach
              (not code) → implement yourself
```

### "When should I look at the full solution?"
Only after: (a) you attempted brute force successfully, AND (b) you tried at least one optimization idea that failed, AND (c) you used a hint and were still stuck for 10+ more minutes. Looking at a full solution before attempting a brute force teaches you nothing — you're reading, not problem-solving.

### "When should I retry a problem vs. move on?"
- If you understood the solution's *logic* but fumbled the *implementation* → retry same day, from scratch, no peeking.
- If you understood the solution but it used a technique you've never seen (e.g., segment tree, on Day 3) → note it, move on, don't rabbit-hole into an unscheduled topic.
- If you didn't fully understand *why* the solution works → don't retry yet; revisit after re-reading the pattern's Section 6 explanation.

### "When should I revisit a solved problem?"
Use spaced repetition, built into the weekly schedule automatically:
- **+1 day** (next day's 15–20 min revision block): quick re-skim
- **+3 days**: attempt cold, from scratch
- **+7 days** (weekly Revision Day): attempt cold, timed
- **+21 days** (Last-5-Day Revision Plan, Section 10): final pass before interviews

---

# SECTION 4 — PATTERN LEARNING ORDER

Below is the deliberate sequencing used in the roadmap, and why each topic sits where it does.

| # | Topic | Why this position |
|---|---|---|
| 1 | Arrays | Universal substrate — everything else operates on arrays |
| 2 | Hashing | Immediate O(n²)→O(n) upgrade path for array problems |
| 3 | Sorting | Prerequisite for two pointers, greedy, intervals |
| 4 | Binary Search | Needs sorted-data intuition from #3 |
| 5 | Strings | Reuses array + hashing + sliding window skills in a new domain |
| 6 | Recursion | Foundational for backtracking, trees, DP — must come before all three |
| 7 | Backtracking | Direct extension of recursion |
| 8 | Linked Lists | Introduces pointer manipulation without tree complexity |
| 9 | Stacks | Needed before monotonic stack and DFS-iterative variants |
| 10 | Queues | Needed before BFS |
| 11 | Sliding Window | Combines array + two-pointer intuition |
| 12 | Two Pointers | Natural pairing with sliding window and sorted arrays |
| 13 | Greedy | Requires interval/sorting intuition already built |
| 14 | Trees | Requires recursion (#6) to be solid first |
| 15 | BST | Specialization of trees (#14) |
| 16 | Heap | Independent structure, but most-used alongside trees/greedy (Top-K, scheduling) |
| 17 | Trie | Specialized tree variant, best learned right after BST/Heap |
| 18 | Graphs | Generalizes trees (#14) — trees are acyclic connected graphs |
| 19 | Dynamic Programming | Requires recursion (#6) and recognizing overlapping subproblems from earlier brute forces |
| 20 | Advanced Graphs | MST, shortest path — needs Union-Find (graphs) + greedy (#13) |
| 21 | Advanced DP | Bitmask, state compression — needs core DP (#19) fully internalized first |

### For Each Topic — What To Build (Summary; full detail in Section 6)

For every topic in the list above, your study session should explicitly answer:
- **Intuition:** What real-world or visual mental model explains this technique?
- **Common tricks:** The 2–4 "moves" that solve 80% of problems in this pattern
- **Interview frequency:** How often this actually appears (see frequency tags in Section 5)
- **Common mistakes:** The specific bugs/misconceptions beginners hit
- **When to use it:** The constraint/phrasing signals that should trigger this pattern
- **Recognition signals:** Exact keywords/constraints to watch for in problem statements
- **Template algorithm:** A memorizable skeleton you can adapt in under 60 seconds

This structure is applied consistently and in full in **Section 6 — Every Pattern Explained**.
