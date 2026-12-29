# Maximum Profit from Valid Topological Order in DAG (LeetCode 3530)

> **Date:** 29-12-2026  
> **Difficulty:** Hard  
> **Platform:** LeetCode (POTD)  
> **Link:** [Maximum Profit from Valid Topological Order in DAG](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/description/?envType=daily-question&envId=2026-12-29)  
> **Topics:** `Dynamic Programming` · `Bitmask DP` · `Directed Acyclic Graph (DAG)` · `Topological Sort` · `Bit Manipulation`  
> **Optimal Complexity:** $\mathcal{O}(n \cdot 2^n + E)$ Time · $\mathcal{O}(2^n)$ Space

---

## 1. Problem Statement

You are given a **Directed Acyclic Graph (DAG)** with $n$ nodes labeled `0` to `n - 1`, represented by:
- A list of directed edges `edges`, where `edges[i] = [u_i, v_i]` means node `u_i` **must appear before** node `v_i` in the ordering.
- An integer array `score` of length $n$, where `score[i]` is the base score of node `i`.

Process the nodes in any **valid topological order** (using 1-based positions `pos = 1, 2, ..., n`). Placing node `i` at position `pos` contributes `score[i] * pos` to the total profit.

Return the **maximum possible total profit** across all valid topological orderings.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`n = 2, edges = [[0, 1]], score = [2, 3]`)
- **Input:** `n = 2`, `edges = [[0, 1]]`, `score = [2, 3]`
- **Output:** `8`
- **Visual Walkthrough:**
  ```text
  DAG:   (0, score=2) ───► (1, score=3)

  Only valid topological order: [0, 1]
    pos = 1 -> node 0 -> 2 * 1 = 2
    pos = 2 -> node 1 -> 3 * 2 = 6
    Total Profit       = 2 + 6 = 8
  ```

---

### Example 2 (`n = 3, edges = [[0, 1], [0, 2]], score = [1, 6, 3]`)
- **Input:** `n = 3`, `edges = [[0, 1], [0, 2]]`, `score = [1, 6, 3]`
- **Output:** `25`
- **Visual Walkthrough:**
  ```text
             ┌──► (1, score=6)
  (0, s=1) ──┤
             └──► (2, score=3)

  Valid Order A: [0, 1, 2] -> 1*1 + 6*2 + 3*3 = 1 + 12 + 9  = 22
  Valid Order B: [0, 2, 1] -> 1*1 + 3*2 + 6*3 = 1 + 6  + 18 = 25  (Optimal!)
  ```
- **Insight:** Notice that `0` must go first (`pos = 1`). Between `1` (`score = 6`) and `2` (`score = 3`), placing the **larger score** later multiplies it by a **larger position weight** (`3` instead of `2`)! That greedy intuition breaks on general DAGs when larger scores unlock smaller dependencies (or vice versa), which is why **Bitmask DP** is needed.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Number of nodes (`n`) | $1 \le n \le 22$ | **Giant Red Flag for Bitmask DP!** $2^{22} = 4{,}194{,}304$ states fit in ~`16 MB` (`int[2^22]`), whereas $n! \approx 1.12 \times 10^{21}$ explodes. |
| Node score (`score[i]`) | $1 \le \text{score}[i] \le 10^5$ | Max possible profit is $10^5 \times \frac{22 \times 23}{2} = 25{,}300{,}000 < 2^{31} - 1$, fitting cleanly in a **32-bit `int`**. |
| Edges | $0 \le E \le \frac{n(n - 1)}{2}$, guaranteed DAG | Zero duplicate edges and no cycles, so `dp[fullMask]` is always reachable! |

---

## 4. Visual Architecture: Bitmask State + Prerequisite Bitmask (`need[v]`)

### Why Topological Order Reduces to Subset Bitmask DP
Suppose we have already placed some subset of nodes `mask` at positions `1 .. k` (where `k = popcount(mask)`):
1. Does the *internal order* of the nodes inside `mask` affect which nodes are legally allowed to be placed next at position `k + 1`?
   **No!** A node `i` not in `mask` is ready if and only if **every prerequisite `u` of `i`** is already in `mask`!
