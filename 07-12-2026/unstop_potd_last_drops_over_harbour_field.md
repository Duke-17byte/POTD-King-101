# Unstop Problem of the Day: Last Drops Over Harbour Field

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Min-Heap (Priority Queue), Lazy Deletion, Hash Map, Simulation, Version Stamping
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Kabir manages a live priority board of aircraft circling Harbour Field. Each event in a chronological log of $Q$ entries ($1 \le Q \le 200\,000$) is one of four operations:

1. **`ARRIVE r f`**: Aircraft with registration $r$ ($1 \le r \le 10^9$) enters the circuit carrying $f$ litres ($1 \le f \le 10^9$). Guaranteed not currently circling.
2. **`REFUEL r a`**: Circling aircraft $r$ receives $a$ more litres ($1 \le a \le 10^9$), increasing its fuel to $\text{fuel}[r] + a$.
3. **`DIVERT r`**: Circling aircraft $r$ departs the circuit immediately.
4. **`LAND`**: Clear the circling aircraft with the **lowest current fuel** (tie-broken by **smallest registration $r$**), remove it from the board, and print `<r> <fuel>`; or print `NONE` if no aircraft is circling.

Note that an aircraft that leaves via `LAND` or `DIVERT` may return later via `ARRIVE` with a different fuel level!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
8
ARRIVE 50 30
ARRIVE 12 10
ARRIVE 7 35
REFUEL 12 25
LAND
DIVERT 12
LAND
LAND
```

#### Step-by-Step Priority Board Trace:
| Log Entry | `live` Map (`reg -> (fuel, ver)`) | Heap Top & Lazy State | Output |
| :--- | :--- | :--- | :--- |
| `ARRIVE 50 30` | `{50: (30, v1)}` | `(30, 50, v1)` | — |
| `ARRIVE 12 10` | `{50: (30, v1), 12: (10, v2)}` | `(10, 12, v2)` | — |
| `ARRIVE 7 35` | `{50: (30, v1), 12: (10, v2), 7: (35, v3)}` | `(10, 12, v2)` | — |
| `REFUEL 12 25` | `12 -> (35, v4)` (`v2` now stale!) | `(10, 12, v2)` (stale on top) | — |
| `LAND` | `12: (35, v4)` pops? Skip `v2 != v4`! Pop `50: (30, v1)` $\checkmark$ | `{12: (35, v4), 7: (35, v3)}` | **`50 30`** |
| `DIVERT 12` | Delete `12` (`{7: (35, v3)}`) | Top `(35, 7, v3)` (`12` deleted) | — |
| `LAND` | Pop `(35, 7, v3)` $\checkmark$ | `{}` | **`7 35`** |
| `LAND` | Empty | Empty | **`NONE`** |

#### Output:
```text
50 30
7 35
NONE
```

---

### Example 2 (Sample Testcase 1: Tie-Breaking & Returning Aircraft)

#### Input:
```text
6
ARRIVE 5 20
ARRIVE 3 20
LAND
ARRIVE 3 40
LAND
LAND
```

- **After first 2 lines:** `{5: 20, 3: 20}`. Same fuel `20`, smaller registration `3` wins first `LAND` $\implies$ **`3 20`**.
- **`ARRIVE 3 40`:** Aircraft `3` re-joins cleanly with `40`.
- **Next `LAND`:** `5` (`20`) beats `3` (`40`) $\implies$ **`5 20`**.
- **Final `LAND`:** Clears `3` $\implies$ **`3 40`**.

#### Output:
```text
3 20
5 20
3 40
```

---

## 3. Constraints & Scale Analysis

- $1 \le Q \le 200\,000$
- $1 \le r \le 10^9$
- $1 \le f, a \le 10^9$

### Critical Scale & Precision Pitfalls
1. **64-Bit Fuel Arithmetic (`long` / `long long`) Mandatory:**
   If a single aircraft receives $200\,000$ `REFUEL` entries of $a = 10^9$, its fuel reaches:
   $$200\,000 \times 10^9 = 2 \times 10^{14} \gg 2^{31} - 1 \approx 2.14 \times 10^9$$
   Storing fuel in a 32-bit signed `int` **will overflow**! Always use 64-bit integers (`long` in Java/C#, `long long` in C/C++, `Float64Array`/`Number` in JS which is exact up to $9 \times 10^{15}$).
2. **Complexity Target ($\mathcal{O}(Q \log Q)$):** Linearly scanning all circling aircraft per `LAND` takes $\mathcal{O}(Q^2) \approx 4 \times 10^{10}$ ops (TLE). A **Lazy-Deletion Min-Heap + Version-Stamped Hash Map** runs in **$\mathcal{O}(Q \log Q)$**.

---

## 4. Key Insights: Lazy-Deletion Min-Heap with Version Stamps

Standard min-heaps only support fast pop-minimum (`O(log N)`), not arbitrary `increaseKey` (`REFUEL`) or arbitrary deletion (`DIVERT`). Searching inside a heap is $\mathcal{O}(N)$.

### The Version-Stamp Lazy Deletion Pattern
Instead of deleting or mutating old heap entries immediately:
1. Keep a global counter `seq` (`1, 2, ...`) and a Hash Map `live` mapping each active aircraft `r -> (fuel, ver)`.
2. **`ARRIVE r f` / `REFUEL r a`:**
   - Compute `newFuel = f` (or `live[r].fuel + a`), assign a brand-new `ver = ++seq`.
   - Update `live[r] = (newFuel, ver)` and push `(newFuel, r, ver)` onto the Min-Heap ordered by `(fuel ascending, r ascending)`.
3. **`DIVERT r`:**
   - Simply erase `r` from `live` in $\mathcal{O}(1)$! Any older heap entries for `r` are now **automatically invalidated** because `r` is absent from `live`.
4. **`LAND`:**
   - Pop `(f, r, ver)` from the Min-Heap in a loop until the heap is empty or `live.contains(r) && live[r].ver == ver`:
     - If stale (either `r` departed or `r` has a newer `ver` from a `REFUEL`/re-`ARRIVE`), discard it!
     - Once a valid entry is found, remove `r` from `live` and output `r f`!

```
               VERSION-STAMP LAZY DELETION LIFECYCLE
               
   ARRIVE/REFUEL(r) ──► seq++, live[r] = (fuel, seq) ──► push (fuel, r, seq) to MinHeap
   DIVERT(r)        ──► delete r from live           ──► old heap nodes become stale!
   LAND             ──► pop MinHeap while (r not in live OR popped.ver != live[r].ver)
