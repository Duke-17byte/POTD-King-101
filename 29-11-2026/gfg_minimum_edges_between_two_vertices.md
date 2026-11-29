# GeeksforGeeks Problem of the Day: Minimum Edges Between Two Vertices

- **Problem Link:** [GeeksforGeeks - Minimum Number of Edges Between Two Vertices](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)
- **Difficulty:** Easy
- **Topic Tags:** Graph Theory, Breadth-First Search (BFS), Shortest Path in Unweighted Graph, Queue, Traversal
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Microsoft, Google, Adobe, Cisco, Morgan Stanley)

---

## 1. Problem Statement

Given an unweighted graph represented by an adjacency list `adj`, where `adj[i]` contains a list of all vertices directly connected to vertex $i$ ($0 \le i < V$, where $V$ is the total number of vertices in the graph), find the **minimum number of edges** required to travel from a given source vertex $u$ to a destination vertex $v$.

If no path exists between vertex $u$ and vertex $v$, return `-1`.

### Mathematical Formulation
Let the graph be $G = (V, E)$, with vertex set $V = \{0, 1, \dots, |adj| - 1\}$ and edge set $E$.

A path from vertex $u$ to vertex $v$ is a sequence of vertices:
$$P = \langle w_0, w_1, w_2, \dots, w_k \rangle$$
such that:
1. $w_0 = u$ (source vertex)
2. $w_k = v$ (destination vertex)
3. $(w_i, w_{i+1}) \in E$ for all $0 \le i < k$

The number of edges in path $P$ is $k$. We must find:
$$d(u, v) = \min \{ k \mid P \text{ is a valid path from } u \text{ to } v \text{ with } k \text{ edges} \}$$

If no such walk exists, $d(u, v) = -1$.
If $u = v$, $d(u, v) = 0$.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `adj = [[1, 2], [0, 3], [0, 3], [1, 2]], u = 0, v = 3`
- **Output:** `2`
- **Explanation:**
  - Vertices: $\{0, 1, 2, 3\}$.
  - Edges from $0$: connected to $1$ and $2$.
  - Possible paths:
    - Path 1: $0 \to 1 \to 3$ (length: 2 edges)
    - Path 2: $0 \to 2 \to 3$ (length: 2 edges)
  - Minimum number of edges $= 2$.

#### Graph Topology Visualization:
```
       (0)  [Distance = 0]
      /   \
     /     \
   (1)     (2)  [Distance = 1]
     \     /
      \   /
       (3)  [Distance = 2]

BFS Level Exploration:
Level 0: {0}
Level 1: {1, 2}
Level 2: {3} -> Destination reached! Minimum edges = 2
```

---

### Example 2 (Direct Edge)
- **Input:** `adj = [[1, 3], [0, 2], [1, 3], [0, 2]], u = 0, v = 1`
- **Output:** `1`
- **Explanation:**
  - Direct edge $(0, 1)$ exists.
  - Path: $0 \to 1$.
  - Minimum number of edges $= 1$.

---

### Example 3 (Disconnected Components)
- **Input:** `adj = [[1], [0], [3], [2]], u = 0, v = 3`
- **Output:** `-1`
- **Explanation:**
  - Component 1: $\{0, 1\}$
  - Component 2: $\{2, 3\}$
  - Starting from vertex $0$, only $\{0, 1\}$ can be reached.
  - Vertex $3$ is unreachable from vertex $0 \implies$ return `-1`.

```
Component 1:        Component 2:
  (0)-------(1)       (2)-------(3)
   ▲                   ▲
 Source u=0          Target v=3

No path connects Component 1 and Component 2.
Output: -1
```

---

### Example 4 (Trivial Case: $u = v$)
- **Input:** `adj = [[1], [0]], u = 0, v = 0`
- **Output:** `0`
- **Explanation:**
  - Source and destination vertices are identical.
  - 0 edges are traversed $\implies$ return `0`.

---

## 3. Constraints & Scale Analysis

