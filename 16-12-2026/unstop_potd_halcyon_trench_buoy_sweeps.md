# Unstop Problem of the Day: Halcyon Trench Buoy Sweeps

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Trees, Euler Tour Flattening, Offline Depth Sweep, Iterative Segment Tree, 2D Subtree + Depth Queries, Iterative DFS
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Atlassian, Uber, Systems Engineering)

---

## 1. Problem Statement

You are given a rooted network (tree) of $N$ autonomous relay buoys numbered `1` to $N$, with buoy `1` acting as the root hub at **tier (depth) `0`**.

- Buoy `1` has a non-negative integer backlog $w_1$.
- For each buoy $i \in \{2, 3, \dots, N\}$, you are given its upstream parent buoy $p_i$ and its backlog $w_i$.
- A buoy's **tier** is its hop distance from buoy `1` (`depth[1] = 0`, `depth[i] = depth[p_i] + 1`).

You must answer $Q$ independent **planned sweeps** `(v, r)`:
- A sweep from buoy $v$ with reach $r$ collects every buoy $u$ satisfying **both**:
  1. $u$ lies in the **subtree of $v$** (including $v$ itself).
  2. $\text{depth}[u] \le \text{depth}[v] + r$.
- Sweeps are read-only rehearsals: none of them modify any buoy's backlog.
- For each sweep in input order, print:
  ```text
  buoys=A total=B heaviest=C
  ```
  where:
  - `A`: number of buoys reached by the sweep.
  - `B`: sum of backlogs across all reached buoys.
  - `C`: buoy ID among the reached buoys with the **maximum backlog** (if tied, pick the **smallest buoy ID**).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Network Topology (`buoy [backlog]` with tier on the left):
```text
tier 0:          1 [10]          tin..tout = [0..6]
                /      \
tier 1:    2 [4]        3 [9]    2:[1..4],  3:[5..6]
           /    \          \
tier 2: 4 [7]  5 [7]       6 [2] 4:[2..3],  5:[4..4],  6:[6..6]
          |
tier 3: 7 [20]                   7:[3..3]
```

#### Input:
```text
7
10
1 4
1 9
2 7
2 7
3 2
4 20
4
1 1
2 2
3 0
4 5
```

#### Output:
```text
buoys=3 total=23 heaviest=1
buoys=4 total=38 heaviest=7
buoys=1 total=9 heaviest=3
buoys=2 total=27 heaviest=7
```

#### Step-by-Step Breakdown:
1. **`1 1` (Subtree of `1`, $\text{tier} \le 0 + 1 = 1$):**  
   Reaches `{1 (10), 2 (4), 3 (9)}`. Count = `3`, Total = `10 + 4 + 9 = 23`, Heaviest = buoy `1` (backlog `10`).
2. **`2 2` (Subtree of `2`, $\text{tier} \le 1 + 2 = 3$):**  
   Reaches `{2 (4), 4 (7), 5 (7), 7 (20)}`. Count = `4`, Total = `4 + 7 + 7 + 20 = 38`, Heaviest = buoy `7` (backlog `20`).
3. **`3 0` (Subtree of `3`, $\text{tier} \le 1 + 0 = 1$):**  
   Reach `0` includes only buoy `3 (9)`. Count = `1`, Total = `9`, Heaviest = buoy `3`.
4. **`4 5` (Subtree of `4`, $\text{tier} \le 2 + 5 = 7$):**  
   Reaches `{4 (7), 7 (20)}`. Count = `2`, Total = `27`, Heaviest = buoy `7`.

---

### Example 2 (Sample Testcase 1 — Equal Backlog Tie-Breaking)

#### Input:
```text
5
6
1 6
2 6
2 3
1 6
4
1 0
1 9
2 1
5 3
```

#### Output:
```text
buoys=1 total=6 heaviest=1
buoys=5 total=27 heaviest=1
buoys=3 total=15 heaviest=2
buoys=1 total=6 heaviest=5
```

#### Explanation:
- Buoys `1`, `2`, `3`, and `5` all have backlog `6`, while buoy `4` has backlog `3`.
- For `(1, 9)`, all `5` buoys qualify (`6+6+6+3+6 = 27`). Four buoys tie at `6`, so the **smallest buoy ID (`1`)** wins.
- For `(2, 1)`, buoys `{2 (6), 3 (6), 4 (3)}` qualify (`15`). Buoys `2` and `3` tie at `6`, so **`2`** wins.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | Critical Engineering Implications |
| :--- | :--- | :--- |
| Nodes ($N$) & Sweeps ($Q$) | $1 \le N, Q \le 200\,000$ | Walking each sweep's nodes takes $\mathcal{O}(N \cdot Q) \approx 4 \times 10^{10}$ ops (**TLE**). Must run in $\mathcal{O}((N + Q)\log N)$. |
| Backlog ($w_i$) | $0 \le w_i \le 10^9$ | Sum over $2 \times 10^5$ nodes reaches **$2 \times 10^{14} > 2^{31}-1$**! Must use **64-bit integers** (`long` / `long long`). |
| Parent Numbering | $1 \le p_i \le N$ | Notice $p_i$ is **not** guaranteed to be $< i$! Build full parent-to-child adjacency lists and root DFS at `1`. |
| Tree Shape | Chain up to depth $2 \times 10^5$ | **Recursive DFS will Stack Overflow** (`RecursionError` / `SIGSEGV`) on a line graph of length $2 \times 10^5$! Must use **iterative DFS**. |
| Reach ($r$) | $0 \le r \le 10^9$ | Adding `depth[v] + r` directly without clamping can cause bugs or large array allocations. Always clamp: `limit = min(maxDepth, depth[v] + min(r, maxDepth))`. |

---

## 4. Visual Architecture & Core Insight

Every sweep query `(v, r)` asks for an aggregate over nodes `u` that satisfy **two orthogonal conditions**:
1. **Structural condition:** `u` is in the subtree of `v`.
2. **Depth condition:** `depth[u] <= limit`, where `limit = min(maxDepth, depth[v] + min(r, maxDepth))`.

### Step 1: Collapse Subtrees Into Contiguous Intervals (Euler Tour)

Run an **iterative DFS** from buoy `1` to assign every node $u$ an entry timestamp `tin[u]` and an exit timestamp `tout[u]` (`0 <= tin[u] <= tout[u] < N`):

```text
Property:  u is in subtree(v)   <==>   tin[v] <= tin[u] <= tout[v]
```

Now each sweep `(v, r)` becomes a **1D range `[tin[v], tout[v]]`** filtered by **1-sided depth threshold `depth[u] <= limit`**!

### Step 2: Eliminate the 2nd Dimension via Offline Depth Sweep

Because none of the sweeps modify backlogs, we don't need an online 2D data structure (like a Merge-Sort Tree or Persistent Segment Tree). Instead, **sort/bucket nodes and queries by depth** in $\mathcal{O}(N + Q)$ using flat CSR linked lists (`headDepth`, `headQuery`):

