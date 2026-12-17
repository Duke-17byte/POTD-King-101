# GeeksforGeeks Problem of the Day: Graph is Tree or Not

- **Problem Link:** [GeeksforGeeks - Graph is Tree or Not](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph, Tree, Disjoint Set Union (DSU / Union-Find), Cycle Detection, Connected Components
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Google, Flipkart, Adobe)

---

## 1. Problem Statement

Given an undirected graph with $V$ vertices (numbered `0` to `V - 1`) and an edge list `edges[][]` where each entry `[u, v]` represents an undirected edge between vertex `u` and vertex `v`, determine whether the graph is a valid **tree**.

- Return `true` (`1`) if the graph forms a tree, otherwise return `false` (`0`).
- **Important Note:** The input edge list **may contain self-loops (`[u, u]`) and multiple/parallel edges (`[u, v]` appearing more than once)**.

---

## 2. Examples & Visual Explanations

### Example 1 (Contains Cycle & Too Many Edges $\implies$ `false`)
- **Input:** `V = 4`, `edges = [[0, 1], [0, 2], [1, 2], [2, 3]]`
- **Output:** `false`
- **Explanation:**
  ```text
      [0] ─── [1]
       |     /
       |   /        E = 4 != V - 1 (3)  AND  Cycle 0-1-2-0!
      [2] ─── [3]
  ```
  A tree on `4` vertices can have at most (and must have exactly) `3` edges. Here `E = 4 != 3`, and vertices `0-1-2-0` form a cycle $\implies$ **`false`**.

---

### Example 2 (Valid Connected Acyclic Tree $\implies$ `true`)
- **Input:** `V = 4`, `edges = [[0, 1], [1, 2], [2, 3]]`
- **Output:** `true`
- **Explanation:**
  ```text
      [0] ─── [1] ─── [2] ─── [3]
  ```
  `E = 3 == V - 1`, all `4` vertices belong to a single connected component, and there are zero cycles $\implies$ **`true`**.

---

### Example 3 (Parallel Edge Trap With `E == V - 1` $\implies$ `false`)
- **Input:** `V = 4`, `edges = [[0, 1], [0, 1], [2, 3]]`
- **Output:** `false`
- **Explanation:**
  ```text
      [0] ═══ [1]      [2] ─── [3]   (two edges between 0 & 1, vertex 2-3 isolated!)
  ```
  Even though `E = 3 == V - 1` passes the edge-count check, the second `[0, 1]` edge attempts to unite two vertices that are **already in the same component**, leaving `{0, 1}` disconnected from `{2, 3}` $\implies$ **`false`**.

---

### Example 4 (Single Vertex & Self-Loop Edge Cases)
- `V = 1, edges = []` $\implies$ **`true`** (1 node with 0 edges is a valid tree).
- `V = 1, edges = [[0, 0]]` $\implies$ **`false`** (`E = 1 != V - 1 = 0`, self-loop is a cycle).

---

## 3. Constraints

- $1 \le V \le 10^5$
- $0 \le \text{edges.size()} \le 10^5$
- $0 \le \text{edges}[i][j] < V$
- **Expected Time Complexity:** $\mathcal{O}(V + E)$
- **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 4. Visual Architecture & Graph-Theory Foundation

### The Golden 2-of-3 Equivalence for Trees

By fundamental graph theory, for any finite undirected graph $G$ with $V$ vertices and $E$ edges, **any two of the following three properties automatically guarantee the third**:

1. **$G$ has exact edge count $E = V - 1$.**
2. **$G$ is acyclic** (zero cycles, zero self-loops, zero parallel edges).
3. **$G$ is connected** ($1$ connected component).

Notice why checking **(1) + (2)** via **Disjoint Set Union (DSU)** is strictly cleaner and uses less memory than building an adjacency list:

```text
  Step 1: Edge-Count Filter (O(1))
     E != V - 1 ? ──► Immediately return false! (Catches forests with too few edges & dense cycles)

  Step 2: DSU Union-Find over V - 1 edges (Strictly O(V) Space — NO Adjacency List!)
     Initialize parent[0..V-1] = -1   (negative value = -componentSize at root)

     For each [u, v] in edges:
        ru = find(u), rv = find(v)
        If ru == rv:
           ──► Self-loop, parallel edge, OR cycle found! Return false immediately!
        Else:
           ──► Union smaller set under larger set (decreases component count by 1)

  Step 3: Mathematical Guarantee
     Started with V components. Performed (V - 1) distinct merges without any cycle.
     Remaining components = V - (V - 1) = 1.
     Connected + Acyclic + (V - 1) edges ──► Return true!
```

### Why Single-Array Negative-Size Encoding (`parent[i] = -1`)?

Instead of allocating two separate arrays (`parent[]` and `size[]`/`rank[]`), a **single `parent[V]` array** stores both roles cleanly:
- If `parent[i] < 0`: node `i` is the **root** of its component, and `-parent[i]` is the **size** of that component!
- If `parent[i] >= 0`: node `i` points toward its parent `parent[i]`.

And **iterative path halving** (`if (parent[parent[x]] >= 0) parent[x] = parent[parent[x]]`) flattens paths without any recursion stack!

---

## 5. Step-by-Step Simulation & Trace Table

### Trace A: Valid Tree (`V = 4`, `edges = [[0, 1], [1, 2], [2, 3]]`)

- Pre-check: `E = 3 == V - 1` (Pass).
- Initial `parent`: `[-1, -1, -1, -1]` (4 components of size 1).

| Step | Edge `[u, v]` | `ru = find(u)` | `rv = find(v)` | `ru == rv`? | Action | `parent` After Merge |
| :-: | :-: | :-: | :-: | :-: | :--- | :--- |
| **`1`** | `[0, 1]` | `0` | `1` | No | Merge `1` into `0` | `[-2, 0, -1, -1]` |
| **`2`** | `[1, 2]` | `0` | `2` | No | Merge `2` (`sz 1`) into `0` (`sz 2`) | `[-3, 0, 0, -1]` |
| **`3`** | `[2, 3]` | `0` | `3` | No | Merge `3` (`sz 1`) into `0` (`sz 3`) | `[-4, 0, 0, 0]` |
| **End** | — | — | — | — | All `3` edges merged distinctly | **Return `true`** |

### Trace B: Parallel Edge (`V = 4`, `edges = [[0, 1], [0, 1], [2, 3]]`)

| Step | Edge `[u, v]` | `ru = find(u)` | `rv = find(v)` | `ru == rv`? | Action |
| :-: | :-: | :-: | :-: | :-: | :--- |
| **`1`** | `[0, 1]` | `0` | `1` | No | Merge `1` into `0`: `[-2, 0, -1, -1]` |
| **`2`** | `[0, 1]` | `0` | `0` | **Yes!** | Redundant parallel edge detected $\implies$ **Return `false`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: isTree(V, edges)"]) --> EdgeChk{"edges.length == V - 1 ?"}
    EdgeChk -- "No" --> RetFalse(["Return false"])
    EdgeChk -- "Yes" --> Init["Init parent[0..V-1] = -1"]
    Init --> Loop{"More edges [u, v]?"}
    Loop -- "No" --> RetTrue(["Return true"])
    Loop -- "Yes" --> Find["ru = find(u), rv = find(v)<br/>(with iterative path halving)"]
    Find --> CycleChk{"ru == rv ?<br/>(cycle / self-loop / multi-edge)"}
    CycleChk -- "Yes" --> RetFalse
    CycleChk -- "No" --> Union["Union by size:<br/>attach smaller tree under larger root"]
    Union --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetTrue fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetFalse fill:#D32F2F,stroke:#B71C1C,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Edge-Removal Reachability / Brute Force Cycle Scan ($\mathcal{O}(V \cdot E)$ Time, $\mathcal{O}(V + E)$ Space)