2. Does the internal order inside `mask` affect the profit of placing node `i` at position `k + 1`?
   **No!** Node `i`'s profit is strictly `score[i] * (k + 1)`, which depends only on the **size** of `mask`, not the permutation used to build `mask`!

Therefore, two orderings sharing the same subset `mask` are **completely equivalent** for all future transitions — we only ever need to keep `dp[mask]` = **maximum prefix profit** for that subset!

### Encoding Dependencies in $\mathcal{O}(1)$ Bitwise Checks
Precompute an integer bitmask `need[v]` for each node `v`:
- For every directed edge `u -> v`: set bit `u` in `need[v]` via `need[v] |= (1 << u)`.
- Node `i` has **all** its prerequisites satisfied in `mask` if and only if:
  ```text
  (mask & need[i]) == need[i]
  ```

```text
  Example: edges = [[0, 2], [1, 2]]   ->   need[2] = (1<<0) | (1<<1) = 0b011

  Suppose mask = 0b011 (nodes {0, 1} already placed, pos = popcount(0b011) + 1 = 3):
    Check node 2:
      mask    = 011
      need[2] = 011
      mask & need[2] == 011 == need[2]  -> TRUE! Node 2 can be placed at pos = 3!
```

### Fast Bitwise Transition Loop (Only Over Unset Bits)
Instead of checking all `n` nodes blindly, extract `rem = fullMask ^ mask` (nodes **not** in `mask`) and iterate only over its set bits via `bit = rem & -rem`:
- Eliminates checks for already-visited nodes (`mask & (1 << i)`), cutting the inner loop iterations roughly in half on average!
- If `edges` is empty (`E == 0`), skip DP completely and sort `score` ascending in $\mathcal{O}(n \log n)$ (Rearrangement Inequality).

---

## 5. Flowchart of Optimal Bitmask DP

```mermaid
flowchart TD
    Start(["Start: maxProfit(n, edges, score)"]) --> Empty{"edges empty?"}
    Empty -- "Yes" --> SortFast["Sort score ascending; Return sum(score[i] * (i + 1))"]
    Empty -- "No" --> Prep["Build need[v] |= (1 << u) for all [u, v] in edges; dp = [-1] * (1 << n); dp[0] = 0"]
    Prep --> Outer{"For mask = 0 to (1 << n) - 1"}
    Outer -- "Next mask" --> Reach{"dp[mask] == -1?"}
    Reach -- "Yes (Unreachable)" --> Outer
    Reach -- "No" --> Pos["pos = popcount(mask) + 1; rem = fullMask ^ mask"]
    Pos --> Inner{"rem != 0?"}
    Inner -- "No" --> Outer
    Inner -- "Yes" --> Bit["bit = rem & -rem; rem ^= bit; i = ctz(bit)"]
    Bit --> Ready{"(mask & need[i]) == need[i]?"}
    Ready -- "No" --> Inner
    Ready -- "Yes" --> Relax["nextMask = mask | bit; dp[nextMask] = max(dp[nextMask], dp[mask] + score[i] * pos)"] --> Inner
    Outer -- "Done" --> Ret(["Return dp[fullMask]"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style SortFast fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Relax fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Example 2)

Input: `n = 3`, `edges = [[0, 1], [0, 2]]`, `score = [1, 6, 3]`.
- `need[0] = 0b000`, `need[1] = 0b001`, `need[2] = 0b001`.
- `dp` size `8`, `dp[0] = 0`, all others `-1`.

| `mask` (`bin`) | Subset Placed | `dp[mask]` | `pos` | Valid Unset Nodes `(mask & need[i]) == need[i]` | Transitions Relaxed |
| :---: | :---: | :-: | :-: | :--- | :--- |
| `0` (`000`) | `{}` | `0` | `1` | Only node `0` (`need[0]=0`) | `dp[001] = max(-1, 0 + 1*1) = 1` |
| `1` (`001`) | `{0}` | `1` | `2` | Node `1` & Node `2` (`001 & 001 == 001`) | `dp[011] = 1 + 6*2 = 13`<br>`dp[101] = 1 + 3*2 = 7` |
| `2` (`010`) | `{1}` | `-1` | — | Unreachable (skipped!) | — |
| `3` (`011`) | `{0, 1}` | `13` | `3` | Node `2` (`011 & 001 == 001`) | `dp[111] = max(-1, 13 + 3*3) = 22` |
| `4` (`100`) | `{2}` | `-1` | — | Unreachable (skipped!) | — |
| `5` (`101`) | `{0, 2}` | `7` | `3` | Node `1` (`101 & 001 == 001`) | `dp[111] = max(22, 7 + 6*3) = 25` |
| `6` (`110`) | `{1, 2}` | `-1` | — | Unreachable (skipped!) | — |
| `7` (`111`) | `{0, 1, 2}` | **`25`** | — | All placed | Return **`25`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Exhaustive Topological Permutation Search ($\mathcal{O}(n! \cdot n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Simulate Kahn's algorithm with backtracking: at each position `pos = 1 .. n`, branch on every unvisited node with `indegree == 0`, recurse, and take the maximum total profit.
- **Why it fails:** For $n = 22$ with few edges, there can be up to $22! \approx 1.12 \times 10^{21}$ valid permutations -> immediate **TLE**.
- **Pseudocode:**
```text
function maxProfit_Naive(n, edges, score):
    build adj and indeg[0..n-1]
    used = [false] * n
    best = 0

    function dfs(pos, profit):
        if pos > n:
            best = max(best, profit)
            return
        for i from 0 to n - 1:
            if not used[i] and indeg[i] == 0:
                used[i] = true
                for v in adj[i]: indeg[v] -= 1
                dfs(pos + 1, profit + score[i] * pos)
                for v in adj[i]: indeg[v] += 1
                used[i] = false

    dfs(1, 0)
    return best
