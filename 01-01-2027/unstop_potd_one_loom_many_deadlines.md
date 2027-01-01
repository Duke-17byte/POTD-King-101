# Unstop Problem of the Day: One Loom, Many Deadlines

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Matroid Greedy, Hall's Marriage Theorem, Lazy Segment Tree, Segment Tree + Heaps, Online Scheduling
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

Arjun operates a single handloom completing at most **1 order per day** (days `1, 2, 3, ...`). Orders arrive **online** one by one ($1 \le n \le 200\,000$). Each order `i` has:
- a **deadline** $d_i$ ($1 \le d_i \le 10^9$), and
- a **payment** $p_i$ ($1 \le p_i \le 10^9$).

After **each** arrival $i = 1 \dots n$, Arjun asks: *"If I could choose **any** subset of orders seen among `{1 .. i}` and schedule each on a distinct day $\le$ its deadline, what is the **maximum total payment**?"*
- Note that previously skipped orders could conceptually be reconsidered, and previously accepted orders can be swapped out (so this is an **online prefix-optimum** sequence, **not** irrevocable scheduling!).
- Because only $n$ orders exist in total, any deadline $d_i > n$ behaves identically to $n$: clamp $d_i = \min(d_i, n)$.

Print $n + 1$ lines:
- Lines `1 .. n`: maximum total payment achievable from the first `i` orders (in 64-bit integer headroom, up to $2 \times 10^{14}$).
- Final line: `(number of orders in an optimal plan for all n orders) (minimum payment among them)`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6
3 3 3 1 5 2
10 10 10 8 12 10
```

#### Output:
```text
10
20
30
30
42
42
4 10
```

#### Explanation:
- Orders `1..3` (`d=3, p=10`) fill days `1..3` $\implies$ `10, 20, 30`.
- Order `4` (`d=1, p=8`): days `1..3` are full (`avail[3] == 0`), cheapest job in `[1..3]` pays `10 > 8`, so declined $\implies$ `30`.
- Order `5` (`d=5, p=12`): fits on day `4` or `5` $\implies$ `42`.
- Order `6` (`d=2, p=10`): tight at `t* = 3`, min payment in `[1..3]` is `10 == 10` $\implies$ `42`.
- Final set `{10, 10, 10, 12}` has **`4`** orders, smallest payment **`10`**.

---

### Example 2 (Sample Testcase 1 — Why Naive Global Min-Heap Fails!)

#### Input:
```text
6
2 2 1 3 2 1000000000
30 20 50 10 40 5
```

#### Output:
```text
30
50
80
90
100
105
4 5
```

#### Why You CANNOT Just Drop the Global Minimum Payment:
```text
  After Order 4: accepted = { (d=1, p=50), (d=2, p=30), (d=3, p=10) } -> total = 90.
  Order 5 arrives: (d=2, p=40).
    - Global minimum payment is 10 (at d=3), BUT dropping 10 only frees day 3!
    - Order 5 MUST finish by day 2, and days [1..2] are full with {50@d=1, 30@d=2}!
    - The tight bottleneck >= d=2 is t* = 2 -> we can ONLY swap out a job with d_j <= 2!
    - Minimum payment among jobs with d_j <= 2 is 30 -> drop 30, accept 40!
    - New set: {50@d=1, 40@d=2, 10@d=3} -> total = 90 + (40 - 30) = 100!
```

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Total orders $n$ | $1 \le n \le 200\,000$ | Running static EDF from scratch after each arrival ($\mathcal{O}(n^2 \log n)$) **TLEs**. Need $\mathcal{O}(\log n)$ per arrival. |
| Deadlines $d_i$ | $1 \le d_i \le 10^9$ | Clamp $d_i = \min(d_i, n)$ immediately so all Segment Tree indices stay within `[1 .. n]`. |
| Payments $p_i$ | $1 \le p_i \le 10^9$ | Total payment can reach $200{,}000 \times 10^9 = 2 \times 10^{14}$. **Store `totalPay` in 64-bit integer (`long` / `long long`).** |

---

## 4. Visual Architecture: Hall's Condition + Matroid Circuit Swap

### 1. Hall's Feasibility Condition on `[1 .. n]`
A set $S$ of unit-day orders is schedulable within their deadlines **if and only if** for every day prefix $t \in [1 .. n]$:
$$\text{avail}[t] := t - \big|\{j \in S : d_j \le t\}\big| \ge 0$$
Think of `avail[t]` as the **remaining slack slots** in `[1 .. t]`. Initially `avail[t] = t` for all $t \in [1 .. n]$.

### 2. Why Previously Dropped Orders Never Return (Transversal Matroid)
Because feasible job sets form a **Transversal Matroid**, the incremental optimal basis for `{1 .. i}` is **always** obtained from the optimal basis $S^*$ of `{1 .. i - 1}` plus at most one exchange with the new order $e = (d, p)$:

- **Case A (`min_{t in [d..n]} avail[t] >= 1`):**  
  Accepting $e$ subtracts `1` from `avail[d .. n]`, keeping every `avail[t] >= 0`. **Accept $e$ directly!** (`accepted++`, `totalPay += p`, `rangeAdd(d, n, -1)`).

- **Case B (`min_{t in [d..n]} avail[t] == 0`):**  
  Let **$t^* \ge d$ be the smallest (leftmost) index where `avail[t*] == 0`**.
  - Any job $j \in S^*$ with $d_j > t^*$ **cannot** rescue day $t^*$ (`avail[t*]` would drop to `-1`).
  - Conversely, dropping **any** job $j \in S^*$ with $d_j \le t^*$ keeps `[1 .. n]` feasible! Why? Because every $t \in [d .. t^* - 1]$ strictly preceded $t^*$ and therefore had `avail[t] >= 1` before the swap!
  - Thus the unique matroid circuit is `{e} ∪ {j in S* : d_j <= t*}`! Find the minimum-payment job `(minP, minD)` in `[1 .. t*]`:
    - If `p > minP`: **Swap!** Drop `(minP, minD)`, add `(p, d)`, adjust `avail` by `+1` on `[minD .. d - 1]` (if `minD < d`) or `-1` on `[d .. minD - 1]` (if `d < minD`).

```text
  Arrival e = (d, p)
        │
        ▼
  Lazy SegTree #1: findFirstZero(d .. n)
        ├── Not found (all avail[d..n] >= 1)
        │     ──► Accept e!  totalPay += p, avail[d..n] -= 1
        │
        └── Found smallest t* >= d with avail[t*] == 0
              ──► SegTree #2: queryMinPay(1 .. t*) -> (minP, minD)
                    ├── p <= minP : Decline e!
                    └── p >  minP : Swap! totalPay += (p - minP),
                                    replace minP@minD with p@d,
                                    shift avail between minD and d!
