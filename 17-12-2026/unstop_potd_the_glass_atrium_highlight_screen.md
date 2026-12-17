# Unstop Problem of the Day: The Glass Atrium Highlight Screen

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Hash Map, Max-Heap (Priority Queue), Lazy Deletion, Coordinate Compression, Real-Time Leaderboard
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (FAANG / Tier-1 Tech)

---

## 1. Problem Statement

You are maintaining a live popularity leaderboard over $M$ chronological museum log entries ($1 \le M \le 200\,000$). Exhibits have sparse integer codes $c \in [1, 10^9]$.

Each log entry is one of three operations:
1. **`V c d` (Visitor Feedback):**
   - If exhibit `c` has been withdrawn (`R c` appeared earlier), **ignore this feedback permanently**.
   - Otherwise, if `c` has never received valid feedback before, it becomes known with initial popularity `0`, and its popularity becomes `pop[c] + d` ($-10\,000 \le d \le 10\,000$).
2. **`R c` (Withdraw Exhibit):**
   - Exhibit `c` is permanently removed and barred from the screen (even if `c` was never seen before). Any future `V c d` for `c` is ignored.
3. **`Q` (Screen Refresh):**
   - Print **`c p`** for the active (known and not withdrawn) exhibit with the **highest popularity `p`** (ties broken by **smaller code `c`**).
   - If no active exhibit exists (or all remaining exhibits were withdrawn), print **`NONE`**.
   - **Note:** Popularity `p` can be **negative** or **zero**, and negative-popularity active exhibits are still eligible!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
9
R 500
V 500 9
V 1000000000 4
V 73 4
Q
V 73 1
Q
V 73 -10
Q
```

#### Chronological Simulation:
| Entry | State of `pop` / `withdrawn` | Action / Heap Top Check | Output |
| :--- | :--- | :--- | :--- |
| `R 500` | `withdrawn = {500}` | `500` is permanently barred before any feedback | — |
| `V 500 9` | `withdrawn = {500}` | `500` is barred $\implies$ ignored! | — |
| `V 1000000000 4` | `{10^9: 4}` | Push `(4, 10^9)` | — |
| `V 73 4` | `{10^9: 4, 73: 4}` | Push `(4, 73)` | — |
| **`Q`** | `{10^9: 4, 73: 4}` | Tie at `4`: smaller code `73` beats `10^9` | **`73 4`** |
| `V 73 1` | `{10^9: 4, 73: 5}` | Push `(5, 73)` | — |
| **`Q`** | `{10^9: 4, 73: 5}` | Top `(5, 73)` matches `pop[73] == 5` | **`73 5`** |
| `V 73 -10` | `{10^9: 4, 73: -5}` | Push `(-5, 73)` (old `(5, 73)` becomes stale) | — |
| **`Q`** | `{10^9: 4, 73: -5}` | Pop stale `(5, 73)` and `(4, 73)`; top `(4, 10^9)` matches | **`1000000000 4`** |

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
9
V 40 5
V 17 5
Q
V 17 -2
Q
R 40
Q
R 17
Q
```

#### Output:
```text
17 5
40 5
17 3
NONE
```

#### Explanation:
- Both `40` and `17` reach popularity `5`, so `17 < 40` wins (`17 5`).
- `17` drops by `-2` to `3`, so `40` leads (`40 5`).
- `R 40` withdraws `40`, leaving `17` on top (`17 3`).
- `R 17` withdraws `17`, leaving zero active exhibits (`NONE`).

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Implies |
| :--- | :--- | :--- |
| Log Entries ($M$) | $1 \le M \le 200\,000$ | Scanning all active exhibits on each `Q` takes $\mathcal{O}(M^2)$ (**TLE**). Need $\mathcal{O}(\log M)$ amortized per event. |
| Exhibit Code ($c$) | $1 \le c \le 10^9$ | Too sparse for a direct array of size $10^9$! Use a Hash Map / Dictionary (or Coordinate Compression in C/C++). |
| Delta ($d$) | $-10\,000 \le d \le 10\,000$ | Cumulative popularity lies in $[-2 \times 10^9, +2 \times 10^9]$. Using **64-bit integers** (`long` / `long long`) prevents any edge overflow. |
| Negative Popularity | Allowed | Never initialize `bestPop = 0` or treat `0` as "missing"! Always track membership explicitly. |