| Parameter | Constraint Range | Algorithmic Impact & Complexity Budget |
| :--- | :--- | :--- |
| **Vertices ($V = |adj|$)** | $1 \le V \le 10^5$ | Linear graph traversals $\mathcal{O}(V + E)$ run in $< 25\text{ ms}$. |
| **Edges ($E$)** | $0 \le E \le 2 \times 10^5$ | Adjacency lists store up to $2 \times 10^5$ edges. |
| **Source & Destination ($u, v$)** | $0 \le u, v < V$ | Guaranteed valid vertex indices within $[0, V - 1]$. |
| **Edge Weights** | Uniform ($1$ each) | BFS is strictly optimal; no need for Dijkstra ($\mathcal{O}(E \log V)$) or Bellman-Ford. |
| **Memory Allocation** | $V$ vertices | Distance array requires $V \times 4\text{ bytes} \approx 400\text{ KB}$. |

---

## 4. Key Insights & Algorithmic Design

### Why Breadth-First Search (BFS)?
In an unweighted graph, all edges have equal cost (1 edge traversal).
- **Property of BFS:** BFS visits vertices in strictly non-decreasing order of their distance from the source vertex $u$.
  - All vertices at distance 1 are visited before any vertex at distance 2.
  - All vertices at distance 2 are visited before any vertex at distance 3, and so on.
- **Optimality:** The first time destination vertex $v$ is popped (or enqueued) from the queue, the level at which it is discovered is guaranteed to be the shortest path from $u$.

### BFS Level Progression:
```
  [Source u]  <-- Level 0 (dist = 0)
     │
     ├──► [Neighbors of u]  <-- Level 1 (dist = 1)
     │       │
     │       ├──► [Neighbors of Level 1]  <-- Level 2 (dist = 2)
     │       │       │
     │       │       └──► [Destination v]  <-- Level d (dist = d)
```

### Early Termination Optimization
Rather than pushing $v$ to the queue and waiting for it to be popped, we can check if `neighbor == v` immediately before enqueuing:
- If `neighbor == v`, we immediately return `dist[curr] + 1`.
- This avoids unnecessary queue operations and finishes the algorithm the instant the destination is sighted.

---

## 5. Flowchart

```mermaid
flowchart TD
    A[Start: adj, u, v] --> B{u == v?}
    B -->|Yes| C[Return 0]
    B -->|No| D[Initialize dist array with -1]
    D --> E[Initialize Queue q; Push u; dist[u] = 0]
    E --> F{Queue is empty?}
    F -->|Yes| G[Return -1]
    F -->|No| H[Pop curr from Queue]
    H --> I[Iterate through each neighbor in adj[curr]]
    I --> J{dist[neighbor] == -1?}
    J -->|No: Already visited| K[Continue to next neighbor]
    J -->|Yes: Unvisited| L[dist[neighbor] = dist[curr] + 1]
    L --> M{neighbor == v?}
    M -->|Yes| N[Return dist[neighbor]]
    M -->|No| O[Push neighbor to Queue]
    O --> K
    K --> P{More neighbors?}
    P -->|Yes| I
    P -->|No| F
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive DFS / Recursive Backtracking | Dijkstra's Algorithm | Breadth-First Search (BFS) [Optimal] |
| :--- | :--- | :--- | :--- |
| **Strategy** | Explores every path exhaustively | Priority Queue on edge weights | FIFO Queue level-by-level traversal |
| **Time Complexity** | $\mathcal{O}(V!)$ or $\mathcal{O}(2^V)$ in cyclic graphs | $\mathcal{O}((V + E) \log V)$ | $\mathcal{O}(V + E)$ (Linear) |
| **Space Complexity** | $\mathcal{O}(V)$ call stack depth | $\mathcal{O}(V)$ heap + distance array | $\mathcal{O}(V)$ queue + distance array |
| **Cycle Handling** | Requires complex visited backtracking | Handled via distance relaxations | Handled trivially via `dist` array |
| **Worst-Case Runtime** | TLE on dense graphs | $\approx 60\text{ ms}$ | $< 15\text{ ms}$ |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive DFS (Exhaustive Path Search - Exponential / TLE)
```text
function findMinEdgesDFS(adj, u, v):
    if u == v:
        return 0
        
    visited = array of size V filled with false
    minDistance = INFINITY
    
    function dfs(curr, target, currentEdges):
        if curr == target:
            minDistance = min(minDistance, currentEdges)
            return
            
        visited[curr] = true
        for neighbor in adj[curr]:
            if not visited[neighbor]:
                dfs(neighbor, target, currentEdges + 1)
        visited[curr] = false // Backtrack
        
    dfs(u, v, 0)
    return minDistance == INFINITY ? -1 : minDistance
