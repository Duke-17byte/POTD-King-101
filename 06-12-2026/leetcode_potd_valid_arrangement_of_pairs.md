# LeetCode Problem of the Day: Valid Arrangement of Pairs

- **Problem Link:** [LeetCode 2097 - Valid Arrangement of Pairs](https://leetcode.com/problems/valid-arrangement-of-pairs/description/?envType=daily-question&envId=2026-12-06)
- **Difficulty:** Hard
- **Topic Tags:** Graph Theory, Eulerian Path / Circuit, Hierholzer's Algorithm, Depth-First Search (DFS), Hash Map
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Meta, Amazon, Microsoft, Bloomberg, Uber)

---

## 1. Problem Statement

You are given a 0-indexed 2D integer array `pairs` where `pairs[i] = [start_i, end_i]`. An arrangement of `pairs` is **valid** if for every index `i` where $1 \le i < \text{pairs.length}$:
$$\text{end}_{i - 1} == \text{start}_i$$
Return **any** valid arrangement of `pairs`.

The inputs are generated such that a valid arrangement of `pairs` **always exists**.

### Graph-Theoretic Equivalence (Directed Eulerian Trail)
Model each distinct integer appearing in `pairs` as a **vertex** $v \in V$, and each pair $[u, v]$ as a **directed edge** $u \to v \in E$:
- Chaining every pair end-to-start corresponds to traversing **every directed edge in $E$ exactly once** as a single continuous walk.
- Therefore, finding a valid arrangement of all $E = \text{pairs.length}$ pairs is **identical** to finding an **Eulerian Trail (Path)** — or **Eulerian Circuit** — in a directed graph!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Eulerian Path with Distinct Start & End)
- **Input:** `pairs = [[5,1],[4,5],[11,9],[9,4]]`
- **Output:** `[[11,9],[9,4],[4,5],[5,1]]`
- **Visual Chain:**
```text
    (11) ──► (9) ──► (4) ──► (5) ──► (1)
   out=1     bal=0   bal=0   bal=0   in=1
   in=0                              out=0
```
- **Explanation:**
  - Node `11` has $\text{out} - \text{in} = 1 - 0 = +1$ $\implies$ **mandatory start vertex**.
  - Walking every edge yields `11 -> 9 -> 4 -> 5 -> 1`.

---

### Example 2 (Eulerian Circuit — Balanced Degrees Everywhere)
- **Input:** `pairs = [[1,3],[3,2],[2,1]]`
- **Output:** `[[1,3],[3,2],[2,1]]` (any cyclic shift such as `[[3,2],[2,1],[1,3]]` is also valid)
- **Visual Cycle:**
```text
         ┌──────► (3) ──────┐
         │                  ▼
        (1) ◄──────────── (2)
```
- **Explanation:**
  - Every vertex has $\text{outDegree} == \text{inDegree}$ ($\text{balance} = 0$).
  - An **Eulerian Circuit** exists, so **any** vertex with outgoing edges (e.g., `pairs[0][0] = 1`) is a valid start vertex.

---

### Example 3 (Why Naive Greedy Fails — Detour Sub-Cycle Trap!)
- **Input:** `pairs = [[1,2],[1,3],[2,1]]`
- **Output:** `[[1,2],[2,1],[1,3]]`
- **Visual Graph:**
```text
    (2) ◄───► (1) ────► (3)
```
- **Why Naive Greedy Fails:**
  - Vertex `1` has $\text{out} - \text{in} = 2 - 1 = +1$, so we start at `1`.
  - If we naively pick edge `1 -> 3` first, we get stuck immediately at `3` ($\text{out} = 0$) while edges `1 -> 2` and `2 -> 1` are left unused!
  - **Hierholzer's Fix:** Record vertices in **post-order** (only when stuck with no unused outgoing edges). Even if `1 -> 3` is taken first, `3` is recorded at the **end** of the final path while remaining cycles at `1` (`1 -> 2 -> 1`) are spliced in before `1 -> 3`!

---

## 3. Constraints & Scale Analysis

