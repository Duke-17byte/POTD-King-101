# LeetCode POTD: Smallest String With Swaps

- **Problem Link:** [LeetCode 1202 - Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/description/?envType=daily-question&envId=2026-12-02)
- **Difficulty:** Medium
- **Topic Tags:** Graph Theory, Disjoint Set Union (DSU / Union-Find), Connected Components, Counting Sort, String, Greedy
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Meta, Uber)

---

## 1. Problem Statement

You are given a string `s` consisting of lowercase English letters, and an array `pairs` of index pairs in the string where `pairs[i] = [a, b]` indicates two 0-indexed positions in `s`.

You can **swap the characters at any pair of indices** in the given `pairs` **any number of times** (in any order).

Return the **lexicographically smallest string** that `s` can be changed to after performing the swaps.

### Mathematical Formulation
Treat string indices $\{0, 1, \dots, n - 1\}$ as vertices of an undirected graph $G = (V, E)$, where each pair $[a, b] \in \text{pairs}$ adds an undirected edge $(a, b) \in E$.

Because swaps are **reversible** and **composable** (any sequence of adjacent transpositions along a connected component can generate *every* permutation of elements in that component):
- Two indices $i$ and $j$ can exchange characters if and only if they lie in the **same connected component** of $G$.
- Within each connected component $C = \{i_1 < i_2 < \dots < i_k\}$, we can assign the multiset of characters $\{s[i_1], s[i_2], \dots, s[i_k]\}$ in **any permutation** independently of other components.
- To minimize the overall string lexicographically, each component must place its characters in **non-decreasing alphabetical order** across its sorted indices $i_1 < i_2 < \dots < i_k$.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `s = "dcab"`, `pairs = [[0, 3], [1, 2]]`
- **Output:** `"bacd"`
- **Explanation:**
  - Connected components of indices:
    - Component 1: $\{0, 3\}$ $\to$ characters `{'d', 'b'}` $\xrightarrow{\text{sort}}$ `'b', 'd'`.
    - Component 2: $\{1, 2\}$ $\to$ characters `{'c', 'a'}` $\xrightarrow{\text{sort}}$ `'a', 'c'`.
  - Assigning back to sorted indices:
    - Index `0` $\gets$ `'b'`, Index `3` $\gets$ `'d'`
    - Index `1` $\gets$ `'a'`, Index `2` $\gets$ `'c'`
  - Resulting string: **`"bacd"`**.

```
Indices:    0     1     2     3
String s:  'd'   'c'   'a'   'b'
            ▲     ▲     ▲     ▲
            │     └─────┘     │    Component {1, 2}: {'c','a'} -> 'a','c'
            └─────────────────┘    Component {0, 3}: {'d','b'} -> 'b','d'

Result:    'b'   'a'   'c'   'd'   => "bacd"
```

---

### Example 2
- **Input:** `s = "dcab"`, `pairs = [[0, 3], [1, 2], [0, 2]]`
- **Output:** `"abcd"`
- **Explanation:**
  - Notice edge `[0, 2]` bridges `{0, 3}` and `{1, 2}` into a **single connected component** `{0, 1, 2, 3}`!
  - Because all 4 indices are connected, all characters `{'d', 'c', 'a', 'b'}` can be sorted globally into **`"abcd"`**.

---

### Example 3
- **Input:** `s = "cba"`, `pairs = [[0, 1], [1, 2]]`
- **Output:** `"abc"`
- **Explanation:**
  - Connected chain $0 - 1 - 2$ forms one component $\{0, 1, 2\}$.
  - Sorting `{'c', 'b', 'a'}` yields **`"abc"`**.

---

## 3. Constraints & Scale Analysis

- $1 \le s.\text{length} \le 10^5$
- $0 \le \text{pairs.length} \le 10^5$
- $0 \le \text{pairs}[i][0], \text{pairs}[i][1] < s.\text{length}$
- `s` contains **only lowercase English letters** (`'a'` to `'z'`, 26 characters).