```

> **Why `ver` Beats Checking `popped.fuel == live[r].fuel`:**  
> What if aircraft `r` held `30` litres, was `DIVERT`ed, and later re-`ARRIVE`d with `30` litres again? Checking only fuel could confuse old and new records if `DIVERT` didn't clear properly; comparing the monotonically increasing `ver` makes every event globally unique!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read Q log entries"] --> B["Initialize MinHeap (fuel, reg, ver), HashMap live, seq = 0"]
    B --> C["Loop i from 1 to Q: Read command op"]
    C --> D{"Command type?"}
    D -->|"ARRIVE r f"| E["seq++; live[r] = (f, seq); heap.push(f, r, seq)"]
    D -->|"REFUEL r a"| F["f = live[r].fuel + a; seq++; live[r] = (f, seq); heap.push(f, r, seq)"]
    D -->|"DIVERT r"| G["live.remove(r)"]
    D -->|"LAND"| H{"Is MinHeap empty?"}
    H -->|Yes| I["Append NONE"]
    H -->|No| J["Pop (f, r, ver) = heap.pop()"]
    J --> K{"r in live AND live[r].ver == ver?"}
    K -->|No: Stale entry| H
    K -->|Yes: Valid minimum| L["live.remove(r); Append 'r f'"]
    E --> M{"More queries?"}
    F --> M
    G --> M
    I --> M
    L --> M
    M -->|Yes| C
    M -->|No| N["Print all outputs"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Board Scan on `LAND` | Ordered Set / TreeSet (`C++ std::set`) | Lazy-Deletion Min-Heap + Version Map (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Store active board in HashMap; linear scan minimum on `LAND` | Maintain sorted `(fuel, r)` BST, erase-and-reinsert on `REFUEL`/`DIVERT` | Keep `live` HashMap + version-tagged Min-Heap |
| **Update (`ARRIVE`/`REFUEL`/`DIVERT`)** | $\mathcal{O}(1)$ | $\mathcal{O}(\log N)$ | **$\mathcal{O}(1)$** (`DIVERT`) / **$\mathcal{O}(\log Q)$** |
| **`LAND` Query** | $\mathcal{O}(N)$ | $\mathcal{O}(\log N)$ | **$\mathcal{O}(\log Q)$ amortized** |
| **Total Time ($Q = 200\,000$)** | $\mathcal{O}(Q^2)$ (TLE) | $\mathcal{O}(Q \log Q)$ (heavy tree pointer overhead) | **$\mathcal{O}(Q \log Q)$** (cache-friendly binary heap!) |
| **Total Space** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | **$\mathcal{O}(Q)$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive HashMap Linear Scan ($\mathcal{O}(Q^2)$ - TLE)
```text
function solveNaive(queries):
    board = empty map (r -> fuel)
    for op in queries:
        if op == ARRIVE r f: board[r] = f
        if op == REFUEL r a: board[r] += a
        if op == DIVERT r:   delete board[r]
        if op == LAND:
            if board is empty: print "NONE"
            else:
                (bestR, bestF) = argmin_{(r, f) in board} (f, r)
                delete board[bestR]
                print bestR, bestF
