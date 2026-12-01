# GeeksforGeeks Problem of the Day: Undirected Graph Cycle

- **Problem Link:** [GeeksforGeeks - Undirected Graph Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Breadth-First Search (BFS), Depth-First Search (DFS), Disjoint Set Union (DSU), Connected Components, Cycle Detection
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Adobe, Flipkart, Goldman Sachs)

---

## 1. Problem Statement

Given an **undirected graph** represented by an adjacency list `adj`, where `adj[i]` contains all vertices directly connected to vertex $i$ ($0 \le i < V$, with $V = |adj|$), determine whether the graph contains at least one **cycle**.

Return `true` if a cycle exists anywhere in the graph (across any connected component), and `false` otherwise.

### Mathematical Formulation
Let the undirected graph be $G = (V, E)$, with vertex set $V = \{0, 1, \dots, |adj| - 1\}$ and edge set $E$.

A **cycle** in an undirected graph is a closed walk of vertices:
$$C = \langle w_0, w_1, w_2, \dots, w_k \rangle$$
such that:
1. $w_0 = w_k$ (starts and ends at the same vertex).
2. $k \ge 1$ (self-loops $k = 1$, parallel edges $k = 2$, or simple cycles $k \ge 3$ all form cycles; in a simple graph, $k \ge 3$ with distinct intermediate vertices $w_0, w_1, \dots, w_{k-1}$).
3. Each consecutive pair $\{w_i, w_{i+1}\} \in E$ for all $0 \le i < k$, without immediately traversing the same single undirected edge back and forth ($e_i \neq e_{i+1}$).

Equivalently, a simple undirected graph contains **no cycles** if and only if every connected component is a **Tree** (meaning a component with $v_c$ vertices has strictly $v_c - 1$ edges).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Graph with a Cycle)
- **Input:** `adj = [[1], [0, 2, 4], [1, 3], [2, 4], [1, 3]]`
- **Output:** `true`
- **Explanation:**
  - $V = 5$ vertices: $\{0, 1, 2, 3, 4\}$.
  - Tracing edges: $(0, 1), (1, 2), (2, 3), (3, 4), (4, 1)$.
  - Path $1 \to 2 \to 3 \to 4 \to 1$ forms a closed loop of length $4$.
  - Therefore, a cycle exists $\implies$ return `true`.

#### Graph Topology & BFS Discovery Visualization:
```
    (0) -------- (1) -------- (2)
                  |            |
                  |            |
                 (4) -------- (3)

BFS starting from 0:
1. Visit 0 (parent = -1) -> enqueue 1 (parent[1] = 0)
2. Pop 1 -> enqueue 2 (parent[2] = 1), enqueue 4 (parent[4] = 1)
3. Pop 2 -> 1 is parent (ignore), enqueue 3 (parent[3] = 2)
4. Pop 4 -> 1 is parent (ignore), check neighbor 3:
            visited[3] is ALREADY true, and 3 != parent[4] (3 != 1)!
            BACK/CROSS EDGE DETECTED -> Cycle Found! Output: true
```

---

### Example 2 (Acyclic Graph / Forest)
- **Input:** `adj = [[1], [0, 2], [1, 3], [2]]`
- **Output:** `false`
- **Explanation:**
  - $V = 4$ vertices: $\{0, 1, 2, 3\}$.
  - Edges form a single chain: $0 - 1 - 2 - 3$.
  - Every time a visited neighbor is encountered, it is solely the direct `parent` vertex from which the current node was discovered.
  - No back-edge or cross-edge exists $\implies$ return `false`.

```
    (0) ------- (1) ------- (2) ------- (3)
   p=-1         p=0         p=1         p=2

Every visited neighbor encountered is the immediate parent -> Output: false
```

---

### Example 3 (Disconnected Graph with a Cycle in Another Component)
- **Input:** `adj = [[], [2], [1, 3], [2, 4], [3, 1]]`
- **Output:** `true`
- **Explanation:**
  - Component 1: $\{0\}$ (isolated vertex, no edges).
  - Component 2: $\{1, 2, 3, 4\}$ has a cycle $1 - 2 - 3 - 4 - 1$.
  - Starting traversal solely from vertex `0` would miss Component 2!
  - Iterating over all vertices $0 \dots V - 1$ ensures disconnected components are explored $\implies$ return `true`.