```text
Sweep Tier d = 0, 1, 2, ..., maxDepth:

  d = 0  -->  Activate buoy(s) at tier 0  -->  Answer all queries with limit == 0
  d = 1  -->  Activate buoy(s) at tier 1  -->  Answer all queries with limit == 1
  d = 2  -->  Activate buoy(s) at tier 2  -->  Answer all queries with limit == 2
  ...
```

When tier `d` finishes activating, the Segment Tree contains **exact active nodes for `{u | depth[u] <= d}`** and **zero deeper nodes**! Therefore, querying `[tin[v], tout[v]]` on that Segment Tree directly returns the exact answer for every sweep whose `limit == d`!

### Step 3: Iterative Bottom-Up Segment Tree (`2 * N` Flat Arrays)

Each Segment Tree node `idx` ($1 \le \text{idx} < 2N$) stores 3 scalars in parallel flat arrays:
- `segCnt[idx]`: number of active buoys in range
- `segSum[idx]`: 64-bit sum of backlogs in range
- `segBest[idx]`: ID of the winning buoy (`0` if range has no active buoys yet)

Merging two children/ranges `(c1, s1, id1)` and `(c2, s2, id2)`:
- `cnt = c1 + c2`
- `sum = s1 + s2`
- `best = pickBest(id1, id2)`:
  - If one ID is `0`, return the other.
  - Otherwise pick higher `backlog[id]`; if tied, pick smaller `id`!

Because count, sum, and `(backlog, -id)` max-reduction are **associative and commutative**, an **arbitrary-$N$ bottom-up iterative Segment Tree** of exact length `2 * N` (`leaves` at `N .. 2N - 1`) works with zero power-of-2 padding and zero recursion!

---

## 5. Flowchart of Optimal Algorithm

```mermaid
flowchart TD
    A["Read N, backlogs[1..N], parent links p[2..N]"] --> B["Build CSR adjacency list: headChild[], nextSib[]"]
    B --> C["Iterative DFS from root 1: compute depth[], tin[], tout[], maxDepth"]
    C --> D["Bucket every buoy u into headDepth[depth[u]]"]
    D --> E["Read Q queries (v, r): compute limit = min(maxDepth, depth[v] + min(r, maxDepth))"]
    E --> F["Bucket query q into headQuery[limit]"]
    F --> G["Initialize iterative Segment Tree of size 2*N (all zeros)"]
    G --> H["For d = 0 to maxDepth:"]
    H --> I["Activate every buoy u in headDepth[d] at leaf tin[u] + N"]
    I --> J["For every query q in headQuery[d]: query range [tin[v], tout[v]]"]
    J --> K["Store ansCnt[q], ansSum[q], ansBest[q]"]
    K --> L{"d < maxDepth?"}
    L -- Yes --> H
    L -- No --> M["Print buoys=A total=B heaviest=C for q = 0..Q-1"]
```

---

## 6. Step-by-Step Simulation Table (Sample Testcase 0)

First, the iterative Euler Tour from root `1` (visiting lower-numbered children first for illustration) produces:

| Buoy `u` | `depth[u]` | `backlog[u]` | `tin[u]` | `tout[u]` |
| :-: | :-: | :-: | :-: | :-: |
| `1` | `0` | `10` | `0` | `6` |
| `2` | `1` | `4` | `1` | `4` |
| `4` | `2` | `7` | `2` | `3` |
| `7` | `3` | `20` | `3` | `3` |
| `5` | `2` | `7` | `4` | `4` |
| `3` | `1` | `9` | `5` | `6` |
| `6` | `2` | `2` | `6` | `6` |

Queries and their clamped target depths:
- `q=0`: `(v=1, r=1)` $\to$ `limit = 0 + 1 = 1`, Euler range `[0, 6]`
- `q=1`: `(v=2, r=2)` $\to$ `limit = 1 + 2 = 3`, Euler range `[1, 4]`
- `q=2`: `(v=3, r=0)` $\to$ `limit = 1 + 0 = 1`, Euler range `[5, 6]`
- `q=3`: `(v=4, r=5)` $\to$ `limit = min(3, 2 + 5) = 3`, Euler range `[2, 3]`

Now trace the **Offline Depth Sweep (`d = 0 .. 3`)**:

| Tier `d` | Buoys Activated (`tin: id[val]`) | Active Leaf Array (indices `0..6`) | Queries Answered at `d` | Computed Result |
| :-: | :--- | :--- | :--- | :--- |
| **`0`** | `1` (`0: 10`) | `[1[10], _, _, _, _, _, _]` | *(none)* | — |
| **`1`** | `2` (`1: 4`), `3` (`5: 9`) | `[1[10], 2[4], _, _, _, 3[9], _]` | `q=0`: `[0..6]`<br/>`q=2`: `[5..6]` | `buoys=3 total=23 heaviest=1`<br/>`buoys=1 total=9 heaviest=3` |
| **`2`** | `4` (`2: 7`), `5` (`4: 7`), `6` (`6: 2`) | `[1[10], 2[4], 4[7], _, 5[7], 3[9], 6[2]]` | *(none)* | — |
| **`3`** | `7` (`3: 20`) | `[1[10], 2[4], 4[7], 7[20], 5[7], 3[9], 6[2]]` | `q=1`: `[1..4]`<br/>`q=3`: `[2..3]` | `buoys=4 total=38 heaviest=7`<br/>`buoys=2 total=27 heaviest=7` |

Outputting in original query order `q = 0, 1, 2, 3` produces the exact expected output!

---

## 7. From Naive to Pro: Algorithm Progression

### Approach 1: Naive — Per-Query BFS / DFS with Depth Cutoff

For every sweep `(v, r)`, launch a BFS starting at `v` (`dist = 0`), stopping exploration whenever `dist == r`.

```text
ALGORITHM NaiveSweep(N, children, backlog, queries):
    FOR EACH (v, r) IN queries:
        queue = [(v, 0)]
        cnt = 0, total = 0, bestId = v, bestVal = backlog[v]
        WHILE queue NOT EMPTY:
            (u, dist) = queue.popFront()
            cnt += 1
            total += backlog[u]
            IF backlog[u] > bestVal OR (backlog[u] == bestVal AND u < bestId):
                bestVal = backlog[u]
                bestId = u
            IF dist < r:
                FOR c IN children[u]:
                    queue.pushBack((c, dist + 1))
        PRINT "buoys=" + cnt + " total=" + total + " heaviest=" + bestId
```
- **Complexity:** $\mathcal{O}(Q \cdot N)$ Time, $\mathcal{O}(N)$ Space.
- **Why it fails:** If the network is a deep line or a star rooted at `1` and all $Q = 2 \times 10^5$ queries ask `(1, 200000)`, total work is $4 \times 10^{10}$ visits — severe **TLE**.

---

### Approach 2: Better — Euler Tour + Merge-Sort Segment Tree (Online)

Compute Euler tour `(tin, tout, depth)`. In a Segment Tree built on `tin` order, each Segment Tree node stores a list of `(depth, prefix_cnt, prefix_sum, prefix_best)` sorted by `depth`. Each query `(v, r)` visits $\mathcal{O}(\log N)$ tree nodes and binary searches `depth <= limit` inside each node.