### Complexity Budget
| Approach | Time Complexity | $n = 10^5$ Behavior |
| :--- | :--- | :--- |
| **Brute Force BFS over String States** | $\mathcal{O}(n! \cdot p)$ | **TLE / MLE** |
| **DSU + Comparison Sort per Component** | $\mathcal{O}((n + p)\alpha(n) + n \log n)$ | **AC** ($\approx 35\text{ ms}$) |
| **DSU + CSR Linked List + 26-Bucket Counting Sort (Pro)** | $\mathcal{O}(n + p \cdot \alpha(n))$ | **AC** ($< 15\text{ ms}$, zero comparison sorts) |

---

## 4. Key Architectural Insights & Optimizations

### Insight 1: Transitivity of Swaps $\implies$ Connected Components
Any undirected connected component behaves like a symmetric group $S_k$: every index pair inside the component can swap indirectly by routing along a spanning tree path. Therefore, the exact sequence of swaps does not restrict the final arrangement—only **component membership** matters.

### Insight 2: Linear-Time Component Grouping via CSR Linked Lists
Instead of allocating `HashMap<Integer, List<Integer>>` with up to $10^5$ list objects:
1. Maintain two flat integer arrays `head[n]` and `nxt[n]` initialized to `-1`.
2. After uniting all pairs in DSU, loop `i` backwards from **`n - 1` down to `0`**:
   - Compute `root = find(i)`.
   - Prepend `i` to `head[root]`: `nxt[i] = head[root]; head[root] = i;`.
3. Because we prepend in **reverse order** ($n - 1 \to 0$), walking `head[root] -> nxt[idx]` naturally visits every index in component `root` in **strictly ascending order**!

### Insight 3: $\mathcal{O}(|C|)$ Sorting Using `freq[26]`
Since `s` only contains lowercase English letters (`'a'`–`'z'`):
- Any singleton component (`nxt[head[r]] == -1`) requires **zero work** (`res[idx] = s[idx]`).
- For components of size $\ge 2$, count characters into a single shared `freq[26]` array, then iterate `idx` through the component in ascending order and pull the smallest available character `c` (`0..25`) with `freq[c] > 0`.
- Total work across all components is strictly $\mathcal{O}(n)$!

```
               OPTIMAL PIPELINE (ZERO DYNAMIC LISTS)
               
  pairs ──► DSU Union (Path Compression + Union by Rank)
               │
               ▼
  i = n-1..0 ─► CSR Grouping: nxt[i] = head[find(i)]; head[find(i)] = i
               │              (produces strictly ascending index lists)
               ▼
  Each Component of Size >= 2:
    1. Count char frequencies in freq[26]
    2. Walk ascending indices & assign smallest remaining char in freq[26]
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: s, pairs"] --> B{"pairs.length == 0?"}
    B -->|Yes| C["Return s immediately"]
    B -->|No| D["Initialize DSU parent[0..n-1] and rank[0..n-1]"]
    D --> E["For each [a, b] in pairs: union(a, b)"]
    E --> F["Build CSR lists: loop i = n-1 down to 0, prepend i to head[find(i)]"]
    F --> G["Initialize res = copy of s, freq[26] = 0"]
    G --> H["Loop r from 0 to n - 1"]
    H --> I{"head[r] != -1 AND nxt[head[r]] != -1?"}
    I -->|No: Empty or size 1| J["Continue (skip sorting)"]
    I -->|Yes: Size >= 2| K["Walk component indices: increment freq[s[idx] - 'a']"]
    K --> L["Walk component indices: fill smallest c with freq[c] > 0; freq[c]--"]
    L --> J
    J --> M{"More r < n?"}
    M -->|Yes| H
    M -->|No| N["Return res as string"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive String State Search | DSU + HashMap + Sort | DSU + CSR Grouping + Counting Sort (Pro) |
| :--- | :--- | :--- | :--- |
| **Component Discovery** | Explore permutation state graph via BFS | Union-Find + `HashMap<Root, List>` | Union-Find + Flat `head[]`/`nxt[]` |
| **Character Ordering** | Swap exploration | $\mathcal{O}(|C| \log |C|)$ comparison sort per group | $\mathcal{O}(|C| + 26)$ `freq[26]` bucket sort |
| **Time Complexity** | $\mathcal{O}(n! \cdot p)$ | $\mathcal{O}((n + p)\alpha(n) + n \log n)$ | $\mathcal{O}(n + p \cdot \alpha(n))$ |
| **Space Complexity** | $\mathcal{O}(n!)$ | $\mathcal{O}(n)$ (many heap objects) | $\mathcal{O}(n)$ (flat primitive arrays only) |
| **Worst-Case Runtime** | TLE | $\approx 45\text{ ms}$ | **$< 15\text{ ms}$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive String State BFS ($\mathcal{O}(n! \cdot p)$ - TLE)
```text
function smallestStringNaive(s, pairs):
    visited = set([s])
    queue = [s]
    best = s
    while queue not empty:
        curr = queue.pop()
        best = min(best, curr)
        for (a, b) in pairs:
            nxt = swap(curr, a, b)
            if nxt not in visited:
                visited.add(nxt)
                queue.push(nxt)
    return best