```

---

### Method 2: Better — Top-Down Bitmask Memoization ($\mathcal{O}(n \cdot 2^n + E)$ Time, $\mathcal{O}(2^n)$ Space)
- **Improvement:** Collapse permutations that share the same visited subset `mask` into a single state `memo[mask]`.
- **Trade-off:** Avoids factorial blowup, but recursion stack frames and checking un-cached branches add noticeable overhead compared to iterative DP.
- **Pseudocode:**
```text
function maxProfit_Memo(n, edges, score):
    need = precomputeBitmasks(edges)
    memo = [-1] * (1 << n)
    fullMask = (1 << n) - 1

    function solve(mask):
        if mask == fullMask: return 0
        if memo[mask] != -1: return memo[mask]

        pos = popcount(mask) + 1
        best = -INF
        for i from 0 to n - 1:
            if (mask & (1 << i)) == 0 and (mask & need[i]) == need[i]:
                best = max(best, score[i] * pos + solve(mask | (1 << i)))

        memo[mask] = best
        return best

    return solve(0)
```

---

### Method 3: Pro — Bottom-Up Iterative Bitmask DP + Unset-Bit Iteration ($\mathcal{O}(n \cdot 2^n + E)$ Time, $\mathcal{O}(2^n)$ Space)
- **The Key Optimization:** Evaluate `mask` iteratively in ascending numeric order (`0 .. 2^n - 1`). Because every transition `mask | (1 << i)` strictly increases the mask value, all predecessors of any state are guaranteed to be finalized before that state is visited! Combined with skipping `-1` states and looping solely over unset bits (`rem = fullMask ^ mask`), this minimizes overhead across every language.
- **Pseudocode:**
```text
function maxProfit_Pro(n, edges, score):
    if edges is empty:
        sort(score)
        return sum(score[i] * (i + 1) for i in 0..n-1)

    need = [0] * n
    for (u, v) in edges:
        need[v] |= (1 << u)

    fullMask = (1 << n) - 1
    dp = [-1] * (1 << n)
    dp[0] = 0

    for mask from 0 to fullMask:
        if dp[mask] == -1: continue
        pos = popcount(mask) + 1
        rem = fullMask ^ mask

        while rem != 0:
            bit = rem & -rem
            rem ^= bit
            i = ctz(bit)
            if (mask & need[i]) == need[i]:
                dp[mask | bit] = max(dp[mask | bit], dp[mask] + score[i] * pos)

    return dp[fullMask]
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.Arrays;

