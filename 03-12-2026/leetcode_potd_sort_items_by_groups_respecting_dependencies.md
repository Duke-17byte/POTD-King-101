# LeetCode POTD: Sort Items by Groups Respecting Dependencies

- **Problem Link:** [LeetCode 1203 - Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/description/?envType=daily-question&envId=2026-12-03)
- **Difficulty:** Hard
- **Topic Tags:** Graph Theory, Topological Sorting (Kahn's Algorithm), Directed Acyclic Graph (DAG), Hierarchical Decomposition
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Meta, Uber)

---

## 1. Problem Statement

There are $n$ items numbered $0$ to $n - 1$ belonging to $m$ groups numbered $0$ to $m - 1$, where `group[i]` is the group that the $i$-th item belongs to and equals `-1` if the $i$-th item belongs to **no group**.

You are also given a list `beforeItems`, where `beforeItems[i]` is a list containing all the items that **must appear before** item `i` in the final ordering.

Return **any** sorted array of the $n$ items satisfying **both** conditions:
1. **Group Contiguity:** Items that belong to the **same group** (where `group[i] >= 0`) must appear **next to each other** as one contiguous block in the sorted list.
2. **Dependency Order:** For every dependency `prev` $\in$ `beforeItems[i]`, item `prev` must appear strictly to the **left** of item `i`.

If there is **no valid solution** (e.g. a dependency cycle exists at the item level or group level), return an **empty array `[]`**.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:**
  - `n = 8, m = 2`
  - `group = [-1, -1, 1, 0, 0, 1, 0, -1]`
  - `beforeItems = [[], [6], [5], [6], [3, 6], [], [], []]`
- **Output:** `[6, 3, 4, 1, 5, 2, 0, 7]` (or another valid ordering such as `[6, 3, 4, 5, 2, 0, 1, 7]`)
- **Explanation:**
  - Assign unique virtual group IDs to ungrouped (`-1`) items:
    - Item `0`: Group `2`
    - Item `1`: Group `3`
    - Item `7`: Group `4`
  - Real Groups:
    - Group `0`: `{3, 4, 6}`
    - Group `1`: `{2, 5}`
  - Dependencies:
    - `6 -> 1` (Group `0` $\to$ Group `3`)
    - `5 -> 2` (Intra-group inside Group `1`)
    - `6 -> 3`, `3 -> 4`, `6 -> 4` (Intra-group inside Group `0`)
  - Valid Group Topological Order: `[0, 3, 1, 2, 4]`.
  - Valid Item Order per Group:
    - Group `0`: `[6, 3, 4]`
    - Group `3`: `[1]`
    - Group `1`: `[5, 2]`
    - Group `2`: `[0]`
    - Group `4`: `[7]`
  - Final Concatenation: **`[6, 3, 4, 1, 5, 2, 0, 7]`**.

---

### Example 2 (Cycle Detection)
- **Input:**
  - `n = 8, m = 2`
  - `group = [-1, -1, 1, 0, 0, 1, 0, -1]`
  - `beforeItems = [[], [6], [5], [6], [3], [], [4], []]`
- **Output:** `[]`
- **Explanation:**
  - Inside Group `0`: `6 -> 3 -> 4 -> 6` forms an item-level cycle!
  - No topological ordering exists $\implies$ return **`[]`**.

---

### Example 3 (Cross-Group Cycle Without Item Cycle!)
- **Input:** `n = 4, m = 2, group = [0, 0, 1, 1], beforeItems = [[], [3], [0], []]`
- **Explanation:**
  - Item edges: `0 -> 2` and `3 -> 1`. The **item graph is completely acyclic**!
  - However, `0 -> 2` requires **Group 0 before Group 1**, while `3 -> 1` requires **Group 1 before Group 0**!
  - Because items of the same group must be contiguous, Group 0 and Group 1 cannot both precede each other $\implies$ **Group-level cycle** $\implies$ return **`[]`**.

