# Unstop Problem of the Day: Inspection Kits Along the Sundarban Supply Line

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Persistent Segment Tree, Trees, Coordinate Compression, Order Statistics on Paths, BFS
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

You are given a rooted tree of $N$ substations (`1` to `N`, $1 \le N \le 200\,000$). Substation records `(s, p, r)` arrive in **arbitrary order**:
- `s`: substation ID ($1 \le s \le N$),
- `p`: upstream parent substation (`p == 0` marks the single root generating plant, not necessarily substation `1`),
- `r`: transformer rating ($1 \le r \le 10^9$).

Answer $Q$ inspection visits `(u, v, k)` ($1 \le Q \le 200\,000$, $1 \le k \le N$), where **`u` is guaranteed to be `v` or an ancestor of `v`**. Let the unique path from `u` down to `v` have `L` substations, and let `take = min(k, L)`. Assign kits to the `take` substations on this path with the **highest ratings**, and print:
$$\text{(sum of those } \text{take} \text{ highest ratings)} \quad \text{(minimum rating among those } \text{take} \text{ substations)}$$

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Network Diagram:
```text
              1 (50)
             /      \
        2 (20)       3 (70)
        /    \           \
   4 (90)   5 (30)      6 (40)
      |
   7 (60)
```

#### Input & Output:
```text
Input:                       Output:
7 4
4 2 90   (arbitrary order!)   200 50   -> path [1,2,4,7] sorted desc [90,60,50,20], k=3 -> 90+60+50=200, min=50
1 0 50                        50 20    -> path [2,5]     sorted desc [30,20],       k=2 -> 30+20=50,     min=20
7 4 60                        110 40   -> path [3,6]     sorted desc [70,40],       k=5 -> take 2 -> 110,  min=40
2 1 20                        90 90    -> path [4]       sorted desc [90],          k=1 -> 90,            min=90
6 3 40
3 1 70
5 2 30
1 7 3
2 5 2
3 6 5
4 4 1
```

---

### Example 2 (Sample Testcase 1 — Equal Ratings)

```text
Input:                       Output:
5 3
3 2 40                        80 40    -> path [1,2,3,4] = [40,40,40,40], k=2 -> take 2 copies -> 80, weakest=40
1 0 40                        90 10    -> path [2,3,5]   = [40,40,10],    k=3 -> 40+40+10=90,       weakest=10
5 3 10                        50 10    -> path [3,5]     = [40,10],       k=9 -> take 2 -> 50,      weakest=10
2 1 40
4 3 40
1 4 2
2 5 3
3 5 9
```

> [!IMPORTANT]
> Notice in Visit `(1, 4, 2)`: all `4` nodes at leaf rating `40` share the same coordinate! When returning from a leaf where `cnt = 4 > rem = 2`, we must add **`rem * uniqueVals[leaf]`** (`2 * 40 = 80`), **NOT** the entire leaf sum (`160`)!

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Nodes $N$ & Visits $Q$ | $1 \le N, Q \le 200\,000$ | Walking each `[u..v]` path takes $\mathcal{O}(N \cdot Q)$ (**TLE**). Need $\mathcal{O}(\log N)$ per query. |
| Tree Shape & Order | Arbitrary input order; chain depth up to $200\,000$ | Root can be any node with `p == 0`; **recursive DFS overflows the stack** on deep chains $\implies$ use **iterative BFS**! |
| Ratings $r$ & Path Sum | $1 \le r \le 10^9$, sum up to $2 \times 10^{14}$ | Coordinate-compress $r$ into `[0 .. U-1]`; accumulate `sum` in **64-bit integers** (`long` / `long long`). |
| Path Shape | `u` is ancestor of `v` | Vertical path `[u .. v]` = `Prefix(root -> v) - Prefix(root -> parent[u])` (no LCA needed!). |

---

## 4. Visual Architecture: Iterative Persistent Segment Tree over Tree Prefixes

1. **Coordinate Compression:** Sort all $N$ ratings and deduplicate into `uniqueVals[0 .. U - 1]` ($U \le N \le 200{,}000$).
2. **Prefix Property on Vertical Paths:**
   Because `u` lies upstream of `v`, the multiset of ratings along `[u .. v]` equals:
   $$\text{Multiset}(\text{root} \to v) \;\setminus\; \text{Multiset}(\text{root} \to \text{parent}[u])$$
   Each node `v` shares almost its entire segment tree with `parent[v]`, creating at most $\lceil \log_2 U \rceil + 1 \le 19$ new nodes during **BFS from `root`**!
3. **Descending Right-First for Top-`rem` Largest Elements:**
   To select `rem = min(k, depth[v] - depth[u] + 1)` **largest** ratings on `[u .. v]`, compare two versions `a = pstRoot[v]` and `b = pstRoot[parent[u]]` simultaneously:
   - Compute `rightCnt = cnt[rc[a]] - cnt[rc[b]]` (number of path substations inside the larger-rating half).
   - If `rightCnt >= rem`: all `rem` largest units live inside the right child $\implies$ move `(a, b) -> (rc[a], rc[b])`.
   - Else (`rightCnt < rem`): take **all** `rightCnt` elements from the right child (`topSum += sum[rc[a]] - sum[rc[b]]`, `rem -= rightCnt`) and descend **left** (`(lc[a], lc[b])`) for the remaining `rem` units!
   - At leaf `l`: `topSum += rem * uniqueVals[l]`, and `weakest = uniqueVals[l]`.