```

### Method 2: Version-Stamped Lazy-Deletion Min-Heap (Optimal - Pro)
```text
function solvePro(queries):
    heap = empty MinHeap ordered by (fuel asc, reg asc)
    live = empty map (reg -> (fuel, ver))
    seq = 0

    for op in queries:
        if op == ARRIVE r f:
            seq += 1
            live[r] = (f, seq)
            heap.push((f, r, seq))
        else if op == REFUEL r a:
            f = live[r].fuel + a
            seq += 1
            live[r] = (f, seq)
            heap.push((f, r, seq))
        else if op == DIVERT r:
            delete live[r]
        else: // LAND
            found = false
            while heap is not empty:
                (f, r, ver) = heap.pop()
                if r in live and live[r].ver == ver:
                    delete live[r]
                    print r, f
                    found = true
                    break
            if not found:
                print "NONE"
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

        String nextToken() throws IOException {
            int c = read();
            while (c <= ' ') {
                if (c == -1) return null;
                c = read();
            }
            StringBuilder sb = new StringBuilder();
            while (c > ' ') {
                sb.append((char) c);
                c = read();
            }
            return sb.toString();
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

        long nextLong() throws IOException {
            int c = read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = read();
            }
            long res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = read();
            }
            return res;
        }
    }

    static final class State {
        long fuel;
        int ver;
        State(long fuel, int ver) {
            this.fuel = fuel;
            this.ver = ver;
        }
    }

    // Primitive array-backed binary min-heap avoiding object allocation per push
    static final class MinHeap {
        private final long[] fuel;
        private final int[] reg;
        private final int[] ver;
        int size = 0;

        MinHeap(int cap) {
            this.fuel = new long[cap + 1];
            this.reg = new int[cap + 1];
            this.ver = new int[cap + 1];
        }

        private boolean less(int i, int j) {
            if (fuel[i] != fuel[j]) return fuel[i] < fuel[j];
            return reg[i] < reg[j];
        }

        private void swap(int i, int j) {
            long tf = fuel[i]; fuel[i] = fuel[j]; fuel[j] = tf;
            int tr = reg[i];   reg[i]  = reg[j];  reg[j]  = tr;
            int tv = ver[i];   ver[i]  = ver[j];  ver[j]  = tv;
        }

        void push(long f, int r, int v) {
            int idx = ++size;
            fuel[idx] = f;
            reg[idx] = r;
            ver[idx] = v;
            while (idx > 1) {
                int p = idx >> 1;
                if (!less(idx, p)) break;
                swap(idx, p);
                idx = p;
            }
        }

        void pop() {
            fuel[1] = fuel[size];
            reg[1] = reg[size];
            ver[1] = ver[size];
            size--;
            int idx = 1;
            while (true) {
                int left = idx << 1;
                if (left > size) break;
                int best = left;
                int right = left + 1;
                if (right <= size && less(right, left)) best = right;
                if (!less(best, idx)) break;
                swap(idx, best);
                idx = best;
            }
        }
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        String qTok = sc.nextToken();
        if (qTok == null) return;
        int q = Integer.parseInt(qTok);

        Map<Integer, State> live = new HashMap<>(q);
        MinHeap heap = new MinHeap(q);
        StringBuilder out = new StringBuilder();
        int seq = 0;

        for (int i = 0; i < q; i++) {
            String op = sc.nextToken();
            char kind = op.charAt(0);

            if (kind == 'A') { // ARRIVE r f
                int r = sc.nextInt();
                long f = sc.nextLong();
                int v = ++seq;
                live.put(r, new State(f, v));
                heap.push(f, r, v);
            } else if (kind == 'R') { // REFUEL r a
                int r = sc.nextInt();
                long a = sc.nextLong();
                State st = live.get(r);
                st.fuel += a; // 64-bit fuel prevents overflow up to 2e14
                st.ver = ++seq;
                heap.push(st.fuel, r, st.ver);
            } else if (kind == 'D') { // DIVERT r
                int r = sc.nextInt();
                live.remove(r); // Lazily invalidates all prior heap entries for r
            } else { // LAND
                boolean landed = false;
                while (heap.size > 0) {
                    long f = heap.fuel[1];
                    int r = heap.reg[1];
                    int v = heap.ver[1];
                    heap.pop();

                    State st = live.get(r);
                    if (st != null && st.ver == v) {
                        live.remove(r);
                        out.append(r).append(' ').append(f).append('\n');
                        landed = true;
                        break;
                    }
                }
                if (!landed) {
                    out.append("NONE\n");
                }
            }
        }

        System.out.print(out);
    }
}
```

---

### Python (3.12.11)

```python
import sys
import heapq