```

---

## 5. Flowchart of Optimal $\mathcal{O}(n \log n)$ Solution

```mermaid
flowchart TD
    Start(["Start: Build Lazy SegTree avail[t]=t and MinPay SegTree=INF over 1..n"]) --> Loop{"For i = 1 to n"}
    Loop -- "Done" --> Final["Query global minPay(1..n); Print 'accepted globalMinPay'"] --> End(["Finish"])
    Loop -- "Next (d_i, p_i)" --> Clamp["d = min(d_i, n); tStar = findFirstZero(d .. n)"]
    Clamp --> CanFit{"tStar == -1?"}
    CanFit -- "Yes" --> Acc["accepted++; totalPay += p; push p to heap[d]; updateMinPay(d); rangeAdd(d, n, -1)"] --> Emit["Print totalPay"] --> Loop
    CanFit -- "No" --> QMin["(minP, minD) = queryMinPay(1 .. tStar)"]
    QMin --> Worth{"p > minP?"}
    Worth -- "No" --> Emit
    Worth -- "Yes" --> Swap["totalPay += p - minP; pop heap[minD]; push p to heap[d]; update both in MinPay SegTree; adjust avail between minD & d"] --> Emit

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Acc fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Swap fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Final fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Sample Testcase 1)

`n = 6`, clamped deadlines `[2, 2, 1, 3, 2, 6]`, payments `[30, 20, 50, 10, 40, 5]`:

| Arrival | `(d, p)` | `tStar = findFirstZero(d..n)` | `[1..tStar]` Min `(minP, minD)` | Action | `avail[1..6]` After | Output |
| :-: | :-: | :-: | :-: | :--- | :--- | :-: |
| Init | — | — | — | — | `[1, 2, 3, 4, 5, 6]` | — |
| 1 | `(2, 30)` | `-1` | — | Accept `30@2` | `[1, 1, 2, 3, 4, 5]` | **`30`** |
| 2 | `(2, 20)` | `-1` | — | Accept `20@2` | `[1, 0, 1, 2, 3, 4]` | **`50`** |
| 3 | `(1, 50)` | `2` | `(20, 2)` | Swap (`50 > 20`): `d=1 < minD=2`, `-1` on `[1..1]` | `[0, 0, 1, 2, 3, 4]` | **`80`** |
| 4 | `(3, 10)` | `-1` | — | Accept `10@3` | `[0, 0, 0, 1, 2, 3]` | **`90`** |
| 5 | `(2, 40)` | `2` | `(30, 2)` | Swap (`40 > 30`): `d == minD` | `[0, 0, 0, 1, 2, 3]` | **`100`** |
| 6 | `(6, 5)` | `-1` | — | Accept `5@6` | `[0, 0, 0, 1, 2, 2]` | **`105`** |

