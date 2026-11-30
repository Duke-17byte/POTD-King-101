# GeeksforGeeks Problem of the Day: Count Paths Between Two Vertices

- **Problem Link:** [GeeksforGeeks - Count Paths Between Two Vertices](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Directed Acyclic Graph (DAG), Depth-First Search (DFS), Dynamic Programming, Memoization, Topological Sorting
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Adobe, Cisco, Morgan Stanley)

---

## 1. Problem Statement

Given a **Directed Acyclic Graph (DAG)** with $V$ vertices numbered from $0$ to $V - 1$ represented as an adjacency list `adj`, where `adj[i]` contains a list of all vertices directly reachable from vertex $i$.

You are also given two vertices:
1. Source vertex: `u`
2. Destination vertex: `v`

Find the **total number of distinct paths** that start at vertex $u$ and terminate at vertex $v$.

Since the total number of paths can grow exponentially, return the result **modulo $10^9 + 7$** ($1\,000\,000\,007$).

### Mathematical Formulation
Let the graph be a Directed Acyclic Graph $G = (V, E)$.

A directed path from vertex $u$ to vertex $v$ is a sequence of vertices:
$$P = \langle w_0, w_1, w_2, \dots, w_k \rangle$$
such that:
1. $w_0 = u$ (source vertex)
2. $w_k = v$ (destination vertex)
3. $(w_i, w_{i+1}) \in E$ for all $0 \le i < k$ (every adjacent pair is a directed edge in $G$)

Two paths are considered distinct if their sequences of vertices differ at one or more positions. We want to compute:
$$N(u, v) = \left| \{ P \mid P \text{ is a valid path from } u \text{ to } v \text{ in } G \} \right| \pmod{10^9 + 7}$$

If $u = v$, the trivial walk of length 0 counts as $1$ path.
If $v$ is unreachable from $u$, $N(u, v) = 0$.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `adj = [[1, 2, 3], [3], [3], []], u = 0, v = 3`
- **Output:** `3`
- **Explanation:**
  - Vertices: $V = 4$ $\{0, 1, 2, 3\}$.
  - Outgoing edges from $0$: $0 \to 1$, $0 \to 2$, $0 \to 3$.
  - Outgoing edges from $1$: $1 \to 3$.
  - Outgoing edges from $2$: $2 \to 3$.
  - Outgoing edges from $3$: None (terminal sink).
  - All valid distinct paths from $0$ to $3$:
    1. $0 \to 3$
    2. $0 \to 1 \to 3$
    3. $0 \to 2 \to 3$
  - Total paths $= 3$.

#### Graph Topology Visualization:
```
         (1)
        ↗   ↘
      /       \
    (0) ─────► (3)
      \       /
        ↘   ↗
         (2)

Path 1: 0 -> 3
Path 2: 0 -> 1 -> 3
Path 3: 0 -> 2 -> 3
Total Distinct Paths: 3
```

---

### Example 2 (Diamond Overlap)
- **Input:** `adj = [[1, 2], [3], [3], [4], []], u = 0, v = 4`
- **Output:** `2`
- **Explanation:**
  - Paths from $0$ to $4$:
    1. $0 \to 1 \to 3 \to 4$
    2. $0 \to 2 \to 3 \to 4$
  - Notice that from node $3$, both paths share the identical subpath $3 \to 4$.
  - Total paths $= 2$.

```
       (1)
      ↗   ↘
    (0)     (3) ──► (4)
      ↘   ↗
       (2)
```

---

### Example 3 (Unreachable Destination)
- **Input:** `adj = [[1], [], [3], []], u = 0, v = 3`
- **Output:** `0`
- **Explanation:**
  - Starting from $0$, the only reachable node is $1$.
  - From $1$, there are no outgoing edges.
  - Node $3$ cannot be reached from node $0 \implies$ Total paths $= 0$.

---

### Example 4 (Trivial Case: $u = v$)
- **Input:** `adj = [[1], []], u = 0, v = 0`
- **Output:** `1`
- **Explanation:**
  - Source equals destination.
  - Exactly 1 path exists (the trivial single-node path $\langle 0 \rangle$) $\implies 1$.

---

## 3. Constraints & Scale Analysis

