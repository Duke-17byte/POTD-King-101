# GeeksforGeeks Problem of the Day: M-Coloring Problem

- **Problem Link:** [GeeksforGeeks - M-Coloring Problem](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Backtracking, Symmetry Breaking, Fail-First Heuristic, Constraint Satisfaction, NP-Complete
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Adobe, Goldman Sachs, Morgan Stanley)

---

## 1. Problem Statement

Given an undirected graph represented by an adjacency list `adj` with $V$ vertices numbered from $0$ to $V - 1$ ($V = |adj|$) and an integer $m$ representing the maximum number of available colors, determine whether it is possible to color all vertices using **at most $m$ colors** such that **no two adjacent vertices share the same color**.

Return `true` if a valid $m$-coloring exists, and `false` otherwise.

### Mathematical Formulation
Let the undirected graph be $G = (V, E)$. A **proper $m$-coloring** is a mapping:
$$c : V \to \{1, 2, \dots, m\}$$
such that for every edge $(u, v) \in E$:
$$c(u) \neq c(v)$$
The minimum $m$ for which a proper $m$-coloring exists is called the **chromatic number** $\chi(G)$ of the graph. The problem asks whether $\chi(G) \le m$.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Valid 3-Coloring)
- **Input:** `adj = [[1, 2, 3], [0, 2], [0, 1, 3], [0, 2]]`, `m = 3`
- **Output:** `true`
- **Explanation:**
  - $V = 4$ vertices $\{0, 1, 2, 3\}$ with edges $(0,1), (1,2), (2,3), (3,0), (0,2)$.
  - Notice vertices $\{0, 1, 2\}$ form a triangle, requiring 3 distinct colors.
  - Vertex `3` only connects to `0` and `2`, so it can safely reuse the same color as vertex `1`!
  - Valid assignment: `color[0] = 1`, `color[2] = 2`, `color[1] = 3`, `color[3] = 3`.
  - Output: **`true`**.

#### Graph Topology Visualization:
```
    (0) [Color 1] --------- (1) [Color 3]
     |  \                    |
     |    \                  |
     |      \                |
    (3) -----\------------- (2) [Color 2]
  [Color 3]
```

---

### Example 2 (Impossible 2-Coloring on $K_3$)
- **Input:** `adj = [[1, 2], [0, 2], [0, 1]]`, `m = 2`
- **Output:** `false`
- **Explanation:**
  - Complete graph $K_3$ (triangle): every vertex is connected to every other vertex.
  - Vertex `0` gets Color `1`.
  - Vertex `1` gets Color `2`.
  - Vertex `2` connects to both `0` (Color `1`) and `1` (Color `2`), leaving zero valid colors within $\{1, 2\}$.
  - Backtracking exhausts all options and returns **`false`**.

---

## 3. Constraints & Scale Analysis

- $1 \le V \le 20$ (`V = adj.size()`)
- $0 \le \text{edges} \le \frac{V(V - 1)}{2}$
- $1 \le m \le V$ (or larger integer)

### Computational Complexity Note
The $M$-Coloring Decision Problem is **NP-Complete** (for $m \ge 3$). Consequently, no polynomial-time algorithm is known, and exponential state exploration (Backtracking) is expected—which is why $V \le 20$. However, **pruning and symmetry breaking** dramatically cut the search tree from $m^V$ down by orders of magnitude!

---

## 4. Key Insights & Pro Optimizations

Standard naive backtracking tries colors `1 .. m` for vertices `0 .. V - 1` sequentially. We can upgrade this into a **Pro-Grade Constraint Solver** using three mathematical optimizations:

### Optimization 1: $\mathcal{O}(1)$ & Linear Boundary Guards
1. **Self-Loop Check:** If any vertex $u$ appears in `adj[u]`, then $c(u) \neq c(u)$ is impossible $\implies$ immediately return `false`.
2. **Abundant Colors ($m \ge V$):** With at least $V$ colors (and no self-loops), every vertex can simply be assigned its own unique color $\implies$ immediately return `true`!
3. **Single Color ($m == 1$):** Valid if and only if the graph has **zero edges** (`adj[i].isEmpty()` for all $i$).