```text
ALGORITHM BetterMergeSortTree(queries):
    Compute Euler tour tin[], tout[], depth[]
    Build Segment Tree over array sorted by tin[]:
        Each tree node stores nodes in its range sorted by depth,
        plus prefix arrays of (count, backlogSum, bestBuoyId)
    FOR EACH (v, r) IN queries:
        limit = depth[v] + r
        Query [tin[v], tout[v]]:
            At each O(log N) covering segment, binary search last index with depth <= limit
            Merge the prefix aggregates
```
- **Complexity:** $\mathcal{O}(N \log N + Q \log^2 N)$ Time, $\mathcal{O}(N \log N)$ Space.
- **Why we can do better:** Allocating $\mathcal{O}(N \log N)$ sorted vectors and prefix arrays adds high memory pressure (~100–200 MB in Python/Java) and an extra $\log N$ binary search factor on every query.

---

### Approach 3: Pro (Optimal) — Offline Depth Sweep + Iterative Bottom-Up Segment Tree

Sort neither nodes nor queries explicitly! Bucket nodes by `depth` and queries by `limit` in $\mathcal{O}(N + Q)$, sweep tiers $0 \dots \text{maxDepth}$ once, activate each node once, and answer each query in a flat `2 * N` iterative Segment Tree!

```text
ALGORITHM HalcyonPro(N, p, backlog, queries):
    1. Build flat CSR child lists headChild[1..N], nextSib[1..N].
    2. Iterative DFS from buoy 1 using explicit stack:
           Compute depth[u], tin[u], tout[u], maxDepth.
    3. Bucket nodes u into linked list headDepth[depth[u]].
    4. For each query q = (v, r):
           limit = min(maxDepth, depth[v] + min(r, maxDepth))
           Bucket q into linked list headQuery[limit].
    5. Allocate flat Segment Tree arrays of size 2 * N:
           segCnt[2*N], segSum[2*N] (64-bit), segBest[2*N].
    6. FOR d FROM 0 TO maxDepth:
           // Activate every buoy at tier d
           FOR u IN headDepth[d]:
               Activate leaf (tin[u] + N) with (1, backlog[u], u)
               Pull-merge ancestors up to root 1
           // Answer every query whose depth ceiling is d
           FOR q IN headQuery[d]:
               Query half-open interval [tin[v] + N, tout[v] + N + 1)
               Store ansCnt[q], ansSum[q], ansBest[q]
    7. Output formatted answers for q = 0 .. Q - 1.
```
- **Complexity:** **$\mathcal{O}(N + Q + (N + Q)\log N)$ Time**, **$\mathcal{O}(N + Q)$ Space**, zero recursion, zero sorting, and minimal constant factor!

---

## 8. Best Optimized Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner to handle ~800,000 integers cleanly
    private static final class FastScanner {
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

        int nextInt() throws IOException {
            int c = readByte();
            while (c >= 0 && c <= ' ') c = readByte();
            if (c < 0) return 0;
            int sign = 1;
            if (c == '-') {
                sign = -1;
                c = readByte();
            }
            int val = 0;
            while (c > ' ') {
                val = val * 10 + (c - '0');
                c = readByte();
            }
            return val * sign;
        }
    }

    private static int pickBest(int id1, int id2, int[] backlog) {
        if (id1 == 0) return id2;
        if (id2 == 0) return id1;
        int b1 = backlog[id1];
        int b2 = backlog[id2];
        if (b1 != b2) return b1 > b2 ? id1 : id2;
        return id1 < id2 ? id1 : id2;
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int N = fs.nextInt();
        if (N <= 0) return;

        int[] backlog = new int[N + 1];
        int[] headChild = new int[N + 1];
        int[] nextSib = new int[N + 1];

        backlog[1] = fs.nextInt();
        for (int i = 2; i <= N; i++) {
            int p = fs.nextInt();
            backlog[i] = fs.nextInt();
            nextSib[i] = headChild[p];
            headChild[p] = i;
        }

        // Iterative DFS for Euler tour (tin, tout) and depth without stack overflow
        int[] curChild = Arrays.copyOf(headChild, N + 1);
        int[] depth = new int[N + 1];
        int[] tin = new int[N + 1];
        int[] tout = new int[N + 1];
        int[] stk = new int[N + 1];

        int top = 0, timer = 0, maxDepth = 0;
        depth[1] = 0;
        tin[1] = timer++;
        stk[top++] = 1;

        while (top > 0) {
            int u = stk[top - 1];
            int c = curChild[u];
            if (c != 0) {
                curChild[u] = nextSib[c];
                int dc = depth[u] + 1;
                depth[c] = dc;
                if (dc > maxDepth) maxDepth = dc;
                tin[c] = timer++;
                stk[top++] = c;
            } else {
                tout[u] = timer - 1;
                top--;
            }
        }

        // Bucket buoys by tier
        int[] headDepth = new int[maxDepth + 1];
        int[] nextDepth = new int[N + 1];
        for (int u = 1; u <= N; u++) {
            int d = depth[u];
            nextDepth[u] = headDepth[d];
            headDepth[d] = u;
        }

        int Q = fs.nextInt();
        int[] headQuery = new int[maxDepth + 1];
        Arrays.fill(headQuery, -1);
        int[] nextQuery = new int[Q];
        int[] qv = new int[Q];

        for (int q = 0; q < Q; q++) {
            int v = fs.nextInt();
            int r = fs.nextInt();
            qv[q] = v;
            int add = Math.min(r, maxDepth);
            int lim = Math.min(maxDepth, depth[v] + add);
            nextQuery[q] = headQuery[lim];
            headQuery[lim] = q;
        }

        // Bottom-up iterative Segment Tree of size 2 * N
        int[] segCnt = new int[2 * N];
        long[] segSum = new long[2 * N];
        int[] segBest = new int[2 * N];

        int[] ansCnt = new int[Q];
        long[] ansSum = new long[Q];
        int[] ansBest = new int[Q];

        for (int d = 0; d <= maxDepth; d++) {
            // 1. Activate all buoys at depth d
            for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                int idx = tin[u] + N;
                segCnt[idx] = 1;
                segSum[idx] = backlog[u];
                segBest[idx] = u;
                while (idx > 1) {
                    idx >>= 1;
                    int lc = idx << 1;
                    int rc = lc | 1;
                    segCnt[idx] = segCnt[lc] + segCnt[rc];
                    segSum[idx] = segSum[lc] + segSum[rc];
                    segBest[idx] = pickBest(segBest[lc], segBest[rc], backlog);
                }
            }

            // 2. Answer all sweeps whose clamped max tier is d
            for (int q = headQuery[d]; q != -1; q = nextQuery[q]) {
                int v = qv[q];
                int l = tin[v] + N;
                int r = tout[v] + N + 1;
                int c = 0;
                long s = 0L;
                int b = 0;
                while (l < r) {
                    if ((l & 1) != 0) {
                        c += segCnt[l];
                        s += segSum[l];
                        b = pickBest(b, segBest[l], backlog);
                        l++;
                    }
                    if ((r & 1) != 0) {
                        r--;
                        c += segCnt[r];
                        s += segSum[r];
                        b = pickBest(b, segBest[r], backlog);
                    }
                    l >>= 1;
                    r >>= 1;
                }
                ansCnt[q] = c;
                ansSum[q] = s;
                ansBest[q] = b;
            }
        }

        StringBuilder sb = new StringBuilder(Q * 32);
        for (int q = 0; q < Q; q++) {
            sb.append("buoys=").append(ansCnt[q])
              .append(" total=").append(ansSum[q])
              .append(" heaviest=").append(ansBest[q]).append('\n');
        }
        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys


def solve():
    raw = sys.stdin.buffer.read().split() if hasattr(sys.stdin, "buffer") else sys.stdin.read().split()
    if not raw:
        return
    nums = list(map(int, raw))
    del raw

    n = nums[0]
    if n <= 0:
        return

    backlog = [0] * (n + 1)
    head_child = [0] * (n + 1)
    next_sib = [0] * (n + 1)

    backlog[1] = nums[1]
    ptr = 2
    for i in range(2, n + 1):
        p = nums[ptr]
        backlog[i] = nums[ptr + 1]
        ptr += 2
        next_sib[i] = head_child[p]
        head_child[p] = i

    # Iterative Euler tour DFS (avoids Python recursion limit on deep chains)
    cur_child = head_child[:]
    depth = [0] * (n + 1)
    tin = [0] * (n + 1)
    tout = [0] * (n + 1)
    stk = [1]

    timer = 1
    max_depth = 0
    tin[1] = 0

    while stk:
        u = stk[-1]
        c = cur_child[u]
        if c:
            cur_child[u] = next_sib[c]
            dc = depth[u] + 1
            depth[c] = dc
            if dc > max_depth:
                max_depth = dc
            tin[c] = timer
            timer += 1
            stk.append(c)
        else:
            tout[u] = timer - 1
            stk.pop()

    q_cnt = nums[ptr]
    ptr += 1

    ans_cnt = [0] * q_cnt
    ans_sum = [0] * q_cnt
    ans_best = [0] * q_cnt

    head_query = [-1] * (max_depth + 1)
    next_query = [0] * q_cnt
    qv = [0] * q_cnt
    max_needed = -1

    for q in range(q_cnt):
        v = nums[ptr]
        r = nums[ptr + 1]
        ptr += 2
        # O(1) fast path: reach 0 or leaf buoy covers only buoy v itself
        if r == 0 or tin[v] == tout[v]:
            ans_cnt[q] = 1
            ans_sum[q] = backlog[v]
            ans_best[q] = v
        else:
            qv[q] = v
            lim = depth[v] + (r if r < max_depth else max_depth)
            if lim > max_depth:
                lim = max_depth
            if lim > max_needed:
                max_needed = lim
            next_query[q] = head_query[lim]
            head_query[lim] = q

    del nums

    if max_needed >= 0:
        head_depth = [0] * (max_needed + 1)
        depth_cnt = [0] * (max_needed + 1)
        next_depth = [0] * (n + 1)
        for u in range(1, n + 1):
            d = depth[u]
            if d <= max_depth and d <= max_needed:
                next_depth[u] = head_depth[d]
                head_depth[d] = u
                depth_cnt[d] += 1

        # Bit-pack (sum << 20) | cnt and (backlog << 20) | (base - u) for C-speed ops
        SHIFT = 20
        MASK = (1 << SHIFT) - 1
        BASE = n + 1

        seg_cs = [0] * (2 * n)
        seg_best = [0] * (2 * n)

        for d in range(max_needed + 1):
            u = head_depth[d]
            if depth_cnt[d] * 18 >= n:
                # Wide tier (e.g. star graph): set leaves and rebuild once in O(N)
                while u:
                    idx = tin[u] + n
                    w = backlog[u]
                    seg_cs[idx] = (w << SHIFT) | 1
                    seg_best[idx] = (w << SHIFT) | (BASE - u)
                    u = next_depth[u]
                for idx in range(n - 1, 0, -1):
                    lc = idx << 1
                    rc = lc | 1
                    seg_cs[idx] = seg_cs[lc] + seg_cs[rc]
                    a = seg_best[lc]
                    b = seg_best[rc]
                    seg_best[idx] = a if a > b else b
            else:
                while u:
                    idx = tin[u] + n
                    w = backlog[u]
                    seg_cs[idx] = (w << SHIFT) | 1
                    seg_best[idx] = (w << SHIFT) | (BASE - u)
                    while idx > 1:
                        idx >>= 1
                        lc = idx << 1
                        rc = lc | 1
                        seg_cs[idx] = seg_cs[lc] + seg_cs[rc]
                        a = seg_best[lc]
                        b = seg_best[rc]
                        seg_best[idx] = a if a > b else b
                    u = next_depth[u]

            q = head_query[d]
            while q != -1:
                v = qv[q]
                l = tin[v] + n
                r = tout[v] + n + 1
                cs = 0
                bk = 0
                while l < r:
                    if l & 1:
                        cs += seg_cs[l]
                        cand = seg_best[l]
                        if cand > bk:
                            bk = cand
                        l += 1
                    if r & 1:
                        r -= 1
                        cs += seg_cs[r]
                        cand = seg_best[r]
                        if cand > bk:
                            bk = cand
                    l >>= 1
                    r >>= 1
                ans_cnt[q] = cs & MASK
                ans_sum[q] = cs >> SHIFT
                ans_best[q] = BASE - (bk & MASK)
                q = next_query[q]

    out = [f"buoys={ans_cnt[q]} total={ans_sum[q]} heaviest={ans_best[q]}" for q in range(q_cnt)]
    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static unsigned char in_buf[1 << 16];
static size_t in_pos = 0, in_len = 0;

static inline int read_char(void) {
    if (in_pos >= in_len) {
        in_len = fread(in_buf, 1, sizeof(in_buf), stdin);
        in_pos = 0;
        if (in_len == 0) return -1;
    }
    return in_buf[in_pos++];
}

static inline int next_int(void) {
    int c = read_char();
    while (c >= 0 && c <= ' ') c = read_char();
    if (c < 0) return 0;
    int sign = 1;
    if (c == '-') {
        sign = -1;
        c = read_char();
    }
    int res = 0;
    while (c > ' ') {
        res = res * 10 + (c - '0');
        c = read_char();
    }
    return res * sign;
}

static char out_buf[1 << 16];
static int out_pos = 0;

static inline void flush_out(void) {
    if (out_pos > 0) {
        fwrite(out_buf, 1, (size_t)out_pos, stdout);
        out_pos = 0;
    }
}

static inline void write_bytes(const char *s, int n) {
    if (out_pos + n > (int)sizeof(out_buf)) flush_out();
    memcpy(out_buf + out_pos, s, (size_t)n);
    out_pos += n;
}