```text
  Path [u .. v] = tree[v] - tree[parent[u]], searching for top 'rem' ratings:

                    [ 0 .. U-1 ]  (a = pstRoot[v], b = pstRoot[parent[u]])
                   /            \
      left [0..mid]              right [mid+1..U-1]  (larger ratings!)
                                 rightCnt = cnt[rc[a]] - cnt[rc[b]]
                                   ├── rightCnt >= rem  ──► descend RIGHT
                                   └── rightCnt <  rem  ──► add rightSum, rem -= rightCnt, descend LEFT
```

---

## 5. Flowchart of Optimal $\mathcal{O}((N + Q) \log N)$ Solution

```mermaid
flowchart TD
    Start(["Start: Read N, Q and arbitrary node records (s, p, r)"]) --> Build["Find root (p == 0), build child adjacency list, coordinate-compress ratings into uniqueVals[0..U-1]"]
    Build --> BFS["Run iterative BFS from root: compute depth[v] and build pstRoot[v] = updatePST(pstRoot[parent[v]], comp(r[v]), r[v])"]
    BFS --> QLoop{"For each query (u, v, k)"}
    QLoop -- "Done" --> Out(["Flush all Q lines"])
    QLoop -- "Next query" --> Setup["rem = min(k, depth[v] - depth[u] + 1); a = pstRoot[v], b = pstRoot[parent[u]], topSum = 0"]
    Setup --> Walk{"l < r?"}
    Walk -- "Yes" --> RC["rightCnt = cnt[rc[a]] - cnt[rc[b]]"]
    RC --> Cmp{"rightCnt >= rem?"}
    Cmp -- "Yes" --> GoR["a = rc[a]; b = rc[b]; l = mid + 1"] --> Walk
    Cmp -- "No" --> GoL["topSum += sum[rc[a]] - sum[rc[b]]; rem -= rightCnt; a = lc[a]; b = lc[b]; r = mid"] --> Walk
    Walk -- "No (Leaf l == r)" --> Leaf["weakest = uniqueVals[l]; topSum += rem * weakest; Record 'topSum weakest'"] --> QLoop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style BFS fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Leaf fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Out fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Sample Testcase 0)

Ratings in Example 1: `[20, 30, 40, 50, 60, 70, 90]` $\implies$ `uniqueVals = [20, 30, 40, 50, 60, 70, 90]` (`U = 7`, indices `0..6`).

Let's trace Query 1: **`u = 1, v = 7, k = 3`**:
- Path `[1 -> 2 -> 4 -> 7]` has `depth[7] - depth[1] + 1 = 4 - 1 + 1 = 4` nodes: `{50, 20, 90, 60}`.
- `rem = min(3, 4) = 3`, `a = pstRoot[7]`, `b = pstRoot[parent[1]] = pstRoot[0] = 0`.
1. `[0..6]`, `mid = 3`: right `[4..6]` covers `{60, 70, 90}` $\implies$ `rightCnt = 2` (`60, 90`), `rightSum = 150`.
   - Since `2 < 3`: `topSum += 150` (`150`), `rem = 3 - 2 = 1`, descend **left `[0..3]`**.
2. `[0..3]`, `mid = 1`: right `[2..3]` covers `{40, 50}` $\implies$ `rightCnt = 1` (`50`).
   - Since `1 >= 1`: descend **right `[2..3]`**.
3. `[2..3]`, `mid = 2`: right `[3..3]` covers `{50}` $\implies$ `rightCnt = 1 >= 1`: descend **right `[3..3]`**.
4. Leaf `l = r = 3`: `weakest = uniqueVals[3] = 50`, `topSum += 1 * 50 = 200`.
Output: **`200 50`**.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Walk Path & Sort Per Query ($\mathcal{O}(Q \cdot N \log N)$ Time, $\mathcal{O}(N)$ Space)
- **Concept:** Climb `v -> parent[v] -> ... -> u` collecting every rating along the stretch, sort descending, and sum the first `min(k, len)` values.
- **Why it fails:** On a deep chain of $N = 200{,}000$, $Q = 200{,}000$ path climbs cost $4 \times 10^{10}$ steps (**TLE**).
- **Pseudocode:**
```text
function query_Naive(u, v, k):
    vals = []
    cur = v
    while true:
        vals.append(rating[cur])
        if cur == u: break
        cur = parent[cur]
    sortDescending(vals)
    take = min(k, len(vals))
    return (sum(vals[0 .. take-1]), vals[take - 1])
```

---

### Method 2: Better — Euler Tour + Fenwick Tree + Parallel Binary Search ($\mathcal{O}((N + Q) \log^2 N)$ Time, $\mathcal{O}(N)$ Space)
- **Improvement:** Flatten the tree with an Euler tour (`tin[x] .. tout[x]`) so path `[u..v]` aggregates become `BIT(tin[v]) - BIT(tin[parent[u]])`, then divide-and-conquer all $Q$ queries together over `[0 .. U - 1]`.
- **Trade-off:** Uses tiny $\mathcal{O}(N)$ memory, **but** pays an extra $\log N$ factor ($\mathcal{O}((N + Q)\log^2 N)$) and requires non-trivial offline batching plus duplicate-tie adjustment.
- **Pseudocode:**
```text
function parallelBinarySearch(lo, hi, queryList):
    // Divide value range [lo..hi] at mid, toggle nodes with rating > mid into BIT,
    // check cnt(tin[v]) - cnt(tin[parent[u]]) vs k, and split queryList into left/right halves.
