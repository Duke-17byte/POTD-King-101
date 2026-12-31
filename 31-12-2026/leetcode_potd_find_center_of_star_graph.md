# Find Center of Star Graph (LeetCode 1791)

> **Date:** 31-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/description/?envType=daily-question&envId=2026-12-31)  
> **Topics:** `Graph` · `Star Graph` · `Math` · `Greedy`  
> **Optimal Complexity:** $\mathcal{O}(1)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

There is an undirected **star graph** consisting of $n$ nodes labeled from `1` to `n`. A star graph has **one center node** connected to every other node by an edge (so it has `n - 1` edges total, and every non-center leaf node has degree `1`).

Given a 2D integer array `edges` where `edges[i] = [u_i, v_i]` indicates an undirected edge between `u_i` and `v_i`, return the **center node** of the given star graph.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`edges = [[1, 2], [2, 3], [4, 2]]`)
- **Input:** `edges = [[1, 2], [2, 3], [4, 2]]`
- **Output:** `2`
- **Star Graph Diagram:**
  ```text
         (1)
          |
   (4) ── (2) ── (3)     <- Center node 2 appears in EVERY edge!

  edges[0] = [1, 2]
  edges[1] = [2, 3]
  Common node between edges[0] and edges[1] = 2 -> Return 2!
  ```

---

### Example 2 (`edges = [[1, 2], [5, 1], [1, 3], [1, 4]]`)
- **Input:** `edges = [[1, 2], [5, 1], [1, 3], [1, 4]]`
- **Output:** `1`
- **Star Graph Diagram:**
  ```text
         (5)
          |
   (2) ── (1) ── (3)
          |
         (4)

  edges[0] = [1, 2],  edges[1] = [5, 1]
  Since node 1 is present in both edges[0] and edges[1] -> Return 1!
  ```

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Number of nodes ($n$) | $3 \le n \le 10^5$ | `edges.length = n - 1 >= 2`, guaranteeing `edges[0]` and `edges[1]` always exist! |
| Edge endpoints | $1 \le u_i, v_i \le n$, $u_i \neq v_i$ | No self-loops or duplicate edges. |
| Valid star graph | Guaranteed | Every edge connects `{center, leaf_i}`, where every leaf appears in **only one** edge. |

---

## 4. Visual Architecture: Why Inspecting Just 2 Edges Suffices ($\mathcal{O}(1)$)

In a valid star graph on $n \ge 3$ vertices:
1. The **center node** $c$ has degree $n - 1 \ge 2$, meaning $c$ belongs to **every** edge — in particular, $c \in \text{edges}[0]$ **and** $c \in \text{edges}[1]$.
2. Every **leaf node** has degree `1`, so it belongs to **at most one** edge across the entire `edges` array.
3. Because `edges` contains no duplicate edges, the remaining non-center endpoint of `edges[0]` cannot appear in `edges[1]`.

Therefore, the intersection of just the **first two edges** (`edges[0] ∩ edges[1]`) contains **only** the center node $c$! Checking `edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]` instantly resolves the center in **constant $\mathcal{O}(1)$ time and space** without reading the remaining $n - 3$ edges!

```text
  edges[0] = [ a , b ]       (either a is center or b is center)
  edges[1] = [ c , d ]

  Is (a == c) or (a == d)?
     ├── YES  ──►  a appears in two distinct edges -> a MUST be center!
     └── NO   ──►  b MUST appear in edges[1]       -> b MUST be center!
```

---

## 5. Flowchart of Optimal $\mathcal{O}(1)$ Solution

```mermaid
flowchart TD
    Start(["Start: findCenter(edges)"]) --> Read["a = edges[0][0], b = edges[0][1]; c = edges[1][0], d = edges[1][1]"]
    Read --> Check{"a == c OR a == d?"}
    Check -- "Yes" --> RetA(["Return a"])
    Check -- "No" --> RetB(["Return b"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetA fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetB fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

| Test Input `edges` | `a = edges[0][0]` | `b = edges[0][1]` | `edges[1] = [c, d]` | `a == c \|\| a == d` | Returned Center |
| :--- | :-: | :-: | :-: | :-: | :-: |
| `[[1, 2], [2, 3], [4, 2]]` | `1` | `2` | `[2, 3]` | `False` | **`2`** |
| `[[1, 2], [5, 1], [1, 3], [1, 4]]` | `1` | `2` | `[5, 1]` | `True` | **`1`** |
| `[[3, 4], [4, 1], [2, 4]]` | `3` | `4` | `[4, 1]` | `False` | **`4`** |
| `[[4, 3], [4, 2], [4, 1]]` | `4` | `3` | `[4, 2]` | `True` | **`4`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Full Degree Counting Array ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Allocate a `deg[1 .. n]` array (`n = edges.length + 1`), loop over all `edges` incrementing `deg[u]++` and `deg[v]++`, then scan `1 .. n` to return the node with `deg[i] == n - 1`.
- **Why it is suboptimal:** Touches all $n - 1$ edges and allocates $\mathcal{O}(n)$ extra memory when only `2` edges are needed.
- **Pseudocode:**
```text
function findCenter_Naive(edges):
    n = len(edges) + 1
    deg = [0] * (n + 1)
    for (u, v) in edges:
        deg[u] += 1
        deg[v] += 1
    for i from 1 to n:
        if deg[i] == n - 1:
            return i