```

### Method 2: Standard BFS (Optimal - Pro)
```text
function minEdges(adj, u, v):
    if u == v:
        return 0
        
    V = len(adj)
    dist = array of size V filled with -1
    queue = empty FIFO queue
    
    dist[u] = 0
    queue.push(u)
    
    while queue is not empty:
        curr = queue.pop()
        
        for neighbor in adj[curr]:
            if dist[neighbor] == -1: // First time seeing this vertex
                dist[neighbor] = dist[curr] + 1
                if neighbor == v:
                    return dist[neighbor]
                queue.push(neighbor)
                
    return -1 // Unreachable
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    /**
     * Computes the minimum number of edges between vertices u and v using BFS.
     * 
     * @param adj Adjacency list representation of the graph
     * @param u   Source vertex
     * @param v   Destination vertex
     * @return    Minimum edges to reach v from u, or -1 if unreachable
     */
    public int minEdges(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        // Trivial case: source is identical to destination
        if (u == v) {
            return 0;
        }

        int n = adj.size();
        int[] dist = new int[n];
        Arrays.fill(dist, -1);

        // Array-based circular queue or ArrayDeque for high-performance BFS
        int[] queue = new int[n];
        int head = 0, tail = 0;

        // Initialize source
        dist[u] = 0;
        queue[tail++] = u;

        while (head < tail) {
            int curr = queue[head++];

            for (int neighbor : adj.get(curr)) {
                // If vertex has not been visited yet
                if (dist[neighbor] == -1) {
                    dist[neighbor] = dist[curr] + 1;

                    // Early exit upon reaching destination
                    if (neighbor == v) {
                        return dist[neighbor];
                    }

                    queue[tail++] = neighbor;
                }
            }
        }

        // Destination was not reached in the connected component
        return -1;
    }
}
```

---

### Python3

```python
from collections import deque