---

## 4. Visual Architecture: Hash Map + Lazy-Deletion Max-Heap

Instead of deleting or updating arbitrary elements inside the middle of a binary heap, combine:
1. **State Map (`pop` / `withdrawn`):** $\mathcal{O}(1)$ lookup holding the exact **current** popularity of every active exhibit (and whether a code is permanently barred).
2. **Binary Max-Heap (`pq`):** Ordered by **highest `pop` first**, then **smallest code `c` first**.

```text
  On V c d:
    ├─ if c is withdrawn ──► ignore!
    └─ pop[c] += d       ──► push (pop[c], c) onto Max-Heap   [old entries stay lazily]

  On R c:
    └─ mark c withdrawn (remove from active pop map)          [heap untouched in O(1)!]

  On Q:
    └─ while heap not empty:
         peek top = (topP, topC)
         if topC is active AND pop[topC] == topP:
            return "topC topP"   (guaranteed valid & optimal!)
         else:
            popHeap()            (discard stale / withdrawn entry)
       if heap empty: return "NONE"
```

### Subtle Proof: Do We Even Need a Version Counter?

Notice that if exhibit `c` currently has active popularity `P`, **any** heap entry `(topP, c)` with `topP != P` fails `pop[c] == topP` and is discarded. And if an older copy of `(P, c)` happened to match `pop[c] == P` (e.g., `c` dropped from `5` to `3` and later returned to `5`), displaying `(c, P)` is still 100% accurate — and if `c` later changes away from `5` or gets withdrawn, **all** `(5, c)` copies automatically become stale together!

Because each `V` pushes at most **1** entry, total heap pushes $\le M$, so total lazy pops across the entire run are also $\le M$ (**amortized $\mathcal{O}(\log M)$ per query**)!

---

## 5. Flowchart of Optimal Algorithm

```mermaid
flowchart TD
    Start(["Read M, init pop map, withdrawn set, max-heap"]) --> Loop{"More log entries?"}
    Loop -- "No" --> Done(["Flush buffered output"])
    Loop -- "Yes" --> Op{"Entry type?"}
    Op -- "V c d" --> BarChk{"Is c withdrawn?"}
    BarChk -- "Yes" --> Loop
    BarChk -- "No" --> Push["pop[c] = pop.getOrDefault(c, 0) + d<br/>Push (pop[c], c) to Max-Heap"] --> Loop
    Op -- "R c" --> Withdraw["Mark c withdrawn, remove c from active map"] --> Loop
    Op -- "Q" --> Clean{"Heap non-empty?"}
    Clean -- "No" --> OutNone["Append 'NONE'"] --> Loop
    Clean -- "Yes" --> Fresh{"topC active AND<br/>pop[topC] == topP ?"}
    Fresh -- "Yes" --> OutTop["Append 'topC topP'"] --> Loop
    Fresh -- "No (stale/barred)" --> Pop["Pop heap top"] --> Clean

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Done fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Map Scan on Every `Q` ($\mathcal{O}(M^2)$ Time, $\mathcal{O}(M)$ Space)
Maintain `active` map and `withdrawn` set; on every `Q`, scan every active `(c, p)` entry to find the max `p` (tie-breaking on smallest `c`).
- **Why it fails:** $100{,}000$ `V` events followed by $100{,}000$ `Q` events performs $10^{10}$ checks (**TLE**).
- **Pseudocode:**
```text
function naiveScreen(events):
    active = map(), withdrawn = set()
    for e in events:
        if e is V c d:
            if c not in withdrawn: active[c] = active.get(c, 0) + d
        else if e is R c:
            withdrawn.add(c); active.remove(c)
        else:
            if active is empty: print "NONE"
            else: print min-code max-pop entry by scanning active
