# GeeksforGeeks Problem of the Day: Count Strongly Connected Components

- **Problem Link:** [GeeksforGeeks - Strongly Connected Components (Kosaraju's Algo)](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Strongly Connected Components (SCC), Tarjan's Algorithm, Kosaraju's Algorithm, Depth-First Search (DFS), Condensation DAG
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Flipkart, Adobe, Goldman Sachs)

---

## 1. Problem Statement

Given a **directed graph** represented by an adjacency list `adj` with $V$ vertices numbered from $0$ to $V - 1$ ($V = |adj|$), find the total number of **Strongly Connected Components (SCCs)** in the graph.

### Mathematical Formulation
In a directed graph $G = (V, E)$, two vertices $u$ and $v$ are **mutually reachable** ($u \sim v$) if there is a directed path $u \leadsto v$ **and** a directed path $v \leadsto u$.

Mutual reachability forms an **equivalence relation** (reflexive, symmetric, transitive) that partitions $V$ into disjoint maximal subsets called **Strongly Connected Components (SCCs)**:
- A single vertex with no cycle back to itself forms a trivial SCC of size $1$.
- Every directed cycle lies entirely inside a single SCC.
- Collapsing each SCC into a single super-node produces a **Condensation DAG** (Directed Acyclic Graph).

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `adj = [[1], [2], [0, 3], [4], [3, 5], []]`
- **Output:** `3`
- **Explanation:**
  - SCC 1: `{0, 1, 2}` ($0 \to 1 \to 2 \to 0$).
  - SCC 2: `{3, 4}` ($3 \to 4 \to 3$).
  - SCC 3: `{5}` (sink vertex).
  - Note that edge $2 \to 3$ connects SCC 1 $\to$ SCC 2, and $4 \to 5$ connects SCC 2 $\to$ SCC 3, with no reverse paths.
  - Total SCCs = **`3`**.

```
    ┌─────────────────┐       ┌────────────┐       ┌─────┐
    │ (0) ──► (1)     │       │            │       │     │
    │  ▲       │      ├──────►│ (3) ◄─► (4)├──────►│ (5) │
    │  └──────(2)     │       │            │       │     │
    └─────────────────┘       └────────────┘       └─────┘
         SCC 1                    SCC 2            SCC 3
```

---

### Example 2
- **Input:** `adj = [[1], [2], [0]]`
- **Output:** `1`
- **Explanation:**
  - All three vertices lie on a single directed cycle $0 \to 1 \to 2 \to 0$.
  - Total SCCs = **`1`**.

---

## 3. Constraints & Scale Analysis

- $1 \le V \le 10^5$ (`V = adj.size()`)
- $0 \le E \le 10^5$
- $0 \le \text{adj}[i][j] < V$

### Scale Implications
1. **Linear Target ($\mathcal{O}(V + E)$):** $V, E \le 10^5$ requires linear-time SCC decomposition. All-pairs reachability ($\mathcal{O}(V(V + E))$) times out.
2. **Stack Overflow Protection:** A linear directed graph of $10^5$ nodes exceeds default recursion limits in Java, C#, and Python. Using an **Iterative Tarjan's Algorithm** achieves single-pass $\mathcal{O}(V + E)$ speed with $\mathcal{O}(V)$ memory and **zero recursion**!

---

## 4. Key Insights: Kosaraju vs. Iterative Tarjan's Algorithm

### Method Comparison: Two $\mathcal{O}(V + E)$ Classics
1. **Kosaraju's Algorithm (Two DFS Passes + Transpose Graph):**
   - Pass 1: Run DFS on $G$ to sort vertices by finishing time on a stack.
   - Transpose: Build reverse graph $G^T$ ($\mathcal{O}(V + E)$ extra memory).
   - Pass 2: Pop vertices from stack and run DFS on $G^T$; each traversal finds one SCC.
2. **Iterative Tarjan's Algorithm (Single DFS Pass, $\mathcal{O}(V)$ Extra Space) — Optimal:**
   - Assigns each vertex $u$ a discovery timestamp `tin[u]` and a low-link value `low[u]` representing the smallest discovery timestamp reachable from $u$'s subtree via at most one back-edge to a node **currently on `tarjanStack`**:
     $$\text{low}[u] = \min\Big(\text{tin}[u], \; \min_{\substack{u \to v \text{ tree edge}}} \text{low}[v], \; \min_{\substack{u \to v \\ v \in \text{tarjanStack}}} \text{tin}[v]\Big)$$
   - **SCC Root Condition:** Whenever a vertex $u$ finishes exploring all its outgoing edges and satisfies:
     $$\text{low}[u] == \text{tin}[u]$$
     no vertex in $u$'s remaining `tarjanStack` subtree can escape above $u$! Popping `tarjanStack` down to $u$ yields a complete Strongly Connected Component!
   - **Why `onStack[v]` Matters:** Cross-edges pointing to vertices in *already popped* SCCs (not on `tarjanStack`) must be ignored so they do not corrupt `low[u]`.

### Iterative Tarjan's Trace (Example 1)
Input: `adj = [[1], [2], [0, 3], [4], [3, 5], []]`

| Action | Node `u` | `tin[u]` | `low[u]` After Updates | `tarjanStack` | Event |
| :--- | :---: | :---: | :---: | :--- | :--- |
| Enter `0 -> 1 -> 2` | `2` | `3` | `1` (back-edge `2 -> 0`) | `[0, 1, 2]` | Explores `3` next |
| Enter `3 -> 4 -> 5` | `5` | `6` | `6` | `[0, 1, 2, 3, 4, 5]` | `low[5]==tin[5]` $\to$ **Pop `{5}` (SCC #1)** |
| Finish `4` | `4` | `5` | `4` (back-edge `4 -> 3`) | `[0, 1, 2, 3, 4]` | Propagates `low[3] = min(4, 4) = 4` |
| Finish `3` | `3` | `4` | `4` | `[0, 1, 2, 3, 4]` | `low[3]==tin[3]` $\to$ **Pop `{4, 3}` (SCC #2)** |
| Finish `2 -> 1 -> 0` | `0` | `1` | `1` | `[0, 1, 2]` | `low[0]==tin[0]` $\to$ **Pop `{2, 1, 0}` (SCC #3)** |

Total SCCs = **`3`**.

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: countSCC(adj)"] --> B["Initialize tin=0[V], low=0[V], onStack=false[V], tarjanStack, sccCount=0"]
    B --> C["Loop start from 0 to V - 1"]
    C --> D{"tin[start] == 0?"}
    D -->|No| E["Continue to next start"]
    D -->|Yes| F["Push (start, childIdx=-1) onto iterative DFS stack"]
    F --> G{"DFS stack empty?"}
    G -->|Yes| E
    G -->|No| H["Peek (u, cIdx) on DFS stack"]
    H --> I{"cIdx == -1?"}
    I -->|Yes: Entry| J["tin[u]=low[u]=++timer; push u to tarjanStack; onStack[u]=true; cIdx=0"]
    I -->|No| K{"cIdx < len(adj[u])?"}
    K -->|Yes| L["v = adj[u][cIdx]; cIdx++"]
    L --> M{"tin[v] == 0?"}
    M -->|Yes: Tree edge| N["Push (v, -1) onto DFS stack"]
    M -->|No| O{"onStack[v] == true?"}
    O -->|Yes: Back-edge| P["low[u] = min(low[u], tin[v])"]
    O -->|No: Cross-edge| G
    P --> G
    N --> G
    J --> G
    K -->|No: Exiting u| Q{"low[u] == tin[u]?"}
    Q -->|Yes| R["sccCount++; pop tarjanStack until u (onStack=false)"]
    Q -->|No| S["Pop u from DFS stack"]
    R --> S
    S --> T{"DFS stack not empty?"}
    T -->|Yes| U["parent = top(DFS stack); low[parent] = min(low[parent], low[u])"]
    T -->|No| G
    U --> G
    E --> V{"More start < V?"}
    V -->|Yes| C
    V -->|No| W["Return sccCount"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive All-Pairs BFS Reachability | Kosaraju's Algorithm (2-Pass) | Iterative Tarjan's Algorithm (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Check `canReach(u, v) && canReach(v, u)` for all pairs | Reverse graph $G^T$ + finishing-time stack | Single DFS tracking `tin`, `low`, and `tarjanStack` |
| **Graph Passes** | $V$ full BFS runs | 2 DFS passes + 1 transpose build | **1 single DFS pass** |
| **Time Complexity** | $\mathcal{O}(V \cdot (V + E))$ | $\mathcal{O}(V + E)$ | **$\mathcal{O}(V + E)$** |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V + E)$ (transpose copy) | **$\mathcal{O}(V)$** (zero graph copies) |
| **Stack Overflow Risk** | None (if BFS) | High if recursive | **Zero** (Iterative DFS frame stack) |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Mutual Reachability ($\mathcal{O}(V \cdot (V + E))$ - TLE)
```text
function countSCCNaive(adj):
    V = len(adj)
    reach = matrix[V][V] initialized to false
    for s from 0 to V - 1:
        run BFS from s to mark reach[s][t] = true for all reachable t

    assigned = array[V] filled with false
    sccCount = 0
    for i from 0 to V - 1:
        if not assigned[i]:
            sccCount += 1
            for j from i to V - 1:
                if reach[i][j] and reach[j][i]:
                    assigned[j] = true
    return sccCount
```

### Method 2: Kosaraju's 2-Pass Algorithm ($\mathcal{O}(V + E)$ Time & Space)
```text
function countSCCKosaraju(adj):
    1. Run DFS on adj, pushing nodes onto stack after all children finish.
    2. Build transposed graph revAdj (reverse every edge u -> v into v -> u).
    3. Clear visited[]; pop node u from stack:
       if not visited[u]: sccCount++; run DFS(u) on revAdj.
    return sccCount
```

### Method 3: Iterative Tarjan's Algorithm (Optimal - Pro)
```text
function countSCC(adj):
    V = len(adj)
    tin = array[V] filled with 0
    low = array[V] filled with 0
    onStack = array[V] filled with false
    tarjanStack = [], dfsStack = []
    timer = 0, sccCount = 0

    for start from 0 to V - 1:
        if tin[start] != 0: continue
        dfsStack.push((start, -1))

        while dfsStack not empty:
            (u, cIdx) = dfsStack.top()
            if cIdx == -1: // First entry
                tin[u] = low[u] = ++timer
                tarjanStack.push(u); onStack[u] = true
                dfsStack.top().cIdx = 0
            else if cIdx < len(adj[u]): // Explore next neighbor
                nb = adj[u][cIdx]
                dfsStack.top().cIdx += 1
                if tin[nb] == 0:
                    dfsStack.push((nb, -1))
                else if onStack[nb]:
                    low[u] = min(low[u], tin[nb])
            else: // Finished all outgoing edges of u
                if low[u] == tin[u]:
                    sccCount += 1
                    repeat:
                        w = tarjanStack.pop(); onStack[w] = false
                    until w == u
                dfsStack.pop()
                if dfsStack not empty:
                    parent = dfsStack.top().u
                    low[parent] = min(low[parent], low[u])

    return sccCount
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Counts Strongly Connected Components using stack-safe Iterative Tarjan's Algorithm.
     *
     * @param adj Adjacency list of directed graph
     * @return Number of SCCs
     */
    public int countSCC(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        int[] tin = new int[v];
        int[] low = new int[v];
        boolean[] onStack = new boolean[v];
        int[] tarjanStack = new int[v];
        int tarjanTop = 0;

        int[] dfsNode = new int[v];
        int[] dfsEdge = new int[v];
        int timer = 0;
        int sccCount = 0;

        for (int start = 0; start < v; start++) {
            if (tin[start] != 0) {
                continue;
            }

            int sp = 0;
            dfsNode[sp] = start;
            dfsEdge[sp] = -1;
            sp++;

            while (sp > 0) {
                int top = sp - 1;
                int u = dfsNode[top];
                int cIdx = dfsEdge[top];

                if (cIdx == -1) {
                    tin[u] = low[u] = ++timer;
                    tarjanStack[tarjanTop++] = u;
                    onStack[u] = true;
                    dfsEdge[top] = 0;
                } else if (cIdx < adj.get(u).size()) {
                    int nb = adj.get(u).get(cIdx);
                    dfsEdge[top] = cIdx + 1;
                    if (tin[nb] == 0) {
                        dfsNode[sp] = nb;
                        dfsEdge[sp] = -1;
                        sp++;
                    } else if (onStack[nb]) {
                        if (tin[nb] < low[u]) {
                            low[u] = tin[nb];
                        }
                    }
                } else {
                    if (low[u] == tin[u]) {
                        sccCount++;
                        while (true) {
                            int w = tarjanStack[--tarjanTop];
                            onStack[w] = false;
                            if (w == u) break;
                        }
                    }
                    sp--;
                    if (sp > 0) {
                        int parent = dfsNode[sp - 1];
                        if (low[u] < low[parent]) {
                            low[parent] = low[u];
                        }
                    }
                }
            }
        }

        return sccCount;
    }
}
```

---

### Python3

```python
class Solution:
    def countSCC(self, adj):
        """
        Counts Strongly Connected Components using stack-safe Iterative Tarjan's Algorithm.
        """
        v = len(adj)
        tin = [0] * v
        low = [0] * v
        on_stack = [False] * v
        tarjan_stack = []

        dfs_node = [0] * v
        dfs_edge = [0] * v
        timer = 0
        scc_count = 0

        for start in range(v):
            if tin[start] != 0:
                continue

            sp = 0
            dfs_node[sp] = start
            dfs_edge[sp] = -1
            sp += 1

            while sp > 0:
                top = sp - 1
                u = dfs_node[top]
                c_idx = dfs_edge[top]

                if c_idx == -1:
                    timer += 1
                    tin[u] = low[u] = timer
                    tarjan_stack.append(u)
                    on_stack[u] = True
                    dfs_edge[top] = 0
                elif c_idx < len(adj[u]):
                    nb = adj[u][c_idx]
                    dfs_edge[top] = c_idx + 1
                    if tin[nb] == 0:
                        dfs_node[sp] = nb
                        dfs_edge[sp] = -1
                        sp += 1
                    elif on_stack[nb]:
                        if tin[nb] < low[u]:
                            low[u] = tin[nb]
                else:
                    if low[u] == tin[u]:
                        scc_count += 1
                        while True:
                            w = tarjan_stack.pop()
                            on_stack[w] = False
                            if w == u:
                                break
                    sp -= 1
                    if sp > 0:
                        parent = dfs_node[sp - 1]
                        if low[u] < low[parent]:
                            low[parent] = low[u]

        return scc_count
```

---

### C++ (17)

```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
  public:
    /**
     * @brief Counts SCCs in a single pass via stack-safe Iterative Tarjan's Algorithm.
     * @param adj Adjacency list of directed graph
     * @return Number of Strongly Connected Components
     */
    int countSCC(vector<vector<int>>& adj) {
        const int v = static_cast<int>(adj.size());
        vector<int> tin(v, 0), low(v, 0);
        vector<char> onStack(v, 0);
        vector<int> tarjanStack;
        tarjanStack.reserve(v);

        vector<int> dfsNode(v), dfsEdge(v);
        int timer = 0;
        int sccCount = 0;

        for (int start = 0; start < v; ++start) {
            if (tin[start] != 0) {
                continue;
            }

            int sp = 0;
            dfsNode[sp] = start;
            dfsEdge[sp] = -1;
            sp++;

            while (sp > 0) {
                int top = sp - 1;
                int u = dfsNode[top];
                int cIdx = dfsEdge[top];

                if (cIdx == -1) {
                    tin[u] = low[u] = ++timer;
                    tarjanStack.push_back(u);
                    onStack[u] = 1;
                    dfsEdge[top] = 0;
                } else if (cIdx < static_cast<int>(adj[u].size())) {
                    int nb = adj[u][cIdx];
                    dfsEdge[top] = cIdx + 1;
                    if (tin[nb] == 0) {
                        dfsNode[sp] = nb;
                        dfsEdge[sp] = -1;
                        sp++;
                    } else if (onStack[nb]) {
                        low[u] = min(low[u], tin[nb]);
                    }
                } else {
                    if (low[u] == tin[u]) {
                        sccCount++;
                        while (true) {
                            int w = tarjanStack.back();
                            tarjanStack.pop_back();
                            onStack[w] = 0;
                            if (w == u) break;
                        }
                    }
                    sp--;
                    if (sp > 0) {
                        int parent = dfsNode[sp - 1];
                        low[parent] = min(low[parent], low[u]);
                    }
                }
            }
        }

        return sccCount;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int countSCC(List<List<int>> adj) {
        int v = adj.Count;
        int[] tin = new int[v];
        int[] low = new int[v];
        bool[] onStack = new bool[v];
        int[] tarjanStack = new int[v];
        int tarjanTop = 0;

        int[] dfsNode = new int[v];
        int[] dfsEdge = new int[v];
        int timer = 0;
        int sccCount = 0;

        for (int start = 0; start < v; start++) {
            if (tin[start] != 0) {
                continue;
            }

            int sp = 0;
            dfsNode[sp] = start;
            dfsEdge[sp] = -1;
            sp++;

            while (sp > 0) {
                int top = sp - 1;
                int u = dfsNode[top];
                int cIdx = dfsEdge[top];

                if (cIdx == -1) {
                    tin[u] = low[u] = ++timer;
                    tarjanStack[tarjanTop++] = u;
                    onStack[u] = true;
                    dfsEdge[top] = 0;
                } else if (cIdx < adj[u].Count) {
                    int nb = adj[u][cIdx];
                    dfsEdge[top] = cIdx + 1;
                    if (tin[nb] == 0) {
                        dfsNode[sp] = nb;
                        dfsEdge[sp] = -1;
                        sp++;
                    } else if (onStack[nb]) {
                        if (tin[nb] < low[u]) {
                            low[u] = tin[nb];
                        }
                    }
                } else {
                    if (low[u] == tin[u]) {
                        sccCount++;
                        while (true) {
                            int w = tarjanStack[--tarjanTop];
                            onStack[w] = false;
                            if (w == u) break;
                        }
                    }
                    sp--;
                    if (sp > 0) {
                        int parent = dfsNode[sp - 1];
                        if (low[u] < low[parent]) {
                            low[parent] = low[u];
                        }
                    }
                }
            }
        }

        return sccCount;
    }
}
```

---

### Javascript (Node v22)

```javascript
class Solution {
    countSCC(adj) {
        const v = adj.length;
        const tin = new Int32Array(v);
        const low = new Int32Array(v);
        const onStack = new Uint8Array(v);
        const tarjanStack = new Int32Array(v);
        let tarjanTop = 0;

        const dfsNode = new Int32Array(v);
        const dfsEdge = new Int32Array(v);
        let timer = 0;
        let sccCount = 0;

        for (let start = 0; start < v; start++) {
            if (tin[start] !== 0) {
                continue;
            }

            let sp = 0;
            dfsNode[sp] = start;
            dfsEdge[sp] = -1;
            sp++;

            while (sp > 0) {
                const top = sp - 1;
                const u = dfsNode[top];
                const cIdx = dfsEdge[top];

                if (cIdx === -1) {
                    tin[u] = low[u] = ++timer;
                    tarjanStack[tarjanTop++] = u;
                    onStack[u] = 1;
                    dfsEdge[top] = 0;
                } else if (cIdx < adj[u].length) {
                    const nb = adj[u][cIdx];
                    dfsEdge[top] = cIdx + 1;
                    if (tin[nb] === 0) {
                        dfsNode[sp] = nb;
                        dfsEdge[sp] = -1;
                        sp++;
                    } else if (onStack[nb]) {
                        if (tin[nb] < low[u]) {
                            low[u] = tin[nb];
                        }
                    }
                } else {
                    if (low[u] === tin[u]) {
                        sccCount++;
                        while (true) {
                            const w = tarjanStack[--tarjanTop];
                            onStack[w] = 0;
                            if (w === u) break;
                        }
                    }
                    sp--;
                    if (sp > 0) {
                        const parent = dfsNode[sp - 1];
                        if (low[u] < low[parent]) {
                            low[parent] = low[u];
                        }
                    }
                }
            }
        }

        return sccCount;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- Every vertex $u \in [0, V - 1]$ is discovered once, pushed once to `tarjanStack`, popped once from `tarjanStack`, and popped once from `dfsNode`.
- Every directed edge $(u, v) \in E$ is scanned once in the DFS edge loop.
- **Total Time Complexity:** $\mathcal{O}(V + E)$, strictly linear in a **single pass** (half the work of Kosaraju's 2-pass algorithm).

### Space Complexity
- Primitive arrays `tin`, `low`, `onStack`, `tarjanStack`, `dfsNode`, `dfsEdge` of size $V$:
- **Total Auxiliary Space:** $\mathcal{O}(V)$ (unlike Kosaraju's $\mathcal{O}(V + E)$ transpose graph), consuming $< 2.5\text{ MB}$ for $V = 10^5$.

---

## 10. Edge Cases & Defensive Engineering

1. **Cross-Edge to Already Completed SCC:**
   - Checking `else if (onStack[nb])` ensures edges leading into earlier popped SCCs do not lower `low[u]`, preserving exact component boundaries.
2. **Deep Linear Directed Chain ($V = 10^5$):**
   - Iterative DFS frame arrays prevent `StackOverflowError` / `RecursionError` completely.
3. **Self-Loops and 2-Cycles:**
   - A single vertex with a self-loop `[[0]]` produces `1` SCC; mutual edges `0 <-> 1` merge into `1` SCC.
4. **Pure DAG ($E$ acyclic):**
   - Every vertex satisfies `low[u] == tin[u]`, popping $V$ individual SCCs of size 1 $\implies$ returns $V$.

---

## 11. Testing & Validation Matrix

| Test Case | Graph (`adj`) | Expected | Verification Angle |
| :---: | :--- | :---: | :--- |
| **Ex 1** | `[[1], [2], [0, 3], [4], [3, 5], []]` | `3` | 3-cycle + 2-cycle + sink node |
| **Ex 2** | `[[1], [2], [0]]` | `1` | Single global SCC |
| **DAG** | `[[1, 2], [3], [3], []]` | `4` | Acyclic graph: every vertex is its own SCC |
| **Self-Loop** | `[[0]]` | `1` | Single node with self-edge |
| **Disconnected** | `[[1], [0], [3], [2]]` | `2` | Two isolated 2-cycles |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Single-Pass SCC $\implies$ Tarjan's Algorithm:** Tarjan finds all SCCs in a single DFS without allocating a reversed transpose graph ($\mathcal{O}(V)$ space vs. Kosaraju's $\mathcal{O}(V + E)$).
- **The `onStack` Guard Is Non-Negotiable:** Only update `low[u] = min(low[u], tin[v])` when `v` is currently on `tarjanStack`—never for vertices in previously finished SCCs.
- **Iterative Tarjan's Eliminates Stack Limits:** Using explicit `dfsNode`/`dfsEdge` arrays guarantees safety up to $V = 10^5$ across Python, Java, C#, and JS.
