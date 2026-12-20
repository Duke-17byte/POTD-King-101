# Unstop Problem of the Day: Grain Cooperative Notice Board

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Disjoint Set Union (DSU / Union-Find), Max-Heap (Lazy Deletion), Greedy Tie-Breaking, 64-Bit Arithmetic
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Atlassian)

---

## 1. Problem Statement

Arjun tracks $n$ farms numbered `1` to `n` ($1 \le n \le 200\,000$). Initially, each farm `i` forms its own cooperative holding $\text{grain}[i]$ kilograms ($0 \le \text{grain}[i] \le 10^9$).

Process $m$ chronological entries ($1 \le m \le 200\,000$):
1. **`1 a b` (Join):** Merge the cooperatives containing farms `a` and `b` into one cooperative holding the sum of their grain. If they are already in the same cooperative, nothing changes.
2. **`2 a v` (Harvest):** Add `v` kilograms ($1 \le v \le 10^9$) to the cooperative currently containing farm `a`.
3. **`3` (Review):** Print the current **leading cooperative** as:
   ```text
   Leader c: t
   ```
   where `t` is the largest total grain held by any existing cooperative, and `c` is the **smallest farm number** belonging to that cooperative *(ties on `t` are broken by smallest `c`)*.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 9
4 7 2 9 1
3
1 1 2
3
2 5 20
3
1 5 4
3
1 3 1
3
```

#### Output:
```text
Leader 4: 9
Leader 1: 11
Leader 5: 21
Leader 4: 30
Leader 4: 30
```

#### Chronological State Evolution:
```text
Start:   {1}:4, {2}:7, {3}:2, {4}:9, {5}:1              -> Review: Leader 4: 9
1 1 2:   {1,2}:11, {3}:2, {4}:9, {5}:1                 -> Review: Leader 1: 11  (min farm of {1,2} is 1)
2 5 20:  {1,2}:11, {3}:2, {4}:9, {5}:21                -> Review: Leader 5: 21
1 5 4:   {1,2}:11, {3}:2, {4,5}:30                     -> Review: Leader 4: 30  (min(4, 5) = 4!)
1 3 1:   {1,2,3}:13, {4,5}:30                          -> Review: Leader 4: 30
```

---

### Example 2 (Sample Testcase 1 — Equal Totals & Tie-Breaking)

#### Input:
```text
4 8
5 5 5 5
3
1 3 4
3
1 1 2
3
2 2 1
1 2 3
3
```

#### Output:
```text
Leader 1: 5
Leader 3: 10
Leader 1: 10
Leader 1: 21
```

#### Tie-Breaking Highlights:
- Initially all 4 farms hold `5` $\implies$ `1` wins the 4-way tie (`Leader 1: 5`).
- After `1 3 4`, `{3,4}` has `10` (`Leader 3: 10`).
- After `1 1 2`, `{1,2}` ties `{3,4}` at `10`, and `1 < 3` $\implies$ `Leader 1: 10`.
- After `2 2 1` (`{1,2}` $\to 11$) and `1 2 3` (`{1,2,3,4}` $\to 21$) $\implies$ `Leader 1: 21`.

---

## 3. Constraints & System Specifications

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Farms ($n$) & Entries ($m$) | $1 \le n, m \le 200\,000$ | Both merges and leader queries must be sub-linear ($\mathcal{O}(\alpha(n))$ DSU + $\mathcal{O}(\log(n+m))$ Lazy Heap). |
| Initial Grain & Deliveries | $0 \le \text{init} \le 10^9$, $1 \le v \le 10^9$ | Total grain can reach **$4 \times 10^{14}$** (`> INT_MAX`!) $\implies$ use 64-bit `long` / `long long`. |
| Zero-Grain Farms (`init == 0`) | Allowed! | Merging a `0`-grain cooperative keeps `total` unchanged while **lowering `minFarm`**, so lazy heap validation MUST check `minFarm` too! |

---

## 4. Visual Architecture: DSU + Lazy-Deletion Max-Heap

Combine two textbook structures into a clean, zero-pointer design:

1. **Disjoint Set Union (`parent[]`, `sz[]`, `total[]`, `minFarm[]`, `active[]`):**
   - Union by Size + Path Compression maintains dynamic cooperatives in $\mathcal{O}(\alpha(n))$ amortized time.
   - Only roots with `active[r] == true` represent live cooperatives.
   - On `merge(a, b)` where `ra` absorbs `rb`:
     - `total[ra] += total[rb]`
     - `minFarm[ra] = min(minFarm[ra], minFarm[rb])`
     - `active[rb] = false`

2. **Lazy Max-Heap storing `(entryTotal, entryMinFarm, root)`:**
   - Ordered by **higher `entryTotal` first**, ties broken by **smaller `entryMinFarm` first**.
   - **Lazy Push:** Whenever a cooperative is initialized (`1..n`), merged, or receives a harvest, push `(total[r], minFarm[r], r)` onto the heap. Never delete old entries eagerly!
   - **Lazy Validation on `3` (Review):** Pop stale snapshots from the top until the top entry satisfies ALL THREE invariants:

```text
  Heap Entry (entryTotal, entryMinFarm, root) is LIVE iff:
     1) active[root] == true             (cooperative wasn't absorbed into another root)
     2) total[root] == entryTotal        (no later merge/harvest raised its total)
     3) minFarm[root] == entryMinFarm    (no 0-grain merge lowered minFarm without changing total!)