```

---

### Method 2: Better — Balanced BST (`TreeSet` / `std::set`) ($\mathcal{O}(M \log M)$ Time, $\mathcal{O}(M)$ Space)
Maintain `pop` map + `withdrawn` set + a balanced BST sorted by `(-pop, c)`. On `V` or `R`, explicitly erase the old `(oldPop, c)` node from the BST and insert `(newPop, c)`.
- **Pros:** Worst-case $\mathcal{O}(\log M)$ per operation with zero stale entries.
- **Cons:** Higher constant factor (pointer-heavy RB-tree nodes) and requires implementing or allocating balanced BST nodes in C/JS/Python.

---

### Method 3: Pro (Optimal) — Hash Map + Lazy-Deletion Binary Max-Heap ($\mathcal{O}(M \log M)$ Time, $\mathcal{O}(M)$ Space)
Keep only a hash map (or coordinate-compressed flat arrays in C/C++) + flat binary max-heap. Let lazy deletion discard stale/withdrawn entries only when they reach the top during `Q`.

```text
function proScreen(events):
    pop = empty map       // active code -> popularity
    withdrawn = empty set
    maxHeap = empty max-heap ordered by (popularity DESC, code ASC)

    for e in events:
        if e is V c d:
            if c in withdrawn: continue
            pop[c] = pop.get(c, 0) + d
            maxHeap.push((pop[c], c))
        else if e is R c:
            withdrawn.add(c)
            pop.delete(c)
        else if e is Q:
            while maxHeap not empty:
                (topP, topC) = maxHeap.peek()
                if topC in pop and pop[topC] == topP:
                    append output "{topC} {topP}"
                    break
                maxHeap.pop()
            if maxHeap is empty:
                append output "NONE"