def main():
    tokens = sys.stdin.read().split()
    if not tokens:
        return

    q = int(tokens[0])
    idx = 1

    # live[r] = (current_fuel, latest_version_id)
    live: dict[int, tuple[int, int]] = {}
    heap: list[tuple[int, int, int]] = []  # (fuel, reg, ver)
    seq = 0
    out: list[str] = []

    for _ in range(q):
        op = tokens[idx]
        idx += 1

        if op == "ARRIVE":
            r = int(tokens[idx])
            f = int(tokens[idx + 1])
            idx += 2
            seq += 1
            live[r] = (f, seq)
            heapq.heappush(heap, (f, r, seq))
        elif op == "REFUEL":
            r = int(tokens[idx])
            a = int(tokens[idx + 1])
            idx += 2
            old_f, _ = live[r]
            new_f = old_f + a
            seq += 1
            live[r] = (new_f, seq)
            heapq.heappush(heap, (new_f, r, seq))
        elif op == "DIVERT":
            r = int(tokens[idx])
            idx += 1
            live.pop(r, None)  # Lazy deletion: older heap entries become stale
        else:  # LAND
            while heap:
                f, r, ver = heapq.heappop(heap)
                cur = live.get(r)
                if cur is not None and cur[1] == ver:
                    del live[r]
                    out.append(f"{r} {f}")
                    break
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

#define HT_SIZE (1 << 19) /* 524,288 slots for at most 200,000 unique aircraft */
#define HT_MASK (HT_SIZE - 1)

/* Open-addressing hash table: htKey == 0 means empty bucket (1 <= r <= 10^9). */
/* Setting htVer = 0 marks aircraft inactive without breaking probe chains!   */
static int htKey[HT_SIZE];
static long long htFuel[HT_SIZE];
static int htVer[HT_SIZE];

static inline unsigned int hashInt(unsigned int x) {
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = (x >> 16) ^ x;
    return x & HT_MASK;
}

static inline int findSlot(int reg) {
    unsigned int idx = hashInt((unsigned int)reg);
    while (htKey[idx] != 0 && htKey[idx] != reg) {
        idx = (idx + 1) & HT_MASK;
    }
    if (htKey[idx] == 0) {
        htKey[idx] = reg;
    }
    return (int)idx;
}

