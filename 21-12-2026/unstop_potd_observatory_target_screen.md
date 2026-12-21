# Unstop Problem of the Day: Observatory Target Screen

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Sorting, Binary Search, Lazy Segment Tree, Range Add / Range ArgMax, Top-$K$ Extraction, Lexicographical Ordering
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Atlassian)

---

## 1. Problem Statement

Tara manages a star catalogue of $n$ distinct stars ($1 \le n \le 100\,000$). Each star has:
- `designation`: a unique string of `1..20` characters from `[0-9a-z]`.
- `score`: an integer interest score initially in $[0, 10^9]$ (can drift negative during the night).

Process $q$ chronological messages ($1 \le q \le 100\,000$):
1. **`BOOST code delta` (Survey):** Add `delta` ($|\text{delta}| \le 10^9$) to the score of **every** star whose designation starts with prefix `code`. If no star matches `code`, do nothing.
2. **`TOP code k` (Shortlist):** Output the top `min(k, matches)` stars starting with `code`, ranked by:
   - **Primary key:** Higher current `score` first (**descending**).
   - **Tie-breaker:** Smaller `designation` in standard ASCII dictionary order (**digits `'0'..'9'` before letters `'a'..'z'`**).
   - Format each entry as `designation=score` separated by single spaces, or print **`none`** if zero stars start with `code`.

Constraint guarantee: $\sum k \le 200\,000$ across all `TOP` messages.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 7
ab 9
a 5
abc 9
b1 4
b2 4
TOP a 5
BOOST ab -20
TOP a 2
BOOST b 6
TOP b 1
BOOST abc 3
TOP ab 3
```

#### Output:
```text
ab=9 abc=9 a=5
a=5 ab=-11
b1=10
abc=-8 ab=-11
```

#### Dictionary Range Mapping:
```text
Sorted index:   0     1      2     3     4
Designation:   "a"  "ab"  "abc"  "b1"  "b2"
Initial score:  5     9      9     4     4

Prefix "a":    [0 .. 2]  ("a", "ab", "abc")
Prefix "ab":   [1 .. 2]  ("ab", "abc")
Prefix "b":    [3 .. 4]  ("b1", "b2")
Prefix "abc":  [2 .. 2]  ("abc")
```
- `TOP a 5`: Only 3 matches exist $\implies$ `ab=9 abc=9 a=5` (`ab` precedes `abc` on score tie `9`).
- `BOOST ab -20`: `[1 .. 2]` shifts by `-20` $\implies$ `[5, -11, -11, 4, 4]`.
- `TOP a 2`: Top 2 in `[0 .. 2]` $\implies$ `a=5 ab=-11` (`ab` precedes `abc` on `-11`).
- `BOOST b 6`, `TOP b 1`: `[3 .. 4]` $\to 10, 10$ $\implies$ `b1=10`.
- `BOOST abc 3`, `TOP ab 3`: `abc` rises to `-8` $\implies$ `abc=-8 ab=-11`.

---

### Example 2 (Sample Testcase 1 — Digits Before Letters & `none`)

#### Input:
```text
6 5
lyr1 40
lyr2 15
lyra 15
ori3 70
ori9 20
cep7 33
TOP ly 2
BOOST lyr 30
TOP l 3
TOP ori9 3
TOP z 2
```

#### Output:
```text
lyr1=40 lyr2=15
lyr1=70 lyr2=45 lyra=45
ori9=20
none
```

- Sorted catalogue: `cep7 (0), lyr1 (1), lyr2 (2), lyra (3), ori3 (4), ori9 (5)`.
- Notice `'2' < 'a'` in ASCII (`50 < 97`), so `lyr2` automatically sorts before `lyra`!

---

## 3. Constraints & System Specifications

| Constraint | Value | Architectural Implication |
| :--- | :--- | :--- |
| Catalogue Size ($n$) & Queries ($q$) | $1 \le n, q \le 100\,000$ | A prefix like `"a"` can match all $n$ stars; linear updates/queries TLE ($\mathcal{O}(n \cdot q)$). |
| Sum of $k$ ($\sum k$) | $\sum k \le 200\,000$ | Allows extracting top-$k$ elements **one by one** in $\mathcal{O}(\log n)$ each ($\mathcal{O}(\sum k \log n)$ total)! |
| Designation Length | `1..20` chars (`[0-9a-z]`) | Standard ASCII/ordinal sort puts digits (`48..57`) before letters (`97..122`). |
| Score Range | $0 \le \text{init} \le 10^9$, $|\delta| \le 10^9$ | Scores drift up to $\pm 10^{14}$ $\implies$ use 64-bit `long` / `long long` / `Float64` (`NEG_INF = -4e15`). |

---

## 4. Visual Architecture: Sorted Prefix Intervals + Iterative Lazy Segment Tree

### Insight 1: Sorting Converts Every Prefix Into One Contiguous Subarray `[L .. R]`

Once all $n$ stars are sorted in ascending ASCII dictionary order (`0 .. n - 1`):
1. Every prefix `code` matches a **contiguous slice `[L .. R]`**:
   - `L` = first index with `names[i] >= code` (lower bound).
   - `R` = last index with `names[i]` starting with `code` (upper prefix bound).
2. **Tie-breaking is free!** Because indices `0 .. n - 1` *already* follow dictionary order, breaking score ties by **smaller index `idx`** is identical to dictionary tie-breaking!

---

### Insight 2: Bottom-Up Iterative Lazy Segment Tree + Temporary Pop & Restore

We build a **bottom-up iterative Lazy Segment Tree** of power-of-2 leaf capacity `size` ($\ge n$, height $h = \log_2(\text{size})$):
- Each node `k` stores `(treeVal[k], treeIdx[k])`: the highest score in `k`'s subtree and the **smallest leaf index** achieving it (`treeVal[left] >= treeVal[right]` prefers the left child on ties!).
- Internal nodes `1 .. size - 1` also carry a 64-bit `lazy[k]` tag (`treeVal[k]` already includes `lazy[k]`).

```text
  Operations on [L .. R]:

  1. BOOST code delta:
       Find [L, R] via two binary searches -> rangeAdd(L, R, delta) in O(log n).

  2. TOP code k:
       Find [L, R]. If empty -> print "none".
       Let take = min(k, R - L + 1).
       - Fast path (take == 1):
           (score, idx) = rangeMax(L, R) -> print names[idx]=score.
       - General path (take > 1):
           Repeat take times:
             (score, idx) = rangeMax(L, R)      // O(log n)
             save (idx, score) and emit
             pointSet(idx, NEG_INF)             // Hide winner temporarily in O(log n)
           Restore all saved (idx, score) via pointSet(idx, score).