- $1 \le \text{pairs.length} \le 10^5$ ($E \le 10^5$)
- `pairs[i].length == 2`
- $0 \le \text{start}_i, \text{end}_i \le 10^9$
- $\text{start}_i \neq \text{end}_i$
- No two pairs are identical.
- A valid arrangement is **guaranteed to exist**.

### Scale Implications
1. **Linear Time Mandatory ($\mathcal{O}(V + E)$):** With $E \le 10^5$, backtracking ($\mathcal{O}(E!)$) or Fleury's bridge-checking algorithm ($\mathcal{O}(E^2)$) times out immediately. **Hierholzer's Algorithm** runs in $\mathcal{O}(V + E)$.
2. **Coordinate Range ($0 \le x \le 10^9$):** Values cannot index a fixed static array directly; use a Hash Map (`HashMap` / `unordered_map` / `Map`) or an open-addressing hash table in C. Also note that `0` is a **valid** vertex ID!
3. **Stack Overflow Protection:** A linear chain of $10^5$ pairs (`0 -> 1 -> ... -> 100000`) reaches recursion depth $10^5$, risking `StackOverflowError` / `RecursionError`. Using an **iterative explicit stack** guarantees safety across all languages.

---

## 4. Visual Architecture & Hierholzer's Algorithm Simulation

### Rule 1: Choosing the Exact Start Vertex
Compute $\text{balance}[x] = \text{outDegree}[x] - \text{inDegree}[x]$ for every vertex:
- If there exists a vertex $s$ with $\text{balance}[s] == +1$, it **must** be the starting vertex (`start = s`).
- Otherwise (all vertices have $\text{balance}[x] == 0$), the graph forms an Eulerian Circuit and we can start at `pairs[0][0]`.

### Rule 2: Iterative Hierholzer Post-Order Walkthrough (Example 3: `[[1,2],[1,3],[2,1]]`)
Suppose `adj[1]` pops `3` **before** `2` (the exact trap scenario!):

| Step | Top of `dfsStack` | Remaining `adj` | Action | `dfsStack` After | `postOrder` Path |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **Init** | `1` | `1:[2,3]`, `2:[1]` | Push `start = 1` | `[1]` | `[]` |
| **1** | `1` | `1:[2]`, `2:[1]` | Pop edge `1 -> 3`, push `3` | `[1, 3]` | `[]` |
| **2** | `3` | `1:[2]`, `2:[1]` | `adj[3]` empty! Pop `3` $\to$ `postOrder` | `[1]` | `[3]` |
| **3** | `1` | `1:[]`, `2:[1]` | Pop edge `1 -> 2`, push `2` | `[1, 2]` | `[3]` |
| **4** | `2` | `1:[]`, `2:[]` | Pop edge `2 -> 1`, push `1` | `[1, 2, 1]` | `[3]` |
| **5** | `1` | `1:[]`, `2:[]` | `adj[1]` empty! Pop `1` $\to$ `postOrder` | `[1, 2]` | `[3, 1]` |
| **6** | `2` | `1:[]`, `2:[]` | `adj[2]` empty! Pop `2` $\to$ `postOrder` | `[1]` | `[3, 1, 2]` |
| **7** | `1` | `1:[]`, `2:[]` | `adj[1]` empty! Pop `1` $\to$ `postOrder` | `[]` | **`[3, 1, 2, 1]`** |

Now read `postOrder` backwards (`k = E` down to `1`) as consecutive pairs `[postOrder[k], postOrder[k - 1]]`:
- `[postOrder[3], postOrder[2]] = [1, 2]`
- `[postOrder[2], postOrder[1]] = [2, 1]`
- `[postOrder[1], postOrder[0]] = [1, 3]`