| Parameter | Constraint Range | Algorithmic Impact & Complexity Budget |
| :--- | :--- | :--- |
| **Vertices ($V = |adj|$)** | $1 \le V \le 10^5$ | Linear graph traversals $\mathcal{O}(V + E)$ run in $< 30\text{ ms}$. |
| **Edges ($E$)** | $0 \le E \le 2 \times 10^5$ | Adjacency list contains at most $2 \times 10^5$ directed edges. |
| **Source & Destination ($u, v$)** | $0 \le u, v < V$ | Guaranteed valid vertex indices within $[0, V - 1]$. |
| **Graph Property** | Directed Acyclic Graph (DAG) | No cycles exist. Optimal substructure allows memoization and topological DP. |
| **Path Count Range** | Can grow up to $2^V$ | Intermediate sums must strictly apply modulo $10^9 + 7$. |

---

## 4. Key Insights & Dynamic Programming Formulation

### The Optimal Substructure
Because the graph is a **Directed Acyclic Graph (DAG)**, it exhibits optimal substructure with overlapping subproblems.

Let $\text{paths}(curr)$ denote the number of distinct directed paths from vertex $curr$ to target $v$:
$$\text{paths}(curr) = \begin{cases} 1 & \text{if } curr = v \\ \sum_{next \in adj[curr]} \text{paths}(next) \pmod{10^9 + 7} & \text{if } curr \neq v \end{cases}$$

### Why Naive DFS Fails (Exponential $\mathcal{O}(2^V)$)
Without memoization, if multiple upstream paths merge into a common intermediate node $w$, the subtree rooted at $w$ is recomputed independently along every incoming branch:
- For a dense diamond DAG with $k$ stages, the number of recursive calls is $2^k$.
- For $V = 10^5$, naive DFS causes an immediate **Time Limit Exceeded (TLE)**.

### Memoization to the Rescue ($\mathcal{O}(V + E)$)
By allocating a memoization table `memo[V]` initialized to `-1`:
1. When visiting node $curr$, if `memo[curr] != -1`, return the cached answer in $\mathcal{O}(1)$ time.
2. If $curr == v$, return $1$.
3. Otherwise, recursively sum the paths of all outgoing neighbors modulo $10^9 + 7$, save to `memo[curr]`, and return.
4. Each vertex is computed at most once, and each directed edge is traversed at most once.

```
                   RECURSIVE CALL TREE WITH MEMOIZATION
                   
                               dfs(0)
                              /  |  \
                             /   |   \
                         dfs(1) dfs(2) dfs(3)
                           |      |      └── Base case: returns 1
                         dfs(3) dfs(3)
                           ▲      ▲
                           │      └─ Cache Hit! Returns 1 in O(1)
                           └─ Base case: returns 1
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A[Start: countPaths adj, u, v] --> B[Initialize memo array of size V with -1]
    B --> C[Call dfs u, v, adj, memo]
    C --> D{curr == v?}
    D -->|Yes: Target reached| E[Return 1]
    D -->|No| F{memo curr != -1?}
    F -->|Yes: Already computed| G[Return memo curr]
    F -->|No: First visit| H[Initialize totalPaths = 0]
    H --> I[Iterate through each neighbor in adj curr]
    I --> J[totalPaths = totalPaths + dfs neighbor, v % MOD]
    J --> K{More neighbors?}
    K -->|Yes| I
    K -->|No| L[memo curr = totalPaths]
    L --> M[Return totalPaths]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive DFS (Backtracking) | DFS with Memoization (Pro) | Topological Sort DP (Iterative) |
| :--- | :--- | :--- | :--- |
| **Strategy** | Exhaustive path enumeration | Top-Down Dynamic Programming | Bottom-Up Kahn's Topological DP |
| **Time Complexity** | $\mathcal{O}(2^V)$ (Exponential) | $\mathcal{O}(V + E)$ (Linear) | $\mathcal{O}(V + E)$ (Linear) |
| **Space Complexity** | $\mathcal{O}(V)$ call stack | $\mathcal{O}(V)$ memo + recursion stack | $\mathcal{O}(V)$ in-degree + DP array |
| **Cycle Handling** | Requires visited tracking | Requires DAG | Requires DAG |
| **Worst-Case Runtime** | TLE ($> 2000\text{ ms}$) | $< 25\text{ ms}$ | $< 25\text{ ms}$ |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive DFS (Exponential / TLE)
```text
function countPathsNaive(adj, u, v):
    if u == v:
        return 1
        
    totalPaths = 0
    for neighbor in adj[u]:
        totalPaths = (totalPaths + countPathsNaive(adj, neighbor, v)) % 1000000007
        
    return totalPaths
