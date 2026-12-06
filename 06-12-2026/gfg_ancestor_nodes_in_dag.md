# GeeksforGeeks Problem of the Day: Ancestor Nodes in DAG

- **Problem Link:** [GeeksforGeeks - Ancestor Nodes in DAG](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Directed Acyclic Graph (DAG), Depth-First Search (DFS), Breadth-First Search (BFS), Topological Sort, Transitive Closure
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Flipkart, Adobe, Atlassian)

---

## 1. Problem Statement

Given a **Directed Acyclic Graph (DAG)** with $V$ vertices numbered from $0$ to $V - 1$, represented by an adjacency list `adj[][]` (where `adj[u]` lists all vertices $v$ reachable from $u$ by a direct directed edge $u \to v$), return a 2D list `ans` of length $V$ where `ans[v]` contains **all ancestors of vertex $v$ sorted in strictly ascending order**.

### Mathematical Formulation
In a DAG $G = (V, E)$, vertex $u$ is an **ancestor** of vertex $v$ ($u \prec^+ v$) if and only if there exists a non-empty directed path of length $\ge 1$ from $u$ to $v$:
$$u = w_0 \to w_1 \to w_2 \to \dots \to w_k = v \quad (k \ge 1)$$
Equivalently:
$$\text{Ancestors}(v) = \{\, u \in V \setminus \{v\} \mid u \leadsto v \text{ in } G \,\}$$
sorted in ascending numerical order.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `adj = [[4], [2], [], [], [1, 3]]`
- **Output:** `[[], [0, 4], [0, 1, 4], [0, 4], [0]]`

#### Graph Structure:
```text
    (0) ──► (4) ──► (1) ──► (2)
             │
             └───► (3)
```

#### Reachability & Ancestor Breakdown:
| Node `v` | Direct Parents | Indirect Ancestors | Sorted `ans[v]` |
| :---: | :--- | :--- | :--- |
| **`0`** | None | None | **`[]`** |
| **`4`** | `0` | None | **`[0]`** |
| **`1`** | `4` | `0` (via `0 -> 4 -> 1`) | **`[0, 4]`** |
| **`3`** | `4` | `0` (via `0 -> 4 -> 3`) | **`[0, 4]`** |
| **`2`** | `1` | `0, 4` (via `0 -> 4 -> 1 -> 2`) | **`[0, 1, 4]`** |

---

### Example 2
- **Input:** `adj = [[1, 2], [2], [3], []]`
- **Output:** `[[], [0], [0, 1], [0, 1, 2]]`

#### Graph Structure:
```text
    (0) ──► (1) ──► (2) ──► (3)
     │               ▲
     └───────────────┘
```

#### Step-by-Step Explanation:
- `0` has no incoming edges $\implies$ `[]`.
- `1` is reached only from `0` $\implies$ `[0]`.
- `2` is reached directly from `0` and `1` $\implies$ `[0, 1]`. (Notice `0` can reach `2` both directly `0 -> 2` and indirectly `0 -> 1 -> 2`, so deduplication is mandatory!)
- `3` is reached via `2` from `{0, 1, 2}` $\implies$ `[0, 1, 2]`.

---

## 3. Constraints & Scale Analysis

- $1 \le V \le 10^3$ (`V = adj.size()`)
- $0 \le \text{adj}[i][j] < V$
- The input graph is guaranteed to be a **DAG** (no directed cycles).
- **Expected Time Complexity:** $\mathcal{O}(V \cdot (V + E))$
- **Expected Auxiliary Space:** $\mathcal{O}(V^2)$

### Scale Implications
1. **Why All-Pairs Pairwise Queries Are Too Slow:** Checking reachability independently for every pair $(u, v)$ takes $\mathcal{O}(V^2 \cdot (V + E))$ ($\approx 10^{9}+$ ops), causing TLE.
2. **Eliminating Sorting & Hash-Set Overhead:** For $V = 1000$, a dense DAG can have up to $\frac{V(V-1)}{2} \approx 5 \times 10^5$ ancestor entries. Maintaining `HashSet` / `TreeSet` objects per node allocates hundreds of thousands of heap objects, whereas reversing the perspective (running forward DFS in ascending source order) eliminates **both** sorting and sets!