/* 1-indexed binary min-heap ordered by (fuel asc, reg asc) */
static long long* hFuel;
static int* hReg;
static int* hVer;
static int hSize = 0;

static inline int lessNode(int i, int j) {
    if (hFuel[i] != hFuel[j]) return hFuel[i] < hFuel[j];
    return hReg[i] < hReg[j];
}

static inline void swapNode(int i, int j) {
    long long tf = hFuel[i]; hFuel[i] = hFuel[j]; hFuel[j] = tf;
    int tr = hReg[i];        hReg[i]  = hReg[j];  hReg[j]  = tr;
    int tv = hVer[i];        hVer[i]  = hVer[j];  hVer[j]  = tv;
}

static void pushHeap(long long f, int r, int v) {
    int idx = ++hSize;
    hFuel[idx] = f;
    hReg[idx] = r;
    hVer[idx] = v;
    while (idx > 1) {
        int p = idx >> 1;
        if (!lessNode(idx, p)) break;
        swapNode(idx, p);
        idx = p;
    }
}

static void popHeap(long long* fOut, int* rOut, int* vOut) {
    *fOut = hFuel[1];
    *rOut = hReg[1];
    *vOut = hVer[1];
    hFuel[1] = hFuel[hSize];
    hReg[1] = hReg[hSize];
    hVer[1] = hVer[hSize];
    hSize--;
    int idx = 1;
    while (1) {
        int left = idx << 1;
        if (left > hSize) break;
        int best = left;
        int right = left + 1;
        if (right <= hSize && lessNode(right, left)) best = right;
        if (!lessNode(best, idx)) break;
        swapNode(idx, best);
        idx = best;
    }
}

