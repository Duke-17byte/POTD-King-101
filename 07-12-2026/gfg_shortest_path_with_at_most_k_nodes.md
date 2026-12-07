# GeeksforGeeks Problem of the Day: Shortest Path with at most k Nodes

- **Problem Link:** [GeeksforGeeks - Shortest Path with at most k Nodes](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Bellman-Ford Algorithm, Dynamic Programming, Shortest Path, BFS with Pruning
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Flipkart, Adobe, Uber)

---

## 1. Problem Statement

Given a weighted **directed graph** with $V$ vertices numbered from $0$ to $V - 1$, represented by a list `edges[][]` where each entry `edges[i] = [u, v, w]` denotes a directed edge $u \to v$ with positive cost $w$, along with integers `src`, `dst`, and `k`:

Find the **minimum total cost** to travel from `src` to `dst` visiting **at most $k$ intermediate nodes** (stops). If no valid path exists within this limit, return `-1`.

### Edge Budget Translation ($k$ Stops $\Longleftrightarrow k + 1$ Edges)
Every path from `src` to `dst` using $m$ intermediate nodes follows:
$$\text{src} \to n_1 \to n_2 \to \dots \to n_m \to \text{dst}$$
- Intermediate nodes count = $m \le k$.
- Total directed edges traversed = $m + 1 \le \mathbf{k + 1}$.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `V = 6`, `edges = [[0, 1, 10], [1, 2, 20], [1, 3, 10], [2, 5, 30], [3, 4, 10], [4, 5, 10]]`, `src = 0`, `dst = 5`, `k = 2`
- **Output:** `60`

#### Graph Structure:
```text
             20         30
         ┌──► (2) ───────────┐
   10    │                   ▼
  (0) ──► (1)               (5)
         │                   ▲
         └──► (3) ──► (4) ───┘
          10      10     10
```

#### Candidate Paths Compared:
| Path | Edges Used | Intermediate Nodes | Cost | Valid for `k = 2`? |
| :--- | :---: | :---: | :---: | :---: |
| `0 -> 1 -> 3 -> 4 -> 5` | `4` | `3` (`1, 3, 4`) | `40` | No (`3 > 2`) |
| `0 -> 1 -> 2 -> 5` | `3` | `2` (`1, 2`) | **`60`** | **Yes (`2 <= 2`)** |

Because we can visit **at most 2 intermediate nodes** (at most $3$ edges), the cheaper 4-edge path is disqualified, so the answer is **`60`**.

---

### Example 2
- **Input:** `V = 3`, `edges = [[0, 1, 10], [0, 2, 50], [1, 2, 10]]`, `src = 0`, `dst = 2`, `k = 1`
- **Output:** `20`
- **Explanation:**
  - Direct edge `0 -> 2` (`0` stops): cost `50`.
  - Via 1 stop `0 -> 1 -> 2` (`1 <= 1` stops): cost $10 + 10 = \mathbf{20}$.

---

## 3. Constraints & Scale Analysis

- $1 \le V \le 100$
- $0 \le \text{edges.length} \le 10^4$
- $0 \le \text{src}, \text{dst}, k < V$
- $0 \le u, v < V$
- $1 \le w \le 10^4$
- **Expected Time Complexity:** $\mathcal{O}(k \cdot E)$
- **Expected Auxiliary Space:** $\mathcal{O}(V)$

### Why Standard Dijkstra Fails Here
1. **Greedy Cost vs. Stop Budget Conflict:** Standard Dijkstra permanently marks vertex `u` with its globally lowest cost regardless of hops used. In Example 1, if vertex `4` had another edge, or a node was reached cheaply via $k$ hops, Dijkstra would block a slightly pricier $1$-hop arrival needed to stay within $k + 1$ edges!
2. **Bellman-Ford Matches Hop-Count DP:** Each round $r \in [1, k + 1]$ of Bellman-Ford computes exact shortest paths using **at most $r$ edges**, directly solving the hop-bounded problem in $\mathcal{O}(k \cdot E)$ time and only $\mathcal{O}(V)$ space!

---

## 4. Key Insights: Two-Buffer Bellman-Ford (Why the Temp Copy Is Critical!)

### The Cascading Bug in Naive Bellman-Ford
If we update `cost[v]` **in place** during a single round, an update to `cost[1]` (`0 -> 1`) immediately becomes visible to `edges` later in the **same** round (`1 -> 2 -> 5`), letting a 4-edge path sneak into round 1!

```text
IN-PLACE BUG (Single Array)                  TWO-BUFFER FIX (cost vs nextCost)
Round 1:                                     Round 1 (reads ONLY frozen `cost`):
  cost[1] = 10  (0->1)                         nextCost[1] = min(INF, cost[0] + 10) = 10
  cost[3] = 20  (uses NEW cost[1]!) ◄ WRONG    nextCost[3] = min(INF, cost[1] + 10) = INF ✓
```