### Optimization 2: Fail-First Heuristic (Descending Degree Order)
Sort the vertices in **descending order of degree** (`adj[u].size()`) before backtracking:
- High-degree vertices are the most constrained nodes in the graph.
- Placing them at the top of the recursion tree detects dead ends (like $K_4$ cliques) within the first few steps rather than after coloring 15 leaf nodes first!

### Optimization 3: Canonical Symmetry Breaking (`1 .. min(m, maxColorUsed + 1)`)
All colors not yet used anywhere in the partial coloring are **completely symmetric / interchangeable**:
- At step $0$, trying Color `1`, Color `2`, ..., Color `m` explores $m$ completely identical subtrees!
- **Canonical Rule:** If the highest color ID used so far among previously colored vertices is `maxColorUsed`, the current vertex only needs to try colors:
  $$1 \le c \le \min(m, \; \text{maxColorUsed} + 1)$$
- **Proof:** Any valid $m$-coloring can have its colors permuted by a bijection $\pi$ in order of first appearance along `order[]`. Under this canonical relabeling, every vertex uses either an already-seen color or the very next unused color `maxColorUsed + 1`.
- This shrinks the root branching factor from $m$ down to **1**, eliminating redundant $m!$ color permutations!

```
               SEARCH TREE COMPARISON (m = 4, V = 4)
               
  Standard Backtracking:           Canonical Symmetry Breaking:
  Root branches: 4 (1, 2, 3, 4)    Root branches: 1 (only 1!)
  Depth 1:       4 each            Depth 1:       <= 2 (1, 2)
  Depth 2:       4 each            Depth 2:       <= 3 (1, 2, 3)
  ------------------------------------------------------------------
  Eliminates m! redundant isomorphic colorings automatically!
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: graphColoring(adj, m)"] --> B{"Any self-loop u in adj[u]?"}
    B -->|Yes| C["Return false"]
    B -->|No| D{"m >= V?"}
    D -->|Yes| E["Return true"]
    D -->|No| F{"m == 1?"}
    F -->|Yes| G["Return true iff all adj[i] empty"]
    F -->|No| H["Sort vertices in descending order of degree"]
    H --> I["Call backtrack(idx = 0, maxColorUsed = 0)"]
    I --> J{"idx == V?"}
    J -->|Yes| K["Return true (Valid coloring found)"]
    J -->|No| L["u = order[idx]; limit = min(m, maxColorUsed + 1)"]
    L --> M["Loop c from 1 to limit"]
    M --> N{"Any neighbor of u has color == c?"}
    N -->|Yes| O["Try next c"]
    N -->|No: Safe!| P["color[u] = c; recurse(idx + 1, max(maxColorUsed, c))"]
    P --> Q{"Recursion returned true?"}
    Q -->|Yes| K
    Q -->|No| R["Backtrack: color[u] = 0"]
    R --> O
    O --> S{"More c <= limit?"}
    S -->|Yes| M
    S -->|No| T["Return false"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Full State Generation | Standard Backtracking | Degree-Ordered + Symmetry Breaking Backtracking (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Generate all $m^V$ color assignments, then check edges | Prune invalid assignments per vertex $0 \dots V-1$ | Order by descending degree + cap colors at `maxColorUsed + 1` |
| **Worst-Case Time** | $\mathcal{O}(m^V \cdot E)$ | $\mathcal{O}(m^V)$ | $\mathcal{O}\left(\sum_{k=1}^{m} S(V, k)\right)$ (drastically pruned Bell/Stirling space) |
| **Root Branching** | $m$ | $m$ | **$1$** |
| **Fast Exits** | None | None | Self-loop, $m \ge V$, $m = 1$ in $\mathcal{O}(V + E)$ |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Brute Force ($\mathcal{O}(m^V \cdot E)$ - TLE)
```text
function graphColoringNaive(adj, m):
    V = len(adj)
    color = array[V]

    function generateAndVerify(idx):
        if idx == V:
            for u from 0 to V - 1:
                for neighbor in adj[u]:
                    if color[u] == color[neighbor]:
                        return false
            return true

        for c from 1 to m:
            color[idx] = c
            if generateAndVerify(idx + 1):
                return true
        return false

    return generateAndVerify(0)
