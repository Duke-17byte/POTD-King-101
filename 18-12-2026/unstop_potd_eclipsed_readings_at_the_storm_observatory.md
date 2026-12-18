# Unstop Problem of the Day: Eclipsed Readings at the Storm Observatory

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Coordinate Compression, Fenwick Tree (Binary Indexed Tree), Sweepline, 2D Dominance Counting, Bit-Packed Sorting
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Atlassian)

---

## 1. Problem Statement

You are given $N$ weather bulletins arriving chronologically ($1 \le N \le 200\,000$). Each bulletin $i$ ($0 \le i < N$) has:
- `label[i]`: identifier string of `1..11` non-space characters *(distinct bulletins may share identical labels)*.
- `temp[i]`: integer temperature ($-10^9 \le \text{temp}[i] \le 10^9$).
- `pres[i]`: positive integer air pressure ($1 \le \text{pres}[i] \le 10^9$).

Bulletin $j$ **eclipses** bulletin $i$ if and only if **both** inequalities hold **strictly**:
$$\text{temp}[j] > \text{temp}[i] \quad \text{AND} \quad \text{pres}[j] < \text{pres}[i]$$
*(Equal temperatures or equal pressures produce **no eclipse**.)*

For the morning report, output two lines:
1. Space-separated eclipse counts for every bulletin in **original arrival order**.
2. **`Most eclipsed: <label> <count>`**, choosing the **earliest arrival** if multiple bulletins tie for the maximum count.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6
A1 30 1000
A2 25 1010
A3 25 990
A4 18 1005
A5 30 1020
A6 10 1000
```

#### Output:
```text
0 1 0 2 0 1
Most eclipsed: A4 2
```

#### Direct Dominance Breakdown:
- `A1 (30, 1000)` & `A5 (30, 1020)` share the highest temperature `30` $\implies$ `0` eclipses.
- `A3 (25, 990)` has strictly lower pressure than `A1 (1000)` and `A5 (1020)` $\implies$ `0` eclipses.
- `A2 (25, 1010)` is eclipsed only by `A1 (30, 1000)` (`30 > 25` and `1000 < 1010`; `A5` has `1020 > 1010`) $\implies$ `1`.
- `A4 (18, 1005)` is eclipsed by `A1 (30, 1000)` and `A3 (25, 990)` $\implies$ **`2` (Most eclipsed!)**.
- `A6 (10, 1000)` is eclipsed only by `A3 (25, 990)` (`A1` has equal pressure `1000 == 1000`, so NO eclipse!) $\implies$ `1`.

---

### Example 2 (Sample Testcase 1 — Equal Readings & Tie-Breaking)

#### Input:
```text
4
N7 5 800
N8 5 800
N9 5 900
N3 9 700
```

#### Output:
```text
1 1 1 0
Most eclipsed: N7 1
```

#### Explanation:
- Only `N3 (9, 700)` is strictly warmer than `N7, N8, N9` (`9 > 5`) with strictly lower pressure (`700 < 800, 900`).
- `N7, N8, N9` share temperature `5`, so none eclipse each other (`[1, 1, 1, 0]`).
- Three bulletins tie at `1`, so the **earliest arrival (`N7`)** is reported.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Bulletins ($N$) | $1 \le N \le 200\,000$ | Comparing all pairs takes $\mathcal{O}(N^2) \approx 4 \times 10^{10}$ checks (**TLE**). Need $\mathcal{O}(N \log N)$. |
| Temperature & Pressure | $\pm 10^9$ | Values are huge & sparse (and `temp` can be negative!), so **coordinate-compress** pressures to `1..U` ($U \le N$). |
| Ties in `temp` or `pres` | Explicitly common | Both inequalities are **strict** (`>` and `<`), so equal-temperature groups must be queried **before** insertion into the BIT! |
| Duplicate Labels | Allowed | Never key bulletins by `label` string! Always track bulletins by arrival index `0 .. N - 1`. |

---

## 4. Visual Architecture: Temperature Sweepline + Coordinate-Compressed Fenwick Tree

Counting pairs $(j, i)$ with $T_j > T_i$ and $P_j < P_i$ is a classic **2D Strict Dominance Counting** problem.

```text
  Step 1: Coordinate-Compress Pressures P[0..N-1] -> pRank[0..N-1] in [1 .. U]
          (Equal pressures receive the exact same pRank!)

  Step 2: Sort indices by Temperature DESCENDING
          and process in EQUAL-TEMPERATURE BATCHES [start .. end):

          ┌─────────────────────────────────────────────────────────────┐
          │ All items currently in Fenwick Tree (BIT) have temp > T_cur │
          └─────────────────────────────────────────────────────────────┘
                │
                ├─► Phase A (Query Batch):
                │     For every idx in [start .. end):
                │       ans[idx] = BIT.query(pRank[idx] - 1)
                │       (strictly warmer T > T_cur AND strictly lower pRank < pRank[idx])
                │
                └─► Phase B (Insert Batch):
                      For every idx in [start .. end):
                        BIT.add(pRank[idx], +1)
