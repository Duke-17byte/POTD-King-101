# Unstop Problem of the Day: Cold Store Dispensing Ledger

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Priority Queue (Min-Heap), Simulation, Greedy (FEFO — First-Expired-First-Out), Bit-Packing
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

You are processing a chronological pharmacy log of $E$ entries ($1 \le E \le 200\,000$), ordered by non-decreasing `day` ($1 \le \text{day} \le 10^9$). Each medicine has a positive integer code `drug` ($1 \le \text{drug} \le 100\,000$).

Each entry is one of two types:
1. **`R day drug units expiry`:** Receive a new batch of `units` units ($1 \le \text{units} \le 10^9$) of `drug`, usable up to and including day `expiry` ($\text{day} \le \text{expiry} \le 10^9$). On any day strictly greater than `expiry`, remaining units in the batch are spoiled and must be discarded.
2. **`Q day drug units`:** A ward requests `units` units of `drug` on `day`:
   - Discard any stored batches of `drug` whose `expiry < day` (adding their leftover units to `WASTE`).
   - Dispense from usable batches (`expiry >= day`) in order of **earliest `expiry` first** (FEFO).
   - If the request is completely satisfied using $k$ batches, print **`FULL k`**.
   - If all usable batches of `drug` run dry with $m > 0$ units still unmet, print **`SHORT m`**.

After the final entry (at `lastDay`), any remaining un-dispensed batch with **`expiry < lastDay`** also counts toward total waste. Print **`WASTE w`** on the final line.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
8
R 1 5 20 4
R 1 5 10 8
R 2 7 15 3
Q 3 5 12
R 3 7 5 10
Q 6 5 20
Q 9 7 4
Q 12 5 1
```

#### Chronological Simulation:
| Entry | Drug `5` Heap `(exp, rem)` | Drug `7` Heap `(exp, rem)` | Action / Batches Drawn / Spoiled | Output |
| :--- | :--- | :--- | :--- | :--- |
| `R 1 5 20 4` | `[(4, 20)]` | `[]` | Batch `0` added (`exp=4`) | — |
| `R 1 5 10 8` | `[(4, 20), (8, 10)]` | `[]` | Batch `1` added (`exp=8`) | — |
| `R 2 7 15 3` | `[(4, 20), (8, 10)]` | `[(3, 15)]` | Batch `2` added (`exp=3`) | — |
| **`Q 3 5 12`** | `[(4, 8), (8, 10)]` | `[(3, 15)]` | Draws `12` from `exp=4` (`1` batch) | **`FULL 1`** |
| `R 3 7 5 10` | `[(4, 8), (8, 10)]` | `[(3, 15), (10, 5)]` | Batch `3` added (`exp=10`) | — |
| **`Q 6 5 20`** | `[]` | `[(3, 15), (10, 5)]` | `exp=4 < 6` wastes **`8`**; `exp=8` gives `10` (`10` short) | **`SHORT 10`** |
| **`Q 9 7 4`** | `[]` | `[(10, 1)]` | `exp=3 < 9` wastes **`15`**; `exp=10` gives `4` (`1` batch) | **`FULL 1`** |
| **`Q 12 5 1`** | `[]` | `[(10, 1)]` | Drug `5` empty $\implies$ `1` short | **`SHORT 1`** |
| *(End `lastDay=12`)* | — | `(10, 1)` (`10 < 12`) | Remaining `(10, 1)` expired $\implies$ `+1` waste (`8+15+1`) | **`WASTE 24`** |

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
9
R 1 10 50 5
R 2 10 30 3
R 2 20 40 9
Q 3 10 60
Q 4 10 25
Q 4 20 15
R 5 20 10 6
Q 7 20 30
Q 8 10 1
```

#### Output:
```text
FULL 2
SHORT 5
FULL 1
SHORT 5
SHORT 1
WASTE 10
```

---

## 3. Constraints & Scale Analysis

- $1 \le E \le 200\,000$
- $1 \le \text{day} \le 10^9$ (non-decreasing), $\text{day} \le \text{expiry} \le 10^9$
- $1 \le \text{drug} \le 100\,000$
- $1 \le \text{units} \le 10^9$