```

> [!IMPORTANT]
> **Critical Bottom-Up Lazy Pull Detail:**  
> In `pull(k)` (`1 <= k < size`), after recomputing `treeVal[k] = max(treeVal[2k], treeVal[2k+1])`, you **MUST add `lazy[k]`** (`treeVal[k] += lazy[k]`), because `rangeAdd(L, R, delta)` can set `lazy[k]` on a shared ancestor of `L` and `R` right before `buildUp` walks back through `k`!

---

## 5. Step-by-Step Simulation Table

Tracing **Example 1** (`n = 5, q = 7`), sorted catalogue: `0:"a"`, `1:"ab"`, `2:"abc"`, `3:"b1"`, `4:"b2"`:

| Operation | Matched `[L .. R]` | Segment Tree Action | Leaf Scores `[a, ab, abc, b1, b2]` | Output |
| :--- | :---: | :--- | :--- | :--- |
| *Init* | — | Build leaves + pull up | `[5, 9, 9, 4, 4]` | — |
| `TOP a 5` | `[0 .. 2]` | Extract `3` (`ab=9`, `abc=9`, `a=5`), hide & restore | `[5, 9, 9, 4, 4]` | **`ab=9 abc=9 a=5`** |
| `BOOST ab -20` | `[1 .. 2]` | `rangeAdd(1, 2, -20)` | `[5, -11, -11, 4, 4]` | — |
| `TOP a 2` | `[0 .. 2]` | Extract `2` (`a=5`, `ab=-11`), hide & restore | `[5, -11, -11, 4, 4]` | **`a=5 ab=-11`** |
| `BOOST b 6` | `[3 .. 4]` | `rangeAdd(3, 4, +6)` | `[5, -11, -11, 10, 10]` | — |
| `TOP b 1` | `[3 .. 4]` | `take=1` fast path (`rangeMax(3, 4)`) | `[5, -11, -11, 10, 10]` | **`b1=10`** |
| `BOOST abc 3` | `[2 .. 2]` | `rangeAdd(2, 2, +3)` | `[5, -11, -8, 10, 10]` | — |
| `TOP ab 3` | `[1 .. 2]` | Extract `2` (`abc=-8`, `ab=-11`), hide & restore | `[5, -11, -8, 10, 10]` | **`abc=-8 ab=-11`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: Read n, q and all (name, score) pairs"]) --> Sort["Sort stars in ASCII ordinal order<br/>Build Bottom-Up Lazy Segment Tree (size = nextPow2(n))"]
    Sort --> QueryLoop{"More messages in q?"}
    QueryLoop -- "No" --> Flush(["Flush Output & Exit"])
    QueryLoop -- "Yes" --> Op{"Message Type?"}

    Op -- "BOOST code delta" --> BS1["Binary search prefix range [L, R]"]
    BS1 --> NonEmpty1{"L <= R?"}
    NonEmpty1 -- "Yes" --> Add["rangeAdd(L, R, delta)"]
    NonEmpty1 -- "No" --> QueryLoop
    Add --> QueryLoop

    Op -- "TOP code k" --> BS2["Binary search prefix range [L, R]"]
    BS2 --> NonEmpty2{"L <= R?"}
    NonEmpty2 -- "No" --> NoneOut["Append 'none'"]
    NoneOut --> QueryLoop
    NonEmpty2 -- "Yes" --> Take["take = min(k, R - L + 1)"]
    Take --> FastChk{"take == 1?"}
    FastChk -- "Yes" --> OneMax["(val, idx) = rangeMax(L, R)<br/>Append names[idx]=val"]
    OneMax --> QueryLoop
    FastChk -- "No" --> Extract["Loop take times:<br/>(val, idx) = rangeMax(L, R)<br/>Save (idx, val), pointSet(idx, NEG_INF)"]
    Extract --> Restore["Restore all saved (idx, val) via pointSet<br/>Append formatted shortlist line"]
    Restore --> QueryLoop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Flush fill:#2E7D32,stroke:#1B5E20,color:#fff
    style NonEmpty2 fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Unsorted Scan + Sort Matches on Every `TOP` ($\mathcal{O}(q \cdot n \log n)$ Time — TLE)
- **Concept:** Keep stars in an unsorted list. On `BOOST`, scan all $n$ stars checking `startsWith(code)`. On `TOP`, filter all matching stars, sort them by `(-score, name)`, and take the first `k`.
- **Why it fails:** $100\,000$ operations scanning $100\,000$ strings costs $\approx 10^{10}$ checks (**TLE**).
- **Pseudocode:**
```text
function observatory_Naive(stars, queries):
    for each query:
        if BOOST code delta:
            for s in stars:
                if s.name.startsWith(code): s.score += delta
        else TOP code k:
            matches = [s for s in stars if s.name.startsWith(code)]
            if matches empty: print "none"
            else:
                sort matches by (-s.score, s.name)
                print top min(k, len(matches))
```

---

### Method 2: Better — Sort Stars + Binary Search `[L .. R]` + Linear Min-Heap on `TOP` ($\mathcal{O}(q \cdot n)$ Worst Case — Still TLE!)
- **Concept:** Sorting stars shrinks `BOOST` and `TOP` search scope to `[L .. R]` via binary search.
- **Limitation:** Even with `[L .. R]`, a root-level prefix like `"a"` can span $n = 100\,000$ stars, so `BOOST "a"` + `TOP "a" 1` repeated $q$ times still performs $\mathcal{O}(q \cdot n)$ work (**TLE**).
- **Pseudocode:**
```text
function observatory_Better(stars, queries):
    sort stars by name
    for each query:
        [L, R] = binarySearchPrefixRange(stars, code)
        if BOOST: for i in L..R: score[i] += delta
        else TOP: scan L..R using a size-k min-heap -> O((R - L + 1) log k)