static inline void write_ull(unsigned long long v) {
    char tmp[24];
    int n = 0;
    if (v == 0) {
        tmp[n++] = '0';
    } else {
        while (v > 0) {
            tmp[n++] = (char)('0' + (v % 10));
            v /= 10;
        }
    }
    if (out_pos + n > (int)sizeof(out_buf)) flush_out();
    while (n > 0) out_buf[out_pos++] = tmp[--n];
}

int main(void) {
    int N = next_int();
    if (N <= 0) return 0;

    int *backlog = (int *)calloc((size_t)(N + 1), sizeof(int));
    int *headChild = (int *)calloc((size_t)(N + 1), sizeof(int));
    int *nextSib = (int *)calloc((size_t)(N + 1), sizeof(int));

    backlog[1] = next_int();
    for (int i = 2; i <= N; i++) {
        int p = next_int();
        backlog[i] = next_int();
        nextSib[i] = headChild[p];
        headChild[p] = i;
    }

    int *curChild = (int *)malloc((size_t)(N + 1) * sizeof(int));
    memcpy(curChild, headChild, (size_t)(N + 1) * sizeof(int));
    int *depth = (int *)calloc((size_t)(N + 1), sizeof(int));
    int *tin = (int *)calloc((size_t)(N + 1), sizeof(int));
    int *tout = (int *)calloc((size_t)(N + 1), sizeof(int));
    int *stk = (int *)malloc((size_t)(N + 1) * sizeof(int));

    int top = 0, timer = 0, maxDepth = 0;
    depth[1] = 0;
    tin[1] = timer++;
    stk[top++] = 1;

    while (top > 0) {
        int u = stk[top - 1];
        int c = curChild[u];
        if (c != 0) {
            curChild[u] = nextSib[c];
            int dc = depth[u] + 1;
            depth[c] = dc;
            if (dc > maxDepth) maxDepth = dc;
            tin[c] = timer++;
            stk[top++] = c;
        } else {
            tout[u] = timer - 1;
            top--;
        }
    }

    int Q = next_int();
    int qCap = Q > 0 ? Q : 1;
    int *ansCnt = (int *)malloc((size_t)qCap * sizeof(int));
    long long *ansSum = (long long *)malloc((size_t)qCap * sizeof(long long));
    int *ansBest = (int *)malloc((size_t)qCap * sizeof(int));

    int *headQuery = (int *)malloc((size_t)(maxDepth + 1) * sizeof(int));
    for (int d = 0; d <= maxDepth; d++) headQuery[d] = -1;
    int *nextQuery = (int *)malloc((size_t)qCap * sizeof(int));
    int *qv = (int *)malloc((size_t)qCap * sizeof(int));

    int maxNeeded = -1;
    for (int q = 0; q < Q; q++) {
        int v = next_int();
        int r = next_int();
        if (r == 0 || tin[v] == tout[v]) {
            ansCnt[q] = 1;
            ansSum[q] = backlog[v];
            ansBest[q] = v;
        } else {
            qv[q] = v;
            int add = r < maxDepth ? r : maxDepth;
            int lim = depth[v] + add;
            if (lim > maxDepth) lim = maxDepth;
            if (lim > maxNeeded) maxNeeded = lim;
            nextQuery[q] = headQuery[lim];
            headQuery[lim] = q;
        }
    }

    if (maxNeeded >= 0) {
        int *headDepth = (int *)calloc((size_t)(maxNeeded + 1), sizeof(int));
        int *depthCnt = (int *)calloc((size_t)(maxNeeded + 1), sizeof(int));
        int *nextDepth = (int *)calloc((size_t)(N + 1), sizeof(int));
        for (int u = 1; u <= N; u++) {
            int d = depth[u];
            if (d <= maxNeeded) {
                nextDepth[u] = headDepth[d];
                headDepth[d] = u;
                depthCnt[d]++;
            }
        }

        const int BASE = N + 1;
        const long long MASK = (1LL << 20) - 1LL;

        int *segCnt = (int *)calloc((size_t)(2 * N), sizeof(int));
        long long *segSum = (long long *)calloc((size_t)(2 * N), sizeof(long long));
        long long *segBest = (long long *)calloc((size_t)(2 * N), sizeof(long long));

        for (int d = 0; d <= maxNeeded; d++) {
            if ((long long)depthCnt[d] * 18 >= N) {
                for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                    int idx = tin[u] + N;
                    segCnt[idx] = 1;
                    segSum[idx] = backlog[u];
                    segBest[idx] = ((long long)backlog[u] << 20) | (long long)(BASE - u);
                }
                for (int idx = N - 1; idx >= 1; idx--) {
                    int lc = idx << 1;
                    int rc = lc | 1;
                    segCnt[idx] = segCnt[lc] + segCnt[rc];
                    segSum[idx] = segSum[lc] + segSum[rc];
                    long long a = segBest[lc], b = segBest[rc];
                    segBest[idx] = a > b ? a : b;
                }
            } else {
                for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                    int idx = tin[u] + N;
                    segCnt[idx] = 1;
                    segSum[idx] = backlog[u];
                    segBest[idx] = ((long long)backlog[u] << 20) | (long long)(BASE - u);
                    while (idx > 1) {
                        idx >>= 1;
                        int lc = idx << 1;
                        int rc = lc | 1;
                        segCnt[idx] = segCnt[lc] + segCnt[rc];
                        segSum[idx] = segSum[lc] + segSum[rc];
                        long long a = segBest[lc], b = segBest[rc];
                        segBest[idx] = a > b ? a : b;
                    }
                }
            }

            for (int q = headQuery[d]; q != -1; q = nextQuery[q]) {
                int v = qv[q];
                int l = tin[v] + N;
                int r = tout[v] + N + 1;
                int c = 0;
                long long s = 0;
                long long bk = 0;
                while (l < r) {
                    if (l & 1) {
                        c += segCnt[l];
                        s += segSum[l];
                        if (segBest[l] > bk) bk = segBest[l];
                        l++;
                    }
                    if (r & 1) {
                        r--;
                        c += segCnt[r];
                        s += segSum[r];
                        if (segBest[r] > bk) bk = segBest[r];
                    }
                    l >>= 1;
                    r >>= 1;
                }
                ansCnt[q] = c;
                ansSum[q] = s;
                ansBest[q] = BASE - (int)(bk & MASK);
            }
        }

        free(headDepth);
        free(depthCnt);
        free(nextDepth);
        free(segCnt);
        free(segSum);
        free(segBest);
    }

    for (int q = 0; q < Q; q++) {
        write_bytes("buoys=", 6);
        write_ull((unsigned long long)ansCnt[q]);
        write_bytes(" total=", 7);
        write_ull((unsigned long long)ansSum[q]);
        write_bytes(" heaviest=", 10);
        write_ull((unsigned long long)ansBest[q]);
        write_bytes("\n", 1);
    }
    flush_out();

    free(backlog);
    free(headChild);
    free(nextSib);
    free(curChild);
    free(depth);
    free(tin);
    free(tout);
    free(stk);
    free(headQuery);
    free(nextQuery);
    free(qv);
    free(ansCnt);
    free(ansSum);
    free(ansBest);

    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <string>
#include <vector>

using namespace std;

static unsigned char inBuf[1 << 16];
static size_t inPos = 0, inLen = 0;

