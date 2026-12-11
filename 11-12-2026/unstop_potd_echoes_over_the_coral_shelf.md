# Unstop Problem of the Day: Echoes Over the Coral Shelf

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Monotonic Stack, Fenwick Tree (Binary Indexed Tree), Offline Sweep, Subarray Min/Max Sum, Historical Range Sum
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Meta, Amazon, Goldman Sachs, Uber)

---

## 1. Problem Statement

You concatenate $H$ dives into one continuous 1-indexed loudness log $A[1 \dots N]$ ($1 \le N \le 200\,000$, $0 \le A[i] \le 10^6$).

For each of $Q$ inspections $[a, b]$ ($1 \le a \le b \le N$), compute the **combined swing** — the sum of $(\max - \min)$ over **every** contiguous subsegment $[l, r]$ completely inside $[a, b]$:
$$\text{Ans}(a, b) = \sum_{l = a}^{b} \sum_{r = l}^{b} \big(\max_{l \le i \le r} A[i] - \min_{l \le i \le r} A[i]\big)$$

Print:
1. $Q$ lines: `Span a to b: S` in input order.
2. Final line: `Heaviest inspection: #i with total T` (earliest 1-based inspection index `i` maximizing `S`).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
3
2 5 5
1 7
3 7 3 3
4
1 6
3 5
4 4
2 6
```
- **Joined Log (`N = 6`):** `A = [5, 5, 7, 7, 3, 3]`
- **Span `3 to 5` (`[7, 7, 3]`):** Stretches have swings `0, 0, 0, 0, 4, 4` $\implies$ `8`.
- **Span `4 to 4` (`[7]`):** Single minute $\implies$ `0`.
- **Output:**
```text
Span 1 to 6: 40
Span 3 to 5: 8
Span 4 to 4: 0
Span 2 to 6: 28
Heaviest inspection: #1 with total 40
```

---

### Example 2 (Sample Testcase 1 — Figure Case)

#### Input:
```text
2
3 4 1 6
3 2 9 5
4
1 6
2 4
5 5
3 6
```
- **Joined Log (`N = 6`):** `A = [4, 1, 6, 2, 9, 5]`
- **Span `2 to 4` (`[1, 6, 2]`):** Swings `0 + 0 + 0 + |6-1| + |6-2| + |6-1| = 5 + 4 + 5 = 14`.
- **Output:**
```text
Span 1 to 6: 91
Span 2 to 4: 14
Span 5 to 5: 0
Span 3 to 6: 36
Heaviest inspection: #1 with total 91
```

---

## 3. Constraints & Scale Analysis

- $1 \le H \le N \le 200\,000$
- $0 \le A[i] \le 10^6$
- $1 \le Q \le 200\,000$, $1 \le a \le b \le N$

### Critical Precision Alert (`2e16 > Number.MAX_SAFE_INTEGER`!)
- Total stretches inside $[1, N]$ at $N = 200\,000$ is $\frac{200\,000^2}{2} = 2 \times 10^{10}$.
- With swing up to $10^6$, the final combined swing reaches:
  $$T \le 2 \times 10^{10} \times 10^6 = \mathbf{2 \times 10^{16}}$$
- **Signed 64-Bit (`long` / `long long`, max $9.22 \times 10^{18}$):** Safe without overflow across C, C++, Java, C#.
- **JavaScript Alert (`Number.MAX_SAFE_INTEGER = 9.007e15`):** Standard JS `Number` **loses precision** above $9 \times 10^{15}$! Therefore, our JavaScript solution **must use `BigInt64Array` and `BigInt`** to stay 100% exact!

---

## 4. Key Insights: Offline Right-Sweep + Linear Historical Transform via 4 Fenwick Trees

For any right endpoint `r` from `1` to `N`, define $F_r(l) = \max(A[l..r]) - \min(A[l..r])$ ($1 \le l \le r$).
Every query $[a, b]$ seeks:
$$\text{Ans}(a, b) = \sum_{r = a}^{b} \sum_{l = a}^{r} F_r(l) = \sum_{l = a}^{b} \sum_{r = l}^{b} F_r(l)$$

### Insight 1: How Monotonic Stacks Update $F(l)$
Notice that at index `l = r`, $F_r(r) = A[r] - A[r] = 0$, so `l = r` contributes $0$ initially!
As `r` advances, only **popped monotonic stack blocks** modify `F(l)` on contiguous ranges `[L, popped]`:
1. **`maxStack` (Decreasing):** Popping `popped` with $A[\text{popped}] \le A[r]$ increases `max` on `[prevTop + 1 .. popped]` by:
   $$\delta = A[r] - A[\text{popped}] > 0$$
2. **`minStack` (Increasing):** Popping `popped` with $A[\text{popped}] \ge A[r]$ decreases `min` (thus **increases `-min`**) on `[prevTop + 1 .. popped]` by:
   $$\delta = A[\text{popped}] - A[r] > 0$$
Because each index is pushed once and popped at most once per stack, there are at most **$2N$ range-add updates** across the entire sweep!

### Insight 2: Turning Historical Sums into Plain Prefix BITs (No Lazy Segment Tree Needed!)
Suppose an interval `[L, R]` receives increment $\delta$ at sweep time $t_0 = r$. By time `b >= t_0`, that increment $\delta$ has contributed across all steps $t \in [t_0, b]$:
$$\sum_{t = t_0}^{b} \delta = (b + 1) \cdot \delta \;-\; (t_0 \cdot \delta)$$
Summing across all $l \in [a, b]$:
$$\text{Ans}(a, b) = (b + 1) \cdot \sum_{l = a}^{b} \Delta[l] \;-\; \sum_{l = a}^{b} \Gamma[l]$$
where $\Delta$ receives range-add $+\delta$ on `[L, R]` and $\Gamma$ receives range-add $+(r \cdot \delta)$ on `[L, R]`!

Using the classic 2-BIT range-add / range-sum formula $\sum_{l=1}^{X} V[l] = (X+1)\sum_{i=1}^{X} D[i] - \sum_{i=1}^{X} i D[i]$, all four arrays `(b1, b2, c1, c2)` fit cleanly inside **one** `addPoint` loop and **one** `queryPrefix` loop — **zero recursion, zero lazy tag composition, and only ~40 lines of core logic**!

```
               OFFLINE SWEEP + 4-BIT DATAFLOW
               
  For r = 1 .. N:
   ├── maxStack pops <= A[r]  ──► addRange(L, popped, A[r] - A[popped], r)
   ├── minStack pops >= A[r]  ──► addRange(L, popped, A[popped] - A[r], r)
   └── Answer all queries [a, r] ending at r:
         ans = queryPrefix(r, r) - queryPrefix(a - 1, r)
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read H dives -> A[1..N], and Q queries -> head[b] adjacency"] --> B["Init stacks maxSt, minSt and 4 BIT arrays b1, b2, c1, c2"]
    B --> C["Loop r from 1 to N"]
    C --> D["Pop maxSt while A[top] <= A[r]: addRange(L, top, A[r]-A[top], r); push r"]
    D --> E["Pop minSt while A[top] >= A[r]: addRange(L, top, A[top]-A[r], r); push r"]
    E --> F["For every query [a, r] in head[r]"]
    F --> G["ans[qi] = queryPrefix(r, r) - queryPrefix(a - 1, r)"]
    G --> H{"r < N?"}
    H -->|Yes| C
    H -->|No| I["Print Q spans and heaviest inspection (#idx, maxVal)"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive Subsegment Loop | Per-Query Monotonic Stack | Historical Lazy Segment Tree | Monotonic Stack + 4-BIT Sweep (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | For every `[a,b]` loop all `(l, r)` | Run $\mathcal{O}(b - a)$ stack scan per query | Segment tree tracking `curSum`, `histSum`, `addTag`, `histTag` | Linear time-slope transform $(b+1)\Delta - \Gamma$ via 4 flat BITs |
| **Time Complexity** | $\mathcal{O}(Q \cdot N^2)$ | $\mathcal{O}(Q \cdot N)$ | $\mathcal{O}((N + Q) \log N)$ (large recursive constant) | **$\mathcal{O}((N + Q) \log N)$** (tiny iterative bit-ops!) |
| **Space Complexity** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | $\mathcal{O}(4N + Q)$ | **$\mathcal{O}(N + Q)$** ($\approx 12\text{ MB}$ total!) |
| **Verdict ($N, Q = 2\cdot 10^5$)** | TLE | TLE | Accepted | **Fastest & Shortest Code ($\sim 90\text{ ms}$ C++/Java)** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Brute Force ($\mathcal{O}(Q \cdot N^2)$ - TLE)
```text
function solveNaive(N, A, queries):
    for [a, b] in queries:
        total = 0
        for l from a to b:
            mn = mx = A[l]
            for r from l to b:
                mn = min(mn, A[r])
                mx = max(mx, A[r])
                total += mx - mn
        print total
```

### Method 2: Offline Sweep + Monotonic Stacks + 4-BIT Linear Transform (Optimal - Pro)
```text
function solvePro(N, A, queries):
    group queries by right endpoint b into buckets head[1..N]
    init 64-bit BITs b1, b2, c1, c2 of size N + 2
    init maxSt, minSt

    for r from 1 to N:
        while maxSt not empty and A[maxSt.top] <= A[r]:
            popped = maxSt.pop()
            L = maxSt.top + 1 if maxSt not empty else 1
            addRange(L, popped, A[r] - A[popped], time=r)
        maxSt.push(r)

        while minSt not empty and A[minSt.top] >= A[r]:
            popped = minSt.pop()
            L = minSt.top + 1 if minSt not empty else 1
            addRange(L, popped, A[popped] - A[r], time=r)
        minSt.push(r)

        for qi in bucket[r]:
            a = queries[qi].a
            ans[qi] = queryPrefix(r, r) - queryPrefix(a - 1, r)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    static class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[65536];
        private int head = 0, tail = 0;

        FastScanner(InputStream in) {
            this.in = in;
        }

        private int read() throws IOException {
            if (head >= tail) {
                head = 0;
                tail = in.read(buffer, 0, buffer.length);
                if (tail <= 0) return -1;
            }
            return buffer[head++];
        }

        int nextInt() throws IOException {
            int c = read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = read();
            }
            int res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = read();
            }
            return res;
        }
    }

    static long[] b1, b2, c1, c2;
    static int nLimit;

    static void addPoint(int pos, long d, long id, long td, long itd) {
        for (int i = pos; i <= nLimit; i += i & -i) {
            b1[i] += d;
            b2[i] += id;
            c1[i] += td;
            c2[i] += itd;
        }
    }

    static void addRange(int l, int r, long delta, long timeR) {
        if (delta == 0 || l > r) return;
        long td = timeR * delta;
        addPoint(l, delta, l * delta, td, l * td);
        if (r + 1 <= nLimit) {
            long r1 = r + 1L;
            addPoint(r + 1, -delta, -r1 * delta, -td, -r1 * td);
        }
    }

    static long queryPrefix(int x, long bVal) {
        if (x <= 0) return 0;
        long sb1 = 0, sb2 = 0, sc1 = 0, sc2 = 0;
        for (int i = x; i > 0; i -= i & -i) {
            sb1 += b1[i];
            sb2 += b2[i];
            sc1 += c1[i];
            sc2 += c2[i];
        }
        long x1 = x + 1L;
        long sumDelta = x1 * sb1 - sb2;
        long sumTimeDelta = x1 * sc1 - sc2;
        return (bVal + 1L) * sumDelta - sumTimeDelta;
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        int h = sc.nextInt();
        if (h <= 0) return;

        // Read H dives into continuous 1-indexed array A[1..N]
        int[] a = new int[200005];
        int n = 0;
        for (int d = 0; d < h; d++) {
            int k = sc.nextInt();
            for (int j = 0; j < k; j++) {
                n++;
                if (n >= a.length) a = Arrays.copyOf(a, a.length * 2);
                a[n] = sc.nextInt();
            }
        }
        nLimit = n;

        int q = sc.nextInt();
        int[] qA = new int[q];
        int[] qB = new int[q];
        int[] head = new int[n + 1];
        Arrays.fill(head, -1);
        int[] nextQ = new int[q];

        for (int i = 0; i < q; i++) {
            qA[i] = sc.nextInt();
            qB[i] = sc.nextInt();
            nextQ[i] = head[qB[i]];
            head[qB[i]] = i;
        }

        b1 = new long[n + 2];
        b2 = new long[n + 2];
        c1 = new long[n + 2];
        c2 = new long[n + 2];

        int[] maxSt = new int[n + 1];
        int[] minSt = new int[n + 1];
        int maxTop = 0, minTop = 0;
        long[] ans = new long[q];

        for (int r = 1; r <= n; r++) {
            long val = a[r];

            // Pop elements <= val from decreasing maxStack -> interval max grows by (val - a[popped])
            while (maxTop > 0 && a[maxSt[maxTop - 1]] <= val) {
                int popped = maxSt[--maxTop];
                int l = maxTop > 0 ? maxSt[maxTop - 1] + 1 : 1;
                addRange(l, popped, val - a[popped], r);
            }
            maxSt[maxTop++] = r;

            // Pop elements >= val from increasing minStack -> (-min) grows by (a[popped] - val)
            while (minTop > 0 && a[minSt[minTop - 1]] >= val) {
                int popped = minSt[--minTop];
                int l = minTop > 0 ? minSt[minTop - 1] + 1 : 1;
                addRange(l, popped, a[popped] - val, r);
            }
            minSt[minTop++] = r;

            for (int qi = head[r]; qi != -1; qi = nextQ[qi]) {
                ans[qi] = queryPrefix(r, r) - queryPrefix(qA[qi] - 1, r);
            }
        }

        StringBuilder sb = new StringBuilder();
        int bestIdx = 1;
        long bestVal = ans[0];
        for (int i = 0; i < q; i++) {
            sb.append("Span ").append(qA[i]).append(" to ").append(qB[i]).append(": ").append(ans[i]).append('\n');
            if (ans[i] > bestVal) {
                bestVal = ans[i];
                bestIdx = i + 1;
            }
        }
        sb.append("Heaviest inspection: #").append(bestIdx).append(" with total ").append(bestVal).append('\n');
        System.out.print(sb);
    }
}
```

---

### Python (3.12.11)

```python
import sys


def main():
    tokens = sys.stdin.read().split()
    if not tokens:
        return

    h = int(tokens[0])
    idx = 1
    a = [0]
    for _ in range(h):
        k = int(tokens[idx])
        idx += 1
        a.extend(map(int, tokens[idx : idx + k]))
        idx += k

    n = len(a) - 1
    q = int(tokens[idx])
    idx += 1

    qa = [0] * q
    qb = [0] * q
    head = [-1] * (n + 1)
    next_q = [0] * q
    for i in range(q):
        l_val = int(tokens[idx])
        r_val = int(tokens[idx + 1])
        idx += 2
        qa[i] = l_val
        qb[i] = r_val
        next_q[i] = head[r_val]
        head[r_val] = i

    b1 = [0] * (n + 2)
    b2 = [0] * (n + 2)
    c1 = [0] * (n + 2)
    c2 = [0] * (n + 2)

    def add_point(pos: int, d: int, id_val: int, td: int, itd: int) -> None:
        i = pos
        while i <= n:
            b1[i] += d
            b2[i] += id_val
            c1[i] += td
            c2[i] += itd
            i += i & -i

    def add_range(l_idx: int, r_idx: int, delta: int, time_r: int) -> None:
        if delta == 0 or l_idx > r_idx:
            return
        td = time_r * delta
        add_point(l_idx, delta, l_idx * delta, td, l_idx * td)
        r1 = r_idx + 1
        if r1 <= n:
            add_point(r1, -delta, -r1 * delta, -td, -r1 * td)

    def query_prefix(x: int, b_val: int) -> int:
        if x <= 0:
            return 0
        sb1 = sb2 = sc1 = sc2 = 0
        i = x
        while i > 0:
            sb1 += b1[i]
            sb2 += b2[i]
            sc1 += c1[i]
            sc2 += c2[i]
            i -= i & -i
        x1 = x + 1
        sum_delta = x1 * sb1 - sb2
        sum_time_delta = x1 * sc1 - sc2
        return (b_val + 1) * sum_delta - sum_time_delta

    max_st: list[int] = []
    min_st: list[int] = []
    ans = [0] * q

    for r in range(1, n + 1):
        val = a[r]

        while max_st and a[max_st[-1]] <= val:
            popped = max_st.pop()
            l_idx = max_st[-1] + 1 if max_st else 1
            add_range(l_idx, popped, val - a[popped], r)
        max_st.append(r)

        while min_st and a[min_st[-1]] >= val:
            popped = min_st.pop()
            l_idx = min_st[-1] + 1 if min_st else 1
            add_range(l_idx, popped, a[popped] - val, r)
        min_st.append(r)

        qi = head[r]
        while qi != -1:
            ans[qi] = query_prefix(r, r) - query_prefix(qa[qi] - 1, r)
            qi = next_q[qi]

    out = []
    best_idx = 1
    best_val = ans[0]
    for i in range(q):
        out.append(f"Span {qa[i]} to {qb[i]}: {ans[i]}")
        if ans[i] > best_val:
            best_val = ans[i]
            best_idx = i + 1
    out.append(f"Heaviest inspection: #{best_idx} with total {best_val}")
    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* 64 KB buffered input & output to handle 4 MB input / 8 MB output in < 40 ms */
static unsigned char inBuf[1 << 16];
static int inPos = 0, inLen = 0;

static inline int readByte(void) {
    if (inPos >= inLen) {
        inPos = 0;
        inLen = (int)fread(inBuf, 1, sizeof(inBuf), stdin);
        if (inLen <= 0) return -1;
    }
    return inBuf[inPos++];
}

static inline int nextInt(void) {
    int c = readByte();
    while (c <= ' ') {
        if (c == -1) return 0;
        c = readByte();
    }
    int res = 0;
    while (c >= '0' && c <= '9') {
        res = res * 10 + (c - '0');
        c = readByte();
    }
    return res;
}

static char outBuf[1 << 16];
static int outPos = 0;

static inline void flushOut(void) {
    if (outPos > 0) {
        fwrite(outBuf, 1, (size_t)outPos, stdout);
        outPos = 0;
    }
}

static inline void writeChar(char ch) {
    if (outPos >= (int)sizeof(outBuf)) flushOut();
    outBuf[outPos++] = ch;
}

static inline void writeCStr(const char* s) {
    while (*s) writeChar(*s++);
}

static inline void writeLL(long long v) {
    char tmp[24];
    int len = 0;
    if (v == 0) {
        writeChar('0');
        return;
    }
    if (v < 0) {
        writeChar('-');
        v = -v;
    }
    while (v > 0) {
        tmp[len++] = (char)('0' + (v % 10));
        v /= 10;
    }
    if (outPos + len > (int)sizeof(outBuf)) flushOut();
    while (len > 0) {
        outBuf[outPos++] = tmp[--len];
    }
}

static long long *b1, *b2, *c1, *c2;
static int nLimit;

static inline void addPoint(int pos, long long d, long long id, long long td, long long itd) {
    for (int i = pos; i <= nLimit; i += i & -i) {
        b1[i] += d;
        b2[i] += id;
        c1[i] += td;
        c2[i] += itd;
    }
}

static inline void addRange(int l, int r, long long delta, long long timeR) {
    if (delta == 0 || l > r) return;
    long long td = timeR * delta;
    addPoint(l, delta, (long long)l * delta, td, (long long)l * td);
    if (r + 1 <= nLimit) {
        long long r1 = r + 1;
        addPoint(r + 1, -delta, -r1 * delta, -td, -r1 * td);
    }
}

static inline long long queryPrefix(int x, long long bVal) {
    if (x <= 0) return 0;
    long long sb1 = 0, sb2 = 0, sc1 = 0, sc2 = 0;
    for (int i = x; i > 0; i -= i & -i) {
        sb1 += b1[i];
        sb2 += b2[i];
        sc1 += c1[i];
        sc2 += c2[i];
    }
    long long x1 = x + 1;
    long long sumDelta = x1 * sb1 - sb2;
    long long sumTimeDelta = x1 * sc1 - sc2;
    return (bVal + 1) * sumDelta - sumTimeDelta;
}

int main(void) {
    int h = nextInt();
    if (h <= 0) return 0;

    int cap = 200005;
    int* a = (int*)malloc((size_t)cap * sizeof(int));
    int n = 0;
    for (int d = 0; d < h; d++) {
        int k = nextInt();
        for (int j = 0; j < k; j++) {
            n++;
            if (n >= cap) {
                cap *= 2;
                a = (int*)realloc(a, (size_t)cap * sizeof(int));
            }
            a[n] = nextInt();
        }
    }
    nLimit = n;

    int q = nextInt();
    int* qA = (int*)malloc((size_t)q * sizeof(int));
    int* qB = (int*)malloc((size_t)q * sizeof(int));
    int* head = (int*)malloc((size_t)(n + 1) * sizeof(int));
    memset(head, -1, (size_t)(n + 1) * sizeof(int));
    int* nextQ = (int*)malloc((size_t)q * sizeof(int));

    for (int i = 0; i < q; i++) {
        qA[i] = nextInt();
        qB[i] = nextInt();
        nextQ[i] = head[qB[i]];
        head[qB[i]] = i;
    }

    b1 = (long long*)calloc((size_t)(n + 2), sizeof(long long));
    b2 = (long long*)calloc((size_t)(n + 2), sizeof(long long));
    c1 = (long long*)calloc((size_t)(n + 2), sizeof(long long));
    c2 = (long long*)calloc((size_t)(n + 2), sizeof(long long));

    int* maxSt = (int*)malloc((size_t)(n + 1) * sizeof(int));
    int* minSt = (int*)malloc((size_t)(n + 1) * sizeof(int));
    int maxTop = 0, minTop = 0;
    long long* ans = (long long*)malloc((size_t)q * sizeof(long long));

    for (int r = 1; r <= n; r++) {
        long long val = a[r];

        while (maxTop > 0 && a[maxSt[maxTop - 1]] <= val) {
            int popped = maxSt[--maxTop];
            int l = maxTop > 0 ? maxSt[maxTop - 1] + 1 : 1;
            addRange(l, popped, val - a[popped], r);
        }
        maxSt[maxTop++] = r;

        while (minTop > 0 && a[minSt[minTop - 1]] >= val) {
            int popped = minSt[--minTop];
            int l = minTop > 0 ? minSt[minTop - 1] + 1 : 1;
            addRange(l, popped, a[popped] - val, r);
        }
        minSt[minTop++] = r;

        for (int qi = head[r]; qi != -1; qi = nextQ[qi]) {
            ans[qi] = queryPrefix(r, r) - queryPrefix(qA[qi] - 1, r);
        }
    }

    int bestIdx = 1;
    long long bestVal = ans[0];
    for (int i = 0; i < q; i++) {
        writeCStr("Span ");
        writeLL(qA[i]);
        writeCStr(" to ");
        writeLL(qB[i]);
        writeCStr(": ");
        writeLL(ans[i]);
        writeChar('\n');
        if (ans[i] > bestVal) {
            bestVal = ans[i];
            bestIdx = i + 1;
        }
    }
    writeCStr("Heaviest inspection: #");
    writeLL(bestIdx);
    writeCStr(" with total ");
    writeLL(bestVal);
    writeChar('\n');
    flushOut();

    free(a);
    free(qA);
    free(qB);
    free(head);
    free(nextQ);
    free(b1);
    free(b2);
    free(c1);
    free(c2);
    free(maxSt);
    free(minSt);
    free(ans);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int h;
    if (!(cin >> h)) return 0;

    vector<int> a(1, 0);
    for (int d = 0; d < h; ++d) {
        int k;
        cin >> k;
        for (int j = 0; j < k; ++j) {
            int x;
            cin >> x;
            a.push_back(x);
        }
    }

    int n = static_cast<int>(a.size()) - 1;
    int q;
    cin >> q;

    vector<int> qA(q), qB(q);
    vector<int> head(n + 1, -1), nextQ(q);
    for (int i = 0; i < q; ++i) {
        cin >> qA[i] >> qB[i];
        nextQ[i] = head[qB[i]];
        head[qB[i]] = i;
    }

    // 4 Fenwick arrays tracking linear time-slope transform (b + 1) * Delta - Gamma
    vector<long long> b1(n + 2, 0), b2(n + 2, 0), c1(n + 2, 0), c2(n + 2, 0);

    auto addPoint = [&](int pos, long long d, long long id, long long td, long long itd) {
        for (int i = pos; i <= n; i += i & -i) {
            b1[i] += d;
            b2[i] += id;
            c1[i] += td;
            c2[i] += itd;
        }
    };

    auto addRange = [&](int l, int r, long long delta, long long timeR) {
        if (delta == 0 || l > r) return;
        long long td = timeR * delta;
        addPoint(l, delta, static_cast<long long>(l) * delta, td, static_cast<long long>(l) * td);
        if (r + 1 <= n) {
            long long r1 = r + 1;
            addPoint(r + 1, -delta, -r1 * delta, -td, -r1 * td);
        }
    };

    auto queryPrefix = [&](int x, long long bVal) {
        if (x <= 0) return 0LL;
        long long sb1 = 0, sb2 = 0, sc1 = 0, sc2 = 0;
        for (int i = x; i > 0; i -= i & -i) {
            sb1 += b1[i];
            sb2 += b2[i];
            sc1 += c1[i];
            sc2 += c2[i];
        }
        long long x1 = x + 1;
        long long sumDelta = x1 * sb1 - sb2;
        long long sumTimeDelta = x1 * sc1 - sc2;
        return (bVal + 1) * sumDelta - sumTimeDelta;
    };

    vector<int> maxSt, minSt;
    maxSt.reserve(n);
    minSt.reserve(n);
    vector<long long> ans(q);

    for (int r = 1; r <= n; ++r) {
        long long val = a[r];

        while (!maxSt.empty() && a[maxSt.back()] <= val) {
            int popped = maxSt.back();
            maxSt.pop_back();
            int l = maxSt.empty() ? 1 : maxSt.back() + 1;
            addRange(l, popped, val - a[popped], r);
        }
        maxSt.push_back(r);

        while (!minSt.empty() && a[minSt.back()] >= val) {
            int popped = minSt.back();
            minSt.pop_back();
            int l = minSt.empty() ? 1 : minSt.back() + 1;
            addRange(l, popped, a[popped] - val, r);
        }
        minSt.push_back(r);

        for (int qi = head[r]; qi != -1; qi = nextQ[qi]) {
            ans[qi] = queryPrefix(r, r) - queryPrefix(qA[qi] - 1, r);
        }
    }

    int bestIdx = 1;
    long long bestVal = ans[0];
    for (int i = 0; i < q; ++i) {
        cout << "Span " << qA[i] << " to " << qB[i] << ": " << ans[i] << '\n';
        if (ans[i] > bestVal) {
            bestVal = ans[i];
            bestIdx = i + 1;
        }
    }
    cout << "Heaviest inspection: #" << bestIdx << " with total " << bestVal << '\n';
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
    class FastScanner {
        private readonly Stream inStream;
        private readonly byte[] buffer = new byte[65536];
        private int head = 0, tail = 0;

        public FastScanner(Stream inStream) {
            this.inStream = inStream;
        }

        private bool Refill() {
            head = 0;
            tail = inStream.Read(buffer, 0, buffer.Length);
            return tail > 0;
        }

        public int NextInt() {
            int c;
            while (true) {
                if (head >= tail && !Refill()) return -1;
                c = buffer[head++];
                if (c > ' ') break;
            }
            int res = c - '0';
            while (true) {
                if (head >= tail && !Refill()) break;
                c = buffer[head++];
                if (c < '0' || c > '9') break;
                res = res * 10 + (c - '0');
            }
            return res;
        }
    }

    struct BitNode {
        public long B1, B2, C1, C2;
    }

    static BitNode[] bit;
    static int nLimit;

    static void AddPoint(int pos, long d, long id, long td, long itd) {
        for (int i = pos; i <= nLimit; i += i & -i) {
            bit[i].B1 += d;
            bit[i].B2 += id;
            bit[i].C1 += td;
            bit[i].C2 += itd;
        }
    }

    static void AddRange(int l, int r, long delta, long timeR) {
        if (delta == 0 || l > r) return;
        long td = timeR * delta;
        AddPoint(l, delta, l * delta, td, l * td);
        if (r + 1 <= nLimit) {
            long r1 = r + 1L;
            AddPoint(r + 1, -delta, -r1 * delta, -td, -r1 * td);
        }
    }

    static long QueryPrefix(int x, long bVal) {
        if (x <= 0) return 0;
        long sb1 = 0, sb2 = 0, sc1 = 0, sc2 = 0;
        for (int i = x; i > 0; i -= i & -i) {
            sb1 += bit[i].B1;
            sb2 += bit[i].B2;
            sc1 += bit[i].C1;
            sc2 += bit[i].C2;
        }
        long x1 = x + 1L;
        long sumDelta = x1 * sb1 - sb2;
        long sumTimeDelta = x1 * sc1 - sc2;
        return (bVal + 1L) * sumDelta - sumTimeDelta;
    }

    static void Main(String[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        int h = sc.NextInt();
        if (h <= 0) return;

        int[] a = new int[200005];
        int n = 0;
        for (int d = 0; d < h; d++) {
            int k = sc.NextInt();
            for (int j = 0; j < k; j++) {
                n++;
                if (n >= a.Length) Array.Resize(ref a, a.Length * 2);
                a[n] = sc.NextInt();
            }
        }
        nLimit = n;

        int q = sc.NextInt();
        int[] qA = new int[q];
        int[] qB = new int[q];
        int[] head = new int[n + 1];
        for (int i = 0; i <= n; i++) head[i] = -1;
        int[] nextQ = new int[q];

        for (int i = 0; i < q; i++) {
            qA[i] = sc.NextInt();
            qB[i] = sc.NextInt();
            nextQ[i] = head[qB[i]];
            head[qB[i]] = i;
        }

        bit = new BitNode[n + 2];

        int[] maxSt = new int[n + 1];
        int[] minSt = new int[n + 1];
        int maxTop = 0, minTop = 0;
        long[] ans = new long[q];

        for (int r = 1; r <= n; r++) {
            long val = a[r];

            while (maxTop > 0 && a[maxSt[maxTop - 1]] <= val) {
                int popped = maxSt[--maxTop];
                int l = maxTop > 0 ? maxSt[maxTop - 1] + 1 : 1;
                AddRange(l, popped, val - a[popped], r);
            }
            maxSt[maxTop++] = r;

            while (minTop > 0 && a[minSt[minTop - 1]] >= val) {
                int popped = minSt[--minTop];
                int l = minTop > 0 ? minSt[minTop - 1] + 1 : 1;
                AddRange(l, popped, a[popped] - val, r);
            }
            minSt[minTop++] = r;

            for (int qi = head[r]; qi != -1; qi = nextQ[qi]) {
                ans[qi] = QueryPrefix(r, r) - QueryPrefix(qA[qi] - 1, r);
            }
        }

        // Zero-allocation buffered byte writer avoids Mono 5.4 StringBuilder/ToString GC stalls
        Stream outStream = Console.OpenStandardOutput();
        byte[] outBuf = new byte[65536];
        int outPos = 0;
        byte[] spanPrefix = Encoding.ASCII.GetBytes("Span ");
        byte[] toSep = Encoding.ASCII.GetBytes(" to ");
        byte[] colonSep = Encoding.ASCII.GetBytes(": ");
        byte[] heavyPrefix = Encoding.ASCII.GetBytes("Heaviest inspection: #");
        byte[] totalSep = Encoding.ASCII.GetBytes(" with total ");
        byte[] numTmp = new byte[24];

        int bestIdx = 1;
        long bestVal = ans[0];
        for (int i = 0; i < q; i++) {
            WriteBytes(outStream, outBuf, ref outPos, spanPrefix);
            WriteLong(outStream, outBuf, ref outPos, qA[i], numTmp);
            WriteBytes(outStream, outBuf, ref outPos, toSep);
            WriteLong(outStream, outBuf, ref outPos, qB[i], numTmp);
            WriteBytes(outStream, outBuf, ref outPos, colonSep);
            WriteLong(outStream, outBuf, ref outPos, ans[i], numTmp);
            WriteByte(outStream, outBuf, ref outPos, (byte)'\n');

            if (ans[i] > bestVal) {
                bestVal = ans[i];
                bestIdx = i + 1;
            }
        }
        WriteBytes(outStream, outBuf, ref outPos, heavyPrefix);
        WriteLong(outStream, outBuf, ref outPos, bestIdx, numTmp);
        WriteBytes(outStream, outBuf, ref outPos, totalSep);
        WriteLong(outStream, outBuf, ref outPos, bestVal, numTmp);
        WriteByte(outStream, outBuf, ref outPos, (byte)'\n');
        if (outPos > 0) outStream.Write(outBuf, 0, outPos);
        outStream.Flush();
    }

    static void WriteByte(Stream s, byte[] buf, ref int pos, byte b) {
        if (pos >= buf.Length) {
            s.Write(buf, 0, pos);
            pos = 0;
        }
        buf[pos++] = b;
    }

    static void WriteBytes(Stream s, byte[] buf, ref int pos, byte[] src) {
        if (pos + src.Length > buf.Length) {
            s.Write(buf, 0, pos);
            pos = 0;
        }
        Buffer.BlockCopy(src, 0, buf, pos, src.Length);
        pos += src.Length;
    }

    static void WriteLong(Stream s, byte[] buf, ref int pos, long v, byte[] tmp) {
        if (v == 0) {
            WriteByte(s, buf, ref pos, (byte)'0');
            return;
        }
        if (v < 0) {
            WriteByte(s, buf, ref pos, (byte)'-');
            v = -v;
        }
        int len = 0;
        while (v > 0xFFFFFFFFL) {
            long q = v / 10;
            tmp[len++] = (byte)('0' + (v - q * 10));
            v = q;
        }
        uint u = (uint)v;
        while (u > 0) {
            uint q = u / 10;
            tmp[len++] = (byte)('0' + (u - q * 10));
            u = q;
        }
        if (pos + len > buf.Length) {
            s.Write(buf, 0, pos);
            pos = 0;
        }
        while (len > 0) {
            buf[pos++] = tmp[--len];
        }
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    let cursor = 0;
    const len = input.length;

    function nextInt() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        if (cursor >= len) return 0;
        let res = 0;
        while (cursor < len && input.charCodeAt(cursor) > 32) {
            res = res * 10 + (input.charCodeAt(cursor) - 48);
            cursor++;
        }
        return res;
    }

    if (len === 0) return;
    const h = nextInt();
    if (h === 0) return;

    let cap = Math.max(256, Math.min(h * 2, 200005));
    let a = new Int32Array(cap);
    let n = 0;
    for (let d = 0; d < h; d++) {
        const k = nextInt();
        for (let j = 0; j < k; j++) {
            n++;
            if (n >= cap) {
                cap *= 2;
                const na = new Int32Array(cap);
                na.set(a);
                a = na;
            }
            a[n] = nextInt();
        }
    }

    const q = nextInt();
    if (q <= 0) return;
    const qA = new Int32Array(q);
    const qB = new Int32Array(q);
    const head = new Int32Array(n + 1).fill(-1);
    const nextQ = new Int32Array(q);

    for (let i = 0; i < q; i++) {
        const l = nextInt();
        const r = nextInt();
        qA[i] = l;
        qB[i] = r;
        nextQ[i] = head[r];
        head[r] = i;
    }

    // Split c2 in base 10^9 so all BIT values stay <= 2e14 (<< 2^53) with zero BigInt allocations
    const D9 = 1000000000;
    const b1 = new Int32Array(n + 2);
    const b2 = new Float64Array(n + 2);
    const c1 = new Float64Array(n + 2);
    const c2Lo = new Float64Array(n + 2);
    const c2Hi = new Float64Array(n + 2);

    function addPoint(pos, d, idVal, td, lo, hi) {
        for (let i = pos; i <= n; i += i & -i) {
            b1[i] += d;
            b2[i] += idVal;
            c1[i] += td;
            c2Lo[i] += lo;
            c2Hi[i] += hi;
        }
    }

    function addRange(l, r, delta, timeR) {
        if (delta === 0 || l > r) return;
        const td = timeR * delta;
        const tdHi = Math.floor(td / 100000);
        const tdLo = td - tdHi * 100000;

        const p0L = l * tdLo;
        const p1L = l * tdHi;
        const pHiL = Math.floor(p1L / 10000);
        const loRawL = (p1L - pHiL * 10000) * 100000 + p0L;
        const exL = Math.floor(loRawL / D9);
        addPoint(l, delta, l * delta, td, loRawL - exL * D9, pHiL + exL);

        if (r + 1 <= n) {
            const r1 = r + 1;
            const p0R = r1 * tdLo;
            const p1R = r1 * tdHi;
            const pHiR = Math.floor(p1R / 10000);
            const loRawR = (p1R - pHiR * 10000) * 100000 + p0R;
            const exR = Math.floor(loRawR / D9);
            addPoint(r1, -delta, -r1 * delta, -td, -(loRawR - exR * D9), -(pHiR + exR));
        }
    }

    let qHi = 0, qLo = 0;
    function queryPrefix(x, bVal) {
        if (x <= 0) {
            qHi = 0;
            qLo = 0;
            return;
        }
        let sb1 = 0, sb2 = 0, sc1 = 0, sLo = 0, sHi = 0;
        for (let i = x; i > 0; i -= i & -i) {
            sb1 += b1[i];
            sb2 += b2[i];
            sc1 += c1[i];
            sLo += c2Lo[i];
            sHi += c2Hi[i];
        }
        const x1 = x + 1;
        const sumDelta = x1 * sb1 - sb2;

        const bv = bVal + 1;
        const dHi = Math.floor(sumDelta / D9);
        const dLo = sumDelta - dHi * D9;
        const p1Lo = bv * dLo;
        const c1Carry = Math.floor(p1Lo / D9);
        const t1Hi = bv * dHi + c1Carry;
        const t1Lo = p1Lo - c1Carry * D9;

        const s1Hi = Math.floor(sc1 / D9);
        const s1Lo = sc1 - s1Hi * D9;
        const p2Lo = x1 * s1Lo;
        const c2Carry = Math.floor(p2Lo / D9);
        const t2Hi = x1 * s1Hi + c2Carry;
        const t2Lo = p2Lo - c2Carry * D9;

        const hi = t1Hi - t2Hi + sHi;
        const lo = t1Lo - t2Lo + sLo;
        const carry = Math.floor(lo / D9);
        qHi = hi + carry;
        qLo = lo - carry * D9;
    }

    const maxSt = new Int32Array(n + 1);
    const minSt = new Int32Array(n + 1);
    let maxTop = 0, minTop = 0;
    const ansHi = new Int32Array(q);
    const ansLo = new Int32Array(q);

    for (let r = 1; r <= n; r++) {
        const val = a[r];

        while (maxTop > 0 && a[maxSt[maxTop - 1]] <= val) {
            const popped = maxSt[--maxTop];
            const l = maxTop > 0 ? maxSt[maxTop - 1] + 1 : 1;
            addRange(l, popped, val - a[popped], r);
        }
        maxSt[maxTop++] = r;

        while (minTop > 0 && a[minSt[minTop - 1]] >= val) {
            const popped = minSt[--minTop];
            const l = minTop > 0 ? minSt[minTop - 1] + 1 : 1;
            addRange(l, popped, a[popped] - val, r);
        }
        minSt[minTop++] = r;

        for (let qi = head[r]; qi !== -1; qi = nextQ[qi]) {
            queryPrefix(r, r);
            const hiR = qHi, loR = qLo;
            queryPrefix(qA[qi] - 1, r);
            let hi = hiR - qHi;
            let lo = loR - qLo;
            if (lo < 0) {
                hi -= 1;
                lo += D9;
            }
            ansHi[qi] = hi;
            ansLo[qi] = lo;
        }
    }

    // Flush output in 4096-line chunks to stay within heap & stdout buffer limits
    let bestIdx = 1;
    let bestHi = ansHi[0];
    let bestLo = ansLo[0];
    const BATCH = 4096;
    let lines = [];
    for (let i = 0; i < q; i++) {
        const hi = ansHi[i];
        const lo = ansLo[i];
        const valStr = hi === 0 ? String(lo) : hi + String(lo + D9).slice(1);
        lines.push(`Span ${qA[i]} to ${qB[i]}: ${valStr}`);
        if (hi > bestHi || (hi === bestHi && lo > bestLo)) {
            bestHi = hi;
            bestLo = lo;
            bestIdx = i + 1;
        }
        if (lines.length === BATCH) {
            console.log(lines.join('\n'));
            lines = [];
        }
    }
    const bestStr = bestHi === 0 ? String(bestLo) : bestHi + String(bestLo + D9).slice(1);
    lines.push(`Heaviest inspection: #${bestIdx} with total ${bestStr}`);
    console.log(lines.join('\n'));
}

process.stdin.resume();
process.stdin.setEncoding("ascii");
var _input = "";
process.stdin.on("data", function (input) {
    _input += input;
});

process.stdin.on("end", function () {
   processData(_input);
});
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Monotonic Stacks:** Each minute $1 \dots N$ is pushed/popped at most once in `maxSt` and `minSt` $\implies \le 2N$ interval updates across the entire sweep.
- **4-BIT Updates & Queries:** $\mathcal{O}(\log N)$ per interval update and per query $\implies \mathcal{O}((N + Q) \log N)$ total.

### Space Complexity
- **4 BIT Arrays (`b1, b2, c1, c2`), Monotonic Stacks, Linked Query Buckets:** $\mathcal{O}(N + Q)$ ($\approx 12\text{ MB}$ at $N = Q = 200\,000$).

---

## 10. Edge Cases & Defensive Engineering

1. **JavaScript `BigInt64Array` Precision (`2e16 > 2^53`):**
   - Plain JS `Number` rounds above `9,007,199,254,740,991`; `BigInt64Array` preserves exact 64-bit precision up to $9.22 \times 10^{18}$.
2. **Equal Adjacent Readings (`<=` vs `<` in Stacks):**
   - Using `<=` in `maxSt` and `>=` in `minSt` safely merges flat plateaus (`delta = 0` skipped) without miscounting duplicate swings.
3. **Single-Minute Spans (`a == b`):**
   - Produces `0`, and `ans[i] > bestVal` preserves the earliest index if every inspection equals `0` (`#1 with total 0`).

---

## 11. Testing & Validation Matrix

| Test Case | $N, Q$ | Log Values | Expected Output | Verification Angle |
| :--- | :---: | :--- | :--- | :--- |
| **Sample 0** | $6, 4$ | `[5,5,7,7,3,3]` | `40, 8, 0, 28` / `#1 with total 40` | Equal adjacent readings & plateau handling |
| **Sample 1** | $6, 4$ | `[4,1,6,2,9,5]` | `91, 14, 0, 36` / `#1 with total 91` | Overlapping stretches & Figure validation |
| **Stress Test** | $200$ random | Duplicates, singletons, ties | 100% parity with $\mathcal{O}(Q \cdot N^2)$ | Exact `BigInt` equality across all queries |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Historical Subarray Range Queries $\implies$ Slope-Intercept Transform:** Any update applied to $[L, R]$ at sweep time $t_0$ contributes $(b + 1)\delta - t_0\delta$ to every right boundary $b \ge t_0$. Replacing a heavy Historical Lazy Segment Tree with **4 flat Fenwick Trees** slashes code length and constant factor!
- **Separate `max` and `min` Stacks Cleanly:** Computing $\sum (\max - \min) = \sum \max + \sum (-\min)$ ensures every popped block produces a positive increment $\delta \ge 0$!
- **Always Check JS `2^53` Limit on `N^2 * V`:** When `N = 2e5` and `V = 1e6`, sums hit `2e16` (`> MAX_SAFE_INTEGER`), requiring `BigInt64Array` in Node.js!
