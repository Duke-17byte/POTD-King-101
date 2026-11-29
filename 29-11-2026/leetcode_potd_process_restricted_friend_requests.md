# LeetCode POTD: Process Restricted Friend Requests

- **Problem Link:** [LeetCode 2076 - Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/description/?envType=daily-question&envId=2026-11-29)
- **Difficulty:** Hard
- **Topic Tags:** Graph Theory, Disjoint Set Union (DSU / Union-Find), Connected Components, Dynamic Connectivity, Transitive Relations
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Advanced Systems & Algorithm Interview Candidates (Google, Amazon, Meta, Apple, Citadel)

---

## 1. Problem Statement

You are given an integer $n$ indicating the number of people in a network, labeled from $0$ to $n - 1$. You are also given two 2D integer arrays:
1. `restrictions`, where $\text{restrictions}[i] = [x_i, y_i]$ indicates that person $x_i$ and person $y_i$ **cannot become friends**, either **directly or indirectly** through any chain of friends.
2. `requests`, where $\text{requests}[j] = [u_j, v_j]$ indicates that person $u_j$ and person $v_j$ wish to become friends.

Friendship is **symmetric** (if person $A$ is friends with person $B$, then $B$ is friends with $A$) and **transitive** (if person $A$ is friends with person $B$, and person $B$ is friends with person $C$, then $A$ and $C$ are indirect friends).

### Processing Rules
The requests are processed in the **exact sequential order** they appear in `requests`:
1. For request $[u_j, v_j]$, determine whether making $u_j$ and $v_j$ friends would violate **any** restriction in `restrictions`.
2. A restriction $[x, y]$ is **violated** if $x$ and $y$ end up in the **same connected component** (i.e. becoming direct or indirect friends).
3. If no restriction is violated:
   - The request is **successful** (`true`).
   - The friendship is formed, joining the components of $u_j$ and $v_j$ for all subsequent requests.
4. If forming the friendship would violate at least one restriction:
   - The request is **rejected** (`false`).
   - The friendship is **not formed**, and the state of the network remains unchanged.

Return a boolean array `result` of length equal to `requests.length`, where `result[j]` is `true` if the $j$-th request is successful, and `false` otherwise.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `n = 3, restrictions = [[0, 1]], requests = [[0, 2], [2, 1]]`
- **Output:** `[true, false]`
- **Explanation:**
  - Initial State: Each person is in their own component: $\{0\}, \{1\}, \{2\}$. Restriction: $0 \not\sim 1$.
  - **Request 0:** $[0, 2]$
    - Merging $\{0\}$ and $\{2\}$ produces component $\{0, 2\}$.
    - Restricted pair $[0, 1]$: $0 \in \{0, 2\}$, $1 \in \{1\}$ (different components $\implies$ no violation).
    - Request is **successful** (`true`).
    - Network components: $\{0, 2\}, \{1\}$.
  - **Request 1:** $[2, 1]$
    - Proposing merge of component of $2$ ($\{0, 2\}$) and component of $1$ ($\{1\}$).
    - If merged, the new component would be $\{0, 1, 2\}$, placing $0$ and $1$ in the same component.
    - This violates restriction $[0, 1]$!
    - Request is **rejected** (`false`).
  - **Final Output:** `[true, false]`.

```
Initial:   (0)      (1)      (2)       Restriction: 0 <---X---> 1

Request 1: [0, 2]
           (0)======(2)      (1)       Valid! Components: {0, 2}, {1}

Request 2: [2, 1]
           (0)======(2) - - -(1)       Rejected! (Would link 0 and 1 indirectly)
```

---

### Example 2
- **Input:** `n = 3, restrictions = [[0, 1]], requests = [[1, 2], [0, 2]]`
- **Output:** `[true, false]`
- **Explanation:**
  - **Request 0:** $[1, 2]$
    - Merging $\{1\}$ and $\{2\}$ gives $\{1, 2\}$. Restricted pair $[0, 1]$ remains in separate components $\{0\}$ and $\{1, 2\} \implies$ **true**.
  - **Request 1:** $[0, 2]$
    - Person $2$ is in component $\{1, 2\}$. Merging with $0$ would connect $0$ and $1 \implies$ **false**.