class Solution {
    public int maxProfit(int n, int[][] edges, int[] score) {
        // Step 1: Fast path when there are no dependencies (edges is empty)
        // By the Rearrangement Inequality, sorting scores ascending maximizes sum(pos * score)
        if (edges.length == 0) {
            int[] sorted = score.clone();
            Arrays.sort(sorted);
            int total = 0;
            for (int i = 0; i < n; i++) {
                total += sorted[i] * (i + 1);
            }
            return total;
        }

        // Step 2: Build prerequisite bitmasks: bit u in need[v] means u must come before v
        int[] need = new int[n];
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            need[v] |= (1 << u);
        }

        // Step 3: Allocate DP table of size 2^n; -1 marks unreachable subsets
        int maxMask = 1 << n;
        int fullMask = maxMask - 1;
        int[] dp = new int[maxMask];
        Arrays.fill(dp, -1);
        dp[0] = 0; // Base case: empty subset has 0 profit

        // Step 4: Sweep all bitmasks in ascending order (mask | bit > mask ensures topological DP order)
        for (int mask = 0; mask < maxMask; mask++) {
            int curProfit = dp[mask];
            if (curProfit == -1) continue; // Skip invalid / unreachable subsets

            // Next node placed occupies 1-based position (number of placed nodes + 1)
            int pos = Integer.bitCount(mask) + 1;

            // Iterate only over nodes NOT yet present in 'mask'
            int rem = fullMask ^ mask;
            while (rem != 0) {
                int bit = rem & -rem;                   // Isolate lowest unset node bit
                rem ^= bit;                             // Clear it from remaining candidates
                int i = Integer.numberOfTrailingZeros(bit);

                // Place node i if all its prerequisite bits are already set in 'mask'
                if ((mask & need[i]) == need[i]) {
                    int nextMask = mask | bit;
                    int cand = curProfit + score[i] * pos;
                    if (cand > dp[nextMask]) {
                        dp[nextMask] = cand;
                    }
                }
            }
        }

        // Step 5: Full bitmask holds the maximum profit across all valid topological orderings
        return dp[fullMask];
    }
}
```

---

### Python 3

```python
class Solution:
    def maxProfit(self, n: int, edges: list[list[int]], score: list[int]) -> int:
        # Step 1: Fast O(n log n) path when no ordering constraints exist
        if not edges:
            return sum((i + 1) * s for i, s in enumerate(sorted(score)))

        # Step 2: Precompute prerequisite bitmask need[v] for every node v
        need = [0] * n
        for u, v in edges:
            need[v] |= 1 << u

        # Step 3: Initialize DP array; -1 indicates subset 'mask' is unreachable
        max_mask = 1 << n
        full_mask = max_mask - 1
        dp = [-1] * max_mask
        dp[0] = 0

        # Precompute (bit_mask, prerequisite_mask, node_score) to avoid repeated shifts inside loop
        nodes = [(1 << i, need[i], score[i]) for i in range(n)]

        # Step 4: Bottom-up transition over all reachable subsets
        for mask in range(max_mask):
            cur_profit = dp[mask]
            if cur_profit == -1:
                continue  # Unreachable subset; prune immediately

            # 1-based position for the next node added to this subset
            pos = mask.bit_count() + 1

            # Try placing each remaining node whose prerequisites are satisfied
            for bit, req, val in nodes:
                if not (mask & bit) and (mask & req) == req:
                    next_mask = mask | bit
                    cand = cur_profit + val * pos
                    if cand > dp[next_mask]:
                        dp[next_mask] = cand

        # Step 5: Return optimal profit for all n nodes placed
        return dp[full_mask]
```

---

### C

```c
#include <stdlib.h>

// Comparator for sorting scores in ascending order when edgesSize == 0
static int cmpInt(const void* a, const void* b) {
    int x = *(const int*)a;
    int y = *(const int*)b;
    return (x > y) - (x < y);
}

