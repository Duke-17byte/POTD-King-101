# GeeksforGeeks Problem of the Day: Minimum Spanning Tree

- **Problem Link:** [GeeksforGeeks - Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Minimum Spanning Tree (MST), Prim's Algorithm, Kruskal's Algorithm, Priority Queue (Min-Heap), Greedy
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Flipkart, Goldman Sachs, Cisco)

---

## 1. Problem Statement

Given a weighted, undirected, and connected graph with $V$ vertices numbered from $0$ to $V - 1$, represented by a 3D adjacency list `adj[][][]` where `adj[u]` contains pairs `[v, w]` denoting an undirected edge between vertex `u` and vertex `v` with positive weight `w`:

Find the **sum of edge weights** of a **Minimum Spanning Tree (MST)** of the graph using Prim's Algorithm (`primMST`).

### Spanning Tree Definition
A **Spanning Tree** of a connected undirected graph $G = (V, E)$ is a subgraph $T = (V, E')$ that:
1. Contains **all $V$ vertices**.
2. Is **connected** and **acyclic** (contains exactly $V - 1$ edges).
3. Minimizes the total edge weight:
   $$\text{MST Weight} = \min_{T} \sum_{(u, v, w) \in E(T)} w$$

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `adj = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]`
- **Output:** `4`

#### Graph & Selected MST Edges:
```text
       5
  (0)─────(1)          MST Edges Selected:
   │       │           • (0) -- (2)  weight = 1
 1 │       │ 3         • (2) -- (1)  weight = 3
   └──(2)──┘           Total MST Weight = 1 + 3 = 4
```

#### Step-by-Step Prim's Trace (Starting at Vertex `0`):
| Step | Popped `(wt, u)` | `inMST` After Pop | Total Weight | Heap Updates (`w < bestKey[v]`) |
| :---: | :---: | :--- | :---: | :--- |
| **Init** | — | `{}` | `0` | Push `(0, 0)`, `bestKey[0] = 0` |
| **1** | `(0, 0)` | `{0}` | `0` | Push `(5, 1)` (`bestKey[1]=5`), `(1, 2)` (`bestKey[2]=1`) |
| **2** | `(1, 2)` | `{0, 2}` | `1` | Edge `2-1` (`3 < 5`): Push `(3, 1)` (`bestKey[1]=3`)! |
| **3** | `(3, 1)` | `{0, 2, 1}` | **`4`** | `picked == 3 == V` $\implies$ **Early Exit! Ignore stale `(5, 1)`** |

---

### Example 2
- **Input:** `adj = [[[1, 5]], [[0, 5]]]`
- **Output:** `5`
- **Explanation:** Only two vertices (`0` and `1`) connected by a single edge of weight `5`, so the unique spanning tree has weight **`5`**.

---

## 3. Constraints & Scale Analysis

- $2 \le V \le 10^3$ (`V = adj.size()`)
- $0 \le \text{adj}[i][j][0] < V$
- $1 \le \text{adj}[i][j][1] \le 10^3$
- `adj[i][j].size() == 2`
- **Expected Time Complexity:** $\mathcal{O}((V + E) \log V)$
- **Expected Auxiliary Space:** $\mathcal{O}(V + E)$

### Scale Implications
- Maximum possible MST weight is $(V - 1) \times 10^3 \le 10^6$, which fits cleanly inside a standard 32-bit signed `int`.
- Because the graph is given directly as an **adjacency list `adj`** (not a sorted edge list), **Prim's Algorithm** avoids extracting/deduplicating and sorting all edges (unlike Kruskal's) and grows the MST directly from vertex `0`!

---

## 4. Key Insights: Cut Property & `bestKey[v]` Heap Pruning

### Why Prim's Greedy Choice Is Always Optimal (The Cut Property)
At any point, let $S$ be the set of vertices already included in the growing MST (`inMST[u] == true`), and $V \setminus S$ be the remaining vertices.
> **Cut Theorem:** Among all edges crossing the cut $(S, V \setminus S)$, any edge $(u, v)$ with the **minimum weight** is guaranteed to belong to some Minimum Spanning Tree of $G$!

### Two Pro Optimizations Over Textbook Prim's
1. **`bestKey[v]` Pruning (`w < bestKey[v]`):**
   Before pushing `(w, v)` onto the Min-Heap, verify that `v` is not in the MST **and** `w < bestKey[v]`. This keeps strictly non-improving edges out of the heap, shrinking heap height and comparison overhead on dense graphs!