---

## 3. Constraints & Scale Analysis

| Parameter | Constraint Range | Algorithmic Impact & Complexity Budget |
| :--- | :--- | :--- |
| **Vertices ($V = \|adj\|$)** | $1 \le V \le 10^5$ | Linear graph traversal $\mathcal{O}(V + E)$ runs in $< 20\text{ ms}$. |
| **Edges ($E$)** | $0 \le E \le 10^5$ | Adjacency lists contain $2E$ directed entries total. |
| **Vertex Indices** | $0 \le u < V$ | Guaranteed valid 0-indexed array positions. |
| **Connectivity** | Possibly Disconnected | Must loop over every vertex $i \in [0, V - 1]$ to start traversals on all components. |
| **Recursion Limit Hazard** | Chain of length $10^5$ | Deep recursive DFS risks **StackOverflowError / RecursionError** in Java, C#, or Python. **Iterative BFS** is completely stack-safe. |

---

## 4. Key Insights & Algorithmic Design

### The Undirected Edge Trap
In an undirected graph stored as an adjacency list, every edge $\{u, v\}$ appears **twice**:
- $v \in adj[u]$
- $u \in adj[v]$

When we traverse from $u \to v$, vertex $u$ is already marked visited. Immediately afterward, when inspecting neighbors of $v$, we will see $u$ as a visited neighbor!
- **Crucial Distinction:** Seeing the node we *just came from* ($u = \text{parent}[v]$) is **not** a cycle—it is simply the reverse direction of the exact same edge.
- **Cycle Condition:** A cycle exists **if and only if** while inspecting `neighbor` $\in adj[\text{curr}]$:
  $$\text{visited}[\text{neighbor}] == \text{true} \quad \text{AND} \quad \text{neighbor} \neq \text{parent}[\text{curr}]$$

### Why Iterative BFS with a `parent` Array is Ideal
1. **Zero Stack Overflow Risk:** Unlike recursive DFS, an explicit queue on the heap handles chains of $10^5$ vertices effortlessly.
2. **Zero Object Allocation Overhead:** Instead of pushing `(node, parent)` pair objects or tuples onto the queue, maintain a flat `parent[V]` array alongside `visited[V]`. When `curr` discovers an unvisited `neighbor`, record `parent[neighbor] = curr` right before pushing `neighbor` into the queue.
3. **Handles Self-Loops & Multi-Edges Automatically:**
   - Self-loop $(u, u)$: `visited[u]` is `true` and `u != parent[u]` $\implies$ returns `true`.
   - Parallel edges between $u$ and $v$: when `curr` scans its second entry of `neighbor`, `visited[neighbor]` is already `true` while `neighbor != parent[curr]` $\implies$ returns `true`.

### Step-by-Step Simulation Trace (Example 1)
Input: `adj = [[1], [0, 2, 4], [1, 3], [2, 4], [1, 3]]`