```

---

## 7. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner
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

        int nextOp() throws IOException {
            int c = readByte();
            while (c >= 0 && c <= ' ') c = readByte();
            if (c < 0) return -1;
            int op = c;
            while (c > ' ') c = readByte();
            return op;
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

    private static boolean higher(long p1, int c1, long p2, int c2) {
        if (p1 != p2) return p1 > p2;
        return c1 < c2;
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int M = fs.nextInt();
        if (M <= 0) return;

        HashMap<Integer, Long> pop = new HashMap<>(Math.min(M * 2, 1 << 19));
        HashSet<Integer> withdrawn = new HashSet<>();

        // Flat 1-indexed binary max-heap (avoids 200k node/array allocations)
        long[] hPop = new long[M + 1];
        int[] hCode = new int[M + 1];
        int hSize = 0;

        StringBuilder out = new StringBuilder();

        for (int i = 0; i < M; i++) {
            int op = fs.nextOp();
            if (op == 'V') {
                int c = fs.nextInt();
                int d = fs.nextInt();
                if (withdrawn.contains(c)) continue;
                long nxt = pop.getOrDefault(c, 0L) + d;
                pop.put(c, nxt);

                int idx = ++hSize;
                while (idx > 1) {
                    int par = idx >> 1;
                    if (!higher(nxt, c, hPop[par], hCode[par])) break;
                    hPop[idx] = hPop[par];
                    hCode[idx] = hCode[par];
                    idx = par;
                }
                hPop[idx] = nxt;
                hCode[idx] = c;
            } else if (op == 'R') {
                int c = fs.nextInt();
                withdrawn.add(c);
                pop.remove(c);
            } else if (op == 'Q') {
                while (hSize > 0) {
                    int topC = hCode[1];
                    long topP = hPop[1];
                    Long cur = pop.get(topC);
                    if (cur != null && cur == topP) {
                        out.append(topC).append(' ').append(topP).append('\n');
                        break;
                    }
                    // Pop stale or withdrawn entry
                    long lastP = hPop[hSize];
                    int lastC = hCode[hSize];
                    hSize--;
                    if (hSize > 0) {
                        int idx = 1;
                        while ((idx << 1) <= hSize) {
                            int best = idx << 1;
                            int right = best + 1;
                            if (right <= hSize && higher(hPop[right], hCode[right], hPop[best], hCode[best])) {
                                best = right;
                            }
                            if (!higher(hPop[best], hCode[best], lastP, lastC)) break;
                            hPop[idx] = hPop[best];
                            hCode[idx] = hCode[best];
                            idx = best;
                        }
                        hPop[idx] = lastP;
                        hCode[idx] = lastC;
                    }
                }
                if (hSize == 0) {
                    out.append("NONE\n");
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


def main():
    tokens = sys.stdin.buffer.read().split() if hasattr(sys.stdin, "buffer") else sys.stdin.read().split()
    if not tokens:
        return

    m = int(tokens[0])
    ptr = 1

    # pop[c] = current int popularity if active, None if permanently withdrawn
    pop = {}
    pq = []

    # Pack (-pop << 30) | c into one int: smaller (-pop) = higher pop, smaller c wins ties
    SHIFT = 30
    MASK = (1 << SHIFT) - 1

    heappush = heapq.heappush
    heappop = heapq.heappop
    out = []

    for _ in range(m):
        op = tokens[ptr]
        ptr += 1
        ch = op[0] if isinstance(op, (bytes, bytearray)) else ord(op[0])

        if ch == 86:  # 'V'
            c = int(tokens[ptr])
            d = int(tokens[ptr + 1])
            ptr += 2
            cur = pop.get(c, 0)
            if cur is not None:
                cur += d
                pop[c] = cur
                heappush(pq, ((-cur) << SHIFT) | c)
        elif ch == 82:  # 'R'
            c = int(tokens[ptr])
            ptr += 1
            pop[c] = None
        else:  # 'Q'
            while pq:
                top = pq[0]
                c = top & MASK
                p = -(top >> SHIFT)
                if pop.get(c) == p:
                    out.append(f"{c} {p}")
                    break
                heappop(pq)
            else:
                out.append("NONE")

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

static inline int next_op(void) {
    int c = read_char();
    while (c >= 0 && c <= ' ') c = read_char();
    if (c < 0) return -1;
    int op = c;
    while (c > ' ') c = read_char();
    return op;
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

static inline void write_ll(long long v) {
    char tmp[24];
    int n = 0;
    unsigned long long uv;
    if (v < 0) {
        write_bytes("-", 1);
        uv = (unsigned long long)(-(v + 1)) + 1ULL;
    } else {
        uv = (unsigned long long)v;
    }
    if (uv == 0) {
        tmp[n++] = '0';
    } else {
        while (uv > 0) {
            tmp[n++] = (char)('0' + (uv % 10));
            uv /= 10;
        }
    }
    if (out_pos + n > (int)sizeof(out_buf)) flush_out();
    while (n > 0) out_buf[out_pos++] = tmp[--n];
}

static int cmp_int(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);
}

static int find_id(const int *uniq, int uCnt, int target) {
    int lo = 0, hi = uCnt - 1;
    while (lo <= hi) {
        int mid = lo + ((hi - lo) >> 1);
        if (uniq[mid] == target) return mid;
        if (uniq[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

static inline int higher(long long p1, int id1, long long p2, int id2) {
    if (p1 != p2) return p1 > p2;
    return id1 < id2; /* uniq is strictly sorted, so smaller id == smaller code */
}

int main(void) {
    int M = next_int();
    if (M <= 0) return 0;

    char *ops = (char *)malloc((size_t)M * sizeof(char));
    int *qc = (int *)malloc((size_t)M * sizeof(int));
    int *qd = (int *)malloc((size_t)M * sizeof(int));
    int *codes = (int *)malloc((size_t)M * sizeof(int));
    int cCnt = 0;

    for (int i = 0; i < M; i++) {
        int op = next_op();
        ops[i] = (char)op;
        if (op == 'V') {
            qc[i] = next_int();
            qd[i] = next_int();
            codes[cCnt++] = qc[i];
        } else if (op == 'R') {
            qc[i] = next_int();
            codes[cCnt++] = qc[i];
        }
    }

    int U = 0;
    if (cCnt > 0) {
        qsort(codes, (size_t)cCnt, sizeof(int), cmp_int);
        codes[U++] = codes[0];
        for (int i = 1; i < cCnt; i++) {
            if (codes[i] != codes[U - 1]) {
                codes[U++] = codes[i];
            }
        }
    }

    int uCap = U > 0 ? U : 1;
    signed char *state = (signed char *)calloc((size_t)uCap, sizeof(signed char));
    long long *pop = (long long *)calloc((size_t)uCap, sizeof(long long));

    long long *hPop = (long long *)malloc((size_t)(M + 1) * sizeof(long long));
    int *hId = (int *)malloc((size_t)(M + 1) * sizeof(int));
    int hSize = 0;

    for (int i = 0; i < M; i++) {
        char op = ops[i];
        if (op == 'V') {
            int id = find_id(codes, U, qc[i]);
            if (state[id] == -1) continue;
            state[id] = 1;
            long long nxt = pop[id] + qd[i];
            pop[id] = nxt;

            int idx = ++hSize;
            while (idx > 1) {
                int par = idx >> 1;
                if (!higher(nxt, id, hPop[par], hId[par])) break;
                hPop[idx] = hPop[par];
                hId[idx] = hId[par];
                idx = par;
            }
            hPop[idx] = nxt;
            hId[idx] = id;
        } else if (op == 'R') {
            int id = find_id(codes, U, qc[i]);
            state[id] = -1;
        } else if (op == 'Q') {
            while (hSize > 0) {
                int topId = hId[1];
                long long topP = hPop[1];
                if (state[topId] == 1 && pop[topId] == topP) {
                    write_ll(codes[topId]);
                    write_bytes(" ", 1);
                    write_ll(topP);
                    write_bytes("\n", 1);
                    break;
                }
                long long lastP = hPop[hSize];
                int lastId = hId[hSize];
                hSize--;
                if (hSize > 0) {
                    int idx = 1;
                    while ((idx << 1) <= hSize) {
                        int best = idx << 1;
                        int right = best + 1;
                        if (right <= hSize && higher(hPop[right], hId[right], hPop[best], hId[best])) {
                            best = right;
                        }
                        if (!higher(hPop[best], hId[best], lastP, lastId)) break;
                        hPop[idx] = hPop[best];
                        hId[idx] = hId[best];
                        idx = best;
                    }
                    hPop[idx] = lastP;
                    hId[idx] = lastId;
                }
            }
            if (hSize == 0) {
                write_bytes("NONE\n", 5);
            }
        }
    }
    flush_out();

    free(ops);
    free(qc);
    free(qd);
    free(codes);
    free(state);
    free(pop);
    free(hPop);
    free(hId);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <cstdio>
#include <queue>
#include <string>
#include <utility>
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

static inline int nextOp() {
    int c = readChar();
    while (c >= 0 && c <= ' ') c = readChar();
    if (c < 0) return -1;
    int op = c;
    while (c > ' ') c = readChar();
    return op;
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

static inline void appendLL(string& out, long long v) {
    char tmp[24];
    int n = 0;
    unsigned long long uv;
    if (v < 0) {
        out.push_back('-');
        uv = static_cast<unsigned long long>(-(v + 1)) + 1ULL;
    } else {
        uv = static_cast<unsigned long long>(v);
    }
    if (uv == 0) {
        tmp[n++] = '0';
    } else {
        while (uv > 0) {
            tmp[n++] = static_cast<char>('0' + (uv % 10));
            uv /= 10;
        }
    }
    while (n > 0) out.push_back(tmp[--n]);
}

int main() {
    int M = nextInt();
    if (M <= 0) return 0;

    vector<char> ops(M);
    vector<int> qc(M), qd(M), codes;
    codes.reserve(M);

    for (int i = 0; i < M; ++i) {
        int op = nextOp();
        ops[i] = static_cast<char>(op);
        if (op == 'V') {
            qc[i] = nextInt();
            qd[i] = nextInt();
            codes.push_back(qc[i]);
        } else if (op == 'R') {
            qc[i] = nextInt();
            codes.push_back(qc[i]);
        }
    }

    sort(codes.begin(), codes.end());
    codes.erase(unique(codes.begin(), codes.end()), codes.end());
    int U = static_cast<int>(codes.size());

    vector<signed char> state(U, 0);
    vector<long long> pop(U, 0LL);

    // Store (popularity, -id) so std::priority_queue breaks ties toward smaller id (smaller code)
    priority_queue<pair<long long, int>> pq;

    string out;
    out.reserve(static_cast<size_t>(M) * 12);

    for (int i = 0; i < M; ++i) {
        char op = ops[i];
        if (op == 'V') {
            int id = static_cast<int>(lower_bound(codes.begin(), codes.end(), qc[i]) - codes.begin());
            if (state[id] == -1) continue;
            state[id] = 1;
            long long nxt = pop[id] + qd[i];
            pop[id] = nxt;
            pq.push({nxt, -id});
        } else if (op == 'R') {
            int id = static_cast<int>(lower_bound(codes.begin(), codes.end(), qc[i]) - codes.begin());
            state[id] = -1;
        } else if (op == 'Q') {
            while (!pq.empty()) {
                auto top = pq.top();
                int topId = -top.second;
                long long topP = top.first;
                if (state[topId] == 1 && pop[topId] == topP) {
                    appendLL(out, codes[topId]);
                    out.push_back(' ');
                    appendLL(out, topP);
                    out.push_back('\n');
                    break;
                }
                pq.pop();
            }
            if (pq.empty()) {
                out.append("NONE\n", 5);
            }
        }
    }

    if (!out.empty()) {
        fwrite(out.data(), 1, out.size(), stdout);
    }
    return 0;
}
```