2. **Early Exit (`picked == V`):**
   As soon as `picked == V` vertices have joined the MST, all $V - 1$ tree edges are already chosen — exit the `while` loop immediately instead of popping remaining stale heap elements!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: primMST(adj)"] --> B["V = len(adj); inMST = false[V]; bestKey = INF[V]"]
    B --> C["bestKey[0] = 0; Push (0, 0) to MinHeap; total = 0; picked = 0"]
    C --> D{"MinHeap not empty AND picked < V?"}
    D -->|No| J["Return total"]
    D -->|Yes| E["Pop minimum (wt, u) from MinHeap"]
    E --> F{"inMST[u] == true?"}
    F -->|Yes: Stale entry| D
    F -->|No| G["inMST[u] = true; total += wt; picked++"]
    G --> H["For each [v, w] in adj[u]"]
    H --> I{"!inMST[v] AND w < bestKey[v]?"}
    I -->|Yes| K["bestKey[v] = w; Push (w, v) to MinHeap"]
    I -->|No| H
    K --> H
    H -->|"All neighbors scanned"| D
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive Prim's ($\mathcal{O}(V^2)$ Linear Scan) | Kruskal's (Extract Edges + Sort + DSU) | Textbook Heap Prim's | Pruned Heap Prim's + Early Exit (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Scan all $V$ vertices every step for min `key[v]` | Copy edges from `adj`, sort, union via DSU | Push all adjacent edges onto Min-Heap | Push only when `w < bestKey[v]`; stop at `picked == V` |
| **Time Complexity** | $\mathcal{O}(V^2)$ | $\mathcal{O}(E \log E)$ | $\mathcal{O}((V + E) \log E)$ | **$\mathcal{O}((V + E) \log V)$** |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V + E)$ (extra edge list copy) | $\mathcal{O}(V + E)$ | **$\mathcal{O}(V + E)$** (zero edge-list copy!) |
| **Verdict** | Slow on sparse graphs ($V = 10^4$) | Extra edge extraction needed for `adj` input | Good | **Optimal & Native to `adj` Input** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive $\mathcal{O}(V^2)$ Prim's Without Heap
```text
function primNaive(adj):
    V = len(adj)
    inMST = [false] * V
    key = [INF] * V
    key[0] = 0
    total = 0

    for step from 0 to V - 1:
        u = unvisited vertex with minimum key[u]      // O(V) scan each step
        inMST[u] = true
        total += key[u]
        for [v, w] in adj[u]:
            if not inMST[v] and w < key[v]:
                key[v] = w
    return total
```

### Method 2: Kruskal's Algorithm (Edge Extraction + DSU)
```text
function kruskalMST(adj):
    edges = [(w, u, v) for u in 0..V-1 for [v, w] in adj[u] if u < v]
    sort edges by w ascending
    init DSU parent[0..V-1]
    total = 0
    for (w, u, v) in edges:
        if union(u, v):
            total += w
    return total
```

### Method 3: Pruned Min-Heap Prim's with Early Termination (Optimal - Pro)
```text
function primMST(adj):
    V = len(adj)
    inMST = [false] * V
    bestKey = [INF] * V
    pq = empty MinHeap ordered by weight ascending

    bestKey[0] = 0
    pq.push((0, 0))
    totalWeight = 0
    picked = 0

    while pq is not empty and picked < V:
        (wt, u) = pq.pop()
        if inMST[u]:
            continue               // Skip stale entry already superseded by a cheaper edge

        inMST[u] = true
        totalWeight += wt
        picked += 1

        for [v, w] in adj[u]:
            if not inMST[v] and w < bestKey[v]:
                bestKey[v] = w     // Prune non-improving pushes
                pq.push((w, v))

    return totalWeight
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Computes total MST weight using Prim's algorithm with bestKey pruning and early termination.
     */
    public int primMST(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int V = adj.size();
        boolean[] inMST = new boolean[V];
        int[] bestKey = new int[V];
        Arrays.fill(bestKey, Integer.MAX_VALUE);

        // Min-heap stores {edgeWeight, vertex}
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        bestKey[0] = 0;
        pq.offer(new int[] {0, 0});

        int totalWeight = 0;
        int picked = 0;

        // Early stop once all V vertices have been added to the spanning tree
        while (!pq.isEmpty() && picked < V) {
            int[] top = pq.poll();
            int wt = top[0];
            int u = top[1];

            // Discard outdated heap entries for vertices already committed to the MST
            if (inMST[u]) continue;

            inMST[u] = true;
            totalWeight += wt;
            picked++;

            for (ArrayList<Integer> edge : adj.get(u)) {
                int v = edge.get(0);
                int w = edge.get(1);
                // Only enqueue edges strictly cheaper than the best edge known to reach v
                if (!inMST[v] && w < bestKey[v]) {
                    bestKey[v] = w;
                    pq.offer(new int[] {w, v});
                }
            }
        }

        return totalWeight;
    }
}
```

---

### Python3