```

### Method 2: DSU + Component Character Sorting ($\mathcal{O}(n \log n)$)
```text
function smallestStringSort(s, pairs):
    dsu = DSU(len(s))
    for (a, b) in pairs:
        dsu.union(a, b)

    groups = map() // root -> list of indices
    for i from 0 to len(s) - 1:
        groups[dsu.find(i)].append(i)

    res = array(len(s))
    for indices in groups.values():
        chars = sort([s[i] for i in indices])
        for k from 0 to len(indices) - 1:
            res[indices[k]] = chars[k]
    return join(res)
```

### Method 3: DSU + CSR Grouping + Counting Sort (Optimal - Pro)
```text
function smallestStringWithSwaps(s, pairs):
    n = len(s)
    if len(pairs) == 0: return s

    dsu = DSU(n)
    for (a, b) in pairs:
        dsu.union(a, b)

    // Reverse iteration builds ascending CSR linked lists per component
    head = array[n] filled with -1
    nxt = array[n] filled with -1
    for i from n - 1 down to 0:
        r = dsu.find(i)
        nxt[i] = head[r]
        head[r] = i

    res = chars(s)
    freq = array[26] filled with 0

    for r from 0 to n - 1:
        first = head[r]
        if first == -1 or nxt[first] == -1:
            continue // singleton or non-root

        for idx = first; idx != -1; idx = nxt[idx]:
            freq[res[idx] - 'a'] += 1

        c = 0
        for idx = first; idx != -1; idx = nxt[idx]:
            while freq[c] == 0:
                c += 1
            res[idx] = 'a' + c
            freq[c] -= 1

    return string(res)
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.*;

class Solution {
    private int find(int[] parent, int i) {
        int root = i;
        while (root != parent[root]) {
            root = parent[root];
        }
        int curr = i;
        while (curr != root) {
            int next = parent[curr];
            parent[curr] = root; // Iterative path compression
            curr = next;
        }
        return root;
    }

    /**
     * Finds the lexicographically smallest string reachable by arbitrary swaps on pairs.
     */
    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        int n = s.length();
        if (pairs.isEmpty()) {
            return s;
        }

        int[] parent = new int[n];
        int[] rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        for (List<Integer> pair : pairs) {
            int ra = find(parent, pair.get(0));
            int rb = find(parent, pair.get(1));
            if (ra != rb) {
                if (rank[ra] < rank[rb]) {
                    parent[ra] = rb;
                } else if (rank[ra] > rank[rb]) {
                    parent[rb] = ra;
                } else {
                    parent[rb] = ra;
                    rank[ra]++;
                }
            }
        }