---

### Example 3
- **Input:** `n = 5, restrictions = [[0, 1], [1, 2], [2, 3]], requests = [[0, 4], [1, 2], [3, 1], [3, 4]]`
- **Output:** `[true, false, true, false]`
- **Explanation:**
  - Request 0 ($[0, 4]$): Merge $\{0\}$ and $\{4\} \to \{0, 4\}$. No restrictions violated $\implies$ **true**.
  - Request 1 ($[1, 2]$): Direct restriction $[1, 2]$ $\implies$ **false**.
  - Request 2 ($[3, 1]$): Merge $\{3\}$ and $\{1\} \to \{1, 3\}$. Restrictions check: $0 \not\sim 1$ (0 is in $\{0, 4\}$, 1 in $\{1, 3\}$), $1 \not\sim 2$ (2 is in $\{2\}$), $2 \not\sim 3$ (2 in $\{2\}$, 3 in $\{1, 3\}$) $\implies$ **true**.
  - Request 3 ($[3, 4]$): $3 \in \{1, 3\}$ and $4 \in \{0, 4\}$. Merging would merge $\{1, 3\}$ and $\{0, 4\}$ creating $\{0, 1, 3, 4\}$, violating restriction $[0, 1] \implies$ **false**.

---

## 3. Constraints & Scale Analysis

- $2 \le n \le 1000$
- $0 \le \text{restrictions.length} \le 1000$
- $\text{restrictions}[i].\text{length} == 2$
- $0 \le x_i, y_i \le n - 1$
- $x_i \neq y_i$
- $1 \le \text{requests.length} \le 1000$
- $\text{requests}[j].\text{length} == 2$
- $0 \le u_j, v_j \le n - 1$
- $u_j \neq v_j$

### Complexity Budget
- Number of requests: $Q \le 1000$.
- Number of restrictions: $R \le 1000$.
- Number of people: $n \le 1000$.
- Testing a request against all restrictions takes $\mathcal{O}(R \cdot \alpha(n))$ time, where $\alpha(n) \le 4$ is the nearly constant inverse Ackermann function.
- Across $Q$ queries:
  $$\text{Total Operations} \approx Q \cdot R \cdot \alpha(n) \le 1000 \times 1000 \times 4 \approx 4 \times 10^6 \text{ ops}$$
- This executes in less than $15\text{ ms}$, comfortably within standard competitive programming limits ($1\text{ s} \approx 10^8\text{ ops}$).

---

## 4. Key Insights & Algorithmic Design

### The Core Invariant
At any point in time, the friend network consists of disjoint connected components.
Each connected component is uniquely represented by its **canonical root** in a Disjoint Set Union (DSU) structure:
$$\text{root}(u) = \text{find}(u)$$

### Validating a Proposed Friendship $[u, v]$
When two individuals $u$ and $v$ want to form a friendship:
1. **Already in the same component:**
   If $\text{find}(u) == \text{find}(v)$, $u$ and $v$ are already friends (directly or indirectly). No new connections are formed, so no restrictions can possibly be violated. Return `true`.
2. **In different components:**
   Let $r_u = \text{find}(u)$ and $r_v = \text{find}(v)$ ($r_u \neq r_v$).
   Merging them would cause every member of component $r_u$ to become mutually connected to every member of component $r_v$.
   Therefore, the merge is valid **if and only if** there is NO restriction pair $[x, y]$ such that:
   - One endpoint is in $r_u$ and the other is in $r_v$:
     $$(\text{find}(x) == r_u \land \text{find}(y) == r_v) \quad \lor \quad (\text{find}(x) == r_v \land \text{find}(y) == r_u)$$
3. **Decision & State Transition:**
   - If **any** restriction satisfies the condition above: reject the request (`false`). Do **not** merge the DSU sets.
   - If **all** restrictions pass: accept the request (`true`). Call `union(r_u, r_v)` to merge the components.