Result: **`[[1, 2], [2, 1], [1, 3]]`** — the dead-end detour `1 -> 3` automatically lands at the **very end**, while the loop `1 -> 2 -> 1` splices cleanly into the front!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: validArrangement(pairs)"] --> B["Build directed adjacency list adj[u] & balance[u] = out - in"]
    B --> C["Find vertex with balance == 1; fallback start = pairs[0][0]"]
    C --> D["Push start onto dfsStack; initialize empty postOrder path"]
    D --> E{"Is dfsStack empty?"}
    E -->|No| F["u = peek(dfsStack)"]
    F --> G{"Does adj[u] have unused edges?"}
    G -->|Yes| H["Pop v from adj[u]; push v onto dfsStack"]
    G -->|No: Stuck / Post-order| I["Pop u from dfsStack; append u to postOrder"]
    H --> E
    I --> E
    E -->|Yes| J["Construct pairs backwards: [postOrder[E-i], postOrder[E-1-i]] for i = 0..E-1"]
    J --> K["Return result"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Backtracking Permutations | Fleury's Algorithm (Avoid Bridges) | Recursive Hierholzer | Iterative Hierholzer (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Try all valid next-pair choices recursively | Pick edge unless it is a bridge (checked via DFS) | Recursively follow edges and emit post-order | Explicit stack post-order DFS + reverse pair reconstruction |
| **Time Complexity** | Exponential $\mathcal{O}(E!)$ | $\mathcal{O}(E^2)$ | $\mathcal{O}(V + E)$ | **$\mathcal{O}(V + E)$** |
| **Space Complexity** | $\mathcal{O}(E)$ | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E)$ (call stack risk!) | **$\mathcal{O}(V + E)$ (no stack overflow)** |
| **Verdict ($E = 10^5$)** | TLE | TLE | Stack Overflow risk on deep chains | **Optimal & Production-Safe** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Backtracking DFS ($\mathcal{O}(E!)$ - TLE)
```text
function solveBacktrack(pairs, currentChain, used):
    if len(currentChain) == len(pairs):
        return True
    lastEnd = currentChain[-1][1]
    for i from 0 to len(pairs) - 1:
        if not used[i] and pairs[i][0] == lastEnd:
            used[i] = True
            currentChain.append(pairs[i])
            if solveBacktrack(pairs, currentChain, used):
                return True
            currentChain.pop()
            used[i] = False
    return False
```

### Method 2: Fleury's Bridge-Checking Walk ($\mathcal{O}(E^2)$ - TLE)
```text
function solveFleury(adj, start):
    curr = start
    while edges remain:
        choose outgoing edge (curr -> nxt) that is NOT a bridge
        (unless it is the only outgoing edge from curr)
        remove (curr -> nxt)
        append [curr, nxt] to ans
        curr = nxt
    return ans
```

### Method 3: Iterative Hierholzer's Algorithm (Optimal - Pro)
```text
function validArrangement(pairs):
    adj = empty map of node -> stack/list of neighbors
    balance = empty map of node -> integer (outDegree - inDegree)

    for [u, v] in pairs:
        adj[u].push(v)
        balance[u] += 1
        balance[v] -= 1

    start = pairs[0][0]
    for (node, bal) in balance:
        if bal == 1:
            start = node
            break

    dfsStack = [start]
    postOrder = []

    while dfsStack is not empty:
        u = dfsStack.top()
        if adj[u] is not empty:
            v = adj[u].pop()
            dfsStack.push(v)
        else:
            postOrder.append(dfsStack.pop())

    m = len(pairs)
    ans = []
    for i from 0 to m - 1:
        ans.append([postOrder[m - i], postOrder[m - i - 1]])
    return ans
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.*;

class Solution {
    /**
     * Finds a valid Eulerian arrangement of directed pairs using iterative Hierholzer's algorithm.
     */
    public int[][] validArrangement(int[][] pairs) {
        int m = pairs.length;
        Map<Integer, ArrayDeque<Integer>> adj = new HashMap<>(m);
        // balance[x] = outDegree(x) - inDegree(x)
        Map<Integer, Integer> balance = new HashMap<>(m);

        for (int[] pair : pairs) {
            int u = pair[0], v = pair[1];
            adj.computeIfAbsent(u, k -> new ArrayDeque<>()).addLast(v);
            balance.put(u, balance.getOrDefault(u, 0) + 1);
            balance.put(v, balance.getOrDefault(v, 0) - 1);
        }

        // Start at the unique vertex with out - in == 1 (or any vertex if Eulerian circuit)
        int start = pairs[0][0];
        for (Map.Entry<Integer, Integer> entry : balance.entrySet()) {
            if (entry.getValue() == 1) {
                start = entry.getKey();
                break;
            }
        }

        // Explicit stack prevents StackOverflowError when path length is up to 10^5
        int[] dfsStack = new int[m + 1];
        int top = 0;
        dfsStack[top++] = start;

        // Post-order vertex sequence collects the Eulerian trail in reverse
        int[] postOrder = new int[m + 1];
        int pathIdx = 0;

        while (top > 0) {
            int u = dfsStack[top - 1];
            ArrayDeque<Integer> neighbors = adj.get(u);
            if (neighbors != null && !neighbors.isEmpty()) {
                // Consume an unused outgoing edge greedily
                dfsStack[top++] = neighbors.pollLast();
            } else {
                // No outgoing edges left at `u`: finalize it in post-order
                top--;
                postOrder[pathIdx++] = u;
            }
        }

        // Build pairs directly by walking postOrder from back to front
        int[][] ans = new int[m][2];
        for (int i = 0; i < m; i++) {
            ans[i][0] = postOrder[m - i];
            ans[i][1] = postOrder[m - i - 1];
        }

        return ans;
    }
}
```