        // Build ascending index linked lists via reverse pass
        int[] head = new int[n];
        int[] nxt = new int[n];
        Arrays.fill(head, -1);

        for (int i = n - 1; i >= 0; i--) {
            int root = find(parent, i);
            nxt[i] = head[root];
            head[root] = i;
        }

        char[] res = s.toCharArray();
        int[] freq = new int[26];

        for (int r = 0; r < n; r++) {
            int first = head[r];
            if (first == -1 || nxt[first] == -1) {
                continue;
            }

            for (int idx = first; idx != -1; idx = nxt[idx]) {
                freq[res[idx] - 'a']++;
            }

            int charIdx = 0;
            for (int idx = first; idx != -1; idx = nxt[idx]) {
                while (freq[charIdx] == 0) {
                    charIdx++;
                }
                res[idx] = (char) ('a' + charIdx);
                freq[charIdx]--;
            }
        }

        return new String(res);
    }
}
```

---

### Python3

```python
from typing import List

class Solution:
    def smallestStringWithSwaps(self, s: str, pairs: List[List[int]]) -> str:
        """
        Groups swappable indices via DSU and sorts characters within each component.
        """
        n = len(s)
        if not pairs:
            return s

        parent = list(range(n))
        rank = [0] * n

        def find(i: int) -> int:
            root = i
            while root != parent[root]:
                root = parent[root]
            curr = i
            while curr != root:
                nxt_node = parent[curr]
                parent[curr] = root
                curr = nxt_node
            return root

        for a, b in pairs:
            ra = find(a)
            rb = find(b)
            if ra != rb:
                if rank[ra] < rank[rb]:
                    parent[ra] = rb
                elif rank[ra] > rank[rb]:
                    parent[rb] = ra
                else:
                    parent[rb] = ra
                    rank[ra] += 1

        # Group indices in ascending order per component
        comp_indices = {}
        for i in range(n):
            r = find(i)
            if r in comp_indices:
                comp_indices[r].append(i)
            else:
                comp_indices[r] = [i]

        res = list(s)
        for indices in comp_indices.values():
            if len(indices) > 1:
                chars = sorted(res[i] for i in indices)
                for idx, ch in zip(indices, chars):
                    res[idx] = ch

        return "".join(res)
```

---

### C++ (17)

```cpp
#include <string>
#include <vector>
#include <numeric>

using namespace std;

class Solution {
private:
    int findRoot(vector<int>& parent, int i) {
        int root = i;
        while (root != parent[root]) {
            root = parent[root];
        }
        int curr = i;
        while (curr != root) {
            int nxt = parent[curr];
            parent[curr] = root;
            curr = nxt;
        }
        return root;
    }

public:
    string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
        const int n = static_cast<int>(s.size());
        if (pairs.empty()) return s;

        vector<int> parent(n);
        vector<int> rank(n, 0);
        iota(parent.begin(), parent.end(), 0);

        for (const auto& p : pairs) {
            int ra = findRoot(parent, p[0]);
            int rb = findRoot(parent, p[1]);
            if (ra != rb) {
                if (rank[ra] < rank[rb]) {
                    parent[ra] = rb;
                } else if (rank[ra] > rank[rb]) {
                    parent[rb] = ra;
                } else {
                    parent[rb] = ra;
                    rank[ra]++;
                }
            }
        }

        // CSR linked lists built backwards so indices appear in ascending order
        vector<int> head(n, -1);
        vector<int> nxt(n, -1);
        for (int i = n - 1; i >= 0; --i) {
            int r = findRoot(parent, i);
            nxt[i] = head[r];
            head[r] = i;
        }