```

---

### Method 3: Gold-Standard Pro — Sorted Prefix Intervals + Iterative Lazy Segment Tree ($\mathcal{O}((n + q + \sum k) \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:**
  1. Prefix queries map to `[L .. R]` via $\mathcal{O}(|\text{code}| \log n)$ binary search.
  2. Lazy Segment Tree performs `BOOST` (`rangeAdd`) in **$\mathcal{O}(\log n)$** regardless of how many stars match!
  3. `TOP` extracts `take = min(k, R - L + 1)` winners in **$\mathcal{O}(k \log n)$** by popping `(val, idx)`, hiding `idx` at `NEG_INF`, and restoring `idx` afterward!
  4. Since $\sum k \le 200\,000$ and $n, q \le 100\,000$, total work is bounded by $\mathcal{O}((n + q + \sum k) \log n)$.
- **Pseudocode:**
```text
function observatory_Pro(stars, queries):
    sort stars by ASCII dictionary order (0..n-1)
    build Iterative Lazy Segment Tree storing (maxScore, minIdx)

    for each query:
        [L, R] = findPrefixRange(code)
        if BOOST code delta:
            if L <= R and delta != 0: rangeAdd(L, R, delta)
        else TOP code k:
            if L > R:
                print "none"
                continue
            take = min(k, R - L + 1)
            if take == 1:
                (val, idx) = rangeMax(L, R)
                print names[idx] + "=" + val
            else:
                for t in 0..take-1:
                    (val, idx) = rangeMax(L, R)
                    saved[t] = (idx, val)
                    pointSet(idx, NEG_INF)
                for t in 0..take-1:
                    pointSet(saved[t].idx, saved[t].val)
                print saved entries joined by " "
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

        String next() throws IOException {
            int c = readByte();
            while (c != -1 && c <= ' ') {
                c = readByte();
            }
            if (c == -1) return "";
            StringBuilder sb = new StringBuilder();
            while (c > ' ') {
                sb.append((char) c);
                c = readByte();
            }
            return sb.toString();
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

    private static final class Star {
        final String name;
        final long score;

        Star(String name, long score) {
            this.name = name;
            this.score = score;
        }
    }

    private static final long NEG_INF = -4_000_000_000_000_000L;
    private static int size;
    private static int height;
    private static long[] treeVal;
    private static int[] treeIdx;
    private static long[] lazy;

    private static void pull(int k) {
        int left = k << 1;
        int right = left | 1;
        // >= breaks ties in favor of smaller dictionary index (left subtree)
        if (treeVal[left] >= treeVal[right]) {
            treeVal[k] = treeVal[left];
            treeIdx[k] = treeIdx[left];
        } else {
            treeVal[k] = treeVal[right];
            treeIdx[k] = treeIdx[right];
        }
        treeVal[k] += lazy[k];
    }

    private static void apply(int node, long delta) {
        treeVal[node] += delta;
        if (node < size) {
            lazy[node] += delta;
        }
    }

    private static void pushPath(int p) {
        for (int s = height; s >= 1; s--) {
            int k = p >> s;
            long d = lazy[k];
            if (d != 0L) {
                apply(k << 1, d);
                apply((k << 1) | 1, d);
                lazy[k] = 0L;
            }
        }
    }

    private static void buildUp(int p) {
        while (p > 1) {
            p >>= 1;
            pull(p);
        }
    }

    private static void rangeAdd(int lIdx, int rIdx, long delta) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        int l = l0;
        int r = r0 + 1;
        while (l < r) {
            if ((l & 1) == 1) apply(l++, delta);
            if ((r & 1) == 1) apply(--r, delta);
            l >>= 1;
            r >>= 1;
        }
        buildUp(l0);
        buildUp(r0);
    }

    private static void pointSet(int posIdx, long val) {
        int p = posIdx + size;
        pushPath(p);
        treeVal[p] = val;
        treeIdx[p] = posIdx;
        buildUp(p);
    }

    private static long[] rangeMax(int lIdx, int rIdx) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        int l = l0;
        int r = r0 + 1;
        long bestVal = NEG_INF;
        int bestIdx = -1;
        while (l < r) {
            if ((l & 1) == 1) {
                if (treeVal[l] > bestVal || (treeVal[l] == bestVal && (bestIdx == -1 || treeIdx[l] < bestIdx))) {
                    bestVal = treeVal[l];
                    bestIdx = treeIdx[l];
                }
                l++;
            }
            if ((r & 1) == 1) {
                r--;
                if (treeVal[r] > bestVal || (treeVal[r] == bestVal && (bestIdx == -1 || treeIdx[r] < bestIdx))) {
                    bestVal = treeVal[r];
                    bestIdx = treeIdx[r];
                }
            }
            l >>= 1;
            r >>= 1;
        }
        return new long[]{bestVal, bestIdx};
    }

    private static int[] findPrefixRange(String[] names, int n, String code) {
        int lo = 0, hi = n;
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (names[mid].compareTo(code) < 0) lo = mid + 1;
            else hi = mid;
        }
        int left = lo;
        if (left >= n || !names[left].startsWith(code)) {
            return new int[]{1, 0};
        }
        lo = left;
        hi = n - 1;
        while (lo < hi) {
            int mid = (lo + hi + 1) >>> 1;
            if (names[mid].startsWith(code)) lo = mid;
            else hi = mid - 1;
        }
        return new int[]{left, lo};
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int n = fs.nextInt();
        int q = fs.nextInt();

        Star[] stars = new Star[n];
        for (int i = 0; i < n; i++) {
            stars[i] = new Star(fs.next(), fs.nextLong());
        }

        // Standard dictionary order matches ASCII UTF-16 comparison ('0'..'9' < 'a'..'z')
        Arrays.sort(stars, (a, b) -> a.name.compareTo(b.name));

        String[] names = new String[n];
        size = 1;
        height = 0;
        while (size < n) {
            size <<= 1;
            height++;
        }

        treeVal = new long[2 * size];
        treeIdx = new int[2 * size];
        lazy = new long[size];

        for (int i = 0; i < n; i++) {
            names[i] = stars[i].name;
            treeVal[size + i] = stars[i].score;
            treeIdx[size + i] = i;
        }
        for (int i = n; i < size; i++) {
            treeVal[size + i] = NEG_INF;
            treeIdx[size + i] = i;
        }
        for (int k = size - 1; k >= 1; k--) {
            pull(k);
        }

        int[] pickedIdx = new int[n];
        long[] pickedVal = new long[n];
        StringBuilder out = new StringBuilder();

        for (int qi = 0; qi < q; qi++) {
            String op = fs.next();
            String code = fs.next();
            if (op.equals("BOOST")) {
                long delta = fs.nextLong();
                if (delta != 0L) {
                    int[] range = findPrefixRange(names, n, code);
                    if (range[0] <= range[1]) {
                        rangeAdd(range[0], range[1], delta);
                    }
                }
            } else {
                int k = fs.nextInt();
                int[] range = findPrefixRange(names, n, code);
                int l = range[0], r = range[1];
                if (l > r) {
                    out.append("none\n");
                } else {
                    int avail = r - l + 1;
                    int take = Math.min(k, avail);
                    if (take == 1) {
                        long[] best = rangeMax(l, r);
                        out.append(names[(int) best[1]]).append('=').append(best[0]).append('\n');
                    } else {
                        for (int t = 0; t < take; t++) {
                            long[] best = rangeMax(l, r);
                            int idx = (int) best[1];
                            long val = best[0];
                            pickedIdx[t] = idx;
                            pickedVal[t] = val;
                            if (t > 0) out.append(' ');
                            out.append(names[idx]).append('=').append(val);
                            pointSet(idx, NEG_INF);
                        }
                        out.append('\n');
                        for (int t = 0; t < take; t++) {
                            pointSet(pickedIdx[t], pickedVal[t]);
                        }
                    }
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
from bisect import bisect_left
import heapq
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    q = int(data[1])

    # Keep star names as raw ASCII bytes: avoids 200k .decode() calls & compares directly in C
    stars = [(data[2 + 2 * i], int(data[3 + 2 * i])) for i in range(n)]
    stars.sort(key=lambda item: item[0])
    names = [item[0] for item in stars]

    size = 1
    height = 0
    while size < n:
        size <<= 1
        height += 1

    NEG_INF = -4_000_000_000_000_000
    tree_val = [NEG_INF] * (2 * size)
    tree_idx = list(range(2 * size))
    lazy = [0] * size

    for i in range(n):
        tree_val[size + i] = stars[i][1]
        tree_idx[size + i] = i

    for k in range(size - 1, 0, -1):
        lc = k << 1
        rc = lc | 1
        if tree_val[lc] >= tree_val[rc]:
            tree_val[k] = tree_val[lc]
            tree_idx[k] = tree_idx[lc]
        else:
            tree_val[k] = tree_val[rc]
            tree_idx[k] = tree_idx[rc]

    shifts = tuple(range(height, 0, -1))
    leaf_bits = height + 1
    heappush = heapq.heappush
    heappop = heapq.heappop
    heapify = heapq.heapify

    out: list[str] = []
    idx_ptr = 2 + 2 * n
    has_lazy = False  # Skips lazy push loops until the first non-zero BOOST

    for _ in range(q):
        op = data[idx_ptr]
        code = data[idx_ptr + 1]
        val_tok = int(data[idx_ptr + 2])
        idx_ptr += 3

        left = bisect_left(names, code)
        if left >= n or not names[left].startswith(code):
            if op != b"BOOST":
                out.append("none")
            continue
        right = bisect_left(names, code + b"{", lo=left) - 1

        if op == b"BOOST":
            if val_tok == 0:
                continue
            has_lazy = True
            l0 = left + size
            r0 = right + size

            for s in shifts:
                k = l0 >> s
                d = lazy[k]
                if d:
                    lc = k << 1
                    rc = lc | 1
                    tree_val[lc] += d
                    if lc < size:
                        lazy[lc] += d
                    tree_val[rc] += d
                    if rc < size:
                        lazy[rc] += d
                    lazy[k] = 0
            if r0 != l0:
                for s in shifts:
                    k = r0 >> s
                    d = lazy[k]
                    if d:
                        lc = k << 1
                        rc = lc | 1
                        tree_val[lc] += d
                        if lc < size:
                            lazy[lc] += d
                        tree_val[rc] += d
                        if rc < size:
                            lazy[rc] += d
                        lazy[k] = 0

            lt, rt = l0, r0 + 1
            while lt < rt:
                if lt & 1:
                    tree_val[lt] += val_tok
                    if lt < size:
                        lazy[lt] += val_tok
                    lt += 1
                if rt & 1:
                    rt -= 1
                    tree_val[rt] += val_tok
                    if rt < size:
                        lazy[rt] += val_tok
                lt >>= 1
                rt >>= 1

            p = l0
            while p > 1:
                p >>= 1
                lc = p << 1
                rc = lc | 1
                if tree_val[lc] >= tree_val[rc]:
                    tree_val[p] = tree_val[lc] + lazy[p]
                    tree_idx[p] = tree_idx[lc]
                else:
                    tree_val[p] = tree_val[rc] + lazy[p]
                    tree_idx[p] = tree_idx[rc]
            if r0 != l0:
                p = r0
                while p > 1:
                    p >>= 1
                    lc = p << 1
                    rc = lc | 1
                    if tree_val[lc] >= tree_val[rc]:
                        tree_val[p] = tree_val[lc] + lazy[p]
                        tree_idx[p] = tree_idx[lc]
                    else:
                        tree_val[p] = tree_val[rc] + lazy[p]
                        tree_idx[p] = tree_idx[rc]
        else:
            avail = right - left + 1
            take = val_tok if val_tok < avail else avail
            l0 = left + size
            r0 = right + size

            if has_lazy:
                for s in shifts:
                    k = l0 >> s
                    d = lazy[k]
                    if d:
                        lc = k << 1
                        rc = lc | 1
                        tree_val[lc] += d
                        if lc < size:
                            lazy[lc] += d
                        tree_val[rc] += d
                        if rc < size:
                            lazy[rc] += d
                        lazy[k] = 0
                if r0 != l0:
                    for s in shifts:
                        k = r0 >> s
                        d = lazy[k]
                        if d:
                            lc = k << 1
                            rc = lc | 1
                            tree_val[lc] += d
                            if lc < size:
                                lazy[lc] += d
                            tree_val[rc] += d
                            if rc < size:
                                lazy[rc] += d
                            lazy[k] = 0

            if take == 1:
                if l0 == r0:
                    out.append(f"{names[left].decode('ascii')}={tree_val[l0]}")
                    continue
                lt, rt = l0, r0 + 1
                best_val = NEG_INF
                best_idx = -1
                while lt < rt:
                    if lt & 1:
                        tv = tree_val[lt]
                        ti = tree_idx[lt]
                        if tv > best_val or (tv == best_val and (best_idx == -1 or ti < best_idx)):
                            best_val = tv
                            best_idx = ti
                        lt += 1
                    if rt & 1:
                        rt -= 1
                        tv = tree_val[rt]
                        ti = tree_idx[rt]
                        if tv > best_val or (tv == best_val and (best_idx == -1 or ti < best_idx)):
                            best_val = tv
                            best_idx = ti
                    lt >>= 1
                    rt >>= 1
                out.append(f"{names[best_idx].decode('ascii')}={best_val}")
            else:
                # Canonical-Node Heap: collect <= 2*log2(n) disjoint subtrees once per TOP,
                # pop winners via subtree descent without re-scanning [L..R] or closure overhead
                pq: list[tuple[int, int, int]] = []
                lt, rt = l0, r0 + 1
                while lt < rt:
                    if lt & 1:
                        pq.append((-tree_val[lt], tree_idx[lt], lt))
                        lt += 1
                    if rt & 1:
                        rt -= 1
                        pq.append((-tree_val[rt], tree_idx[rt], rt))
                    lt >>= 1
                    rt >>= 1
                heapify(pq)

                saved: list[tuple[int, int]] = []
                parts: list[str] = []
                for t in range(take):
                    neg_val, best_idx, u = heappop(pq)
                    best_val = -neg_val
                    parts.append(f"{names[best_idx].decode('ascii')}={best_val}")

                    if t + 1 < take:
                        saved.append((best_idx, best_val))
                        target = best_idx + size
                        if u < size:
                            if has_lazy:
                                depth_u = leaf_bits - u.bit_length()
                                for s in range(depth_u, 0, -1):
                                    cur = target >> s
                                    d = lazy[cur]
                                    if d:
                                        lc = cur << 1
                                        rc = lc | 1
                                        tree_val[lc] += d
                                        if lc < size:
                                            lazy[lc] += d
                                        tree_val[rc] += d
                                        if rc < size:
                                            lazy[rc] += d
                                        lazy[cur] = 0
                            tree_val[target] = NEG_INF
                            cur = target
                            while cur > u:
                                cur >>= 1
                                lc = cur << 1
                                rc = lc | 1
                                if tree_val[lc] >= tree_val[rc]:
                                    tree_val[cur] = tree_val[lc]
                                    tree_idx[cur] = tree_idx[lc]
                                else:
                                    tree_val[cur] = tree_val[rc]
                                    tree_idx[cur] = tree_idx[rc]
                            if tree_val[u] > NEG_INF:
                                heappush(pq, (-tree_val[u], tree_idx[u], u))
                        else:
                            tree_val[target] = NEG_INF

                # Restore saved leaves back to root (lazy tags on these paths are already 0)
                for si, sv in saved:
                    cur = si + size
                    tree_val[cur] = sv
                    while cur > 1:
                        cur >>= 1
                        lc = cur << 1
                        rc = lc | 1
                        if tree_val[lc] >= tree_val[rc]:
                            tree_val[cur] = tree_val[lc]
                            tree_idx[cur] = tree_idx[lc]
                        else:
                            tree_val[cur] = tree_val[rc]
                            tree_idx[cur] = tree_idx[rc]

                out.append(" ".join(parts))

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

static void nextToken(char* dst) {
    int c = nextChar();
    while (c != EOF && c <= ' ') {
        c = nextChar();
    }
    int len = 0;
    while (c > ' ') {
        dst[len++] = (char)c;
        c = nextChar();
    }
    dst[len] = '\0';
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

typedef struct {
    char name[21];
    long long score;
} Star;

static int cmpStar(const void* a, const void* b) {
    return strcmp(((const Star*)a)->name, ((const Star*)b)->name);
}

#define NEG_INF (-4000000000000000LL)

static int segSize = 1;
static int segHeight = 0;
static long long* treeVal;
static int* treeIdx;
static long long* lazy;

static inline void pull(int k) {
    int lc = k << 1;
    int rc = lc | 1;
    if (treeVal[lc] >= treeVal[rc]) {
        treeVal[k] = treeVal[lc];
        treeIdx[k] = treeIdx[lc];
    } else {
        treeVal[k] = treeVal[rc];
        treeIdx[k] = treeIdx[rc];
    }
    treeVal[k] += lazy[k];
}

static inline void applyNode(int node, long long delta) {
    treeVal[node] += delta;
    if (node < segSize) {
        lazy[node] += delta;
    }
}

static void pushPath(int p) {
    for (int s = segHeight; s >= 1; s--) {
        int k = p >> s;
        long long d = lazy[k];
        if (d != 0) {
            applyNode(k << 1, d);
            applyNode((k << 1) | 1, d);
            lazy[k] = 0;
        }
    }
}

static void buildUp(int p) {
    while (p > 1) {
        p >>= 1;
        pull(p);
    }
}

static void rangeAdd(int lIdx, int rIdx, long long delta) {
    int l0 = lIdx + segSize;
    int r0 = rIdx + segSize;
    pushPath(l0);
    pushPath(r0);
    int l = l0;
    int r = r0 + 1;
    while (l < r) {
        if (l & 1) applyNode(l++, delta);
        if (r & 1) applyNode(--r, delta);
        l >>= 1;
        r >>= 1;
    }
    buildUp(l0);
    buildUp(r0);
}

static void pointSet(int posIdx, long long val) {
    int p = posIdx + segSize;
    pushPath(p);
    treeVal[p] = val;
    treeIdx[p] = posIdx;
    buildUp(p);
}

static void rangeMax(int lIdx, int rIdx, long long* outVal, int* outIdx) {
    int l0 = lIdx + segSize;
    int r0 = rIdx + segSize;
    pushPath(l0);
    pushPath(r0);
    int l = l0;
    int r = r0 + 1;
    long long bestVal = NEG_INF;
    int bestIdx = -1;
    while (l < r) {
        if (l & 1) {
            if (treeVal[l] > bestVal || (treeVal[l] == bestVal && (bestIdx == -1 || treeIdx[l] < bestIdx))) {
                bestVal = treeVal[l];
                bestIdx = treeIdx[l];
            }
            l++;
        }
        if (r & 1) {
            r--;
            if (treeVal[r] > bestVal || (treeVal[r] == bestVal && (bestIdx == -1 || treeIdx[r] < bestIdx))) {
                bestVal = treeVal[r];
                bestIdx = treeIdx[r];
            }
        }
        l >>= 1;
        r >>= 1;
    }
    *outVal = bestVal;
    *outIdx = bestIdx;
}

static void findPrefixRange(const Star* stars, int n, const char* code, int* outL, int* outR) {
    size_t cLen = strlen(code);
    int lo = 0, hi = n;
    while (lo < hi) {
        int mid = lo + ((hi - lo) >> 1);
        if (strcmp(stars[mid].name, code) < 0) lo = mid + 1;
        else hi = mid;
    }
    int left = lo;
    if (left >= n || strncmp(stars[left].name, code, cLen) != 0) {
        *outL = 1;
        *outR = 0;
        return;
    }
    lo = left;
    hi = n - 1;
    while (lo < hi) {
        int mid = lo + ((hi - lo + 1) >> 1);
        if (strncmp(stars[mid].name, code, cLen) == 0) lo = mid;
        else hi = mid - 1;
    }
    *outL = left;
    *outR = lo;
}

int main(void) {
    int n = (int)nextLL();
    if (n <= 0) return 0;
    int q = (int)nextLL();

    Star* stars = (Star*)malloc((size_t)n * sizeof(Star));
    for (int i = 0; i < n; i++) {
        nextToken(stars[i].name);
        stars[i].score = nextLL();
    }

    qsort(stars, (size_t)n, sizeof(Star), cmpStar);

    while (segSize < n) {
        segSize <<= 1;
        segHeight++;
    }

    treeVal = (long long*)malloc((size_t)(2 * segSize) * sizeof(long long));
    treeIdx = (int*)malloc((size_t)(2 * segSize) * sizeof(int));
    lazy = (long long*)calloc((size_t)segSize, sizeof(long long));

    for (int i = 0; i < n; i++) {
        treeVal[segSize + i] = stars[i].score;
        treeIdx[segSize + i] = i;
    }
    for (int i = n; i < segSize; i++) {
        treeVal[segSize + i] = NEG_INF;
        treeIdx[segSize + i] = i;
    }
    for (int k = segSize - 1; k >= 1; k--) {
        pull(k);
    }

    int* pickedIdx = (int*)malloc((size_t)n * sizeof(int));
    long long* pickedVal = (long long*)malloc((size_t)n * sizeof(long long));

    char op[16], code[24];
    for (int qi = 0; qi < q; qi++) {
        nextToken(op);
        nextToken(code);
        int l, r;
        findPrefixRange(stars, n, code, &l, &r);

        if (op[0] == 'B') {
            long long delta = nextLL();
            if (l <= r && delta != 0) {
                rangeAdd(l, r, delta);
            }
        } else {
            int k = (int)nextLL();
            if (l > r) {
                puts("none");
            } else {
                int avail = r - l + 1;
                int take = (k < avail) ? k : avail;
                if (take == 1) {
                    long long bestVal;
                    int bestIdx;
                    rangeMax(l, r, &bestVal, &bestIdx);
                    printf("%s=%lld\n", stars[bestIdx].name, bestVal);
                } else {
                    for (int t = 0; t < take; t++) {
                        long long bestVal;
                        int bestIdx;
                        rangeMax(l, r, &bestVal, &bestIdx);
                        pickedIdx[t] = bestIdx;
                        pickedVal[t] = bestVal;
                        if (t > 0) putchar(' ');
                        printf("%s=%lld", stars[bestIdx].name, bestVal);
                        pointSet(bestIdx, NEG_INF);
                    }
                    putchar('\n');
                    for (int t = 0; t < take; t++) {
                        pointSet(pickedIdx[t], pickedVal[t]);
                    }
                }
            }
        }
    }

    free(pickedVal);
    free(pickedIdx);
    free(lazy);
    free(treeIdx);
    free(treeVal);
    free(stars);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <utility>
#include <vector>
using namespace std;

static constexpr long long NEG_INF = -4000000000000000LL;

struct LazySegTree {
    int size = 1;
    int height = 0;
    vector<long long> treeVal;
    vector<int> treeIdx;
    vector<long long> lazy;

    LazySegTree(const vector<long long>& initScores) {
        int n = static_cast<int>(initScores.size());
        while (size < n) {
            size <<= 1;
            height++;
        }
        treeVal.assign(2 * size, NEG_INF);
        treeIdx.resize(2 * size);
        lazy.assign(size, 0LL);

        for (int i = 0; i < n; i++) {
            treeVal[size + i] = initScores[i];
            treeIdx[size + i] = i;
        }
        for (int i = n; i < size; i++) {
            treeIdx[size + i] = i;
        }
        for (int k = size - 1; k >= 1; k--) {
            pull(k);
        }
    }

    inline void pull(int k) {
        int lc = k << 1;
        int rc = lc | 1;
        if (treeVal[lc] >= treeVal[rc]) {
            treeVal[k] = treeVal[lc];
            treeIdx[k] = treeIdx[lc];
        } else {
            treeVal[k] = treeVal[rc];
            treeIdx[k] = treeIdx[rc];
        }
        treeVal[k] += lazy[k];
    }

    inline void apply(int node, long long delta) {
        treeVal[node] += delta;
        if (node < size) {
            lazy[node] += delta;
        }
    }

    void pushPath(int p) {
        for (int s = height; s >= 1; s--) {
            int k = p >> s;
            long long d = lazy[k];
            if (d != 0) {
                apply(k << 1, d);
                apply((k << 1) | 1, d);
                lazy[k] = 0;
            }
        }
    }

    void buildUp(int p) {
        while (p > 1) {
            p >>= 1;
            pull(p);
        }
    }

    void rangeAdd(int lIdx, int rIdx, long long delta) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        int l = l0, r = r0 + 1;
        while (l < r) {
            if (l & 1) apply(l++, delta);
            if (r & 1) apply(--r, delta);
            l >>= 1;
            r >>= 1;
        }
        buildUp(l0);
        buildUp(r0);
    }

    void pointSet(int posIdx, long long val) {
        int p = posIdx + size;
        pushPath(p);
        treeVal[p] = val;
        treeIdx[p] = posIdx;
        buildUp(p);
    }

    pair<long long, int> rangeMax(int lIdx, int rIdx) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        int l = l0, r = r0 + 1;
        long long bestVal = NEG_INF;
        int bestIdx = -1;
        while (l < r) {
            if (l & 1) {
                if (treeVal[l] > bestVal ||
                    (treeVal[l] == bestVal && (bestIdx == -1 || treeIdx[l] < bestIdx))) {
                    bestVal = treeVal[l];
                    bestIdx = treeIdx[l];
                }
                l++;
            }
            if (r & 1) {
                r--;
                if (treeVal[r] > bestVal ||
                    (treeVal[r] == bestVal && (bestIdx == -1 || treeIdx[r] < bestIdx))) {
                    bestVal = treeVal[r];
                    bestIdx = treeIdx[r];
                }
            }
            l >>= 1;
            r >>= 1;
        }
        return {bestVal, bestIdx};
    }
};

static inline bool startsWith(const string& s, const string& pref) {
    return s.size() >= pref.size() && s.compare(0, pref.size(), pref) == 0;
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    if (!(cin >> n >> q)) {
        return 0;
    }

    vector<pair<string, long long>> stars(n);
    for (int i = 0; i < n; i++) {
        cin >> stars[i].first >> stars[i].second;
    }

    sort(stars.begin(), stars.end(),
         [](const auto& a, const auto& b) { return a.first < b.first; });

    vector<string> names(n);
    vector<long long> initScores(n);
    for (int i = 0; i < n; i++) {
        names[i] = move(stars[i].first);
        initScores[i] = stars[i].second;
    }

    LazySegTree seg(initScores);
    vector<int> pickedIdx;
    vector<long long> pickedVal;

    auto findRange = [&](const string& code) -> pair<int, int> {
        auto itL = lower_bound(names.begin(), names.end(), code);
        int l = static_cast<int>(itL - names.begin());
        if (l >= n || !startsWith(names[l], code)) {
            return {1, 0};
        }
        int lo = l, hi = n - 1;
        while (lo < hi) {
            int mid = lo + ((hi - lo + 1) >> 1);
            if (startsWith(names[mid], code)) lo = mid;
            else hi = mid - 1;
        }
        return {l, lo};
    };

    for (int qi = 0; qi < q; qi++) {
        string op, code;
        cin >> op >> code;
        auto [l, r] = findRange(code);

        if (op == "BOOST") {
            long long delta;
            cin >> delta;
            if (l <= r && delta != 0) {
                seg.rangeAdd(l, r, delta);
            }
        } else {
            int k;
            cin >> k;
            if (l > r) {
                cout << "none\n";
            } else {
                int take = min(k, r - l + 1);
                if (take == 1) {
                    auto [val, idx] = seg.rangeMax(l, r);
                    cout << names[idx] << '=' << val << '\n';
                } else {
                    pickedIdx.resize(take);
                    pickedVal.resize(take);
                    for (int t = 0; t < take; t++) {
                        auto [val, idx] = seg.rangeMax(l, r);
                        pickedIdx[t] = idx;
                        pickedVal[t] = val;
                        if (t > 0) cout << ' ';
                        cout << names[idx] << '=' << val;
                        seg.pointSet(idx, NEG_INF);
                    }
                    cout << '\n';
                    for (int t = 0; t < take; t++) {
                        seg.pointSet(pickedIdx[t], pickedVal[t]);
                    }
                }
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
using System.Collections.Generic;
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

        public string NextToken() {
            int c = ReadByte();
            while (c != -1 && c <= 32) {
                c = ReadByte();
            }
            if (c == -1) return "";
            StringBuilder sb = new StringBuilder();
            while (c > 32) {
                sb.Append((char)c);
                c = ReadByte();
            }
            return sb.ToString();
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

    private struct Star {
        public string Name;
        public long Score;
    }

    private const long NEG_INF = -4000000000000000L;
    private static int size = 1;
    private static int height = 0;
    private static long[] treeVal;
    private static int[] treeIdx;
    private static long[] lazy;

    private static void Pull(int k) {
        int left = k << 1;
        int right = left | 1;
        if (treeVal[left] >= treeVal[right]) {
            treeVal[k] = treeVal[left];
            treeIdx[k] = treeIdx[left];
        } else {
            treeVal[k] = treeVal[right];
            treeIdx[k] = treeIdx[right];
        }
        treeVal[k] += lazy[k];
    }

    private static void Apply(int node, long delta) {
        treeVal[node] += delta;
        if (node < size) {
            lazy[node] += delta;
        }
    }

    private static void PushPath(int p) {
        for (int s = height; s >= 1; s--) {
            int k = p >> s;
            long d = lazy[k];
            if (d != 0L) {
                Apply(k << 1, d);
                Apply((k << 1) | 1, d);
                lazy[k] = 0L;
            }
        }
    }

    private static void BuildUp(int p) {
        while (p > 1) {
            p >>= 1;
            Pull(p);
        }
    }

    private static void RangeAdd(int lIdx, int rIdx, long delta) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        PushPath(l0);
        PushPath(r0);
        int l = l0;
        int r = r0 + 1;
        while (l < r) {
            if ((l & 1) == 1) Apply(l++, delta);
            if ((r & 1) == 1) Apply(--r, delta);
            l >>= 1;
            r >>= 1;
        }
        BuildUp(l0);
        BuildUp(r0);
    }

    private static void PointSet(int posIdx, long val) {
        int p = posIdx + size;
        PushPath(p);
        treeVal[p] = val;
        treeIdx[p] = posIdx;
        BuildUp(p);
    }

    private static void RangeMax(int lIdx, int rIdx, out long bestVal, out int bestIdx) {
        int l0 = lIdx + size;
        int r0 = rIdx + size;
        PushPath(l0);
        PushPath(r0);
        int l = l0;
        int r = r0 + 1;
        bestVal = NEG_INF;
        bestIdx = -1;
        while (l < r) {
            if ((l & 1) == 1) {
                if (treeVal[l] > bestVal || (treeVal[l] == bestVal && (bestIdx == -1 || treeIdx[l] < bestIdx))) {
                    bestVal = treeVal[l];
                    bestIdx = treeIdx[l];
                }
                l++;
            }
            if ((r & 1) == 1) {
                r--;
                if (treeVal[r] > bestVal || (treeVal[r] == bestVal && (bestIdx == -1 || treeIdx[r] < bestIdx))) {
                    bestVal = treeVal[r];
                    bestIdx = treeIdx[r];
                }
            }
            l >>= 1;
            r >>= 1;
        }
    }

    private static void FindPrefixRange(string[] names, int n, string code, out int outL, out int outR) {
        int lo = 0, hi = n;
        while (lo < hi) {
            int mid = lo + ((hi - lo) >> 1);
            // CRITICAL: StringComparison.Ordinal enforces exact ASCII order ('0'..'9' < 'a'..'z')
            if (string.CompareOrdinal(names[mid], code) < 0) lo = mid + 1;
            else hi = mid;
        }
        int left = lo;
        if (left >= n || !names[left].StartsWith(code, StringComparison.Ordinal)) {
            outL = 1;
            outR = 0;
            return;
        }
        lo = left;
        hi = n - 1;
        while (lo < hi) {
            int mid = lo + ((hi - lo + 1) >> 1);
            if (names[mid].StartsWith(code, StringComparison.Ordinal)) lo = mid;
            else hi = mid - 1;
        }
        outL = left;
        outR = lo;
    }

    static void Main(string[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int n = reader.NextInt();
        if (n <= 0) return;
        int q = reader.NextInt();

        Star[] stars = new Star[n];
        for (int i = 0; i < n; i++) {
            stars[i].Name = reader.NextToken();
            stars[i].Score = reader.NextLong();
        }

        Array.Sort(stars, delegate(Star a, Star b) {
            return string.CompareOrdinal(a.Name, b.Name);
        });

        string[] names = new string[n];
        while (size < n) {
            size <<= 1;
            height++;
        }

        treeVal = new long[2 * size];
        treeIdx = new int[2 * size];
        lazy = new long[size];

        for (int i = 0; i < n; i++) {
            names[i] = stars[i].Name;
            treeVal[size + i] = stars[i].Score;
            treeIdx[size + i] = i;
        }
        for (int i = n; i < size; i++) {
            treeVal[size + i] = NEG_INF;
            treeIdx[size + i] = i;
        }
        for (int k = size - 1; k >= 1; k--) {
            Pull(k);
        }

        int[] pickedIdx = new int[n];
        long[] pickedVal = new long[n];
        StringBuilder sb = new StringBuilder();

        for (int qi = 0; qi < q; qi++) {
            string op = reader.NextToken();
            string code = reader.NextToken();
            int l, r;
            FindPrefixRange(names, n, code, out l, out r);

            if (op == "BOOST") {
                long delta = reader.NextLong();
                if (l <= r && delta != 0L) {
                    RangeAdd(l, r, delta);
                }
            } else {
                int k = reader.NextInt();
                if (l > r) {
                    sb.Append("none\n");
                } else {
                    int avail = r - l + 1;
                    int take = k < avail ? k : avail;
                    if (take == 1) {
                        long bestVal;
                        int bestIdx;
                        RangeMax(l, r, out bestVal, out bestIdx);
                        sb.Append(names[bestIdx]).Append('=').Append(bestVal).Append('\n');
                    } else {
                        for (int t = 0; t < take; t++) {
                            long bestVal;
                            int bestIdx;
                            RangeMax(l, r, out bestVal, out bestIdx);
                            pickedIdx[t] = bestIdx;
                            pickedVal[t] = bestVal;
                            if (t > 0) sb.Append(' ');
                            sb.Append(names[bestIdx]).Append('=').Append(bestVal);
                            PointSet(bestIdx, NEG_INF);
                        }
                        sb.Append('\n');
                        for (int t = 0; t < take; t++) {
                            PointSet(pickedIdx[t], pickedVal[t]);
                        }
                    }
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

    function nextToken() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        const start = pos;
        while (pos < len && input.charCodeAt(pos) > 32) pos++;
        return input.slice(start, pos);
    }

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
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
        return val === 0 ? 0 : val * sign;
    }

    const n = nextInt();
    if (n <= 0) return;
    const q = nextInt();

    const stars = new Array(n);
    for (let i = 0; i < n; i++) {
        stars[i] = { name: nextToken(), score: nextInt() };
    }

    // Standard UTF-16 / ASCII comparison places digits before lowercase letters
    stars.sort((a, b) => (a.name < b.name ? -1 : a.name > b.name ? 1 : 0));

    const names = new Array(n);
    let size = 1;
    let height = 0;
    while (size < n) {
        size <<= 1;
        height++;
    }

    const NEG_INF = -4000000000000000; // Safe inside IEEE-754 exact integer range (9e15)
    const treeVal = new Float64Array(2 * size);
    const treeIdx = new Int32Array(2 * size);
    const lazy = new Float64Array(size);

    for (let i = 0; i < n; i++) {
        names[i] = stars[i].name;
        treeVal[size + i] = stars[i].score;
        treeIdx[size + i] = i;
    }
    for (let i = n; i < size; i++) {
        treeVal[size + i] = NEG_INF;
        treeIdx[size + i] = i;
    }

    function pull(k) {
        const left = k << 1;
        const right = left | 1;
        if (treeVal[left] >= treeVal[right]) {
            treeVal[k] = treeVal[left];
            treeIdx[k] = treeIdx[left];
        } else {
            treeVal[k] = treeVal[right];
            treeIdx[k] = treeIdx[right];
        }
        treeVal[k] += lazy[k];
    }

    for (let k = size - 1; k >= 1; k--) {
        pull(k);
    }

    function apply(node, delta) {
        treeVal[node] += delta;
        if (node < size) {
            lazy[node] += delta;
        }
    }

    function pushPath(p) {
        for (let s = height; s >= 1; s--) {
            const k = p >> s;
            const d = lazy[k];
            if (d !== 0) {
                apply(k << 1, d);
                apply((k << 1) | 1, d);
                lazy[k] = 0;
            }
        }
    }

    function buildUp(p) {
        while (p > 1) {
            p >>= 1;
            pull(p);
        }
    }

    function rangeAdd(lIdx, rIdx, delta) {
        const l0 = lIdx + size;
        const r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        let l = l0;
        let r = r0 + 1;
        while (l < r) {
            if (l & 1) apply(l++, delta);
            if (r & 1) apply(--r, delta);
            l >>= 1;
            r >>= 1;
        }
        buildUp(l0);
        buildUp(r0);
    }

    function pointSet(posIdx, val) {
        const p = posIdx + size;
        pushPath(p);
        treeVal[p] = val;
        treeIdx[p] = posIdx;
        buildUp(p);
    }

    function rangeMax(lIdx, rIdx) {
        const l0 = lIdx + size;
        const r0 = rIdx + size;
        pushPath(l0);
        pushPath(r0);
        let l = l0;
        let r = r0 + 1;
        let bestVal = NEG_INF;
        let bestIdx = -1;
        while (l < r) {
            if (l & 1) {
                if (treeVal[l] > bestVal || (treeVal[l] === bestVal && (bestIdx === -1 || treeIdx[l] < bestIdx))) {
                    bestVal = treeVal[l];
                    bestIdx = treeIdx[l];
                }
                l++;
            }
            if (r & 1) {
                r--;
                if (treeVal[r] > bestVal || (treeVal[r] === bestVal && (bestIdx === -1 || treeIdx[r] < bestIdx))) {
                    bestVal = treeVal[r];
                    bestIdx = treeIdx[r];
                }
            }
            l >>= 1;
            r >>= 1;
        }
        return [bestVal, bestIdx];
    }

    function findPrefixRange(code) {
        let lo = 0, hi = n;
        while (lo < hi) {
            const mid = (lo + hi) >> 1;
            if (names[mid] < code) lo = mid + 1;
            else hi = mid;
        }
        const left = lo;
        if (left >= n || !names[left].startsWith(code)) {
            return [1, 0];
        }
        lo = left;
        hi = n - 1;
        while (lo < hi) {
            const mid = (lo + hi + 1) >> 1;
            if (names[mid].startsWith(code)) lo = mid;
            else hi = mid - 1;
        }
        return [left, lo];
    }

    const pickedIdx = new Int32Array(n);
    const pickedVal = new Float64Array(n);
    const out = [];

    for (let qi = 0; qi < q; qi++) {
        const op = nextToken();
        const code = nextToken();
        if (op === 'BOOST') {
            const delta = nextInt();
            if (delta !== 0) {
                const [l, r] = findPrefixRange(code);
                if (l <= r) {
                    rangeAdd(l, r, delta);
                }
            }
        } else {
            const k = nextInt();
            const [l, r] = findPrefixRange(code);
            if (l > r) {
                out.push('none');
            } else {
                const avail = r - l + 1;
                const take = k < avail ? k : avail;
                if (take === 1) {
                    const [val, idx] = rangeMax(l, r);
                    out.push(`${names[idx]}=${val}`);
                } else {
                    const parts = new Array(take);
                    for (let t = 0; t < take; t++) {
                        const [val, idx] = rangeMax(l, r);
                        pickedIdx[t] = idx;
                        pickedVal[t] = val;
                        parts[t] = `${names[idx]}=${val}`;
                        pointSet(idx, NEG_INF);
                    }
                    for (let t = 0; t < take; t++) {
                        pointSet(pickedIdx[t], pickedVal[t]);
                    }
                    out.push(parts.join(' '));
                }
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

Let $L = 20$ be the maximum length of a designation/code and $K_{\text{sum}} = \sum k \le 200\,000$.

| Method | Time Complexity | Space Complexity | Handles $n, q = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Naive Linear Filter + Sort** | $\mathcal{O}(q \cdot n \log n)$ | $\mathcal{O}(n)$ | No (TLE) |
| **Sorted Prefix + Linear `TOP` Scan** | $\mathcal{O}(n \log n + q \cdot n)$ | $\mathcal{O}(n)$ | No (TLE) |
| **Sorted Prefix + Iterative Lazy SegTree (Pro)** | **$\mathcal{O}(n L \log n + q L \log n + (q + K_{\text{sum}}) \log n)$** | **$\mathcal{O}(n)$** | **Yes (< 1s in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **C# locale-dependent string sort** | `string.Compare` / default `Array.Sort` uses culture rules that differ from ASCII digits-before-letters! | Explicitly uses `string.CompareOrdinal(...)` and `StringComparison.Ordinal`. |
| **Score drift & `NEG_INF` overflow** | Scores reach $\pm 10^{14}$; `-4e15` could break if added without bounds or exceed 32-bit `int`. | Uses 64-bit `long` / `long long` / `Float64Array` (`NEG_INF = -4e15`, safe inside $9 \times 10^{15}$). |
| **Missing `+= lazy[k]` inside bottom-up `pull`** | `buildUp` overwrites `treeVal[k]` at an ancestor where `rangeAdd` just set `lazy[k]`. | `pull(k)` adds `lazy[k]` after taking `max(left, right)`. |
| **Negative zero `-0` from `BOOST code -0`** | `-0` prints `-0` in C if handled weirdly as float or could confuse float comparisons. | `val === 0 ? 0 : val * sign` in JS and exact integer parsing elsewhere. |
| **Prefix matches 0 stars or fewer than `k` stars** | Printing blank line instead of `none`, or extracting `k > avail` stars (`NEG_INF`!). | Checks `if (l > r) print "none"` and caps `take = min(k, r - l + 1)`. |
| **Dictionary tie-breaking (`lyr2` vs `lyra`)** | Picking right child when `treeVal[left] == treeVal[right]`, or failing on right-side segtree merge order. | `pull` checks `>=` (prefers smaller left index), and `rangeMax` checks `ti < bestIdx` on equal scores! |

---

## 11. Key Takeaways

1. **Sorting turns dynamic prefix queries into static range queries:** Every prefix `code` maps cleanly to one contiguous range `[L .. R]` in $\mathcal{O}(|\text{code}| \log n)$, AND the sorted order itself eliminates string comparisons inside the segment tree!
2. **Bounded $\sum k$ unlocks pop-and-restore top-$k$:** When $\sum k \le 2 \times 10^5$, temporarily hiding the range winner at `NEG_INF` and restoring all `take` elements afterward gives $\mathcal{O}(k \log n)$ per shortlist without maintaining top-$k$ arrays at every tree node.
3. **Always verify ordinal string ordering across languages:** C#'s `CompareOrdinal` vs `Compare` and JavaScript's `<` vs `localeCompare` are frequent silent WA traps on digit-letter tie-breaking problems!