```
    Group 0: {0, 1}          Group 1: {2, 3}
       0 -------------------------> 2     (Requires G0 before G1)
       1 <------------------------- 3     (Requires G1 before G0)

    Item Graph: Acyclic!
    Group Graph: G0 <-> G1 (CYCLE! Impossible to keep groups contiguous)
```

---

## 3. Constraints & Scale Analysis

- $1 \le m \le n \le 3 \times 10^4$
- `group.length == beforeItems.length == n`
- $-1 \le \text{group}[i] \le m - 1$
- $0 \le \text{beforeItems}[i].\text{length} \le n - 1$
- No self-loops ($i \notin \text{beforeItems}[i]$) and no duplicate elements in `beforeItems[i]`.

### Scale Implications
- With $n \le 3 \times 10^4$, an $\mathcal{O}(V + E)$ linear topological sort (Kahn's Algorithm) handles both the item graph ($n$ nodes) and group graph ($\le 2n$ nodes) in $< 20\text{ ms}$.
- Note that assigning unique IDs $m, m+1, \dots$ to ungrouped (`-1`) items yields at most $2n \le 60\,000$ total groups.

---

## 4. Key Architectural Insights: Two-Level Topological Sorting

### Insight 1: Virtual Singleton Groups for Ungrouped (`-1`) Items
Items with `group[i] == -1` have **no contiguity restriction** relative to one another.
- If we left them grouped under `-1`, we would falsely force all `-1` items to appear together in one block!
- Instead, give every `-1` item its own unique group ID starting at `m`:
  ```text
  if group[i] == -1:
      group[i] = totalGroups++
  ```
- Now **every** item belongs to a valid non-negative group in `[0, totalGroups - 1]`.

### Insight 2: Decoupling Group Ordering & Item Ordering
Build **two independent Directed Graphs**:
1. **Item Graph (`0 .. n - 1`):**
   - For each `prev` in `beforeItems[i]`, add edge `prev -> i` and increment `itemIndegree[i]`.
2. **Group Graph (`0 .. totalGroups - 1`):**
   - For each `prev` in `beforeItems[i]`:
     - If `group[prev] != group[i]`, add edge `group[prev] -> group[i]` and increment `groupIndegree[group[i]]`.

Run **Kahn's Algorithm** independently on both graphs:
1. `groupOrder = topoSort(totalGroups, groupAdj, groupIndegree)`
   - If `groupOrder.length < totalGroups`: **Cross-group cycle exists** $\implies$ return `[]`.
2. `itemOrder = topoSort(n, itemAdj, itemIndegree)`
   - If `itemOrder.length < n`: **Item-level cycle exists** $\implies$ return `[]`.

### Insight 3: Bucket Assembly Preserves Both Orders!
Iterate through `item` in `itemOrder` (which already respects all item-to-item dependencies!) and append `item` to `buckets[group[item]]`:
- Because `itemOrder` respects every `prev -> i`, the items within each individual `buckets[g]` automatically appear in valid intra-group topological order!
- Finally, iterate through `g` in `groupOrder` and concatenate `buckets[g]` into the final array!
- Every group is contiguous, and all cross-group dependencies are respected because `groupOrder` is topologically sorted!

```
                  HIERARCHICAL TOPOLOGICAL SORT
                  
  beforeItems ──┬──► Item DAG ─────► Kahn's Sort ──► itemOrder
                │                                        │
                └──► Group DAG ────► Kahn's Sort ──► groupOrder
                (cross-group edges)                      │
                                                         ▼
                  Assemble: For g in groupOrder -> emit buckets[g]
                            (buckets populated in itemOrder sequence)
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: n, m, group[], beforeItems[]"] --> B["Assign unique IDs m, m+1, ... to all items with group[i] == -1"]
    B --> C["Build Item Graph (prev -> i) and Group Graph (group[prev] -> group[i] if distinct)"]
    C --> D["Run Kahn's Topological Sort on Group Graph -> groupOrder"]
    D --> E{"len(groupOrder) == totalGroups?"}
    E -->|No: Group cycle!| F["Return []"]
    E -->|Yes| G["Run Kahn's Topological Sort on Item Graph -> itemOrder"]
    G --> H{"len(itemOrder) == n?"}
    H -->|No: Item cycle!| F
    H -->|Yes| I["Populate buckets[group[item]] following itemOrder"]
    I --> J["Concatenate buckets[g] for each g in groupOrder"]
    J --> K["Return result array"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive All-Permutations / Backtracking | Nested Per-Group Topo Sort | Dual Global Topological Sort (Optimal - Pro) |
| :--- | :--- | :--- | :--- |
| **Group Handling** | Check contiguity post-hoc | Build group DAG + build mini item DAG inside every group | One global Item DAG + one global Group DAG |
| **Cycle Detection** | Exponential search | Checks group DAG + each mini DAG | Two standard Kahn's BFS passes |
| **Time Complexity** | $\mathcal{O}(n!)$ | $\mathcal{O}(V + E)$ (complex bookkeeping) | **$\mathcal{O}(V + E)$** (clean, uniform) |
| **Space Complexity** | $\mathcal{O}(n)$ | $\mathcal{O}(V + E)$ | $\mathcal{O}(V + E)$ |
| **Implementation Complexity** | High (TLE) | Medium-High | **Clean & Modular** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Backtracking ($\mathcal{O}(n!)$ - TLE)
```text
function sortItemsNaive(n, m, group, beforeItems):
    // Try all permutations of 0..n-1, checking dependencies & group contiguity
    // Exponential complexity -> TLE for n > 12
```

### Method 2: Dual Topological Sort via Kahn's Algorithm (Optimal - Pro)
```text
function topoSort(totalNodes, adj, indegree):
    queue = all nodes i in 0..totalNodes-1 with indegree[i] == 0
    order = []
    while queue not empty:
        u = queue.pop()
        order.append(u)
        for v in adj[u]:
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.push(v)
    return order if len(order) == totalNodes else null

function sortItems(n, m, group, beforeItems):
    totalGroups = m
    for i from 0 to n - 1:
        if group[i] == -1:
            group[i] = totalGroups++

    itemAdj = [[] for n], itemIndeg = [0] * n
    groupAdj = [[] for totalGroups], groupIndeg = [0] * totalGroups

    for i from 0 to n - 1:
        for prev in beforeItems[i]:
            itemAdj[prev].append(i)
            itemIndeg[i] += 1
            if group[prev] != group[i]:
                groupAdj[group[prev]].append(group[i])
                groupIndeg[group[i]] += 1

    groupOrder = topoSort(totalGroups, groupAdj, groupIndeg)
    if groupOrder is null: return []

    itemOrder = topoSort(n, itemAdj, itemIndeg)
    if itemOrder is null: return []

    buckets = [[] for totalGroups]
    for item in itemOrder:
        buckets[group[item]].append(item)

    result = []
    for g in groupOrder:
        result.extend(buckets[g])
    return result
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    private int[] topoSort(int count, List<List<Integer>> adj, int[] indegree) {
        int[] queue = new int[count];
        int head = 0, tail = 0;

        for (int i = 0; i < count; i++) {
            if (indegree[i] == 0) {
                queue[tail++] = i;
            }
        }

        int[] order = new int[count];
        int idx = 0;
        while (head < tail) {
            int u = queue[head++];
            order[idx++] = u;
            for (int v : adj.get(u)) {
                if (--indegree[v] == 0) {
                    queue[tail++] = v;
                }
            }
        }

        return idx == count ? order : null;
    }

    /**
     * Sorts items respecting both item dependencies and group contiguity.
     */
    public int[] sortItems(int n, int m, int[] group, List<List<Integer>> beforeItems) {
        int totalGroups = m;
        int[] gId = new int[n];
        for (int i = 0; i < n; i++) {
            gId[i] = (group[i] == -1) ? totalGroups++ : group[i];
        }

        List<List<Integer>> itemAdj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) itemAdj.add(new ArrayList<>());
        int[] itemIndeg = new int[n];

        List<List<Integer>> groupAdj = new ArrayList<>(totalGroups);
        for (int i = 0; i < totalGroups; i++) groupAdj.add(new ArrayList<>());
        int[] groupIndeg = new int[totalGroups];

        for (int i = 0; i < n; i++) {
            for (int prev : beforeItems.get(i)) {
                itemAdj.get(prev).add(i);
                itemIndeg[i]++;
                if (gId[prev] != gId[i]) {
                    groupAdj.get(gId[prev]).add(gId[i]);
                    groupIndeg[gId[i]]++;
                }
            }
        }

        int[] groupOrder = topoSort(totalGroups, groupAdj, groupIndeg);
        if (groupOrder == null) return new int[0];

        int[] itemOrder = topoSort(n, itemAdj, itemIndeg);
        if (itemOrder == null) return new int[0];

        List<List<Integer>> buckets = new ArrayList<>(totalGroups);
        for (int i = 0; i < totalGroups; i++) buckets.add(new ArrayList<>());

        for (int item : itemOrder) {
            buckets.get(gId[item]).add(item);
        }

        int[] result = new int[n];
        int writeIdx = 0;
        for (int g : groupOrder) {
            for (int item : buckets.get(g)) {
                result[writeIdx++] = item;
            }
        }

        return result;
    }
}
```

---

### Python3

```python
from collections import deque
from typing import List