```

### Why Batching Equal Temperatures + Querying `pRank - 1` Is Bulletproof
- **Strict Temperature (`T_j > T_i`):** Every bulletin with the same temperature `T` finishes Phase A (querying) before *any* of them enters Phase B (inserting). Thus equal-temperature bulletins never see one another in the BIT!
- **Strict Pressure (`P_j < P_i`):** Querying `pRank[idx] - 1` excludes `pRank[idx]`, so equal-pressure bulletins never count each other!
- **Primitive Bit-Packing (`SHIFT = 20`):** Packing `(P[i] << 20) | i` and `((10^9 - T[i]) << 20) | i` into 64-bit integers lets every language sort primitives natively with zero comparator/tuple overhead!

---

## 5. Step-by-Step Simulation Table (Sample Testcase 0)

First, pressures `{990, 1000, 1005, 1010, 1020}` compress to ranks `{1, 2, 3, 4, 5}`:
- `A1 (0)`: `(T=30, pRank=2)`
- `A5 (4)`: `(T=30, pRank=5)`
- `A2 (1)`: `(T=25, pRank=4)`
- `A3 (2)`: `(T=25, pRank=1)`
- `A4 (3)`: `(T=18, pRank=3)`
- `A6 (5)`: `(T=10, pRank=2)`

Sweeping by **Temperature Descending**:

| Temp Batch | Indices (`idx: pRank`) | Query `BIT(pRank - 1)` Before Insert | Active `pRank`s in BIT After Batch |
| :-: | :--- | :--- | :--- |
| **`T = 30`** | `A1(0): 2`, `A5(4): 5` | `ans[0] = 0`, `ans[4] = 0` | `{2, 5}` |
| **`T = 25`** | `A2(1): 4`, `A3(2): 1` | `BIT(3) -> 1` (`ans[1]=1`), `BIT(0) -> 0` (`ans[2]=0`) | `{1, 2, 4, 5}` |
| **`T = 18`** | `A4(3): 3` | `BIT(2) -> 2` (`ans[3]=2`, from ranks `1, 2`) | `{1, 2, 3, 4, 5}` |
| **`T = 10`** | `A6(5): 2` | `BIT(1) -> 1` (`ans[5]=1`, from rank `1` only!) | `{1, 2, 2, 3, 4, 5}` |

Re-assembling `ans[0..5]` in original arrival order gives **`0 1 0 2 0 1`**, and max index is `3` (`Most eclipsed: A4 2`).

---

## 6. Flowchart of Optimal Algorithm

```mermaid
flowchart TD
    Start(["Read N bulletins: label[i], T[i], P[i]"]) --> Pack["Pack pKeys[i] = (P[i] << 20) | i<br/>Pack tKeys[i] = ((10^9 - T[i]) << 20) | i"]
    Pack --> Sort["Sort pKeys[] and tKeys[] natively"]
    Sort --> Compress["Assign 1-based compressed pressure rank pRank[0..N-1] in [1..rank]"]
    Compress --> InitBIT["Initialize Fenwick Tree bit[1..rank] = 0"]
    InitBIT --> Group{"More groups in tKeys[]?"}
    Group -- "No" --> ScanMax["Scan ans[0..N-1] for earliest max count"]
    Group -- "Yes" --> Slice["Find equal-temperature slice [k .. end)"]
    Slice --> QLoop["For m in [k..end): ans[idx] = BIT.query(pRank[idx] - 1)"]
    QLoop --> ALoop["For m in [k..end): BIT.add(pRank[idx], +1)"]
    ALoop --> Group
    ScanMax --> Print["Print ans[] and 'Most eclipsed: label[best] ans[best]'"]

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Print fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Pairwise Double Loop ($\mathcal{O}(N^2)$ Time, $\mathcal{O}(N)$ Space)
Compare every bulletin `i` directly against all `j = 0 .. N - 1`, incrementing `ans[i]` whenever `T[j] > T[i] && P[j] < P[i]`.
- **Why it fails:** $N = 200{,}000 \implies 4 \times 10^{10}$ checks (**TLE**).