---

### C# (`mcs 5.4.0.201`)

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

        public int NextOp() {
            int c = ReadByte();
            while (c >= 0 && c <= ' ') c = ReadByte();
            if (c < 0) return -1;
            int op = c;
            while (c > ' ') c = ReadByte();
            return op;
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

    private static bool Higher(long p1, int c1, long p2, int c2) {
        if (p1 != p2) return p1 > p2;
        return c1 < c2;
    }

    static void Main(String[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int M = reader.NextInt();
        if (M <= 0) return;

        Dictionary<int, long> pop = new Dictionary<int, long>();
        HashSet<int> withdrawn = new HashSet<int>();

        long[] hPop = new long[M + 1];
        int[] hCode = new int[M + 1];
        int hSize = 0;

        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < M; i++) {
            int op = reader.NextOp();
            if (op == 'V') {
                int c = reader.NextInt();
                int d = reader.NextInt();
                if (withdrawn.Contains(c)) continue;
                long cur;
                pop.TryGetValue(c, out cur);
                long nxt = cur + d;
                pop[c] = nxt;

                int idx = ++hSize;
                while (idx > 1) {
                    int par = idx >> 1;
                    if (!Higher(nxt, c, hPop[par], hCode[par])) break;
                    hPop[idx] = hPop[par];
                    hCode[idx] = hCode[par];
                    idx = par;
                }
                hPop[idx] = nxt;
                hCode[idx] = c;
            } else if (op == 'R') {
                int c = reader.NextInt();
                withdrawn.Add(c);
                pop.Remove(c);
            } else if (op == 'Q') {
                while (hSize > 0) {
                    int topC = hCode[1];
                    long topP = hPop[1];
                    long cur;
                    if (pop.TryGetValue(topC, out cur) && cur == topP) {
                        sb.Append(topC).Append(' ').Append(topP).Append('\n');
                        break;
                    }
                    long lastP = hPop[hSize];
                    int lastC = hCode[hSize];
                    hSize--;
                    if (hSize > 0) {
                        int idx = 1;
                        while ((idx << 1) <= hSize) {
                            int best = idx << 1;
                            int right = best + 1;
                            if (right <= hSize && Higher(hPop[right], hCode[right], hPop[best], hCode[best])) {
                                best = right;
                            }
                            if (!Higher(hPop[best], hCode[best], lastP, lastC)) break;
                            hPop[idx] = hPop[best];
                            hCode[idx] = hCode[best];
                            idx = best;
                        }
                        hPop[idx] = lastP;
                        hCode[idx] = lastC;
                    }
                }
                if (hSize == 0) {
                    sb.Append("NONE\n");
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
    let ptr = 0;

    function nextTokenChar() {
        while (ptr < len && input.charCodeAt(ptr) <= 32) ptr++;
        if (ptr >= len) return 0;
        const ch = input.charCodeAt(ptr);
        while (ptr < len && input.charCodeAt(ptr) > 32) ptr++;
        return ch;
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

    const M = nextInt();
    if (M <= 0) return;

    // pop maps code -> number (active popularity) or null (permanently withdrawn)
    const pop = new Map();
    const hPop = new Float64Array(M + 1);
    const hCode = new Int32Array(M + 1);
    let hSize = 0;

    function higher(p1, c1, p2, c2) {
        if (p1 !== p2) return p1 > p2;
        return c1 < c2;
    }

    function pushHeap(p, c) {
        let idx = ++hSize;
        while (idx > 1) {
            const par = idx >> 1;
            if (!higher(p, c, hPop[par], hCode[par])) break;
            hPop[idx] = hPop[par];
            hCode[idx] = hCode[par];
            idx = par;
        }
        hPop[idx] = p;
        hCode[idx] = c;
    }

    function popHeap() {
        const lastP = hPop[hSize];
        const lastC = hCode[hSize];
        hSize--;
        if (hSize === 0) return;
        let idx = 1;
        while ((idx << 1) <= hSize) {
            let best = idx << 1;
            const right = best + 1;
            if (right <= hSize && higher(hPop[right], hCode[right], hPop[best], hCode[best])) {
                best = right;
            }
            if (!higher(hPop[best], hCode[best], lastP, lastC)) break;
            hPop[idx] = hPop[best];
            hCode[idx] = hCode[best];
            idx = best;
        }
        hPop[idx] = lastP;
        hCode[idx] = lastC;
    }

    const out = [];
    for (let i = 0; i < M; i++) {
        const op = nextTokenChar();
        if (op === 86) { // 'V'
            const c = nextInt();
            const d = nextInt();
            const cur = pop.get(c);
            if (cur === null) continue;
            const nxt = (cur === undefined ? 0 : cur) + d;
            pop.set(c, nxt);
            pushHeap(nxt, c);
        } else if (op === 82) { // 'R'
            const c = nextInt();
            pop.set(c, null);
        } else if (op === 81) { // 'Q'
            while (hSize > 0) {
                const topC = hCode[1];
                const topP = hPop[1];
                const cur = pop.get(topC);
                if (cur !== null && cur !== undefined && cur === topP) {
                    out.push(`${topC} ${topP}`);
                    break;
                }
                popHeap();
            }
            if (hSize === 0) {
                out.push("NONE");
            }
        }
    }

    if (out.length > 0) {
        process.stdout.write(out.join("\n") + "\n");
    }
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

## 8. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Naive Active-Map Scan** | $\mathcal{O}(M^2)$ | $\mathcal{O}(M)$ | TLE when many exhibits and refreshes interleave. |
| **Balanced BST (`std::set` / RB-Tree)** | $\mathcal{O}(M \log M)$ | $\mathcal{O}(M)$ | High constant factor due to per-node pointer allocations. |
| **Hash Map / Coord. Compression + Lazy Max-Heap (Pro)** | **$\mathcal{O}(M \log M)$** | **$\mathcal{O}(M)$** | **Optimal:** At most $M$ pushes & $M$ pops; zero node pointer chasing. |

---

## 9. Edge Cases & Pitfalls

| Edge Case | Input Scenario | Expected Behavior | How Our Solution Prevents Mistakes |
| :--- | :--- | :--- | :--- |
| **Pre-emptive withdrawal** | `R 500` followed by `V 500 9` | `500` stays permanently ignored | `R` inserts into `withdrawn` (or sets `null`/`-1`) even if unseen. |
| **All exhibits negative** | `V 10 -5`, `Q` | `10 -5` | Never uses `0` as a sentinel for "empty"; checks `pop` membership explicitly. |
| **Zero popularity** | `V 7 5`, `V 7 -5`, `Q` | `7 0` | Explicit `pop` membership distinguishes active `0` from withdrawn/unseen. |
| **Tie-breaking** | `V 40 5`, `V 17 5`, `Q` | `17 5` | Heap comparator prefers smaller `c` when popularities match. |
| **Empty / all withdrawn** | `Q` initially, or after all `R` | `NONE` | Stale/withdrawn entries pop cleanly until `hSize == 0`, outputting `NONE`. |
| **Drop then return to same score** | `V 5 10`, `V 5 -2`, `V 5 2`, `Q` | `5 10` | Checking `pop[topC] == topP` cleanly treats the top `(10, 5)` as valid. |

---

## 10. Key Takeaways

1. **Lazy Deletion beats manual heap `decreaseKey` / `remove`:** Pushing a new entry on each update and pruning stale tops only when queried keeps binary heaps ~25 lines with strictly amortized $\mathcal{O}(\log M)$ work.
2. **Distinguish "Unseen" vs "Active (including 0 or negative)" vs "Withdrawn":** Use `null` / `-1` sentinel states so `R c` permanently bars even never-seen exhibit codes.
3. **Coordinate Compression eliminates hash-collision risk in C/C++:** Sorting and deduplicating up to $M$ exhibit codes makes `id`-indexed arrays cache-friendly and $\mathcal{O}(M \log M)$ worst-case deterministic.