| Step | Popped `curr` | `parent[curr]` | `adj[curr]` Scan | Action & State Update | Cycle? |
| :---: | :---: | :---: | :--- | :--- | :---: |
| Init | — | — | — | `visited[0]=1`, `parent[0]=-1`, `q=[0]` | No |
| 1 | `0` | `-1` | `1` (unvisited) | `visited[1]=1`, `parent[1]=0`, `q=[1]` | No |
| 2 | `1` | `0` | `0` (== parent), `2`, `4` | `visited[2]=1, p[2]=1`; `visited[4]=1, p[4]=1`, `q=[2, 4]` | No |
| 3 | `2` | `1` | `1` (== parent), `3` | `visited[3]=1, p[3]=2`, `q=[4, 3]` | No |
| 4 | `4` | `1` | `1` (== parent), `3` (visited!) | `visited[3]==true` AND `3 != parent[4]` (`3 != 1`)! | **YES** |

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: isCycle(adj)"] --> B["V = adj.length; visited = false[V]; parent = -1[V]"]
    B --> C["Loop start from 0 to V - 1"]
    C --> D{"visited[start] == true?"}
    D -->|Yes| E["Continue to next start vertex"]
    D -->|No| F["visited[start] = true; parent[start] = -1; queue.push(start)"]
    F --> G{"Queue is empty?"}
    G -->|Yes| E
    G -->|No| H["curr = queue.pop()"]
    H --> I["For each neighbor in adj[curr]"]
    I --> J{"visited[neighbor] == false?"}
    J -->|Yes| K["visited[neighbor] = true; parent[neighbor] = curr; queue.push(neighbor)"]
    J -->|No| L{"neighbor != parent[curr]?"}
    L -->|Yes| M["Return true (Cycle Detected)"]
    L -->|No| N["Skip (Immediate Parent)"]
    K --> O{"More neighbors?"}
    N --> O
    O -->|Yes| I
    O -->|No| G
    E --> P{"More vertices in 0..V-1?"}
    P -->|Yes| C
    P -->|No| Q["Return false (Acyclic)"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Edge-Removal Connectivity | Recursive DFS (Parent Tracking) | Iterative BFS with `parent[]` (Pro) | Disjoint Set Union (DSU) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Remove edge $(u, v)$, check if $v$ still reachable from $u$ | Track `(node, parent)` via call stack | Explicit FIFO queue + flat `parent` array | Union endpoints for $u < v$; cycle if `find(u) == find(v)` |
| **Time Complexity** | $\mathcal{O}(E \cdot (V + E))$ | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E \cdot \alpha(V))$ |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ call stack | $\mathcal{O}(V)$ heap arrays | $\mathcal{O}(V)$ parent/rank arrays |
| **Stack Overflow Risk** | None (if BFS used) | **High** at $V = 10^5$ | **Zero** (Completely Iterative) | **Zero** (Iterative `find`) |
| **Self-Loop / Parallel Edge** | Needs extra checks | Handled naturally | Handled naturally | Needs explicit `u <= v` / multiedge logic |
| **Worst-Case Runtime** | TLE ($\sim 10^{10}$ ops) | Risk of RE on deep paths | $< 15\text{ ms}$ | $\approx 20\text{ ms}$ |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Edge-Deletion Reachability ($\mathcal{O}(E \cdot (V + E))$ - TLE)
```text
function isCycleNaive(adj):
    V = len(adj)
    for u from 0 to V - 1:
        for v in adj[u]:
            if u == v:
                return true // Self-loop
            if u < v:
                // Temporarily remove edge (u, v) and test if another path u -> v exists
                if canReachIgnoringEdge(adj, u, v):
                    return true
    return false
```

### Method 2: Recursive DFS with Parent Tracking ($\mathcal{O}(V + E)$, Stack Risk)
```text
function dfsCycle(node, parent, adj, visited):
    visited[node] = true
    for neighbor in adj[node]:
        if not visited[neighbor]:
            if dfsCycle(neighbor, node, adj, visited):
                return true
        else if neighbor != parent:
            return true
    return false

function isCycleDFS(adj):
    V = len(adj)
    visited = array of size V filled with false
    for i from 0 to V - 1:
        if not visited[i]:
            if dfsCycle(i, -1, adj, visited):
                return true
    return false
```

### Method 3: Iterative BFS with Flat `parent` Array (Optimal - Pro)
```text
function isCycle(adj):
    V = len(adj)
    visited = array of size V filled with false
    parent = array of size V filled with -1
    queue = empty integer FIFO queue

    for start from 0 to V - 1:
        if visited[start]:
            continue

        visited[start] = true
        parent[start] = -1
        queue.push(start)

        while queue is not empty:
            curr = queue.pop()
            for neighbor in adj[curr]:
                if not visited[neighbor]:
                    visited[neighbor] = true
                    parent[neighbor] = curr
                    queue.push(neighbor)
                else if neighbor != parent[curr]:
                    return true // Non-parent visited neighbor => cycle!

    return false
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Detects whether an undirected graph contains a cycle using iterative BFS.
     *
     * @param adj Adjacency list representation of the graph (0 to V - 1)
     * @return true if a cycle exists in any component, false otherwise
     */
    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        boolean[] visited = new boolean[v];
        int[] parent = new int[v];
        Arrays.fill(parent, -1);

        // Primitive array queue avoids boxing Integer objects and GC overhead
        int[] queue = new int[v];

        for (int start = 0; start < v; start++) {
            if (visited[start]) {
                continue;
            }

            int head = 0, tail = 0;
            visited[start] = true;
            parent[start] = -1;
            queue[tail++] = start;

            while (head < tail) {
                int curr = queue[head++];

                for (int neighbor : adj.get(curr)) {
                    if (!visited[neighbor]) {
                        visited[neighbor] = true;
                        parent[neighbor] = curr;
                        queue[tail++] = neighbor;
                    } else if (neighbor != parent[curr]) {
                        // Reached a visited vertex that is not our direct parent
                        return true;
                    }
                }
            }
        }

        return false;
    }
}
```