int maxProfit(int n, int** edges, int edgesSize, int* edgesColSize, int* score, int scoreSize) {
    (void)edgesColSize;
    (void)scoreSize;

    // Step 1: Fast path for empty DAG -> sort scores ascending
    if (edgesSize == 0) {
        int* sorted = (int*)malloc((size_t)n * sizeof(int));
        for (int i = 0; i < n; i++) sorted[i] = score[i];
        qsort(sorted, (size_t)n, sizeof(int), cmpInt);

        int total = 0;
        for (int i = 0; i < n; i++) {
            total += sorted[i] * (i + 1);
        }
        free(sorted);
        return total;
    }

    // Step 2: Build prerequisite bitmasks need[v]
    int* need = (int*)calloc((size_t)n, sizeof(int));
    for (int e = 0; e < edgesSize; e++) {
        int u = edges[e][0];
        int v = edges[e][1];
        need[v] |= (1 << u);
    }

    // Step 3: Allocate DP array of size 2^n initialized to -1 (unreachable)
    int maxMask = 1 << n;
    int fullMask = maxMask - 1;
    int* dp = (int*)malloc((size_t)maxMask * sizeof(int));
    for (int m = 0; m < maxMask; m++) dp[m] = -1;
    dp[0] = 0;

    // Step 4: Bottom-up DP over ascending bitmasks
    for (int mask = 0; mask < maxMask; mask++) {
        int curProfit = dp[mask];
        if (curProfit == -1) continue;

        int pos = __builtin_popcount((unsigned int)mask) + 1;

        // Loop exclusively over nodes not yet placed in 'mask'
        int rem = fullMask ^ mask;
        while (rem != 0) {
            int bit = rem & -rem;
            rem ^= bit;
            int i = __builtin_ctz((unsigned int)bit);

            // Transition if all prerequisites of node i are already in 'mask'
            if ((mask & need[i]) == need[i]) {
                int nextMask = mask | bit;
                int cand = curProfit + score[i] * pos;
                if (cand > dp[nextMask]) {
                    dp[nextMask] = cand;
                }
            }
        }
    }

    // Step 5: Capture result and free heap allocations
    int ans = dp[fullMask];
    free(need);
    free(dp);
    return ans;
}
```

---

### C++

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
  public:
    int maxProfit(int n, vector<vector<int>>& edges, vector<int>& score) {
        // Step 1: Fast path when there are no dependency constraints
        if (edges.empty()) {
            vector<int> sorted = score;
            sort(sorted.begin(), sorted.end());
            int total = 0;
            for (int i = 0; i < n; i++) {
                total += sorted[i] * (i + 1);
            }
            return total;
        }

        // Step 2: Compute prerequisite bitmask need[v] for each node v
        vector<int> need(n, 0);
        for (const auto& edge : edges) {
            need[edge[1]] |= (1 << edge[0]);
        }

        // Step 3: Initialize DP table of size 2^n; -1 denotes unreachable subsets
        const int maxMask = 1 << n;
        const int fullMask = maxMask - 1;
        vector<int> dp(maxMask, -1);
        dp[0] = 0;

        // Step 4: Sweep masks bottom-up, extending only reachable subsets
        for (int mask = 0; mask < maxMask; mask++) {
            int curProfit = dp[mask];
            if (curProfit == -1) continue;

            // Next node takes 1-based position (popcount(mask) + 1)
            int pos = __builtin_popcount(static_cast<unsigned int>(mask)) + 1;

            // Iterate solely over unset bits via lowest-bit extraction
            int rem = fullMask ^ mask;
            while (rem != 0) {
                int bit = rem & -rem;
                rem ^= bit;
                int i = __builtin_ctz(static_cast<unsigned int>(bit));

                // Check whether all prerequisite nodes of i are already placed
                if ((mask & need[i]) == need[i]) {
                    int nextMask = mask | bit;
                    dp[nextMask] = max(dp[nextMask], curProfit + score[i] * pos);
                }
            }
        }

        // Step 5: Return maximum profit when every node has been placed
        return dp[fullMask];
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int MaxProfit(int n, int[][] edges, int[] score) {
        // Step 1: Fast path when DAG has zero edges (any permutation is valid)
        if (edges.Length == 0) {
            int[] sorted = (int[])score.Clone();
            Array.Sort(sorted);
            int total = 0;
            for (int i = 0; i < n; i++) {
                total += sorted[i] * (i + 1);
            }
            return total;
        }

        // Step 2: Build prerequisite bitmask need[v] for each node v
        int[] need = new int[n];
        for (int e = 0; e < edges.Length; e++) {
            need[edges[e][1]] |= (1 << edges[e][0]);
        }

        int maxMask = 1 << n;
        int fullMask = maxMask - 1;

        // Step 3: Precompute popcount and single-bit index lookup for version-independent O(1) access
        byte[] pop = new byte[maxMask];
        for (int m = 1; m < maxMask; m++) {
            pop[m] = (byte)(pop[m >> 1] + (m & 1));
        }

        int[] dp = new int[maxMask];
        Array.Fill(dp, -1);
        dp[0] = 0;

        // Step 4: Bottom-up DP sweep over all 2^n subsets
        for (int mask = 0; mask < maxMask; mask++) {
            int curProfit = dp[mask];
            if (curProfit == -1) continue;

            int pos = pop[mask] + 1;

            // Check every node i not yet in 'mask'
            for (int i = 0; i < n; i++) {
                int bit = 1 << i;
                if ((mask & bit) == 0 && (mask & need[i]) == need[i]) {
                    int nextMask = mask | bit;
                    int cand = curProfit + score[i] * pos;
                    if (cand > dp[nextMask]) {
                        dp[nextMask] = cand;
                    }
                }
            }
        }

        // Step 5: Return maximum profit stored at fullMask
        return dp[fullMask];
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number} n
 * @param {number[][]} edges
 * @param {number[]} score
 * @return {number}
 */
var maxProfit = function(n, edges, score) {
    // Step 1: Fast path when no prerequisite edges exist
    if (edges.length === 0) {
        const sorted = [...score].sort((a, b) => a - b);
        let total = 0;
        for (let i = 0; i < n; i++) {
            total += sorted[i] * (i + 1);
        }
        return total;
    }

    // Step 2: Precompute prerequisite bitmask need[v] for every node v
    const need = new Int32Array(n);
    for (let e = 0; e < edges.length; e++) {
        const u = edges[e][0];
        const v = edges[e][1];
        need[v] |= (1 << u);
    }

    const maxMask = 1 << n;
    const fullMask = maxMask - 1;

    // Step 3: Precompute popcount for each bitmask via pop[m] = pop[m >> 1] + (m & 1)
    const pop = new Uint8Array(maxMask);
    for (let m = 1; m < maxMask; m++) {
        pop[m] = pop[m >> 1] + (m & 1);
    }

    // Step 4: Initialize typed DP array (-1 marks unreachable states)
    const dp = new Int32Array(maxMask);
    dp.fill(-1);
    dp[0] = 0;

    // Step 5: Iterative bitmask DP iterating solely over unset bits
    for (let mask = 0; mask < maxMask; mask++) {
        const curProfit = dp[mask];
        if (curProfit === -1) continue;

        const pos = pop[mask] + 1;
        let rem = fullMask ^ mask;

        while (rem !== 0) {
            const bit = rem & -rem;               // Lowest unset node bit
            rem ^= bit;
            const i = 31 - Math.clz32(bit);       // Node index corresponding to 'bit'

            // Check if all dependencies of node i are already present in 'mask'
            if ((mask & need[i]) === need[i]) {
                const nextMask = mask | bit;
                const cand = curProfit + score[i] * pos;
                if (cand > dp[nextMask]) {
                    dp[nextMask] = cand;
                }
            }
        }
    }

    // Step 6: Return optimal profit once all n nodes are placed
    return dp[fullMask];
};
```