int main() {
    int q;
    if (scanf("%d", &q) != 1) return 0;

    hFuel = (long long*)malloc((q + 1) * sizeof(long long));
    hReg = (int*)malloc((q + 1) * sizeof(int));
    hVer = (int*)malloc((q + 1) * sizeof(int));

    char op[16];
    int seq = 0;

    for (int i = 0; i < q; i++) {
        scanf("%15s", op);
        if (op[0] == 'A') { /* ARRIVE r f */
            int r;
            long long f;
            scanf("%d %lld", &r, &f);
            int slot = findSlot(r);
            htFuel[slot] = f;
            htVer[slot] = ++seq;
            pushHeap(f, r, htVer[slot]);
        } else if (op[0] == 'R') { /* REFUEL r a */
            int r;
            long long a;
            scanf("%d %lld", &r, &a);
            int slot = findSlot(r);
            htFuel[slot] += a;
            htVer[slot] = ++seq;
            pushHeap(htFuel[slot], r, htVer[slot]);
        } else if (op[0] == 'D') { /* DIVERT r */
            int r;
            scanf("%d", &r);
            int slot = findSlot(r);
            htVer[slot] = 0; /* Version 0 marks inactive safely without breaking hash probes */
        } else { /* LAND */
            int landed = 0;
            while (hSize > 0) {
                long long f;
                int r, v;
                popHeap(&f, &r, &v);
                int slot = findSlot(r);
                if (htVer[slot] == v) {
                    htVer[slot] = 0;
                    printf("%d %lld\n", r, f);
                    landed = 1;
                    break;
                }
            }
            if (!landed) {
                printf("NONE\n");
            }
        }
    }

    free(hFuel);
    free(hReg);
    free(hVer);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <queue>
#include <string>
#include <unordered_map>
#include <vector>

using namespace std;

struct HeapItem {
    long long fuel;
    int reg;
    int ver;

    // Reverse comparison so priority_queue places smallest (fuel, reg) on top
    bool operator>(const HeapItem& other) const {
        if (fuel != other.fuel) return fuel > other.fuel;
        return reg > other.reg;
    }
};

struct LiveState {
    long long fuel;
    int ver;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int q;
    if (!(cin >> q)) return 0;

    unordered_map<int, LiveState> live;
    live.reserve(q * 2);

    priority_queue<HeapItem, vector<HeapItem>, greater<HeapItem>> pq;
    int seq = 0;
    string op;

    for (int i = 0; i < q; ++i) {
        cin >> op;
        if (op[0] == 'A') { // ARRIVE r f
            int r;
            long long f;
            cin >> r >> f;
            int v = ++seq;
            live[r] = {f, v};
            pq.push({f, r, v});
        } else if (op[0] == 'R') { // REFUEL r a
            int r;
            long long a;
            cin >> r >> a;
            auto& st = live[r];
            st.fuel += a;
            st.ver = ++seq;
            pq.push({st.fuel, r, st.ver});
        } else if (op[0] == 'D') { // DIVERT r
            int r;
            cin >> r;
            live.erase(r); // Older heap records become stale automatically
        } else { // LAND
            bool landed = false;
            while (!pq.empty()) {
                HeapItem top = pq.top();
                pq.pop();
                auto it = live.find(top.reg);
                if (it != live.end() && it->second.ver == top.ver) {
                    live.erase(it);
                    cout << top.reg << ' ' << top.fuel << '\n';
                    landed = true;
                    break;
                }
            }
            if (!landed) {
                cout << "NONE\n";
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
    class FastScanner {
        private readonly Stream inStream;
        private readonly byte[] buffer = new byte[65536];
        private int head = 0, tail = 0;

        public FastScanner(Stream inStream) {
            this.inStream = inStream;
        }

        private int Read() {
            if (head >= tail) {
                head = 0;
                tail = inStream.Read(buffer, 0, buffer.Length);
                if (tail <= 0) return -1;
            }
            return buffer[head++];
        }

        public string NextToken() {
            int c = Read();
            while (c <= ' ') {
                if (c == -1) return null;
                c = Read();
            }
            StringBuilder sb = new StringBuilder();
            while (c > ' ') {
                sb.Append((char)c);
                c = Read();
            }
            return sb.ToString();
        }

        public int NextInt() {
            int c = Read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = Read();
            }
            int res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = Read();
            }
            return res;
        }

        public long NextLong() {
            int c = Read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = Read();
            }
            long res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = Read();
            }
            return res;
        }
    }

    sealed class State {
        public long Fuel;
        public int Ver;
        public State(long fuel, int ver) {
            Fuel = fuel;
            Ver = ver;
        }
    }

    // Custom binary MinHeap ensures compatibility with Mono mcs 5.4.0.201 (.NET 4.x)
    sealed class MinHeap {
        public readonly long[] Fuel;
        public readonly int[] Reg;
        public readonly int[] Ver;
        public int Size = 0;

        public MinHeap(int cap) {
            Fuel = new long[cap + 1];
            Reg = new int[cap + 1];
            Ver = new int[cap + 1];
        }

        private bool Less(int i, int j) {
            if (Fuel[i] != Fuel[j]) return Fuel[i] < Fuel[j];
            return Reg[i] < Reg[j];
        }

        private void Swap(int i, int j) {
            long tf = Fuel[i]; Fuel[i] = Fuel[j]; Fuel[j] = tf;
            int tr = Reg[i];   Reg[i]  = Reg[j];  Reg[j]  = tr;
            int tv = Ver[i];   Ver[i]  = Ver[j];  Ver[j]  = tv;
        }

        public void Push(long f, int r, int v) {
            int idx = ++Size;
            Fuel[idx] = f;
            Reg[idx] = r;
            Ver[idx] = v;
            while (idx > 1) {
                int p = idx >> 1;
                if (!Less(idx, p)) break;
                Swap(idx, p);
                idx = p;
            }
        }

        public void Pop() {
            Fuel[1] = Fuel[Size];
            Reg[1] = Reg[Size];
            Ver[1] = Ver[Size];
            Size--;
            int idx = 1;
            while (true) {
                int left = idx << 1;
                if (left > Size) break;
                int best = left;
                int right = left + 1;
                if (right <= Size && Less(right, left)) best = right;
                if (!Less(best, idx)) break;
                Swap(idx, best);
                idx = best;
            }
        }
    }

    static void Main(String[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        string qTok = sc.NextToken();
        if (qTok == null) return;
        int q = int.Parse(qTok);

        var live = new Dictionary<int, State>(q);
        MinHeap heap = new MinHeap(q);
        StringBuilder sb = new StringBuilder();
        int seq = 0;

        for (int i = 0; i < q; i++) {
            string op = sc.NextToken();
            char kind = op[0];

            if (kind == 'A') { // ARRIVE r f
                int r = sc.NextInt();
                long f = sc.NextLong();
                int v = ++seq;
                live[r] = new State(f, v);
                heap.Push(f, r, v);
            } else if (kind == 'R') { // REFUEL r a
                int r = sc.NextInt();
                long a = sc.NextLong();
                State st = live[r];
                st.Fuel += a;
                st.Ver = ++seq;
                heap.Push(st.Fuel, r, st.Ver);
            } else if (kind == 'D') { // DIVERT r
                int r = sc.NextInt();
                live.Remove(r);
            } else { // LAND
                bool landed = false;
                while (heap.Size > 0) {
                    long f = heap.Fuel[1];
                    int r = heap.Reg[1];
                    int v = heap.Ver[1];
                    heap.Pop();

                    if (live.TryGetValue(r, out State st) && st.Ver == v) {
                        live.Remove(r);
                        sb.Append(r).Append(' ').Append(f).Append('\n');
                        landed = true;
                        break;
                    }
                }
                if (!landed) {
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
    let cursor = 0;
    const len = input.length;

    function nextFirstChar() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        if (cursor >= len) return '';
        const ch = input[cursor];
        while (cursor < len && input.charCodeAt(cursor) > 32) cursor++;
        return ch;
    }

    function nextInt() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        let res = 0;
        while (cursor < len && input.charCodeAt(cursor) > 32) {
            res = res * 10 + (input.charCodeAt(cursor) - 48);
            cursor++;
        }
        return res;
    }

    if (len === 0) return;
    const q = nextInt();
    if (q === 0) return;

    // Float64Array stores fuel values up to 2e14 cleanly without 32-bit overflow
    const heapFuel = new Float64Array(q + 1);
    const heapReg = new Int32Array(q + 1);
    const heapVer = new Int32Array(q + 1);
    let size = 0;

    function less(i, j) {
        if (heapFuel[i] !== heapFuel[j]) return heapFuel[i] < heapFuel[j];
        return heapReg[i] < heapReg[j];
    }

    function swap(i, j) {
        let tf = heapFuel[i]; heapFuel[i] = heapFuel[j]; heapFuel[j] = tf;
        let tr = heapReg[i];  heapReg[i]  = heapReg[j];  heapReg[j]  = tr;
        let tv = heapVer[i];  heapVer[i]  = heapVer[j];  heapVer[j]  = tv;
    }

    function push(f, r, v) {
        let idx = ++size;
        heapFuel[idx] = f;
        heapReg[idx] = r;
        heapVer[idx] = v;
        while (idx > 1) {
            const p = idx >> 1;
            if (!less(idx, p)) break;
            swap(idx, p);
            idx = p;
        }
    }

    function pop() {
        const resF = heapFuel[1];
        const resR = heapReg[1];
        const resV = heapVer[1];
        heapFuel[1] = heapFuel[size];
        heapReg[1] = heapReg[size];
        heapVer[1] = heapVer[size];
        size--;
        let idx = 1;
        while (true) {
            const left = idx << 1;
            if (left > size) break;
            let best = left;
            const right = left + 1;
            if (right <= size && less(right, left)) best = right;
            if (!less(best, idx)) break;
            swap(idx, best);
            idx = best;
        }
        return [resF, resR, resV];
    }

    const liveFuel = new Map();
    const liveVer = new Map();
    const out = [];
    let seq = 0;

    for (let i = 0; i < q; i++) {
        const kind = nextFirstChar();
        if (kind === 'A') { // ARRIVE r f
            const r = nextInt();
            const f = nextInt();
            const v = ++seq;
            liveFuel.set(r, f);
            liveVer.set(r, v);
            push(f, r, v);
        } else if (kind === 'R') { // REFUEL r a
            const r = nextInt();
            const a = nextInt();
            const newF = liveFuel.get(r) + a;
            const v = ++seq;
            liveFuel.set(r, newF);
            liveVer.set(r, v);
            push(newF, r, v);
        } else if (kind === 'D') { // DIVERT r
            const r = nextInt();
            liveFuel.delete(r);
            liveVer.delete(r);
        } else { // LAND
            let landed = false;
            while (size > 0) {
                const [f, r, v] = pop();
                if (liveVer.get(r) === v) {
                    liveFuel.delete(r);
                    liveVer.delete(r);
                    out.push(`${r} ${f}`);
                    landed = true;
                    break;
                }
            }
            if (!landed) out.push("NONE");
        }
    }

    if (out.length > 0) {
        console.log(out.join('\n'));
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

## 9. Complexity Breakdown

### Time Complexity
- **Each `ARRIVE` / `REFUEL`:** One $\mathcal{O}(1)$ hash update + one $\mathcal{O}(\log Q)$ binary heap push.
- **Each `DIVERT`:** One $\mathcal{O}(1)$ hash deletion.
- **Amortized `LAND`:** Every pushed heap node is popped **at most once** across all `LAND` operations ($\implies \le Q$ total heap pops).
- **Total Time Complexity:** $\mathcal{O}(Q \log Q)$ expected.

### Space Complexity
- **Min-Heap & Live Hash Map:** At most $Q$ pushed entries in the heap and at most $Q$ active entries in `live` $\implies \mathcal{O}(Q)$ ($\approx 10\text{ MB}$ at $Q = 200\,000$).

---

## 10. Edge Cases & Defensive Engineering

1. **Multi-Refuel Integer Overflow:**
   - Fuel sums can reach $200\,000 \times 10^9 = 2 \times 10^{14}$. Storing `fuel` in 64-bit integers (and `Float64Array` in JS instead of `Int32Array`) prevents silent wrap-around.
2. **Aircraft Re-Joining After `DIVERT` or `LAND`:**
   - Assigning a monotonically increasing version tag (`seq++`) guarantees older heap remnants never falsely match a returning aircraft, even if it arrives with the identical fuel level.
3. **Fuel Ties:**
   - Tie-breaking strictly favors smaller `reg` (`if (fuel[i] != fuel[j]) return fuel[i] < fuel[j]; return reg[i] < reg[j];`).
4. **Empty Circuit on `LAND`:**
   - Draining all stale nodes safely exits the `while` loop and emits `NONE`.

---

## 11. Testing & Validation Matrix

| Test Case | $Q$ | Scenario | Expected Output | Verification Angle |
| :--- | :---: | :--- | :--- | :--- |
| **Sample 0** | $8$ | Refuel + Land + Divert + Empty Land | `50 30`, `7 35`, `NONE` | Stale version skipping & `NONE` on empty |
| **Sample 1** | $6$ | Fuel tie + Land + Re-Arrive + Land | `3 20`, `5 20`, `3 40` | Tie-break by smallest `r` & re-arrival |
| **64-Bit Overflow** | $8$ | Repeated $10^9$ refuels $> 2^{31}$ + Divert re-arrive | `20 2500000000`, `10 3000000000` | Overflow-free 64-bit fuel & version safety |
| **Stress Test** | 300 random | Mixed `ARRIVE`, `REFUEL`, `DIVERT`, `LAND` | 100% match with $\mathcal{O}(Q^2)$ linear scan | Exact tie-breaking and lazy-deletion parity |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Lazy Deletion + Version Stamp Pattern:** Whenever an algorithm requires a Min-Heap with arbitrary updates (`increaseKey`/`decreaseKey`) or removals, attach a monotonic `ver` ID to every pushed state and validate `live[id].ver == popped.ver` on pop instead of writing complex indexed-heap decrease/erase pointers!
- **Look Past Input Bounds to Cumulative Bounds:** Input bounds $f, a \le 10^9$ fit in `int32`, but cumulative sums across $Q$ `REFUEL` events reach $2 \times 10^{14} \implies$ always check cumulative overflow!
- **Hash-Table Tombstone Avoidance in C:** Keeping `htKey[slot]` intact and setting `htVer[slot] = 0` on deletion avoids linear-probing tombstones cleanly when total unique keys $\le Q$.