```
       Component R_u                         Component R_v
    ┌─────────────────┐                   ┌─────────────────┐
    │       (u)       │                   │       (v)       │
    │      /   \      │                   │      /   \      │
    │    (a)   (x)────┼──── RESTRICTED ───┼────(y)   (b)    │
    └─────────────────┘                   └─────────────────┘
                                ▲
                                │
          If x is in R_u AND y is in R_v, MERGE IS FORBIDDEN!
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A[Start: n, restrictions, requests] --> B[Initialize DSU with n nodes]
    B --> C[Initialize empty result list]
    C --> D[Loop each request u, v in requests]
    D --> E[ru = find u; rv = find v]
    E --> F{ru == rv?}
    F -->|Yes: Already friends| G[Append true to result]
    F -->|No: Different groups| H[Set canMerge = true]
    H --> I[Iterate through each restriction x, y]
    I --> J[rx = find x; ry = find y]
    J --> K{rx == ru and ry == rv OR rx == rv and ry == ru?}
    K -->|Yes: Conflict!| L[canMerge = false; Break loop]
    K -->|No: Valid so far| M{More restrictions?}
    M -->|Yes| I
    M -->|No| N{canMerge == true?}
    L --> N
    N -->|Yes| O[union ru, rv; Append true to result]
    N -->|No| P[Append false to result]
    G --> Q{More requests?}
    O --> Q
    P --> Q
    Q -->|Yes| D
    Q -->|No| R[Return result array]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Graph BFS/DFS Per Query | DSU with Restriction Probing (Optimal) |
| :--- | :--- | :--- |
| **Component Representation** | Adjacency List graph | Array-based Disjoint Set with Path Compression |
| **Check Mechanism** | Trial edge addition + BFS to check each restriction pair | $\mathcal{O}(1)$ root equality check per restriction |
| **Rollback Mechanism** | Edge removal and graph reconstruction on conflict | Simple skip of `union()` call (zero rollback needed) |
| **Time Complexity** | $\mathcal{O}(Q \cdot (V + E + R \cdot (V + E)))$ | $\mathcal{O}(Q \cdot (R \cdot \alpha(n)))$ |
| **Execution Time** | TLE ($> 2000\text{ ms}$) | $< 15\text{ ms}$ |
| **Space Complexity** | $\mathcal{O}(V + E)$ | $\mathcal{O}(n)$ |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Graph Reconstruction & BFS (Naive - TLE)
```text
function friendRequestsNaive(n, restrictions, requests):
    adj = array of empty lists of size n
    result = []
    
    for (u, v) in requests:
        // Temporarily add edge
        adj[u].append(v)
        adj[v].append(u)
        
        valid = true
        for (x, y) in restrictions:
            if isReachableBFS(adj, x, y):
                valid = false
                break
                
        if valid:
            result.append(true)
        else:
            // Rollback edge
            adj[u].remove(v)
            adj[v].remove(u)
            result.append(false)
            
    return result
```

### Method 2: Disjoint Set Union (Optimal - Pro)
```text
class DSU:
    parent = [0 ... n-1]
    rank = [0 ... 0]
    
    function find(i):
        if parent[i] == i:
            return i
        parent[i] = find(parent[i]) // Path compression
        return parent[i]
        
    function union(i, j):
        root_i = find(i)
        root_j = find(j)
        if root_i != root_j:
            if rank[root_i] < rank[root_j]:
                parent[root_i] = root_j
            else if rank[root_i] > rank[root_j]:
                parent[root_j] = root_i
            else:
                parent[root_j] = root_i
                rank[root_i] += 1