Final query over `[1..6]`: `accepted = 4`, `minPay = 5` $\implies$ **`4 5`**.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Re-Run Static EDF Scheduler After Every Arrival ($\mathcal{O}(n^2 \log n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** On arrival `i`, copy orders `1..i`, sort by deadline ascending, and greedily maintain a min-heap of accepted payments dropping the cheapest whenever `heap.size() > d`.
- **Why it fails:** Costs $\mathcal{O}(n^2 \log n) \approx 7 \times 10^{11}$ ops at $n = 200{,}000$ (**TLE**).
- **Pseudocode:**
```text
function solve_Naive(n, d, p):
    for i from 1 to n:
        jobs = sorted([(min(d[j], n), p[j]) for j in 0..i-1])
        heap = MinHeap()
        sum = 0
        for (dj, pj) in jobs:
            heap.push(pj); sum += pj
            if len(heap) > dj: sum -= heap.pop()
        print(sum)
```

---

### Method 2: Better — Linear Scan Over Slack Array `avail[1..n]` ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Apply the Matroid Circuit theorem directly on flat arrays `avail[1..n]` and `heaps[1..n]` without rebuilding from scratch.
- **Why it still TLEs:** Finding `tStar`, scanning `[1..tStar]`, and shifting `avail[d..n]` take $\mathcal{O}(n)$ per arrival $\implies \mathcal{O}(n^2)$ (**TLE** for $n = 200{,}000$).

---

### Method 3: Pro — Dual Segment Trees (`avail` Lazy SegTree + `minPay` SegTree) + Per-Deadline Heaps ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Perform `findFirstZero(d)`, `rangeAdd`, `queryMinPay(1, tStar)`, and per-deadline heap push/pop all in **$\mathcal{O}(\log n)$** per order arrival!
- **Pseudocode:**
```text
function solve_Pro(n, deadlines, payments):
    build Lazy SegTree over [1..n] with avail[t] = t
    build Point-Update MinPay SegTree over [1..n] initialized to +INF
    heaps = array of n+1 MinHeaps
    totalPay = 0, accepted = 0

    for i from 0 to n - 1:
        d = min(deadlines[i], n), p = payments[i]
        tStar = findFirstZero(d)
        if tStar == -1:
            accepted += 1; totalPay += p
            heaps[d].push(p); setDeadlineMin(d, heaps[d].peek())
            rangeAdd(d, n, -1)
        else:
            (minP, minD) = queryMinPay(1, tStar)
            if p > minP:
                totalPay += p - minP
                heaps[minD].pop(); setDeadlineMin(minD, heaps[minD].peek())
                heaps[d].push(p);  setDeadlineMin(d, heaps[d].peek())
                if minD < d: rangeAdd(minD, d - 1, +1)
                else if d < minD: rangeAdd(d, minD - 1, -1)
        print(totalPay)

    print(accepted, queryMinPay(1, n).minP)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered reader for reading 400,000+ integers cleanly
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

        int nextInt() throws IOException {
            int c;
            do {
                c = readByte();
                if (c == -1) return -1;
            } while (c <= ' ');

            int res = 0;
            while (c > ' ') {
                res = res * 10 + (c - '0');
                c = readByte();
            }
            return res;
        }
    }

    static final int INF = 2_000_000_000;
    static int n;
    static int[] minAv, lazy;
    static int segSize;
    static int[] minP, minD;

    // Build Lazy Segment Tree for avail[t] = t on [1..n]
    static void buildAvail(int node, int l, int r) {
        if (l == r) {
            minAv[node] = l;
            return;
        }
        int mid = (l + r) >>> 1;
        buildAvail(node << 1, l, mid);
        buildAvail((node << 1) | 1, mid + 1, r);
        minAv[node] = l;
    }

    static void pushDown(int node) {
        int lz = lazy[node];
        if (lz != 0) {
            int lc = node << 1, rc = lc | 1;
            minAv[lc] += lz;
            lazy[lc] += lz;
            minAv[rc] += lz;
            lazy[rc] += lz;
            lazy[node] = 0;
        }
    }

    static void rangeAdd(int node, int l, int r, int ql, int qr, int val) {
        if (ql <= l && r <= qr) {
            minAv[node] += val;
            lazy[node] += val;
            return;
        }
        pushDown(node);
        int mid = (l + r) >>> 1;
        if (ql <= mid) rangeAdd(node << 1, l, mid, ql, qr, val);
        if (qr > mid) rangeAdd((node << 1) | 1, mid + 1, r, ql, qr, val);
        minAv[node] = Math.min(minAv[node << 1], minAv[(node << 1) | 1]);
    }

    // Return smallest t in [ql .. n] with avail[t] == 0, or -1 if none exists
    static int findFirstZero(int node, int l, int r, int ql) {
        if (r < ql || minAv[node] > 0) return -1;
        if (l == r) return l;
        pushDown(node);
        int mid = (l + r) >>> 1;
        int res = findFirstZero(node << 1, l, mid, ql);
        if (res != -1) return res;
        return findFirstZero((node << 1) | 1, mid + 1, r, ql);
    }

    // Iterative Segment Tree #2 update at deadline leaf d
    static void setDeadlineMin(int d, int pay) {
        int idx = segSize + d - 1;
        minP[idx] = pay;
        minD[idx] = (pay < INF) ? d : 0;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            int lc = idx << 1, rc = lc | 1;
            if (minP[lc] <= minP[rc]) {
                minP[idx] = minP[lc];
                minD[idx] = minD[lc];
            } else {
                minP[idx] = minP[rc];
                minD[idx] = minD[rc];
            }
        }
    }

    // Query (minPayment, deadline) over [ql .. qr]; packs result or uses static fields
    static int resPay, resDead;

    static void queryMinPay(int ql, int qr) {
        int l = segSize + ql - 1;
        int r = segSize + qr - 1;
        int bestP = INF, bestD = 0;
        while (l <= r) {
            if ((l & 1) == 1) {
                if (minP[l] < bestP) { bestP = minP[l]; bestD = minD[l]; }
                l++;
            }
            if ((r & 1) == 0) {
                if (minP[r] < bestP) { bestP = minP[r]; bestD = minD[r]; }
                r--;
            }
            l >>= 1;
            r >>= 1;
        }
        resPay = bestP;
        resDead = bestD;
    }

    @SuppressWarnings("unchecked")
    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        n = fs.nextInt();

        int[] deadlines = new int[n];
        int[] payments = new int[n];
        for (int i = 0; i < n; i++) deadlines[i] = fs.nextInt();
        for (int i = 0; i < n; i++) payments[i] = fs.nextInt();

        // Step 1: Initialize Lazy Segment Tree (#1) and Iterative MinPay Segment Tree (#2)
        minAv = new int[4 * n + 5];
        lazy = new int[4 * n + 5];
        buildAvail(1, 1, n);

        segSize = 1;
        while (segSize < n) segSize <<= 1;
        minP = new int[2 * segSize];
        minD = new int[2 * segSize];
        Arrays.fill(minP, INF);

        PriorityQueue<Integer>[] heaps = new PriorityQueue[n + 1];

        long totalPay = 0;
        int accepted = 0;
        StringBuilder sb = new StringBuilder(n * 12);

        // Step 2: Process each order online using Matroid Circuit Exchange
        for (int i = 0; i < n; i++) {
            int d = Math.min(deadlines[i], n);
            int p = payments[i];

            int tStar = findFirstZero(1, 1, n, d);
            if (tStar == -1) {
                // Case A: Sufficient slack exists in [d .. n] -> accept directly
                accepted++;
                totalPay += p;
                if (heaps[d] == null) heaps[d] = new PriorityQueue<>();
                heaps[d].add(p);
                setDeadlineMin(d, heaps[d].peek());
                rangeAdd(1, 1, n, d, n, -1);
            } else {
                // Case B: Bottleneck at earliest tight day tStar -> swap with cheapest in [1 .. tStar] if profitable
                queryMinPay(1, tStar);
                if (p > resPay) {
                    int minDeadline = resDead;
                    totalPay += (long) (p - resPay);

                    heaps[minDeadline].poll();
                    int newMinOld = heaps[minDeadline].isEmpty() ? INF : heaps[minDeadline].peek();
                    setDeadlineMin(minDeadline, newMinOld);

                    if (heaps[d] == null) heaps[d] = new PriorityQueue<>();
                    heaps[d].add(p);
                    setDeadlineMin(d, heaps[d].peek());

                    if (minDeadline < d) {
                        rangeAdd(1, 1, n, minDeadline, d - 1, 1);
                    } else if (d < minDeadline) {
                        rangeAdd(1, 1, n, d, minDeadline - 1, -1);
                    }
                }
            }
            sb.append(totalPay).append('\n');
        }

        // Step 3: Append closing note (accepted count and overall minimum accepted payment)
        queryMinPay(1, n);
        sb.append(accepted).append(' ').append(resPay).append('\n');
        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys
import heapq


def solve() -> None:
    # Step 1: Parse n, deadlines, and payments rapidly from stdin
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = map(int, data)
    n = next(it)
    deadlines = [next(it) for _ in range(n)]
    payments = [next(it) for _ in range(n)]

    INF = 2_000_000_000

    # Step 2: Lazy Segment Tree for avail[t] = t - count(d <= t) over [1..n]
    min_av = [0] * (4 * n + 5)
    lazy = [0] * (4 * n + 5)

    def build_avail(node: int, l: int, r: int) -> None:
        if l == r:
            min_av[node] = l
            return
        mid = (l + r) >> 1
        build_avail(node << 1, l, mid)
        build_avail((node << 1) | 1, mid + 1, r)
        min_av[node] = l

    build_avail(1, 1, n)

    def push_down(node: int) -> None:
        lz = lazy[node]
        if lz:
            lc = node << 1
            rc = lc | 1
            min_av[lc] += lz
            lazy[lc] += lz
            min_av[rc] += lz
            lazy[rc] += lz
            lazy[node] = 0

    def range_add(node: int, l: int, r: int, ql: int, qr: int, val: int) -> None:
        if ql <= l and r <= qr:
            min_av[node] += val
            lazy[node] += val
            return
        push_down(node)
        mid = (l + r) >> 1
        if ql <= mid:
            range_add(node << 1, l, mid, ql, qr, val)
        if qr > mid:
            range_add((node << 1) | 1, mid + 1, r, ql, qr, val)
        a = min_av[node << 1]
        b = min_av[(node << 1) | 1]
        min_av[node] = a if a < b else b

    def find_first_zero(node: int, l: int, r: int, ql: int) -> int:
        if r < ql or min_av[node] > 0:
            return -1
        if l == r:
            return l
        push_down(node)
        mid = (l + r) >> 1
        res = find_first_zero(node << 1, l, mid, ql)
        if res != -1:
            return res
        return find_first_zero((node << 1) | 1, mid + 1, r, ql)

    # Step 3: Iterative Segment Tree for minimum active payment per deadline [1..n]
    seg_size = 1
    while seg_size < n:
        seg_size <<= 1
    min_p = [INF] * (2 * seg_size)
    min_d = [0] * (2 * seg_size)

    def set_deadline_min(d: int, pay: int) -> None:
        idx = seg_size + d - 1
        min_p[idx] = pay
        min_d[idx] = d if pay < INF else 0
        idx >>= 1
        while idx >= 1:
            lc = idx << 1
            rc = lc | 1
            if min_p[lc] <= min_p[rc]:
                min_p[idx] = min_p[lc]
                min_d[idx] = min_d[lc]
            else:
                min_p[idx] = min_p[rc]
                min_d[idx] = min_d[rc]
            idx >>= 1

    def query_min_pay(ql: int, qr: int) -> tuple[int, int]:
        l = seg_size + ql - 1
        r = seg_size + qr - 1
        best_p = INF
        best_d = 0
        while l <= r:
            if l & 1:
                if min_p[l] < best_p:
                    best_p = min_p[l]
                    best_d = min_d[l]
                l += 1
            if not (r & 1):
                if min_p[r] < best_p:
                    best_p = min_p[r]
                    best_d = min_d[r]
                r -= 1
            l >>= 1
            r >>= 1
        return best_p, best_d

    heaps: list[list[int]] = [[] for _ in range(n + 1)]
    total_pay = 0
    accepted = 0
    out: list[str] = []

    # Step 4: Maintain optimal multiset across arrivals 1..n
    for i in range(n):
        d = deadlines[i] if deadlines[i] < n else n
        p = payments[i]

        t_star = find_first_zero(1, 1, n, d)
        if t_star == -1:
            # All suffixes >= d have positive slack -> accept directly
            accepted += 1
            total_pay += p
            heapq.heappush(heaps[d], p)
            set_deadline_min(d, heaps[d][0])
            range_add(1, 1, n, d, n, -1)
        else:
            # Swap with cheapest order in [1 .. t_star] if profitable
            min_pay, min_dead = query_min_pay(1, t_star)
            if p > min_pay:
                total_pay += p - min_pay
                heapq.heappop(heaps[min_dead])
                set_deadline_min(min_dead, heaps[min_dead][0] if heaps[min_dead] else INF)

                heapq.heappush(heaps[d], p)
                set_deadline_min(d, heaps[d][0])

                if min_dead < d:
                    range_add(1, 1, n, min_dead, d - 1, 1)
                elif d < min_dead:
                    range_add(1, 1, n, d, min_dead - 1, -1)

        out.append(str(total_pay))

    # Step 5: Print closing summary (accepted count and minimum payment)
    final_min, _ = query_min_pay(1, n)
    out.append(f"{accepted} {final_min}")
    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

// Fast buffered integer reader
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

static int nextInt(void) {
    int c;
    do {
        c = nextByte();
        if (c == -1) return -1;
    } while (c <= ' ');

    int res = 0;
    while (c > ' ') {
        res = res * 10 + (c - '0');
        c = nextByte();
    }
    return res;
}

#define INF 2000000000

// --- Leftist Min-Heap Pool (depth strictly <= log2(n) <= 18 per merge) ---
static int* hVal;
static int* hL;
static int* hR;
static int* hNpl;
static int* hRoot;
static int hNodes = 0;

static int mergeLeftist(int a, int b) {
    if (!a) return b;
    if (!b) return a;
    if (hVal[a] > hVal[b]) {
        int tmp = a; a = b; b = tmp;
    }
    hR[a] = mergeLeftist(hR[a], b);
    if (hNpl[hL[a]] < hNpl[hR[a]]) {
        int tmp = hL[a]; hL[a] = hR[a]; hR[a] = tmp;
    }
    hNpl[a] = hNpl[hR[a]] + 1;
    return a;
}

// --- Lazy Segment Tree #1 for avail[t] ---
static int* minAv;
static int* lazy;

static void buildAvail(int node, int l, int r) {
    if (l == r) {
        minAv[node] = l;
        return;
    }
    int mid = (l + r) >> 1;
    buildAvail(node << 1, l, mid);
    buildAvail((node << 1) | 1, mid + 1, r);
    minAv[node] = l;
}

static inline void pushDown(int node) {
    int lz = lazy[node];
    if (lz != 0) {
        int lc = node << 1, rc = lc | 1;
        minAv[lc] += lz;
        lazy[lc] += lz;
        minAv[rc] += lz;
        lazy[rc] += lz;
        lazy[node] = 0;
    }
}

static void rangeAdd(int node, int l, int r, int ql, int qr, int val) {
    if (ql <= l && r <= qr) {
        minAv[node] += val;
        lazy[node] += val;
        return;
    }
    pushDown(node);
    int mid = (l + r) >> 1;
    if (ql <= mid) rangeAdd(node << 1, l, mid, ql, qr, val);
    if (qr > mid) rangeAdd((node << 1) | 1, mid + 1, r, ql, qr, val);
    int a = minAv[node << 1], b = minAv[(node << 1) | 1];
    minAv[node] = (a < b) ? a : b;
}

static int findFirstZero(int node, int l, int r, int ql) {
    if (r < ql || minAv[node] > 0) return -1;
    if (l == r) return l;
    pushDown(node);
    int mid = (l + r) >> 1;
    int res = findFirstZero(node << 1, l, mid, ql);
    if (res != -1) return res;
    return findFirstZero((node << 1) | 1, mid + 1, r, ql);
}

// --- Iterative Segment Tree #2 for min payment per deadline ---
static int segSize = 1;
static int* minP;
static int* minD;

static void setDeadlineMin(int d, int pay) {
    int idx = segSize + d - 1;
    minP[idx] = pay;
    minD[idx] = (pay < INF) ? d : 0;
    for (idx >>= 1; idx >= 1; idx >>= 1) {
        int lc = idx << 1, rc = lc | 1;
        if (minP[lc] <= minP[rc]) {
            minP[idx] = minP[lc];
            minD[idx] = minD[lc];
        } else {
            minP[idx] = minP[rc];
            minD[idx] = minD[rc];
        }
    }
}

static void queryMinPay(int ql, int qr, int* outP, int* outD) {
    int l = segSize + ql - 1;
    int r = segSize + qr - 1;
    int bestP = INF, bestD = 0;
    while (l <= r) {
        if (l & 1) {
            if (minP[l] < bestP) { bestP = minP[l]; bestD = minD[l]; }
            l++;
        }
        if (!(r & 1)) {
            if (minP[r] < bestP) { bestP = minP[r]; bestD = minD[r]; }
            r--;
        }
        l >>= 1;
        r >>= 1;
    }
    *outP = bestP;
    *outD = bestD;
}

int main(void) {
    int n = nextInt();
    int* deadlines = (int*)malloc((size_t)n * sizeof(int));
    int* payments = (int*)malloc((size_t)n * sizeof(int));
    for (int i = 0; i < n; i++) deadlines[i] = nextInt();
    for (int i = 0; i < n; i++) payments[i] = nextInt();

    // Step 1: Allocate Segment Trees and Leftist Heap arrays
    minAv = (int*)calloc((size_t)(4 * n + 5), sizeof(int));
    lazy = (int*)calloc((size_t)(4 * n + 5), sizeof(int));
    buildAvail(1, 1, n);

    while (segSize < n) segSize <<= 1;
    minP = (int*)malloc((size_t)(2 * segSize) * sizeof(int));
    minD = (int*)calloc((size_t)(2 * segSize), sizeof(int));
    for (int i = 0; i < 2 * segSize; i++) minP[i] = INF;

    hVal = (int*)calloc((size_t)(n + 5), sizeof(int));
    hL = (int*)calloc((size_t)(n + 5), sizeof(int));
    hR = (int*)calloc((size_t)(n + 5), sizeof(int));
    hNpl = (int*)calloc((size_t)(n + 5), sizeof(int));
    hRoot = (int*)calloc((size_t)(n + 1), sizeof(int));

    long long totalPay = 0;
    int accepted = 0;

    // Step 2: Process each arriving order online
    for (int i = 0; i < n; i++) {
        int d = (deadlines[i] < n) ? deadlines[i] : n;
        int p = payments[i];

        int tStar = findFirstZero(1, 1, n, d);
        if (tStar == -1) {
            // Accept directly into deadline d
            accepted++;
            totalPay += p;

            int nd = ++hNodes;
            hVal[nd] = p;
            hNpl[nd] = 1;
            hRoot[d] = mergeLeftist(hRoot[d], nd);

            setDeadlineMin(d, hVal[hRoot[d]]);
            rangeAdd(1, 1, n, d, n, -1);
        } else {
            // Swap with minimum payment in [1 .. tStar] if p is strictly larger
            int minPay, minDead;
            queryMinPay(1, tStar, &minPay, &minDead);
            if (p > minPay) {
                totalPay += (long long)(p - minPay);

                // Pop root of leftist heap at minDead
                int oldRoot = hRoot[minDead];
                hRoot[minDead] = mergeLeftist(hL[oldRoot], hR[oldRoot]);
                setDeadlineMin(minDead, hRoot[minDead] ? hVal[hRoot[minDead]] : INF);

                // Insert new order at deadline d
                int nd = ++hNodes;
                hVal[nd] = p;
                hNpl[nd] = 1;
                hRoot[d] = mergeLeftist(hRoot[d], nd);
                setDeadlineMin(d, hVal[hRoot[d]]);

                if (minDead < d) {
                    rangeAdd(1, 1, n, minDead, d - 1, 1);
                } else if (d < minDead) {
                    rangeAdd(1, 1, n, d, minDead - 1, -1);
                }
            }
        }
        printf("%lld\n", totalPay);
    }

    // Step 3: Closing summary line
    int finalMin, dummy;
    queryMinPay(1, n, &finalMin, &dummy);
    printf("%d %d\n", accepted, finalMin);

    free(deadlines);
    free(payments);
    free(minAv);
    free(lazy);
    free(minP);
    free(minD);
    free(hVal);
    free(hL);
    free(hR);
    free(hNpl);
    free(hRoot);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <utility>
#include <vector>
using namespace std;

static constexpr int INF = 2000000000;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<int> deadlines(n), payments(n);
    for (int i = 0; i < n; i++) cin >> deadlines[i];
    for (int i = 0; i < n; i++) cin >> payments[i];

    // Step 1: Lazy Segment Tree #1 tracking avail[t] = t - count(d <= t) over [1..n]
    vector<int> minAv(4 * n + 5, 0), lazy(4 * n + 5, 0);

    auto buildAvail = [&](auto& self, int node, int l, int r) -> void {
        if (l == r) {
            minAv[node] = l;
            return;
        }
        int mid = (l + r) >> 1;
        self(self, node << 1, l, mid);
        self(self, (node << 1) | 1, mid + 1, r);
        minAv[node] = l;
    };
    buildAvail(buildAvail, 1, 1, n);

    auto pushDown = [&](int node) {
        int lz = lazy[node];
        if (lz != 0) {
            int lc = node << 1, rc = lc | 1;
            minAv[lc] += lz;
            lazy[lc] += lz;
            minAv[rc] += lz;
            lazy[rc] += lz;
            lazy[node] = 0;
        }
    };

    auto rangeAdd = [&](auto& self, int node, int l, int r, int ql, int qr, int val) -> void {
        if (ql <= l && r <= qr) {
            minAv[node] += val;
            lazy[node] += val;
            return;
        }
        pushDown(node);
        int mid = (l + r) >> 1;
        if (ql <= mid) self(self, node << 1, l, mid, ql, qr, val);
        if (qr > mid) self(self, (node << 1) | 1, mid + 1, r, ql, qr, val);
        minAv[node] = min(minAv[node << 1], minAv[(node << 1) | 1]);
    };

    auto findFirstZero = [&](auto& self, int node, int l, int r, int ql) -> int {
        if (r < ql || minAv[node] > 0) return -1;
        if (l == r) return l;
        pushDown(node);
        int mid = (l + r) >> 1;
        int res = self(self, node << 1, l, mid, ql);
        if (res != -1) return res;
        return self(self, (node << 1) | 1, mid + 1, r, ql);
    };

    // Step 2: Iterative Segment Tree #2 tracking minimum active payment per deadline
    int segSize = 1;
    while (segSize < n) segSize <<= 1;
    vector<int> minP(2 * segSize, INF), minD(2 * segSize, 0);

    auto setDeadlineMin = [&](int d, int pay) {
        int idx = segSize + d - 1;
        minP[idx] = pay;
        minD[idx] = (pay < INF) ? d : 0;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            int lc = idx << 1, rc = lc | 1;
            if (minP[lc] <= minP[rc]) {
                minP[idx] = minP[lc];
                minD[idx] = minD[lc];
            } else {
                minP[idx] = minP[rc];
                minD[idx] = minD[rc];
            }
        }
    };

    auto queryMinPay = [&](int ql, int qr) -> pair<int, int> {
        int l = segSize + ql - 1;
        int r = segSize + qr - 1;
        int bestP = INF, bestD = 0;
        while (l <= r) {
            if (l & 1) {
                if (minP[l] < bestP) { bestP = minP[l]; bestD = minD[l]; }
                l++;
            }
            if (!(r & 1)) {
                if (minP[r] < bestP) { bestP = minP[r]; bestD = minD[r]; }
                r--;
            }
            l >>= 1;
            r >>= 1;
        }
        return {bestP, bestD};
    };

    vector<priority_queue<int, vector<int>, greater<int>>> heaps(n + 1);
    long long totalPay = 0;
    int accepted = 0;

    // Step 3: Process arrivals online using Matroid Circuit Exchange
    for (int i = 0; i < n; i++) {
        int d = min(deadlines[i], n);
        int p = payments[i];

        int tStar = findFirstZero(findFirstZero, 1, 1, n, d);
        if (tStar == -1) {
            accepted++;
            totalPay += p;
            heaps[d].push(p);
            setDeadlineMin(d, heaps[d].top());
            rangeAdd(rangeAdd, 1, 1, n, d, n, -1);
        } else {
            auto [minPay, minDead] = queryMinPay(1, tStar);
            if (p > minPay) {
                totalPay += static_cast<long long>(p - minPay);

                heaps[minDead].pop();
                setDeadlineMin(minDead, heaps[minDead].empty() ? INF : heaps[minDead].top());

                heaps[d].push(p);
                setDeadlineMin(d, heaps[d].top());

                if (minDead < d) {
                    rangeAdd(rangeAdd, 1, 1, n, minDead, d - 1, 1);
                } else if (d < minDead) {
                    rangeAdd(rangeAdd, 1, 1, n, d, minDead - 1, -1);
                }
            }
        }
        cout << totalPay << '\n';
    }

    // Step 4: Output closing note (number of accepted orders, minimum payment)
    auto [finalMin, _] = queryMinPay(1, n);
    cout << accepted << ' ' << finalMin << '\n';
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.Collections.Generic;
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

    private static int NextInt() {
        int c;
        do {
            c = ReadByte();
            if (c == -1) return -1;
        } while (c <= ' ');

        int res = 0;
        while (c > ' ') {
            res = res * 10 + (c - '0');
            c = ReadByte();
        }
        return res;
    }

    private const int INF = 2000000000;
    private static int[] minAv, lazy;
    private static int segSize;
    private static int[] minP, minD;

    // Lightweight List<int>-backed MinHeap compatible with Mono C# 5.4
    private static void HeapPush(List<int> h, int val) {
        h.Add(val);
        int i = h.Count - 1;
        while (i > 0) {
            int p = (i - 1) >> 1;
            if (h[i] < h[p]) {
                int t = h[i]; h[i] = h[p]; h[p] = t;
                i = p;
            } else break;
        }
    }

    private static void HeapPop(List<int> h) {
        int last = h[h.Count - 1];
        h.RemoveAt(h.Count - 1);
        if (h.Count == 0) return;
        h[0] = last;
        int i = 0, cnt = h.Count;
        while (true) {
            int b = i, l = 2 * i + 1, r = 2 * i + 2;
            if (l < cnt && h[l] < h[b]) b = l;
            if (r < cnt && h[r] < h[b]) b = r;
            if (b != i) {
                int t = h[i]; h[i] = h[b]; h[b] = t;
                i = b;
            } else break;
        }
    }

    private static void BuildAvail(int node, int l, int r) {
        if (l == r) {
            minAv[node] = l;
            return;
        }
        int mid = (l + r) >> 1;
        BuildAvail(node << 1, l, mid);
        BuildAvail((node << 1) | 1, mid + 1, r);
        minAv[node] = l;
    }

    private static void PushDown(int node) {
        int lz = lazy[node];
        if (lz != 0) {
            int lc = node << 1, rc = lc | 1;
            minAv[lc] += lz;
            lazy[lc] += lz;
            minAv[rc] += lz;
            lazy[rc] += lz;
            lazy[node] = 0;
        }
    }

    private static void RangeAdd(int node, int l, int r, int ql, int qr, int val) {
        if (ql <= l && r <= qr) {
            minAv[node] += val;
            lazy[node] += val;
            return;
        }
        PushDown(node);
        int mid = (l + r) >> 1;
        if (ql <= mid) RangeAdd(node << 1, l, mid, ql, qr, val);
        if (qr > mid) RangeAdd((node << 1) | 1, mid + 1, r, ql, qr, val);
        minAv[node] = Math.Min(minAv[node << 1], minAv[(node << 1) | 1]);
    }

    private static int FindFirstZero(int node, int l, int r, int ql) {
        if (r < ql || minAv[node] > 0) return -1;
        if (l == r) return l;
        PushDown(node);
        int mid = (l + r) >> 1;
        int res = FindFirstZero(node << 1, l, mid, ql);
        if (res != -1) return res;
        return FindFirstZero((node << 1) | 1, mid + 1, r, ql);
    }

    private static void SetDeadlineMin(int d, int pay) {
        int idx = segSize + d - 1;
        minP[idx] = pay;
        minD[idx] = (pay < INF) ? d : 0;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            int lc = idx << 1, rc = lc | 1;
            if (minP[lc] <= minP[rc]) {
                minP[idx] = minP[lc];
                minD[idx] = minD[lc];
            } else {
                minP[idx] = minP[rc];
                minD[idx] = minD[rc];
            }
        }
    }

    private static int resPay, resDead;

    private static void QueryMinPay(int ql, int qr) {
        int l = segSize + ql - 1;
        int r = segSize + qr - 1;
        int bestP = INF, bestD = 0;
        while (l <= r) {
            if ((l & 1) == 1) {
                if (minP[l] < bestP) { bestP = minP[l]; bestD = minD[l]; }
                l++;
            }
            if ((r & 1) == 0) {
                if (minP[r] < bestP) { bestP = minP[r]; bestD = minD[r]; }
                r--;
            }
            l >>= 1;
            r >>= 1;
        }
        resPay = bestP;
        resDead = bestD;
    }

    static void Main(String[] args) {
        int n = NextInt();
        int[] deadlines = new int[n];
        int[] payments = new int[n];
        for (int i = 0; i < n; i++) deadlines[i] = NextInt();
        for (int i = 0; i < n; i++) payments[i] = NextInt();

        // Step 1: Initialize Segment Trees and lazy per-deadline heaps
        minAv = new int[4 * n + 5];
        lazy = new int[4 * n + 5];
        BuildAvail(1, 1, n);

        segSize = 1;
        while (segSize < n) segSize <<= 1;
        minP = new int[2 * segSize];
        minD = new int[2 * segSize];
        for (int i = 0; i < 2 * segSize; i++) minP[i] = INF;

        List<int>[] heaps = new List<int>[n + 1];
        long totalPay = 0;
        int accepted = 0;
        StringBuilder sb = new StringBuilder(n * 12);

        // Step 2: Process each order online via Matroid Circuit Exchange
        for (int i = 0; i < n; i++) {
            int d = deadlines[i] < n ? deadlines[i] : n;
            int p = payments[i];

            int tStar = FindFirstZero(1, 1, n, d);
            if (tStar == -1) {
                accepted++;
                totalPay += p;
                if (heaps[d] == null) heaps[d] = new List<int>();
                HeapPush(heaps[d], p);
                SetDeadlineMin(d, heaps[d][0]);
                RangeAdd(1, 1, n, d, n, -1);
            } else {
                QueryMinPay(1, tStar);
                if (p > resPay) {
                    int minDeadline = resDead;
                    totalPay += (long)(p - resPay);

                    HeapPop(heaps[minDeadline]);
                    SetDeadlineMin(minDeadline, heaps[minDeadline].Count == 0 ? INF : heaps[minDeadline][0]);

                    if (heaps[d] == null) heaps[d] = new List<int>();
                    HeapPush(heaps[d], p);
                    SetDeadlineMin(d, heaps[d][0]);

                    if (minDeadline < d) {
                        RangeAdd(1, 1, n, minDeadline, d - 1, 1);
                    } else if (d < minDeadline) {
                        RangeAdd(1, 1, n, d, minDeadline - 1, -1);
                    }
                }
            }
            sb.Append(totalPay).Append('\n');
        }

        // Step 3: Append final summary line
        QueryMinPay(1, n);
        sb.Append(accepted).Append(' ').Append(resPay).Append('\n');
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    // Step 1: Zero-allocation scanner over input string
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

    const n = nextInt();
    if (n === -1) return;

    const deadlines = new Int32Array(n);
    const payments = new Int32Array(n);
    for (let i = 0; i < n; i++) deadlines[i] = nextInt();
    for (let i = 0; i < n; i++) payments[i] = nextInt();

    const INF = 2000000000;

    // Step 2: Lazy Segment Tree #1 for avail[t] = t - count(d <= t) over [1..n]
    const minAv = new Int32Array(4 * n + 5);
    const lazy = new Int32Array(4 * n + 5);

    function buildAvail(node, l, r) {
        if (l === r) {
            minAv[node] = l;
            return;
        }
        const mid = (l + r) >> 1;
        buildAvail(node << 1, l, mid);
        buildAvail((node << 1) | 1, mid + 1, r);
        minAv[node] = l;
    }
    buildAvail(1, 1, n);

    function pushDown(node) {
        const lz = lazy[node];
        if (lz !== 0) {
            const lc = node << 1, rc = lc | 1;
            minAv[lc] += lz;
            lazy[lc] += lz;
            minAv[rc] += lz;
            lazy[rc] += lz;
            lazy[node] = 0;
        }
    }

    function rangeAdd(node, l, r, ql, qr, val) {
        if (ql <= l && r <= qr) {
            minAv[node] += val;
            lazy[node] += val;
            return;
        }
        pushDown(node);
        const mid = (l + r) >> 1;
        if (ql <= mid) rangeAdd(node << 1, l, mid, ql, qr, val);
        if (qr > mid) rangeAdd((node << 1) | 1, mid + 1, r, ql, qr, val);
        const a = minAv[node << 1], b = minAv[(node << 1) | 1];
        minAv[node] = a < b ? a : b;
    }

    function findFirstZero(node, l, r, ql) {
        if (r < ql || minAv[node] > 0) return -1;
        if (l === r) return l;
        pushDown(node);
        const mid = (l + r) >> 1;
        const res = findFirstZero(node << 1, l, mid, ql);
        if (res !== -1) return res;
        return findFirstZero((node << 1) | 1, mid + 1, r, ql);
    }

    // Step 3: Iterative Segment Tree #2 for minimum payment per deadline
    let segSize = 1;
    while (segSize < n) segSize <<= 1;
    const minP = new Int32Array(2 * segSize);
    const minD = new Int32Array(2 * segSize);
    minP.fill(INF);

    function setDeadlineMin(d, pay) {
        let idx = segSize + d - 1;
        minP[idx] = pay;
        minD[idx] = pay < INF ? d : 0;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            const lc = idx << 1, rc = lc | 1;
            if (minP[lc] <= minP[rc]) {
                minP[idx] = minP[lc];
                minD[idx] = minD[lc];
            } else {
                minP[idx] = minP[rc];
                minD[idx] = minD[rc];
            }
        }
    }

    function queryMinPay(ql, qr) {
        let l = segSize + ql - 1;
        let r = segSize + qr - 1;
        let bestP = INF, bestD = 0;
        while (l <= r) {
            if ((l & 1) === 1) {
                if (minP[l] < bestP) { bestP = minP[l]; bestD = minD[l]; }
                l++;
            }
            if ((r & 1) === 0) {
                if (minP[r] < bestP) { bestP = minP[r]; bestD = minD[r]; }
                r--;
            }
            l >>= 1;
            r >>= 1;
        }
        return [bestP, bestD];
    }

    // Leftist Min-Heap pool across deadlines (avoid 200k separate array objects)
    const hVal = new Int32Array(n + 5);
    const hL = new Int32Array(n + 5);
    const hR = new Int32Array(n + 5);
    const hNpl = new Int32Array(n + 5);
    const hRoot = new Int32Array(n + 1);
    let hNodes = 0;

    function mergeLeftist(a, b) {
        if (a === 0) return b;
        if (b === 0) return a;
        if (hVal[a] > hVal[b]) { const t = a; a = b; b = t; }
        hR[a] = mergeLeftist(hR[a], b);
        if (hNpl[hL[a]] < hNpl[hR[a]]) {
            const t = hL[a]; hL[a] = hR[a]; hR[a] = t;
        }
        hNpl[a] = hNpl[hR[a]] + 1;
        return a;
    }

    let totalPay = 0;
    let accepted = 0;
    const out = new Array(n + 1);

    // Step 4: Online Matroid Circuit Exchange loop
    for (let i = 0; i < n; i++) {
        const d = deadlines[i] < n ? deadlines[i] : n;
        const p = payments[i];

        const tStar = findFirstZero(1, 1, n, d);
        if (tStar === -1) {
            accepted++;
            totalPay += p;

            const nd = ++hNodes;
            hVal[nd] = p;
            hNpl[nd] = 1;
            hRoot[d] = mergeLeftist(hRoot[d], nd);

            setDeadlineMin(d, hVal[hRoot[d]]);
            rangeAdd(1, 1, n, d, n, -1);
        } else {
            const pair = queryMinPay(1, tStar);
            const minPay = pair[0];
            const minDead = pair[1];
            if (p > minPay) {
                totalPay += p - minPay;

                const oldRoot = hRoot[minDead];
                hRoot[minDead] = mergeLeftist(hL[oldRoot], hR[oldRoot]);
                setDeadlineMin(minDead, hRoot[minDead] ? hVal[hRoot[minDead]] : INF);

                const nd = ++hNodes;
                hVal[nd] = p;
                hNpl[nd] = 1;
                hRoot[d] = mergeLeftist(hRoot[d], nd);
                setDeadlineMin(d, hVal[hRoot[d]]);

                if (minDead < d) {
                    rangeAdd(1, 1, n, minDead, d - 1, 1);
                } else if (d < minDead) {
                    rangeAdd(1, 1, n, d, minDead - 1, -1);
                }
            }
        }
        out[i] = totalPay;
    }

    // Step 5: Emit final accepted count & minimum payment
    const finalPair = queryMinPay(1, n);
    out[n] = accepted + " " + finalPair[0];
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
| **Time Complexity** | $\mathcal{O}(n \log n)$ | Each arrival performs one `findFirstZero` ($\mathcal{O}(\log n)$), at most one `queryMinPay` ($\mathcal{O}(\log n)$), at most two heap updates ($\mathcal{O}(\log n)$), and one `rangeAdd` ($\mathcal{O}(\log n)$). |
| **Space Complexity** | $\mathcal{O}(n)$ | Lazy Segment Tree (`4n`), iterative MinPay Segment Tree (`2 * 2^18`), and per-deadline Leftist/Priority heaps (`n` total nodes) fit comfortably within linear space. |

---

## 10. Edge Cases & Common Pitfalls

1. **Swapping with Any Deadline $> t^*$:**
   - **Pitfall:** Swapping out a cheaper job whose deadline is $> t^*$ fails to fix `avail[t*] == 0` and produces an **infeasible** schedule!
   - **Fix:** Always restrict swap candidates strictly to **`[1 .. tStar]`**, where `tStar` is the **smallest** `t >= d` with `avail[t] == 0`.
2. **Unclamped Deadlines (`deadline = 10^9`):**
   - **Pitfall:** Building a Segment Tree over `1 .. 10^9` causes **MLE / TLE**.
   - **Fix:** Clamp `d = min(deadlines[i], n)` immediately because at most $n$ orders exist.
3. **32-Bit Overflow on `totalPay`:**
   - **Pitfall:** $200{,}000 \times 10^9 = 2 \times 10^{14} > 2^{31} - 1$.
   - **Fix:** Accumulate `totalPay` in 64-bit `long` / `long long` / `Float64`-safe JS `number`.
4. **Equal Deadline or Equal Payment Ties:**
   - **Note:** Multiple accepted jobs may share deadline `d`, so each deadline maintains its own **min-heap** (`PriorityQueue` / Leftist Heap) rather than a single scalar!

---

## 11. Key Takeaways & Interview Tips

- **Transversal Matroid Exchange:** Whenever unit-duration jobs arrive *unsorted* and you need incremental optimal profits, **Hall's Prefix Slack (`avail[t] = t - cnt(d <= t)`) + Dual Segment Trees** turns an online dynamic scheduling problem into exact $\mathcal{O}(n \log n)$!
- Finding the **earliest zero slack `t* >= d`** is the exact algorithmic translation of locating the **unique Matroid Circuit** containing the incoming order.