---

### Method 2: Better — Sort + Balanced BST / Merge-Sort Tree ($\mathcal{O}(N \log^2 N)$ Time, $\mathcal{O}(N \log N)$ Space)
Sort by temperature descending and query an order-statistic tree / Merge-Sort Tree.
- **Why we can do better:** Coordinate compression + a flat Fenwick Tree avoids dynamic nodes and eliminates a $\log N$ factor.

---

### Method 3: Gold-Standard Pro — Bit-Packed Sort + Coordinate-Compressed Fenwick Tree ($\mathcal{O}(N \log N)$ Time, $\mathcal{O}(N)$ Space)

```text
ALGORITHM EclipsedReadingsPro(labels, T, P):
    Pack pKeys[i] = (P[i] << 20) | i
    Pack tKeys[i] = ((10^9 - T[i]) << 20) | i
    Sort(pKeys), Sort(tKeys)

    Assign 1-based compressed ranks pRank[idx] = 1 .. rank from sorted pKeys
    bit = array of size (rank + 1) filled with 0

    k = 0
    WHILE k < N:
        end = first index > k with different temperature in tKeys
        // Phase A: query strictly smaller pressure before inserting same-temp items
        FOR m FROM k TO end - 1:
            idx = tKeys[m] & MASK
            ans[idx] = BIT_Query(bit, pRank[idx] - 1)
        // Phase B: insert entire equal-temperature batch
        FOR m FROM k TO end - 1:
            idx = tKeys[m] & MASK
            BIT_Add(bit, pRank[idx], 1)
        k = end

    bestIdx = earliest index maximizing ans[i]
    Print ans[0..N-1] and "Most eclipsed: " + labels[bestIdx] + " " + ans[bestIdx]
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

        String nextToken() throws IOException {
            int c = readByte();
            while (c >= 0 && c <= ' ') c = readByte();
            if (c < 0) return "";
            StringBuilder sb = new StringBuilder(12);
            while (c > ' ') {
                sb.append((char) c);
                c = readByte();
            }
            return sb.toString();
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

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int N = fs.nextInt();
        if (N <= 0) return;

        final int SHIFT = 20;
        final long MASK = (1L << SHIFT) - 1L;
        final long TEMP_OFFSET = 1_000_000_000L;

        String[] labels = new String[N];
        long[] pKeys = new long[N];
        long[] tKeys = new long[N];

        for (int i = 0; i < N; i++) {
            labels[i] = fs.nextToken();
            int t = fs.nextInt();
            int p = fs.nextInt();
            pKeys[i] = ((long) p << SHIFT) | i;
            tKeys[i] = ((TEMP_OFFSET - t) << SHIFT) | i;
        }

        // Primitive dual-pivot quicksort (zero boxing)
        Arrays.sort(pKeys);
        Arrays.sort(tKeys);

        // Coordinate-compress pressures into 1..rank
        int[] pRank = new int[N];
        int rank = 0;
        long prevP = -1L;
        for (int k = 0; k < N; k++) {
            long key = pKeys[k];
            long p = key >>> SHIFT;
            int idx = (int) (key & MASK);
            if (p != prevP) {
                rank++;
                prevP = p;
            }
            pRank[idx] = rank;
        }

        int[] bit = new int[rank + 1];
        int[] ans = new int[N];

        int k = 0;
        while (k < N) {
            long groupNegT = tKeys[k] >>> SHIFT;
            int end = k + 1;
            while (end < N && (tKeys[end] >>> SHIFT) == groupNegT) {
                end++;
            }

            // 1. Query strictly lower pressures before inserting this temperature group
            for (int m = k; m < end; m++) {
                int idx = (int) (tKeys[m] & MASK);
                int x = pRank[idx] - 1;
                int sum = 0;
                while (x > 0) {
                    sum += bit[x];
                    x -= x & -x;
                }
                ans[idx] = sum;
            }

            // 2. Insert entire equal-temperature group into BIT
            for (int m = k; m < end; m++) {
                int idx = (int) (tKeys[m] & MASK);
                int x = pRank[idx];
                while (x <= rank) {
                    bit[x]++;
                    x += x & -x;
                }
            }

            k = end;
        }

        int bestIdx = 0;
        StringBuilder out = new StringBuilder(N * 6 + 40);
        for (int i = 0; i < N; i++) {
            if (i > 0) out.append(' ');
            out.append(ans[i]);
            if (ans[i] > ans[bestIdx]) {
                bestIdx = i;
            }
        }
        out.append('\n')
           .append("Most eclipsed: ")
           .append(labels[bestIdx])
           .append(' ')
           .append(ans[bestIdx])
           .append('\n');

        System.out.print(out.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys


def main():
    tokens = sys.stdin.buffer.read().split() if hasattr(sys.stdin, "buffer") else sys.stdin.read().split()
    if not tokens:
        return

    n = int(tokens[0])
    if n <= 0:
        return

    SHIFT = 20
    MASK = (1 << SHIFT) - 1

    labels = [None] * n
    p_keys = [0] * n
    t_keys = [0] * n

    ptr = 1
    for i in range(n):
        labels[i] = tokens[ptr]
        t = int(tokens[ptr + 1])
        p = int(tokens[ptr + 2])
        ptr += 3
        p_keys[i] = (p << SHIFT) | i
        t_keys[i] = ((-t) << SHIFT) | i
    del tokens

    # Native C Timsort on flat integers
    p_keys.sort()
    t_keys.sort()

    # Coordinate-compress pressures into 1..rank
    p_rank = [0] * n
    rank = 0
    prev_p = -1
    for key in p_keys:
        p = key >> SHIFT
        if p != prev_p:
            rank += 1
            prev_p = p
        p_rank[key & MASK] = rank
    del p_keys

    bit = [0] * (rank + 1)
    ans = [0] * n

    k = 0
    while k < n:
        group_neg_t = t_keys[k] >> SHIFT
        end = k + 1
        while end < n and (t_keys[end] >> SHIFT) == group_neg_t:
            end += 1

        # 1. Query strictly lower pressures before inserting equal-temperature batch
        for m in range(k, end):
            idx = t_keys[m] & MASK
            x = p_rank[idx] - 1
            s = 0
            while x > 0:
                s += bit[x]
                x -= x & -x
            ans[idx] = s

        # 2. Insert entire batch into BIT
        for m in range(k, end):
            idx = t_keys[m] & MASK
            x = p_rank[idx]
            while x <= rank:
                bit[x] += 1
                x += x & -x

        k = end

    best_idx = 0
    for i in range(1, n):
        if ans[i] > ans[best_idx]:
            best_idx = i

    lbl = labels[best_idx]
    if isinstance(lbl, (bytes, bytearray)):
        lbl = lbl.decode()

    sys.stdout.write(" ".join(map(str, ans)) + f"\nMost eclipsed: {lbl} {ans[best_idx]}\n")


if __name__ == "__main__":
    main()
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

static inline void next_label(char *dst) {
    int c = read_char();
    while (c >= 0 && c <= ' ') c = read_char();
    int len = 0;
    while (c > ' ') {
        if (len < 11) dst[len++] = (char)c;
        c = read_char();
    }
    dst[len] = '\0';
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
    int val = 0;
    while (c > ' ') {
        val = val * 10 + (c - '0');
        c = read_char();
    }
    return val * sign;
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

static inline void write_uint(int v) {
    char tmp[16];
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

static int cmp_ll(const void *a, const void *b) {
    long long x = *(const long long *)a;
    long long y = *(const long long *)b;
    return (x > y) - (x < y);
}

int main(void) {
    int N = next_int();
    if (N <= 0) return 0;

    const int SHIFT = 20;
    const long long MASK = (1LL << SHIFT) - 1LL;
    const long long TEMP_OFFSET = 1000000000LL;

    char (*labels)[12] = malloc((size_t)N * sizeof(*labels));
    long long *pKeys = (long long *)malloc((size_t)N * sizeof(long long));
    long long *tKeys = (long long *)malloc((size_t)N * sizeof(long long));

    for (int i = 0; i < N; i++) {
        next_label(labels[i]);
        int t = next_int();
        int p = next_int();
        pKeys[i] = ((long long)p << SHIFT) | i;
        tKeys[i] = ((TEMP_OFFSET - t) << SHIFT) | i;
    }

    qsort(pKeys, (size_t)N, sizeof(long long), cmp_ll);
    qsort(tKeys, (size_t)N, sizeof(long long), cmp_ll);

    int *pRank = (int *)malloc((size_t)N * sizeof(int));
    int rank = 0;
    long long prevP = -1;
    for (int k = 0; k < N; k++) {
        long long key = pKeys[k];
        long long p = key >> SHIFT;
        int idx = (int)(key & MASK);
        if (p != prevP) {
            rank++;
            prevP = p;
        }
        pRank[idx] = rank;
    }

    int *bit = (int *)calloc((size_t)(rank + 1), sizeof(int));
    int *ans = (int *)malloc((size_t)N * sizeof(int));

    int k = 0;
    while (k < N) {
        long long groupNegT = tKeys[k] >> SHIFT;
        int end = k + 1;
        while (end < N && (tKeys[end] >> SHIFT) == groupNegT) {
            end++;
        }

        for (int m = k; m < end; m++) {
            int idx = (int)(tKeys[m] & MASK);
            int x = pRank[idx] - 1;
            int sum = 0;
            while (x > 0) {
                sum += bit[x];
                x -= x & -x;
            }
            ans[idx] = sum;
        }

        for (int m = k; m < end; m++) {
            int idx = (int)(tKeys[m] & MASK);
            int x = pRank[idx];
            while (x <= rank) {
                bit[x]++;
                x += x & -x;
            }
        }

        k = end;
    }

    int bestIdx = 0;
    for (int i = 0; i < N; i++) {
        if (i > 0) write_bytes(" ", 1);
        write_uint(ans[i]);
        if (ans[i] > ans[bestIdx]) bestIdx = i;
    }
    write_bytes("\nMost eclipsed: ", 16);
    write_bytes(labels[bestIdx], (int)strlen(labels[bestIdx]));
    write_bytes(" ", 1);
    write_uint(ans[bestIdx]);
    write_bytes("\n", 1);
    flush_out();

    free(labels);
    free(pKeys);
    free(tKeys);
    free(pRank);
    free(bit);
    free(ans);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <cstdio>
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

static inline void nextLabel(string& dst) {
    dst.clear();
    int c = readChar();
    while (c >= 0 && c <= ' ') c = readChar();
    while (c > ' ') {
        dst.push_back(static_cast<char>(c));
        c = readChar();
    }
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
    int val = 0;
    while (c > ' ') {
        val = val * 10 + (c - '0');
        c = readChar();
    }
    return val * sign;
}

static inline void appendUInt(string& out, int v) {
    char tmp[16];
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

    constexpr int SHIFT = 20;
    constexpr long long MASK = (1LL << SHIFT) - 1LL;
    constexpr long long TEMP_OFFSET = 1000000000LL;

    vector<string> labels(N);
    vector<long long> pKeys(N), tKeys(N);

    for (int i = 0; i < N; ++i) {
        nextLabel(labels[i]);
        int t = nextInt();
        int p = nextInt();
        pKeys[i] = (static_cast<long long>(p) << SHIFT) | i;
        tKeys[i] = ((TEMP_OFFSET - t) << SHIFT) | i;
    }

    sort(pKeys.begin(), pKeys.end());
    sort(tKeys.begin(), tKeys.end());

    vector<int> pRank(N);
    int rank = 0;
    long long prevP = -1;
    for (int k = 0; k < N; ++k) {
        long long key = pKeys[k];
        long long p = key >> SHIFT;
        int idx = static_cast<int>(key & MASK);
        if (p != prevP) {
            ++rank;
            prevP = p;
        }
        pRank[idx] = rank;
    }

    vector<int> bit(rank + 1, 0), ans(N, 0);

    int k = 0;
    while (k < N) {
        long long groupNegT = tKeys[k] >> SHIFT;
        int end = k + 1;
        while (end < N && (tKeys[end] >> SHIFT) == groupNegT) {
            ++end;
        }

        for (int m = k; m < end; ++m) {
            int idx = static_cast<int>(tKeys[m] & MASK);
            int x = pRank[idx] - 1;
            int sum = 0;
            while (x > 0) {
                sum += bit[x];
                x -= x & -x;
            }
            ans[idx] = sum;
        }

        for (int m = k; m < end; ++m) {
            int idx = static_cast<int>(tKeys[m] & MASK);
            int x = pRank[idx];
            while (x <= rank) {
                ++bit[x];
                x += x & -x;
            }
        }

        k = end;
    }

    int bestIdx = 0;
    string out;
    out.reserve(static_cast<size_t>(N) * 6 + 64);
    for (int i = 0; i < N; ++i) {
        if (i > 0) out.push_back(' ');
        appendUInt(out, ans[i]);
        if (ans[i] > ans[bestIdx]) bestIdx = i;
    }
    out.append("\nMost eclipsed: ");
    out.append(labels[bestIdx]);
    out.push_back(' ');
    appendUInt(out, ans[bestIdx]);
    out.push_back('\n');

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

        public string NextToken() {
            int c = ReadByte();
            while (c >= 0 && c <= ' ') c = ReadByte();
            if (c < 0) return "";
            StringBuilder sb = new StringBuilder(12);
            while (c > ' ') {
                sb.Append((char)c);
                c = ReadByte();
            }
            return sb.ToString();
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

    static void Main(String[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int N = reader.NextInt();
        if (N <= 0) return;

        const int SHIFT = 20;
        const long MASK = (1L << SHIFT) - 1L;
        const long TEMP_OFFSET = 1000000000L;

        string[] labels = new string[N];
        long[] pKeys = new long[N];
        long[] tKeys = new long[N];

        for (int i = 0; i < N; i++) {
            labels[i] = reader.NextToken();
            int t = reader.NextInt();
            int p = reader.NextInt();
            pKeys[i] = ((long)p << SHIFT) | (long)i;
            tKeys[i] = ((TEMP_OFFSET - t) << SHIFT) | (long)i;
        }

        Array.Sort(pKeys);
        Array.Sort(tKeys);

        int[] pRank = new int[N];
        int rank = 0;
        long prevP = -1L;
        for (int k = 0; k < N; k++) {
            long key = pKeys[k];
            long p = (long)((ulong)key >> SHIFT);
            int idx = (int)(key & MASK);
            if (p != prevP) {
                rank++;
                prevP = p;
            }
            pRank[idx] = rank;
        }

        int[] bit = new int[rank + 1];
        int[] ans = new int[N];

        int kIdx = 0;
        while (kIdx < N) {
            long groupNegT = (long)((ulong)tKeys[kIdx] >> SHIFT);
            int end = kIdx + 1;
            while (end < N && (long)((ulong)tKeys[end] >> SHIFT) == groupNegT) {
                end++;
            }

            for (int m = kIdx; m < end; m++) {
                int idx = (int)(tKeys[m] & MASK);
                int x = pRank[idx] - 1;
                int sum = 0;
                while (x > 0) {
                    sum += bit[x];
                    x -= x & -x;
                }
                ans[idx] = sum;
            }

            for (int m = kIdx; m < end; m++) {
                int idx = (int)(tKeys[m] & MASK);
                int x = pRank[idx];
                while (x <= rank) {
                    bit[x]++;
                    x += x & -x;
                }
            }

            kIdx = end;
        }

        int bestIdx = 0;
        StringBuilder outSb = new StringBuilder(N * 6 + 40);
        for (int i = 0; i < N; i++) {
            if (i > 0) outSb.Append(' ');
            outSb.Append(ans[i]);
            if (ans[i] > ans[bestIdx]) {
                bestIdx = i;
            }
        }
        outSb.Append('\n')
             .Append("Most eclipsed: ")
             .Append(labels[bestIdx])
             .Append(' ')
             .Append(ans[bestIdx])
             .Append('\n');

        Console.Write(outSb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const len = input.length;
    let ptr = 0;

    function nextToken() {
        while (ptr < len && input.charCodeAt(ptr) <= 32) ptr++;
        const start = ptr;
        while (ptr < len && input.charCodeAt(ptr) > 32) ptr++;
        return input.slice(start, ptr);
    }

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

    // BASE = 2^20 (> 200,000); max key ~ 2.097e15 < Number.MAX_SAFE_INTEGER (~9e15)
    const BASE = 1048576;
    const TEMP_OFFSET = 1000000000;

    const labels = new Array(N);
    const pKeys = new Float64Array(N);
    const tKeys = new Float64Array(N);

    for (let i = 0; i < N; i++) {
        labels[i] = nextToken();
        const t = nextInt();
        const p = nextInt();
        pKeys[i] = p * BASE + i;
        tKeys[i] = (TEMP_OFFSET - t) * BASE + i;
    }

    // Native TypedArray numeric sort (ascending P, ascending (TEMP_OFFSET - T) = descending T)
    pKeys.sort();
    tKeys.sort();

    const pRank = new Int32Array(N);
    let rank = 0;
    let prevP = -1;
    for (let k = 0; k < N; k++) {
        const key = pKeys[k];
        const idx = key % BASE;
        const p = (key - idx) / BASE;
        if (p !== prevP) {
            rank++;
            prevP = p;
        }
        pRank[idx] = rank;
    }

    const bit = new Int32Array(rank + 1);
    const ans = new Int32Array(N);

    let k = 0;
    while (k < N) {
        const firstKey = tKeys[k];
        const firstIdx = firstKey % BASE;
        const groupNegT = (firstKey - firstIdx) / BASE;

        let end = k + 1;
        while (end < N) {
            const ek = tKeys[end];
            const eIdx = ek % BASE;
            if ((ek - eIdx) / BASE !== groupNegT) break;
            end++;
        }

        // 1. Query strictly lower pressures before inserting equal-temperature batch
        for (let m = k; m < end; m++) {
            const idx = tKeys[m] % BASE;
            let x = pRank[idx] - 1;
            let sum = 0;
            while (x > 0) {
                sum += bit[x];
                x -= x & -x;
            }
            ans[idx] = sum;
        }

        // 2. Insert batch into Fenwick Tree
        for (let m = k; m < end; m++) {
            const idx = tKeys[m] % BASE;
            let x = pRank[idx];
            while (x <= rank) {
                bit[x]++;
                x += x & -x;
            }
        }

        k = end;
    }

    let bestIdx = 0;
    const outNums = new Array(N);
    for (let i = 0; i < N; i++) {
        outNums[i] = ans[i];
        if (ans[i] > ans[bestIdx]) {
            bestIdx = i;
        }
    }

    process.stdout.write(outNums.join(" ") + `\nMost eclipsed: ${labels[bestIdx]} ${ans[bestIdx]}\n`);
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
| **Naive Pairwise Check** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N)$ | Times out for $N = 200\,000$. |
| **Balanced BST / Merge-Sort Tree** | $\mathcal{O}(N \log^2 N)$ | $\mathcal{O}(N \log N)$ | Higher memory & pointer overhead. |
| **Bit-Packed Sort + Coordinate-Compressed BIT (Pro)** | **$\mathcal{O}(N \log N)$** | **$\mathcal{O}(N)$** | **Optimal:** Primitive sorts + cache-friendly BIT. |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Equal temperatures (`T_j == T_i`)** | Counting same-temperature bulletins if inserted one-by-one. | Batches all equal-temperature bulletins together: queries Phase A run completely before any Phase B insertion! |
| **Equal pressures (`P_j == P_i`)** | Counting equal-pressure bulletins on `query(pRank)`. | Queries **`pRank[idx] - 1`**, strictly excluding equal pressure ranks. |
| **Negative temperatures** | Bit-packing negative `T` directly as unsigned breaks sort order. | Maps temperature to `1_000_000_000 - T >= 0` (always non-negative in `[0, 2e9]`). |
| **Duplicate station labels** | Using a `Map<label, count>` merges distinct bulletins from the same station. | Stores per-bulletin answers by arrival index `0 .. N - 1`, using `labels[i]` only for final printing. |
| **All counts equal (`0` or tied max)** | Returning wrong tie-breaker if `>=` is used instead of `>`. | Uses strict `ans[i] > ans[bestIdx]` from `0` to `N - 1`, keeping the **earliest arrival** on ties. |

---

## 11. Key Takeaways

1. **Batching handles strict 2D dominance effortlessly:** Sorting descending on the 1st coordinate and processing equal-key batches via *Query-All $\to$ Insert-All* turns `>= / <=` Fenwick Trees into strict `> / <` queries!
2. **Coordinate-compress without binary search:** Sorting `(value, index)` pairs and incrementing `rank` on value changes assigns 1-based BIT ranks in one linear sweep.
3. **Bit-packing eliminates object-sorting overhead:** Packing `(key << 20) | index` into primitive 64-bit integers unlocks native primitive sorting in Java, C, C++, C#, Python, and JS (`Float64Array`).
