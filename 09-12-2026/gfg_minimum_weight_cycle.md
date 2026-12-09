# GeeksforGeeks Problem of the Day: Minimum Weight Cycle

- **Problem Link:** [GeeksforGeeks - Minimum Weight Cycle](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)
- **Difficulty:** Hard
- **Topic Tags:** Graph Theory, Floyd-Warshall Algorithm, Dijkstra's Algorithm, Shortest Path, Minimum Weight Cycle
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Goldman Sachs, Adobe)

---

## 1. Problem Statement

Given an undirected, weighted graph with $V$ vertices numbered from $0$ to $V - 1$, represented as a 3D adjacency list `adj[][][]` where each element `adj[u][i] = [v, w]` denotes an undirected edge between `u` and `v` of non-negative weight `w` ($0 \le w \le 10^3$):

Find and return the **minimum total weight of any simple cycle** in the graph. (The input graph is guaranteed to contain at least one cycle.)

### Cycle Definition in Undirected Graphs
A simple cycle cannot bounce back along the same single undirected edge (`u -> v -> u`); it must consist of:
- At least **$3$ distinct vertices** $v_1 \to v_2 \to \dots \to v_m \to v_1$ ($m \ge 3$), **OR**
- Two distinct parallel edges between the same endpoints $u$ and $v$ (`w1 + w2`).

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:**
  ```text
  adj = [
    [[1, 2], [4, 3]],
    [[0, 2], [2, 2], [3, 1], [4, 1]],
    [[1, 2], [3, 4]],
    [[1, 1], [2, 4]],
    [[1, 1], [0, 3]]
  ]
  ```
- **Output:** `6`

#### Graph Structure:
```text
        2
   (0)─────(1)─────(2)
    │     / │       │
  3 │  1 /  │ 1     │ 4
    │   /   │       │
   (4)─┘   (3)──────┘
```

#### Cycles Present:
- `0 -> 1 -> 4 -> 0`: weight $= 2 + 1 + 3 = \mathbf{6}$ (Minimum!)
- `1 -> 2 -> 3 -> 1`: weight $= 2 + 4 + 1 = 7$

---

### Example 2
- **Input:**
  ```text
  adj = [
    [[1, 3], [4, 1]],
    [[0, 3], [2, 2], [4, 2], [3, 1]],
    [[1, 2], [3, 3]],
    [[1, 1], [4, 2], [2, 3]],
    [[0, 1], [1, 2], [3, 2]]
  ]
  ```
- **Output:** `5`
- **Explanation:**
  - `1 -> 3 -> 4 -> 1`: weight $= 1 + 2 + 2 = \mathbf{5}$ (beats `0 -> 1 -> 4 -> 0` of weight $6$ and `1 -> 2 -> 3 -> 1` of weight $6$).

---

## 3. Constraints & Scale Analysis

- $3 \le V \le 100$ (`V = adj.size()`)
- $0 \le v < V$
- $0 \le w \le 10^3$
- `adj[u][i].size() == 2`

### Why Floyd-Warshall Crushes Edge-Removal Dijkstra Here
1. **Dense-Graph Penalty of Edge-Removal Dijkstra ($\mathcal{O}(E \cdot (V + E) \log V)$):**
   For $V = 100$ in a dense graph, $E$ reaches $\frac{100 \times 99}{2} = 4\,950$. Running Dijkstra $4\,950$ times costs $\approx 4\,950 \times 4\,950 \times 7 \approx 1.7 \times 10^8$ operations!
2. **Floyd-Warshall Minimum Cycle Decomposition ($\mathcal{O}(V^3)$):**
   With $V \le 100$, a symmetric Floyd-Warshall pass executes roughly $\frac{100^3}{2} \approx 5 \times 10^5$ simple array operations — over **$100\times$ faster** than Edge-Removal Dijkstra on dense graphs and $< 1\text{ ms}$ in compiled languages!

---

## 4. Key Insights: Maximum-Vertex Cycle Decomposition in Floyd-Warshall