- **Concept:** Check connectivity with a BFS/DFS, then test every edge or vertex iteratively to ensure no alternative paths exist between endpoints.
- **Why it is slow:** Checking cycles/bridges per edge takes $\mathcal{O}(V \cdot E)$ time ($\approx 10^{10}$ ops for $V, E = 10^5$), causing **TLE**.
- **Pseudocode:**
```text
function isTree_Naive(V, edges):
    if len(edges) != V - 1: return false
    build adj[0..V-1]
    for each edge (u, v) in edges:
        if u == v: return false
        temporarily remove (u, v)
        if isReachable(u, v, adj): return false   // another path exists -> cycle!
        restore (u, v)
    return countVisitedFrom(0, adj) == V
```

---

### Method 2: Better — Adjacency List + Single Iterative BFS/DFS ($\mathcal{O}(V + E)$ Time, $\mathcal{O}(V + E)$ Space)
- **Concept:** Verify `E == V - 1`, reject self-loops (`u == v`), build an adjacency list `adj`, and run **one** iterative BFS from `0` tracking `parent[]`. Check that no cycle is seen and `visitedCount == V`.
- **Why we can optimize further:** Building `adj` allocates $V$ dynamic lists and $2E$ edge entries ($\mathcal{O}(V + E)$ memory), whereas GFG expects **$\mathcal{O}(V)$ Auxiliary Space**.
- **Pseudocode:**
```text
function isTree_BFS(V, edges):
    if len(edges) != V - 1: return false
    build adj[0..V-1] (if any u == v, return false)
    vis = [false] * V
    parent = [-1] * V
    queue = [0], vis[0] = true, count = 0
    while queue not empty:
        u = queue.popFront()
        count += 1
        for nei in adj[u]:
            if not vis[nei]:
                vis[nei] = true
                parent[nei] = u
                queue.pushBack(nei)
            else if nei != parent[u]:
                return false
    return count == V
```

---

### Method 3: Gold-Standard Pro — Edge-Count Gate + Single-Array Iterative DSU ($\mathcal{O}(V + E \cdot \alpha(V))$ Time, Strictly $\mathcal{O}(V)$ Space)
- **The Core Strategy:**
  1. Check `len(edges) == V - 1`. If false, return `false` immediately in $\mathcal{O}(1)$!
  2. Allocate **one** array `parent[V]` filled with `-1`.
  3. Process each edge `[u, v]` directly from `edges` without building any graph/adjacency list:
     - `ru = find(u)`, `rv = find(v)` via iterative path halving.
     - If `ru == rv`: return `false` (catches self-loops, parallel edges, and cycles uniformly).
     - Merge smaller root into larger root.
  4. Return `true`.
- **Why it is the Gold Standard:** Strictly $\mathcal{O}(V)$ auxiliary space, $\approx \mathcal{O}(V)$ linear runtime, zero recursion, and zero adjacency-list allocation!

- **Pseudocode:**
```text
function isTree_Pro(V, edges):
    if len(edges) != V - 1:
        return false

    parent = array of size V initialized to -1

    function find(x):
        while parent[x] >= 0:
            if parent[parent[x]] >= 0:
                parent[x] = parent[parent[x]]   // iterative path halving
            x = parent[x]
        return x

    for [u, v] in edges:
        ru = find(u)
        rv = find(v)
        if ru == rv:
            return false   // cycle, self-loop, or multiple edge
        if parent[ru] > parent[rv]:
            swap(ru, rv)   // ensure ru is the larger component (more negative)
        parent[ru] += parent[rv]
        parent[rv] = ru

    return true
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    // Iterative find with path halving (zero recursion, single-array DSU)
    private int find(int[] parent, int x) {
        while (parent[x] >= 0) {
            if (parent[parent[x]] >= 0) {
                parent[x] = parent[parent[x]];
            }
            x = parent[x];
        }
        return x;
    }

    public boolean isTree(int V, int[][] edges) {
        // Necessary condition: a tree on V vertices has exactly V - 1 edges
        if (edges.length != V - 1) {
            return false;
        }

        // Negative values store -size at roots; non-negative values store parent index
        int[] parent = new int[V];
        Arrays.fill(parent, -1);

        for (int[] e : edges) {
            int ru = find(parent, e[0]);
            int rv = find(parent, e[1]);

            // Self-loop, parallel edge, or cycle detected
            if (ru == rv) {
                return false;
            }

            // Union by size (more negative value means larger component)
            if (parent[ru] > parent[rv]) {
                int tmp = ru;
                ru = rv;
                rv = tmp;
            }
            parent[ru] += parent[rv];
            parent[rv] = ru;
        }

        return true;
    }
}
```

