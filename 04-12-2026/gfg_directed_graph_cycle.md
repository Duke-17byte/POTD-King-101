# GeeksforGeeks Problem of the Day: Directed Graph Cycle

- **Problem Link:** [GeeksforGeeks - Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Topological Sorting (Kahn's Algorithm), Breadth-First Search (BFS), Depth-First Search (DFS), Directed Acyclic Graph (DAG)
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Flipkart, Adobe, Goldman Sachs)

---

## 1. Problem Statement

Given a **directed graph** represented by an adjacency list `adj` with $V$ vertices numbered from $0$ to $V - 1$ ($V = |adj|$), where `adj[i]` contains all vertices $j$ reachable via a directed edge $i \to j$, determine whether the graph contains at least one **directed cycle**.

Return `true` if the graph contains a cycle, and `false` otherwise.

### Mathematical Formulation
Let the directed graph be $G = (V, E)$, with vertex set $V = \{0, 1, \dots, |adj| - 1\}$ and directed edge set $E \subseteq V \times V$.

A **directed cycle** is a non-empty directed walk:
$$C = \langle w_0, w_1, w_2, \dots, w_k \rangle$$
such that:
1. $w_0 = w_k$ ($k \ge 1$).
2. $(w_i, w_{i+1}) \in E$ for every $0 \le i < k$.

Equivalently, by fundamental graph theory:
> A directed graph $G$ is **acyclic** (a DAG) **if and only if** it admits a valid **topological ordering** of all $V$ vertices.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Graph with a Directed Cycle)
- **Input:** `adj = [[1], [2], [0, 3], []]`
- **Output:** `true`
- **Explanation:**
  - $V = 4$ vertices: $\{0, 1, 2, 3\}$.
  - Edges: $0 \to 1$, $1 \to 2$, $2 \to 0$, $2 \to 3$.
  - Nodes $0 \to 1 \to 2 \to 0$ form a closed directed loop!
  - In-degrees: `indeg[0] = 1, indeg[1] = 1, indeg[2] = 1, indeg[3] = 1`.
  - No vertex has in-degree `0`, so Kahn's BFS processes `0 < 4` vertices $\implies$ Cycle exists! Output: **`true`**.

```
    (0) ──────► (1)
     ▲           │
     │           ▼
     └───────── (2) ──────► (3)

Directed Cycle: 0 -> 1 -> 2 -> 0 -> Output: true
```

---

### Example 2 (Directed Acyclic Graph / Diamond Trap)
- **Input:** `adj = [[1, 2], [2], [3], []]`
- **Output:** `false`
- **Explanation:**
  - Edges: $0 \to 1$, $0 \to 2$, $1 \to 2$, $2 \to 3$.
  - Notice that if you ignored edge directions, $0 - 1 - 2 - 0$ looks like a triangle!
  - However, following **directed** arrows, you can only move forward ($0 \to 1 \to 2 \to 3$ and $0 \to 2 \to 3$). No sequence of directed edges ever loops back to an earlier vertex.
  - Topological order: `[0, 1, 2, 3]` (all $4$ vertices processed) $\implies$ **`false`**.

```
         ┌─────► (1)
         │        │
         │        ▼
        (0) ────► (2) ──────► (3)

Both paths converge at (2), NOT a directed cycle -> Output: false
```

---

### Example 3 (Self-Loop)
- **Input:** `adj = [[0]]`
- **Output:** `true`
- **Explanation:**
  - Edge $0 \to 0$ creates a cycle of length 1.
  - `indeg[0] = 1`, so zero vertices have in-degree 0 $\implies$ `0 != 1` $\implies$ **`true`**.

---

## 3. Constraints & Scale Analysis

| Parameter | Constraint Range | Algorithmic Impact & Complexity Budget |
| :--- | :--- | :--- |
| **Vertices ($V = \|adj\|$)** | $1 \le V \le 10^5$ | Linear $\mathcal{O}(V + E)$ runs in $< 20\text{ ms}$. |
| **Edges ($E$)** | $0 \le E \le 10^5$ | Adjacency lists store $E$ directed edges total. |
| **Disconnected Components** | Allowed | Must check all components without skipping isolated cycles. |
| **Self-Loops / 2-Cycles** | Allowed (`u -> u`, `u <-> v`) | Naturally caught by in-degree $\ge 1$ in Kahn's algorithm. |
| **Stack Overflow Hazard** | Chains up to $10^5$ | Recursive DFS risks **StackOverflowError / RecursionError**. **Iterative Kahn's BFS** is completely stack-safe. |

---