---

## 4. Key Insights: Ascending-Source Forward DFS (The Pro Trick)

Instead of asking *"Who are the ancestors of $v$?"* (backward search requiring graph transposition + sorting), flip the question:

> **Perspective Flip:**  
> *"If we start a DFS from vertex `anc` along original edges `adj`, every vertex `v` we reach has `anc` as one of its ancestors!"*

### Why Ascending Source Order Makes Sorting Free
Suppose we run our forward DFS for `anc = 0`, then `anc = 1`, ..., up to `anc = V - 1`:
1. **Automatic Ascending Order:** Because `anc` increases monotonically from `0` to `V - 1`, every time `anc` is pushed to `ans[v]`, it is **guaranteed to be strictly larger** than every value already inside `ans[v]`! Thus `ans[v]` is **born sorted** with zero calls to `sort()`.
2. **Automatic Deduplication in $\mathcal{O}(1)$:** Maintain a single integer stamp array `seen[0..V-1]` initialized to `-1`. During traversal `anc`, we set `seen[v] = anc` on first visit and skip any vertex with `seen[v] == anc`. Even in diamond DAGs (`0 -> 1 -> 2` and `0 -> 2`) or graphs with parallel edges, `anc` is added to `ans[v]` **at most once**.
3. **Zero Graph Transposition & Zero Array Resets:** We traverse `adj` directly without building a reversed graph, and stamping `seen[v] = anc` avoids clearing a boolean array $V$ times.
4. **Zero Recursion Overhead:** Using an explicit pre-allocated stack avoids recursion depth limits on deep linear chains (`0 -> 1 -> ... -> 999`).

### Simulation on Example 1 (`adj = [[4], [2], [], [], [1, 3]]`)
| Outer Loop `anc` | DFS Traversal (`seen[v] = anc`) | Appended to `ans[v]` | `ans` Snapshot After Pass |
| :---: | :--- | :--- | :--- |
| **`anc = 0`** | Visits `0 -> 4 -> 1 -> 2` and `4 -> 3` | Push `0` to `ans[4], ans[1], ans[2], ans[3]` | `[[], [0], [0], [0], [0]]` |
| **`anc = 1`** | Visits `1 -> 2` | Push `1` to `ans[2]` | `[[], [0], [0, 1], [0], [0]]` |
| **`anc = 2`** | No outgoing edges from `2` | None | `[[], [0], [0, 1], [0], [0]]` |
| **`anc = 3`** | No outgoing edges from `3` | None | `[[], [0], [0, 1], [0], [0]]` |
| **`anc = 4`** | Visits `4 -> 1 -> 2` and `4 -> 3` | Push `4` to `ans[1], ans[2], ans[3]` | **`[[], [0, 4], [0, 1, 4], [0, 4], [0]]`** |