---

### Python 3

```python
class Solution:
    def isTree(self, V: int, edges: list[list[int]]) -> bool:
        # Necessary condition: a tree on V vertices must have exactly V - 1 edges
        if len(edges) != V - 1:
            return False

        # Negative entry at a root encodes -size; non-negative stores parent index
        parent = [-1] * V

        for u, v in edges:
            # Iterative find with path halving for u
            while parent[u] >= 0:
                if parent[parent[u]] >= 0:
                    parent[u] = parent[parent[u]]
                u = parent[u]

            # Iterative find with path halving for v
            while parent[v] >= 0:
                if parent[parent[v]] >= 0:
                    parent[v] = parent[parent[v]]
                v = parent[v]

            # Same root implies a self-loop, multiple edge, or cycle
            if u == v:
                return False

            # Union by size (smaller negative value = larger component)
            if parent[u] > parent[v]:
                u, v = v, u
            parent[u] += parent[v]
            parent[v] = u

        return True
```

---

### C++ (17)

```cpp
#include <utility>
#include <vector>

using namespace std;

class Solution {
  private:
    // Iterative find with path halving to avoid recursion overhead
    int findRoot(vector<int>& parent, int x) {
        while (parent[x] >= 0) {
            if (parent[parent[x]] >= 0) {
                parent[x] = parent[parent[x]];
            }
            x = parent[x];
        }
        return x;
    }

  public:
    bool isTree(int V, vector<vector<int>>& edges) {
        // Necessary condition: a tree on V vertices has exactly V - 1 edges
        if (static_cast<int>(edges.size()) != V - 1) {
            return false;
        }

        // Negative values store -size at roots; >= 0 stores parent index
        vector<int> parent(V, -1);

        for (const auto& e : edges) {
            int ru = findRoot(parent, e[0]);
            int rv = findRoot(parent, e[1]);

            // Cycle, self-loop, or parallel edge detected
            if (ru == rv) {
                return false;
            }

            // Union by size (more negative value indicates larger component)
            if (parent[ru] > parent[rv]) {
                swap(ru, rv);
            }
            parent[ru] += parent[rv];
            parent[rv] = ru;
        }

        return true;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    // Iterative find with path halving (zero recursion stack usage)
    private int Find(int[] parent, int x) {
        while (parent[x] >= 0) {
            if (parent[parent[x]] >= 0) {
                parent[x] = parent[parent[x]];
            }
            x = parent[x];
        }
        return x;
    }

    public bool isTree(int V, int[][] edges) {
        // Necessary condition: a tree with V vertices must have exactly V - 1 edges
        if (edges.Length != V - 1) {
            return false;
        }

        // Negative values store -size at roots; non-negative stores parent index
        int[] parent = new int[V];
        for (int i = 0; i < V; i++) {
            parent[i] = -1;
        }

        for (int i = 0; i < edges.Length; i++) {
            int ru = Find(parent, edges[i][0]);
            int rv = Find(parent, edges[i][1]);

            // Cycle, self-loop, or multiple edge detected
            if (ru == rv) {
                return false;
            }

            // Union by size (more negative value = larger set)
            if (parent[ru] > parent[rv]) {
                int tmp = ru;
                ru = rv;
                rv = tmp;
            }
            parent[ru] += parent[rv];
            parent[rv] = ru;
        }

        return true;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number} V
 * @param {number[][]} edges
 * @returns {boolean}
 */

class Solution {
    isTree(V, edges) {
        // Necessary condition: a tree on V vertices has exactly V - 1 edges
        if (edges.length !== V - 1) {
            return false;
        }

        // Negative entries store -size at roots; non-negative store parent index
        const parent = new Int32Array(V).fill(-1);

        const find = (x) => {
            while (parent[x] >= 0) {
                if (parent[parent[x]] >= 0) {
                    parent[x] = parent[parent[x]];
                }
                x = parent[x];
            }
            return x;
        };

        for (let i = 0; i < edges.length; i++) {
            let ru = find(edges[i][0]);
            let rv = find(edges[i][1]);

            // Self-loop, multiple edge, or cycle detected
            if (ru === rv) {
                return false;
            }

            // Union by size (more negative value represents larger component)
            if (parent[ru] > parent[rv]) {
                const tmp = ru;
                ru = rv;
                rv = tmp;
            }
            parent[ru] += parent[rv];
            parent[rv] = ru;
        }

        return true;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Auxiliary Space | Handles Self-Loops & Multi-Edges? |
| :--- | :--- | :--- | :---: |
| **Naive Edge-Removal Check** | $\mathcal{O}(V \cdot E)$ | $\mathcal{O}(V + E)$ | Yes *(if guarded)* |
| **Adjacency List + Iterative BFS** | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E)$ | Yes |
| **DSU + Edge-Count Gate (Pro)** | **$\mathcal{O}(V + E \cdot \alpha(V))$** *(effectively $\mathcal{O}(V)$)* | **$\mathcal{O}(V)$** *(single `int[V]` array)* | **Yes (naturally)** |

- Notice that because the algorithm immediately exits if $E \ne V - 1$, the DSU loop processes **at most $V - 1$ edges** — so runtime is bounded by $\mathcal{O}(V \cdot \alpha(V)) \approx \mathcal{O}(V)$ regardless of how huge `edges` is!

---

## 10. Edge Cases & Interview Pitfalls

| Edge Case | Example | Expected | Why Pitfalls Happen Here |
| :--- | :--- | :---: | :--- |
| **Single isolated vertex** | `V = 1, edges = []` | `true` | `edges.length == 0 == V - 1`; loop doesn't run, returns `true`. |
| **Self-loop** | `V = 2, edges = [[0, 0]]` | `false` | BFS ignoring `u == v` or forgetting self-loops fails; DSU catches `find(0) == find(0)` automatically. |
| **Parallel / duplicate edges** | `V = 3, edges = [[0, 1], [0, 1]]` | `false` | Counting distinct edges or skipping duplicate checks can fail; DSU returns `false` on the second `[0, 1]`. |
| **Disconnected forest with cycle** | `V = 4, edges = [[0, 1], [1, 2], [0, 2]]` | `false` | Has `E = V - 1` edges, so checking ONLY edge count isn't enough! DSU detects cycle `0-1-2`. |
| **Disconnected forest without cycle** | `V = 4, edges = [[0, 1], [2, 3]]` | `false` | `E = 2 != 3` catches it in $\mathcal{O}(1)$ before allocating `parent[]`. |
| **Deep recursion line graph** | $V = 10^5$ chain | `true` | Recursive DFS (`depth = 10^5`) can crash with `StackOverflowError`; iterative path halving uses $\mathcal{O}(1)$ call stack. |

---

## 11. Key Takeaways

1. **A graph is a tree $\iff$ $E = V - 1$ and it has no cycles** (or equivalently, $E = V - 1$ and it is connected).
2. **DSU shines when input is an edge list `edges[][]`:** Unlike BFS/DFS, Union-Find requires **no adjacency list**, cutting extra memory from $\mathcal{O}(V + E)$ strictly down to **$\mathcal{O}(V)$**.
3. **Always guard $E \ne V - 1$ first:** It rejects dense graphs in $\mathcal{O}(1)$ and guarantees that any cycle-free run of $V - 1$ merges leaves **exactly $1$ connected component**.