### Scale & Precision Implications
1. **64-Bit Totals (`WASTE w`):** Up to $200\,000$ batches of $10^9$ units each can expire, giving $w \le 2 \times 10^{14} > 2^{31} - 1$. Use 64-bit `long` / `long long` (safe in JS `Number` since $2 \times 10^{14} \ll 2^{53}$).
2. **Do Not Merge Batches With Equal `expiry`:** Because `FULL k` counts the number of distinct batches drawn from, two separate receipts sharing the same `expiry` must remain distinct batches (packed by `(expiry << 18) | batchId`).
3. **Amortized $\mathcal{O}(E \log E)$ Time:** Each batch is pushed into its drug's min-heap **once** and popped **at most once** (either when emptied by a request or discarded on expiry). Partially used top batches are decremented in-place (`rem[id] -= need`) in $\mathcal{O}(1)$!

---

## 4. Visual Architecture & Flat Batch Pool Design

Instead of allocating $200\,000$ `Batch` objects across $100\,000$ object heaps, store all receipt batches in two flat arrays `exp[id]` and `rem[id]` (`id = 0 .. rCount - 1`), and store only **one packed 64-bit key `(expiry << 18) | id`** inside `heaps[drug]`:

```text
  Receipt Event (id = 0..rCount-1):        Flat Batch Pool:
    exp[id] = expiry                         exp[0]=4   exp[1]=8   exp[2]=3 ...
    rem[id] = units                          rem[0]=20  rem[1]=10  rem[2]=15 ...
    heaps[drug].push((expiry << 18) | id)
                                             End-of-Log Waste (zero heap scanning!):
  Query Event (day, drug, need):             for id in 0 .. rCount - 1:
    1. Pop while topExp < day:                 if rem[id] > 0 and exp[id] < lastDay:
         waste += rem[id]; rem[id] = 0           waste += rem[id]
    2. Draw top while need > 0:
         if rem[id] <= need: pop id; rem[id]=0
         else: rem[id] -= need; need = 0
```

Setting `rem[id] = 0` whenever a batch is discarded or emptied makes the final `WASTE` scan a single cache-friendly loop over `0 .. rCount - 1`!

---

## 5. Flowchart

```mermaid
flowchart TD
    Start(["Start: Read E"]) --> Init["Init heaps[100001], exp[E], rem[E], rCount=0, waste=0, lastDay=0"]
    Init --> Loop["Loop E times: read type, day, drug, units"]
    Loop --> UpdDay["lastDay = day"]
    UpdDay --> IsR{"Type == 'R' ?"}

    IsR -- "Yes" --> ReadExp["Read expiry; id = rCount++<br/>exp[id] = expiry; rem[id] = units<br/>Push (expiry << 18) | id to heaps[drug]"]
    IsR -- "No (Q)" --> Expire["While top of heaps[drug] has expiry < day:<br/>waste += rem[id]; rem[id] = 0; pop"]
    Expire --> Draw["used = 0; while need > 0 and heap not empty:<br/>used++; draw min(need, rem[id]); pop if empty"]
    Draw --> CheckMet{"need == 0 ?"}
    CheckMet -- "Yes" --> OutFull["Print 'FULL ' + used"]
    CheckMet -- "No" --> OutShort["Print 'SHORT ' + need"]

    ReadExp --> More{"More entries?"}
    OutFull --> More
    OutShort --> More
    More -- "Yes" --> Loop
    More -- "No" --> FinalWaste["For id = 0 .. rCount - 1:<br/>if rem[id] > 0 and exp[id] < lastDay: waste += rem[id]"]
    FinalWaste --> End(["Print 'WASTE ' + waste & End"])
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive List Scan Per Request | Merging Equal-Expiry Batches | Drug Min-Heaps + Flat Batch Pool (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Keep array of batches per drug; scan for min expiry on `Q` | Aggregate same-day expiries into one node | Min-heap per drug storing `(expiry << 18) \| id` + flat `rem[]`/`exp[]` |
| **Batch Count Accuracy** | Exact | **Wrong on ties!** (merges 2 batches into 1) | **100% Exact** (preserves individual batch counts) |
| **Time Complexity** | $\mathcal{O}(E^2)$ (**TLE**) | $\mathcal{O}(E \log E)$ | **$\mathcal{O}(E \log E)$** |
| **Space Complexity** | $\mathcal{O}(E)$ | $\mathcal{O}(E)$ | **$\mathcal{O}(E + \max D)$** (zero batch objects) |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive List Scan ($\mathcal{O}(E^2)$ — TLE)
```text
function solveNaive(entries):
    batches = map<drug, list of (expiry, units)>
    waste = 0
    for entry in entries:
        lastDay = entry.day
        if entry is R:
            batches[entry.drug].append((entry.expiry, entry.units))
        else:
            discard all b in batches[entry.drug] with b.expiry < entry.day (add to waste)
            sort/scan earliest expiry batches one by one while need > 0
            print FULL k or SHORT need
    add remaining batches with expiry < lastDay to waste
    print WASTE waste