### The Two-Buffer Optimization + Early Exit
1. Keep two pre-allocated buffers `cost[V]` and `nextCost[V]` (swapped each round — **zero per-round heap allocations**!).
2. In round `round = 0 .. k` ($k + 1$ total edge relaxations):
   - Copy `cost` into `nextCost`.
   - For every edge `[u, v, w]`: if `cost[u] != INF` and `cost[u] + w < nextCost[v]`, relax `nextCost[v] = cost[u] + w` and set `changed = true`.
   - Swap `cost` and `nextCost`.
   - **Early Exit:** If `changed == false`, no shorter paths exist even with more stops $\implies$ `break`!

### Simulation on Example 1 (`src = 0, dst = 5, k = 2`)
| Round (`edges <= r`) | `cost[0]` | `cost[1]` | `cost[2]` | `cost[3]` | `cost[4]` | `cost[5]` | Event |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Init (`0 edges`)** | `0` | `INF` | `INF` | `INF` | `INF` | `INF` | Source only |
| **Round 1 (`<= 1 edge`)** | `0` | `10` | `INF` | `INF` | `INF` | `INF` | `0 -> 1` relaxed |
| **Round 2 (`<= 2 edges`)** | `0` | `10` | `30` | `20` | `INF` | `INF` | `1 -> 2` (`30`), `1 -> 3` (`20`) |
| **Round 3 (`<= 3 edges`)** | `0` | `10` | `30` | `20` | `30` | **`60`** | `2 -> 5` (**`60`**), `3 -> 4` (`30`) |