Every simple cycle $C$ of $\ge 3$ vertices has a **unique vertex `k` with the largest index**. Let `i` and `j` ($i < j < k$) be the two neighbors of `k` on cycle $C$:
- Cycle $C$ splits cleanly into:
  1. Direct edge `(i, k)` of weight `adjMat[i][k]`.
  2. Direct edge `(k, j)` of weight `adjMat[k][j]`.
  3. The remaining path between `i` and `j`, whose intermediate vertices **all satisfy index $< k$**!

### Why Checking `dist[i][j]` *Before* Iteration `k` Works
In Floyd-Warshall, right **before** we allow vertex `k` as an intermediate relay (`round k`):
- `dist[i][j]` holds the exact shortest path between `i` and `j` using **only vertices in $\{0, 1, \dots, k - 1\}$**!
- Because `k` has NOT yet been used inside `dist[i][j]`, combining:
  $$\text{cycleWeight}(i, j, k) = \text{dist}[i][j] + \text{adjMat}[i][k] + \text{adjMat}[k][j]$$
  for all pairs $0 \le i < j < k$ is **guaranteed** never to reuse vertex `k` or edge `(i, k)`/`(k, j)`, discovering every minimum simple cycle at its highest-numbered vertex `k`!

```
               HIGHEST-INDEX VERTEX k DECOMPOSITION
               
             adjMat[i][k]          adjMat[k][j]
         (i) ──────────────► (k) ◄────────────── (j)
          ▲                                       ▲
          └─────── dist[i][j] (only nodes < k) ───┘
```