class Solution:
    def sortItems(self, n: int, m: int, group: List[int], beforeItems: List[List[int]]) -> List[int]:
        """
        Solves Sort Items by Groups using two-level Kahn's topological sorting.
        """
        total_groups = m
        g_id = [0] * n
        for i in range(n):
            if group[i] == -1:
                g_id[i] = total_groups
                total_groups += 1
            else:
                g_id[i] = group[i]

        item_adj = [[] for _ in range(n)]
        item_indeg = [0] * n

        group_adj = [[] for _ in range(total_groups)]
        group_indeg = [0] * total_groups

        for i in range(n):
            for prev in beforeItems[i]:
                item_adj[prev].append(i)
                item_indeg[i] += 1
                if g_id[prev] != g_id[i]:
                    group_adj[g_id[prev]].append(g_id[i])
                    group_indeg[g_id[i]] += 1

        def topo_sort(count: int, adj: List[List[int]], indeg: List[int]) -> List[int]:
            queue = deque(i for i in range(count) if indeg[i] == 0)
            order = []
            while queue:
                u = queue.popleft()
                order.append(u)
                for v in adj[u]:
                    indeg[v] -= 1
                    if indeg[v] == 0:
                        queue.append(v)
            return order if len(order) == count else []

        group_order = topo_sort(total_groups, group_adj, group_indeg)
        if not group_order:
            return []

        item_order = topo_sort(n, item_adj, item_indeg)
        if not item_order:
            return []

        buckets = [[] for _ in range(total_groups)]
        for item in item_order:
            buckets[g_id[item]].append(item)

        result = []
        for g in group_order:
            result.extend(buckets[g])

        return result