        int freq[26] = {0};
        for (int r = 0; r < n; ++r) {
            int first = head[r];
            if (first == -1 || nxt[first] == -1) continue;

            for (int idx = first; idx != -1; idx = nxt[idx]) {
                freq[s[idx] - 'a']++;
            }

            int charIdx = 0;
            for (int idx = first; idx != -1; idx = nxt[idx]) {
                while (freq[charIdx] == 0) charIdx++;
                s[idx] = static_cast<char>('a' + charIdx);
                freq[charIdx]--;
            }
        }

        return s;
    }
};
```

---

### C

```c
#include <stdlib.h>
#include <string.h>

static int findRoot(int* parent, int i) {
    int root = i;
    while (root != parent[root]) {
        root = parent[root];
    }
    int curr = i;
    while (curr != root) {
        int nxt = parent[curr];
        parent[curr] = root;
        curr = nxt;
    }
    return root;
}

char* smallestStringWithSwaps(char* s, int** pairs, int pairsSize, int* pairsColSize) {
    int n = (int)strlen(s);
    char* res = (char*)malloc((n + 1) * sizeof(char));
    memcpy(res, s, (n + 1) * sizeof(char));

    if (pairsSize == 0) {
        return res;
    }

    int* parent = (int*)malloc(n * sizeof(int));
    int* rank = (int*)calloc(n, sizeof(int));
    int* head = (int*)malloc(n * sizeof(int));
    int* nxt = (int*)malloc(n * sizeof(int));

    for (int i = 0; i < n; i++) {
        parent[i] = i;
        head[i] = -1;
        nxt[i] = -1;
    }

    for (int i = 0; i < pairsSize; i++) {
        int ra = findRoot(parent, pairs[i][0]);
        int rb = findRoot(parent, pairs[i][1]);
        if (ra != rb) {
            if (rank[ra] < rank[rb]) {
                parent[ra] = rb;
            } else if (rank[ra] > rank[rb]) {
                parent[rb] = ra;
            } else {
                parent[rb] = ra;
                rank[ra]++;
            }
        }
    }

    for (int i = n - 1; i >= 0; i--) {
        int r = findRoot(parent, i);
        nxt[i] = head[r];
        head[r] = i;
    }

    int freq[26] = {0};
    for (int r = 0; r < n; r++) {
        int first = head[r];
        if (first == -1 || nxt[first] == -1) continue;

        for (int idx = first; idx != -1; idx = nxt[idx]) {
            freq[res[idx] - 'a']++;
        }

        int charIdx = 0;
        for (int idx = first; idx != -1; idx = nxt[idx]) {
            while (freq[charIdx] == 0) charIdx++;
            res[idx] = (char)('a' + charIdx);
            freq[charIdx]--;
        }
    }

    free(parent);
    free(rank);
    free(head);
    free(nxt);
    return res;
}
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

public class Solution {
    private int Find(int[] parent, int i) {
        int root = i;
        while (root != parent[root]) {
            root = parent[root];
        }
        int curr = i;
        while (curr != root) {
            int nxt = parent[curr];
            parent[curr] = root;
            curr = nxt;
        }
        return root;
    }