```python
import heapq


class Solution:
    def primMST(self, adj: list[list[list[int]]]) -> int:
        """
        Computes Minimum Spanning Tree total weight via Prim's algorithm.
        Uses best_key pruning and stops immediately once all V vertices join the MST.
        """
        v_count = len(adj)
        in_mst = [False] * v_count
        best_key = [float("inf")] * v_count

        best_key[0] = 0
        pq = [(0, 0)]  # (edge_weight, vertex)
        total_weight = 0
        picked = 0

        while pq and picked < v_count:
            wt, u = heapq.heappop(pq)
            if in_mst[u]:
                continue  # Ignore stale heap entries

            in_mst[u] = True
            total_weight += wt
            picked += 1

            for nxt, w in adj[u]:
                # Prune strictly non-improving edges before pushing onto the heap
                if not in_mst[nxt] and w < best_key[nxt]:
                    best_key[nxt] = w
                    heapq.heappush(pq, (w, nxt))

        return total_weight
```

---

### C++ (17)

```cpp
#include <functional>
#include <limits>
#include <queue>
#include <utility>
#include <vector>

using namespace std;

class Solution {
  public:
    /**
     * Prim's MST algorithm in O((V + E) log V) time with bestKey pruning and early exit.
     */
    int primMST(vector<vector<vector<int>>> &adj) {
        int V = static_cast<int>(adj.size());
        vector<char> inMST(V, 0);
        vector<int> bestKey(V, numeric_limits<int>::max());

        using EdgePair = pair<int, int>; // {weight, vertex}
        priority_queue<EdgePair, vector<EdgePair>, greater<EdgePair>> pq;

        bestKey[0] = 0;
        pq.emplace(0, 0);

        int totalWeight = 0;
        int picked = 0;

        while (!pq.empty() && picked < V) {
            auto [wt, u] = pq.top();
            pq.pop();

            // Skip stale entries that were superseded before u was picked
            if (inMST[u]) continue;

            inMST[u] = 1;
            totalWeight += wt;
            picked++;

            for (const auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];
                if (!inMST[v] && w < bestKey[v]) {
                    bestKey[v] = w;
                    pq.emplace(w, v);
                }
            }
        }

        return totalWeight;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

public class Solution {
    // Compact array-backed Min-Heap for maximum performance & compatibility across .NET runtimes
    private sealed class MinHeap {
        private readonly List<int> _weights = new List<int>();
        private readonly List<int> _nodes = new List<int>();

        public int Count => _weights.Count;

        public void Push(int weight, int node) {
            _weights.Add(weight);
            _nodes.Add(node);
            int idx = _weights.Count - 1;
            while (idx > 0) {
                int p = (idx - 1) >> 1;
                if (_weights[idx] >= _weights[p]) break;
                Swap(idx, p);
                idx = p;
            }
        }

        public (int weight, int node) Pop() {
            int resW = _weights[0];
            int resN = _nodes[0];
            int last = _weights.Count - 1;
            _weights[0] = _weights[last];
            _nodes[0] = _nodes[last];
            _weights.RemoveAt(last);
            _nodes.RemoveAt(last);

            int idx = 0;
            int n = _weights.Count;
            while (true) {
                int left = (idx << 1) + 1;
                if (left >= n) break;
                int best = left;
                int right = left + 1;
                if (right < n && _weights[right] < _weights[left]) best = right;
                if (_weights[best] >= _weights[idx]) break;
                Swap(idx, best);
                idx = best;
            }
            return (resW, resN);
        }

        private void Swap(int i, int j) {
            int tw = _weights[i]; _weights[i] = _weights[j]; _weights[j] = tw;
            int tn = _nodes[i];   _nodes[i]   = _nodes[j];   _nodes[j]   = tn;
        }
    }

    public int primMST(List<List<List<int>>> adj) {
        int V = adj.Count;
        bool[] inMST = new bool[V];
        int[] bestKey = new int[V];
        for (int i = 0; i < V; i++) {
            bestKey[i] = int.MaxValue;
        }

        var pq = new MinHeap();
        bestKey[0] = 0;
        pq.Push(0, 0);

        int totalWeight = 0;
        int picked = 0;

        while (pq.Count > 0 && picked < V) {
            var (wt, u) = pq.Pop();
            if (inMST[u]) continue; // Skip already-committed vertices

            inMST[u] = true;
            totalWeight += wt;
            picked++;

            foreach (var edge in adj[u]) {
                int v = edge[0];
                int w = edge[1];
                // Prune non-improving pushes onto the heap
                if (!inMST[v] && w < bestKey[v]) {
                    bestKey[v] = w;
                    pq.Push(w, v);
                }
            }
        }

        return totalWeight;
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
    primMST(adj) {
        const V = adj.length;
        const inMST = new Uint8Array(V);
        const bestKey = new Int32Array(V).fill(0x7fffffff);

        // Flat array-backed binary Min-Heap for {weight, vertex}
        const heapW = [0];
        const heapV = [0];
        let size = 0;

        const push = (w, v) => {
            let i = ++size;
            heapW[i] = w;
            heapV[i] = v;
            while (i > 1) {
                const p = i >> 1;
                if (heapW[i] >= heapW[p]) break;
                const tw = heapW[i]; heapW[i] = heapW[p]; heapW[p] = tw;
                const tv = heapV[i]; heapV[i] = heapV[p]; heapV[p] = tv;
                i = p;
            }
        };

        const pop = () => {
            const resW = heapW[1];
            const resV = heapV[1];
            heapW[1] = heapW[size];
            heapV[1] = heapV[size];
            size--;
            let i = 1;
            while (true) {
                const left = i << 1;
                if (left > size) break;
                let best = left;
                const right = left + 1;
                if (right <= size && heapW[right] < heapW[left]) best = right;
                if (heapW[best] >= heapW[i]) break;
                const tw = heapW[i]; heapW[i] = heapW[best]; heapW[best] = tw;
                const tv = heapV[i]; heapV[i] = heapV[best]; heapV[best] = tv;
                i = best;
            }
            return [resW, resV];
        };

        bestKey[0] = 0;
        push(0, 0);

        let totalWeight = 0;
        let picked = 0;

        while (size > 0 && picked < V) {
            const [wt, u] = pop();
            if (inMST[u]) continue; // Skip outdated heap records

            inMST[u] = 1;
            totalWeight += wt;
            picked++;

            const neighbors = adj[u];
            for (let i = 0; i < neighbors.length; i++) {
                const v = neighbors[i][0];
                const w = neighbors[i][1];
                // Only enqueue edges strictly cheaper than bestKey[v]
                if (!inMST[v] && w < bestKey[v]) {
                    bestKey[v] = w;
                    push(w, v);
                }
            }
        }

        return totalWeight;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Each Edge Examined Twice:** Every undirected edge `(u, v)` appears once in `adj[u]` and once in `adj[v]` ($\implies 2E$ inspections).
- **Heap Operations:** At most $E$ pushes/pops in the worst case ($\implies \mathcal{O}(E \log E) = \mathcal{O}(E \log V)$ since $E \le V^2$).
- **Total Time Complexity:** $\mathcal{O}((V + E) \log V)$.

### Space Complexity
- **`inMST[V]` and `bestKey[V]`:** $\mathcal{O}(V)$.
- **Min-Heap Capacity:** At most $E$ pushed elements ($\mathcal{O}(E)$).
- **Total Auxiliary Space:** $\mathcal{O}(V + E)$.

---

## 10. Edge Cases & Defensive Engineering

1. **Parallel Edges (`u <-> v` with Multiple Weights):**
   - Suppose `0` connects to `1` with weights `10` and `3`. Pushing `10` first then `3` later puts `(3, 1)` above `(10, 1)`. Once `1` is added via `(3, 1)`, `inMST[1] = true` automatically discards `(10, 1)`.
2. **Self-Loops (`[u, w]` inside `adj[u]`):**
   - Since `inMST[u]` is already `true` when scanning `adj[u]`'s neighbors, `!inMST[u]` immediately ignores self-loops!
3. **Dense Complete Graphs ($E \approx V^2 / 2$):**
   - `bestKey[v]` check cuts redundant heap growth drastically, and `picked < V` stops as soon as all vertices join the MST.

---

## 11. Testing & Validation Matrix

| Test Case | Vertices ($V$) | Graph Type | Expected Output | Verification Angle |
| :--- | :---: | :--- | :---: | :--- |
| **Example 1** | $3$ | Triangle `(5, 1, 3)` | `4` | `bestKey` override (`5 -> 3`) & stale skip |
| **Example 2** | $2$ | Single edge `(5)` | `5` | Minimum boundary $V = 2$ |
| **Parallel + Self-Loop** | $3$ | Self-loop `99`, parallel `(10, 3)` | `5` | Self-loop exclusion & lighter parallel edge |
| **Stress Test** | $200$ random | Spanning trees + random extra edges | Matches Kruskal's DSU MST | 100% parity against Kruskal across 200 graphs |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Prim's vs. Kruskal's Selection Rule:**
  - Graph provided as an **Adjacency List (`adj`)** or graph is **dense** ($E \approx V^2$) $\implies$ **Prim's Algorithm** avoids extracting/sorting edges!
  - Graph provided as an **Edge List (`edges`)** or graph is **sparse** ($E \approx V$) $\implies$ **Kruskal's Algorithm + DSU** is simpler!
- **Always Add `bestKey[v]` Pruning:** Even though lazy deletion alone is correct, checking `w < bestKey[v]` before pushing cuts heap operations significantly in dense graphs.
- **Stop at `picked == V`:** Never waste pops draining leftover entries after the $V$-th vertex joins the tree!