```

### Method 2: DFS with Memoization (Optimal - Pro)
```text
MOD = 1000000007

function dfs(curr, v, adj, memo):
    if curr == v:
        return 1
        
    if memo[curr] != -1:
        return memo[curr]
        
    totalPaths = 0
    for neighbor in adj[curr]:
        totalPaths = (totalPaths + dfs(neighbor, v, adj, memo)) % MOD
        
    memo[curr] = totalPaths
    return totalPaths

function countPaths(adj, u, v):
    V = len(adj)
    memo = array of size V filled with -1
    return dfs(u, v, adj, memo)
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    private static final int MOD = 1_000_000_007;

    /**
     * Recursively counts paths from curr to destination v with memoization.
     */
    private int dfs(int curr, int v, ArrayList<ArrayList<Integer>> adj, int[] memo) {
        // Base case: destination vertex reached
        if (curr == v) {
            return 1;
        }

        // Return cached result if already computed
        if (memo[curr] != -1) {
            return memo[curr];
        }

        long totalPaths = 0;
        for (int neighbor : adj.get(curr)) {
            totalPaths = (totalPaths + dfs(neighbor, v, adj, memo)) % MOD;
        }

        return memo[curr] = (int) totalPaths;
    }

    /**
     * Computes the total number of distinct paths from u to v in a DAG modulo 10^9 + 7.
     * 
     * @param adj Adjacency list representation of the directed graph
     * @param u   Source vertex
     * @param v   Destination vertex
     * @return    Total paths modulo 10^9 + 7
     */
    public int countPaths(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        int n = adj.size();
        int[] memo = new int[n];
        Arrays.fill(memo, -1);

        return dfs(u, v, adj, memo);
    }
}
```

---

### Python3

```python
import sys

# Increase recursion depth for deep linear DAGs
sys.setrecursionlimit(200000)

class Solution:
    def countPaths(self, adj: list[list[int]], u: int, v: int) -> int:
        """
        Computes the number of paths from u to v in a DAG using DFS + Memoization.
        """
        MOD = 1_000_000_007
        n = len(adj)
        memo = [-1] * n

        def dfs(curr: int) -> int:
            if curr == v:
                return 1
            if memo[curr] != -1:
                return memo[curr]

            total_paths = 0
            for neighbor in adj[curr]:
                total_paths = (total_paths + dfs(neighbor)) % MOD

            memo[curr] = total_paths
            return total_paths

        return dfs(u)
```

---

### C++ (17)

```cpp
#include <vector>

using namespace std;

class Solution {
  private:
    static constexpr int MOD = 1'000'000'007;

    long long dfs(int curr, int v, const vector<vector<int>> &adj, vector<int> &memo) {
        // Base case: destination reached
        if (curr == v) {
            return 1;
        }

        // Return cached path count if already evaluated
        if (memo[curr] != -1) {
            return memo[curr];
        }

        long long totalPaths = 0;
        for (int neighbor : adj[curr]) {
            totalPaths = (totalPaths + dfs(neighbor, v, adj, memo)) % MOD;
        }

        return memo[curr] = totalPaths;
    }