```

### Method 2: Standard Backtracking ($\mathcal{O}(m^V)$)
```text
function graphColoringBasic(adj, m):
    V = len(adj)
    color = array[V] filled with 0

    function solve(u):
        if u == V: return true
        for c from 1 to m:
            if all neighbors of u have color != c and u != neighbor:
                color[u] = c
                if solve(u + 1): return true
                color[u] = 0
        return false

    return solve(0)
```

### Method 3: Fail-First Degree Ordering + Canonical Symmetry Breaking (Optimal - Pro)
```text
function graphColoring(adj, m):
    V = len(adj)
    // 1. Self-loop & boundary fast exits
    for u from 0 to V - 1:
        if u in adj[u]: return false
    if m >= V: return true
    if m == 1: return all(len(adj[u]) == 0 for u in 0..V-1)

    // 2. Sort vertices by descending degree
    order = sort(0..V-1 by len(adj[u]) descending)
    color = array[V] filled with 0

    // 3. Backtrack with symmetry breaking
    function backtrack(idx, maxColorUsed):
        if idx == V:
            return true

        u = order[idx]
        limit = min(m, maxColorUsed + 1)

        for c from 1 to limit:
            safe = true
            for neighbor in adj[u]:
                if color[neighbor] == c:
                    safe = false
                    break
            if safe:
                color[u] = c
                if backtrack(idx + 1, max(maxColorUsed, c)):
                    return true
                color[u] = 0

        return false

    return backtrack(0, 0)
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    private boolean backtrack(int idx, int maxColorUsed, int v, int m,
                              Integer[] order, ArrayList<ArrayList<Integer>> adj, int[] color) {
        if (idx == v) {
            return true;
        }

        int u = order[idx];
        int limit = Math.min(m, maxColorUsed + 1);

        for (int c = 1; c <= limit; c++) {
            boolean safe = true;
            for (int neighbor : adj.get(u)) {
                if (color[neighbor] == c) {
                    safe = false;
                    break;
                }
            }

            if (safe) {
                color[u] = c;
                if (backtrack(idx + 1, Math.max(maxColorUsed, c), v, m, order, adj, color)) {
                    return true;
                }
                color[u] = 0; // Backtrack
            }
        }

        return false;
    }

    /**
     * Determines if the undirected graph can be colored with at most m colors.
     */
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        int v = adj.size();

        // Check self-loops
        for (int i = 0; i < v; i++) {
            for (int neighbor : adj.get(i)) {
                if (neighbor == i) {
                    return false;
                }
            }
        }

        if (m >= v) return true;
        if (m <= 0) return v == 0;
        if (m == 1) {
            for (int i = 0; i < v; i++) {
                if (!adj.get(i).isEmpty()) return false;
            }
            return true;
        }

        // Order vertices by descending degree (fail-first heuristic)
        Integer[] order = new Integer[v];
        for (int i = 0; i < v; i++) order[i] = i;
        Arrays.sort(order, (a, b) -> Integer.compare(adj.get(b).size(), adj.get(a).size()));

        int[] color = new int[v];
        return backtrack(0, 0, v, m, order, adj, color);
    }
}
```

---

### Python3

```python
class Solution:
    def graphColoring(self, adj, m):
        """
        Determines whether graph adj can be properly colored with at most m colors
        using descending degree ordering and canonical symmetry breaking.
        """
        v = len(adj)

        # Self-loop check
        for i in range(v):
            if i in adj[i]:
                return False

        if m >= v:
            return True
        if m <= 0:
            return v == 0
        if m == 1:
            return all(len(adj[i]) == 0 for i in range(v))

        # Order vertices by descending degree
        order = sorted(range(v), key=lambda u: len(adj[u]), reverse=True)
        color = [0] * v

        def backtrack(idx: int, max_color_used: int) -> bool:
            if idx == v:
                return True

            u = order[idx]
            limit = min(m, max_color_used + 1)
            neighbors = adj[u]

            for c in range(1, limit + 1):
                if all(color[nb] != c for nb in neighbors):
                    color[u] = c
                    if backtrack(idx + 1, c if c > max_color_used else max_color_used):
                        return True
                    color[u] = 0

            return False

        return backtrack(0, 0)