class Solution:
    def minEdges(self, adj: list[list[int]], u: int, v: int) -> int:
        """
        Computes the minimum number of edges between u and v using BFS.
        """
        # Trivial case: source is destination
        if u == v:
            return 0

        n = len(adj)
        dist = [-1] * n

        # Initialize BFS queue
        queue = deque([u])
        dist[u] = 0

        while queue:
            curr = queue.popleft()

            for neighbor in adj[curr]:
                if dist[neighbor] == -1:
                    dist[neighbor] = dist[curr] + 1
                    # Early termination
                    if neighbor == v:
                        return dist[neighbor]
                    queue.append(neighbor)

        return -1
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
     * @brief Computes the minimum edges between u and v via Breadth-First Search.
     * @param adj Adjacency list of the graph
     * @param u   Source vertex
     * @param v   Destination vertex
     * @return Minimum edges, or -1 if unreachable
     */
    int minEdges(vector<vector<int>> &adj, int u, int v) {
        if (u == v) {
            return 0;
        }

        const int n = static_cast<int>(adj.size());
        vector<int> dist(n, -1);
        queue<int> q;

        dist[u] = 0;
        q.push(u);

        while (!q.empty()) {
            int curr = q.front();
            q.pop();

            for (int neighbor : adj[curr]) {
                if (dist[neighbor] == -1) {
                    dist[neighbor] = dist[curr] + 1;
                    if (neighbor == v) {
                        return dist[neighbor];
                    }
                    q.push(neighbor);
                }
            }
        }

        return -1;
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
    /// Computes the minimum number of edges between two vertices u and v using BFS.
    /// </summary>
    public int minEdges(List<List<int>> adj, int u, int v) {
        if (u == v) {
            return 0;
        }

        int n = adj.Count;
        int[] dist = new int[n];
        for (int i = 0; i < n; i++) {
            dist[i] = -1;
        }

        Queue<int> queue = new Queue<int>();
        dist[u] = 0;
        queue.Enqueue(u);

        while (queue.Count > 0) {
            int curr = queue.Dequeue();

            foreach (int neighbor in adj[curr]) {
                if (dist[neighbor] == -1) {
                    dist[neighbor] = dist[curr] + 1;
                    if (neighbor == v) {
                        return dist[neighbor];
                    }
                    queue.Enqueue(neighbor);
                }
            }
        }

        return -1;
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
 * @returns {number}
 */
class Solution {
    minEdges(adj, u, v) {
        if (u === v) {
            return 0;
        }

        const n = adj.length;
        const dist = new Int32Array(n).fill(-1);

        // High-performance typed array queue
        const queue = new Int32Array(n);
        let head = 0;
        let tail = 0;

        dist[u] = 0;
        queue[tail++] = u;

        while (head < tail) {
            const curr = queue[head++];
            const neighbors = adj[curr];
            const len = neighbors.length;

            for (let i = 0; i < len; i++) {
                const neighbor = neighbors[i];
                if (dist[neighbor] === -1) {
                    dist[neighbor] = dist[curr] + 1;
                    if (neighbor === v) {
                        return dist[neighbor];
                    }
                    queue[tail++] = neighbor;
                }
            }
        }

        return -1;
    }
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Vertex Traversal:** Every vertex is enqueued and dequeued at most once: $\mathcal{O}(V)$.
- **Edge Traversal:** For each dequeued vertex $curr$, all its outgoing edges are scanned:
  $$\sum_{w \in V} \text{deg}(w) = 2E \text{ (undirected)} \quad \text{or} \quad E \text{ (directed)}$$
- **Total Time Complexity:** $\mathcal{O}(V + E)$, strictly optimal as every edge and vertex is examined at most once.

### Space Complexity
- **Distance Array (`dist`):** $\mathcal{O}(V)$ auxiliary space to track distances and visited state.
- **Queue Storage:** At most $V$ vertices in the BFS queue at any given instant: $\mathcal{O}(V)$.
- **Total Space Complexity:** $\mathcal{O}(V)$, requiring $< 2\text{ MB}$ for $V = 10^5$.

---

## 10. Edge Cases & Defensive Engineering

1. **$u = v$ (Source equals Destination):**
   - The path length is zero ($0$ edges). Handled upfront by `if (u == v) return 0;`.
2. **Disconnected Components ($v$ unreachable):**
   - The BFS completes and the queue empties without reaching $v$. The function gracefully returns `-1`.
3. **Sparse / Dense Graphs:**
   - Works uniformly whether $E = 0$ (isolated vertices) or $E = \mathcal{O}(V^2)$.
4. **Self-Loops and Parallel Edges:**
   - If an edge $(w, w)$ or duplicate edge exists in `adj[w]`, `dist[w]` is already set $\ge 0$, so self-loops and duplicate edges are skipped in $\mathcal{O}(1)$ time.
5. **Linear Chain (Worst-Case Depth):**
   - Graph forms a simple line $0 \to 1 \to \dots \to n-1$. BFS explores iteratively without recursion, eliminating any risk of stack overflow.

---

## 11. Testing & Validation Matrix

| Test Case | `adj` | `u` | `v` | Expected | Key Verification Angle |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Ex 1** | `[[1, 2], [0, 3], [0, 3], [1, 2]]` | `0` | `3` | `2` | Diamond graph with multiple shortest paths |
| **Ex 2** | `[[1, 3], [0, 2], [1, 3], [0, 2]]` | `0` | `1` | `1` | Direct adjacent edge |
| **Ex 3** | `[[1], [0], [3], [2]]` | `0` | `3` | `-1` | Disconnected components |
| **Ex 4** | `[[1], [0]]` | `0` | `0` | `0` | Source equals destination |
| **Star Graph** | Center 0 connected to 1, 2, 3, 4 | `1` | `4` | `2` | Traverses through central hub: $1 \to 0 \to 4$ |
| **Large Line** | $10^5$ vertices connected sequentially | `0` | $10^5-1$ | $10^5-1$ | Verifies performance on maximum path length |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Unweighted $\implies$ BFS:** Whenever a question asks for "minimum edges", "shortest path", or "minimum steps" in an unweighted graph, **always** think BFS first.
- **Single Source of Truth:** A single `dist` array initialized to `-1` serves as both the **distance tracker** and the **visited marker**, reducing memory overhead and eliminating boolean array sync bugs.
- **Early Termination:** Check `neighbor == v` inside the adjacency loop rather than waiting until it is popped from the queue. This saves enqueuing the last frontier.
