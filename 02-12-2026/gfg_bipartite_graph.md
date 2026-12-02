# GeeksforGeeks Problem of the Day: Bipartite Graph

- **Problem Link:** [GeeksforGeeks - Bipartite Graph](https://www.geeksforgeeks.org/problems/bipartite-graph/1)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Bipartite Graph, 2-Coloring, Breadth-First Search (BFS), Depth-First Search (DFS), Odd-Cycle Detection
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Flipkart, Adobe, Samsung)

---

## 1. Problem Statement

Given an undirected graph represented by an adjacency list `adj`, where `adj[i]` contains a list of vertices adjacent to vertex $i$ ($0 \le i < V$, with $V = |adj|$), determine whether the graph is **Bipartite**.

Return `true` if the graph is bipartite, and `false` otherwise.

### Mathematical Formulation
An undirected graph $G = (V, E)$ is **Bipartite** if its vertex set $V$ can be partitioned into two disjoint independent sets $U$ and $W$ ($U \cup W = V$, $U \cap W = \emptyset$) such that every edge $(x, y) \in E$ connects a vertex in $U$ to a vertex in $W$:
$$\forall (x, y) \in E, \quad (x \in U \land y \in W) \quad \lor \quad (x \in W \land y \in U)$$

Equivalently:
1. **2-Colorability:** The graph can be properly colored using at most **2 colors** (`0` and `1`) so that no two adjacent vertices share the same color.
2. **Odd-Cycle Characterization Theorem (König's Theorem):** A graph is bipartite **if and only if** it contains **no cycles of odd length**.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Bipartite Path / Tree)
- **Input:** `adj = [[1], [0, 2], [1]]`
- **Output:** `true`
- **Explanation:**
  - Vertices $V = 3$: $\{0, 1, 2\}$.
  - Edges: $(0, 1)$ and $(1, 2)$.
  - Assign Color `0` (Blue) to vertex `0`.
  - Neighbor `1` receives Color `1` (Red).
  - Neighbor `2` of `1` receives Color `0` (Blue).
  - Disjoint partition: $U = \{0, 2\}$, $W = \{1\}$. No edge connects two vertices of the same color $\implies$ `true`.

#### Topology & 2-Coloring Visualization:
```
    [Color 0]          [Color 1]          [Color 0]
      (0) -------------- (1) -------------- (2)

Partition:
Set U (Color 0): {0, 2}
Set W (Color 1): {1}
Conflict? None -> Output: true
```

---

### Example 2 (Non-Bipartite / Odd Cycle)
- **Input:** `adj = [[3, 2], [2], [0, 1, 3], [0, 2]]`
- **Output:** `false`
- **Explanation:**
  - Notice vertices $0, 2, 3$ form a triangle (cycle of length $3$, which is odd!).
  - Color `0` with `0`.
  - Neighbors `3` and `2` of `0` both receive Color `1`.
  - However, edge $(2, 3)$ connects vertex `2` (Color `1`) and vertex `3` (Color `1`)!
  - Same-color conflict detected $\implies$ `false`.

```
         (0) [Color 0]
        /   \
       /     \
    (2)-------(3)
 [Color 1]   [Color 1]  <-- CONFLICT on edge (2, 3)!
    |
   (1)

Triangle 0 - 2 - 3 forms an odd cycle -> Output: false
```

---

### Example 3 (Even Cycle - Bipartite)
- **Input:** `adj = [[1, 3], [0, 2], [1, 3], [0, 2]]`
- **Output:** `true`
- **Explanation:**
  - Vertices form a 4-cycle $0 - 1 - 2 - 3 - 0$ (even length $4$).
  - Coloring alternates: $0 \text{ (0)} - 1 \text{ (1)} - 2 \text{ (0)} - 3 \text{ (1)}$.
  - All edges link opposite colors $\implies$ `true`.

---

## 3. Constraints & Scale Analysis

| Parameter | Constraint Range | Algorithmic Impact & Complexity Budget |
| :--- | :--- | :--- |
| **Vertices ($V = \|adj\|$)** | $1 \le V \le 10^5$ | Linear graph traversal $\mathcal{O}(V + E)$ executes in $< 20\text{ ms}$. |
| **Edges ($E$)** | $0 \le E \le 10^5$ | Adjacency lists store at most $2E$ directed entries. |
| **Vertex Indices** | $0 \le u < V$ | Guaranteed valid 0-indexed positions. |
| **Disconnected Components** | Allowed | Every uncolored vertex must trigger a fresh BFS check. |
| **Recursion Depth Hazard** | Up to $10^5$ | Deep recursive DFS on long paths risks **StackOverflowError / RecursionError**. Iterative BFS is strictly safer. |

---

## 4. Key Insights & Algorithmic Design

### Unified `color[]` State Array
Instead of allocating both a boolean `visited[]` array and an integer `color[]` array, use a single integer array `color[V]` initialized to **`-1`**:
- `color[u] == -1`: Vertex $u$ is **unvisited / uncolored**.
- `color[u] == 0`: Vertex $u$ belongs to Set $U$.
- `color[u] == 1`: Vertex $u$ belongs to Set $W$.

### Flipping Colors in $\mathcal{O}(1)$
Given `curr` has color $c \in \{0, 1\}$, its opposite color for neighbors is simply:
$$\text{nextColor} = 1 - \text{color}[\text{curr}] \quad \text{(or } \text{color}[\text{curr}] \oplus 1 \text{)}$$

### Step-by-Step BFS Simulation (Example 2)
Input: `adj = [[3, 2], [2], [0, 1, 3], [0, 2]]`

| Step | Popped `curr` | `color[curr]` | `adj[curr]` Scan | Action & State Update | Conflict? |
| :---: | :---: | :---: | :--- | :--- | :---: |
| Init | — | — | — | `color = [-1, -1, -1, -1]` $\to$ `color[0] = 0`, `q = [0]` | No |
| 1 | `0` | `0` | `3`, `2` | `color[3] = 1`, `color[2] = 1`, `q = [3, 2]` | No |
| 2 | `3` | `1` | `0` (`color=0`), `2` (`color=1`) | Neighbor `2` has `color[2] == color[3] == 1`! | **YES (`false`)** |

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: isBipartite(adj)"] --> B["V = adj.length; color = array[V] filled with -1"]
    B --> C["Loop start from 0 to V - 1"]
    C --> D{"color[start] != -1?"}
    D -->|Yes: Already colored| E["Continue to next vertex"]
    D -->|No: New component| F["color[start] = 0; queue.push(start)"]
    F --> G{"Queue is empty?"}
    G -->|Yes| E
    G -->|No| H["curr = queue.pop()"]
    H --> I["For each neighbor in adj[curr]"]
    I --> J{"color[neighbor] == -1?"}
    J -->|Yes| K["color[neighbor] = 1 - color[curr]; queue.push(neighbor)"]
    J -->|No| L{"color[neighbor] == color[curr]?"}
    L -->|Yes: Conflict!| M["Return false"]
    L -->|No: Opposite color| N["Continue"]
    K --> O{"More neighbors?"}
    N --> O
    O -->|Yes| I
    O -->|No| G
    E --> P{"More vertices in 0..V-1?"}
    P -->|Yes| C
    P -->|No| Q["Return true (Bipartite)"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Subset Enumeration | Recursive DFS 2-Coloring | Iterative BFS 2-Coloring (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Try all $2^V$ partitions $(U, W)$ and verify every edge | Color recursively via call stack | Explicit FIFO queue + single `color[]` array |
| **Time Complexity** | $\mathcal{O}(2^V \cdot E)$ (Exponential) | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E)$ |
| **Space Complexity** | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ call stack | $\mathcal{O}(V)$ queue + color array |
| **Stack Overflow Risk** | None | **High** on $V = 10^5$ path | **Zero** (100% iterative) |
| **Self-Loop Detection** | Checked during verification | `color[u] == color[u]` $\to$ `false` | `color[u] == color[u]` $\to$ `false` |
| **Worst-Case Runtime** | TLE | Stack overflow risk | **$< 15\text{ ms}$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Partition Enumeration ($\mathcal{O}(2^V \cdot E)$ - TLE)
```text
function isBipartiteNaive(adj):
    V = len(adj)
    for mask from 0 to (1 << V) - 1:
        valid = true
        for u from 0 to V - 1:
            bitU = (mask >> u) & 1
            for v in adj[u]:
                bitV = (mask >> v) & 1
                if bitU == bitV:
                    valid = false
                    break
            if not valid:
                break
        if valid:
            return true
    return false
```

### Method 2: Recursive DFS 2-Coloring ($\mathcal{O}(V + E)$, Stack Risk)
```text
function dfsColor(u, c, adj, color):
    color[u] = c
    for neighbor in adj[u]:
        if color[neighbor] == -1:
            if not dfsColor(neighbor, 1 - c, adj, color):
                return false
        else if color[neighbor] == c:
            return false
    return true
```

### Method 3: Iterative BFS 2-Coloring (Optimal - Pro)
```text
function isBipartite(adj):
    V = len(adj)
    color = array of size V filled with -1
    queue = empty integer FIFO queue

    for start from 0 to V - 1:
        if color[start] != -1:
            continue

        color[start] = 0
        queue.push(start)

        while queue is not empty:
            curr = queue.pop()
            nextColor = 1 - color[curr]
            for neighbor in adj[curr]:
                if color[neighbor] == -1:
                    color[neighbor] = nextColor
                    queue.push(neighbor)
                else if color[neighbor] == color[curr]:
                    return false

    return true
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Checks whether an undirected graph is bipartite using iterative BFS 2-coloring.
     *
     * @param adj Adjacency list representation of the graph
     * @return true if the graph can be 2-colored, false otherwise
     */
    public boolean isBipartite(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        int[] color = new int[v];
        Arrays.fill(color, -1);

        // Primitive array queue avoids boxing Integer objects and GC pressure
        int[] queue = new int[v];

        for (int start = 0; start < v; start++) {
            if (color[start] != -1) {
                continue;
            }

            int head = 0, tail = 0;
            color[start] = 0;
            queue[tail++] = start;

            while (head < tail) {
                int curr = queue[head++];
                int nextColor = 1 - color[curr];

                for (int neighbor : adj.get(curr)) {
                    if (color[neighbor] == -1) {
                        color[neighbor] = nextColor;
                        queue[tail++] = neighbor;
                    } else if (color[neighbor] == color[curr]) {
                        // Adjacent vertices share the same color -> odd cycle detected
                        return false;
                    }
                }
            }
        }

        return true;
    }
}
```

---

### Python3

```python
from collections import deque

class Solution:
    def isBipartite(self, adj: list[list[int]]) -> bool:
        """
        Determines whether the undirected graph is bipartite using iterative BFS.
        """
        v = len(adj)
        color = [-1] * v

        for start in range(v):
            if color[start] != -1:
                continue

            color[start] = 0
            queue = deque([start])

            while queue:
                curr = queue.popleft()
                curr_color = color[curr]
                next_color = 1 - curr_color

                for neighbor in adj[curr]:
                    if color[neighbor] == -1:
                        color[neighbor] = next_color
                        queue.append(neighbor)
                    elif color[neighbor] == curr_color:
                        return False

        return True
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
     * @brief Determines whether an undirected graph is bipartite via BFS 2-coloring.
     * @param adj Adjacency list of the graph
     * @return true if bipartite, false otherwise
     */
    bool isBipartite(vector<vector<int>> &adj) {
        const int v = static_cast<int>(adj.size());
        vector<int> color(v, -1);
        queue<int> q;

        for (int start = 0; start < v; ++start) {
            if (color[start] != -1) {
                continue;
            }

            color[start] = 0;
            q.push(start);

            while (!q.empty()) {
                int curr = q.front();
                q.pop();

                int nextColor = 1 - color[curr];
                for (int neighbor : adj[curr]) {
                    if (color[neighbor] == -1) {
                        color[neighbor] = nextColor;
                        q.push(neighbor);
                    } else if (color[neighbor] == color[curr]) {
                        return false;
                    }
                }
            }
        }

        return true;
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
    /// Checks whether an undirected graph is bipartite using iterative BFS 2-coloring.
    /// </summary>
    public bool isBipartite(List<List<int>> adj) {
        int v = adj.Count;
        int[] color = new int[v];
        for (int i = 0; i < v; i++) {
            color[i] = -1;
        }

        Queue<int> queue = new Queue<int>();

        for (int start = 0; start < v; start++) {
            if (color[start] != -1) {
                continue;
            }

            color[start] = 0;
            queue.Enqueue(start);

            while (queue.Count > 0) {
                int curr = queue.Dequeue();
                int nextColor = 1 - color[curr];

                foreach (int neighbor in adj[curr]) {
                    if (color[neighbor] == -1) {
                        color[neighbor] = nextColor;
                        queue.Enqueue(neighbor);
                    } else if (color[neighbor] == color[curr]) {
                        return false;
                    }
                }
            }
        }

        return true;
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
    isBipartite(adj) {
        const v = adj.length;
        const color = new Int32Array(v).fill(-1);
        const queue = new Int32Array(v);

        for (let start = 0; start < v; start++) {
            if (color[start] !== -1) {
                continue;
            }

            let head = 0;
            let tail = 0;
            color[start] = 0;
            queue[tail++] = start;

            while (head < tail) {
                const curr = queue[head++];
                const currColor = color[curr];
                const nextColor = 1 - currColor;
                const neighbors = adj[curr];

                for (let i = 0; i < neighbors.length; i++) {
                    const neighbor = neighbors[i];
                    if (color[neighbor] === -1) {
                        color[neighbor] = nextColor;
                        queue[tail++] = neighbor;
                    } else if (color[neighbor] === currColor) {
                        return false;
                    }
                }
            }
        }

        return true;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Component Discovery:** The outer loop checks all $V$ vertices once.
- **BFS Traversal:** Each vertex is colored and enqueued/dequeued at most once ($\mathcal{O}(V)$).
- **Edge Relaxation:** Every edge $\{u, v\}$ is inspected twice (once from $u$ and once from $v$), totaling $2E$ checks ($\mathcal{O}(E)$).
- **Total Time Complexity:** $\mathcal{O}(V + E)$, strictly linear and optimal.

### Space Complexity
- **`color` Array:** $V$ integers $\implies \mathcal{O}(V)$.
- **BFS Queue:** Holds at most $V$ vertices concurrently $\implies \mathcal{O}(V)$.
- **Total Auxiliary Space:** $\mathcal{O}(V)$, using $< 1\text{ MB}$ for $V = 5 \times 10^4$, with zero recursion stack overhead.

---

## 10. Edge Cases & Defensive Engineering

1. **Disconnected Graph (Multiple Components):**
   - If Component 1 is a tree (`true`) and Component 2 is a triangle (`false`), starting BFS solely from vertex `0` would wrongly return `true`. Looping over all `0 .. V - 1` guarantees every component is validated.
2. **Self-Loop (`u` in `adj[u]`):**
   - A self-loop is a cycle of odd length $1$ and can never be 2-colored. Because `color[u]` is already `0` or `1`, checking `neighbor == u` hits `color[neighbor] == color[curr]` and immediately returns `false`.
3. **Isolated Vertices (`adj[i] = []`):**
   - Each isolated vertex receives `color[i] = 0`, pushes/pops cleanly, and has zero conflicts $\implies$ `true`.
4. **Parallel / Duplicate Edges:**
   - Multiple edges between `u` and `v` force `color[v]` to always differ from `color[u]`. Handled seamlessly without extra tracking.
5. **Very Deep Linear Graphs ($V \le 10^5$):**
   - Iterative BFS completely eliminates call stack overflow hazards present in recursive DFS solutions.

---

## 11. Testing & Validation Matrix

| Test Case | Graph Topology (`adj`) | Expected | Verification Angle |
| :---: | :--- | :---: | :--- |
| **Ex 1** | `[[1], [0, 2], [1]]` | `true` | Simple linear path (tree) |
| **Ex 2** | `[[3, 2], [2], [0, 1, 3], [0, 2]]` | `false` | Triangle (odd cycle of length 3) |
| **Even Cycle** | `[[1, 3], [0, 2], [1, 3], [0, 2]]` | `true` | 4-cycle alternating colors |
| **Disconnected** | `[[1], [0], [3, 4], [2, 4], [2, 3]]` | `false` | Bipartite 1st component + odd-cycle 2nd component |
| **Self-Loop** | `[[0]]` | `false` | Cycle of length 1 |
| **Isolated Nodes** | `[[], []]` | `true` | Multiple components with zero edges |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Bipartite $\iff$ 2-Colorable $\iff$ No Odd Cycles:** All three definitions are mathematically equivalent for undirected graphs!
- **Color by Level Parity:** In BFS, every edge jumps between level $d$ and level $d + 1$ (opposite parity) unless an edge connects two nodes at the *same* BFS level—which immediately creates an odd cycle!
- **Single Array Trick:** Initializing `color` to `-1` handles both `visited` tracking and color assignment simultaneously (`0` and `1`), saving memory and keeping code clean.