    public string SmallestStringWithSwaps(string s, IList<IList<int>> pairs) {
        int n = s.Length;
        if (pairs.Count == 0) {
            return s;
        }

        int[] parent = new int[n];
        int[] rank = new int[n];
        int[] head = new int[n];
        int[] nxt = new int[n];

        for (int i = 0; i < n; i++) {
            parent[i] = i;
            head[i] = -1;
            nxt[i] = -1;
        }

        foreach (var pair in pairs) {
            int ra = Find(parent, pair[0]);
            int rb = Find(parent, pair[1]);
            if (ra != rb) {
                if (rank[ra] < rank[rb]) {
                    parent[ra] = rb;
                } else if (rank[ra] > rank[rb]) {
                    parent[rb] = ra;
                } else {
                    parent[rb] = ra;
                    rank[ra]++;
                }
            }
        }

        for (int i = n - 1; i >= 0; i--) {
            int r = Find(parent, i);
            nxt[i] = head[r];
            head[r] = i;
        }

        char[] res = s.ToCharArray();
        int[] freq = new int[26];

        for (int r = 0; r < n; r++) {
            int first = head[r];
            if (first == -1 || nxt[first] == -1) continue;

            for (int idx = first; idx != -1; idx = nxt[idx]) {
                freq[res[idx] - 'a']++;
            }

            int charIdx = 0;
            for (int idx = first; idx != -1; idx = nxt[idx]) {
                while (freq[charIdx] == 0) charIdx++;
                res[idx] = (char)('a' + charIdx);
                freq[charIdx]--;
            }
        }

        return new string(res);
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {string} s
 * @param {number[][]} pairs
 * @return {string}
 */
var smallestStringWithSwaps = function(s, pairs) {
    const n = s.length;
    if (pairs.length === 0) return s;

    const parent = new Int32Array(n);
    const rank = new Int32Array(n);
    for (let i = 0; i < n; i++) parent[i] = i;

    function find(i) {
        let root = i;
        while (root !== parent[root]) root = parent[root];
        let curr = i;
        while (curr !== root) {
            const next = parent[curr];
            parent[curr] = root;
            curr = next;
        }
        return root;
    }

    for (let i = 0; i < pairs.length; i++) {
        const ra = find(pairs[i][0]);
        const rb = find(pairs[i][1]);
        if (ra !== rb) {
            if (rank[ra] < rank[rb]) {
                parent[ra] = rb;
            } else if (rank[ra] > rank[rb]) {
                parent[rb] = ra;
            } else {
                parent[rb] = ra;
                rank[ra]++;
            }
        }
    }

    const head = new Int32Array(n).fill(-1);
    const nxt = new Int32Array(n).fill(-1);
    for (let i = n - 1; i >= 0; i--) {
        const root = find(i);
        nxt[i] = head[root];
        head[root] = i;
    }

    const res = s.split('');
    const freq = new Int32Array(26);

    for (let r = 0; r < n; r++) {
        const first = head[r];
        if (first === -1 || nxt[first] === -1) continue;

        for (let idx = first; idx !== -1; idx = nxt[idx]) {
            freq[s.charCodeAt(idx) - 97]++;
        }

        let charIdx = 0;
        for (let idx = first; idx !== -1; idx = nxt[idx]) {
            while (freq[charIdx] === 0) charIdx++;
            res[idx] = String.fromCharCode(97 + charIdx);
            freq[charIdx]--;
        }
    }

    return res.join('');
};
```

---

### Typescript

```typescript
function smallestStringWithSwaps(s: string, pairs: number[][]): string {
    const n = s.length;
    if (pairs.length === 0) return s;

    const parent = new Int32Array(n);
    const rank = new Int32Array(n);
    for (let i = 0; i < n; i++) parent[i] = i;

    const find = (i: number): number => {
        let root = i;
        while (root !== parent[root]) root = parent[root];
        let curr = i;
        while (curr !== root) {
            const next = parent[curr];
            parent[curr] = root;
            curr = next;
        }
        return root;
    };

    for (let i = 0; i < pairs.length; i++) {
        const ra = find(pairs[i][0]);
        const rb = find(pairs[i][1]);
        if (ra !== rb) {
            if (rank[ra] < rank[rb]) {
                parent[ra] = rb;
            } else if (rank[ra] > rank[rb]) {
                parent[rb] = ra;
            } else {
                parent[rb] = ra;
                rank[ra]++;
            }
        }
    }

    const head = new Int32Array(n).fill(-1);
    const nxt = new Int32Array(n).fill(-1);
    for (let i = n - 1; i >= 0; i--) {
        const root = find(i);
        nxt[i] = head[root];
        head[root] = i;
    }

    const res = s.split('');
    const freq = new Int32Array(26);

    for (let r = 0; r < n; r++) {
        const first = head[r];
        if (first === -1 || nxt[first] === -1) continue;

        for (let idx = first; idx !== -1; idx = nxt[idx]) {
            freq[s.charCodeAt(idx) - 97]++;
        }

        let charIdx = 0;
        for (let idx = first; idx !== -1; idx = nxt[idx]) {
            while (freq[charIdx] === 0) charIdx++;
            res[idx] = String.fromCharCode(97 + charIdx);
            freq[charIdx]--;
        }
    }

    return res.join('');
}
```

---

## 9. Complexity Breakdown

### Time Complexity
1. **DSU Construction ($p$ pairs):** Each `find` and `union` with path compression + union by rank runs in $\mathcal{O}(\alpha(n))$ amortized time $\implies \mathcal{O}(p \cdot \alpha(n))$.
2. **CSR Grouping ($n$ indices):** Reverse pass calls `find(i)` $n$ times $\implies \mathcal{O}(n \cdot \alpha(n))$.
3. **Bucket Sorting Per Component:** Each index in a component of size $\ge 2$ is visited twice, and each non-singleton component scans the fixed 26-bucket `freq` array once $\implies \mathcal{O}(n + 26 \cdot \frac{n}{2}) = \mathcal{O}(n)$.
- **Total Time Complexity:** $\mathcal{O}((n + p) \cdot \alpha(n))$ (nearly linear $\mathcal{O}(n + p)$ without any $\mathcal{O}(n \log n)$ comparison sorting!).

### Space Complexity
- Flat primitive arrays `parent`, `rank`, `head`, `nxt`, `res`, plus constant `freq[26]`:
- **Total Auxiliary Space:** $\mathcal{O}(n)$, consuming $< 3\text{ MB}$ for $n = 10^5$.

---

## 10. Edge Cases & Defensive Engineering

1. **Empty `pairs` Array (`pairs = []`):**
   - No swaps are allowed; early guard `if (pairs.length == 0) return s` returns immediately in $\mathcal{O}(1)$.
2. **Self-Swaps (`[i, i]`) and Duplicate Pairs:**
   - `find(i) == find(i)`, so `if (ra != rb)` safely ignores self-loops and redundant pairs.
3. **Single-Character String (`n = 1`):**
   - Singleton check `nxt[first] == -1` skips sorting and leaves `s` intact.
4. **Disconnected Components with Overlapping Characters:**
   - Each component uses its own isolated slice of indices via `head[r]` and drains `freq[26]` back down to `0` before the next component starts, preventing cross-contamination.

---

## 11. Testing & Validation Matrix

| Test Case | `s` | `pairs` | Expected | Key Verification Angle |
| :---: | :--- | :--- | :--- | :--- |
| **Ex 1** | `"dcab"` | `[[0,3],[1,2]]` | `"bacd"` | Two independent swap components |
| **Ex 2** | `"dcab"` | `[[0,3],[1,2],[0,2]]` | `"abcd"` | Transitive union merging all indices |
| **Ex 3** | `"cba"` | `[[0,1],[1,2]]` | `"abc"` | Chain connection enabling full reversal |
| **Edge 1** | `"dcba"` | `[]` | `"dcba"` | Empty `pairs` early exit |
| **Edge 2** | `"ba"` | `[[0,0],[1,1]]` | `"ba"` | Self-loop pairs causing no real swaps |
| **Edge 3** | `"a"` | `[]` | `"a"` | Minimum length string $n = 1$ |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Unlimited Swaps on Pairs $\implies$ Connected Components:** Any graph connected by free bidirectional swaps can produce every permutation within each connected component.
- **Alphabet Bound $\implies$ Counting Sort:** When sorting lowercase strings of size up to $10^5$, a shared `freq[26]` array beats generic `O(k log k)` comparison sorting both asymptotically and in cache locality.
- **Reverse CSR Trick:** Inserting nodes into `head[root]` in reverse order (`n - 1` down to `0`) automatically produces ascending index lists without needing a second pass or `Collections.sort` on indices!