function friendRequests(n, restrictions, requests):
    dsu = new DSU(n)
    result = []
    
    for (u, v) in requests:
        ru = dsu.find(u)
        rv = dsu.find(v)
        
        if ru == rv:
            result.append(true)
            continue
            
        canMerge = true
        for (x, y) in restrictions:
            rx = dsu.find(x)
            ry = dsu.find(y)
            if (rx == ru and ry == rv) or (rx == rv and ry == ru):
                canMerge = false
                break
                
        if canMerge:
            dsu.union(ru, rv)
            result.append(true)
        else:
            result.append(false)
            
    return result
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    static class DSU {
        private final int[] parent;
        private final int[] rank;

        public DSU(int n) {
            parent = new int[n];
            rank = new int[n];
            for (int i = 0; i < n; i++) {
                parent[i] = i;
            }
        }

        public int find(int i) {
            if (parent[i] == i) {
                return i;
            }
            return parent[i] = find(parent[i]); // Path compression
        }

        public void union(int rootI, int rootJ) {
            if (rootI != rootJ) {
                if (rank[rootI] < rank[rootJ]) {
                    parent[rootI] = rootJ;
                } else if (rank[rootI] > rank[rootJ]) {
                    parent[rootJ] = rootI;
                } else {
                    parent[rootJ] = rootI;
                    rank[rootI]++;
                }
            }
        }
    }

    /**
     * Determines whether each friend request can be accepted without violating restrictions.
     */
    public boolean[] friendRequests(int n, int[][] restrictions, int[][] requests) {
        DSU dsu = new DSU(n);
        int q = requests.length;
        boolean[] result = new boolean[q];

        for (int i = 0; i < q; i++) {
            int u = requests[i][0];
            int v = requests[i][1];

            int rootU = dsu.find(u);
            int rootV = dsu.find(v);

            // Already in the same friend group
            if (rootU == rootV) {
                result[i] = true;
                continue;
            }

            // Check against all restrictions
            boolean canMerge = true;
            for (int[] res : restrictions) {
                int rootX = dsu.find(res[0]);
                int rootY = dsu.find(res[1]);

                if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                    canMerge = false;
                    break;
                }
            }

            if (canMerge) {
                dsu.union(rootU, rootV);
                result[i] = true;
            } else {
                result[i] = false;
            }
        }

        return result;
    }
}
```

---

### Python3

```python
from typing import List

class DSU:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, i: int) -> int:
        if self.parent[i] == i:
            return i
        self.parent[i] = self.find(self.parent[i])  # Path compression
        return self.parent[i]

    def union(self, root_i: int, root_j: int) -> None:
        if root_i != root_j:
            if self.rank[root_i] < self.rank[root_j]:
                self.parent[root_i] = root_j
            elif self.rank[root_i] > self.rank[root_j]:
                self.parent[root_j] = root_i
            else:
                self.parent[root_j] = root_i
                self.rank[root_i] += 1

class Solution:
    def friendRequests(self, n: int, restrictions: List[List[int]], requests: List[List[int]]) -> List[bool]:
        """
        Processes restricted friend requests using Disjoint Set Union (DSU).
        """
        dsu = DSU(n)
        result = []

        for u, v in requests:
            root_u = dsu.find(u)
            root_v = dsu.find(v)

            # Already in the same group
            if root_u == root_v:
                result.append(True)
                continue

            can_merge = True
            for x, y in restrictions:
                root_x = dsu.find(x)
                root_y = dsu.find(y)

                if (root_x == root_u and root_y == root_v) or (root_x == root_v and root_y == root_u):
                    can_merge = False
                    break

            if can_merge:
                dsu.union(root_u, root_v)
                result.append(True)
            else:
                result.append(False)

        return result
```

---

### C++ (17)

```cpp
#include <vector>
#include <numeric>

using namespace std;

class DSU {
private:
    vector<int> parent;
    vector<int> rank;

public:
    DSU(int n) : parent(n), rank(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int i) {
        if (parent[i] == i) return i;
        return parent[i] = find(parent[i]);
    }

    void unite(int rootI, int rootJ) {
        if (rootI != rootJ) {
            if (rank[rootI] < rank[rootJ]) {
                parent[rootI] = rootJ;
            } else if (rank[rootI] > rank[rootJ]) {
                parent[rootJ] = rootI;
            } else {
                parent[rootJ] = rootI;
                rank[rootI]++;
            }
        }
    }
};