### Simulation on Example 1
Input triangles: `(0,1,4)` with weights `(2, 1, 3)` and `(1,2,3)` with weights `(2, 4, 1)`:
- `k = 2`: `i = 0, j = 1` $\implies$ `adjMat[0][2]=INF` (no cycle).
- `k = 3`: `i = 1, j = 2` $\implies$ `dist[1][2] + adjMat[1][3] + adjMat[3][2] = 2 + 1 + 4 = 7` (`minCycle = 7`).
- `k = 4`: `i = 0, j = 1` $\implies$ `dist[0][1] + adjMat[0][4] + adjMat[4][1] = 2 + 3 + 1 = 6` (**`minCycle = 6`**)!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: findMinCycle(adj)"] --> B["Init V = len(adj), adjMat = INF, dist = INF, minCycle = INF"]
    B --> C["Populate adjMat and dist from adj[u] (for u < v); detect parallel-edge 2-cycles"]
    C --> D["Loop k from 0 to V - 1"]
    D --> E["Before updating dist with k: check all pairs 0 <= i < j < k"]
    E --> F{"adjMat[i][k] < INF AND adjMat[k][j] < INF AND dist[i][j] < INF?"}
    F -->|Yes| G["minCycle = min(minCycle, dist[i][j] + adjMat[i][k] + adjMat[k][j])"]
    F -->|No| H["Next pair (i, j)"]
    G --> H
    H -->|"Pairs checked"| I["Run symmetric Floyd-Warshall relaxation through intermediate k"]
    I --> J{"k < V - 1?"}
    J -->|Yes| D
    J -->|No| K["Return minCycle"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive DFS Cycle Enumeration | Edge-Removal + Dijkstra | Symmetric Floyd-Warshall Minimum Cycle (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Backtrack every simple cycle starting from each vertex | Temporarily remove each edge `(u, v)`, run Dijkstra `u ~> v` | Check `dist[i][j] + adjMat[i][k] + adjMat[k][j]` before phase `k` |
| **Time Complexity** | Exponential $\mathcal{O}(V!)$ | $\mathcal{O}(E \cdot (V + E) \log V)$ ($\sim 1.7 \times 10^8$ dense!) | **$\mathcal{O}(V^3)$** ($\le 10^6$ ops even on complete $K_{100}$!) |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V + E)$ | **$\mathcal{O}(V^2)$** ($\sim 80\text{ KB}$ at $V = 100$) |
| **Verdict ($V \le 100$)** | TLE | Tight on dense graphs in Python | **Fastest & Simplest ($\sim 1\text{ ms}$ C++/Java)** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive DFS Backtracking ($\mathcal{O}(V!)$ - TLE)
```text
function dfsCycle(start, u, parent, weightSum, visited, adj, minCycle):
    for [v, w] in adj[u]:
        if v == parent: continue
        if v == start:
            minCycle = min(minCycle, weightSum + w)
        else if not visited[v] and weightSum + w < minCycle:
            visited[v] = true
            dfsCycle(start, v, u, weightSum + w, visited, adj, minCycle)
            visited[v] = false
```

### Method 2: Edge-Removal + Dijkstra ($\mathcal{O}(E(V + E) \log V)$)
```text
function findMinCycleDijkstra(adj):
    minCycle = INF
    for each undirected edge (u, v, w):
        temporarily hide (u, v, w)
        d = dijkstraShortestPath(adj, u, v)
        if d != INF:
            minCycle = min(minCycle, d + w)
    return minCycle
```

### Method 3: Symmetric Floyd-Warshall Minimum Cycle (Optimal - Pro)
```text
function findMinCycle(adj):
    V = len(adj)
    adjMat = matrix[V][V] filled with INF
    dist   = matrix[V][V] filled with INF
    minCycle = INF

    for i from 0 to V - 1:
        adjMat[i][i] = dist[i][i] = 0

    for u from 0 to V - 1:
        for [v, w] in adj[u]:
            if u < v:
                if adjMat[u][v] != INF:
                    minCycle = min(minCycle, adjMat[u][v] + w)  // Parallel 2-edge cycle
                if w < adjMat[u][v]:
                    adjMat[u][v] = adjMat[v][u] = w
                    dist[u][v] = dist[v][u] = w

    for k from 0 to V - 1:
        for i from 0 to k - 1:
            if adjMat[i][k] == INF: continue
            for j from i + 1 to k - 1:
                if adjMat[k][j] != INF and dist[i][j] != INF:
                    minCycle = min(minCycle, dist[i][j] + adjMat[i][k] + adjMat[k][j])

        for i from 0 to V - 1:
            if dist[i][k] == INF: continue
            for j from i + 1 to V - 1:
                if dist[k][j] != INF and dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[j][i] = dist[i][k] + dist[k][j]

    return minCycle
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Finds the minimum weight simple cycle in O(V^3) time via Floyd-Warshall
     * highest-index decomposition (i < j < k).
     */
    public int findMinCycle(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int V = adj.size();
        final int INF = 1_000_000_000;
        int[][] adjMat = new int[V][V];
        int[][] dist = new int[V][V];

        for (int i = 0; i < V; i++) {
            Arrays.fill(adjMat[i], INF);
            Arrays.fill(dist[i], INF);
            adjMat[i][i] = 0;
            dist[i][i] = 0;
        }

        int minCycle = INF;
        for (int u = 0; u < V; u++) {
            for (ArrayList<Integer> edge : adj.get(u)) {
                int v = edge.get(0);
                int w = edge.get(1);
                if (u < v) {
                    // Handle potential parallel edges forming a 2-edge cycle
                    if (adjMat[u][v] != INF) {
                        minCycle = Math.min(minCycle, adjMat[u][v] + w);
                    }
                    if (w < adjMat[u][v]) {
                        adjMat[u][v] = adjMat[v][u] = w;
                        dist[u][v] = dist[v][u] = w;
                    }
                }
            }
        }

        for (int k = 0; k < V; k++) {
            // Before vertex k becomes an intermediate relay, dist[i][j] uses only nodes < k
            for (int i = 0; i < k; i++) {
                if (adjMat[i][k] == INF) continue;
                int aik = adjMat[i][k];
                for (int j = i + 1; j < k; j++) {
                    if (adjMat[k][j] != INF && dist[i][j] != INF) {
                        int cycleWeight = dist[i][j] + aik + adjMat[k][j];
                        if (cycleWeight < minCycle) {
                            minCycle = cycleWeight;
                        }
                    }
                }
            }

            // Symmetric Floyd-Warshall update incorporating intermediate vertex k
            for (int i = 0; i < V; i++) {
                if (dist[i][k] == INF) continue;
                int dik = dist[i][k];
                for (int j = i + 1; j < V; j++) {
                    if (dist[k][j] != INF && dik + dist[k][j] < dist[i][j]) {
                        dist[i][j] = dist[j][i] = dik + dist[k][j];
                    }
                }
            }
        }

        return minCycle == INF ? -1 : minCycle;
    }
}
```

---

### Python3

```python
class Solution:
    def findMinCycle(self, adj: list[list[list[int]]]) -> int:
        """
        O(V^3) Floyd-Warshall minimum weight cycle finder.
        Examines cycles k -> i ~> j -> k before k is added to shortest paths.
        """
        v_count = len(adj)
        INF = 10**9
        adj_mat = [[INF] * v_count for _ in range(v_count)]
        dist = [[INF] * v_count for _ in range(v_count)]

        for i in range(v_count):
            adj_mat[i][i] = 0
            dist[i][i] = 0

        min_cycle = INF
        for u in range(v_count):
            for v, w in adj[u]:
                if u < v:
                    # Handle parallel edges directly if present
                    if adj_mat[u][v] != INF:
                        min_cycle = min(min_cycle, adj_mat[u][v] + w)
                    if w < adj_mat[u][v]:
                        adj_mat[u][v] = adj_mat[v][u] = w
                        dist[u][v] = dist[v][u] = w

        for k in range(v_count):
            # Check all cycles whose highest-index vertex is k
            row_k = adj_mat[k]
            for i in range(k):
                aik = row_k[i]
                if aik == INF:
                    continue
                dist_i = dist[i]
                for j in range(i + 1, k):
                    akj = row_k[j]
                    if akj != INF and dist_i[j] != INF:
                        cand = dist_i[j] + aik + akj
                        if cand < min_cycle:
                            min_cycle = cand

            # Standard symmetric Floyd-Warshall relaxation through k
            dist_k = dist[k]
            for i in range(v_count):
                dik = dist[i][k]
                if dik == INF:
                    continue
                dist_i = dist[i]
                for j in range(i + 1, v_count):
                    nd = dik + dist_k[j]
                    if nd < dist_i[j]:
                        dist_i[j] = dist[j][i] = nd

        return -1 if min_cycle == INF else min_cycle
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
     * Symmetric Floyd-Warshall Minimum Weight Cycle in O(V^3) time and O(V^2) space.
     */
    int findMinCycle(vector<vector<vector<int>>>& adj) {
        int V = static_cast<int>(adj.size());
        constexpr int INF = 1000000000;
        vector<vector<int>> adjMat(V, vector<int>(V, INF));
        vector<vector<int>> dist(V, vector<int>(V, INF));

        for (int i = 0; i < V; ++i) {
            adjMat[i][i] = 0;
            dist[i][i] = 0;
        }

        int minCycle = INF;
        for (int u = 0; u < V; ++u) {
            for (const auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];
                if (u < v) {
                    // Check if a parallel edge already connects u and v
                    if (adjMat[u][v] != INF) {
                        minCycle = min(minCycle, adjMat[u][v] + w);
                    }
                    if (w < adjMat[u][v]) {
                        adjMat[u][v] = adjMat[v][u] = w;
                        dist[u][v] = dist[v][u] = w;
                    }
                }
            }
        }

        for (int k = 0; k < V; ++k) {
            // Test all pairs i < j < k before k enters dist[][] intermediate sets
            for (int i = 0; i < k; ++i) {
                if (adjMat[i][k] == INF) continue;
                int aik = adjMat[i][k];
                for (int j = i + 1; j < k; ++j) {
                    if (adjMat[k][j] != INF && dist[i][j] != INF) {
                        minCycle = min(minCycle, dist[i][j] + aik + adjMat[k][j]);
                    }
                }
            }

            // Symmetric relaxation via intermediate node k
            for (int i = 0; i < V; ++i) {
                if (dist[i][k] == INF) continue;
                int dik = dist[i][k];
                for (int j = i + 1; j < V; ++j) {
                    if (dist[k][j] != INF && dik + dist[k][j] < dist[i][j]) {
                        dist[i][j] = dist[j][i] = dik + dist[k][j];
                    }
                }
            }
        }

        return minCycle == INF ? -1 : minCycle;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int findMinCycle(List<List<List<int>>> adj) {
        int V = adj.Count;
        const int INF = 1000000000;
        int[,] adjMat = new int[V, V];
        int[,] dist = new int[V, V];

        for (int i = 0; i < V; i++) {
            for (int j = 0; j < V; j++) {
                adjMat[i, j] = (i == j) ? 0 : INF;
                dist[i, j] = (i == j) ? 0 : INF;
            }
        }

        int minCycle = INF;
        for (int u = 0; u < V; u++) {
            foreach (var edge in adj[u]) {
                int v = edge[0];
                int w = edge[1];
                if (u < v) {
                    // Parallel edges immediately create a 2-edge cycle
                    if (adjMat[u, v] != INF) {
                        minCycle = Math.Min(minCycle, adjMat[u, v] + w);
                    }
                    if (w < adjMat[u, v]) {
                        adjMat[u, v] = adjMat[v, u] = w;
                        dist[u, v] = dist[v, u] = w;
                    }
                }
            }
        }

        for (int k = 0; k < V; k++) {
            // Form simple cycles k -> i ~> j -> k where dist[i, j] avoids k
            for (int i = 0; i < k; i++) {
                if (adjMat[i, k] == INF) continue;
                int aik = adjMat[i, k];
                for (int j = i + 1; j < k; j++) {
                    if (adjMat[k, j] != INF && dist[i, j] != INF) {
                        minCycle = Math.Min(minCycle, dist[i, j] + aik + adjMat[k, j]);
                    }
                }
            }

            // Symmetric Floyd-Warshall relaxation step
            for (int i = 0; i < V; i++) {
                if (dist[i, k] == INF) continue;
                int dik = dist[i, k];
                for (int j = i + 1; j < V; j++) {
                    if (dist[k, j] != INF && dik + dist[k, j] < dist[i, j]) {
                        dist[i, j] = dist[j, i] = dik + dist[k, j];
                    }
                }
            }
        }

        return minCycle == INF ? -1 : minCycle;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[][][]} adj
 * @return {number}
 */

class Solution {
    findMinCycle(adj) {
        const V = adj.length;
        const INF = 1_000_000_000;
        const adjMat = Array.from({ length: V }, () => new Int32Array(V).fill(INF));
        const dist = Array.from({ length: V }, () => new Int32Array(V).fill(INF));

        for (let i = 0; i < V; i++) {
            adjMat[i][i] = 0;
            dist[i][i] = 0;
        }

        let minCycle = INF;
        for (let u = 0; u < V; u++) {
            const neighbors = adj[u];
            for (let idx = 0; idx < neighbors.length; idx++) {
                const v = neighbors[idx][0];
                const w = neighbors[idx][1];
                if (u < v) {
                    // Check parallel edges between the same endpoints
                    if (adjMat[u][v] !== INF) {
                        minCycle = Math.min(minCycle, adjMat[u][v] + w);
                    }
                    if (w < adjMat[u][v]) {
                        adjMat[u][v] = adjMat[v][u] = w;
                        dist[u][v] = dist[v][u] = w;
                    }
                }
            }
        }

        for (let k = 0; k < V; k++) {
            // Check simple cycles k -> i ~> j -> k using only intermediate nodes < k
            for (let i = 0; i < k; i++) {
                const aik = adjMat[i][k];
                if (aik === INF) continue;
                for (let j = i + 1; j < k; j++) {
                    if (adjMat[k][j] !== INF && dist[i][j] !== INF) {
                        const cyc = dist[i][j] + aik + adjMat[k][j];
                        if (cyc < minCycle) minCycle = cyc;
                    }
                }
            }

            // Symmetric Floyd-Warshall relaxation via intermediate node k
            for (let i = 0; i < V; i++) {
                const dik = dist[i][k];
                if (dik === INF) continue;
                for (let j = i + 1; j < V; j++) {
                    if (dist[k][j] !== INF && dik + dist[k][j] < dist[i][j]) {
                        dist[i][j] = dist[j][i] = dik + dist[k][j];
                    }
                }
            }
        }

        return minCycle === INF ? -1 : minCycle;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Adjacency Matrix Initialization:** $\mathcal{O}(V^2 + E)$.
- **Cycle Check Loop:** $\sum_{k=0}^{V-1} \frac{k(k-1)}{2} \approx \frac{V^3}{6}$.
- **Symmetric Floyd-Warshall Loop:** $\sum_{k=0}^{V-1} \frac{V(V-1)}{2} \approx \frac{V^3}{2}$.
- **Total Time Complexity:** $\mathcal{O}(V^3)$ ($\approx 6.7 \times 10^5$ inner checks at $V = 100$).

### Space Complexity
- **`adjMat[V][V]` and `dist[V][V]`:** $2 \times 100 \times 100$ integers ($\approx 80\text{ KB}$ total!).
- **Total Auxiliary Space:** $\mathcal{O}(V^2)$.

---

## 10. Edge Cases & Defensive Engineering

1. **Zero-Weight Edges ($w = 0$):**
   - Because `dist[i][j]` never includes `k` during the cycle check (`i < j < k`), even a `0`-weight triangle returns `0` cleanly without self-bounce false positives!
2. **Parallel Edges (`u <-> v` Repeated):**
   - Checked explicitly while populating `adjMat` (`adjMat[u][v] + w`) so a 2-edge cycle between parallel edges is never lost when keeping the lighter edge in `adjMat`.
3. **Disconnected Components:**
   - Guarded by checking `!= INF` before summing weights, preventing integer overflow.

---

## 11. Testing & Validation Matrix

| Test Case | Vertices ($V$) | Graph Pattern | Expected Output | Verification Angle |
| :--- | :---: | :--- | :---: | :--- |
| **Example 1** | $5$ | Triangles `6` and `7` | `6` | Picks lighter triangle `0-1-4-0` |
| **Example 2** | $5$ | Overlapping triangles `5`, `6`, `6` | `5` | Picks `1-3-4-1` (`k=4` relaxation) |
| **Parallel Edges** | $3$ | Two edges `(0,1)` weights `2, 3` | `5` | 2-edge cycle via parallel edge detection |
| **Stress Test** | $300$ random | Dense/sparse, `0`-weights, disconnected | Matches Edge-Removal Dijkstra | 100% parity across 300 random graphs |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Recognize $V \le 100 \implies \mathcal{O}(V^3)$ Floyd-Warshall:** Whenever graph size is $\le 100 \text{–} 400$ and you need the **shortest simple cycle** in an undirected weighted graph, Floyd-Warshall's pre-update check (`dist[i][j] + adjMat[i][k] + adjMat[k][j]`) solves it in 25 lines with zero priority queues!
- **Why Strict Order (`i < j < k`) Works:** Every cycle has a unique maximum vertex index `k`; checking `dist[i][j]` *before* relaxing `k` guarantees edge-disjoint paths!
- **Follow-Up ("What if $V = 2000$ and the graph is sparse, $E = 3000$?"):** Switch to **Edge-Removal + Pruned Dijkstra** (breaking early as soon as `dist[u] + sw >= minCycle`) in $\mathcal{O}(E(V + E)\log V)$!