static inline int readChar() {
    if (inPos >= inLen) {
        inLen = fread(inBuf, 1, sizeof(inBuf), stdin);
        inPos = 0;
        if (inLen == 0) return -1;
    }
    return inBuf[inPos++];
}

static inline int nextInt() {
    int c = readChar();
    while (c >= 0 && c <= ' ') c = readChar();
    if (c < 0) return 0;
    int sign = 1;
    if (c == '-') {
        sign = -1;
        c = readChar();
    }
    int res = 0;
    while (c > ' ') {
        res = res * 10 + (c - '0');
        c = readChar();
    }
    return res * sign;
}

static inline void appendULL(string& out, unsigned long long v) {
    char tmp[24];
    int n = 0;
    if (v == 0) {
        tmp[n++] = '0';
    } else {
        while (v > 0) {
            tmp[n++] = static_cast<char>('0' + (v % 10));
            v /= 10;
        }
    }
    while (n > 0) out.push_back(tmp[--n]);
}

int main() {
    int N = nextInt();
    if (N <= 0) return 0;

    vector<int> backlog(N + 1, 0);
    vector<int> headChild(N + 1, 0);
    vector<int> nextSib(N + 1, 0);

    backlog[1] = nextInt();
    for (int i = 2; i <= N; ++i) {
        int p = nextInt();
        backlog[i] = nextInt();
        nextSib[i] = headChild[p];
        headChild[p] = i;
    }

    // Iterative Euler tour DFS
    vector<int> curChild = headChild;
    vector<int> depth(N + 1, 0);
    vector<int> tin(N + 1, 0);
    vector<int> tout(N + 1, 0);
    vector<int> stk;
    stk.reserve(N);

    int timer = 0, maxDepth = 0;
    tin[1] = timer++;
    stk.push_back(1);

    while (!stk.empty()) {
        int u = stk.back();
        int c = curChild[u];
        if (c != 0) {
            curChild[u] = nextSib[c];
            int dc = depth[u] + 1;
            depth[c] = dc;
            if (dc > maxDepth) maxDepth = dc;
            tin[c] = timer++;
            stk.push_back(c);
        } else {
            tout[u] = timer - 1;
            stk.pop_back();
        }
    }

    int Q = nextInt();
    vector<int> ansCnt(Q, 0);
    vector<long long> ansSum(Q, 0LL);
    vector<int> ansBest(Q, 0);

    vector<int> headQuery(maxDepth + 1, -1);
    vector<int> nextQuery(Q, 0);
    vector<int> qv(Q, 0);
    int maxNeeded = -1;

    for (int q = 0; q < Q; ++q) {
        int v = nextInt();
        int r = nextInt();
        if (r == 0 || tin[v] == tout[v]) {
            ansCnt[q] = 1;
            ansSum[q] = backlog[v];
            ansBest[q] = v;
        } else {
            qv[q] = v;
            int add = min(r, maxDepth);
            int lim = min(maxDepth, depth[v] + add);
            if (lim > maxNeeded) maxNeeded = lim;
            nextQuery[q] = headQuery[lim];
            headQuery[lim] = q;
        }
    }

    if (maxNeeded >= 0) {
        vector<int> headDepth(maxNeeded + 1, 0);
        vector<int> depthCnt(maxNeeded + 1, 0);
        vector<int> nextDepth(N + 1, 0);
        for (int u = 1; u <= N; ++u) {
            int d = depth[u];
            if (d <= maxNeeded) {
                nextDepth[u] = headDepth[d];
                headDepth[d] = u;
                ++depthCnt[d];
            }
        }

        const int BASE = N + 1;
        const long long MASK = (1LL << 20) - 1LL;

        vector<int> segCnt(2 * N, 0);
        vector<long long> segSum(2 * N, 0LL);
        vector<long long> segBest(2 * N, 0LL);

        for (int d = 0; d <= maxNeeded; ++d) {
            if (static_cast<long long>(depthCnt[d]) * 18 >= N) {
                for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                    int idx = tin[u] + N;
                    segCnt[idx] = 1;
                    segSum[idx] = backlog[u];
                    segBest[idx] = (static_cast<long long>(backlog[u]) << 20) | (BASE - u);
                }
                for (int idx = N - 1; idx >= 1; --idx) {
                    int lc = idx << 1;
                    int rc = lc | 1;
                    segCnt[idx] = segCnt[lc] + segCnt[rc];
                    segSum[idx] = segSum[lc] + segSum[rc];
                    segBest[idx] = max(segBest[lc], segBest[rc]);
                }
            } else {
                for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                    int idx = tin[u] + N;
                    segCnt[idx] = 1;
                    segSum[idx] = backlog[u];
                    segBest[idx] = (static_cast<long long>(backlog[u]) << 20) | (BASE - u);
                    while (idx > 1) {
                        idx >>= 1;
                        int lc = idx << 1;
                        int rc = lc | 1;
                        segCnt[idx] = segCnt[lc] + segCnt[rc];
                        segSum[idx] = segSum[lc] + segSum[rc];
                        segBest[idx] = max(segBest[lc], segBest[rc]);
                    }
                }
            }

            for (int q = headQuery[d]; q != -1; q = nextQuery[q]) {
                int v = qv[q];
                int l = tin[v] + N;
                int r = tout[v] + N + 1;
                int c = 0;
                long long s = 0;
                long long bk = 0;
                while (l < r) {
                    if (l & 1) {
                        c += segCnt[l];
                        s += segSum[l];
                        if (segBest[l] > bk) bk = segBest[l];
                        ++l;
                    }
                    if (r & 1) {
                        --r;
                        c += segCnt[r];
                        s += segSum[r];
                        if (segBest[r] > bk) bk = segBest[r];
                    }
                    l >>= 1;
                    r >>= 1;
                }
                ansCnt[q] = c;
                ansSum[q] = s;
                ansBest[q] = BASE - static_cast<int>(bk & MASK);
            }
        }
    }

    string out;
    out.reserve(static_cast<size_t>(Q) * 36 + 16);
    for (int q = 0; q < Q; ++q) {
        out.append("buoys=", 6);
        appendULL(out, static_cast<unsigned long long>(ansCnt[q]));
        out.append(" total=", 7);
        appendULL(out, static_cast<unsigned long long>(ansSum[q]));
        out.append(" heaviest=", 10);
        appendULL(out, static_cast<unsigned long long>(ansBest[q]));
        out.push_back('\n');
    }
    fwrite(out.data(), 1, out.size(), stdout);

    return 0;
}
```

---

### C# (`mcs 5.4.0.201`)

```csharp
using System;
using System.IO;
using System.Text;

class Solution {
    private sealed class FastReader {
        private readonly Stream stream;
        private readonly byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        public FastReader(Stream s) {
            stream = s;
        }