## 4. Key Insights: Why Directed Graphs Differ from Undirected Graphs

### The "Visited-Only" Bug on Diamond Graphs
In an undirected graph, seeing an already-visited non-parent vertex guarantees a cycle.
In a **directed graph**, that rule **FAILS**! Look at Example 2 ($0 \to 1 \to 2$ and $0 \to 2$):
- Branch 1 visits $0 \to 1 \to 2 \to 3$ and finishes.
- Branch 2 moves from $0 \to 2$: vertex $2$ is already `visited`, yet **there is no cycle**! Because $2$ is not currently on the active path above $0$—it belongs to a completed cross-branch!

### Two Optimal Approaches ($\mathcal{O}(V + E)$)
1. **3-Color / Recursion-Stack DFS:** Track `state[u]`: `0` (Unvisited), `1` (Currently on active recursion stack), `2` (Completely finished). A cycle exists iff an edge reaches a node in state `1`. *(Requires iterative stack or risk of stack overflow at $V = 10^5$.)*
2. **Kahn's Algorithm (Iterative BFS Topological Sort) — Recommended:**
   - Compute `indegree[v]` for every vertex $v$.
   - Any vertex inside or downstream from a directed cycle has an ancestor inside the cycle, so its in-degree can **never** drop to `0`!
   - Thus, running iterative BFS peeling off `indegree == 0` nodes counts `visitedCount`:
     $$\text{Has Cycle} \iff \text{visitedCount} \neq V$$
   - Zero recursion, zero call-stack overflow, handles self-loops, 2-cycles, and disconnected components seamlessly!

### Step-by-Step Kahn's Trace (Example 2)
Input: `adj = [[1, 2], [2], [3], []]`

| Step | Queue | Popped `u` | `visitedCount` | Decremented Neighbors | Updated `indegree` |
| :---: | :--- | :---: | :---: | :--- | :--- |
| Init | `[0]` | — | `0` | — | `[0, 1, 2, 1]` |
| 1 | `[1]` | `0` | `1` | `indeg[1] -> 0` (push!), `indeg[2] -> 1` | `[0, 0, 1, 1]` |
| 2 | `[2]` | `1` | `2` | `indeg[2] -> 0` (push!) | `[0, 0, 0, 1]` |
| 3 | `[3]` | `2` | `3` | `indeg[3] -> 0` (push!) | `[0, 0, 0, 0]` |
| 4 | `[]` | `3` | `4` | None | `[0, 0, 0, 0]` |