```

---

### Method 2: Better — Early Exit on First Degree-2 Vertex ($\mathcal{O}(1)$ Effective Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Since leaves have degree `1`, any vertex appearing **twice** must be the center. Using a `seen` hash set or boolean array, return immediately when an endpoint is already seen (guaranteed on `edges[1]`).
- **Trade-off:** Stops in 2 edges, **but** still allocates a set/array structure.
- **Pseudocode:**
```text
function findCenter_EarlyExit(edges):
    seen = empty Set
    for (u, v) in edges:
        if u in seen: return u
        if v in seen: return v
        seen.add(u)
        seen.add(v)
```

---

### Method 3: Pro — Direct Intersection of First Two Edges ($\mathcal{O}(1)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Compare `edges[0][0]` directly against `edges[1][0]` and `edges[1][1]`. Zero loops, zero auxiliary arrays, constant `O(1)` time and space.
- **Pseudocode:**
```text
function findCenter_Pro(edges):
    a = edges[0][0]
    b = edges[0][1]
    c = edges[1][0]
    d = edges[1][1]
    if a == c or a == d:
        return a
    return b
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public int findCenter(int[][] edges) {
        // Step 1: Extract endpoints of the first two edges (n >= 3 guarantees >= 2 edges)
        int a = edges[0][0], b = edges[0][1];
        int c = edges[1][0], d = edges[1][1];

        // Step 2: The unique node shared between edges[0] and edges[1] must be the star center
        // If 'a' matches either endpoint of edges[1], 'a' is the center; otherwise 'b' is
        return (a == c || a == d) ? a : b;
    }
}
```

---

### Python 3

```python
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        # Step 1: Grab the endpoints of the first two edges
        a, b = edges[0]
        c, d = edges[1]

        # Step 2: Since leaves have degree 1 and the center touches every edge,
        # the common vertex between edges[0] and edges[1] is the star center
        return a if (a == c or a == d) else b
```

---

### C

```c
int findCenter(int** edges, int edgesSize, int* edgesColSize) {
    // Unused size parameters (problem guarantees edgesSize = n - 1 >= 2 and 2 endpoints per edge)
    (void)edgesSize;
    (void)edgesColSize;

    // Step 1: Read the endpoints of edges[0] and edges[1]
    int a = edges[0][0];
    int b = edges[0][1];
    int c = edges[1][0];
    int d = edges[1][1];

    // Step 2: Whichever endpoint of edges[0] also appears in edges[1] is the center
    return (a == c || a == d) ? a : b;
}
```

---

### C++

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    int findCenter(vector<vector<int>>& edges) {
        // Step 1: Inspect only the first two edges
        int a = edges[0][0], b = edges[0][1];
        int c = edges[1][0], d = edges[1][1];

        // Step 2: Return the vertex common to both edges (the star center)
        return (a == c || a == d) ? a : b;
    }
};
```

---

### C#

```csharp
public class Solution {
    public int FindCenter(int[][] edges) {
        // Step 1: Read endpoints from the first two edges
        int a = edges[0][0], b = edges[0][1];
        int c = edges[1][0], d = edges[1][1];

        // Step 2: The shared node between edges[0] and edges[1] is the unique center
        return (a == c || a == d) ? a : b;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number[][]} edges
 * @return {number}
 */
var findCenter = function(edges) {
    // Step 1: Destructure endpoints of the first two edges
    const [a, b] = edges[0];
    const [c, d] = edges[1];

    // Step 2: The star center touches every edge, so it is the common vertex in both edges
    return (a === c || a === d) ? a : b;
};
```

---

### TypeScript

```typescript
function findCenter(edges: number[][]): number {
    // Step 1: Destructure the first two edges in O(1)
    const [a, b]: number[] = edges[0];
    const [c, d]: number[] = edges[1];

    // Step 2: Return the shared node between edges[0] and edges[1]
    return (a === c || a === d) ? a : b;
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Degree Array** | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | Scans all `n - 1` edges unnecessarily. |
| **Method 2: Early-Exit Set** | $\mathcal{O}(1)$ | $\mathcal{O}(n)$ / $\mathcal{O}(1)$ | Stops after 2 edges, still uses a set/array. |
| **Method 3: Two-Edge Intersection (Optimal)** | **$\mathcal{O}(1)$** | **$\mathcal{O}(1)$** | Inspects exactly 4 integers regardless of $n \le 10^5$. |

---

## 10. Edge Cases & Common Pitfalls

1. **Assuming the Center Is Always `edges[0][0]`:**
   - **Pitfall:** Returning `edges[0][0]` directly fails on `[[1, 2], [2, 3], [4, 2]]` where the center `2` is `edges[0][1]`.
   - **Fix:** Always test whether `edges[0][0]` matches `edges[1][0]` or `edges[1][1]`; otherwise return `edges[0][1]`.
2. **Writing an $\mathcal{O}(n)$ Adjacency List:**
   - **Pitfall:** Building `vector<vector<int>> adj(n + 1)` allocates hundreds of thousands of vectors when only 2 edges determine the center.
   - **Fix:** Leverage the **star graph structural invariant** (`n >= 3` and center degree = `n - 1`).

---

## 11. Key Takeaways & Interview Tips

- **Always Exploit Structural Guarantees:** When a problem guarantees a specific graph topology (star graph, complete graph, tree), check whether global properties collapse $\mathcal{O}(V + E)$ graph traversals into **$\mathcal{O}(1)$** checks!
- **Follow-Up Question:** *"What if the input wasn't guaranteed to be a valid star graph?"* — Explain that in a verification variant, you would first get candidate $c$ from `edges[0]` and `edges[1]` in $\mathcal{O}(1)$, then verify in $\mathcal{O}(n)$ that every edge contains $c$ and all other endpoints are distinct (`Set` size `n`)!