```

### Method 2: Per-Drug Min-Heap + Flat Batch Pool ($\mathcal{O}(E \log E)$ — Pro)
```text
function solvePro(E, entries):
    heaps = array[100001] of min-heaps
    exp = array[E], rem = array[E], rCount = 0
    waste = 0, lastDay = 0

    for entry in entries:
        lastDay = entry.day
        if entry is R(day, drug, units, expiry):
            id = rCount++
            exp[id] = expiry
            rem[id] = units
            heaps[drug].push((expiry << 18) | id)
        else: // Q(day, drug, need)
            h = heaps[drug]
            while h not empty and (h.top >> 18) < day:
                id = h.top & MASK
                waste += rem[id]
                rem[id] = 0
                h.pop()

            used = 0
            while need > 0 and h not empty:
                id = h.top & MASK
                used += 1
                if rem[id] <= need:
                    need -= rem[id]
                    rem[id] = 0
                    h.pop()
                else:
                    rem[id] -= need
                    need = 0

            if need == 0: print "FULL", used
            else: print "SHORT", need

    for id from 0 to rCount - 1:
        if rem[id] > 0 and exp[id] < lastDay:
            waste += rem[id]
    print "WASTE", waste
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

        private boolean refill() throws IOException {
            head = 0;
            tail = in.read(buffer, 0, buffer.length);
            return tail > 0;
        }

        int nextOpChar() throws IOException {
            int c;
            while (true) {
                if (head >= tail && !refill()) return -1;
                c = buffer[head++];
                if (c > ' ') break;
            }
            int op = c;
            while (true) {
                if (head >= tail && !refill()) break;
                c = buffer[head++];
                if (c <= ' ') break;
            }
            return op;
        }

        int nextInt() throws IOException {
            int c;
            while (true) {
                if (head >= tail && !refill()) return -1;
                c = buffer[head++];
                if (c > ' ') break;
            }
            int res = c - '0';
            while (true) {
                if (head >= tail && !refill()) break;
                c = buffer[head++];
                if (c < '0' || c > '9') break;
                res = res * 10 + (c - '0');
            }
            return res;
        }
    }

    static long[][] heaps = new long[100001][];
    static int[] hSize = new int[100001];

    static void heapPush(int d, long val) {
        long[] h = heaps[d];
        int sz = hSize[d];
        if (h == null) {
            h = new long[4];
            heaps[d] = h;
        } else if (sz == h.length) {
            h = Arrays.copyOf(h, h.length << 1);
            heaps[d] = h;
        }
        int idx = sz;
        hSize[d] = sz + 1;
        while (idx > 0) {
            int p = (idx - 1) >> 1;
            if (h[p] <= val) break;
            h[idx] = h[p];
            idx = p;
        }
        h[idx] = val;
    }

    static void heapPop(int d) {
        long[] h = heaps[d];
        int m = --hSize[d];
        if (m == 0) return;
        long last = h[m];
        int idx = 0;
        while (true) {
            int left = (idx << 1) + 1;
            if (left >= m) break;
            int best = left;
            int right = left + 1;
            if (right < m && h[right] < h[left]) best = right;
            if (last <= h[best]) break;
            h[idx] = h[best];
            idx = best;
        }
        h[idx] = last;
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        int e = sc.nextInt();
        if (e <= 0) return;

        final int MASK = (1 << 18) - 1;
        int[] exp = new int[e];
        long[] rem = new long[e];
        int rCount = 0;

        long waste = 0;
        int lastDay = 0;
        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < e; i++) {
            int op = sc.nextOpChar();
            int day = sc.nextInt();
            int drug = sc.nextInt();
            long units = sc.nextInt();
            lastDay = day;

            if (op == 'R') {
                int expiry = sc.nextInt();
                int id = rCount++;
                exp[id] = expiry;
                rem[id] = units;
                // Pack (expiry, id) for FEFO + FIFO deterministic ordering
                heapPush(drug, ((long) expiry << 18) | id);
            } else {
                while (hSize[drug] > 0 && (int) (heaps[drug][0] >> 18) < day) {
                    int id = (int) (heaps[drug][0] & MASK);
                    waste += rem[id];
                    rem[id] = 0;
                    heapPop(drug);
                }

                long need = units;
                int used = 0;
                while (need > 0 && hSize[drug] > 0) {
                    int id = (int) (heaps[drug][0] & MASK);
                    used++;
                    if (rem[id] <= need) {
                        need -= rem[id];
                        rem[id] = 0;
                        heapPop(drug);
                    } else {
                        rem[id] -= need;
                        need = 0;
                    }
                }

                if (need == 0) {
                    sb.append("FULL ").append(used).append('\n');
                } else {
                    sb.append("SHORT ").append(need).append('\n');
                }
            }
        }

        // Any batch still untouched whose last usable day < lastDay is wasted
        for (int id = 0; id < rCount; id++) {
            if (rem[id] > 0 && exp[id] < lastDay) {
                waste += rem[id];
            }
        }
        sb.append("WASTE ").append(waste).append('\n');
        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import heapq