```

---

### C++ (17)

```cpp
#include <vector>
#include <queue>

using namespace std;

class Solution {
private:
    vector<int> topoSort(int count, const vector<vector<int>>& adj, vector<int>& indegree) {
        queue<int> q;
        for (int i = 0; i < count; ++i) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        vector<int> order;
        order.reserve(count);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            order.push_back(u);
            for (int v : adj[u]) {
                if (--indegree[v] == 0) {
                    q.push(v);
                }
            }
        }

        return static_cast<int>(order.size()) == count ? order : vector<int>{};
    }

public:
    vector<int> sortItems(int n, int m, vector<int>& group, vector<vector<int>>& beforeItems) {
        int totalGroups = m;
        vector<int> gId(n);
        for (int i = 0; i < n; ++i) {
            gId[i] = (group[i] == -1) ? totalGroups++ : group[i];
        }

        vector<vector<int>> itemAdj(n);
        vector<int> itemIndeg(n, 0);

        vector<vector<int>> groupAdj(totalGroups);
        vector<int> groupIndeg(totalGroups, 0);

        for (int i = 0; i < n; ++i) {
            for (int prev : beforeItems[i]) {
                itemAdj[prev].push_back(i);
                itemIndeg[i]++;
                if (gId[prev] != gId[i]) {
                    groupAdj[gId[prev]].push_back(gId[i]);
                    groupIndeg[gId[i]]++;
                }
            }
        }

        vector<int> groupOrder = topoSort(totalGroups, groupAdj, groupIndeg);
        if (groupOrder.empty()) return {};

        vector<int> itemOrder = topoSort(n, itemAdj, itemIndeg);
        if (itemOrder.empty()) return {};

        vector<vector<int>> buckets(totalGroups);
        for (int item : itemOrder) {
            buckets[gId[item]].push_back(item);
        }

        vector<int> result;
        result.reserve(n);
        for (int g : groupOrder) {
            for (int item : buckets[g]) {
                result.push_back(item);
            }
        }

        return result;
    }
};
```

---

### C

```c
#include <stdlib.h>

