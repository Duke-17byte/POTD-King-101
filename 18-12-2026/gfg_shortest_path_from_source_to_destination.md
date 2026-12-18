# GeeksforGeeks Problem of the Day: Shortest Path from Source to Destination

- **Problem Link:** [GeeksforGeeks - Shortest Path from Source to Destination](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph, Shortest Path, Dijkstra's Algorithm, Priority Queue (Min-Heap), Path Reconstruction, Lexicographical Ordering
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Given an undirected weighted graph with $V$ vertices numbered from **`1` to `V`**, represented by an adjacency list `adj[][][]` of size $V$ where `adj[u - 1]` contains `[v, weight]` pairs (`weight >= 1`) for vertex `u`, along with a source vertex `src` and destination vertex `dest` ($1 \le \text{src}, \text{dest} \le V$):

Find the **shortest path** from `src` to `dest` (minimizing the sum of edge weights).
- Return the **sequence of vertices** `[src, ..., dest]` along that path.
- If multiple paths achieve the same minimum total weight, return the **lexicographically smallest** vertex sequence.
- If `dest` is unreachable from `src`, return **`[-1]`**.

> [!IMPORTANT]
> **Indexing Note (`1`-Based Vertices in a `0`-Indexed `adj` List):**  
> `adj` has length $V$ (outer indices `0` to `V - 1`), while vertex IDs `src`, `dest`, and `v` are **`1`-based (`1` to `V`)**. Therefore, vertex `u`'s neighbors live at **`adj[u - 1]`**, and arrays `dist` / `vis` must be allocated with size **`V + 1`**!

---

## 2. Examples & Visual Explanations

### Example 1 (Standard Weighted Undirected Graph)
- **Input:** `V = 5`, `src = 1`, `dest = 5`
  - Edges: `(1, 2, 2)`, `(2, 5, 5)`, `(2, 3, 4)`, `(1, 4, 1)`, `(4, 3, 3)`, `(3, 5, 1)`
- **Output:** `[1, 4, 3, 5]`
- **Visual:**
  ```text
           2         5
     (1)───────(2)───────(5)
      │         │         │
    1 │         │ 4       │ 1
      │         ▼         │
     (4)───────(3)────────┘
           3
  ```
- **Explanation:**
  - Path `1 -> 2 -> 5` has cost `2 + 5 = 7`.
  - Path `1 -> 4 -> 3 -> 5` has cost `1 + 3 + 1 = 5` (minimum!) $\implies$ **`[1, 4, 3, 5]`**.

---

### Example 2 (Why Forward `u < parent[v]` Fails Lexicographical Ties!)
- **Input:** `V = 6`, `src = 1`, `dest = 6`
  - Path A: `1 --(1)--> 2 --(2)--> 5 --(1)--> 6` (cost = `4`, sequence = `[1, 2, 5, 6]`)
  - Path B: `1 --(1)--> 3 --(2)--> 4 --(1)--> 6` (cost = `4`, sequence = `[1, 3, 4, 6]`)
- **Output:** `[1, 2, 5, 6]`
- **Why Forward Parent Tie-Breaking Breaks:**
  ```text
          1       2       1
     ┌── (2) ─── (5) ──┐
    (1)                 (6)
     └── (3) ─── (4) ──┘
          1       2       1
  ```
  - Comparing `[1, 2, 5, 6]` vs `[1, 3, 4, 6]`, index `1` differs (`2 < 3`), so **`[1, 2, 5, 6]`** is lexicographically smaller!
  - Naive forward Dijkstra checking `if (u < parent[6])` sees `4 < 5` at `dest = 6` and picks `4`, falsely returning `[1, 3, 4, 6]`!
  - **Reverse Dijkstra from `dest = 6`** lets us decide greedily from `src = 1` forward (`2` vs `3` first!), getting **`[1, 2, 5, 6]`** cleanly!

---

### Example 3 (`src == dest` and Unreachable Cases)
- `src == dest`: Output **`[src]`** (cost `0`).
- Unreachable (`src = 1, dest = 3` in disconnected graph): Output **`[-1]`**.

---

## 3. Constraints

- $1 \le V = \text{adj.size()} \le 10^5$
- $0 \le E \le 2 \times 10^5$
- $1 \le u, v, \text{src}, \text{dest} \le V$ (neighbors of `u` stored at `adj[u - 1]`)
- $1 \le \text{weight} \le 10^5$ (use 64-bit `long` / `long long` for `dist[]` to prevent any overflow)
- **Expected Time Complexity:** $\mathcal{O}((V + E) \log V)$
- **Expected Auxiliary Space:** $\mathcal{O}(V + E)$

---

## 4. Visual Architecture: Reverse Dijkstra + Greedy Forward Reconstruction

To simultaneously guarantee **minimum total weight** AND **lexicographically smallest vertex sequence**, reverse the direction of computation:

```text
  Phase 1 — Reverse Dijkstra (starting from dest):
     Allocate dist[1..V] = INF, dist[dest] = 0.
     Compute dist[u] = minimum distance from u to dest using adj[u - 1].
     Stop early once pq.top().dist > dist[src].
     If dist[src] == INF ──► return [-1].

  Phase 2 — Greedy Lexicographical Walk (starting from curr = src):
     Push src to path, mark vis[src] = true.
     While curr != dest:
        Inspect every neighbor [v, w] in adj[curr - 1]:
           If !vis[v] AND dist[v] != INF AND w + dist[v] == dist[curr]:
              Keep nextNode = min(nextNode, v)   <-- smallest vertex ID first!
        Advance curr = nextNode, mark vis[curr] = true, append to path.
```

### Why This Is 100% Optimal & Lexicographically Exact

1. **Optimality:** An edge `(curr, v, w)` lies on *some* shortest path from `curr` to `dest` **if and only if** `w + dist[v] == dist[curr]`.
2. **Lexicographical Minimality:** Starting at `src`, the first position where two shortest paths can differ is as early as possible. Picking the smallest valid `v` at `curr = src`, then at the next vertex, and so on, greedily minimizes index `1`, then index `2`, ..., all the way to `dest`!
3. **No Cycles:** With positive weights `w >= 1`, `dist[nextNode] = dist[curr] - w < dist[curr]` strictly decreases at every hop (`vis[]` also acts as an extra guard).

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2** (`src = 1`, `dest = 6`):

### Phase 1: Reverse Dijkstra from `dest = 6`

| Popped `(d, u)` | Neighbor Relaxations (`d + w < dist[v]`) | `dist[1..6]` After Step |
| :---: | :--- | :--- |
| `(0, 6)` | `4`: `1`, `5`: `1` | `[INF, INF, INF, 1, 1, 0]` |
| `(1, 4)` | `3`: `1 + 2 = 3` | `[INF, INF, 3, 1, 1, 0]` |
| `(1, 5)` | `2`: `1 + 2 = 3` | `[INF, 3, 3, 1, 1, 0]` |
| `(3, 2)` | `1`: `3 + 1 = 4` | `[4, 3, 3, 1, 1, 0]` |
| `(3, 3)` | `1`: `3 + 1 == 4` (no change) | `[4, 3, 3, 1, 1, 0]` |
| `(4, 1)` | Done (`dist[1] = 4`) | `[4, 3, 3, 1, 1, 0]` |

### Phase 2: Greedy Walk from `src = 1` to `dest = 6`

| `curr` | `dist[curr]` | Candidate `[v, w]` in `adj[curr - 1]` Where `w + dist[v] == dist[curr]` | Picked `min v` | `path` |
| :-: | :-: | :--- | :-: | :--- |
| `1` | `4` | `[2, 1]` (`1+3=4`), `[3, 1]` (`1+3=4`) | **`2`** | `[1, 2]` |
| `2` | `3` | `[5, 2]` (`2+1=3`) | **`5`** | `[1, 2, 5]` |
| `5` | `1` | `[6, 1]` (`1+0=1`) | **`6`** | **`[1, 2, 5, 6]`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: shortestPath(adj, src, dest)"]) --> Init["V = adj.size(), Init dist[1..V] = INF, dist[dest] = 0<br/>Push (0, dest) into Min-Heap pq"]
    Init --> Pop{"pq not empty?"}
    Pop -- "No" --> ReachChk{"dist[src] == INF?"}
    Pop -- "Yes" --> Top["Pop (d, u) from pq"]
    Top --> Stale{"d > dist[u]?"}
    Stale -- "Yes" --> Pop
    Stale -- "No" --> Early{"d > dist[src]?"}
    Early -- "Yes" --> ReachChk
    Early -- "No" --> Relax["For [v, w] in adj[u - 1]:<br/>if d + w < dist[v]: update dist[v], push (dist[v], v)"]
    Relax --> Pop

    ReachChk -- "Yes" --> RetNone(["Return [-1]"])
    ReachChk -- "No" --> WalkInit["curr = src, path = [src], vis[src] = true"]
    WalkInit --> AtDest{"curr == dest?"}
    AtDest -- "Yes" --> RetPath(["Return path"])
    AtDest -- "No" --> Pick["Pick min v in adj[curr - 1] with !vis[v]<br/>and w + dist[v] == dist[curr]"]
    Pick --> Step["curr = v, vis[v] = true, path.add(v)"]
    Step --> AtDest

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetPath fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetNone fill:#D32F2F,stroke:#B71C1C,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Backtracking DFS Over All Simple Paths ($\mathcal{O}(V! \cdot V)$ — TLE)
- **Concept:** Explore every simple path from `src` to `dest` recursively, maintaining total weight and best `(weight, path)` found so far.
- **Why it fails:** Exponential number of paths in dense or grid graphs (**TLE**).
- **Pseudocode:**
```text
function shortestPath_Naive(adj, src, dest):
    bestCost = INF, bestPath = []
    dfs(src, 0, [src]):
        if u == dest:
            if cost < bestCost or (cost == bestCost and curPath < bestPath):
                bestCost = cost; bestPath = copy(curPath)
        for [v, w] in adj[u - 1]:
            if not vis[v]: dfs(v, cost + w, curPath + [v])
    return bestPath if bestPath not empty else [-1]
```

---

### Method 2: Better — Forward Dijkstra + Parent Tracking ($\mathcal{O}((V + E)\log V)$ — Can Break Lexicographical Ties!)
- **Concept:** Run Dijkstra from `src` tracking `parent[v] = u`.
- **Limitation:** Even with `if (u < parent[v]) parent[v] = u`, tie-breaking happens at the *tail* of the path instead of the *head*, so `[1, 3, 4, 6]` can mistakenly beat `[1, 2, 5, 6]`.

---

### Method 3: Gold-Standard Pro — Reverse Dijkstra (`dest` $\to$ All) + Greedy Min-Neighbor Forward Walk ($\mathcal{O}((V + E)\log V)$)
- **The Core Strategy:**
  1. Allocate `dist[1..V]` (size `V + 1`, `INF`), set `dist[dest] = 0`, and run Dijkstra from `dest` using `adj[u - 1]`.
  2. If `dist[src] == INF`, return `[-1]`.
  3. Walk from `src` to `dest`, repeatedly choosing the smallest-ID neighbor `v` in `adj[curr - 1]` satisfying `w + dist[v] == dist[curr]`.
- **Pseudocode:**
```text
function shortestPath_Pro(adj, src, dest):
    V = size(adj)
    dist = [INF] * (V + 1)
    dist[dest] = 0
    pq = min-heap([(0, dest)])

    while pq not empty:
        (d, u) = pq.popMin()
        if d > dist[u]: continue
        if d > dist[src]: break
        for [v, w] in adj[u - 1]:
            if d + w < dist[v]:
                dist[v] = d + w
                pq.push((dist[v], v))

    if dist[src] == INF:
        return [-1]

    path = [src]
    vis[src] = true
    curr = src
    while curr != dest:
        nextNode = -1
        for [v, w] in adj[curr - 1]:
            if not vis[v] and dist[v] != INF and w + dist[v] == dist[curr]:
                if nextNode == -1 or v < nextNode:
                    nextNode = v
        vis[nextNode] = true
        curr = nextNode
        path.append(curr)

    return path
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    public ArrayList<Integer> shortestPath(
        ArrayList<ArrayList<ArrayList<Integer>>> adj, int src, int dest) {
        int V = adj.size();
        final long INF = Long.MAX_VALUE / 4;
        // Vertices are 1-indexed (1..V), while adj is 0-indexed (u -> adj.get(u - 1))
        long[] dist = new long[V + 1];
        Arrays.fill(dist, INF);

        // Phase 1: Reverse Dijkstra from dest to find min distance to dest for all nodes
        PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
        dist[dest] = 0L;
        pq.offer(new long[]{0L, dest});

        while (!pq.isEmpty()) {
            long[] top = pq.poll();
            long d = top[0];
            int u = (int) top[1];

            if (d > dist[u]) continue;
            if (d > dist[src]) break;

            for (ArrayList<Integer> edge : adj.get(u - 1)) {
                int v = edge.get(0);
                long w = edge.get(1);
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.offer(new long[]{dist[v], v});
                }
            }
        }

        ArrayList<Integer> path = new ArrayList<>();
        if (dist[src] == INF) {
            path.add(-1);
            return path;
        }

        // Phase 2: Greedily pick smallest-ID valid neighbor from src to dest
        boolean[] vis = new boolean[V + 1];
        int curr = src;
        vis[curr] = true;
        path.add(curr);

        while (curr != dest) {
            int nextNode = -1;
            for (ArrayList<Integer> edge : adj.get(curr - 1)) {
                int v = edge.get(0);
                long w = edge.get(1);
                if (!vis[v] && dist[v] != INF && w + dist[v] == dist[curr]) {
                    if (nextNode == -1 || v < nextNode) {
                        nextNode = v;
                    }
                }
            }
            if (nextNode == -1) {
                ArrayList<Integer> invalid = new ArrayList<>();
                invalid.add(-1);
                return invalid;
            }
            vis[nextNode] = true;
            curr = nextNode;
            path.add(curr);
        }

        return path;
    }
}
```

---

### Python 3

```python
import heapq


class Solution:
    def shortestPath(self, adj: list[list[list[int]]], src: int, dest: int) -> list[int]:
        v_cnt = len(adj)
        INF = 10**18
        # Vertices are 1-indexed (1..v_cnt), while adj stores vertex u at adj[u - 1]
        dist = [INF] * (v_cnt + 1)
        dist[dest] = 0

        # Phase 1: Reverse Dijkstra from dest
        pq = [(0, dest)]
        heappush = heapq.heappush
        heappop = heapq.heappop

        while pq:
            d, u = heappop(pq)
            if d > dist[u]:
                continue
            if d > dist[src]:
                break

            for v, w in adj[u - 1]:
                nd = d + w
                if nd < dist[v]:
                    dist[v] = nd
                    heappush(pq, (nd, v))

        if dist[src] == INF:
            return [-1]

        # Phase 2: Greedy walk from src picking the smallest vertex ID on any shortest path
        path = [src]
        vis = bytearray(v_cnt + 1)
        vis[src] = 1
        curr = src

        while curr != dest:
            next_node = -1
            cur_dist = dist[curr]
            for v, w in adj[curr - 1]:
                if not vis[v] and dist[v] != INF and w + dist[v] == cur_dist:
                    if next_node == -1 or v < next_node:
                        next_node = v
            if next_node == -1:
                return [-1]
            vis[next_node] = 1
            curr = next_node
            path.append(curr)

        return path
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
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        int V = static_cast<int>(adj.size());
        const long long INF = numeric_limits<long long>::max() / 4;
        // Vertices are 1-indexed (1..V); vertex u's edges sit at adj[u - 1]
        vector<long long> dist(V + 1, INF);

        // Phase 1: Reverse Dijkstra starting from dest
        priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<pair<long long, int>>> pq;
        dist[dest] = 0;
        pq.push({0LL, dest});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();

            if (d > dist[u]) continue;
            if (d > dist[src]) break;

            for (const auto &edge : adj[u - 1]) {
                int v = edge[0];
                long long w = edge[1];
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
            }
        }

        if (dist[src] == INF) {
            return {-1};
        }

        // Phase 2: Greedily trace lexicographically smallest shortest path from src to dest
        vector<int> path;
        vector<char> vis(V + 1, 0);
        int curr = src;
        vis[curr] = 1;
        path.push_back(curr);

        while (curr != dest) {
            int nextNode = -1;
            for (const auto &edge : adj[curr - 1]) {
                int v = edge[0];
                long long w = edge[1];
                if (!vis[v] && dist[v] != INF && w + dist[v] == dist[curr]) {
                    if (nextNode == -1 || v < nextNode) {
                        nextNode = v;
                    }
                }
            }
            if (nextNode == -1) return {-1};
            vis[nextNode] = 1;
            curr = nextNode;
            path.push_back(curr);
        }

        return path;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public List<int> shortestPath(List<List<List<int>>> adj, int src, int dest) {
        int V = adj.Count;
        long INF = long.MaxValue / 4;
        // Vertices are 1-indexed (1..V); vertex u's neighbors are stored at adj[u - 1]
        long[] dist = new long[V + 1];
        for (int i = 0; i <= V; i++) {
            dist[i] = INF;
        }

        // Flat binary min-heap for broad .NET / Mono compatibility
        List<long> hDist = new List<long>();
        List<int> hNode = new List<int>();

        Action<long, int> pushHeap = (d, node) => {
            int idx = hDist.Count;
            hDist.Add(d);
            hNode.Add(node);
            while (idx > 0) {
                int par = (idx - 1) >> 1;
                if (hDist[par] <= d) break;
                hDist[idx] = hDist[par];
                hNode[idx] = hNode[par];
                idx = par;
            }
            hDist[idx] = d;
            hNode[idx] = node;
        };

        // Phase 1: Reverse Dijkstra from dest
        dist[dest] = 0L;
        pushHeap(0L, dest);

        while (hDist.Count > 0) {
            long d = hDist[0];
            int u = hNode[0];

            int last = hDist.Count - 1;
            long lastD = hDist[last];
            int lastU = hNode[last];
            hDist.RemoveAt(last);
            hNode.RemoveAt(last);

            if (last > 0) {
                int idx = 0;
                while ((idx << 1) + 1 < last) {
                    int best = (idx << 1) + 1;
                    int right = best + 1;
                    if (right < last && hDist[right] < hDist[best]) {
                        best = right;
                    }
                    if (lastD <= hDist[best]) break;
                    hDist[idx] = hDist[best];
                    hNode[idx] = hNode[best];
                    idx = best;
                }
                hDist[idx] = lastD;
                hNode[idx] = lastU;
            }

            if (d > dist[u]) continue;
            if (d > dist[src]) break;

            List<List<int>> neighbors = adj[u - 1];
            for (int i = 0; i < neighbors.Count; i++) {
                int v = neighbors[i][0];
                long w = neighbors[i][1];
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    pushHeap(dist[v], v);
                }
            }
        }

        List<int> path = new List<int>();
        if (dist[src] == INF) {
            path.Add(-1);
            return path;
        }

        // Phase 2: Greedily select smallest-ID valid neighbor from src to dest
        bool[] vis = new bool[V + 1];
        int curr = src;
        vis[curr] = true;
        path.Add(curr);

        while (curr != dest) {
            int nextNode = -1;
            List<List<int>> neighbors = adj[curr - 1];
            for (int i = 0; i < neighbors.Count; i++) {
                int v = neighbors[i][0];
                long w = neighbors[i][1];
                if (!vis[v] && dist[v] != INF && w + dist[v] == dist[curr]) {
                    if (nextNode == -1 || v < nextNode) {
                        nextNode = v;
                    }
                }
            }
            if (nextNode == -1) {
                return new List<int> { -1 };
            }
            vis[nextNode] = true;
            curr = nextNode;
            path.Add(curr);
        }

        return path;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[][][]} adj
 * @param {number} src
 * @param {number} dest
 * @returns {number[]}
 */

class Solution {
    shortestPath(adj, src, dest) {
        const V = adj.length;
        const INF = Number.MAX_SAFE_INTEGER;
        // Vertices are 1-indexed (1..V); vertex u's neighbors sit at adj[u - 1]
        const dist = new Array(V + 1).fill(INF);

        const hDist = [];
        const hNode = [];

        const pushHeap = (d, u) => {
            let idx = hDist.length;
            hDist.push(d);
            hNode.push(u);
            while (idx > 0) {
                const par = (idx - 1) >> 1;
                if (hDist[par] <= d) break;
                hDist[idx] = hDist[par];
                hNode[idx] = hNode[par];
                idx = par;
            }
            hDist[idx] = d;
            hNode[idx] = u;
        };

        // Phase 1: Reverse Dijkstra starting from dest
        dist[dest] = 0;
        pushHeap(0, dest);

        while (hDist.length > 0) {
            const d = hDist[0];
            const u = hNode[0];
            const lastD = hDist.pop();
            const lastU = hNode.pop();
            const n = hDist.length;
            if (n > 0) {
                let idx = 0;
                while ((idx << 1) + 1 < n) {
                    let best = (idx << 1) + 1;
                    const right = best + 1;
                    if (right < n && hDist[right] < hDist[best]) {
                        best = right;
                    }
                    if (lastD <= hDist[best]) break;
                    hDist[idx] = hDist[best];
                    hNode[idx] = hNode[best];
                    idx = best;
                }
                hDist[idx] = lastD;
                hNode[idx] = lastU;
            }

            if (d > dist[u]) continue;
            if (d > dist[src]) break;

            const neighbors = adj[u - 1];
            for (let i = 0; i < neighbors.length; i++) {
                const v = neighbors[i][0];
                const w = neighbors[i][1];
                const nd = d + w;
                if (nd < dist[v]) {
                    dist[v] = nd;
                    pushHeap(nd, v);
                }
            }
        }

        if (dist[src] === INF) {
            return [-1];
        }

        // Phase 2: Greedily pick smallest-ID valid neighbor from src to dest
        const path = [src];
        const vis = new Uint8Array(V + 1);
        vis[src] = 1;
        let curr = src;

        while (curr !== dest) {
            let nextNode = -1;
            const neighbors = adj[curr - 1];
            for (let i = 0; i < neighbors.length; i++) {
                const v = neighbors[i][0];
                const w = neighbors[i][1];
                if (!vis[v] && dist[v] !== INF && w + dist[v] === dist[curr]) {
                    if (nextNode === -1 || v < nextNode) {
                        nextNode = v;
                    }
                }
            }
            if (nextNode === -1) return [-1];
            vis[nextNode] = 1;
            curr = nextNode;
            path.push(curr);
        }

        return path;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Space Complexity | Lexicographically Smallest Guaranteed? |
| :--- | :--- | :--- | :---: |
| **Naive Backtracking DFS** | $\mathcal{O}(V! \cdot V)$ | $\mathcal{O}(V)$ | Yes *(but TLE)* |
| **Forward Dijkstra + `parent[]`** | $\mathcal{O}((V + E) \log V)$ | $\mathcal{O}(V + E)$ | No *(breaks on early ties)* |
| **Reverse Dijkstra + Greedy Walk (Pro)** | **$\mathcal{O}((V + E) \log V)$** | **$\mathcal{O}(V + E)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`1`-based vertices inside `V`-sized `adj`** | Allocating `dist[V]` or accessing `adj[u]` throws `IndexOutOfBoundsException` when `u = V`. | Allocates `dist[V + 1]` / `vis[V + 1]` and reads neighbors from **`adj[u - 1]`**. |
| **Multiple equal-cost shortest paths** | Forward `u < parent[v]` chooses wrong tie at the end instead of the start. | Reverse Dijkstra (`dest -> src`) + min-ID forward walk (`src -> dest`) minimizes prefix indices first. |
| **Destination unreachable** | Missing check returns `[dest]` or loops infinitely. | Checks `dist[src] == INF` before walking and returns `[-1]`. |
| **`src == dest`** | Loop expecting an edge misses zero-hop paths. | `dist[dest] = 0`, `while (curr != dest)` skips cleanly and returns `[src]`. |
| **Parallel edges between `u` and `v`** | Taking first edge matching `v` instead of checking `w + dist[v] == dist[curr]`. | Explicitly tests every edge `[v, w]` so only minimum-weight parallel edges pass the distance check. |
| **32-bit distance overflow** | Long paths with weights up to $10^5$ can sum past `INT_MAX` if larger weights occur. | Uses 64-bit `long` / `long long` (`INF = Long.MAX_VALUE / 4`) for `dist[]`. |

---

## 11. Key Takeaways

1. **Always check GFG's `adj` indexing contract:** Here `adj` has length $V$ (`0..V-1`), while vertices (`src`, `dest`, `v`) are `1`-indexed (`1..V`), so `dist`/`vis` use size `V + 1` and edges for `u` sit at `adj[u - 1]`.
2. **Reverse the graph direction for lexicographical shortest paths:** Computing `dist[u]` to `dest` turns path reconstruction into a forward greedy scan from `src`, ensuring the earliest differing vertex is always minimized.
3. **Stale heap entries (`if (d > dist[u]) continue`) are critical:** Standard lazy-deletion Dijkstra avoids decrease-key and skips outdated heap entries in $\mathcal{O}(1)$.