---

### TypeScript

```typescript
function maxProfit(n: number, edges: number[][], score: number[]): number {
    // Step 1: Fast O(n log n) shortcut when the DAG has no edges
    if (edges.length === 0) {
        const sorted: number[] = [...score].sort((a, b) => a - b);
        let total = 0;
        for (let i = 0; i < n; i++) {
            total += sorted[i] * (i + 1);
        }
        return total;
    }

    // Step 2: Record prerequisite bitmask need[v] for each directed edge u -> v
    const need = new Int32Array(n);
    for (let e = 0; e < edges.length; e++) {
        const u: number = edges[e][0];
        const v: number = edges[e][1];
        need[v] |= (1 << u);
    }

    const maxMask: number = 1 << n;
    const fullMask: number = maxMask - 1;

    // Step 3: Precompute popcount table in O(2^n)
    const pop = new Uint8Array(maxMask);
    for (let m = 1; m < maxMask; m++) {
        pop[m] = pop[m >> 1] + (m & 1);
    }

    // Step 4: Initialize typed DP array (-1 means state is unreachable)
    const dp = new Int32Array(maxMask);
    dp.fill(-1);
    dp[0] = 0;

    // Step 5: Bottom-up DP sweep over ascending bitmasks
    for (let mask = 0; mask < maxMask; mask++) {
        const curProfit: number = dp[mask];
        if (curProfit === -1) continue;

        const pos: number = pop[mask] + 1;
        let rem: number = fullMask ^ mask;

        while (rem !== 0) {
            const bit: number = rem & -rem;
            rem ^= bit;
            const i: number = 31 - Math.clz32(bit);

            // Unlock node i only when every prerequisite bit is already set in 'mask'
            if ((mask & need[i]) === need[i]) {
                const nextMask: number = mask | bit;
                const cand: number = curProfit + score[i] * pos;
                if (cand > dp[nextMask]) {
                    dp[nextMask] = cand;
                }
            }
        }
    }

    // Step 6: Return maximum profit stored at fullMask
    return dp[fullMask];
}
```