static int* topoSortCSR(int count, const int* head, const int* to, const int* nxt, int* indeg) {
    int* queue = (int*)malloc(count * sizeof(int));
    int* order = (int*)malloc(count * sizeof(int));
    int qh = 0, qt = 0, outIdx = 0;

    for (int i = 0; i < count; i++) {
        if (indeg[i] == 0) {
            queue[qt++] = i;
        }
    }

    while (qh < qt) {
        int u = queue[qh++];
        order[outIdx++] = u;
        for (int e = head[u]; e != -1; e = nxt[e]) {
            int v = to[e];
            if (--indeg[v] == 0) {
                queue[qt++] = v;
            }
        }
    }

    free(queue);
    if (outIdx != count) {
        free(order);
        return NULL;
    }
    return order;
}

int* sortItems(int n, int m, int* group, int groupSize,
               int** beforeItems, int beforeItemsSize, int* beforeItemsColSize, int* returnSize) {
    int totalGroups = m;
    int* gId = (int*)malloc(n * sizeof(int));
    for (int i = 0; i < n; i++) {
        gId[i] = (group[i] == -1) ? totalGroups++ : group[i];
    }

    int totalEdges = 0;
    for (int i = 0; i < n; i++) {
        totalEdges += beforeItemsColSize[i];
    }

    int* itemHead = (int*)malloc(n * sizeof(int));
    int* itemIndeg = (int*)calloc(n, sizeof(int));
    for (int i = 0; i < n; i++) itemHead[i] = -1;

    int* groupHead = (int*)malloc(totalGroups * sizeof(int));
    int* groupIndeg = (int*)calloc(totalGroups, sizeof(int));
    for (int i = 0; i < totalGroups; i++) groupHead[i] = -1;

    int edgeCap = totalEdges > 0 ? totalEdges : 1;
    int* itemTo = (int*)malloc(edgeCap * sizeof(int));
    int* itemNxt = (int*)malloc(edgeCap * sizeof(int));
    int* groupTo = (int*)malloc(edgeCap * sizeof(int));
    int* groupNxt = (int*)malloc(edgeCap * sizeof(int));

    int itemEdgeCnt = 0, groupEdgeCnt = 0;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < beforeItemsColSize[i]; j++) {
            int prev = beforeItems[i][j];
            itemTo[itemEdgeCnt] = i;
            itemNxt[itemEdgeCnt] = itemHead[prev];
            itemHead[prev] = itemEdgeCnt++;
            itemIndeg[i]++;

            if (gId[prev] != gId[i]) {
                int gu = gId[prev], gv = gId[i];
                groupTo[groupEdgeCnt] = gv;
                groupNxt[groupEdgeCnt] = groupHead[gu];
                groupHead[gu] = groupEdgeCnt++;
                groupIndeg[gv]++;
            }
        }
    }

    int* groupOrder = topoSortCSR(totalGroups, groupHead, groupTo, groupNxt, groupIndeg);
    int* itemOrder = groupOrder ? topoSortCSR(n, itemHead, itemTo, itemNxt, itemIndeg) : NULL;

    free(itemHead); free(itemIndeg); free(itemTo); free(itemNxt);
    free(groupHead); free(groupIndeg); free(groupTo); free(groupNxt);

    if (!groupOrder || !itemOrder) {
        free(gId);
        free(groupOrder);
        free(itemOrder);
        *returnSize = 0;
        return NULL;
    }

    // Build reverse CSR buckets for itemOrder so forward traversal visits items in topological order
    int* bHead = (int*)malloc(totalGroups * sizeof(int));
    int* bNext = (int*)malloc(n * sizeof(int));
    for (int i = 0; i < totalGroups; i++) bHead[i] = -1;

    for (int i = n - 1; i >= 0; i--) {
        int item = itemOrder[i];
        int g = gId[item];
        bNext[item] = bHead[g];
        bHead[g] = item;
    }

    int* result = (int*)malloc(n * sizeof(int));
    int writeIdx = 0;
    for (int i = 0; i < totalGroups; i++) {
        int g = groupOrder[i];
        for (int item = bHead[g]; item != -1; item = bNext[item]) {
            result[writeIdx++] = item;
        }
    }

    free(gId);
    free(groupOrder);
    free(itemOrder);
    free(bHead);
    free(bNext);

    *returnSize = n;
    return result;
}
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