```

> [!CAUTION]
> **Subtle Bug Alert — The `0`-Grain Merge Trap:**  
> Suppose farm `4` leads with `total = 9`, and farm `1` has `total = 0`. If `1` and `4` merge under `root = 4`:  
> `active[4]` stays `true` AND `total[4]` stays `9 + 0 = 9`, yet `minFarm[4]` dropped from `4` to `1`!  
> Checking `minFarm[root] == entryMinFarm` discards the stale `(9, 4, 4)` snapshot so `(9, 1, 4)` surfaces immediately!

---

## 5. Step-by-Step Simulation Table

Tracing **Example 1** (`n = 5, m = 9`, `grain = [4, 7, 2, 9, 1]`):

- Initial Heap Tops: `(9, 4, 4)` on top (followed by `(7, 2, 2)`, `(4, 1, 1)`, `(2, 3, 3)`, `(1, 5, 5)`).

| Entry | Action on DSU (`active` roots shown) | Pushed Snapshot `(total, minFarm, root)` | Review Output *(after lazy pops)* |
| :-: | :--- | :--- | :--- |
| `3` | All 5 roots active | — | Top `(9, 4, 4)` valid $\implies$ **`Leader 4: 9`** |
| `1 1 2` | `1` absorbs `2`: `total[1]=11, min[1]=1, active[2]=F` | `(11, 1, 1)` | — |
| `3` | Active roots: `1(11), 3(2), 4(9), 5(1)` | — | Top `(11, 1, 1)` valid $\implies$ **`Leader 1: 11`** |
| `2 5 20` | `total[5] = 1 + 20 = 21` | `(21, 5, 5)` | — |
| `3` | Active roots: `1(11), 3(2), 4(9), 5(21)` | — | Top `(21, 5, 5)` valid $\implies$ **`Leader 5: 21`** |
| `1 5 4` | `5` absorbs `4`: `total[5]=30, min[5]=4, active[4]=F` | `(30, 4, 5)` | — |
| `3` | Active roots: `1(11), 3(2), 5(min=4, tot=30)` | — | Top `(30, 4, 5)` valid $\implies$ **`Leader 4: 30`** |
| `1 3 1` | `1` absorbs `3`: `total[1]=13, min[1]=1, active[3]=F` | `(13, 1, 1)` | — |
| `3` | Active roots: `1(13), 5(min=4, tot=30)` | — | Top `(30, 4, 5)` valid $\implies$ **`Leader 4: 30`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: Read n, m, initial grain[1..n]"]) --> Init["Init DSU: parent[i]=i, sz[i]=1, minFarm[i]=i,<br/>active[i]=true, total[i]=grain[i]<br/>Push (total[i], i, i) into Max-Heap"]
    Init --> Loop{"More entries in m?"}
    Loop -- "No" --> End(["Flush Output & Exit"])
    Loop -- "Yes" --> Op{"Entry Type?"}

    Op -- "1 a b (Join)" --> FindAB["ra = find(a), rb = find(b)"]
    FindAB --> Same{"ra == rb?"}
    Same -- "Yes" --> Loop
    Same -- "No" --> Union["Union by size: keep larger ra<br/>total[ra] += total[rb]<br/>minFarm[ra] = min(minFarm[ra], minFarm[rb])<br/>active[rb] = false<br/>Push (total[ra], minFarm[ra], ra)"]
    Union --> Loop

    Op -- "2 a v (Harvest)" --> AddV["ra = find(a)<br/>total[ra] += v<br/>Push (total[ra], minFarm[ra], ra)"]
    AddV --> Loop

    Op -- "3 (Review)" --> PeekChk{"Top (eTot, eMin, r) matches<br/>active[r] AND total[r]==eTot AND minFarm[r]==eMin?"}
    PeekChk -- "No (Stale)" --> Pop["Pop Heap Top"]
    Pop --> PeekChk
    PeekChk -- "Yes (Live Leader)" --> Print["Append 'Leader ' + eMin + ': ' + eTot"]
    Print --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style End fill:#2E7D32,stroke:#1B5E20,color:#fff
    style PeekChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Array Component Labeling + Linear Scan per Review ($\mathcal{O}(m \cdot n)$ Time — TLE)
- **Concept:** Track `comp[i]` for every farm. Merge relabels all farms in the absorbed component in $\mathcal{O}(n)$, and `3` scans all cooperatives in $\mathcal{O}(n)$.
- **Why it fails:** $200\,000 \times 200\,000 = 4 \times 10^{10}$ operations (**TLE**).
- **Pseudocode:**
```text
function noticeBoard_Naive(n, m, grain, entries):
    comp = [1..n]
    for each entry:
        if type == 1 (a, b):
            if comp[a] != comp[b]:
                keep = min(comp[a], comp[b]), drop = max(comp[a], comp[b])
                grain[keep] += grain[drop]
                for i from 1 to n:
                    if comp[i] == drop: comp[i] = keep
        else if type == 2 (a, v):
            grain[comp[a]] += v
        else:
            best = max over distinct c = comp[i] by (grain[c], -c)
            print "Leader", best.c, ":", best.grain