---

### Python3

```python
from collections import defaultdict
from typing import List


class Solution:
    def validArrangement(self, pairs: List[List[int]]) -> List[List[int]]:
        """
        Iterative Hierholzer's algorithm to construct an Eulerian trail across all pairs.
        Runs in O(V + E) time and O(V + E) space without hitting Python's recursion limit.
        """
        adj = defaultdict(list)
        balance = defaultdict(int)  # out_degree - in_degree

        for u, v in pairs:
            adj[u].append(v)
            balance[u] += 1
            balance[v] -= 1

        # Unique source node has out_degree - in_degree == 1 (fallback works for circuits)
        start = pairs[0][0]
        for node, bal in balance.items():
            if bal == 1:
                start = node
                break

        dfs_stack = [start]
        post_order = []

        while dfs_stack:
            u = dfs_stack[-1]
            if adj[u]:
                # Consume the last outgoing edge in O(1)
                dfs_stack.append(adj[u].pop())
            else:
                # Stuck at `u`: emit to post-order before backtracking
                post_order.append(dfs_stack.pop())

        # Reverse post-order yields the exact forward vertex sequence
        post_order.reverse()
        return [[post_order[i], post_order[i + 1]] for i in range(len(pairs))]
```

---

### C

```c
#include <stdlib.h>
#include <string.h>

#define HT_SIZE (1 << 19) // 524,288 slots for up to 200,000 distinct endpoints
#define HT_MASK (HT_SIZE - 1)

static inline unsigned int hashInt(unsigned int x) {
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = (x >> 16) ^ x;
    return x & HT_MASK;
}

/**
 * Maps arbitrary 32-bit vertex value `key` (including 0) to compact ID in [0 .. *nodeCount - 1].
 */
static int getId(int key, int* htKey, int* htId, int* idToVal, int* nodeCount) {
    unsigned int idx = hashInt((unsigned int)key);
    while (htId[idx] != -1 && htKey[idx] != key) {
        idx = (idx + 1) & HT_MASK;
    }
    if (htId[idx] == -1) {
        int id = (*nodeCount)++;
        htKey[idx] = key;
        htId[idx] = id;
        idToVal[id] = key;
    }
    return htId[idx];
}

int** validArrangement(int** pairs, int pairsSize, int* pairsColSize,
                       int* returnSize, int** returnColumnSizes) {
    (void)pairsColSize;
    int m = pairsSize;
    int maxNodes = 2 * m;

    // Open-addressing hash map using -1 in htId as empty sentinel (0 is a valid vertex!)
    int* htKey = (int*)malloc(HT_SIZE * sizeof(int));
    int* htId = (int*)malloc(HT_SIZE * sizeof(int));
    memset(htId, -1, HT_SIZE * sizeof(int));

    int* idToVal = (int*)malloc(maxNodes * sizeof(int));
    int* balance = (int*)calloc(maxNodes, sizeof(int)); // out - in degree per compact ID
    int* head = (int*)malloc(maxNodes * sizeof(int));
    memset(head, -1, maxNodes * sizeof(int));

    int* to = (int*)malloc(m * sizeof(int));
    int* nxt = (int*)malloc(m * sizeof(int));

    int nodeCount = 0;
    for (int i = 0; i < m; i++) {
        int u = getId(pairs[i][0], htKey, htId, idToVal, &nodeCount);
        int v = getId(pairs[i][1], htKey, htId, idToVal, &nodeCount);

        // Prepend directed edge u -> v to linked adjacency list
        to[i] = v;
        nxt[i] = head[u];
        head[u] = i;

        balance[u]++;
        balance[v]--;
    }

    // Choose Eulerian trail start: vertex with balance == 1, else edge 0's source
    int start = getId(pairs[0][0], htKey, htId, idToVal, &nodeCount);
    for (int id = 0; id < nodeCount; id++) {
        if (balance[id] == 1) {
            start = id;
            break;
        }
    }

    // Iterative Hierholzer using head[u] as an advancing current-edge cursor
    int* dfsStack = (int*)malloc((m + 1) * sizeof(int));
    int* postOrder = (int*)malloc((m + 1) * sizeof(int));
    int top = 0, pathIdx = 0;
    dfsStack[top++] = start;

    while (top > 0) {
        int u = dfsStack[top - 1];
        int edge = head[u];
        if (edge != -1) {
            head[u] = nxt[edge]; // Consume edge in O(1)
            dfsStack[top++] = to[edge];
        } else {
            top--;
            postOrder[pathIdx++] = idToVal[u];
        }
    }

    int** ans = (int**)malloc(m * sizeof(int*));
    *returnColumnSizes = (int*)malloc(m * sizeof(int));
    *returnSize = m;

    // Emit directed edges by pairing postOrder backwards
    for (int i = 0; i < m; i++) {
        ans[i] = (int*)malloc(2 * sizeof(int));
        ans[i][0] = postOrder[m - i];
        ans[i][1] = postOrder[m - i - 1];
        (*returnColumnSizes)[i] = 2;
    }

    free(htKey);
    free(htId);
    free(idToVal);
    free(balance);
    free(head);
    free(to);
    free(nxt);
    free(dfsStack);
    free(postOrder);

    return ans;
}
```

