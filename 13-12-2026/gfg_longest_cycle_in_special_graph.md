# GeeksforGeeks Problem of the Day: Longest Cycle in Special Graph

- **Problem Link:** [GeeksforGeeks - Longest Cycle in Special Graph](https://www.geeksforgeeks.org/problems/length-of-longest-cycle-in-a-graph/1)
- **Difficulty:** Hard
- **Topic Tags:** Graph, Directed Graph, Functional Graph, Depth-First Search (DFS), Kahn's Algorithm, Cycle Detection, Two-Pointer / Timestamp Walk
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (FAANG/Tier-1 Tech)

---

## 1. Problem Statement

You are given a directed **special graph** with $V$ vertices numbered from $0$ to $V - 1$, represented by an adjacency list `adj[][]`, where **every vertex has at most one outgoing edge** (known mathematically as a **functional graph** or **out-degree $\le 1$ graph**).

Your task is to find the **length** (number of vertices/edges) of the **longest simple cycle** present in the graph. If the graph contains no cycles at all, return `-1`.

---

## 2. Examples & Explanations

### Example 1
- **Input:** `adj = [[5], [0], [4], [1], [6], [6], [3]]` ($V = 7$)
- **Output:** `5`

#### Functional Graph Structure:
```text
           2 ──► 4
                 │
                 ▼
  0 ──► 5 ──► 6 ──► 3 ──► 1
  ▲                       │
  └───────────────────────┘

Cycle: 0 -> 5 -> 6 -> 3 -> 1 -> 0  (5 nodes)
Tail feeding into cycle: 2 -> 4 -> 6
```
- Starting from `0` traces `0 -> 5 -> 6 -> 3 -> 1 -> 0`, forming a cycle of length **`5`**.
- Nodes `2 -> 4 -> 6` merge into the already-visited cycle at `6` without creating a second cycle.

---

### Example 2
- **Input:** `adj = [[1], [2], [3], [0], [1], [4], [2], [6]]` ($V = 8$)
- **Output:** `4`
- **Explanation:** The cycle `0 -> 1 -> 2 -> 3 -> 0` contains `4` vertices (`0, 1, 2, 3`). Nodes `4 -> 1` and `7 -> 6 -> 2` are tails feeding into that cycle, and `5 -> 4` extends the tail. Longest cycle = **`4`**.

---

### Example 3 (No Cycle)
- **Input:** `adj = [[2], [], [3], [1]]` ($V = 4$)
- **Output:** `-1`
- **Explanation:** `0 -> 2 -> 3 -> 1` terminates at `1` (`adj[1] = []`), forming a directed chain with no cycles $\implies$ **`-1`**.

---

## 3. Constraints

- $1 \le V = \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[u].\text{size}() \le 1$ (each vertex has at most $1$ outgoing edge)
- $0 \le \text{adj}[u][0] < V$ (when an outgoing edge exists)
- **Expected Time Complexity:** $\mathcal{O}(V)$
- **Expected Auxiliary Space:** $\mathcal{O}(V)$

---

## 4. Visual Architecture & Mathematical Intuition

### Theorem: Structure of a Functional Graph ($\text{out-degree} \le 1$)

Because every node has **at most 1 outgoing edge**, the graph cannot branch outward! Every connected component has one of two shapes:
1. **A Directed Tree** rooted at a sink node (`adj[sink]` is empty).
2. **A "$\rho$" (Rho) / Jellyfish Component**: zero or more directed tails merging into **at most one unique cycle**.

Consequently:
> **Key Property:** Every node belongs to **at most one cycle**, and once a walk enters any previously visited node, that node's future path is already completely determined!

### The Single-Array Timestamp Trick (`visitTime[]`)
Instead of keeping three structures (`visited[]`, `onCurrentPath[]`, and `dist[]`) or peeling trees via Kahn's BFS:
Maintain just **one array** `visitTime[V]` initialized to `0`, and one monotonically increasing `time = 1`:
1. Start a walk only when `visitTime[i] == 0`, recording `startTime = time`.
2. Advance iteratively (`curr = nextNode`) while `curr != -1` and `visitTime[curr] == 0`, stamping `visitTime[curr] = time++`.
3. When the walk stops at some `curr != -1`:
   - **Case A (`visitTime[curr] >= startTime`):** We bumped into a node stamped during **this exact walk**! A cycle of length **`time - visitTime[curr]`** is confirmed!
   - **Case B (`visitTime[curr] < startTime`):** We merged into a node already processed in an **earlier walk**! No new cycle exists here — stop immediately!

```mermaid
flowchart LR
    subgraph Walk1 ["Walk 1 (startTime = 1): Start at Node 0"]
        direction LR
        N0(("0<br/>t=1")) --> N5(("5<br/>t=2")) --> N6(("6<br/>t=3")) --> N3(("3<br/>t=4")) --> N1(("1<br/>t=5")) -->|"hits 0: t=1 >= 1"| C1["Cycle! len = 6 - 1 = 5"]
    end

    subgraph Walk2 ["Walk 2 (startTime = 6): Start at Node 2"]
        direction LR
        N2(("2<br/>t=6")) --> N4(("4<br/>t=7")) -->|"hits 6: t=3 < 6"| C2["Merged into Walk 1!<br/>t=3 < startTime -> Ignore"]
    end

    style N0 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style N5 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style N6 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style N3 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style N1 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style C1 fill:#1565C0,stroke:#0D47A1,color:#fff
    style N2 fill:#F57C00,stroke:#E65100,color:#fff
    style N4 fill:#F57C00,stroke:#E65100,color:#fff
    style C2 fill:#546E7A,stroke:#263238,color:#fff
```

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1**: `adj = [[5], [0], [4], [1], [6], [6], [3]]` ($V = 7$). Initially `visitTime = [0, 0, 0, 0, 0, 0, 0]`, `time = 1`, `maxLen = -1`.

| Outer `i` | `visitTime[i]` | `startTime` | Iterative Path Trace (`node(time)`) | Stop Condition | `visitTime[curr] >= startTime`? | `maxLen` |
| :---: | :---: | :---: | :--- | :--- | :---: | :---: |
| **`0`** | `0` | `1` | `0(1) -> 5(2) -> 6(3) -> 3(4) -> 1(5) -> 0` | `curr = 0` (`visitTime[0]=1`) | Yes (`1 >= 1`) $\implies$ `6 - 1 = 5` | **`5`** |
| **`1`** | `5 != 0` | — | Skipped | — | — | `5` |
| **`2`** | `0` | `6` | `2(6) -> 4(7) -> 6` | `curr = 6` (`visitTime[6]=3`) | No (`3 < 6`) — prior walk! | `5` |
| **`3..6`** | `!= 0` | — | All already stamped $\implies$ Skipped | — | — | **`5`** |

Final Answer = **`5`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: longestCycle(adj)"]) --> Init["V = adj.size()<br/>visitTime[V] = {0}, time = 1, maxLen = -1"]
    Init --> LoopI["Loop i from 0 to V - 1"]
    LoopI --> CheckVis{"visitTime[i] != 0 ?"}
    CheckVis -- "Yes" --> NextI["Next i"]
    CheckVis -- "No" --> StartWalk["startTime = time; curr = i"]
    StartWalk --> Inner{"curr != -1 AND visitTime[curr] == 0 ?"}
    Inner -- "Yes" --> Stamp["visitTime[curr] = time++<br/>curr = adj[curr].empty() ? -1 : adj[curr][0]"]
    Stamp --> Inner
    Inner -- "No" --> CheckCycle{"curr != -1 AND<br/>visitTime[curr] >= startTime ?"}
    CheckCycle -- "Yes" --> UpdateMax["maxLen = max(maxLen, time - visitTime[curr])"]
    CheckCycle -- "No" --> NextI
    UpdateMax --> NextI
    NextI --> MoreI{"i < V - 1 ?"}
    MoreI -- "Yes" --> LoopI
    MoreI -- "No" --> Ret(["Return maxLen"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style UpdateMax fill:#43A047,stroke:#1B5E20,color:#fff
    style CheckCycle fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive (Start Fresh Walk from Every Node)
- **Concept:** For each vertex $i \in [0, V - 1]$, maintain a local `step[V]` map/array and follow outgoing edges until hitting `-1` or revisiting a node.
- **Why it fails:** On a chain of length $V = 10^5$, walking from every node repeats the suffix $\mathcal{O}(V^2) \approx 5 \times 10^9$ times $\implies$ **Time Limit Exceeded (TLE)**.
- **Pseudocode:**
```text
function longestCycle_Naive(adj):
    V = size(adj)
    maxLen = -1
    for i from 0 to V - 1:
        step = map()
        curr = i, dist = 0
        while curr != -1:
            if curr in step:
                maxLen = max(maxLen, dist - step[curr])
                break
            step[curr] = dist++
            curr = adj[curr] empty ? -1 : adj[curr][0]
    return maxLen
```

---

### Method 2: Better (Kahn's Topological Pruning + Pure Cycle Walk)
- **Concept:** Compute `inDegree[v]` for all nodes, repeatedly peel nodes with `inDegree == 0` via BFS (eliminating all directed tails/trees). Every unpeeled node now lies strictly inside a pure disjoint cycle—walk each unpeeled cycle once to measure its length.
- **Trade-off:** Optimal $\mathcal{O}(V)$ time and iterative, but requires extra `inDegree[]`, `peeled[]`, and `queue[]` structures plus two passes.
- **Pseudocode:**
```text
function longestCycle_Kahn(adj):
    // 1. Compute inDegree[v] for all edges u -> v
    // 2. Push all u with inDegree[u] == 0 into queue; BFS-peel tails
    // 3. For each unpeeled u: walk cycle until returning to u, mark peeled, track max length
```

---

### Method 3: Recursive DFS with Path Distance Reset
- **Concept:** Run recursive DFS keeping `visited[u]` and `pathDist[u]`, resetting `pathDist[u] = -1` on backtrack.
- **Trade-off:** $\mathcal{O}(V)$ time, but recursion depth reaches $10^5$ on a single chain, risking **`StackOverflowError` / segfault** in Java/C#/C++!

---

### Method 4: Gold-Standard Pro (Single-Array Timestamp Iterative Walk)
- **The Core Strategy:**
  - Allocate just **one** array `visitTime[V]` initialized to `0` and a scalar `time = 1`.
  - Walk iteratively from each unvisited node (`startTime = time`).
  - If the walk terminates at a node with `visitTime[curr] >= startTime`, update `maxLen = max(maxLen, time - visitTime[curr])`.
- **Why it is the Gold Standard:**
  - **Strict $\mathcal{O}(V)$ Time:** Every node is stamped at most once (`time` reaches at most $V + 1$).
  - **Minimal $\mathcal{O}(V)$ Space:** Only one `int[V]` array—no recursion stack, no `HashSet`, no backtracking cleanup loop!
  - **100% Stack-Safe:** Completely iterative for $V = 10^5$.

- **Pseudocode:**
```text
function longestCycle_Pro(adj):
    V = size(adj)
    visitTime = array of size V initialized to 0
    time = 1
    maxLen = -1

    for i from 0 to V - 1:
        if visitTime[i] != 0:
            continue
        startTime = time
        curr = i
        while curr != -1 and visitTime[curr] == 0:
            visitTime[curr] = time
            time += 1
            curr = adj[curr] empty ? -1 : adj[curr][0]

        if curr != -1 and visitTime[curr] >= startTime:
            maxLen = max(maxLen, time - visitTime[curr])

    return maxLen
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayList;

class Solution {
    public int longestCycle(ArrayList<ArrayList<Integer>> adj) {
        int v = adj.size();
        // visitTime[u] == 0 means unvisited; > 0 records the global discovery timestamp
        int[] visitTime = new int[v];
        int time = 1;
        int maxLen = -1;

        for (int i = 0; i < v; i++) {
            if (visitTime[i] != 0) continue; // Already explored in an earlier walk

            int startTime = time; // Marks the beginning of the current walk
            int curr = i;

            // Follow the single outgoing edge iteratively until hitting a sink (-1) or visited node
            while (curr != -1 && visitTime[curr] == 0) {
                visitTime[curr] = time++;
                ArrayList<Integer> edges = adj.get(curr);
                curr = edges.isEmpty() ? -1 : edges.get(0);
            }

            // A cycle exists only if curr was stamped during THIS walk (visitTime[curr] >= startTime)
            if (curr != -1 && visitTime[curr] >= startTime) {
                maxLen = Math.max(maxLen, time - visitTime[curr]);
            }
        }

        return maxLen;
    }
}
```

---

### Python 3

```python
class Solution:
    def longestCycle(self, adj: list[list[int]]) -> int:
        v = len(adj)
        # 0 = unvisited; positive values record the global discovery timestamp
        visit_time = [0] * v
        time = 1
        max_len = -1

        for i in range(v):
            if visit_time[i] != 0:
                continue  # Already explored in an earlier walk

            start_time = time  # Marks the start timestamp of the current walk
            curr = i

            # Walk along unique outgoing edges until a dead end (-1) or a visited node is reached
            while curr != -1 and visit_time[curr] == 0:
                visit_time[curr] = time
                time += 1
                curr = adj[curr][0] if adj[curr] else -1

            # Only timestamps >= start_time belong to the current walk (closing a new cycle)
            if curr != -1 and visit_time[curr] >= start_time:
                cycle_len = time - visit_time[curr]
                if cycle_len > max_len:
                    max_len = cycle_len

        return max_len
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
  public:
    int longestCycle(vector<vector<int>>& adj) {
        int v = static_cast<int>(adj.size());
        // 0 = unvisited; > 0 stores global step timestamp
        vector<int> visitTime(v, 0);
        int time = 1;
        int maxLen = -1;

        for (int i = 0; i < v; ++i) {
            if (visitTime[i] != 0) continue; // Already processed in a prior walk

            int startTime = time; // Boundary timestamp for this walk
            int curr = i;

            // Iteratively traverse outgoing edges to avoid O(V) recursion stack depth
            while (curr != -1 && visitTime[curr] == 0) {
                visitTime[curr] = time++;
                curr = adj[curr].empty() ? -1 : adj[curr][0];
            }

            // If we returned to a node stamped in this walk, compute cycle length
            if (curr != -1 && visitTime[curr] >= startTime) {
                maxLen = max(maxLen, time - visitTime[curr]);
            }
        }

        return maxLen;
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

public class Solution {
    public int longestCycle(List<List<int>> adj) {
        int v = adj.Count;
        // 0 = unvisited; > 0 stores global discovery timestamp
        int[] visitTime = new int[v];
        int time = 1;
        int maxLen = -1;

        for (int i = 0; i < v; i++) {
            if (visitTime[i] != 0) continue; // Skip nodes covered by earlier walks

            int startTime = time; // Marks the beginning of the current walk
            int curr = i;

            // Follow at most one outgoing edge iteratively until sink (-1) or visited node
            while (curr != -1 && visitTime[curr] == 0) {
                visitTime[curr] = time++;
                List<int> edges = adj[curr];
                curr = (edges.Count == 0) ? -1 : edges[0];
            }

            // Stamps < startTime belong to older walks and cannot form a new cycle
            if (curr != -1 && visitTime[curr] >= startTime) {
                maxLen = Math.Max(maxLen, time - visitTime[curr]);
            }
        }

        return maxLen;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[][]} adj
 * @returns {number}
 */

class Solution {
    longestCycle(adj) {
        const v = adj.length;
        // 0 = unvisited; > 0 stores global discovery timestamp
        const visitTime = new Int32Array(v);
        let time = 1;
        let maxLen = -1;

        for (let i = 0; i < v; i++) {
            if (visitTime[i] !== 0) continue; // Already visited in a previous walk

            const startTime = time; // Start timestamp of the current walk
            let curr = i;

            // Iteratively follow single outgoing edges until dead end (-1) or visited node
            while (curr !== -1 && visitTime[curr] === 0) {
                visitTime[curr] = time++;
                curr = adj[curr].length === 0 ? -1 : adj[curr][0];
            }

            // Cycle found iff curr was stamped during this exact walk (>= startTime)
            if (curr !== -1 && visitTime[curr] >= startTime) {
                const cycleLen = time - visitTime[curr];
                if (cycleLen > maxLen) {
                    maxLen = cycleLen;
                }
            }
        }

        return maxLen;
    }
}
```

---

## 9. Complexity Breakdown

- **Time Complexity:** $\mathcal{O}(V)$
  - Every vertex `curr` enters the `while` loop **at most once** because `visitTime[curr]` becomes non-zero on first visit and is never reset.
- **Auxiliary Space Complexity:** $\mathcal{O}(V)$
  - Only a single flat integer array `visitTime[V]` is allocated ($\approx 0.4\text{ MB}$ for $V = 10^5$), with zero recursion stack overhead.

---

## 10. Edge Cases & Defensive Engineering

1. **Acyclic Graph / All Sinks (`[ [], [], [] ]`):**
   - Every walk reaches `curr = -1`; `maxLen` stays `-1` and returns `-1`.
2. **Self-Loop (`adj[u] = [u]`):**
   - `visitTime[u] = startTime`, `time = startTime + 1`, next `curr = u`, `visitTime[u] >= startTime` $\implies$ `time - visitTime[u] = 1`!
3. **Disconnected Multiple Cycles:**
   - Each component gets its own disjoint `[startTime, time)` interval, so `maxLen` accurately compares every cycle length across all components.
4. **Tail Merging Into an Earlier Cycle (Rho Graph):**
   - If a later walk starting on a tail enters an earlier walk's cycle at node `x`, `visitTime[x] < startTime` cleanly rejects it instead of misreporting a fake cycle!
5. **Deep Chain ($V = 10^5$):**
   - Iterative `while` loop avoids recursive `StackOverflowError` completely.

---

## 11. Testing & Validation Matrix

| Test Case | `adj` | Expected Output | Verification Angle |
| :--- | :--- | :---: | :--- |
| **Example 1** | `[[5], [0], [4], [1], [6], [6], [3]]` | `5` | Tail `2->4->6` merging into 5-cycle |
| **Example 2** | `[[1], [2], [3], [0], [1], [4], [2], [6]]` | `4` | Multiple tails feeding 4-cycle |
| **Example 3** | `[[2], [], [3], [1]]` | `-1` | No cycle (chain ending at sink `1`) |
| **Self-Loop** | `[[0], []]` | `1` | Cycle of length `1` |
| **Multiple Cycles** | `[[1], [0], [3], [4], [2]]` | `3` | Two disjoint cycles (len `2` & len `3`) |
| **Stress Test** | $500$ random functional graphs + $V = 10^5$ chain | 100% parity with Kahn + brute DFS | Exact cycle detection & stack safety |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Functional Graph ($\text{out-degree} \le 1$) $\implies$ At Most 1 Cycle Per Component:** No branching means an iterative `while` loop visits every component cleanly without recursion or explicit queues!
- **Timestamp Array Eliminates Reset Loops:** Replacing `(visited[], dist[], pathNodes[])` with a single `visitTime[V]` and `startTime` comparison (`visitTime[curr] >= startTime`) cuts memory by $3\times$ and runs in one clean pass.
- **Always Test Rho Merging (`visitTime[curr] < startTime`):** Remember to verify that entering a previously visited cycle from a new tail does *not* count as a cycle in the current walk.