public class Solution {
    private int[] TopoSort(int count, List<int>[] adj, int[] indegree) {
        int[] queue = new int[count];
        int head = 0, tail = 0;

        for (int i = 0; i < count; i++) {
            if (indegree[i] == 0) {
                queue[tail++] = i;
            }
        }

        int[] order = new int[count];
        int idx = 0;
        while (head < tail) {
            int u = queue[head++];
            order[idx++] = u;
            foreach (int v in adj[u]) {
                if (--indegree[v] == 0) {
                    queue[tail++] = v;
                }
            }
        }

        return idx == count ? order : null;
    }

    public int[] SortItems(int n, int m, int[] group, IList<IList<int>> beforeItems) {
        int totalGroups = m;
        int[] gId = new int[n];
        for (int i = 0; i < n; i++) {
            gId[i] = (group[i] == -1) ? totalGroups++ : group[i];
        }

        List<int>[] itemAdj = new List<int>[n];
        for (int i = 0; i < n; i++) itemAdj[i] = new List<int>();
        int[] itemIndeg = new int[n];

        List<int>[] groupAdj = new List<int>[totalGroups];
        for (int i = 0; i < totalGroups; i++) groupAdj[i] = new List<int>();
        int[] groupIndeg = new int[totalGroups];

        for (int i = 0; i < n; i++) {
            foreach (int prev in beforeItems[i]) {
                itemAdj[prev].Add(i);
                itemIndeg[i]++;
                if (gId[prev] != gId[i]) {
                    groupAdj[gId[prev]].Add(gId[i]);
                    groupIndeg[gId[i]]++;
                }
            }
        }

        int[] groupOrder = TopoSort(totalGroups, groupAdj, groupIndeg);
        if (groupOrder == null) return Array.Empty<int>();

        int[] itemOrder = TopoSort(n, itemAdj, itemIndeg);
        if (itemOrder == null) return Array.Empty<int>();

        List<int>[] buckets = new List<int>[totalGroups];
        for (int i = 0; i < totalGroups; i++) buckets[i] = new List<int>();

        foreach (int item in itemOrder) {
            buckets[gId[item]].Add(item);
        }

        int[] result = new int[n];
        int writeIdx = 0;
        foreach (int g in groupOrder) {
            foreach (int item in buckets[g]) {
                result[writeIdx++] = item;
            }
        }

        return result;
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number} n
 * @param {number} m
 * @param {number[]} group
 * @param {number[][]} beforeItems
 * @return {number[]}
 */
var sortItems = function(n, m, group, beforeItems) {
    const gId = new Int32Array(n);
    let totalGroups = m;
    for (let i = 0; i < n; i++) {
        gId[i] = group[i] === -1 ? totalGroups++ : group[i];
    }

    const itemAdj = Array.from({ length: n }, () => []);
    const itemIndeg = new Int32Array(n);

    const groupAdj = Array.from({ length: totalGroups }, () => []);
    const groupIndeg = new Int32Array(totalGroups);

    for (let i = 0; i < n; i++) {
        const deps = beforeItems[i];
        for (let j = 0; j < deps.length; j++) {
            const prev = deps[j];
            itemAdj[prev].push(i);
            itemIndeg[i]++;

            if (gId[prev] !== gId[i]) {
                groupAdj[gId[prev]].push(gId[i]);
                groupIndeg[gId[i]]++;
            }
        }
    }

    function topoSort(count, adj, indeg) {
        const queue = new Int32Array(count);
        let head = 0, tail = 0;
        for (let i = 0; i < count; i++) {
            if (indeg[i] === 0) queue[tail++] = i;
        }

        const order = new Int32Array(count);
        let idx = 0;
        while (head < tail) {
            const u = queue[head++];
            order[idx++] = u;
            const neighbors = adj[u];
            for (let i = 0; i < neighbors.length; i++) {
                const v = neighbors[i];
                if (--indeg[v] === 0) {
                    queue[tail++] = v;
                }
            }
        }
        return idx === count ? order : null;
    }

    const groupOrder = topoSort(totalGroups, groupAdj, groupIndeg);
    if (!groupOrder) return [];

    const itemOrder = topoSort(n, itemAdj, itemIndeg);
    if (!itemOrder) return [];

    const buckets = Array.from({ length: totalGroups }, () => []);
    for (let i = 0; i < n; i++) {
        const item = itemOrder[i];
        buckets[gId[item]].push(item);
    }

    const result = new Array(n);
    let writeIdx = 0;
    for (let i = 0; i < totalGroups; i++) {
        const bucket = buckets[groupOrder[i]];
        for (let j = 0; j < bucket.length; j++) {
            result[writeIdx++] = bucket[j];
        }
    }

    return result;
};
```

---

### Typescript

```typescript
function sortItems(n: number, m: number, group: number[], beforeItems: number[][]): number[] {
    const gId = new Int32Array(n);
    let totalGroups = m;
    for (let i = 0; i < n; i++) {
        gId[i] = group[i] === -1 ? totalGroups++ : group[i];
    }

    const itemAdj: number[][] = Array.from({ length: n }, () => []);
    const itemIndeg = new Int32Array(n);

    const groupAdj: number[][] = Array.from({ length: totalGroups }, () => []);
    const groupIndeg = new Int32Array(totalGroups);

    for (let i = 0; i < n; i++) {
        const deps = beforeItems[i];
        for (let j = 0; j < deps.length; j++) {
            const prev = deps[j];
            itemAdj[prev].push(i);
            itemIndeg[i]++;

            if (gId[prev] !== gId[i]) {
                groupAdj[gId[prev]].push(gId[i]);
                groupIndeg[gId[i]]++;
            }
        }
    }

    const topoSort = (count: number, adj: number[][], indeg: Int32Array): Int32Array | null => {
        const queue = new Int32Array(count);
        let head = 0, tail = 0;
        for (let i = 0; i < count; i++) {
            if (indeg[i] === 0) queue[tail++] = i;
        }

        const order = new Int32Array(count);
        let idx = 0;
        while (head < tail) {
            const u = queue[head++];
            order[idx++] = u;
            const neighbors = adj[u];
            for (let i = 0; i < neighbors.length; i++) {
                const v = neighbors[i];
                if (--indeg[v] === 0) {
                    queue[tail++] = v;
                }
            }
        }
        return idx === count ? order : null;
    };

    const groupOrder = topoSort(totalGroups, groupAdj, groupIndeg);
    if (!groupOrder) return [];

    const itemOrder = topoSort(n, itemAdj, itemIndeg);
    if (!itemOrder) return [];

    const buckets: number[][] = Array.from({ length: totalGroups }, () => []);
    for (let i = 0; i < n; i++) {
        const item = itemOrder[i];
        buckets[gId[item]].push(item);
    }

    const result = new Array<number>(n);
    let writeIdx = 0;
    for (let i = 0; i < totalGroups; i++) {
        const bucket = buckets[groupOrder[i]];
        for (let j = 0; j < bucket.length; j++) {
            result[writeIdx++] = bucket[j];
        }
    }

    return result;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- Let $V = n$ be the number of items, $G \le 2n$ be the number of virtual + real groups, and $E = \sum_{i=0}^{n-1} |\text{beforeItems}[i]|$ be total dependency edges.
- **Graph Construction:** $\mathcal{O}(V + E)$.
- **Group Topological Sort:** $\mathcal{O}(G + E)$.
- **Item Topological Sort:** $\mathcal{O}(V + E)$.
- **Bucket Grouping & Concatenation:** $\mathcal{O}(V + G)$.
- **Total Time Complexity:** $\mathcal{O}(n + E)$, strictly linear in input size.

### Space Complexity
- Item and Group adjacency lists + in-degree arrays + buckets:
- **Total Auxiliary Space:** $\mathcal{O}(n + E)$.

---

## 10. Edge Cases & Defensive Engineering

1. **All Items Ungrouped (`group[i] == -1` everywhere):**
   - Each item gets a unique virtual group ID in $[m, m + n - 1]$. Both topological sorts become standard item topological sorting.
2. **Empty `beforeItems` (Zero Dependencies):**
   - All in-degrees start at `0`. Groups still cluster identically together contiguously.
3. **Cross-Group Cycle Without Item Cycle:**
   - Caught cleanly by `groupOrder == null` even though `itemOrder` succeeds.
4. **Intra-Group Cycle:**
   - Caught cleanly by `itemOrder == null` even though `groupOrder` has no intra-group edges.
5. **Empty Groups (`m` contains groups with 0 items):**
   - An empty group has `groupIndeg = 0`, appears in `groupOrder`, has an empty `buckets[g]`, and contributes 0 items during concatenation seamlessly.

---

## 11. Testing & Validation Matrix

| Test Case | $n, m$ | Key Scenario | Expected | Verification Angle |
| :---: | :---: | :--- | :---: | :--- |
| **Ex 1** | $8, 2$ | Mixed groups + ungrouped `-1` items | Valid topological sequence | Both group contiguity & dependencies satisfied |
| **Ex 2** | $8, 2$ | Intra-group item cycle `6->3->4->6` | `[]` | Item-level cycle detection |
| **Ex 3** | $4, 2$ | `0->2` and `3->1` across groups 0 and 1 | `[]` | Cross-group cycle without item cycle |
| **Edge 1** | $3, 1$ | Empty `beforeItems`, `group=[-1,-1,-1]` | Any permutation | All items ungrouped with zero edges |
| **Edge 2** | $2, 5$ | 3 empty groups (`m > n`) | Valid 2-item output | Empty groups handled cleanly without out-of-bounds |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Assign Unique Virtual IDs to `-1`:** Never keep `-1` as a single shared group—split ungrouped elements into distinct singleton groups `m, m+1, ...` so they do not artificially constrain each other.
- **Separate Macro (Group) & Micro (Item) DAGs:** Whenever ordering constraints have both intra-cluster and inter-cluster rules, build two graphs (Group DAG and Item DAG) and topologically sort both!
- **Global Item Order Automatically Sorts Inside Buckets:** Appending items to `buckets[group[item]]` in global topological order guarantees valid intra-group order without running separate topological sorts per group.