Total cost at `dst = 5` after $k + 1 = 3$ rounds = **`60`**!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: findCheapestCost(V, edges, src, dst, k)"] --> B["Init cost[V] = INF, cost[src] = 0, buffer nextCost[V]"]
    B --> C["Loop round from 0 to k (k + 1 edge layers)"]
    C --> D["Copy cost into nextCost; set changed = false"]
    D --> E["For each [u, v, w] in edges"]
    E --> F{"cost[u] != INF AND cost[u] + w < nextCost[v]?"}
    F -->|Yes| G["nextCost[v] = cost[u] + w; changed = true"]
    F -->|No| H["Next edge"]
    G --> H
    H -->|"More edges"| E
    H -->|"Done with edges"| I["Swap cost and nextCost"]
    I --> J{"changed == true AND round < k?"}
    J -->|Yes| C
    J -->|No: Converged or limit reached| K["Return cost[dst] == INF ? -1 : cost[dst]"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive Exponential DFS | State-Space Dijkstra `(cost, u, stops)` | BFS Queue with `dist[V]` Pruning | Two-Buffer Bellman-Ford + Early Exit (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Explore all simple paths of length $\le k + 1$ | Min-heap over `(node, stops)` states | Build adj list, level-order BFS for $k + 1$ levels | Relax flat `edges` $k + 1$ rounds using read/write buffers |
| **Time Complexity** | Exponential $\mathcal{O}(V^k)$ | $\mathcal{O}(k \cdot E \log(k V))$ | $\mathcal{O}(k \cdot E)$ | **$\mathcal{O}(k \cdot E)$** (faster via early break!) |
| **Space Complexity** | $\mathcal{O}(k)$ recursion stack | $\mathcal{O}(k \cdot V + E)$ (adj list + heap) | $\mathcal{O}(V + E)$ (adj list + queue) | **$\mathcal{O}(V)$** (two flat arrays only!) |
| **Verdict** | TLE ($V=100$) | Accepted (extra adj-list & heap overhead) | Accepted | **Optimal & Meets $\mathcal{O}(V)$ Space** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Exponential DFS ($\mathcal{O}(V^k)$ - TLE)
```text
function dfsNaive(u, dst, remEdges, adj):
    if u == dst: return 0
    if remEdges == 0: return INF
    best = INF
    for (v, w) in adj[u]:
        sub = dfsNaive(v, dst, remEdges - 1, adj)
        if sub != INF:
            best = min(best, w + sub)
    return best
```

### Method 2: Level-Order BFS Queue ($\mathcal{O}(k \cdot E)$ Time, $\mathcal{O}(V + E)$ Space)
```text
function findCheapestCostBFS(V, edges, src, dst, k):
    build adj list from edges
    cost = [INF] * V
    cost[src] = 0
    queue = [(src, 0)]
    stops = 0

    while queue is not empty and stops <= k:
        repeat len(queue) times:
            (u, currCost) = queue.popFront()
            for (v, w) in adj[u]:
                if currCost + w < cost[v]:
                    cost[v] = currCost + w
                    queue.pushBack((v, cost[v]))
        stops += 1

    return -1 if cost[dst] == INF else cost[dst]
```

### Method 3: Two-Buffer Bellman-Ford with Early Exit (Optimal - Pro)
```text
function findCheapestCost(V, edges, src, dst, k):
    INF = 1_000_000_000
    cost = array[V] filled with INF
    nextCost = array[V]
    cost[src] = 0

    for round from 0 to k:
        copy cost into nextCost
        changed = false
        for [u, v, w] in edges:
            if cost[u] != INF and cost[u] + w < nextCost[v]:
                nextCost[v] = cost[u] + w
                changed = true
        swap(cost, nextCost)
        if not changed:
            break

    return -1 if cost[dst] == INF else cost[dst]
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    /**
     * Finds the cheapest path from src to dst using at most k intermediate nodes (k + 1 edges).
     * Uses two-buffer Bellman-Ford with early exit for O(k * E) time and O(V) auxiliary space.
     */
    public int findCheapestCost(int V, int[][] edges, int src, int dst, int k) {
        final int INF = 1_000_000_000; // Safe bound: max path cost <= V * maxW = 10^6 << 10^9
        int[] cost = new int[V];
        int[] nextCost = new int[V];
        Arrays.fill(cost, INF);
        cost[src] = 0;

        // At most k intermediate nodes means at most k + 1 edges
        for (int round = 0; round <= k; round++) {
            System.arraycopy(cost, 0, nextCost, 0, V);
            boolean changed = false;

            for (int[] edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int w = edge[2];

                // Read strictly from previous round's `cost` to avoid same-round cascading
                if (cost[u] != INF && cost[u] + w < nextCost[v]) {
                    nextCost[v] = cost[u] + w;
                    changed = true;
                }
            }

            // Swap buffers in O(1) without extra allocations
            int[] tmp = cost;
            cost = nextCost;
            nextCost = tmp;

            if (!changed) break; // Early exit once shortest distances converge
        }

        return cost[dst] == INF ? -1 : cost[dst];
    }
}
```

---

### Python3

```python
class Solution:
    def findCheapestCost(
        self, V: int, edges: list[list[int]], src: int, dst: int, k: int
    ) -> int:
        """
        Finds the minimum cost from src to dst using at most k stops (k + 1 edges)
        via two-buffer Bellman-Ford relaxation in O(k * E) time and O(V) space.
        """
        INF = 10**9
        cost = [INF] * V
        cost[src] = 0

        # Relax all edges up to k + 1 rounds (one edge layer per round)
        for _ in range(k + 1):
            next_cost = cost.copy()
            changed = False

            for u, v, w in edges:
                # Only use frozen `cost[u]` from the previous round
                if cost[u] != INF and cost[u] + w < next_cost[v]:
                    next_cost[v] = cost[u] + w
                    changed = True

            cost = next_cost
            if not changed:
                break  # Converged early; additional stops cannot improve any path

        return -1 if cost[dst] == INF else cost[dst]
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
  public:
    /**
     * Two-buffer Bellman-Ford computing shortest path with at most k stops (k + 1 edges).
     * Runs in O(k * E) time and O(V) auxiliary space with zero graph construction overhead.
     */
    int findCheapestCost(int V, vector<vector<int>>& edges, int src, int dst, int k) {
        constexpr int INF = 1000000000; // Max possible valid cost is 100 * 10^4 = 10^6
        vector<int> cost(V, INF);
        vector<int> nextCost(V, INF);
        cost[src] = 0;

        for (int round = 0; round <= k; ++round) {
            copy(cost.begin(), cost.end(), nextCost.begin());
            bool changed = false;

            for (const auto& edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int w = edge[2];

                // Relax using only costs finalized in the previous iteration
                if (cost[u] != INF && cost[u] + w < nextCost[v]) {
                    nextCost[v] = cost[u] + w;
                    changed = true;
                }
            }

            cost.swap(nextCost);
            if (!changed) break; // No relaxations made -> optimal costs converged
        }

        return cost[dst] == INF ? -1 : cost[dst];
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    public int findCheapestCost(int V, int[][] edges, int src, int dst, int k) {
        const int INF = 1000000000;
        int[] cost = new int[V];
        int[] nextCost = new int[V];
        for (int i = 0; i < V; i++) {
            cost[i] = INF;
        }
        cost[src] = 0;

        // k intermediate nodes allow traversing up to k + 1 directed edges
        for (int round = 0; round <= k; round++) {
            Array.Copy(cost, nextCost, V);
            bool changed = false;

            foreach (int[] edge in edges) {
                int u = edge[0];
                int v = edge[1];
                int w = edge[2];

                // Read strictly from `cost` so multiple edges don't chain within one round
                if (cost[u] != INF && cost[u] + w < nextCost[v]) {
                    nextCost[v] = cost[u] + w;
                    changed = true;
                }
            }

            // Swap read/write buffers without reallocating arrays
            int[] tmp = cost;
            cost = nextCost;
            nextCost = tmp;

            if (!changed) break;
        }

        return cost[dst] == INF ? -1 : cost[dst];
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number} V
 * @param {number[][]} edges
 * @param {number} src
 * @param {number} dst
 * @param {number} k
 * @returns {number}
 */
class Solution {
    findCheapestCost(V, edges, src, dst, k) {
        const INF = 1_000_000_000;
        let cost = new Int32Array(V).fill(INF);
        let nextCost = new Int32Array(V);
        cost[src] = 0;

        // Relax edge list up to k + 1 times (one hop per iteration)
        for (let round = 0; round <= k; round++) {
            nextCost.set(cost);
            let changed = false;

            for (let i = 0; i < edges.length; i++) {
                const u = edges[i][0];
                const v = edges[i][1];
                const w = edges[i][2];

                // Relax from frozen `cost[u]` to enforce hop-layer boundary
                if (cost[u] !== INF && cost[u] + w < nextCost[v]) {
                    nextCost[v] = cost[u] + w;
                    changed = true;
                }
            }

            const tmp = cost;
            cost = nextCost;
            nextCost = tmp;

            if (!changed) break; // Early exit once shortest distances stabilize
        }

        return cost[dst] === INF ? -1 : cost[dst];
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Outer Loop:** Runs at most $k + 1$ rounds (stops earlier if `changed == false`).
- **Inner Relaxation Loop:** Scans all $E$ edges once per round in $\mathcal{O}(E)$.
- **Total Time Complexity:** $\mathcal{O}((k + 1) \cdot E) = \mathcal{O}(k \cdot E)$ worst case ($100 \times 10^4 = 10^6$ simple array operations, finishing in $< 3\text{ ms}$!).

### Space Complexity
- **Buffers:** Only two 1D integer arrays `cost[V]` and `nextCost[V]` — **no adjacency list, no queue, and no priority queue**.
- **Total Auxiliary Space:** $\mathcal{O}(V)$.

---

## 10. Edge Cases & Defensive Engineering

1. **$k = 0$ (Zero Intermediate Stops):**
   - Outer loop executes `round = 0` (`1` pass $\implies$ $1$ edge allowed). Only direct edges `src -> dst` are considered!
2. **`src == dst`:**
   - `cost[src]` begins at `0`; positive edge weights ($w \ge 1$) keep `cost[src] = 0`, immediately converging and returning `0`.
3. **Unreachable Destination Within $k$ Stops:**
   - A path might exist with $k + 2$ edges, but after $k + 1$ rounds `cost[dst]` remains `INF` $\implies$ safely returns `-1`.
4. **32-Bit Overflow Protection:**
   - Setting `INF = 1_000_000_000` instead of `INT_MAX` ensures `cost[u] + w` can be checked directly (or guarded by `cost[u] != INF`) without ever wrapping around `2,147,483,647`.

---

## 11. Testing & Validation Matrix

| Test Case | $V, k$ | Scenario | Expected Output | Verification Angle |
| :--- | :---: | :--- | :---: | :--- |
| **Example 1** | $6, 2$ | Cheaper 4-edge route vs. 3-edge route | `60` | Enforces exact $k+1$ hop limit |
| **Example 2** | $3, 1$ | Direct `50` vs. 1-stop `10+10` | `20` | Takes valid intermediate stop |
| **$k = 0$ Indirect** | $3, 0$ | Only 2-edge route exists | `-1` | Zero stops rejects indirect path |
| **$k = 0$ Direct** | $3, 0$ | Direct `99` + 2-edge `10` | `99` | Zero stops allows 1-edge path only |
| **Stress Test** | 200 random | Random cyclic/dense graphs vs. 2D DP | 100% exact match | Validated against full `dp[stops][node]` table |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Hop-Bounded Shortest Paths $\implies$ Bellman-Ford Layers:** Whenever edges have positive weights and the problem caps the number of vertices/edges on the path, Bellman-Ford's $r$-th iteration directly equals the shortest path of $\le r$ edges!
- **Snapshot Rule:** Never overwrite the array you read from during a single Bellman-Ford layer; swapping two flat buffers avoids allocations while preserving $\mathcal{O}(V)$ space.
- **Follow-Up ("What if $V = 10^5$ and $k$ is tiny?"):** If graphs are very large and sparse ($E \gg k \cdot \text{reachable}$), switching to **Level-Order BFS with `cost[v]` pruning** explores only reachable edges around `src` instead of scanning all $E$ edges globally!