  public:
    /**
     * @brief Computes total directed paths from u to v modulo 10^9 + 7.
     * @param adj Adjacency list of the DAG
     * @param u Source vertex
     * @param v Destination vertex
     * @return Number of paths modulo 10^9 + 7
     */
    int countPaths(vector<vector<int>> &adj, int u, int v) {
        const int n = static_cast<int>(adj.size());
        vector<int> memo(n, -1);
        return dfs(u, v, adj, memo);
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    private const int MOD = 1000000007;

    private int Dfs(int curr, int v, List<List<int>> adj, int[] memo) {
        if (curr == v) {
            return 1;
        }

        if (memo[curr] != -1) {
            return memo[curr];
        }

        long totalPaths = 0;
        foreach (int neighbor in adj[curr]) {
            totalPaths = (totalPaths + Dfs(neighbor, v, adj, memo)) % MOD;
        }

        return memo[curr] = (int)totalPaths;
    }

    /// <summary>
    /// Computes total distinct paths from u to v in a DAG modulo 10^9 + 7.
    /// </summary>
    public int countPaths(List<List<int>> adj, int u, int v) {
        int n = adj.Count;
        int[] memo = new int[n];
        for (int i = 0; i < n; i++) {
            memo[i] = -1;
        }

        return Dfs(u, v, adj, memo);
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @param {number} u
 * @param {number} v
 * @return {number}
 */
class Solution {
    countPaths(adj, u, v) {
        const MOD = 1000000007;
        const n = adj.length;
        const memo = new Int32Array(n).fill(-1);

        function dfs(curr) {
            if (curr === v) {
                return 1;
            }

            if (memo[curr] !== -1) {
                return memo[curr];
            }

            let totalPaths = 0;
            const neighbors = adj[curr];
            const len = neighbors.length;

            for (let i = 0; i < len; i++) {
                totalPaths = (totalPaths + dfs(neighbors[i])) % MOD;
            }

            memo[curr] = totalPaths;
            return totalPaths;
        }

        return dfs(u);
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **State Space:** There are $V$ vertices in the graph, so the recursive function `dfs(curr)` is invoked and solved at most once per vertex.
- **Transition Cost:** For each vertex $curr$, we iterate over all its outgoing edges in `adj[curr]`. Summing this over all visited vertices yields:
  $$\sum_{w \in V} \text{out\_deg}(w) \le E$$
- **Total Time Complexity:** $\mathcal{O}(V + E)$, linear in the size of the graph, completing in $< 25\text{ ms}$ for $V, E \le 2 \times 10^5$.

### Space Complexity
- **Memoization Array (`memo`):** Requires $\mathcal{O}(V)$ memory ($V \times 4\text{ bytes} \approx 400\text{ KB}$).
- **Recursion Call Stack:** In the worst-case DAG (a single directed line $0 \to 1 \to \dots \to V-1$), the call stack depth is $\mathcal{O}(V)$.
- **Total Space Complexity:** $\mathcal{O}(V)$, strictly within competitive programming memory limits.

---

## 10. Edge Cases & Defensive Engineering

1. **$u = v$ (Source equals Destination):**
   - Base case `curr == v` returns `1` immediately without any recursion or edge traversals.
2. **Disconnected / Unreachable Target ($v$ is not reachable from $u$):**
   - The DFS explores the reachable subgraph and finds no path terminating in $v$, correctly returning `0`.
3. **Sink Nodes with No Outgoing Edges (`adj[curr]` is empty):**
   - The neighbor loop runs $0$ times, summing to $0$, setting `memo[curr] = 0`. Handled automatically.
4. **Modulo Overflow Prevention:**
   - Accumulations use 64-bit integer types (`long` in Java/C#/C++) before taking `% MOD`, preventing 32-bit signed overflow when adding two numbers near $10^9$.
5. **Deep Linear DAGs:**
   - For runtimes with shallow default recursion limits (Python), `sys.setrecursionlimit(200000)` ensures no recursion depth crash occurs on long linear chains.

---

## 11. Testing & Validation Matrix

| Test Case | `adj` | `u` | `v` | Expected | Key Verification Angle |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Ex 1** | `[[1, 2, 3], [3], [3], []]` | `0` | `3` | `3` | Multi-branch convergence into single sink |
| **Ex 2** | `[[1, 2], [3], [3], [4], []]` | `0` | `4` | `2` | Diamond graph with shared suffix path |
| **Ex 3** | `[[1], [], [3], []]` | `0` | `3` | `0` | Destination disconnected from source |
| **Ex 4** | `[[1], []]` | `0` | `0` | `1` | Source identical to destination ($u = v$) |
| **Ex 5** | Complete DAG on 5 nodes ($0 \to \text{all } j > i$) | `0` | `4` | `8` | $2^{5-2} = 8$ exponentially branching paths |
| **Scale** | $10^5$ linear nodes | `0` | $10^5-1$ | `1` | Deep recursion stack validation |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **DAG Path Counting $\implies$ Dynamic Programming:** Whenever asked to count paths in a Directed Acyclic Graph, it is an optimal substructure DP problem: $\text{paths}(curr) = \sum \text{paths}(next)$.
- **Memoization Converts $\mathcal{O}(2^V)$ to $\mathcal{O}(V + E)$:** Caching the subproblem answers transforms exponential backtracking into a single linear pass over vertices and edges.
- **Topological Invariant:** Because the graph is acyclic, a topological ordering exists, guaranteeing that the recursive calls never enter infinite cycles.