class Solution {
public:
    vector<bool> friendRequests(int n, vector<vector<int>>& restrictions, vector<vector<int>>& requests) {
        DSU dsu(n);
        const int q = static_cast<int>(requests.size());
        vector<bool> result(q);

        for (int i = 0; i < q; ++i) {
            int u = requests[i][0];
            int v = requests[i][1];

            int rootU = dsu.find(u);
            int rootV = dsu.find(v);

            if (rootU == rootV) {
                result[i] = true;
                continue;
            }

            bool canMerge = true;
            for (const auto& res : restrictions) {
                int rootX = dsu.find(res[0]);
                int rootY = dsu.find(res[1]);

                if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                    canMerge = false;
                    break;
                }
            }

            if (canMerge) {
                dsu.unite(rootU, rootV);
                result[i] = true;
            } else {
                result[i] = false;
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
#include <stdbool.h>

typedef struct {
    int* parent;
    int* rank;
} DSU;

static DSU* createDSU(int n) {
    DSU* dsu = (DSU*)malloc(sizeof(DSU));
    dsu->parent = (int*)malloc(n * sizeof(int));
    dsu->rank = (int*)calloc(n, sizeof(int));
    for (int i = 0; i < n; i++) {
        dsu->parent[i] = i;
    }
    return dsu;
}

static int findDSU(DSU* dsu, int i) {
    if (dsu->parent[i] == i) return i;
    return dsu->parent[i] = findDSU(dsu, dsu->parent[i]);
}

static void unionDSU(DSU* dsu, int rootI, int rootJ) {
    if (rootI != rootJ) {
        if (dsu->rank[rootI] < dsu->rank[rootJ]) {
            dsu->parent[rootI] = rootJ;
        } else if (dsu->rank[rootI] > dsu->rank[rootJ]) {
            dsu->parent[rootJ] = rootI;
        } else {
            dsu->parent[rootJ] = rootI;
            dsu->rank[rootI]++;
        }
    }
}

static void freeDSU(DSU* dsu) {
    free(dsu->parent);
    free(dsu->rank);
    free(dsu);
}

/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
bool* friendRequests(int n, int** restrictions, int restrictionsSize, int* restrictionsColSize, 
                     int** requests, int requestsSize, int* requestsColSize, int* returnSize) {
    DSU* dsu = createDSU(n);
    bool* result = (bool*)malloc(requestsSize * sizeof(bool));
    *returnSize = requestsSize;

    for (int i = 0; i < requestsSize; i++) {
        int u = requests[i][0];
        int v = requests[i][1];

        int rootU = findDSU(dsu, u);
        int rootV = findDSU(dsu, v);

        if (rootU == rootV) {
            result[i] = true;
            continue;
        }

        bool canMerge = true;
        for (int j = 0; j < restrictionsSize; j++) {
            int rootX = findDSU(dsu, restrictions[j][0]);
            int rootY = findDSU(dsu, restrictions[j][1]);

            if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                canMerge = false;
                break;
            }
        }

        if (canMerge) {
            unionDSU(dsu, rootU, rootV);
            result[i] = true;
        } else {
            result[i] = false;
        }
    }

    freeDSU(dsu);
    return result;
}
```

---

### C#

```csharp
using System;

public class Solution {
    class DSU {
        private readonly int[] parent;
        private readonly int[] rank;

        public DSU(int n) {
            parent = new int[n];
            rank = new int[n];
            for (int i = 0; i < n; i++) parent[i] = i;
        }

        public int Find(int i) {
            if (parent[i] == i) return i;
            return parent[i] = Find(parent[i]);
        }

        public void Union(int rootI, int rootJ) {
            if (rootI != rootJ) {
                if (rank[rootI] < rank[rootJ]) {
                    parent[rootI] = rootJ;
                } else if (rank[rootI] > rank[rootJ]) {
                    parent[rootJ] = rootI;
                } else {
                    parent[rootJ] = rootI;
                    rank[rootI]++;
                }
            }
        }
    }

    public bool[] FriendRequests(int n, int[][] restrictions, int[][] requests) {
        DSU dsu = new DSU(n);
        int q = requests.Length;
        bool[] result = new bool[q];

        for (int i = 0; i < q; i++) {
            int u = requests[i][0];
            int v = requests[i][1];

            int rootU = dsu.Find(u);
            int rootV = dsu.Find(v);

            if (rootU == rootV) {
                result[i] = true;
                continue;
            }

            bool canMerge = true;
            foreach (var res in restrictions) {
                int rootX = dsu.Find(res[0]);
                int rootY = dsu.Find(res[1]);

                if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                    canMerge = false;
                    break;
                }
            }

            if (canMerge) {
                dsu.Union(rootU, rootV);
                result[i] = true;
            } else {
                result[i] = false;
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
 * @param {number[][]} restrictions
 * @param {number[][]} requests
 * @return {boolean[]}
 */
var friendRequests = function(n, restrictions, requests) {
    const parent = new Int32Array(n);
    const rank = new Int32Array(n);
    for (let i = 0; i < n; i++) parent[i] = i;

    function find(i) {
        if (parent[i] === i) return i;
        return parent[i] = find(parent[i]);
    }

    function union(rootI, rootJ) {
        if (rootI !== rootJ) {
            if (rank[rootI] < rank[rootJ]) {
                parent[rootI] = rootJ;
            } else if (rank[rootI] > rank[rootJ]) {
                parent[rootJ] = rootI;
            } else {
                parent[rootJ] = rootI;
                rank[rootI]++;
            }
        }
    }

    const q = requests.length;
    const rLen = restrictions.length;
    const result = new Array(q);

    for (let i = 0; i < q; i++) {
        const u = requests[i][0];
        const v = requests[i][1];

        const rootU = find(u);
        const rootV = find(v);

        if (rootU === rootV) {
            result[i] = true;
            continue;
        }

        let canMerge = true;
        for (let j = 0; j < rLen; j++) {
            const rootX = find(restrictions[j][0]);
            const rootY = find(restrictions[j][1]);

            if ((rootX === rootU && rootY === rootV) || (rootX === rootV && rootY === rootU)) {
                canMerge = false;
                break;
            }
        }

        if (canMerge) {
            union(rootU, rootV);
            result[i] = true;
        } else {
            result[i] = false;
        }
    }

    return result;
};
```

---

### Typescript

```typescript
class DSU {
    private parent: Int32Array;
    private rank: Int32Array;

    constructor(n: number) {
        this.parent = new Int32Array(n);
        this.rank = new Int32Array(n);
        for (let i = 0; i < n; i++) this.parent[i] = i;
    }

    find(i: number): number {
        if (this.parent[i] === i) return i;
        return this.parent[i] = this.find(this.parent[i]);
    }

    union(rootI: number, rootJ: number): void {
        if (rootI !== rootJ) {
            if (this.rank[rootI] < this.rank[rootJ]) {
                this.parent[rootI] = rootJ;
            } else if (this.rank[rootI] > this.rank[rootJ]) {
                this.parent[rootJ] = rootI;
            } else {
                this.parent[rootJ] = rootI;
                this.rank[rootI]++;
            }
        }
    }
}

function friendRequests(n: number, restrictions: number[][], requests: number[][]): boolean[] {
    const dsu = new DSU(n);
    const q = requests.length;
    const rLen = restrictions.length;
    const result = new Array<boolean>(q);

    for (let i = 0; i < q; i++) {
        const [u, v] = requests[i];
        const rootU = dsu.find(u);
        const rootV = dsu.find(v);

        if (rootU === rootV) {
            result[i] = true;
            continue;
        }

        let canMerge = true;
        for (let j = 0; j < rLen; j++) {
            const rootX = dsu.find(restrictions[j][0]);
            const rootY = dsu.find(restrictions[j][1]);

            if ((rootX === rootU && rootY === rootV) || (rootX === rootV && rootY === rootU)) {
                canMerge = false;
                break;
            }
        }

        if (canMerge) {
            dsu.union(rootU, rootV);
            result[i] = true;
        } else {
            result[i] = false;
        }
    }

    return result;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **DSU Operations:** With both **Path Compression** and **Union by Rank**, each `find` and `union` runs in amortized $\mathcal{O}(\alpha(n))$ time, where $\alpha(n) \le 4$ for all practical $n \le 10^9$.
- **Per Request:**
  - Finding roots of $u$ and $v$: $\mathcal{O}(\alpha(n))$.
  - If distinct, scanning $R$ restrictions: $2R$ `find` calls $\implies \mathcal{O}(R \cdot \alpha(n))$.
  - Performing union if valid: $\mathcal{O}(\alpha(n))$.
- **Total Time Complexity:** $\mathcal{O}(Q \cdot R \cdot \alpha(n))$.
  With $Q, R \le 1000$, total basic operations $\approx 2 \times 10^6$, running in under $15\text{ ms}$.

### Space Complexity
- **DSU Data Structures:** `parent` and `rank` arrays of size $n$: $\mathcal{O}(n)$.
- **Output Storage:** Boolean array of size $Q$: $\mathcal{O}(Q)$.
- **Total Space Complexity:** $\mathcal{O}(n + Q)$ auxiliary space, consuming $< 1\text{ MB}$.

---

## 10. Edge Cases & Defensive Engineering

1. **Self-Requests / Existing Friends ($root_u == root_v$):**
   - If two people are already in the same component, approving the request changes nothing in the graph. The check `if (rootU == rootV)` instantly returns `true` without scanning restrictions.
2. **Direct Restriction ($[u, v]$ is restricted):**
   - If $[u, v]$ appears directly in `restrictions`, `rootX == rootU` and `rootY == rootV` will immediately be caught on that restriction and return `false`.
3. **Indirect / Transitive Violations:**
   - The key power of DSU: restrictions are validated at the **root component** level. Whether $x$ and $y$ are direct acquaintances or 10 hops away, `find(x)` yields the component root, instantly detecting indirect linkage.
4. **Zero Restrictions ($R = 0$):**
   - The loop over restrictions completes trivially; every valid request is approved (`true`).
5. **No Feasible Friendships:**
   - Every request attempts to merge components prohibited by restrictions; correctly outputs all `false`.

---

## 11. Testing & Validation Matrix

| Test Case | $n$ | `restrictions` | `requests` | Expected | Key Verification Angle |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Ex 1** | $3$ | `[[0, 1]]` | `[[0, 2], [2, 1]]` | `[true, false]` | 2-hop indirect conflict detection |
| **Ex 2** | $3$ | `[[0, 1]]` | `[[1, 2], [0, 2]]` | `[true, false]` | Symmetric root verification |
| **Ex 3** | $5$ | `[[0,1],[1,2],[2,3]]` | `[[0,4],[1,2],[3,1],[3,4]]` | `[true, false, true, false]` | Multi-component cascading merges |
| **Edge 1** | $4$ | `[]` | `[[0, 1], [2, 3], [1, 2]]` | `[true, true, true]` | Empty restrictions set |
| **Edge 2** | $2$ | `[[0, 1]]` | `[[0, 1]]` | `[false]` | Direct contradiction on single request |
| **Edge 3** | $3$ | `[[0, 1]]` | `[[0, 2], [0, 2]]` | `[true, true]` | Duplicate request after friendship formed |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Dynamic Connectivity with Prohibitions:** Whenever dynamic merging operations must obey "forbidden pair" invariants, DSU is the gold standard. Check the root representatives before committing the union.
- **Never Union Before Validating:** Always treat union requests as **hypothetical** until all restrictions verify that `(find(x) == ru && find(y) == rv)` does not occur.
- **Path Compression + Rank is Crucial:** Because we call `find()` on all restrictions for each request, keeping tree heights flat ensures $\mathcal{O}(\alpha(n))$ near-instant lookups.