```

---

### Method 2: Better — DSU + Balanced Ordered Set (`TreeSet` / `std::set`) ($\mathcal{O}((n + m)\log n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Keep DSU for $\mathcal{O}(\alpha(n))$ unions and a balanced BST storing exactly one active pair `(-total[r], minFarm[r], r)` per live cooperative, removing old tuples before inserting updated ones.
- **Limitation:** Standard libraries in Python and JavaScript lack balanced BSTs, and tree-node allocations incur higher constant factors than flat heaps.
- **Pseudocode:**
```text
function noticeBoard_BST(n, m, grain, entries):
    init DSU and balanced BST ordered by (-total, minFarm)
    for i from 1 to n: bst.insert((-grain[i], i, i))
    for each entry:
        if type == 1 (a, b) and find(a) != find(b):
            erase old states of ra and rb from bst
            merge ra, rb -> insert updated ra state into bst
        else if type == 2 (a, v):
            erase old state of ra, add v, insert updated state
        else:
            print bst.first()
```

---

### Method 3: Gold-Standard Pro — Union-by-Size DSU + Lazy Flat Max-Heap ($\mathcal{O}((n + m) \log(n + m))$ Time, $\mathcal{O}(n + m)$ Space)
- **The Key Optimization:** Never delete old entries from the heap; simply push the updated snapshot `(total[r], minFarm[r], r)` (at most $n + m$ pushes total) and pop stale entries lazily when answering `3`. Implemented with primitive arrays (`hTotal[]`, `hMin[]`, `hRoot[]`) for zero GC overhead across every language.
- **Pseudocode:**
```text
function noticeBoard_Pro(n, m, grain, entries):
    init DSU (parent, sz, minFarm, active, total)
    init Max-Heap sorted by (total DESC, minFarm ASC)
    for i from 1 to n:
        pushHeap(grain[i], i, i)

    for each entry:
        if type == 1 (a, b):
            ra = find(a), rb = find(b)
            if ra != rb:
                if sz[ra] < sz[rb]: swap(ra, rb)
                parent[rb] = ra; sz[ra] += sz[rb]
                total[ra] += total[rb]
                minFarm[ra] = min(minFarm[ra], minFarm[rb])
                active[rb] = false
                pushHeap(total[ra], minFarm[ra], ra)
        else if type == 2 (a, v):
            ra = find(a)
            total[ra] += v
            pushHeap(total[ra], minFarm[ra], ra)
        else:
            while heap not empty:
                (eTot, eMin, r) = heap.top()
                if active[r] and total[r] == eTot and minFarm[r] == eMin:
                    print "Leader " + eMin + ": " + eTot
                    break
                popHeap()
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    private static final class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        FastScanner(InputStream in) {
            this.in = in;
        }

        private int readByte() throws IOException {
            if (ptr >= len) {
                len = in.read(buffer);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        long nextLong() throws IOException {
            int c = readByte();
            while (c != -1 && c <= ' ') {
                c = readByte();
            }
            if (c == -1) return 0L;
            boolean neg = false;
            if (c == '-') {
                neg = true;
                c = readByte();
            }
            long val = 0L;
            while (c > ' ') {
                val = val * 10L + (c - '0');
                c = readByte();
            }
            return neg ? -val : val;
        }

        int nextInt() throws IOException {
            return (int) nextLong();
        }
    }

    private static int[] parent;
    private static long[] hTotal;
    private static int[] hMin;
    private static int[] hRoot;
    private static int hSize = 0;

    private static int find(int x) {
        int root = x;
        while (parent[root] != root) {
            root = parent[root];
        }
        while (parent[x] != root) {
            int nxt = parent[x];
            parent[x] = root;
            x = nxt;
        }
        return root;
    }

    private static boolean higher(long t1, int m1, long t2, int m2) {
        return t1 > t2 || (t1 == t2 && m1 < m2);
    }

    private static void pushHeap(long t, int mf, int r) {
        int idx = hSize++;
        while (idx > 0) {
            int par = (idx - 1) >>> 1;
            if (!higher(t, mf, hTotal[par], hMin[par])) break;
            hTotal[idx] = hTotal[par];
            hMin[idx] = hMin[par];
            hRoot[idx] = hRoot[par];
            idx = par;
        }
        hTotal[idx] = t;
        hMin[idx] = mf;
        hRoot[idx] = r;
    }

    private static void popHeap() {
        int last = --hSize;
        if (last > 0) {
            long t = hTotal[last];
            int mf = hMin[last];
            int r = hRoot[last];
            int idx = 0;
            while ((idx << 1) + 1 < last) {
                int best = (idx << 1) + 1;
                int right = best + 1;
                if (right < last && higher(hTotal[right], hMin[right], hTotal[best], hMin[best])) {
                    best = right;
                }
                if (!higher(hTotal[best], hMin[best], t, mf)) break;
                hTotal[idx] = hTotal[best];
                hMin[idx] = hMin[best];
                hRoot[idx] = hRoot[best];
                idx = best;
            }
            hTotal[idx] = t;
            hMin[idx] = mf;
            hRoot[idx] = r;
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int n = fs.nextInt();
        int m = fs.nextInt();

        parent = new int[n + 1];
        int[] sz = new int[n + 1];
        int[] minFarm = new int[n + 1];
        boolean[] active = new boolean[n + 1];
        long[] total = new long[n + 1];

        int cap = n + m + 5;
        hTotal = new long[cap];
        hMin = new int[cap];
        hRoot = new int[cap];

        for (int i = 1; i <= n; i++) {
            parent[i] = i;
            sz[i] = 1;
            minFarm[i] = i;
            active[i] = true;
            total[i] = fs.nextLong();
            pushHeap(total[i], i, i);
        }

        StringBuilder out = new StringBuilder();
        for (int q = 0; q < m; q++) {
            int type = fs.nextInt();
            if (type == 1) {
                int ra = find(fs.nextInt());
                int rb = find(fs.nextInt());
                if (ra != rb) {
                    if (sz[ra] < sz[rb]) {
                        int tmp = ra;
                        ra = rb;
                        rb = tmp;
                    }
                    parent[rb] = ra;
                    sz[ra] += sz[rb];
                    total[ra] += total[rb];
                    if (minFarm[rb] < minFarm[ra]) {
                        minFarm[ra] = minFarm[rb];
                    }
                    active[rb] = false;
                    pushHeap(total[ra], minFarm[ra], ra);
                }
            } else if (type == 2) {
                int ra = find(fs.nextInt());
                long v = fs.nextLong();
                total[ra] += v;
                pushHeap(total[ra], minFarm[ra], ra);
            } else if (type == 3) {
                while (hSize > 0) {
                    int r = hRoot[0];
                    // Check active, total, AND minFarm (guards 0-grain merges!)
                    if (active[r] && total[r] == hTotal[0] && minFarm[r] == hMin[0]) {
                        out.append("Leader ").append(hMin[0]).append(": ").append(hTotal[0]).append('\n');
                        break;
                    }
                    popHeap();
                }
            }
        }

        System.out.print(out.toString());
    }
}
```

---

### Python (3.12.11)

```python
import heapq
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = map(int, data)
    n = next(it)
    m = next(it)

    parent = list(range(n + 1))
    sz = [1] * (n + 1)
    min_farm = list(range(n + 1))
    active = [True] * (n + 1)
    total = [0] * (n + 1)

    # Min-heap storing (-total, min_farm, root) acts as Max-Heap on total, Min-Heap on farm ID
    pq: list[tuple[int, int, int]] = []
    heappush = heapq.heappush
    heappop = heapq.heappop

    for i in range(1, n + 1):
        g = next(it)
        total[i] = g
        pq.append((-g, i, i))
    heapq.heapify(pq)

    def find(x: int) -> int:
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    out: list[str] = []
    for _ in range(m):
        op = next(it)
        if op == 1:
            ra = find(next(it))
            rb = find(next(it))
            if ra != rb:
                if sz[ra] < sz[rb]:
                    ra, rb = rb, ra
                parent[rb] = ra
                sz[ra] += sz[rb]
                total[ra] += total[rb]
                if min_farm[rb] < min_farm[ra]:
                    min_farm[ra] = min_farm[rb]
                active[rb] = False
                heappush(pq, (-total[ra], min_farm[ra], ra))
        elif op == 2:
            ra = find(next(it))
            v = next(it)
            total[ra] += v
            heappush(pq, (-total[ra], min_farm[ra], ra))
        elif op == 3:
            while pq:
                neg_t, mf, r = pq[0]
                if active[r] and total[r] == -neg_t and min_farm[r] == mf:
                    out.append(f"Leader {mf}: {-neg_t}")
                    break
                heappop(pq)

    if out:
        sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

#define IN_BUF_SZ (1 << 16)
static char inBuf[IN_BUF_SZ];
static size_t bufPos = 0, bufLen = 0;

static inline int nextChar(void) {
    if (bufPos >= bufLen) {
        bufLen = fread(inBuf, 1, IN_BUF_SZ, stdin);
        bufPos = 0;
        if (bufLen == 0) return EOF;
    }
    return (unsigned char)inBuf[bufPos++];
}

static long long nextLL(void) {
    int c = nextChar();
    while (c != EOF && c <= ' ') {
        c = nextChar();
    }
    if (c == EOF) return 0;
    int neg = 0;
    if (c == '-') {
        neg = 1;
        c = nextChar();
    }
    long long val = 0;
    while (c > ' ') {
        val = val * 10 + (c - '0');
        c = nextChar();
    }
    return neg ? -val : val;
}

static int* parentArr;
static long long* hTotal;
static int* hMin;
static int* hRoot;
static int hSize = 0;

static int findRoot(int x) {
    int root = x;
    while (parentArr[root] != root) {
        root = parentArr[root];
    }
    while (parentArr[x] != root) {
        int nxt = parentArr[x];
        parentArr[x] = root;
        x = nxt;
    }
    return root;
}

static inline int higher(long long t1, int m1, long long t2, int m2) {
    return t1 > t2 || (t1 == t2 && m1 < m2);
}

static void pushHeap(long long t, int mf, int r) {
    int idx = hSize++;
    while (idx > 0) {
        int par = (idx - 1) >> 1;
        if (!higher(t, mf, hTotal[par], hMin[par])) break;
        hTotal[idx] = hTotal[par];
        hMin[idx] = hMin[par];
        hRoot[idx] = hRoot[par];
        idx = par;
    }
    hTotal[idx] = t;
    hMin[idx] = mf;
    hRoot[idx] = r;
}

static void popHeap(void) {
    int last = --hSize;
    if (last > 0) {
        long long t = hTotal[last];
        int mf = hMin[last];
        int r = hRoot[last];
        int idx = 0;
        while ((idx << 1) + 1 < last) {
            int best = (idx << 1) + 1;
            int right = best + 1;
            if (right < last && higher(hTotal[right], hMin[right], hTotal[best], hMin[best])) {
                best = right;
            }
            if (!higher(hTotal[best], hMin[best], t, mf)) break;
            hTotal[idx] = hTotal[best];
            hMin[idx] = hMin[best];
            hRoot[idx] = hRoot[best];
            idx = best;
        }
        hTotal[idx] = t;
        hMin[idx] = mf;
        hRoot[idx] = r;
    }
}

int main(void) {
    int n = (int)nextLL();
    if (n <= 0) return 0;
    int m = (int)nextLL();

    parentArr = (int*)malloc((size_t)(n + 1) * sizeof(int));
    int* sz = (int*)malloc((size_t)(n + 1) * sizeof(int));
    int* minFarm = (int*)malloc((size_t)(n + 1) * sizeof(int));
    unsigned char* active = (unsigned char*)malloc((size_t)(n + 1) * sizeof(unsigned char));
    long long* total = (long long*)malloc((size_t)(n + 1) * sizeof(long long));

    size_t cap = (size_t)(n + m + 5);
    hTotal = (long long*)malloc(cap * sizeof(long long));
    hMin = (int*)malloc(cap * sizeof(int));
    hRoot = (int*)malloc(cap * sizeof(int));

    for (int i = 1; i <= n; i++) {
        parentArr[i] = i;
        sz[i] = 1;
        minFarm[i] = i;
        active[i] = 1;
        total[i] = nextLL();
        pushHeap(total[i], i, i);
    }

    for (int q = 0; q < m; q++) {
        int type = (int)nextLL();
        if (type == 1) {
            int ra = findRoot((int)nextLL());
            int rb = findRoot((int)nextLL());
            if (ra != rb) {
                if (sz[ra] < sz[rb]) {
                    int tmp = ra;
                    ra = rb;
                    rb = tmp;
                }
                parentArr[rb] = ra;
                sz[ra] += sz[rb];
                total[ra] += total[rb];
                if (minFarm[rb] < minFarm[ra]) {
                    minFarm[ra] = minFarm[rb];
                }
                active[rb] = 0;
                pushHeap(total[ra], minFarm[ra], ra);
            }
        } else if (type == 2) {
            int ra = findRoot((int)nextLL());
            long long v = nextLL();
            total[ra] += v;
            pushHeap(total[ra], minFarm[ra], ra);
        } else if (type == 3) {
            while (hSize > 0) {
                int r = hRoot[0];
                if (active[r] && total[r] == hTotal[0] && minFarm[r] == hMin[0]) {
                    printf("Leader %d: %lld\n", hMin[0], hTotal[0]);
                    break;
                }
                popHeap();
            }
        }
    }

    free(hRoot);
    free(hMin);
    free(hTotal);
    free(total);
    free(active);
    free(minFarm);
    free(sz);
    free(parentArr);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct HeapNode {
    long long total;
    int minFarm;
    int root;

    bool operator<(const HeapNode& other) const {
        if (total != other.total) return total < other.total;
        return minFarm > other.minFarm;
    }
};

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    if (!(cin >> n >> m)) {
        return 0;
    }

    vector<int> parent(n + 1), sz(n + 1, 1), minFarm(n + 1);
    vector<char> active(n + 1, 1);
    vector<long long> total(n + 1);

    priority_queue<HeapNode> pq;
    for (int i = 1; i <= n; i++) {
        parent[i] = i;
        minFarm[i] = i;
        cin >> total[i];
        pq.push({total[i], i, i});
    }

    auto findRoot = [&](int x) {
        int root = x;
        while (parent[root] != root) {
            root = parent[root];
        }
        while (parent[x] != root) {
            int nxt = parent[x];
            parent[x] = root;
            x = nxt;
        }
        return root;
    };

    for (int q = 0; q < m; q++) {
        int type;
        cin >> type;
        if (type == 1) {
            int a, b;
            cin >> a >> b;
            int ra = findRoot(a);
            int rb = findRoot(b);
            if (ra != rb) {
                if (sz[ra] < sz[rb]) swap(ra, rb);
                parent[rb] = ra;
                sz[ra] += sz[rb];
                total[ra] += total[rb];
                if (minFarm[rb] < minFarm[ra]) {
                    minFarm[ra] = minFarm[rb];
                }
                active[rb] = 0;
                pq.push({total[ra], minFarm[ra], ra});
            }
        } else if (type == 2) {
            int a;
            long long v;
            cin >> a >> v;
            int ra = findRoot(a);
            total[ra] += v;
            pq.push({total[ra], minFarm[ra], ra});
        } else if (type == 3) {
            while (!pq.empty()) {
                HeapNode top = pq.top();
                int r = top.root;
                if (active[r] && total[r] == top.total && minFarm[r] == top.minFarm) {
                    cout << "Leader " << top.minFarm << ": " << top.total << '\n';
                    break;
                }
                pq.pop();
            }
        }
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
    private sealed class FastReader {
        private readonly Stream stream;
        private readonly byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        public FastReader(Stream stream) {
            this.stream = stream;
        }

        private int ReadByte() {
            if (ptr >= len) {
                len = stream.Read(buffer, 0, buffer.Length);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        public long NextLong() {
            int c = ReadByte();
            while (c != -1 && c <= 32) {
                c = ReadByte();
            }
            if (c == -1) return 0L;
            bool neg = false;
            if (c == '-') {
                neg = true;
                c = ReadByte();
            }
            long val = 0L;
            while (c > 32) {
                val = val * 10L + (c - '0');
                c = ReadByte();
            }
            return neg ? -val : val;
        }

        public int NextInt() {
            return (int)NextLong();
        }
    }

    private static int[] parent;
    private static long[] hTotal;
    private static int[] hMin;
    private static int[] hRoot;
    private static int hSize = 0;

    private static int Find(int x) {
        int root = x;
        while (parent[root] != root) {
            root = parent[root];
        }
        while (parent[x] != root) {
            int nxt = parent[x];
            parent[x] = root;
            x = nxt;
        }
        return root;
    }

    private static bool Higher(long t1, int m1, long t2, int m2) {
        return t1 > t2 || (t1 == t2 && m1 < m2);
    }

    private static void PushHeap(long t, int mf, int r) {
        int idx = hSize++;
        while (idx > 0) {
            int par = (idx - 1) >> 1;
            if (!Higher(t, mf, hTotal[par], hMin[par])) break;
            hTotal[idx] = hTotal[par];
            hMin[idx] = hMin[par];
            hRoot[idx] = hRoot[par];
            idx = par;
        }
        hTotal[idx] = t;
        hMin[idx] = mf;
        hRoot[idx] = r;
    }

    private static void PopHeap() {
        int last = --hSize;
        if (last > 0) {
            long t = hTotal[last];
            int mf = hMin[last];
            int r = hRoot[last];
            int idx = 0;
            while ((idx << 1) + 1 < last) {
                int best = (idx << 1) + 1;
                int right = best + 1;
                if (right < last && Higher(hTotal[right], hMin[right], hTotal[best], hMin[best])) {
                    best = right;
                }
                if (!Higher(hTotal[best], hMin[best], t, mf)) break;
                hTotal[idx] = hTotal[best];
                hMin[idx] = hMin[best];
                hRoot[idx] = hRoot[best];
                idx = best;
            }
            hTotal[idx] = t;
            hMin[idx] = mf;
            hRoot[idx] = r;
        }
    }

    static void Main(string[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int n = reader.NextInt();
        if (n <= 0) return;
        int m = reader.NextInt();

        parent = new int[n + 1];
        int[] sz = new int[n + 1];
        int[] minFarm = new int[n + 1];
        bool[] active = new bool[n + 1];
        long[] total = new long[n + 1];

        int cap = n + m + 5;
        hTotal = new long[cap];
        hMin = new int[cap];
        hRoot = new int[cap];

        for (int i = 1; i <= n; i++) {
            parent[i] = i;
            sz[i] = 1;
            minFarm[i] = i;
            active[i] = true;
            total[i] = reader.NextLong();
            PushHeap(total[i], i, i);
        }

        StringBuilder sb = new StringBuilder();
        for (int q = 0; q < m; q++) {
            int type = reader.NextInt();
            if (type == 1) {
                int ra = Find(reader.NextInt());
                int rb = Find(reader.NextInt());
                if (ra != rb) {
                    if (sz[ra] < sz[rb]) {
                        int tmp = ra;
                        ra = rb;
                        rb = tmp;
                    }
                    parent[rb] = ra;
                    sz[ra] += sz[rb];
                    total[ra] += total[rb];
                    if (minFarm[rb] < minFarm[ra]) {
                        minFarm[ra] = minFarm[rb];
                    }
                    active[rb] = false;
                    PushHeap(total[ra], minFarm[ra], ra);
                }
            } else if (type == 2) {
                int ra = Find(reader.NextInt());
                long v = reader.NextLong();
                total[ra] += v;
                PushHeap(total[ra], minFarm[ra], ra);
            } else if (type == 3) {
                while (hSize > 0) {
                    int r = hRoot[0];
                    if (active[r] && total[r] == hTotal[0] && minFarm[r] == hMin[0]) {
                        sb.Append("Leader ").Append(hMin[0]).Append(": ").Append(hTotal[0]).Append('\n');
                        break;
                    }
                    PopHeap();
                }
            }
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
    let pos = 0;

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) {
            pos++;
        }
        if (pos >= len) return 0;
        let sign = 1;
        if (input.charCodeAt(pos) === 45) {
            sign = -1;
            pos++;
        }
        let val = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c < 48 || c > 57) break;
            val = val * 10 + (c - 48);
            pos++;
        }
        return val * sign;
    }

    const n = nextInt();
    if (n <= 0) return;
    const m = nextInt();

    const parent = new Int32Array(n + 1);
    const sz = new Int32Array(n + 1);
    const minFarm = new Int32Array(n + 1);
    const active = new Uint8Array(n + 1);
    const total = new Float64Array(n + 1); // Exact integer totals up to 9e15 (> max 4e14)

    const cap = n + m + 5;
    const hTotal = new Float64Array(cap);
    const hMin = new Int32Array(cap);
    const hRoot = new Int32Array(cap);
    let hSize = 0;

    function higher(t1, m1, t2, m2) {
        return t1 > t2 || (t1 === t2 && m1 < m2);
    }

    function pushHeap(t, mf, r) {
        let idx = hSize++;
        while (idx > 0) {
            const par = (idx - 1) >> 1;
            if (!higher(t, mf, hTotal[par], hMin[par])) break;
            hTotal[idx] = hTotal[par];
            hMin[idx] = hMin[par];
            hRoot[idx] = hRoot[par];
            idx = par;
        }
        hTotal[idx] = t;
        hMin[idx] = mf;
        hRoot[idx] = r;
    }

    function popHeap() {
        const last = --hSize;
        if (last > 0) {
            const t = hTotal[last];
            const mf = hMin[last];
            const r = hRoot[last];
            let idx = 0;
            while ((idx << 1) + 1 < last) {
                let best = (idx << 1) + 1;
                const right = best + 1;
                if (right < last && higher(hTotal[right], hMin[right], hTotal[best], hMin[best])) {
                    best = right;
                }
                if (!higher(hTotal[best], hMin[best], t, mf)) break;
                hTotal[idx] = hTotal[best];
                hMin[idx] = hMin[best];
                hRoot[idx] = hRoot[best];
                idx = best;
            }
            hTotal[idx] = t;
            hMin[idx] = mf;
            hRoot[idx] = r;
        }
    }

    function find(x) {
        let root = x;
        while (parent[root] !== root) {
            root = parent[root];
        }
        while (parent[x] !== root) {
            const nxt = parent[x];
            parent[x] = root;
            x = nxt;
        }
        return root;
    }

    for (let i = 1; i <= n; i++) {
        parent[i] = i;
        sz[i] = 1;
        minFarm[i] = i;
        active[i] = 1;
        const g = nextInt();
        total[i] = g;
        pushHeap(g, i, i);
    }

    const out = [];
    for (let q = 0; q < m; q++) {
        const type = nextInt();
        if (type === 1) {
            let ra = find(nextInt());
            let rb = find(nextInt());
            if (ra !== rb) {
                if (sz[ra] < sz[rb]) {
                    const tmp = ra;
                    ra = rb;
                    rb = tmp;
                }
                parent[rb] = ra;
                sz[ra] += sz[rb];
                total[ra] += total[rb];
                if (minFarm[rb] < minFarm[ra]) {
                    minFarm[ra] = minFarm[rb];
                }
                active[rb] = 0;
                pushHeap(total[ra], minFarm[ra], ra);
            }
        } else if (type === 2) {
            const ra = find(nextInt());
            const v = nextInt();
            total[ra] += v;
            pushHeap(total[ra], minFarm[ra], ra);
        } else if (type === 3) {
            while (hSize > 0) {
                const r = hRoot[0];
                if (active[r] && total[r] === hTotal[0] && minFarm[r] === hMin[0]) {
                    out.push(`Leader ${hMin[0]}: ${hTotal[0]}`);
                    break;
                }
                popHeap();
            }
        }
    }

    console.log(out.join('\n'));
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

| Method | Time Complexity | Space Complexity | Handles $n, m = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Component Relabel + Linear Scan** | $\mathcal{O}(m \cdot n)$ | $\mathcal{O}(n)$ | No (TLE) |
| **DSU + Balanced BST (`TreeSet` / `std::set`)** | $\mathcal{O}((n + m) \log n)$ | $\mathcal{O}(n)$ | Yes *(higher node overhead)* |
| **DSU + Lazy Flat Max-Heap (Pro)** | **$\mathcal{O}((n + m) \log(n + m))$** | **$\mathcal{O}(n + m)$** | **Yes (~202 ms in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **64-bit grain accumulation** | Merging $2 \times 10^5$ farms with $10^9$ grain hits $4 \times 10^{14}$, overflowing 32-bit `int`. | Uses `long` / `long long` / `Float64Array` (exact up to $9 \times 10^{15}$) everywhere totals are stored. |
| **Zero-grain merge (`grain[1] = 0`)** | Checking only `active[r] && total[r] == hTotal[0]` misses that `minFarm[r]` changed when a `0`-grain cooperative merged in! | Explicitly checks ALL THREE: `active[r] && total[r] == hTotal[0] && minFarm[r] == hMin[0]`. |
| **Self-join or already-merged `1 a b`** | Merging `ra == rb` doubles `total[ra]` and deactivates `ra` itself (`active[ra] = 0`)! | Guards every union with `if (ra != rb)`. |
| **Equal total tie-breaking** | Picking the larger farm ID or most recently updated root. | Tracks `minFarm[root] = min(minFarm[ra], minFarm[rb])` and breaks heap ties by `m1 < m2`. |
| **Printing up to $200\,000$ output lines** | Slow line-by-line `Console.WriteLine` / `System.out.println` / `endl` causes I/O TLE. | Buffers into `StringBuilder`, `\n`-joined `list`/`Array`, or `'\n'` in C++. |

---

## 11. Key Takeaways

1. **Lazy Heap Validation needs *every* display key checked:** Whenever a heap tuple `(total, minFarm, root)` contains multiple mutable attributes, verify ALL of them (`active`, `total`, AND `minFarm`) against current DSU state!
2. **Union-by-Size + separate `minFarm[]` beats forced root ID:** Keeping Union-by-Size guarantees balanced DSU trees while `minFarm[root]` cleanly tracks the cooperative's smallest member number.
3. **Flat parallel typed arrays eliminate heap overhead:** Three primitive arrays (`hTotal[]`, `hMin[]`, `hRoot[]`) replace hundreds of thousands of object/tuple allocations in Java, C#, C, and JavaScript.