---

### Python3

```python
from collections import deque

class Solution:
    def isCycle(self, adj: list) -> bool:
        """
        Detects if an undirected graph contains a cycle using iterative BFS.
        """
        v = len(adj)
        visited = [False] * v
        parent = [-1] * v

        for start in range(v):
            if visited[start]:
                continue

            visited[start] = True
            parent[start] = -1
            queue = deque([start])

            while queue:
                curr = queue.popleft()
                p = parent[curr]

                for neighbor in adj[curr]:
                    if not visited[neighbor]:
                        visited[neighbor] = True
                        parent[neighbor] = curr
                        queue.append(neighbor)
                    elif neighbor != p:
                        # Visited neighbor is not the immediate parent -> cycle found
                        return True

        return False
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
     * @brief Detects if an undirected graph contains any cycle using iterative BFS.
     * @param adj Adjacency list of the undirected graph
     * @return true if a cycle exists, false otherwise
     */
    bool isCycle(vector<vector<int>>& adj) {
        const int v = static_cast<int>(adj.size());
        vector<bool> visited(v, false);
        vector<int> parent(v, -1);
        queue<int> q;

        for (int start = 0; start < v; ++start) {
            if (visited[start]) {
                continue;
            }

            visited[start] = true;
            parent[start] = -1;
            q.push(start);

            while (!q.empty()) {
                int curr = q.front();
                q.pop();

                for (int neighbor : adj[curr]) {
                    if (!visited[neighbor]) {
                        visited[neighbor] = true;
                        parent[neighbor] = curr;
                        q.push(neighbor);
                    } else if (neighbor != parent[curr]) {
                        return true;
                    }
                }
            }
        }

        return false;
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
    /// Detects whether an undirected graph contains a cycle using iterative BFS.
    /// </summary>
    public bool isCycle(List<List<int>> adj) {
        int v = adj.Count;
        bool[] visited = new bool[v];
        int[] parent = new int[v];
        for (int i = 0; i < v; i++) {
            parent[i] = -1;
        }

        Queue<int> queue = new Queue<int>();

        for (int start = 0; start < v; start++) {
            if (visited[start]) {
                continue;
            }

            visited[start] = true;
            parent[start] = -1;
            queue.Enqueue(start);

            while (queue.Count > 0) {
                int curr = queue.Dequeue();

                foreach (int neighbor in adj[curr]) {
                    if (!visited[neighbor]) {
                        visited[neighbor] = true;
                        parent[neighbor] = curr;
                        queue.Enqueue(neighbor);
                    } else if (neighbor != parent[curr]) {
                        return true;
                    }
                }
            }
        }

        return false;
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
    isCycle(adj) {
        const v = adj.length;
        const visited = new Uint8Array(v);
        const parent = new Int32Array(v).fill(-1);
        const queue = new Int32Array(v);

        for (let start = 0; start < v; start++) {
            if (visited[start]) {
                continue;
            }

            let head = 0;
            let tail = 0;
            visited[start] = 1;
            parent[start] = -1;
            queue[tail++] = start;

            while (head < tail) {
                const curr = queue[head++];
                const p = parent[curr];
                const neighbors = adj[curr];

                for (let i = 0; i < neighbors.length; i++) {
                    const neighbor = neighbors[i];
                    if (!visited[neighbor]) {
                        visited[neighbor] = 1;
                        parent[neighbor] = curr;
                        queue[tail++] = neighbor;
                    } else if (neighbor !== p) {
                        return true;
                    }
                }
            }
        }

        return false;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Outer Component Loop:** Iterates $V$ times; each vertex starts a BFS at most once.
- **Vertex Enqueue/Dequeue:** Every vertex is marked `visited` once and pushed/popped from the queue once: $\mathcal{O}(V)$.
- **Adjacency Scan:** For each popped vertex `curr`, we scan all entries in `adj[curr]`. Across the entire graph, total entries scanned are $\sum_{u=0}^{V-1} \deg(u) = 2E$.
- **Total Time Complexity:** $\mathcal{O}(V + E)$, strictly linear and optimal, completing in $< 15\text{ ms}$ even at maximum constraints.

### Space Complexity
- **`visited` Array:** $V$ booleans / bytes $\implies \mathcal{O}(V)$.
- **`parent` Array:** $V$ integers $\implies \mathcal{O}(V)$.
- **BFS Queue:** Holds at most $V$ vertices simultaneously $\implies \mathcal{O}(V)$.
- **Total Auxiliary Space:** $\mathcal{O}(V)$, using $< 2\text{ MB}$ for $V = 10^5$, with zero recursion stack usage.

---

## 10. Edge Cases & Defensive Engineering

1. **Disconnected Graph (Forest + Cycle Component):**
   - Starting BFS only at vertex `0` fails if component `0` is a tree while vertices `{1, 2, 3}` form a triangle. The `for (int start = 0; start < v; start++)` loop guarantees full coverage.
2. **Empty Graph / Single Isolated Vertex ($E = 0$):**
   - Every vertex has empty `adj[i]`. Loop finishes cleanly and returns `false`.
3. **Self-Loop (`u` in `adj[u]`):**
   - Since `visited[u]` is already `true` when `u` is processed and `u != parent[u]` (root has `parent = -1`, child has `parent != u`), the condition `neighbor != parent[curr]` triggers immediately and returns `true`.
4. **Parallel Edges (Two edges between `u` and `v`):**
   - On the first edge `(u, v)`, `visited[v]` is set to `true` and `parent[v] = u`. On the duplicate entry `v` inside `adj[u]`, `visited[v]` is `true` and `v != parent[u]`, correctly returning `true`.
5. **Very Deep Linear Chain ($V = 10^5$):**
   - Iterative BFS eliminates call stack growth entirely, avoiding `StackOverflowError` (Java/C#) and `RecursionError` (Python).

---

## 11. Testing & Validation Matrix

| Test Case | Graph Topology (`adj`) | Expected | Verification Angle |
| :---: | :--- | :---: | :--- |
| **Ex 1** | `[[1], [0, 2, 4], [1, 3], [2, 4], [1, 3]]` | `true` | Standard 4-node cycle attached to node `0` |
| **Ex 2** | `[[1], [0, 2], [1, 3], [2]]` | `false` | Acyclic linear path (Tree) |
| **Ex 3** | `[[], [2], [1, 3], [2, 4], [3, 1]]` | `true` | Disconnected graph with cycle in 2nd component |
| **Self-Loop** | `[[0]]` | `true` | Self-loop on vertex `0` |
| **Parallel** | `[[1, 1], [0, 0]]` | `true` | Two parallel edges creating a 2-cycle |
| **Empty / Single** | `[[]]` | `false` | Isolated vertex with zero edges |
| **Max Chain** | $10^5$ vertices in a single line | `false` | Validates stack-safety on extreme depth |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Undirected Cycle Rule:** A cycle exists in an undirected graph if and only if traversal reaches an **already visited vertex that is NOT the immediate parent** of the current node.
- **Directed vs. Undirected Contrast:** In directed graphs, reaching a visited node is only a cycle if that node is currently in the active recursion stack (`visiting` / grey state). In undirected graphs, since edges are symmetric, any cross-edge or back-edge to a non-parent visited node guarantees a cycle!
- **Prefer Iterative BFS in Production / Contests:** Using an explicit queue + `parent[]` array keeps time $\mathcal{O}(V + E)$ while completely preventing recursion stack overflow on skewed graphs of size $10^5$.