        private int ReadByte() {
            if (ptr >= len) {
                len = stream.Read(buffer, 0, buffer.Length);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        public int NextInt() {
            int c = ReadByte();
            while (c >= 0 && c <= ' ') c = ReadByte();
            if (c < 0) return 0;
            int sign = 1;
            if (c == '-') {
                sign = -1;
                c = ReadByte();
            }
            int res = 0;
            while (c > ' ') {
                res = res * 10 + (c - '0');
                c = ReadByte();
            }
            return res * sign;
        }
    }

    private static int PickBest(int id1, int id2, int[] backlog) {
        if (id1 == 0) return id2;
        if (id2 == 0) return id1;
        int b1 = backlog[id1];
        int b2 = backlog[id2];
        if (b1 != b2) return b1 > b2 ? id1 : id2;
        return id1 < id2 ? id1 : id2;
    }

    static void Main(String[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int N = reader.NextInt();
        if (N <= 0) return;

        int[] backlog = new int[N + 1];
        int[] headChild = new int[N + 1];
        int[] nextSib = new int[N + 1];

        backlog[1] = reader.NextInt();
        for (int i = 2; i <= N; i++) {
            int p = reader.NextInt();
            backlog[i] = reader.NextInt();
            nextSib[i] = headChild[p];
            headChild[p] = i;
        }

        // Iterative Euler tour DFS
        int[] curChild = new int[N + 1];
        Array.Copy(headChild, curChild, N + 1);
        int[] depth = new int[N + 1];
        int[] tin = new int[N + 1];
        int[] tout = new int[N + 1];
        int[] stk = new int[N + 1];

        int top = 0, timer = 0, maxDepth = 0;
        depth[1] = 0;
        tin[1] = timer++;
        stk[top++] = 1;

        while (top > 0) {
            int u = stk[top - 1];
            int c = curChild[u];
            if (c != 0) {
                curChild[u] = nextSib[c];
                int dc = depth[u] + 1;
                depth[c] = dc;
                if (dc > maxDepth) maxDepth = dc;
                tin[c] = timer++;
                stk[top++] = c;
            } else {
                tout[u] = timer - 1;
                top--;
            }
        }

        int[] headDepth = new int[maxDepth + 1];
        int[] nextDepth = new int[N + 1];
        for (int u = 1; u <= N; u++) {
            int d = depth[u];
            nextDepth[u] = headDepth[d];
            headDepth[d] = u;
        }

        int Q = reader.NextInt();
        int[] headQuery = new int[maxDepth + 1];
        for (int d = 0; d <= maxDepth; d++) headQuery[d] = -1;
        int[] nextQuery = new int[Q];
        int[] qv = new int[Q];

        for (int q = 0; q < Q; q++) {
            int v = reader.NextInt();
            int r = reader.NextInt();
            qv[q] = v;
            int add = r < maxDepth ? r : maxDepth;
            int lim = depth[v] + add;
            if (lim > maxDepth) lim = maxDepth;
            nextQuery[q] = headQuery[lim];
            headQuery[lim] = q;
        }

        // Iterative bottom-up Segment Tree (size 2 * N)
        int[] segCnt = new int[2 * N];
        long[] segSum = new long[2 * N];
        int[] segBest = new int[2 * N];

        int[] ansCnt = new int[Q];
        long[] ansSum = new long[Q];
        int[] ansBest = new int[Q];

        for (int d = 0; d <= maxDepth; d++) {
            for (int u = headDepth[d]; u != 0; u = nextDepth[u]) {
                int idx = tin[u] + N;
                segCnt[idx] = 1;
                segSum[idx] = backlog[u];
                segBest[idx] = u;
                while (idx > 1) {
                    idx >>= 1;
                    int lc = idx << 1;
                    int rc = lc | 1;
                    segCnt[idx] = segCnt[lc] + segCnt[rc];
                    segSum[idx] = segSum[lc] + segSum[rc];
                    segBest[idx] = PickBest(segBest[lc], segBest[rc], backlog);
                }
            }

            for (int q = headQuery[d]; q != -1; q = nextQuery[q]) {
                int v = qv[q];
                int l = tin[v] + N;
                int r = tout[v] + N + 1;
                int c = 0;
                long s = 0L;
                int b = 0;
                while (l < r) {
                    if ((l & 1) != 0) {
                        c += segCnt[l];
                        s += segSum[l];
                        b = PickBest(b, segBest[l], backlog);
                        l++;
                    }
                    if ((r & 1) != 0) {
                        r--;
                        c += segCnt[r];
                        s += segSum[r];
                        b = PickBest(b, segBest[r], backlog);
                    }
                    l >>= 1;
                    r >>= 1;
                }
                ansCnt[q] = c;
                ansSum[q] = s;
                ansBest[q] = b;
            }
        }

        StringBuilder sb = new StringBuilder(Q * 32);
        for (int q = 0; q < Q; q++) {
            sb.Append("buoys=").Append(ansCnt[q])
              .Append(" total=").Append(ansSum[q])
              .Append(" heaviest=").Append(ansBest[q]).Append('\n');
        }
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const len = input.length;
    let ptr = 0;

    function nextInt() {
        while (ptr < len && input.charCodeAt(ptr) <= 32) ptr++;
        if (ptr >= len) return 0;
        let sign = 1;
        if (input.charCodeAt(ptr) === 45) {
            sign = -1;
            ptr++;
        }
        let val = 0;
        while (ptr < len) {
            const ch = input.charCodeAt(ptr);
            if (ch <= 32) break;
            val = val * 10 + (ch - 48);
            ptr++;
        }
        return val * sign;
    }

    const N = nextInt();
    if (N <= 0) return;

    const backlog = new Int32Array(N + 1);
    const headChild = new Int32Array(N + 1);
    const nextSib = new Int32Array(N + 1);

    backlog[1] = nextInt();
    for (let i = 2; i <= N; i++) {
        const p = nextInt();
        backlog[i] = nextInt();
        nextSib[i] = headChild[p];
        headChild[p] = i;
    }

    // Iterative Euler tour DFS
    const curChild = new Int32Array(headChild);
    const depth = new Int32Array(N + 1);
    const tin = new Int32Array(N + 1);
    const tout = new Int32Array(N + 1);
    const stk = new Int32Array(N + 1);

    let top = 0;
    let timer = 0;
    let maxDepth = 0;

    depth[1] = 0;
    tin[1] = timer++;
    stk[top++] = 1;

    while (top > 0) {
        const u = stk[top - 1];
        const c = curChild[u];
        if (c !== 0) {
            curChild[u] = nextSib[c];
            const dc = depth[u] + 1;
            depth[c] = dc;
            if (dc > maxDepth) maxDepth = dc;
            tin[c] = timer++;
            stk[top++] = c;
        } else {
            tout[u] = timer - 1;
            top--;
        }
    }

    // Group buoys by depth
    const headDepth = new Int32Array(maxDepth + 1);
    const nextDepth = new Int32Array(N + 1);
    for (let u = 1; u <= N; u++) {
        const d = depth[u];
        nextDepth[u] = headDepth[d];
        headDepth[d] = u;
    }

    const Q = nextInt();
    const headQuery = new Int32Array(maxDepth + 1);
    headQuery.fill(-1);
    const nextQuery = new Int32Array(Q);
    const qv = new Int32Array(Q);

    for (let q = 0; q < Q; q++) {
        const v = nextInt();
        const r = nextInt();
        qv[q] = v;
        const add = r < maxDepth ? r : maxDepth;
        let lim = depth[v] + add;
        if (lim > maxDepth) lim = maxDepth;
        nextQuery[q] = headQuery[lim];
        headQuery[lim] = q;
    }

    // Float64Array represents every integer up to 2^53 - 1 (~9e15) exactly; max sum is 2e14.
    const segCnt = new Int32Array(2 * N);
    const segSum = new Float64Array(2 * N);
    const segBest = new Int32Array(2 * N);

    const ansCnt = new Int32Array(Q);
    const ansSum = new Float64Array(Q);
    const ansBest = new Int32Array(Q);

    function pickBest(id1, id2) {
        if (id1 === 0) return id2;
        if (id2 === 0) return id1;
        const b1 = backlog[id1];
        const b2 = backlog[id2];
        if (b1 !== b2) return b1 > b2 ? id1 : id2;
        return id1 < id2 ? id1 : id2;
    }

    for (let d = 0; d <= maxDepth; d++) {
        for (let u = headDepth[d]; u !== 0; u = nextDepth[u]) {
            let idx = tin[u] + N;
            segCnt[idx] = 1;
            segSum[idx] = backlog[u];
            segBest[idx] = u;
            while (idx > 1) {
                idx >>= 1;
                const lc = idx << 1;
                const rc = lc | 1;
                segCnt[idx] = segCnt[lc] + segCnt[rc];
                segSum[idx] = segSum[lc] + segSum[rc];
                segBest[idx] = pickBest(segBest[lc], segBest[rc]);
            }
        }

        for (let q = headQuery[d]; q !== -1; q = nextQuery[q]) {
            const v = qv[q];
            let l = tin[v] + N;
            let r = tout[v] + N + 1;
            let c = 0;
            let s = 0;
            let b = 0;
            while (l < r) {
                if (l & 1) {
                    c += segCnt[l];
                    s += segSum[l];
                    b = pickBest(b, segBest[l]);
                    l++;
                }
                if (r & 1) {
                    r--;
                    c += segCnt[r];
                    s += segSum[r];
                    b = pickBest(b, segBest[r]);
                }
                l >>= 1;
                r >>= 1;
            }
            ansCnt[q] = c;
            ansSum[q] = s;
            ansBest[q] = b;
        }
    }

    const out = new Array(Q);
    for (let q = 0; q < Q; q++) {
        out[q] = `buoys=${ansCnt[q]} total=${ansSum[q]} heaviest=${ansBest[q]}`;
    }
    process.stdout.write(out.join('\n') + '\n');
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

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Naive (BFS per Sweep)** | $\mathcal{O}(Q \cdot N)$ | $\mathcal{O}(N)$ | Times out on chains or star trees. |
| **Euler Tour + Merge-Sort Tree** | $\mathcal{O}(N \log N + Q \log^2 N)$ | $\mathcal{O}(N \log N)$ | Extra $\log N$ factor and high heap allocation. |
| **Offline Depth Sweep + Iter. SegTree (Pro)** | **$\mathcal{O}((N + Q)\log N)$** | **$\mathcal{O}(N + Q)$** | **Optimal:** Flat arrays, zero recursion, zero sorting. |

- **Memory Footprint ($N = Q = 200\,000$):** Roughly $15$ flat integer/long arrays of size $N..2N$, using **$\approx 18$ MB** in C/C++ (far below a 256 MB limit).

---

## 10. Edge Cases & Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Non-topological parent IDs** | Building children assuming $p_i < i$ fails if buoy `2` has parent `5`. | CSR adjacency list (`headChild`, `nextSib`) followed by DFS from `1` works for **any** valid rooted tree numbering. |
| **Deep chain ($N = 2 \times 10^5$)** | Recursive DFS crashes with stack overflow (`SIGSEGV` / `RecursionError`). | Explicit stack iterative DFS assigns `tin`, `tout`, and `depth` in $\mathcal{O}(1)$ call stack depth. |
| **32-bit overflow in `total`** | $200\,000 \times 10^9 = 2 \times 10^{14}$ overflows `int32`. | `long` / `long long` (64-bit signed, max $9.22 \times 10^{18}$) and `Float64Array` in JS (exact up to $9 \times 10^{15}$) avoid overflow. |
| **32-bit overflow in `depth[v] + r`** | Large `r = 10^9` could overshoot `maxDepth` or cause out-of-bounds indexing. | Clamping `add = min(r, maxDepth)` keeps `depth[v] + add <= 2 * maxDepth <= 400,000`, then clamped to `maxDepth`. |
| **Zero-backlog ties** | Backlogs are `0`, so initializing `bestVal = 0` would mistakenly treat `0` as "empty". | Empty nodes use **sentinel ID `0`** (`id1 == 0 || id2 == 0`), never sentinel backlog! |
| **Reach `r = 0`** | Must include buoy `v` itself (`buoys=1`), never empty. | Nodes at depth `d` are activated **before** queries with `limit == d` run, so `v` is always active when queried. |

---

## 11. Testing Matrix

| Scenario | Description | Key Verification |
| :--- | :--- | :--- |
| **Sample Testcase 0** | 7-node branching tree, mixed reaches `0..5` | `buoys=3 total=23 heaviest=1`, `buoys=4 total=38 heaviest=7`, `buoys=1 total=9 heaviest=3`, `buoys=2 total=27 heaviest=7` |
| **Sample Testcase 1** | Heavy equal-backlog ties (`6, 6, 6, 3, 6`) | Smaller ID wins ties (`heaviest=1`, `heaviest=2`) |
| **Single-buoy network ($N=1$)** | Root only (`depth=0, r=0` or `r=10^9`) | `idx = 1` bottom-up SegTree boundary handles $N = 1$ with zero out-of-bounds access |
| **Max-depth chain ($N=2 \times 10^5$)** | Linear chain `1 -> 2 -> ... -> 200000`, $w_i = 10^9$ | Verifies zero stack overflow, 64-bit `total = 200000000000000`, sub-second speed |
| **Zero backlogs everywhere** | $w_i = 0$ for all buoys | Sentinel ID `0` properly distinguishes empty range from `0`-backlog buoy `u >= 1` |

---

## 12. Key Takeaways

1. **Euler Tour + Offline Sweepline eliminates 2D trees:** Whenever a static tree query asks for **subtree + depth $\le D$**, sweeping depth from `0` to `maxDepth` lets a plain **1D Segment Tree** over Euler tour positions answer every query in $\mathcal{O}(\log N)$ with $\mathcal{O}(N)$ space.
2. **CSR bucket lists beat sorting:** Grouping nodes and queries by depth into `headDepth[]` / `headQuery[]` linked lists runs in linear $\mathcal{O}(N + Q)$ time without touching a comparator or allocating nested dynamic lists.
3. **Always guard against non-topological labels and deep chains:** Iterative DFS from root `1` makes your tree pipeline immune to both arbitrary node label permutations and $2 \times 10^5$-deep line graphs.