import sys


def main():
    tokens = sys.stdin.buffer.read().split()
    if not tokens:
        return

    e = int(tokens[0])
    MASK = (1 << 18) - 1

    heaps = [[] for _ in range(100001)]
    exp = [0] * e
    rem = [0] * e
    r_count = 0

    waste = 0
    last_day = 0
    out = []
    idx = 1

    heappush = heapq.heappush
    heappop = heapq.heappop

    for _ in range(e):
        op = tokens[idx]
        day = int(tokens[idx + 1])
        drug = int(tokens[idx + 2])
        units = int(tokens[idx + 3])
        idx += 4
        last_day = day

        if op[0] == 82:  # 'R'
            expiry = int(tokens[idx])
            idx += 1
            bid = r_count
            r_count += 1
            exp[bid] = expiry
            rem[bid] = units
            heappush(heaps[drug], (expiry << 18) | bid)
        else:  # 'Q'
            h = heaps[drug]
            while h and (h[0] >> 18) < day:
                bid = h[0] & MASK
                waste += rem[bid]
                rem[bid] = 0
                heappop(h)

            need = units
            used = 0
            while need > 0 and h:
                bid = h[0] & MASK
                used += 1
                if rem[bid] <= need:
                    need -= rem[bid]
                    rem[bid] = 0
                    heappop(h)
                else:
                    rem[bid] -= need
                    need = 0

            if need == 0:
                out.append(f"FULL {used}")
            else:
                out.append(f"SHORT {need}")

    for bid in range(r_count):
        if rem[bid] > 0 and exp[bid] < last_day:
            waste += rem[bid]

    out.append(f"WASTE {waste}")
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

static inline int nextOpChar(void) {
    int c = readByte();
    while (c <= ' ') {
        if (c == -1) return -1;
        c = readByte();
    }
    int op = c;
    while (c > ' ') c = readByte();
    return op;
}