```

---

### C++ (17)

```cpp
#include <vector>
#include <algorithm>
#include <numeric>

using namespace std;

class Solution {
  private:
    bool backtrack(int idx, int maxColorUsed, int v, int m,
                   const vector<int>& order, const vector<vector<int>>& adj, vector<int>& color) {
        if (idx == v) {
            return true;
        }

        int u = order[idx];
        int limit = min(m, maxColorUsed + 1);

        for (int c = 1; c <= limit; ++c) {
            bool safe = true;
            for (int neighbor : adj[u]) {
                if (color[neighbor] == c) {
                    safe = false;
                    break;
                }
            }

            if (safe) {
                color[u] = c;
                if (backtrack(idx + 1, max(maxColorUsed, c), v, m, order, adj, color)) {
                    return true;
                }
                color[u] = 0; // Backtrack
            }
        }

        return false;
    }

  public:
    bool graphColoring(vector<vector<int>>& adj, int m) {
        const int v = static_cast<int>(adj.size());

        // Self-loop guard
        for (int i = 0; i < v; ++i) {
            for (int neighbor : adj[i]) {
                if (neighbor == i) return false;
            }
        }

        if (m >= v) return true;
        if (m <= 0) return v == 0;
        if (m == 1) {
            for (int i = 0; i < v; ++i) {
                if (!adj[i].empty()) return false;
            }
            return true;
        }

        vector<int> order(v);
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) {
            return adj[a].size() > adj[b].size();
        });

        vector<int> color(v, 0);
        return backtrack(0, 0, v, m, order, adj, color);
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    private bool Backtrack(int idx, int maxColorUsed, int v, int m,
                           int[] order, List<List<int>> adj, int[] color) {
        if (idx == v) {
            return true;
        }

        int u = order[idx];
        int limit = Math.Min(m, maxColorUsed + 1);

        for (int c = 1; c <= limit; c++) {
            bool safe = true;
            foreach (int neighbor in adj[u]) {
                if (color[neighbor] == c) {
                    safe = false;
                    break;
                }
            }

            if (safe) {
                color[u] = c;
                if (Backtrack(idx + 1, Math.Max(maxColorUsed, c), v, m, order, adj, color)) {
                    return true;
                }
                color[u] = 0;
            }
        }

        return false;
    }

    public bool graphColoring(List<List<int>> adj, int m) {
        int v = adj.Count;

        for (int i = 0; i < v; i++) {
            foreach (int neighbor in adj[i]) {
                if (neighbor == i) return false;
            }
        }

        if (m >= v) return true;
        if (m <= 0) return v == 0;
        if (m == 1) {
            for (int i = 0; i < v; i++) {
                if (adj[i].Count > 0) return false;
            }
            return true;
        }

        int[] order = new int[v];
        for (int i = 0; i < v; i++) order[i] = i;
        Array.Sort(order, (a, b) => adj[b].Count.CompareTo(adj[a].Count));

        int[] color = new int[v];
        return Backtrack(0, 0, v, m, order, adj, color);
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @param {number} m
 * @returns {boolean}
 */
class Solution {
    graphColoring(adj, m) {
        const v = adj.length;

        // Self-loop guard
        for (let i = 0; i < v; i++) {
            const neighbors = adj[i];
            for (let j = 0; j < neighbors.length; j++) {
                if (neighbors[j] === i) {
                    return false;
                }
            }
        }

        if (m >= v) return true;
        if (m <= 0) return v === 0;
        if (m === 1) {
            for (let i = 0; i < v; i++) {
                if (adj[i].length > 0) return false;
            }
            return true;
        }

        // Order vertices by descending degree (fail-first)
        const order = Array.from({ length: v }, (_, i) => i);
        order.sort((a, b) => adj[b].length - adj[a].length);

        const color = new Int32Array(v);

        function backtrack(idx, maxColorUsed) {
            if (idx === v) {
                return true;
            }

            const u = order[idx];
            const neighbors = adj[u];
            const limit = Math.min(m, maxColorUsed + 1);

            for (let c = 1; c <= limit; c++) {
                let safe = true;
                for (let i = 0; i < neighbors.length; i++) {
                    if (color[neighbors[i]] === c) {
                        safe = false;
                        break;
                    }
                }

                if (safe) {
                    color[u] = c;
                    if (backtrack(idx + 1, c > maxColorUsed ? c : maxColorUsed)) {
                        return true;
                    }
                    color[u] = 0;
                }
            }

            return false;
        }

        return backtrack(0, 0);
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Preprocessing (`order` & Boundary Checks):** $\mathcal{O}(V \log V + E)$ to sort vertices by degree and scan for self-loops.
- **Backtracking Search:** Worst-case theoretical upper bound is $\mathcal{O}(m^V)$, reduced in practice by canonical symmetry breaking (`c <= maxColorUsed + 1`) to exploring only non-isomorphic partitions up to $m$ colors. For $V \le 20$, runs in $< 5\text{ ms}$.

### Space Complexity
- **`color` and `order` Arrays:** $\mathcal{O}(V)$.
- **Recursion Call Stack:** Maximum depth equals $V$ ($\le 20$) $\implies \mathcal{O}(V)$.
- **Total Auxiliary Space:** $\mathcal{O}(V)$, negligible memory footprint.

---

## 10. Edge Cases & Defensive Engineering

1. **$m \ge V$ (Sufficient Colors for Every Vertex):**
   - If no self-loops exist, each vertex can take a distinct color in $\{1, \dots, V\}$. Immediate $\mathcal{O}(1)$ `true` return!
2. **Self-Loop (`u` in `adj[u]`):**
   - A vertex adjacent to itself violates $c(u) \neq c(u)$ for every color $c$. Explicit upfront loop detects self-loops and returns `false` immediately.
3. **$m = 1$ with Edges Present:**
   - Only edgeless graphs (isolated vertices) are 1-colorable. Guarded upfront in $\mathcal{O}(V)$.
4. **Disconnected Components:**
   - Iterating sequentially over `order[0 .. V - 1]` visits and colors **every** vertex regardless of graph connectivity.
5. **Parallel / Duplicate Edges in `adj[u]`:**
   - Checking all entries in `adj[u]` ensures duplicate edges do not affect correctness.

---

## 11. Testing & Validation Matrix

| Test Case | Graph (`adj`) | $m$ | Expected | Key Verification Angle |
| :---: | :--- | :---: | :---: | :--- |
| **Ex 1** | `[[1,2,3],[0,2],[0,1,3],[0,2]]` | `3` | `true` | 4-vertex graph with triangle + external node |
| **Ex 2** | `[[1,2],[0,2],[0,1]]` | `2` | `false` | Complete graph $K_3$ requiring 3 colors |
| **Self-Loop** | `[[0]]` | `5` | `false` | Self-loop impossible regardless of $m$ |
| **Edgeless** | `[[], [], []]` | `1` | `true` | 3 isolated vertices need only 1 color |
| **$m \ge V$** | $K_5$ complete graph on 5 nodes | `5` | `true` | Fast-path return when $m \ge V$ |
| **Disconnected** | `[[1],[0],[3,4],[2,4],[2,3]]` | `2` | `false` | Bipartite component + $K_3$ component |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **NP-Complete $\implies$ Backtracking with Smart Pruning:** For $V \le 20$, backtracking is the intended paradigm, and sorting by **descending degree** enforces the fail-first principle.
- **Canonical Symmetry Breaking:** Never branch across unused symmetric colors at the root or intermediate levels—restrict candidate colors to `1 .. min(m, maxColorUsed + 1)` to eliminate up to $m!$ redundant isomorphic search trees!
- **Always Check Self-Loops & $m \ge V$ Upfront:** Defensive boundary checks handle trivial edge cases in $\mathcal{O}(V + E)$ before entering recursion.