Since `visitedCount == 4 == V`, **no cycle exists** $\implies$ return `false`.

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: isCyclic(adj)"] --> B["V = adj.length; indegree = int[V] initialized to 0"]
    B --> C["For every vertex u and neighbor v in adj[u]: indegree[v]++"]
    C --> D["Push all vertices i with indegree[i] == 0 into Queue"]
    D --> E["visitedCount = 0"]
    E --> F{"Queue is empty?"}
    F -->|No| G["curr = queue.pop(); visitedCount++"]
    G --> H["For each next in adj[curr]: indegree[next]--"]
    H --> I{"indegree[next] == 0?"}
    I -->|Yes| J["queue.push(next)"]
    I -->|No| K["Continue"]
    J --> K
    K --> F
    F -->|Yes| L{"visitedCount != V?"}
    L -->|Yes: Nodes trapped in cycles| M["Return true"]
    L -->|No: All V nodes sorted| N["Return false"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive All-Pairs Reachability | Recursive DFS (`recStack`) | Kahn's BFS Topological Sort (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Run BFS/DFS from every vertex $u$ checking if $u$ can reach itself | Maintain `visited[]` + `pathVisited[]` on call stack | Peel zero-indegree sources iteratively with FIFO queue |
| **Time Complexity** | $\mathcal{O}(V \cdot (V + E))$ | $\mathcal{O}(V + E)$ | **$\mathcal{O}(V + E)$** |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ call stack | **$\mathcal{O}(V)$** flat arrays |
| **Stack Overflow Risk** | None (if BFS) | **High** at $V = 10^5$ | **Zero** (100% iterative) |
| **Worst-Case Runtime** | TLE ($\sim 10^{10}$ ops) | RecursionError / RE risk | **$< 15\text{ ms}$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Reachability From Every Vertex ($\mathcal{O}(V \cdot (V + E))$ - TLE)
```text
function isCyclicNaive(adj):
    V = len(adj)
    for start from 0 to V - 1:
        // BFS from start: can we reach start again via >= 1 edge?
        visited = set()
        queue = list(adj[start])
        for v in adj[start]: visited.add(v)
        while queue not empty:
            curr = queue.pop()
            if curr == start:
                return true
            for nxt in adj[curr]:
                if nxt not in visited:
                    visited.add(nxt)
                    queue.push(nxt)
    return false
```

### Method 2: Recursive DFS with Active Path Stack ($\mathcal{O}(V + E)$, Stack Risk)
```text
function dfs(u, adj, visited, inPath):
    visited[u] = true
    inPath[u] = true
    for v in adj[u]:
        if not visited[v]:
            if dfs(v, adj, visited, inPath): return true
        else if inPath[v]:
            return true
    inPath[u] = false
    return false
```

### Method 3: Kahn's Algorithm / BFS Topological Sort (Optimal - Pro)
```text
function isCyclic(adj):
    V = len(adj)
    indegree = array[V] filled with 0

    for u from 0 to V - 1:
        for v in adj[u]:
            indegree[v] += 1

    queue = empty FIFO queue
    for i from 0 to V - 1:
        if indegree[i] == 0:
            queue.push(i)

    visitedCount = 0
    while queue is not empty:
        curr = queue.pop()
        visitedCount += 1
        for nxt in adj[curr]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.push(nxt)

    return visitedCount != V
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Detects whether a directed graph contains a cycle using Kahn's Algorithm (BFS).
     *
     * @param adj Adjacency list representation of the directed graph
     * @return true if a cycle exists, false otherwise
     */
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        int[] indegree = new int[v];

        for (int i = 0; i < v; i++) {
            for (int neighbor : adj.get(i)) {
                indegree[neighbor]++;
            }
        }

        // Primitive array queue avoids Integer boxing overhead
        int[] queue = new int[v];
        int head = 0, tail = 0;

        for (int i = 0; i < v; i++) {
            if (indegree[i] == 0) {
                queue[tail++] = i;
            }
        }

        int visitedCount = 0;
        while (head < tail) {
            int curr = queue[head++];
            visitedCount++;

            for (int next : adj.get(curr)) {
                if (--indegree[next] == 0) {
                    queue[tail++] = next;
                }
            }
        }

        // If not all vertices could be topologically ordered, a cycle exists
        return visitedCount != v;
    }
}
```

---

### Python3

```python
from collections import deque

class Solution:
    def isCyclic(self, adj: list[list[int]]) -> bool:
        """
        Detects if a directed graph contains a cycle using Kahn's BFS topological sort.
        """
        v = len(adj)
        indegree = [0] * v

        for u in range(v):
            for nxt in adj[u]:
                indegree[nxt] += 1

        queue = deque(i for i in range(v) if indegree[i] == 0)
        visited_count = 0

        while queue:
            curr = queue.popleft()
            visited_count += 1

            for nxt in adj[curr]:
                indegree[nxt] -= 1
                if indegree[nxt] == 0:
                    queue.append(nxt)

        return visited_count != v
```

---

### C++ (17)

```cpp
#include <vector>
#include <queue>

using namespace std;

class Solution {
  public:
    /**
     * @brief Detects if a directed graph contains a cycle via Kahn's BFS algorithm.
     * @param adj Adjacency list of the directed graph
     * @return true if a cycle exists, false otherwise
     */
    bool isCyclic(vector<vector<int>>& adj) {
        const int v = static_cast<int>(adj.size());
        vector<int> indegree(v, 0);

        for (int i = 0; i < v; ++i) {
            for (int neighbor : adj[i]) {
                indegree[neighbor]++;
            }
        }

        queue<int> q;
        for (int i = 0; i < v; ++i) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        int visitedCount = 0;
        while (!q.empty()) {
            int curr = q.front();
            q.pop();
            visitedCount++;

            for (int next : adj[curr]) {
                if (--indegree[next] == 0) {
                    q.push(next);
                }
            }
        }

        return visitedCount != v;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    /// <summary>
    /// Detects whether a directed graph contains a cycle using Kahn's Algorithm.
    /// </summary>
    public bool isCyclic(List<List<int>> adj) {
        int v = adj.Count;
        int[] indegree = new int[v];

        for (int i = 0; i < v; i++) {
            foreach (int neighbor in adj[i]) {
                indegree[neighbor]++;
            }
        }

        Queue<int> queue = new Queue<int>();
        for (int i = 0; i < v; i++) {
            if (indegree[i] == 0) {
                queue.Enqueue(i);
            }
        }

        int visitedCount = 0;
        while (queue.Count > 0) {
            int curr = queue.Dequeue();
            visitedCount++;

            foreach (int next in adj[curr]) {
                if (--indegree[next] == 0) {
                    queue.Enqueue(next);
                }
            }
        }

        return visitedCount != v;
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @returns {boolean}
 */
class Solution {
    isCyclic(adj) {
        const v = adj.length;
        const indegree = new Int32Array(v);

        for (let i = 0; i < v; i++) {
            const neighbors = adj[i];
            for (let j = 0; j < neighbors.length; j++) {
                indegree[neighbors[j]]++;
            }
        }

        const queue = new Int32Array(v);
        let head = 0;
        let tail = 0;

        for (let i = 0; i < v; i++) {
            if (indegree[i] === 0) {
                queue[tail++] = i;
            }
        }

        let visitedCount = 0;
        while (head < tail) {
            const curr = queue[head++];
            visitedCount++;

            const neighbors = adj[curr];
            for (let j = 0; j < neighbors.length; j++) {
                const next = neighbors[j];
                if (--indegree[next] === 0) {
                    queue[tail++] = next;
                }
            }
        }

        return visitedCount !== v;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **In-Degree Calculation:** Scans all vertices and their outgoing adjacency lists once: $\mathcal{O}(V + E)$.
- **Queue Initialization:** Scans $V$ vertices once: $\mathcal{O}(V)$.
- **Kahn's BFS Loop:** Every vertex enters and leaves the queue at most once ($\mathcal{O}(V)$), and every directed edge decrements its target's in-degree once ($\mathcal{O}(E)$).
- **Total Time Complexity:** $\mathcal{O}(V + E)$, strictly linear and optimal.

### Space Complexity
- **`indegree` Array:** $V$ integers $\implies \mathcal{O}(V)$.
- **BFS Queue:** At most $V$ vertices $\implies \mathcal{O}(V)$.
- **Total Auxiliary Space:** $\mathcal{O}(V)$, $< 1\text{ MB}$ for $V = 10^5$, with zero call-stack overhead.

---

## 10. Edge Cases & Defensive Engineering

1. **Self-Loop (`u` in `adj[u]`):**
   - Contributes `+1` to `indegree[u]`. Since `u` cannot drop its own in-degree before being popped, `u` is never queued, keeping `visitedCount < V` $\implies$ `true`.
2. **2-Node Cycle (`0 -> 1`, `1 -> 0`):**
   - Both nodes have `indegree = 1`. Neither starts in the queue $\implies$ `visitedCount = 0 != 2` $\implies$ `true`.
3. **Diamond DAG (`0 -> 1`, `0 -> 2`, `1 -> 2`):**
   - `indegree[2] = 2`. Both `0` and `1` drop it cleanly to `0`, processing all vertices $\implies$ `false`.
4. **Disconnected Components (`[[1], [], [3], [2]]`):**
   - Component 1 (`0 -> 1`) finishes (`visitedCount = 2`), while Component 2 (`2 <-> 3`) remains trapped $\implies$ `visitedCount = 2 != 4` $\implies$ `true`.
5. **Deep Linear Chain ($V = 10^5$):**
   - Completely iterative BFS processes sequentially without any recursion stack growth.

---

## 11. Testing & Validation Matrix

| Test Case | Graph (`adj`) | Expected | Verification Angle |
| :---: | :--- | :---: | :--- |
| **Ex 1** | `[[1], [2], [0, 3], []]` | `true` | Standard 3-node directed cycle + sink branch |
| **Ex 2** | `[[1, 2], [2], [3], []]` | `false` | Diamond DAG (false-positive check for undirected logic) |
| **Self-Loop** | `[[0]]` | `true` | 1-node self-loop cycle |
| **2-Cycle** | `[[1], [0]]` | `true` | Mutual bidirectional edge cycle |
| **Disconnected** | `[[1], [], [3], [2]]` | `true` | Acyclic component alongside cyclic component |
| **Isolated** | `[[]]` | `false` | Single vertex with zero edges |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Directed Acyclic Graph $\iff$ Complete Topological Order:** Checking `visitedCount != V` in Kahn's Algorithm is the cleanest, stack-safest way to detect cycles in any directed graph.
- **Avoid Naive `visited[]` Alone:** Cross-edges in a DAG (`0 -> 1 -> 2` and `0 -> 2`) revisit completed nodes; always distinguish *completed* from *currently active* (DFS) or use in-degree peeling (Kahn's BFS).
- **Prefer Iterative BFS in Production:** With $V \le 10^5$, Kahn's Algorithm eliminates recursion stack limits entirely while keeping $\mathcal{O}(V + E)$ speed.