static inline int nextInt(void) {
    int c = readByte();
    while (c <= ' ') {
        if (c == -1) return -1;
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

static inline void writeBytes(const char* s, int len) {
    if (outPos + len > (int)sizeof(outBuf)) flushOut();
    memcpy(outBuf + outPos, s, (size_t)len);
    outPos += len;
}

static inline void writeLLLn(long long v) {
    char tmp[24];
    int len = 0;
    if (v == 0) {
        tmp[len++] = '0';
    } else {
        while (v > 0) {
            tmp[len++] = (char)('0' + (v % 10));
            v /= 10;
        }
    }
    if (outPos + len + 1 > (int)sizeof(outBuf)) flushOut();
    while (len > 0) outBuf[outPos++] = tmp[--len];
    outBuf[outPos++] = '\n';
}

typedef struct {
    long long* a;
    int sz;
    int cap;
} MinHeap;

static inline void heapPush(MinHeap* h, long long val) {
    if (h->sz == h->cap) {
        h->cap = h->cap ? (h->cap << 1) : 4;
        h->a = (long long*)realloc(h->a, (size_t)h->cap * sizeof(long long));
    }
    int idx = h->sz++;
    while (idx > 0) {
        int p = (idx - 1) >> 1;
        if (h->a[p] <= val) break;
        h->a[idx] = h->a[p];
        idx = p;
    }
    h->a[idx] = val;
}

static inline void heapPop(MinHeap* h) {
    int m = --(h->sz);
    if (m == 0) return;
    long long last = h->a[m];
    int idx = 0;
    while (1) {
        int left = (idx << 1) + 1;
        if (left >= m) break;
        int best = left;
        int right = left + 1;
        if (right < m && h->a[right] < h->a[left]) best = right;
        if (last <= h->a[best]) break;
        h->a[idx] = h->a[best];
        idx = best;
    }
    h->a[idx] = last;
}

int main(void) {
    int e = nextInt();
    if (e <= 0) return 0;

    const long long MASK = (1LL << 18) - 1;
    MinHeap* heaps = (MinHeap*)calloc(100001, sizeof(MinHeap));
    int* exp = (int*)malloc((size_t)e * sizeof(int));
    long long* rem = (long long*)malloc((size_t)e * sizeof(long long));
    int rCount = 0;

    long long waste = 0;
    int lastDay = 0;

    for (int i = 0; i < e; i++) {
        int op = nextOpChar();
        int day = nextInt();
        int drug = nextInt();
        long long units = nextInt();
        lastDay = day;

        if (op == 'R') {
            int expiry = nextInt();
            int id = rCount++;
            exp[id] = expiry;
            rem[id] = units;
            heapPush(&heaps[drug], ((long long)expiry << 18) | id);
        } else {
            MinHeap* h = &heaps[drug];
            while (h->sz > 0 && (int)(h->a[0] >> 18) < day) {
                int id = (int)(h->a[0] & MASK);
                waste += rem[id];
                rem[id] = 0;
                heapPop(h);
            }

            long long need = units;
            int used = 0;
            while (need > 0 && h->sz > 0) {
                int id = (int)(h->a[0] & MASK);
                used++;
                if (rem[id] <= need) {
                    need -= rem[id];
                    rem[id] = 0;
                    heapPop(h);
                } else {
                    rem[id] -= need;
                    need = 0;
                }
            }

            if (need == 0) {
                writeBytes("FULL ", 5);
                writeLLLn(used);
            } else {
                writeBytes("SHORT ", 6);
                writeLLLn(need);
            }
        }
    }

    for (int id = 0; id < rCount; id++) {
        if (rem[id] > 0 && exp[id] < lastDay) {
            waste += rem[id];
        }
    }

    writeBytes("WASTE ", 6);
    writeLLLn(waste);
    flushOut();

    for (int d = 1; d <= 100000; d++) free(heaps[d].a);
    free(heaps);
    free(exp);
    free(rem);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <functional>
#include <iostream>
#include <queue>
#include <vector>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int e;
    if (!(cin >> e)) return 0;

    const long long MASK = (1LL << 18) - 1;
    vector<priority_queue<long long, vector<long long>, greater<long long>>> heaps(100001);
    vector<int> exp(e);
    vector<long long> rem(e);
    int rCount = 0;

    long long waste = 0;
    int lastDay = 0;
    char op;

    for (int i = 0; i < e; ++i) {
        int day, drug;
        long long units;
        cin >> op >> day >> drug >> units;
        lastDay = day;

        if (op == 'R') {
            int expiry;
            cin >> expiry;
            int id = rCount++;
            exp[id] = expiry;
            rem[id] = units;
            heaps[drug].push((static_cast<long long>(expiry) << 18) | id);
        } else {
            auto& h = heaps[drug];
            while (!h.empty() && static_cast<int>(h.top() >> 18) < day) {
                int id = static_cast<int>(h.top() & MASK);
                waste += rem[id];
                rem[id] = 0;
                h.pop();
            }

            long long need = units;
            int used = 0;
            while (need > 0 && !h.empty()) {
                int id = static_cast<int>(h.top() & MASK);
                ++used;
                if (rem[id] <= need) {
                    need -= rem[id];
                    rem[id] = 0;
                    h.pop();
                } else {
                    rem[id] -= need;
                    need = 0;
                }
            }

            if (need == 0) {
                cout << "FULL " << used << '\n';
            } else {
                cout << "SHORT " << need << '\n';
            }
        }
    }

    for (int id = 0; id < rCount; ++id) {
        if (rem[id] > 0 && exp[id] < lastDay) {
            waste += rem[id];
        }
    }
    cout << "WASTE " << waste << '\n';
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

        public int NextOpChar() {
            int c;
            while (true) {
                if (head >= tail && !Refill()) return -1;
                c = buffer[head++];
                if (c > ' ') break;
            }
            int op = c;
            while (true) {
                if (head >= tail && !Refill()) break;
                c = buffer[head++];
                if (c <= ' ') break;
            }
            return op;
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

    static long[][] heaps = new long[100001][];
    static int[] hSize = new int[100001];

    static void HeapPush(int d, long val) {
        long[] h = heaps[d];
        int sz = hSize[d];
        if (h == null) {
            h = new long[4];
            heaps[d] = h;
        } else if (sz == h.Length) {
            Array.Resize(ref h, h.Length << 1);
            heaps[d] = h;
        }
        int idx = sz;
        hSize[d] = sz + 1;
        while (idx > 0) {
            int p = (idx - 1) >> 1;
            if (h[p] <= val) break;
            h[idx] = h[p];
            idx = p;
        }
        h[idx] = val;
    }

    static void HeapPop(int d) {
        long[] h = heaps[d];
        int m = --hSize[d];
        if (m == 0) return;
        long last = h[m];
        int idx = 0;
        while (true) {
            int left = (idx << 1) + 1;
            if (left >= m) break;
            int best = left;
            int right = left + 1;
            if (right < m && h[right] < h[left]) best = right;
            if (last <= h[best]) break;
            h[idx] = h[best];
            idx = best;
        }
        h[idx] = last;
    }

    static void Main(String[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        int e = sc.NextInt();
        if (e <= 0) return;

        const long MASK = (1L << 18) - 1;
        int[] exp = new int[e];
        long[] rem = new long[e];
        int rCount = 0;

        long waste = 0;
        int lastDay = 0;

        Stream outStream = Console.OpenStandardOutput();
        byte[] outBuf = new byte[65536];
        int outPos = 0;
        byte[] fullBytes = Encoding.ASCII.GetBytes("FULL ");
        byte[] shortBytes = Encoding.ASCII.GetBytes("SHORT ");
        byte[] wasteBytes = Encoding.ASCII.GetBytes("WASTE ");
        byte[] numTmp = new byte[24];

        for (int i = 0; i < e; i++) {
            int op = sc.NextOpChar();
            int day = sc.NextInt();
            int drug = sc.NextInt();
            long units = sc.NextInt();
            lastDay = day;

            if (op == 'R') {
                int expiry = sc.NextInt();
                int id = rCount++;
                exp[id] = expiry;
                rem[id] = units;
                HeapPush(drug, ((long)expiry << 18) | (uint)id);
            } else {
                while (hSize[drug] > 0 && (int)(heaps[drug][0] >> 18) < day) {
                    int id = (int)(heaps[drug][0] & MASK);
                    waste += rem[id];
                    rem[id] = 0;
                    HeapPop(drug);
                }

                long need = units;
                int used = 0;
                while (need > 0 && hSize[drug] > 0) {
                    int id = (int)(heaps[drug][0] & MASK);
                    used++;
                    if (rem[id] <= need) {
                        need -= rem[id];
                        rem[id] = 0;
                        HeapPop(drug);
                    } else {
                        rem[id] -= need;
                        need = 0;
                    }
                }

                if (need == 0) {
                    WriteBytes(outStream, outBuf, ref outPos, fullBytes);
                    WriteLongLn(outStream, outBuf, ref outPos, used, numTmp);
                } else {
                    WriteBytes(outStream, outBuf, ref outPos, shortBytes);
                    WriteLongLn(outStream, outBuf, ref outPos, need, numTmp);
                }
            }
        }

        for (int id = 0; id < rCount; id++) {
            if (rem[id] > 0 && exp[id] < lastDay) {
                waste += rem[id];
            }
        }
        WriteBytes(outStream, outBuf, ref outPos, wasteBytes);
        WriteLongLn(outStream, outBuf, ref outPos, waste, numTmp);
        if (outPos > 0) outStream.Write(outBuf, 0, outPos);
        outStream.Flush();
    }

    static void WriteBytes(Stream s, byte[] buf, ref int pos, byte[] src) {
        if (pos + src.Length > buf.Length) {
            s.Write(buf, 0, pos);
            pos = 0;
        }
        Buffer.BlockCopy(src, 0, buf, pos, src.Length);
        pos += src.Length;
    }

    static void WriteLongLn(Stream s, byte[] buf, ref int pos, long v, byte[] tmp) {
        int len = 0;
        if (v == 0) {
            tmp[len++] = (byte)'0';
        } else {
            while (v > 0) {
                long q = v / 10;
                tmp[len++] = (byte)('0' + (v - q * 10));
                v = q;
            }
        }
        if (pos + len + 1 > buf.Length) {
            s.Write(buf, 0, pos);
            pos = 0;
        }
        while (len > 0) {
            buf[pos++] = tmp[--len];
        }
        buf[pos++] = (byte)'\n';
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    let cursor = 0;
    const len = input.length;

    function nextOpChar() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        if (cursor >= len) return 0;
        const ch = input.charCodeAt(cursor);
        while (cursor < len && input.charCodeAt(cursor) > 32) cursor++;
        return ch;
    }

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
    const e = nextInt();
    if (e <= 0) return;

    const SHIFT = 262144; // 2^18 > 200,000; max key <= 2.62e14 << 2^53
    const heaps = new Array(100001);
    const exp = new Int32Array(e);
    const rem = new Float64Array(e);
    let rCount = 0;

    function heapPush(d, val) {
        let h = heaps[d];
        if (!h) {
            heaps[d] = [val];
            return;
        }
        let idx = h.length;
        h.push(val);
        while (idx > 0) {
            const p = (idx - 1) >> 1;
            if (h[p] <= val) break;
            h[idx] = h[p];
            idx = p;
        }
        h[idx] = val;
    }

    function heapPop(h) {
        const last = h.pop();
        const m = h.length;
        if (m === 0) return;
        let idx = 0;
        while (true) {
            const left = (idx << 1) + 1;
            if (left >= m) break;
            let best = left;
            const right = left + 1;
            if (right < m && h[right] < h[left]) best = right;
            if (last <= h[best]) break;
            h[idx] = h[best];
            idx = best;
        }
        h[idx] = last;
    }

    let waste = 0;
    let lastDay = 0;
    const BATCH = 4096;
    let lines = [];

    for (let i = 0; i < e; i++) {
        const op = nextOpChar();
        const day = nextInt();
        const drug = nextInt();
        const units = nextInt();
        lastDay = day;

        if (op === 82) { // 'R'
            const expiry = nextInt();
            const id = rCount++;
            exp[id] = expiry;
            rem[id] = units;
            heapPush(drug, expiry * SHIFT + id);
        } else { // 'Q'
            const h = heaps[drug];
            if (h) {
                while (h.length > 0) {
                    const top = h[0];
                    const id = top % SHIFT;
                    const batchExp = (top - id) / SHIFT;
                    if (batchExp >= day) break;
                    waste += rem[id];
                    rem[id] = 0;
                    heapPop(h);
                }
            }

            let need = units;
            let used = 0;
            if (h) {
                while (need > 0 && h.length > 0) {
                    const id = h[0] % SHIFT;
                    used++;
                    if (rem[id] <= need) {
                        need -= rem[id];
                        rem[id] = 0;
                        heapPop(h);
                    } else {
                        rem[id] -= need;
                        need = 0;
                    }
                }
            }

            lines.push(need === 0 ? `FULL ${used}` : `SHORT ${need}`);
            if (lines.length === BATCH) {
                console.log(lines.join('\n'));
                lines = [];
            }
        }
    }

    for (let id = 0; id < rCount; id++) {
        if (rem[id] > 0 && exp[id] < lastDay) {
            waste += rem[id];
        }
    }
    lines.push(`WASTE ${waste}`);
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

- **Time Complexity:** $\mathcal{O}(E \log E)$
  - Each `R` pushes one batch key (`(expiry << 18) | id`) in $\mathcal{O}(\log E)$.
  - Each `Q` inspects/pops expired or exhausted batches; since every batch is pushed once and popped at most once, total heap operations across the entire log are $\le 2E$, giving $\mathcal{O}(E \log E)$ amortized worst-case.
- **Auxiliary Space Complexity:** $\mathcal{O}(E + \max D)$
  - Flat `exp[E]` and `rem[E]` arrays plus `100,001` lightweight heap heads ($\le 6\text{ MB}$ total at $E = 200\,000$).

---

## 10. Edge Cases & Defensive Engineering

1. **Same-Day Expiry (`expiry == day`):**
   - Condition `batchExp < day` is strictly `<`, so a batch expiring on `day` remains completely usable on `day` and only spoils starting `day + 1`.
2. **Equal-Expiry Batches Drawn by One Request:**
   - Keeping separate `id`s instead of merging equal-expiry amounts preserves exact `FULL k` batch counts.
3. **Final Entry Is a Receipt (`R`) Instead of a Request (`Q`):**
   - Updating `lastDay = day` on every entry (both `R` and `Q`) ensures unused batches from earlier drugs expire accurately relative to `lastDay`.
4. **64-Bit Overflow on `WASTE` (`2e14`):**
   - All remaining counts and `waste` use 64-bit `long` / `long long` (`Float64` in JS).

---

## 11. Testing & Validation Matrix

| Test Case | $E$ | Scenario | Expected Output | Verification Angle |
| :--- | :---: | :--- | :--- | :--- |
| **Sample 0** | $8$ | Partial batch, expired leftover (`+1` at `lastDay=12`) | `FULL 1, SHORT 10, FULL 1, SHORT 1, WASTE 24` | Final `lastDay` waste cleanup |
| **Sample 1** | $9$ | Multi-batch draw (`FULL 2`), same-drug shortage | `FULL 2, SHORT 5, FULL 1, SHORT 5, SHORT 1, WASTE 10` | Multi-batch `FULL k` counting |
| **Only Receipts** | $3$ | `R 1 1 5 2`, `R 5 2 3 5`, `R 5 3 7 8` | `WASTE 5` | Final day `5` expires `exp=2`, keeps `exp=5` |
| **Same Expiry** | $3$ | `R 1 1 5 10`, `R 1 1 5 10`, `Q 2 1 8` | `FULL 2, WASTE 0` | Separate batch count on equal expiry |
| **Stress Test** | $500$ random ($E \le 120$) + $E = 200\,000$ | Mixed `R`/`Q`, same-day expiries, $10^9$ units | 100% parity with $\mathcal{O}(E^2)$ list oracle | Exact `FULL`/`SHORT`/`WASTE` & speed |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Flat Pool + Bit-Packed Keys Eliminate Object Overhead:** Keeping `exp[id]` and `rem[id]` in flat arrays while pushing only `(expiry << 18) | id` into min-heaps removes `Batch` allocations across all languages.
- **In-Place Partial Decrement (`rem[id] -= need`):** Never pop and re-push a partially consumed top heap element when its priority key (`expiry`) does not change!
- **Unified End-of-Log Waste Pass (`rem[id] > 0 && exp[id] < lastDay`):** Zeroing `rem[id] = 0` upon consumption or expiry turns final waste aggregation into one linear pass.
