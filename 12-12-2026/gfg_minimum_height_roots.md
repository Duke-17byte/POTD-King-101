# GeeksforGeeks Problem of the Day: Minimum Height Roots

- **Problem Link:** [GeeksforGeeks - Minimum Height Roots](https://www.geeksforgeeks.org/problems/minimum-height-roots/1)
- **Difficulty:** Medium
- **Topic Tags:** Tree, Graph, Breadth-First Search (BFS), Topological Sort (Kahn's Algorithm), Tree Diameter, Centroids
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (FAANG/Tier-1 Tech)

---

## 1. Problem Statement

Given an undirected, connected, acyclic graph (a **tree**) with $V$ vertices numbered from $0$ to $V - 1$, represented by an adjacency list `adj[][]`:
- You may choose **any** vertex $r \in \{0, 1, \dots, V - 1\}$ as the root of the tree.
- The **height** of a rooted tree is defined as the maximum number of edges on the path from the root to any leaf node.

Your task is to find **all vertices** that, when chosen as the root, result in the **minimum possible height** among all possible rootings. Return these vertices in a list/array (any order).

---

## 2. Examples & Explanations

### Example 1
- **Input:** `adj = [[2], [2], [0, 1, 3], [2, 4], [3]]` ($V = 5$)
- **Output:** `[2, 3]`

#### Tree Structure & Height Comparison:
```text
Unrooted Tree:             Rooted at 2 (h = 2):       Rooted at 0 (h = 3):
    0                          2                          0
     \                       / | \                        |
      2 --- 3 --- 4         0  1  3                       2
     /                             \                     / \
    1                               4                   1   3
                                                             \
                                                              4
```
- Rooting at **`2`** gives max distance `2` (to `4`).
- Rooting at **`3`** gives max distance `2` (to `0` and `1`).
- Rooting at **`0`**, **`1`**, or **`4`** gives max distance `3`.
- Thus, the Minimum Height Roots (MHRs) are **`[2, 3]`** with minimum height `2`.

---

### Example 2 (Star Graph)
- **Input:** `adj = [[1, 2, 3], [0], [0], [0]]` ($V = 4$)
- **Output:** `[0]`

```text
      1
      |
  2 - 0 - 3
```
- Rooting at **`0`** gives height `1` (all other nodes are direct children).
- Rooting at `1`, `2`, or `3` gives height `2`.
- Thus, the only Minimum Height Root is **`[0]`**.

---

## 3. Constraints

- $1 \le V = \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[i][j] < V$
- The input graph is guaranteed to be a valid undirected tree ($V - 1$ edges, connected, no cycles, no self-loops).
- **Expected Time Complexity:** $\mathcal{O}(V)$
- **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 4. Visual Architecture & Mathematical Intuition

### Theorem 1: Why at Most 2 Minimum Height Roots Exist (Tree Center Theorem)

> **Theorem:**  
> Let $D$ be the **diameter** (longest simple path) of a tree, with length $d$ edges.  
> 1. For **any** chosen root $r$, the height of the tree is at least $\lceil d / 2 \rceil$.  
> 2. The minimum height $\lceil d / 2 \rceil$ is achieved **if and only if** $r$ is a **center** (midpoint) of the longest path:
>    - If $d$ is **even** (odd number of vertices on the diameter), there is **1 unique center**.
>    - If $d$ is **odd** (even number of vertices on the diameter), there are **2 adjacent centers**.
> 3. A tree can **never** have 3 or more Minimum Height Roots.

### The Onion-Peeling Invariant (Topological Leaf Trimming)

How do we find the center(s) without explicitly computing the diameter?

Imagine **peeling an onion from the outside in**:
1. Every **leaf** (vertex with `degree == 1`) lies at an extreme end of the tree — it can never be a center when $V > 2$.
2. If we remove **all current leaves simultaneously** in a single wave, the tree's diameter shrinks by exactly $2$ (one edge from each end), while its **center(s) remain completely invariant**.
3. Repeating this layer-by-layer trimming (just like **Kahn's Topological Sort**) until **$\le 2$ vertices remain** guarantees that the surviving $1$ or $2$ vertices are the exact Minimum Height Roots!

```mermaid
flowchart LR
    subgraph Initial ["Initial Tree (V = 5)"]
        direction TB
        N0((0)) --- N2((2))
        N1((1)) --- N2
        N2 --- N3((3))
        N3 --- N4((4))
    end

    subgraph Wave1 ["Wave 1: Peel Leaves (deg == 1)"]
        direction TB
        L0((0: Peeled))
        L1((1: Peeled))
        L4((4: Peeled))
        C2((2: deg 3 -> 1)) --- C3((3: deg 2 -> 1))
    end

    subgraph Final ["Remaining <= 2 Nodes"]
        direction TB
        R2((2)) --- R3((3))
    end

    Initial -->|"Remove {0, 1, 4}"| Wave1
    Wave1 -->|"remaining = 2 <= 2: STOP"| Final

    style N0 fill:#E53935,stroke:#B71C1C,color:#fff
    style N1 fill:#E53935,stroke:#B71C1C,color:#fff
    style N4 fill:#E53935,stroke:#B71C1C,color:#fff
    style L0 fill:#CFD8DC,stroke:#607D8B,color:#37474F
    style L1 fill:#CFD8DC,stroke:#607D8B,color:#37474F
    style L4 fill:#CFD8DC,stroke:#607D8B,color:#37474F
    style C2 fill:#F57C00,stroke:#E65100,color:#fff
    style C3 fill:#F57C00,stroke:#E65100,color:#fff
    style R2 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R3 fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1**: `adj = [[2], [2], [0, 1, 3], [2, 4], [3]]` ($V = 5$).

1. **Initialization:**
   - Compute degrees: `deg = [1, 1, 3, 2, 1]`
   - `remaining = 5`
   - Push all leaves (`deg[i] == 1`) into `queue`: `queue = [0, 1, 4]`

2. **Wave-by-Wave Execution:**

| Wave | `remaining` (Start) | Leaves in Current Layer | Neighbor Degree Updates | New Leaves Enqueued | `remaining` (End) |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **1** | `5 > 2` | `0`, `1`, `4` (`size = 3`) | • Pop `0`: `deg[2]` $3 \to 2$<br>• Pop `1`: `deg[2]` $2 \to 1$ (**Leaf!**)<br>• Pop `4`: `deg[3]` $2 \to 1$ (**Leaf!**) | `queue = [2, 3]` | `5 - 3 = 2` |
| **Stop** | `2 <= 2` | Loop terminates! | — | — | **`[2, 3]`** |

3. **Result:** Drain `queue` $\to$ **`[2, 3]`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start([Start: minHeightRoot adj]) --> CheckSmall{"V <= 2 ?"}
    CheckSmall -- "Yes" --> ReturnAll["Return [0] if V=1, or [0, 1] if V=2"]
    ReturnAll --> End([End])

    CheckSmall -- "No (V >= 3)" --> Init["Compute degree[i] = adj[i].size()<br/>remaining = V<br/>Enqueue all i where degree[i] == 1"]
    Init --> OuterLoop{"remaining > 2 ?"}

    OuterLoop -- "Yes" --> PopWave["layerSize = queue.size()<br/>remaining -= layerSize"]
    PopWave --> InnerLoop["For each u in current layer:<br/>  For each v in adj[u]:<br/>    degree[v]--<br/>    if degree[v] == 1: enqueue(v)"]
    InnerLoop --> OuterLoop

    OuterLoop -- "No (1 or 2 nodes left)" --> Collect["Collect all remaining nodes from queue"]
    Collect --> RetResult["Return result"]
    RetResult --> End

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style End fill:#1E88E5,stroke:#0D47A1,color:#fff
    style CheckSmall fill:#F57C00,stroke:#E65100,color:#fff
    style OuterLoop fill:#F57C00,stroke:#E65100,color:#fff
    style Init fill:#546E7A,stroke:#263238,color:#fff
    style PopWave fill:#43A047,stroke:#1B5E20,color:#fff
    style InnerLoop fill:#43A047,stroke:#1B5E20,color:#fff
    style Collect fill:#0288D1,stroke:#01579B,color:#fff
    style RetResult fill:#2E7D32,stroke:#1B5E20,color:#fff
    style ReturnAll fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive (BFS/DFS from Every Vertex)
- **Concept:** Treat each vertex $i \in [0, V - 1]$ as the root, run a full BFS/DFS to compute the maximum depth $h_i$, and return all vertices with $h_i = \min_j h_j$.
- **Why it fails:** Takes $\mathcal{O}(V^2)$ time. For $V = 10^5$, this requires $\sim 10^{10}$ operations $\to$ **Time Limit Exceeded (TLE)**.
- **Pseudocode:**
```text
function minHeightRoot_Naive(adj):
    V = size(adj)
    minH = INFINITY
    ans = []
    for root from 0 to V - 1:
        h = bfsHeight(root, adj)   // O(V) per root
        if h < minH:
            minH = h
            ans = [root]
        else if h == minH:
            ans.append(root)
    return ans
```

---

### Method 2: Better (Tree DP / In-Out Rerooting DP)
- **Concept:** Perform two DFS passes:
  1. **Bottom-up DFS:** Compute the top-2 deepest subtree heights (`down1[u]`, `down2[u]`) for every node `u`.
  2. **Top-down DFS:** Propagate the longest path coming from the parent (`up[u]`) to compute the true height when rooted at `u`: $\text{height}[u] = \max(\text{down1}[u], \text{up}[u])$.
- **Trade-off:** Optimal $\mathcal{O}(V)$ time, and useful if an interviewer asks for the **exact height of every vertex**, but requires recursive DFS (risking stack overflow on skewed trees of size $10^5$ unless written iteratively) and more state arrays.
- **Pseudocode:**
```text
function minHeightRoot_RerootDP(adj):
    // Pass 1 (Post-order): compute down1[u] & down2[u] (top 2 child heights)
    // Pass 2 (Pre-order): compute up[v] using parent's up[u] and sibling's down1
    // height[u] = max(down1[u], up[u])
    // Return all u where height[u] == min(height)
```

---

### Method 3: Alternative Pro (Two-BFS Diameter Midpoint)
- **Concept:** Find the tree's diameter in two BFS passes:
  1. Run BFS from node `0` to find the farthest node `A`.
  2. Run BFS from node `A` (recording `parent[]`) to find the farthest node `B`.
  3. Reconstruct the path `B -> ... -> A` and return the middle `1` (odd length) or `2` (even length) nodes.
- **Trade-off:** $\mathcal{O}(V)$ time and iterative, but requires 2 full graph traversals and path reconstruction.

---

### Method 4: Gold-Standard Pro (Topological Leaf Trimming / Kahn's BFS)
- **The Core Strategy:**
  - Handle $V \le 2$ immediately (every vertex is an MHR).
  - Compute `degree[i]` for all vertices and enqueue all leaves (`degree[i] == 1`).
  - Repeatedly peel the current layer of leaves (`remaining -= layerSize`), decrementing neighbor degrees and enqueuing newly formed leaves.
  - Stop as soon as `remaining <= 2`; the remaining items in the queue are the exact MHRs.
- **Why it is the Gold Standard:**
  - Single-pass $\mathcal{O}(V)$ time, $\mathcal{O}(V)$ space.
  - Completely **iterative** (zero recursion stack overflow risk for $V = 10^5$).
  - Clean, concise, and universally expected in coding interviews.
- **Pseudocode:**
```text
function minHeightRoot_Optimal(adj):
    V = size(adj)
    if V <= 2:
        return [0 .. V - 1]

    degree = array of size V
    queue = empty Queue
    for i from 0 to V - 1:
        degree[i] = size(adj[i])
        if degree[i] == 1:
            queue.push(i)

    remaining = V
    while remaining > 2:
        layerSize = queue.size()
        remaining -= layerSize
        for i from 0 to layerSize - 1:
            u = queue.pop()
            for v in adj[u]:
                degree[v] -= 1
                if degree[v] == 1:
                    queue.push(v)

    return all elements remaining in queue
```

---

## 8. Complexity Comparison Table

| Metric | Method 1: Naive (All-Roots BFS) | Method 2: Rerooting DP | Method 3: Two-BFS Diameter | Method 4: Pro (Leaf Trimming BFS) |
| :--- | :--- | :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(V^2)$ | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ | $\mathbf{\mathcal{O}(V)}$ |
| **Auxiliary Space** | $\mathcal{O}(V)$ | $\mathcal{O}(V)$ (plus call stack) | $\mathcal{O}(V)$ | $\mathbf{\mathcal{O}(V)}$ |
| **Recursion Stack Risk** | None (if BFS) | High on $10^5$ skewed tree | None (iterative) | **None (iterative)** |
| **Graph Passes** | $V$ passes | 2 DFS passes | 2 BFS passes + path trace | **1 topological pass** |
| **Interview Verdict** | TLE on large inputs | Good if all heights needed | Solid alternative | **Gold Standard (Best Overall)** |

---

## 9. Comprehensive Corner Cases Handled

1. **Single-Node Tree ($V = 1$, `adj = [[]]`):**
   - Node `0` has `degree[0] == 0` (not `1`!).
   - Without the `V <= 2` guard, `queue` would be empty and the algorithm would wrongly return `[]`.
   - With `if (V <= 2)`, it immediately returns `[0]`.
2. **Two-Node Tree ($V = 2$, `adj = [[1], [0]]`):**
   - Both nodes have height `1`. The `V <= 2` guard immediately returns `[0, 1]`.
3. **Skewed Line / Path Graph ($V = 10^5$):**
   - Iterative BFS avoids `StackOverflowError` / `RecursionError` that recursive DFS solutions hit at depth $10^5$.
4. **Star Graph ($1$ center, $V - 1$ leaves):**
   - Wave 1 peels all $V - 1$ leaves at once; `remaining` drops from $V$ to $1$, loop stops, returns `[center]`.
5. **JavaScript `Array.shift()` Trap:**
   - Using `queue.shift()` in JS takes $\mathcal{O}(V)$ per pop ($\mathcal{O}(V^2)$ total). Our JS implementation uses an index pointer `head` for true $\mathcal{O}(1)$ dequeue and $\mathcal{O}(V)$ overall runtime.

---

## 10. Complete Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Queue;

class Solution {
    public ArrayList<Integer> minHeightRoot(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        ArrayList<Integer> result = new ArrayList<>();
        
        // Base cases: for 1 or 2 nodes, all nodes are minimum height roots
        if (v <= 2) {
            for (int i = 0; i < v; i++) {
                result.add(i);
            }
            return result;
        }
        
        int[] degree = new int[v];
        Queue<Integer> queue = new ArrayDeque<>();
        
        // Initialize degrees and enqueue all initial leaves (degree == 1)
        for (int i = 0; i < v; i++) {
            degree[i] = adj.get(i).size();
            if (degree[i] == 1) {
                queue.offer(i);
            }
        }
        
        int remaining = v;
        
        // Trim leaves layer by layer until 1 or 2 centroid nodes remain
        while (remaining > 2) {
            int layerSize = queue.size();
            remaining -= layerSize;
            
            for (int i = 0; i < layerSize; i++) {
                int u = queue.poll();
                for (int neighbor : adj.get(u)) {
                    degree[neighbor]--;
                    if (degree[neighbor] == 1) {
                        queue.offer(neighbor);
                    }
                }
            }
        }
        
        while (!queue.isEmpty()) {
            result.add(queue.poll());
        }
        return result;
    }
}
```

---

### Python3

```python
from collections import deque


class Solution:
    def minHeightRoot(self, adj: list[list[int]]) -> list[int]:
        v = len(adj)
        # Base cases: for 1 or 2 nodes, every node is a minimum height root
        if v <= 2:
            return list(range(v))

        degree = [len(neighbors) for neighbors in adj]
        queue = deque(i for i in range(v) if degree[i] == 1)

        remaining = v
        # Peel leaves wave by wave until <= 2 nodes remain
        while remaining > 2:
            layer_size = len(queue)
            remaining -= layer_size

            for _ in range(layer_size):
                u = queue.popleft()
                for neighbor in adj[u]:
                    degree[neighbor] -= 1
                    if degree[neighbor] == 1:
                        queue.append(neighbor)

        return list(queue)
```

---

### C++ (17)

```cpp
#include <queue>
#include <vector>

using namespace std;

class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        int v = static_cast<int>(adj.size());
        vector<int> result;

        // Base cases: for 1 or 2 nodes, all nodes are minimum height roots
        if (v <= 2) {
            for (int i = 0; i < v; ++i) {
                result.push_back(i);
            }
            return result;
        }

        vector<int> degree(v, 0);
        queue<int> q;

        // Initialize degrees and push all initial leaves
        for (int i = 0; i < v; ++i) {
            degree[i] = static_cast<int>(adj[i].size());
            if (degree[i] == 1) {
                q.push(i);
            }
        }

        int remaining = v;

        // Trim outer leaf layers until at most 2 centroid nodes remain
        while (remaining > 2) {
            int layerSize = static_cast<int>(q.size());
            remaining -= layerSize;

            for (int i = 0; i < layerSize; ++i) {
                int u = q.front();
                q.pop();

                for (int neighbor : adj[u]) {
                    if (--degree[neighbor] == 1) {
                        q.push(neighbor);
                    }
                }
            }
        }

        while (!q.empty()) {
            result.push_back(q.front());
            q.pop();
        }
        return result;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public List<int> minHeightRoot(List<List<int>> adj) {
        int v = adj.Count;
        List<int> result = new List<int>();

        // Base cases: for 1 or 2 nodes, all nodes are minimum height roots
        if (v <= 2) {
            for (int i = 0; i < v; i++) {
                result.Add(i);
            }
            return result;
        }

        int[] degree = new int[v];
        Queue<int> queue = new Queue<int>();

        // Initialize degrees and enqueue all initial leaves
        for (int i = 0; i < v; i++) {
            degree[i] = adj[i].Count;
            if (degree[i] == 1) {
                queue.Enqueue(i);
            }
        }

        int remaining = v;

        // Peel leaf layers until 1 or 2 centroid nodes remain
        while (remaining > 2) {
            int layerSize = queue.Count;
            remaining -= layerSize;

            for (int i = 0; i < layerSize; i++) {
                int u = queue.Dequeue();
                foreach (int neighbor in adj[u]) {
                    degree[neighbor]--;
                    if (degree[neighbor] == 1) {
                        queue.Enqueue(neighbor);
                    }
                }
            }
        }

        while (queue.Count > 0) {
            result.Add(queue.Dequeue());
        }
        return result;
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @returns {number[]}
 */
class Solution {
    minHeightRoot(adj) {
        const v = adj.length;

        // Base cases: for 1 or 2 nodes, all nodes are minimum height roots
        if (v <= 2) {
            const res = [];
            for (let i = 0; i < v; i++) res.push(i);
            return res;
        }

        const degree = new Int32Array(v);
        const queue = [];
        let head = 0;

        // Initialize degrees and collect all initial leaves
        for (let i = 0; i < v; i++) {
            degree[i] = adj[i].length;
            if (degree[i] === 1) {
                queue.push(i);
            }
        }

        let remaining = v;

        // Trim leaves layer by layer using index pointer for O(1) dequeue
        while (remaining > 2) {
            const layerSize = queue.length - head;
            remaining -= layerSize;

            for (let i = 0; i < layerSize; i++) {
                const u = queue[head++];
                const neighbors = adj[u];
                for (let j = 0; j < neighbors.length; j++) {
                    const neighbor = neighbors[j];
                    if (--degree[neighbor] === 1) {
                        queue.push(neighbor);
                    }
                }
            }
        }

        return queue.slice(head);
    }
}
```