---

### C++

```cpp
#include <unordered_map>
#include <vector>
using namespace std;

class Solution {
  public:
    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        int m = static_cast<int>(pairs.size());
        unordered_map<int, vector<int>> adj;
        unordered_map<int, int> balance; // outDegree - inDegree
        adj.reserve(m * 2);
        balance.reserve(m * 2);

        for (const auto& p : pairs) {
            adj[p[0]].push_back(p[1]);
            balance[p[0]]++;
            balance[p[1]]--;
        }

        // Select vertex with out - in == 1; fallback handles Eulerian circuits
        int start = pairs[0][0];
        for (const auto& [node, bal] : balance) {
            if (bal == 1) {
                start = node;
                break;
            }
        }

        vector<int> dfsStack;
        dfsStack.reserve(m + 1);
        dfsStack.push_back(start);

        vector<int> postOrder;
        postOrder.reserve(m + 1);

        // Iterative Hierholzer: pop edges lazily and record dead-ends in post-order
        while (!dfsStack.empty()) {
            int u = dfsStack.back();
            auto& neighbors = adj[u];
            if (!neighbors.empty()) {
                int v = neighbors.back();
                neighbors.pop_back();
                dfsStack.push_back(v);
            } else {
                dfsStack.pop_back();
                postOrder.push_back(u);
            }
        }

        // Reconstruct pairs by reading postOrder backwards
        vector<vector<int>> ans;
        ans.reserve(m);
        for (int i = m; i > 0; --i) {
            ans.push_back({postOrder[i], postOrder[i - 1]});
        }

        return ans;
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

public class Solution {
    public int[][] ValidArrangement(int[][] pairs) {
        int m = pairs.Length;
        var adj = new Dictionary<int, Stack<int>>(m);
        var balance = new Dictionary<int, int>(m); // outDegree - inDegree

        foreach (int[] pair in pairs) {
            int u = pair[0], v = pair[1];
            if (!adj.TryGetValue(u, out var neighbors)) {
                neighbors = new Stack<int>();
                adj[u] = neighbors;
            }
            neighbors.Push(v);

            balance[u] = balance.TryGetValue(u, out int bu) ? bu + 1 : 1;
            balance[v] = balance.TryGetValue(v, out int bv) ? bv - 1 : -1;
        }

        // Unique start node has balance == 1 (or any vertex if circuit)
        int start = pairs[0][0];
        foreach (var kv in balance) {
            if (kv.Value == 1) {
                start = kv.Key;
                break;
            }
        }

        int[] dfsStack = new int[m + 1];
        int[] postOrder = new int[m + 1];
        int top = 0, pathIdx = 0;
        dfsStack[top++] = start;

        // Iterative Hierholzer avoids .NET call-stack overflow on deep graphs
        while (top > 0) {
            int u = dfsStack[top - 1];
            if (adj.TryGetValue(u, out var neighbors) && neighbors.Count > 0) {
                dfsStack[top++] = neighbors.Pop();
            } else {
                top--;
                postOrder[pathIdx++] = u;
            }
        }

        // Read postOrder backwards to assemble consecutive edges
        int[][] ans = new int[m][];
        for (int i = 0; i < m; i++) {
            ans[i] = new int[] { postOrder[m - i], postOrder[m - i - 1] };
        }

        return ans;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number[][]} pairs
 * @return {number[][]}
 */
var validArrangement = function(pairs) {
    const m = pairs.length;
    const adj = new Map();
    const balance = new Map(); // outDegree - inDegree

    for (let i = 0; i < m; i++) {
        const u = pairs[i][0];
        const v = pairs[i][1];

        let list = adj.get(u);
        if (list === undefined) {
            list = [];
            adj.set(u, list);
        }
        list.push(v);

        balance.set(u, (balance.get(u) || 0) + 1);
        balance.set(v, (balance.get(v) || 0) - 1);
    }

    // Start at the unique node with balance === 1, else fallback to Eulerian circuit root
    let start = pairs[0][0];
    for (const [node, bal] of balance.entries()) {
        if (bal === 1) {
            start = node;
            break;
        }
    }

    // Iterative Hierholzer's traversal using typed arrays for zero stack overflow
    const dfsStack = new Int32Array(m + 1);
    const postOrder = new Int32Array(m + 1);
    let top = 0, pathIdx = 0;
    dfsStack[top++] = start;

    while (top > 0) {
        const u = dfsStack[top - 1];
        const neighbors = adj.get(u);
        if (neighbors !== undefined && neighbors.length > 0) {
            dfsStack[top++] = neighbors.pop();
        } else {
            top--;
            postOrder[pathIdx++] = u;
        }
    }

    // Reverse consecutive pairs from postOrder
    const ans = new Array(m);
    for (let i = 0; i < m; i++) {
        ans[i] = [postOrder[m - i], postOrder[m - i - 1]];
    }

    return ans;
};
```