```

---

### Method 3: Pro — Iterative BFS + Persistent Value-Segment Tree ($\mathcal{O}((N + Q) \log N)$ Time, $\mathcal{O}(N \log N)$ Space)
- **The Key Optimization:** Prebuild persistent segment trees `pstRoot[v]` top-down via **iterative BFS** (zero recursion overflow!), then answer every `(u, v, k)` visit cleanly in a single iterative $\mathcal{O}(\log U)$ right-first tree walk!
- **Pseudocode:**
```text
function solve_Pro(N, Q, records, queries):
    build child adjacency list, find root (p == 0), coordinate-compress ratings -> uniqueVals[0..U-1]
    run iterative BFS from root:
        depth[v] = depth[parent[v]] + 1
        pstRoot[v] = updatePST(pstRoot[parent[v]], comp(rating[v]), rating[v])

    for (u, v, k) in queries:
        rem = min(k, depth[v] - depth[u] + 1)
        a = pstRoot[v], b = pstRoot[parent[u]]
        l = 0, r = U - 1, topSum = 0
        while l < r:
            mid = (l + r) / 2
            rightCnt = cnt[rc[a]] - cnt[rc[b]]
            if rightCnt >= rem:
                a = rc[a]; b = rc[b]; l = mid + 1
            else:
                topSum += sum[rc[a]] - sum[rc[b]]
                rem -= rightCnt
                a = lc[a]; b = lc[b]; r = mid
        weakest = uniqueVals[l]
        topSum += rem * weakest
        print(topSum, weakest)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner to read ~1.2M integers rapidly
    static final class FastScanner {
        private final InputStream in;
        private final byte[] buf = new byte[1 << 16];
        private int ptr = 0, len = 0;

        FastScanner(InputStream in) {
            this.in = in;
        }

        private int readByte() throws IOException {
            if (ptr >= len) {
                len = in.read(buf);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buf[ptr++];
        }

        long nextLong() throws IOException {
            int c;
            do {
                c = readByte();
                if (c == -1) return -1;
            } while (c <= ' ');

            long res = 0;
            while (c > ' ') {
                res = res * 10 + (c - '0');
                c = readByte();
            }
            return res;
        }

        int nextInt() throws IOException {
            return (int) nextLong();
        }
    }

    static int[] lc, rc, cnt;
    static long[] sum;
    static int totNodes = 0;
    static int U;

    // Iterative persistent segment tree insertion: avoids stack overflow completely
    static int updatePST(int prevRoot, int pos, long addVal) {
        int newRoot = ++totNodes;
        int cur = newRoot;
        int prev = prevRoot;
        int l = 0, r = U - 1;

        while (l < r) {
            cnt[cur] = cnt[prev] + 1;
            sum[cur] = sum[prev] + addVal;
            int mid = (l + r) >>> 1;
            if (pos <= mid) {
                rc[cur] = rc[prev];         // Share unchanged right subtree
                int nxt = ++totNodes;
                lc[cur] = nxt;
                cur = nxt;
                prev = lc[prev];
                r = mid;
            } else {
                lc[cur] = lc[prev];         // Share unchanged left subtree
                int nxt = ++totNodes;
                rc[cur] = nxt;
                cur = nxt;
                prev = rc[prev];
                l = mid + 1;
            }
        }
        cnt[cur] = cnt[prev] + 1;
        sum[cur] = sum[prev] + addVal;
        return newRoot;
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int N = fs.nextInt();
        int Q = fs.nextInt();

        int[] parent = new int[N + 1];
        long[] rating = new long[N + 1];
        int[] childHead = new int[N + 1];
        int[] childNext = new int[N + 1];
        Arrays.fill(childHead, -1);

        int root = 0;

        // Step 1: Read substation records (in arbitrary order) and link children via forward-star
        for (int i = 0; i < N; i++) {
            int s = fs.nextInt();
            int p = fs.nextInt();
            long r = fs.nextLong();
            parent[s] = p;
            rating[s] = r;
            if (p == 0) {
                root = s;
            } else {
                childNext[s] = childHead[p];
                childHead[p] = s;
            }
        }

        // Step 2: Coordinate-compress transformer ratings into [0 .. U - 1]
        long[] sorted = new long[N];
        for (int i = 1; i <= N; i++) sorted[i - 1] = rating[i];
        Arrays.sort(sorted);

        long[] uniqueVals = new long[N];
        U = 0;
        for (int i = 0; i < N; i++) {
            if (i == 0 || sorted[i] != sorted[i - 1]) {
                uniqueVals[U++] = sorted[i];
            }
        }

        // Step 3: Allocate Persistent Segment Tree node pool (<= 19 nodes per vertex)
        int maxNodes = N * 20 + 5;
        lc = new int[maxNodes];
        rc = new int[maxNodes];
        cnt = new int[maxNodes];
        sum = new long[maxNodes];

        // Step 4: Iterative BFS from root computes depths and persistent trees top-down
        int[] depth = new int[N + 1];
        int[] pstRoot = new int[N + 1];
        int[] queue = new int[N];
        int qh = 0, qt = 0;

        depth[root] = 1;
        int compRoot = Arrays.binarySearch(uniqueVals, 0, U, rating[root]);
        pstRoot[root] = updatePST(0, compRoot, rating[root]);
        queue[qt++] = root;

        while (qh < qt) {
            int u = queue[qh++];
            for (int v = childHead[u]; v != -1; v = childNext[v]) {
                depth[v] = depth[u] + 1;
                int compV = Arrays.binarySearch(uniqueVals, 0, U, rating[v]);
                pstRoot[v] = updatePST(pstRoot[u], compV, rating[v]);
                queue[qt++] = v;
            }
        }

        // Step 5: Answer each visit (u, v, k) using tree[v] - tree[parent[u]] descending right-first
        StringBuilder sb = new StringBuilder(Q * 16);
        for (int q = 0; q < Q; q++) {
            int u = fs.nextInt();
            int v = fs.nextInt();
            int k = fs.nextInt();

            int pathLen = depth[v] - depth[u] + 1;
            int rem = Math.min(k, pathLen);

            int a = pstRoot[v];
            int b = pstRoot[parent[u]]; // 0 when u == root
            int l = 0, r = U - 1;
            long topSum = 0;

            while (l < r) {
                int mid = (l + r) >>> 1;
                int rightCnt = cnt[rc[a]] - cnt[rc[b]];
                if (rightCnt >= rem) {
                    a = rc[a];
                    b = rc[b];
                    l = mid + 1;
                } else {
                    topSum += sum[rc[a]] - sum[rc[b]];
                    rem -= rightCnt;
                    a = lc[a];
                    b = lc[b];
                    r = mid;
                }
            }

            long weakest = uniqueVals[l];
            topSum += (long) rem * weakest; // Handles ties accurately when rem < leaf count
            sb.append(topSum).append(' ').append(weakest).append('\n');
        }

        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys
from array import array
from collections import deque


def solve() -> None:
    # Step 1: Parse all integers rapidly from stdin
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = map(int, data)
    N = next(it)
    Q = next(it)

    parent = [0] * (N + 1)
    rating = [0] * (N + 1)
    child_head = [-1] * (N + 1)
    child_next = [-1] * (N + 1)
    root = 0

    # Step 2: Store arbitrary-order substation records in linked child arrays
    for _ in range(N):
        s = next(it)
        p = next(it)
        r = next(it)
        parent[s] = p
        rating[s] = r
        if p == 0:
            root = s
        else:
            child_next[s] = child_head[p]
            child_head[p] = s

    # Step 3: Coordinate-compress ratings into [0 .. U - 1]
    unique_vals = sorted(set(rating[1:]))
    U = len(unique_vals)
    val_to_id = {val: idx for idx, val in enumerate(unique_vals)}

    # Step 4: Use compact C-typed arrays for PST pool to stay fast & memory-light (~80 MB max)
    max_nodes = N * 20 + 5
    lc = array("i", [0]) * max_nodes
    rc = array("i", [0]) * max_nodes
    cnt = array("i", [0]) * max_nodes
    val_sum = array("q", [0]) * max_nodes
    tot_nodes = 0

    def update_pst(prev_root: int, pos: int, add_val: int) -> int:
        nonlocal tot_nodes
        tot_nodes += 1
        new_root = tot_nodes
        cur = new_root
        prev = prev_root
        l, r = 0, U - 1

        while l < r:
            cnt[cur] = cnt[prev] + 1
            val_sum[cur] = val_sum[prev] + add_val
            mid = (l + r) >> 1
            if pos <= mid:
                rc[cur] = rc[prev]
                tot_nodes += 1
                nxt = tot_nodes
                lc[cur] = nxt
                cur = nxt
                prev = lc[prev]
                r = mid
            else:
                lc[cur] = lc[prev]
                tot_nodes += 1
                nxt = tot_nodes
                rc[cur] = nxt
                cur = nxt
                prev = rc[prev]
                l = mid + 1

        cnt[cur] = cnt[prev] + 1
        val_sum[cur] = val_sum[prev] + add_val
        return new_root

    # Step 5: Iterative BFS from root builds depths and persistent segment trees top-down
    depth = [0] * (N + 1)
    pst_root = [0] * (N + 1)
    depth[root] = 1
    pst_root[root] = update_pst(0, val_to_id[rating[root]], rating[root])

    queue = deque([root])
    while queue:
        u = queue.popleft()
        cur_depth = depth[u] + 1
        base_tree = pst_root[u]
        v = child_head[u]
        while v != -1:
            depth[v] = cur_depth
            rv = rating[v]
            pst_root[v] = update_pst(base_tree, val_to_id[rv], rv)
            queue.append(v)
            v = child_next[v]

    # Step 6: Process each visit query in O(log U)
    out: list[str] = []
    for _ in range(Q):
        u = next(it)
        v = next(it)
        k = next(it)

        path_len = depth[v] - depth[u] + 1
        rem = k if k < path_len else path_len

        a = pst_root[v]
        b = pst_root[parent[u]]
        l, r = 0, U - 1
        top_sum = 0

        while l < r:
            mid = (l + r) >> 1
            ra, rb = rc[a], rc[b]
            right_cnt = cnt[ra] - cnt[rb]
            if right_cnt >= rem:
                a, b = ra, rb
                l = mid + 1
            else:
                top_sum += val_sum[ra] - val_sum[rb]
                rem -= right_cnt
                a, b = lc[a], lc[b]
                r = mid

        weakest = unique_vals[l]
        top_sum += rem * weakest
        out.append(f"{top_sum} {weakest}")

    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

// Fast buffered integer reader over stdin
static unsigned char inBuf[1 << 16];
static size_t inPtr = 0, inLen = 0;

static inline int nextByte(void) {
    if (inPtr >= inLen) {
        inLen = fread(inBuf, 1, sizeof(inBuf), stdin);
        inPtr = 0;
        if (inLen == 0) return -1;
    }
    return inBuf[inPtr++];
}

static long long nextLL(void) {
    int c;
    do {
        c = nextByte();
        if (c == -1) return -1;
    } while (c <= ' ');

    long long res = 0;
    while (c > ' ') {
        res = res * 10 + (c - '0');
        c = nextByte();
    }
    return res;
}

static int cmpLL(const void* a, const void* b) {
    long long x = *(const long long*)a;
    long long y = *(const long long*)b;
    return (x > y) - (x < y);
}

static int* lc;
static int* rc;
static int* cnt;
static long long* sum;
static int totNodes = 0;
static int U = 0;

// Coordinate lookup via binary search over deduplicated sorted ratings
static int getComp(const long long* uniqueVals, long long val) {
    int lo = 0, hi = U - 1;
    while (lo <= hi) {
        int mid = (lo + hi) >> 1;
        if (uniqueVals[mid] == val) return mid;
        if (uniqueVals[mid] < val) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// Iterative persistent segment tree update (creates <= 19 nodes)
static int updatePST(int prevRoot, int pos, long long addVal) {
    int newRoot = ++totNodes;
    int cur = newRoot;
    int prev = prevRoot;
    int l = 0, r = U - 1;

    while (l < r) {
        cnt[cur] = cnt[prev] + 1;
        sum[cur] = sum[prev] + addVal;
        int mid = (l + r) >> 1;
        if (pos <= mid) {
            rc[cur] = rc[prev];
            int nxt = ++totNodes;
            lc[cur] = nxt;
            cur = nxt;
            prev = lc[prev];
            r = mid;
        } else {
            lc[cur] = lc[prev];
            int nxt = ++totNodes;
            rc[cur] = nxt;
            cur = nxt;
            prev = rc[prev];
            l = mid + 1;
        }
    }
    cnt[cur] = cnt[prev] + 1;
    sum[cur] = sum[prev] + addVal;
    return newRoot;
}

int main(void) {
    int N = (int)nextLL();
    int Q = (int)nextLL();

    int* parent = (int*)malloc((size_t)(N + 1) * sizeof(int));
    long long* rating = (long long*)malloc((size_t)(N + 1) * sizeof(long long));
    int* childHead = (int*)malloc((size_t)(N + 1) * sizeof(int));
    int* childNext = (int*)malloc((size_t)(N + 1) * sizeof(int));
    for (int i = 0; i <= N; i++) childHead[i] = -1;

    int root = 0;

    // Step 1: Read node records in arbitrary order and build child linked lists
    for (int i = 0; i < N; i++) {
        int s = (int)nextLL();
        int p = (int)nextLL();
        long long r = nextLL();
        parent[s] = p;
        rating[s] = r;
        if (p == 0) {
            root = s;
        } else {
            childNext[s] = childHead[p];
            childHead[p] = s;
        }
    }

    // Step 2: Coordinate-compress ratings
    long long* sorted = (long long*)malloc((size_t)N * sizeof(long long));
    for (int i = 1; i <= N; i++) sorted[i - 1] = rating[i];
    qsort(sorted, (size_t)N, sizeof(long long), cmpLL);

    long long* uniqueVals = (long long*)malloc((size_t)N * sizeof(long long));
    for (int i = 0; i < N; i++) {
        if (i == 0 || sorted[i] != sorted[i - 1]) {
            uniqueVals[U++] = sorted[i];
        }
    }
    free(sorted);

    // Step 3: Allocate Persistent Segment Tree arrays
    size_t maxNodes = (size_t)N * 20u + 5u;
    lc = (int*)calloc(maxNodes, sizeof(int));
    rc = (int*)calloc(maxNodes, sizeof(int));
    cnt = (int*)calloc(maxNodes, sizeof(int));
    sum = (long long*)calloc(maxNodes, sizeof(long long));

    // Step 4: Iterative BFS from root
    int* depth = (int*)calloc((size_t)(N + 1), sizeof(int));
    int* pstRoot = (int*)calloc((size_t)(N + 1), sizeof(int));
    int* queue = (int*)malloc((size_t)N * sizeof(int));
    int qh = 0, qt = 0;

    depth[root] = 1;
    pstRoot[root] = updatePST(0, getComp(uniqueVals, rating[root]), rating[root]);
    queue[qt++] = root;

    while (qh < qt) {
        int u = queue[qh++];
        for (int v = childHead[u]; v != -1; v = childNext[v]) {
            depth[v] = depth[u] + 1;
            pstRoot[v] = updatePST(pstRoot[u], getComp(uniqueVals, rating[v]), rating[v]);
            queue[qt++] = v;
        }
    }

    // Step 5: Answer Q queries
    for (int q = 0; q < Q; q++) {
        int u = (int)nextLL();
        int v = (int)nextLL();
        int k = (int)nextLL();

        int pathLen = depth[v] - depth[u] + 1;
        int rem = (k < pathLen) ? k : pathLen;

        int a = pstRoot[v];
        int b = pstRoot[parent[u]];
        int l = 0, r = U - 1;
        long long topSum = 0;

        while (l < r) {
            int mid = (l + r) >> 1;
            int rightCnt = cnt[rc[a]] - cnt[rc[b]];
            if (rightCnt >= rem) {
                a = rc[a];
                b = rc[b];
                l = mid + 1;
            } else {
                topSum += sum[rc[a]] - sum[rc[b]];
                rem -= rightCnt;
                a = lc[a];
                b = lc[b];
                r = mid;
            }
        }

        long long weakest = uniqueVals[l];
        topSum += (long long)rem * weakest;
        printf("%lld %lld\n", topSum, weakest);
    }

    // Step 6: Clean up heap allocations
    free(parent);
    free(rating);
    free(childHead);
    free(childNext);
    free(uniqueVals);
    free(lc);
    free(rc);
    free(cnt);
    free(sum);
    free(depth);
    free(pstRoot);
    free(queue);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int N, Q;
    if (!(cin >> N >> Q)) return 0;

    vector<int> parent(N + 1, 0);
    vector<long long> rating(N + 1, 0);
    vector<int> childHead(N + 1, -1), childNext(N + 1, -1);
    int root = 0;

    // Step 1: Read substation records in arbitrary order and link tree edges
    for (int i = 0; i < N; i++) {
        int s, p;
        long long r;
        cin >> s >> p >> r;
        parent[s] = p;
        rating[s] = r;
        if (p == 0) {
            root = s;
        } else {
            childNext[s] = childHead[p];
            childHead[p] = s;
        }
    }

    // Step 2: Coordinate-compress ratings into [0 .. U - 1]
    vector<long long> uniqueVals(rating.begin() + 1, rating.end());
    sort(uniqueVals.begin(), uniqueVals.end());
    uniqueVals.erase(unique(uniqueVals.begin(), uniqueVals.end()), uniqueVals.end());
    int U = static_cast<int>(uniqueVals.size());

    // Step 3: Flat vectors for Persistent Segment Tree node pool
    const int maxNodes = N * 20 + 5;
    vector<int> lc(maxNodes, 0), rc(maxNodes, 0), cnt(maxNodes, 0);
    vector<long long> sum(maxNodes, 0);
    int totNodes = 0;

    auto updatePST = [&](int prevRoot, int pos, long long addVal) -> int {
        int newRoot = ++totNodes;
        int cur = newRoot;
        int prev = prevRoot;
        int l = 0, r = U - 1;

        while (l < r) {
            cnt[cur] = cnt[prev] + 1;
            sum[cur] = sum[prev] + addVal;
            int mid = (l + r) >> 1;
            if (pos <= mid) {
                rc[cur] = rc[prev];
                int nxt = ++totNodes;
                lc[cur] = nxt;
                cur = nxt;
                prev = lc[prev];
                r = mid;
            } else {
                lc[cur] = lc[prev];
                int nxt = ++totNodes;
                rc[cur] = nxt;
                cur = nxt;
                prev = rc[prev];
                l = mid + 1;
            }
        }
        cnt[cur] = cnt[prev] + 1;
        sum[cur] = sum[prev] + addVal;
        return newRoot;
    };

    auto getComp = [&](long long val) -> int {
        return static_cast<int>(lower_bound(uniqueVals.begin(), uniqueVals.end(), val) - uniqueVals.begin());
    };

    // Step 4: Iterative BFS from root computes depths and persistent trees safely on deep chains
    vector<int> depth(N + 1, 0), pstRoot(N + 1, 0), queue(N);
    int qh = 0, qt = 0;

    depth[root] = 1;
    pstRoot[root] = updatePST(0, getComp(rating[root]), rating[root]);
    queue[qt++] = root;

    while (qh < qt) {
        int u = queue[qh++];
        for (int v = childHead[u]; v != -1; v = childNext[v]) {
            depth[v] = depth[u] + 1;
            pstRoot[v] = updatePST(pstRoot[u], getComp(rating[v]), rating[v]);
            queue[qt++] = v;
        }
    }

    // Step 5: Answer each visit (u, v, k) via tree[v] - tree[parent[u]]
    for (int q = 0; q < Q; q++) {
        int u, v, k;
        cin >> u >> v >> k;

        int pathLen = depth[v] - depth[u] + 1;
        int rem = min(k, pathLen);

        int a = pstRoot[v];
        int b = pstRoot[parent[u]];
        int l = 0, r = U - 1;
        long long topSum = 0;

        while (l < r) {
            int mid = (l + r) >> 1;
            int rightCnt = cnt[rc[a]] - cnt[rc[b]];
            if (rightCnt >= rem) {
                a = rc[a];
                b = rc[b];
                l = mid + 1;
            } else {
                topSum += sum[rc[a]] - sum[rc[b]];
                rem -= rightCnt;
                a = lc[a];
                b = lc[b];
                r = mid;
            }
        }

        long long weakest = uniqueVals[l];
        topSum += static_cast<long long>(rem) * weakest;
        cout << topSum << ' ' << weakest << '\n';
    }

    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;
using System.Text;

class Solution {
    // Fast byte-buffered reader compatible with Mono C# (mcs 5.4)
    private static readonly Stream InStream = Console.OpenStandardInput();
    private static readonly byte[] Buf = new byte[1 << 16];
    private static int Ptr = 0, Len = 0;

    private static int ReadByte() {
        if (Ptr >= Len) {
            Len = InStream.Read(Buf, 0, Buf.Length);
            Ptr = 0;
            if (Len <= 0) return -1;
        }
        return Buf[Ptr++];
    }

    private static long NextLong() {
        int c;
        do {
            c = ReadByte();
            if (c == -1) return -1;
        } while (c <= ' ');

        long res = 0;
        while (c > ' ') {
            res = res * 10 + (c - '0');
            c = ReadByte();
        }
        return res;
    }

    private static int[] lc, rc, cnt;
    private static long[] sum;
    private static int totNodes = 0;
    private static int U = 0;

    // Iterative persistent segment tree insertion
    private static int UpdatePST(int prevRoot, int pos, long addVal) {
        int newRoot = ++totNodes;
        int cur = newRoot;
        int prev = prevRoot;
        int l = 0, r = U - 1;

        while (l < r) {
            cnt[cur] = cnt[prev] + 1;
            sum[cur] = sum[prev] + addVal;
            int mid = (l + r) >> 1;
            if (pos <= mid) {
                rc[cur] = rc[prev];
                int nxt = ++totNodes;
                lc[cur] = nxt;
                cur = nxt;
                prev = lc[prev];
                r = mid;
            } else {
                lc[cur] = lc[prev];
                int nxt = ++totNodes;
                rc[cur] = nxt;
                cur = nxt;
                prev = rc[prev];
                l = mid + 1;
            }
        }
        cnt[cur] = cnt[prev] + 1;
        sum[cur] = sum[prev] + addVal;
        return newRoot;
    }

    static void Main(String[] args) {
        int N = (int)NextLong();
        int Q = (int)NextLong();

        int[] parent = new int[N + 1];
        long[] rating = new long[N + 1];
        int[] childHead = new int[N + 1];
        int[] childNext = new int[N + 1];
        for (int i = 0; i <= N; i++) childHead[i] = -1;

        int root = 0;

        // Step 1: Read unordered node definitions and build linked child lists
        for (int i = 0; i < N; i++) {
            int s = (int)NextLong();
            int p = (int)NextLong();
            long r = NextLong();
            parent[s] = p;
            rating[s] = r;
            if (p == 0) {
                root = s;
            } else {
                childNext[s] = childHead[p];
                childHead[p] = s;
            }
        }

        // Step 2: Coordinate-compress ratings
        long[] sorted = new long[N];
        for (int i = 1; i <= N; i++) sorted[i - 1] = rating[i];
        Array.Sort(sorted);

        long[] uniqueVals = new long[N];
        for (int i = 0; i < N; i++) {
            if (i == 0 || sorted[i] != sorted[i - 1]) {
                uniqueVals[U++] = sorted[i];
            }
        }

        // Step 3: Allocate Persistent Segment Tree arrays
        int maxNodes = N * 20 + 5;
        lc = new int[maxNodes];
        rc = new int[maxNodes];
        cnt = new int[maxNodes];
        sum = new long[maxNodes];

        // Step 4: Iterative BFS from root
        int[] depth = new int[N + 1];
        int[] pstRoot = new int[N + 1];
        int[] queue = new int[N];
        int qh = 0, qt = 0;

        depth[root] = 1;
        int compRoot = Array.BinarySearch(uniqueVals, 0, U, rating[root]);
        pstRoot[root] = UpdatePST(0, compRoot, rating[root]);
        queue[qt++] = root;

        while (qh < qt) {
            int u = queue[qh++];
            for (int v = childHead[u]; v != -1; v = childNext[v]) {
                depth[v] = depth[u] + 1;
                int compV = Array.BinarySearch(uniqueVals, 0, U, rating[v]);
                pstRoot[v] = UpdatePST(pstRoot[u], compV, rating[v]);
                queue[qt++] = v;
            }
        }

        // Step 5: Answer all Q visits
        StringBuilder sb = new StringBuilder(Q * 16);
        for (int q = 0; q < Q; q++) {
            int u = (int)NextLong();
            int v = (int)NextLong();
            int k = (int)NextLong();

            int pathLen = depth[v] - depth[u] + 1;
            int rem = Math.Min(k, pathLen);

            int a = pstRoot[v];
            int b = pstRoot[parent[u]];
            int l = 0, r = U - 1;
            long topSum = 0;

            while (l < r) {
                int mid = (l + r) >> 1;
                int rightCnt = cnt[rc[a]] - cnt[rc[b]];
                if (rightCnt >= rem) {
                    a = rc[a];
                    b = rc[b];
                    l = mid + 1;
                } else {
                    topSum += sum[rc[a]] - sum[rc[b]];
                    rem -= rightCnt;
                    a = lc[a];
                    b = lc[b];
                    r = mid;
                }
            }

            long weakest = uniqueVals[l];
            topSum += (long)rem * weakest;
            sb.Append(topSum).Append(' ').Append(weakest).Append('\n');
        }

        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    // Step 1: Zero-allocation integer scanner over input string
    const len = input.length;
    let pos = 0;

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        if (pos >= len) return -1;
        let res = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c <= 32) break;
            res = res * 10 + (c - 48);
            pos++;
        }
        return res;
    }

    const N = nextInt();
    if (N === -1) return;
    const Q = nextInt();

    const parent = new Int32Array(N + 1);
    const rating = new Float64Array(N + 1);
    const childHead = new Int32Array(N + 1);
    const childNext = new Int32Array(N + 1);
    childHead.fill(-1);

    let root = 0;

    // Step 2: Read substation records in arbitrary order and construct tree adjacency
    for (let i = 0; i < N; i++) {
        const s = nextInt();
        const p = nextInt();
        const r = nextInt();
        parent[s] = p;
        rating[s] = r;
        if (p === 0) {
            root = s;
        } else {
            childNext[s] = childHead[p];
            childHead[p] = s;
        }
    }

    // Step 3: Coordinate-compress ratings (Float64Array.sort sorts numerically)
    const sorted = new Float64Array(rating.subarray(1, N + 1));
    sorted.sort();
    const uniqueVals = new Float64Array(N);
    let U = 0;
    for (let i = 0; i < N; i++) {
        if (i === 0 || sorted[i] !== sorted[i - 1]) {
            uniqueVals[U++] = sorted[i];
        }
    }

    function getComp(val) {
        let lo = 0, hi = U - 1;
        while (lo <= hi) {
            const mid = (lo + hi) >> 1;
            if (uniqueVals[mid] === val) return mid;
            if (uniqueVals[mid] < val) lo = mid + 1;
            else hi = mid - 1;
        }
        return -1;
    }

    // Step 4: Persistent Segment Tree node pool in typed arrays
    const maxNodes = N * 20 + 5;
    const lc = new Int32Array(maxNodes);
    const rc = new Int32Array(maxNodes);
    const cnt = new Int32Array(maxNodes);
    const sum = new Float64Array(maxNodes);
    let totNodes = 0;

    function updatePST(prevRoot, compPos, addVal) {
        const newRoot = ++totNodes;
        let cur = newRoot;
        let prev = prevRoot;
        let l = 0, r = U - 1;

        while (l < r) {
            cnt[cur] = cnt[prev] + 1;
            sum[cur] = sum[prev] + addVal;
            const mid = (l + r) >> 1;
            if (compPos <= mid) {
                rc[cur] = rc[prev];
                const nxt = ++totNodes;
                lc[cur] = nxt;
                cur = nxt;
                prev = lc[prev];
                r = mid;
            } else {
                lc[cur] = lc[prev];
                const nxt = ++totNodes;
                rc[cur] = nxt;
                cur = nxt;
                prev = rc[prev];
                l = mid + 1;
            }
        }
        cnt[cur] = cnt[prev] + 1;
        sum[cur] = sum[prev] + addVal;
        return newRoot;
    }

    // Step 5: Iterative BFS from root computes depths and persistent trees top-down
    const depth = new Int32Array(N + 1);
    const pstRoot = new Int32Array(N + 1);
    const queue = new Int32Array(N);
    let qh = 0, qt = 0;

    depth[root] = 1;
    pstRoot[root] = updatePST(0, getComp(rating[root]), rating[root]);
    queue[qt++] = root;

    while (qh < qt) {
        const u = queue[qh++];
        for (let v = childHead[u]; v !== -1; v = childNext[v]) {
            depth[v] = depth[u] + 1;
            pstRoot[v] = updatePST(pstRoot[u], getComp(rating[v]), rating[v]);
            queue[qt++] = v;
        }
    }

    // Step 6: Process all Q queries in O(log U) each
    const out = new Array(Q);
    for (let q = 0; q < Q; q++) {
        const u = nextInt();
        const v = nextInt();
        const k = nextInt();

        const pathLen = depth[v] - depth[u] + 1;
        let rem = k < pathLen ? k : pathLen;

        let a = pstRoot[v];
        let b = pstRoot[parent[u]];
        let l = 0, r = U - 1;
        let topSum = 0;

        while (l < r) {
            const mid = (l + r) >> 1;
            const rightCnt = cnt[rc[a]] - cnt[rc[b]];
            if (rightCnt >= rem) {
                a = rc[a];
                b = rc[b];
                l = mid + 1;
            } else {
                topSum += sum[rc[a]] - sum[rc[b]];
                rem -= rightCnt;
                a = lc[a];
                b = lc[b];
                r = mid;
            }
        }

        const weakest = uniqueVals[l];
        topSum += rem * weakest;
        out[q] = topSum + " " + weakest;
    }

    process.stdout.write(out.join("\n") + "\n");
}

process.stdin.resume();
process.stdin.setEncoding("ascii");
_input = "";
process.stdin.on("data", function (input) {
    _input += input;
});

process.stdin.on("end", function () {
    processData(_input);
});
```

---

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}((N + Q) \log N)$ | Coordinate compression takes $\mathcal{O}(N \log N)$. BFS inserts one element per substation ($\le 19$ persistent nodes each), and each query performs one iterative walk of $\le 18$ levels. |
| **Space Complexity** | $\mathcal{O}(N \log N)$ | Persistent segment tree pool uses at most $N \cdot (\lceil \log_2 N \rceil + 1) \le 4{,}000{,}005$ nodes (~`80 MB` across `lc`, `rc`, `cnt`, `sum`). |

---

## 10. Edge Cases & Common Pitfalls

1. **Duplicate Ratings at the Cutoff Leaf:**
   - **Pitfall:** Adding `sum[a] - sum[b]` when arriving at a leaf instead of `rem * uniqueVals[l]`. If 4 substations on the path share rating `40` and `rem = 2`, adding the full leaf sum gives `160` instead of `80`!
   - **Fix:** At the leaf, always compute `topSum += rem * uniqueVals[l]`.
2. **Assuming Substation `1` Is Always the Root (`p == 0`):**
   - **Pitfall:** Starting BFS at node `1` fails whenever another node has `p == 0`.
   - **Fix:** Explicitly record `root = s` when `p == 0`.
3. **Recursive DFS Stack Overflow on Chain Trees:**
   - **Pitfall:** A chain of $N = 200{,}000$ nodes crashes recursive DFS.
   - **Fix:** Use **iterative BFS** plus **iterative** `updatePST`!
4. **32-Bit Overflow on `topSum`:**
   - **Pitfall:** Up to $200{,}000$ nodes of rating $10^9$ sum to $2 \times 10^{14} > 2^{31} - 1$.
   - **Fix:** Always use 64-bit `long` / `long long` / `array('q')` / `Float64Array`.

---

## 11. Key Takeaways & Interview Tips

- Whenever a tree problem constrains queries `(u, v, k)` to **vertical ancestor-descendant paths**, check whether **prefix-tree subtraction (`tree[v] - tree[parent[u]]`)** via a **Persistent Segment Tree** removes the need for HLD or LCA completely!
- Making **both** the tree traversal (BFS) **and** segment tree operations (`updatePST`, `query`) **100% iterative** avoids stack-overflow bugs on worst-case line graphs and keeps constant factors ultra-low.