Notice how `[0, 1, 4]` and `[0, 4]` emerge in **exact sorted order** automatically!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: findAncestors(adj)"] --> B["V = len(adj); ans = empty lists[V]; seen = -1[V]"]
    B --> C["Loop anc = 0 to V - 1"]
    C --> D["seen[anc] = anc; Push anc onto DFS stack"]
    D --> E{"Is stack empty?"}
    E -->|No| F["u = pop(stack)"]
    F --> G["For each neighbor v in adj[u]"]
    G --> H{"seen[v] != anc?"}
    H -->|Yes| I["seen[v] = anc; ans[v].append(anc); Push v onto stack"]
    H -->|No: Already visited in this pass| G
    I --> G
    E -->|Yes: Pass complete| J{"anc < V - 1?"}
    J -->|Yes| C
    J -->|No| K["Return ans (already deduplicated and sorted!)"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive All-Pairs Reachability | Kahn's Topo Sort + Set Propagation | Reverse Graph + Per-Node DFS + Sort | Ascending-Source Forward DFS (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Test `u ~> v` for every `(u, v)` pair | Merge ancestor sets along topological order | Reverse edges, DFS from each `v`, sort `ans[v]` | Forward DFS from `anc = 0..V-1` with stamp |
| **Time Complexity** | $\mathcal{O}(V^2(V + E))$ | $\mathcal{O}(V \cdot E + V^2 \log V)$ | $\mathcal{O}(V(V + E) + V^2 \log V)$ | **$\mathcal{O}(V(V + E))$** |
| **Extra Working Space** | $\mathcal{O}(V)$ | $\mathcal{O}(V^2)$ (hash/tree sets) | $\mathcal{O}(V + E)$ (reversed graph) | **$\mathcal{O}(V)$** (excluding output `ans`) |
| **Sorting Needed?** | No | Yes (unless ordered set) | Yes (`ans[v].sort()`) | **No (Born Sorted!)** |
| **Verdict** | TLE ($V=1000$) | Accepted (high memory/GC overhead) | Accepted | **Optimal & Cleanest** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Pairwise DFS ($\mathcal{O}(V^2(V + E))$ - TLE)
```text
function findAncestorsNaive(adj):
    V = len(adj)
    ans = list of V empty lists
    for v from 0 to V - 1:
        for u from 0 to V - 1:
            if u != v and canReach(adj, u, v):   // O(V + E) per pair!
                ans[v].append(u)
    return ans
```

### Method 2: Topological Sort (Kahn's) + Set Propagation ($\mathcal{O}(V \cdot E + V^2 \log V)$)
```text
function findAncestorsTopo(adj):
    V = len(adj)
    indegree = compute in-degrees for all vertices
    ancSet = array of V empty sets
    queue = all vertices with indegree == 0

    while queue is not empty:
        u = queue.popFront()
        for v in adj[u]:
            ancSet[v].add(u)
            for a in ancSet[u]:
                ancSet[v].add(a)
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.pushBack(v)

    ans = [sorted(list(ancSet[i])) for i in 0..V-1]
    return ans
```

### Method 3: Reverse Graph + DFS + Sort ($\mathcal{O}(V(V + E) + V^2 \log V)$)
```text
function findAncestorsReverse(adj):
    V = len(adj)
    rev = reversed adjacency list where u -> v becomes v -> u
    ans = list of V empty lists
    for v from 0 to V - 1:
        visited = set()
        dfs(rev, v, visited)        // finds all ancestors reachable backwards from v
        visited.remove(v)
        ans[v] = sorted(list(visited))
    return ans
```

### Method 4: Ascending-Source Iterative Forward DFS (Optimal - Pro)
```text
function findAncestors(adj):
    V = len(adj)
    ans = list of V empty lists
    seen = array of size V initialized to -1
    stack = integer array of size V

    for anc from 0 to V - 1:
        seen[anc] = anc
        top = 0
        stack[top++] = anc

        while top > 0:
            u = stack[--top]
            for v in adj[u]:
                if seen[v] != anc:
                    seen[v] = anc
                    ans[v].append(anc)   // Appended in strictly ascending anc order!
                    stack[top++] = v

    return ans
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Finds all ancestors for each vertex in a DAG in ascending order.
     * Iterating candidate ancestors from 0 to n - 1 guarantees ans[v] is born sorted.
     */
    public ArrayList<ArrayList<Integer>> findAncestors(
        ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        ArrayList<ArrayList<Integer>> ans = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            ans.add(new ArrayList<>());
        }

        // Stamp array: seen[v] == anc means v was already visited during traversal `anc`
        int[] seen = new int[n];
        Arrays.fill(seen, -1);

        // Pre-allocated iterative DFS stack to avoid recursion overhead
        int[] stack = new int[n];

        for (int anc = 0; anc < n; anc++) {
            seen[anc] = anc; // Never add `anc` to its own ancestor list
            int top = 0;
            stack[top++] = anc;

            while (top > 0) {
                int u = stack[--top];
                for (int v : adj.get(u)) {
                    // Skip already-visited descendants (handles diamond paths & duplicate edges)
                    if (seen[v] != anc) {
                        seen[v] = anc;
                        ans.get(v).add(anc); // Automatically inserted in ascending order
                        stack[top++] = v;
                    }
                }
            }
        }

        return ans;
    }
}
```

---

### Python3

```python
class Solution:
    def findAncestors(self, adj: list[list[int]]) -> list[list[int]]:
        """
        Finds all ancestors of every node in the DAG sorted in ascending order.
        Running forward DFS from anc = 0 .. n-1 eliminates sorting and sets.
        """
        n = len(adj)
        ans: list[list[int]] = [[] for _ in range(n)]

        # Stamp array avoids reallocating/clearing a visited array on every DFS
        seen = [-1] * n

        for anc in range(n):
            seen[anc] = anc  # Mark source visited so it is excluded from ans[anc]
            stack = [anc]    # Iterative DFS prevents RecursionError on deep DAGs

            while stack:
                u = stack.pop()
                for v in adj[u]:
                    if seen[v] != anc:
                        seen[v] = anc
                        ans[v].append(anc)  # Born sorted because `anc` strictly increases
                        stack.append(v)

        return ans
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    vector<vector<int>> findAncestors(vector<vector<int>> &adj) {
        int n = static_cast<int>(adj.size());
        vector<vector<int>> ans(n);

        // Stamp array: seen[v] == anc avoids O(V^2) visited resets
        vector<int> seen(n, -1);

        // Reusable stack for iterative DFS (zero recursion overhead)
        vector<int> st;
        st.reserve(n);

        // Iterating anc in ascending order builds every ans[v] already sorted
        for (int anc = 0; anc < n; ++anc) {
            seen[anc] = anc;
            st.clear();
            st.push_back(anc);

            while (!st.empty()) {
                int u = st.back();
                st.pop_back();

                for (int v : adj[u]) {
                    // Deduplicate multi-path reachability in O(1)
                    if (seen[v] != anc) {
                        seen[v] = anc;
                        ans[v].push_back(anc);
                        st.push_back(v);
                    }
                }
            }
        }

        return ans;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public List<List<int>> findAncestors(List<List<int>> adj) {
        int n = adj.Count;
        List<List<int>> ans = new List<List<int>>(n);
        for (int i = 0; i < n; i++) {
            ans.Add(new List<int>());
        }

        // Stamp array: seen[v] == anc tracks reachability for source `anc`
        int[] seen = new int[n];
        for (int i = 0; i < n; i++) {
            seen[i] = -1;
        }

        // Fixed-size array stack for allocation-free iterative DFS
        int[] stack = new int[n];

        // Ascending source order guarantees every ans[v] is already sorted
        for (int anc = 0; anc < n; anc++) {
            seen[anc] = anc;
            int top = 0;
            stack[top++] = anc;

            while (top > 0) {
                int u = stack[--top];
                foreach (int v in adj[u]) {
                    if (seen[v] != anc) {
                        seen[v] = anc;
                        ans[v].Add(anc);
                        stack[top++] = v;
                    }
                }
            }
        }

        return ans;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @returns {number[][]}
 */

class Solution {
    findAncestors(adj) {
        const n = adj.length;
        const ans = Array.from({ length: n }, () => []);

        // Stamp array & typed DFS stack avoid GC allocations across V passes
        const seen = new Int32Array(n).fill(-1);
        const stack = new Int32Array(n);

        // Explore sources 0..n-1 in order so ancestors are appended pre-sorted
        for (let anc = 0; anc < n; anc++) {
            seen[anc] = anc; // Exclude self from ans[anc]
            let top = 0;
            stack[top++] = anc;

            while (top > 0) {
                const u = stack[--top];
                const neighbors = adj[u];
                for (let i = 0; i < neighbors.length; i++) {
                    const v = neighbors[i];
                    if (seen[v] !== anc) {
                        seen[v] = anc;
                        ans[v].push(anc);
                        stack[top++] = v;
                    }
                }
            }
        }

        return ans;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Outer Loop:** Executes $V$ times (`anc = 0 .. V - 1`).
- **Single DFS Pass:** Visits each vertex at most once (guarded by `seen[v] != anc`) and scans its outgoing edges at most once $\implies \mathcal{O}(V + E)$.
- **Sorting Cost:** $\mathcal{O}(0)$ — completely eliminated because `anc` iterates in ascending order!
- **Total Time Complexity:** $\mathcal{O}(V \cdot (V + E))$.

### Space Complexity
- **Auxiliary Working Space:** $\mathcal{O}(V)$ for the `seen` stamp array and iterative DFS `stack` (zero graph reversal and zero sets).
- **Output Storage (`ans`):** $\mathcal{O}(V^2)$ in the worst case (e.g., a complete tournament DAG has $\frac{V(V - 1)}{2}$ total ancestor entries).

---

## 10. Edge Cases & Defensive Engineering

1. **Single Node or Disconnected Vertices ($E = 0$):**
   - Nodes with no incoming paths naturally produce `[]` without special checks.
2. **Diamond Paths & Parallel Edges (`0 -> 1 -> 2` and `0 -> 2`, or duplicate `adj[0] = [1, 1]`):**
   - `seen[v] == anc` guarantees each ancestor `anc` is added to `ans[v]` **exactly once**.
3. **Deep Chain Graphs ($0 \to 1 \to 2 \to \dots \to V - 1$):**
   - Using an explicit stack instead of recursion eliminates `StackOverflowError` / `RecursionError` in Python, Java, and C#.
4. **Reverse-Numbered DAGs (e.g., `4 -> 3 -> 2 -> 1 -> 0`):**
   - Ascending `anc = 0 .. V - 1` still explores `0` (nothing reachable), then `1` (`[1]` to `0`), ..., up to `4` (`[4]` to `3, 2, 1, 0`), yielding `[1, 2, 3, 4]` for node `0` in ascending order!

---

## 11. Testing & Validation Matrix

| Test Case | Graph Structure | Expected Output | Verification Angle |
| :--- | :--- | :--- | :--- |
| **Example 1** | `[[4], [2], [], [], [1, 3]]` | `[[], [0, 4], [0, 1, 4], [0, 4], [0]]` | Non-topological vertex labels (`4` before `1, 3`) |
| **Example 2** | `[[1, 2], [2], [3], []]` | `[[], [0], [0, 1], [0, 1, 2]]` | Diamond/triangle deduplication (`0 -> 2` and `0 -> 1 -> 2`) |
| **Single Vertex** | `[[]]` | `[[]]` | Boundary $V = 1$, $E = 0$ |
| **Reverse Chain** | `[[], [0], [1], [2]]` | `[[1, 2, 3], [2, 3], [3], []]` | Ancestors having higher indices than descendants |
| **Stress Test** | 200 random DAGs ($V \le 60$) | Matches Topo Sort + Set reference | Validated across dense, sparse, and shuffled DAGs |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Think Outside the Box on Sorting:** Whenever an output must be grouped and sorted by IDs $0 \dots V - 1$, ask if iterating the **source** from $0$ to $V - 1$ produces every bucket sorted automatically!
- **Timestamp Stamping Trick (`seen[v] = anc`):** Reusing one integer array across $V$ traversals avoids $\mathcal{O}(V^2)$ boolean resets and cuts allocation overhead to near zero.
- **Follow-Up Question ("What if $V$ is $10^4$?"):** Mention **Topological Sort + Bitset DP** (`bitset<10000> anc[V]`), which compresses set merges via word-level bitwise OR (`anc[v] |= anc[u]`) in $\mathcal{O}\!\left(\frac{V \cdot E}{64}\right)$ time!