---

### TypeScript

```typescript
function validArrangement(pairs: number[][]): number[][] {
    const m: number = pairs.length;
    const adj = new Map<number, number[]>();
    const balance = new Map<number, number>(); // outDegree - inDegree

    for (let i = 0; i < m; i++) {
        const u = pairs[i][0];
        const v = pairs[i][1];

        let list = adj.get(u);
        if (list === undefined) {
            list = [];
            adj.set(u, list);
        }
        list.push(v);

        balance.set(u, (balance.get(u) ?? 0) + 1);
        balance.set(v, (balance.get(v) ?? 0) - 1);
    }

    // Unique start vertex has outDegree - inDegree === 1; otherwise it is a circuit
    let start: number = pairs[0][0];
    for (const [node, bal] of balance.entries()) {
        if (bal === 1) {
            start = node;
            break;
        }
    }

    // Iterative Hierholzer's algorithm prevents recursion overflow on long chains
    const dfsStack = new Int32Array(m + 1);
    const postOrder = new Int32Array(m + 1);
    let top = 0;
    let pathIdx = 0;
    dfsStack[top++] = start;

    while (top > 0) {
        const u = dfsStack[top - 1];
        const neighbors = adj.get(u);
        if (neighbors !== undefined && neighbors.length > 0) {
            dfsStack[top++] = neighbors.pop()!;
        } else {
            top--;
            postOrder[pathIdx++] = u;
        }
    }

    // Pair consecutive vertices backwards from postOrder
    const ans: number[][] = new Array(m);
    for (let i = 0; i < m; i++) {
        ans[i] = [postOrder[m - i], postOrder[m - i - 1]];
    }

    return ans;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Graph Construction & Balance Counting:** $\mathcal{O}(E)$ expected time (inserting $E$ edges into adjacency lists/maps).
- **Start Vertex Search:** $\mathcal{O}(V)$ where $V \le E + 1$.
- **Iterative Hierholzer Traversal:** Each edge is pushed onto `dfsStack` and popped from `adj[u]` **once**, and each vertex visit in `postOrder` runs in $\mathcal{O}(1)$ $\implies \mathcal{O}(V + E)$.
- **Pair Reconstruction:** $\mathcal{O}(E)$.
- **Total Time Complexity:** $\mathcal{O}(V + E) = \mathcal{O}(E)$.

### Space Complexity
- **Adjacency List & Degree Balance Map:** $\mathcal{O}(V + E)$ ($E \le 10^5$, $V \le 2E$).
- **Explicit `dfsStack` & `postOrder`:** $2 \times (E + 1)$ integers ($\approx 0.8\text{ MB}$).
- **Total Auxiliary Space:** $\mathcal{O}(V + E) = \mathcal{O}(E)$.

---

## 10. Edge Cases & Defensive Engineering

1. **Zero as a Vertex Label ($0 \le \text{start}_i, \text{end}_i \le 10^9$):**
   - In C's open-addressing hash table, never use `0` as an empty key sentinel! Use `-1` in `htId[]` so node `0` is hashed identically to any positive number.
2. **Eulerian Circuit (No Node Has `balance == 1`):**
   - Initializing `start = pairs[0][0]` cleanly handles pure cycles (like Example 2) because every node in a connected Eulerian circuit is a valid starting vertex.
3. **Single Pair (`pairs = [[a, b]]`):**
   - `start = a`, `dfsStack` pushes `b`, emits `postOrder = [b, a]`, reconstructs `[[a, b]]`.
4. **Long Chain of $10^5$ Pairs:**
   - Iterative `dfsStack` completely prevents `StackOverflowError` / `RecursionError` that breaks naive recursive Hierholzer solutions on $E = 10^5$.

---

## 11. Testing & Validation Matrix

| Test Case | Input `pairs` | Valid Output | Verification Angle |
| :--- | :--- | :--- | :--- |
| **Example 1** | `[[5,1],[4,5],[11,9],[9,4]]` | `[[11,9],[9,4],[4,5],[5,1]]` | Eulerian path requiring `balance == 1` start |
| **Example 2** | `[[1,3],[3,2],[2,1]]` | `[[1,3],[3,2],[2,1]]` | Pure Eulerian circuit (all `balance == 0`) |
| **Example 3** | `[[1,2],[1,3],[2,1]]` | `[[1,2],[2,1],[1,3]]` | Sub-cycle splicing before dead-end branch `1 -> 3` |
| **Boundary Labels** | `[[0, 1000000000]]` | `[[0, 1000000000]]` | Node `0` and $10^9$ endpoints within `Int32` |
| **Stress Test** | 200 random Eulerian trails/circuits | Chain & multiset match | Verified full edge coverage and connectivity |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Recognize the Eulerian Pattern Immediately:** Whenever a problem asks you to *chain directed pairs/dominoes/flight tickets using every item once* (`end[i] == start[i+1]`), convert endpoints to vertices and items to directed edges $\implies$ **Directed Eulerian Trail**.
- **Single Map Optimization:** Using `balance[x] = outDegree - inDegree` cuts hash-map memory and lookups in half compared to maintaining separate `inDegree` and `outDegree` maps.
- **Why Post-Order Works:** Backtracking only emits a dead-end path after all intermediate cycles attached to its vertices have been explored, naturally ordering sub-circuits ahead of the final tail!