---

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}(n \cdot 2^n + E)$ | Building `need[]` takes $\mathcal{O}(n + E)$. The DP visits up to $2^n$ masks, inspecting at most $n$ unset nodes per reachable state ($\approx \frac{n}{2} \cdot 2^n$ average bitwise checks, or $\mathcal{O}(n \log n)$ when $E = 0$). |
| **Space Complexity** | $\mathcal{O}(2^n)$ | `dp` array of size $2^n$ (~`16 MB` for $n = 22$), plus `need[n]` of negligible $\mathcal{O}(n)$ space. |

---

## 10. Edge Cases & Common Pitfalls

1. **Wrong Prerequisite Bit Check:**
   - **Pitfall:** Checking `(mask & need[i]) != 0` instead of `(mask & need[i]) == need[i]` allows node `i` to launch when only **one** of its multiple parents has finished!
   - **Fix:** Always require **all** prerequisite bits to be present: `(mask & need[i]) == need[i]`.
2. **Initializing `dp[]` to `0` Instead of `-1`:**
   - **Pitfall:** Setting all `dp[mask] = 0` lets invalid/unreachable masks propagate illegal transitions as valid `0`-profit states! (Even though `score[i] > 0`, invalid paths could build from skipped prerequisites.)
   - **Fix:** Initialize `dp` to `-1` (`dp[0] = 0`) and skip any `mask` where `dp[mask] == -1`.
3. **1-Based vs 0-Based Position Weight:**
   - **Pitfall:** Multiplying by `popcount(mask)` instead of `popcount(mask) + 1`.
   - **Fix:** The very first node placed (`mask = 0`) is at **position `1`**, so `pos = popcount(mask) + 1`.
4. **Assuming Greedy Largest/Smallest Score Works:**
   - **Counterexample:** Even with two nodes `0 -> 1`, if `score = [100, 1]`, node `0` MUST precede node `1`. More subtly, a small-score node might unlock a huge-score subtree, so saving low scores for early positions vs unlocking high scores late creates conflicts only Bitmask DP resolves optimally.

---

## 11. Key Takeaways & Interview Tips

- Whenever $n \le 22$ in a **scheduling / ordering / DAG** problem where the future state depends only on **which subset** of elements has been chosen so far, **Bitmask DP over `mask` ($0 .. 2^n - 1$)** is the canonical optimal tool!
- Notice how iterating `mask` in increasing integer order (`0 .. 2^n - 1`) *automatically* visits states in topological order of subset inclusion, eliminating recursion overhead completely.
- Checking `edges.empty()` as an $\mathcal{O}(n \log n)$ Rearrangement Inequality fast-path shows strong mathematical awareness and prevents unnecessary exponential work on unconstrained inputs.
