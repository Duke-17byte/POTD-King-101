# Unstop Problem of the Day: Tractor Sweep at Harbour Point

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Fenwick Tree (Binary Indexed Tree), Binary Lifting on BIT, Hash Map, Dynamic Prefix Sums
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

Vihaan oversees $M$ numbered container bays (`1` to `M`, where bay `1` is closest to the gate; $1 \le M \le 200\,000$). Initially, $K$ containers ($0 \le K \le 100\,000$) sit in the bays, each described by `(s, b, w)`: serial number `s` ($1 \le s \le 10^9$), bay `b` ($1 \le b \le M$), and mass `w` ($1 \le w \le 10^9$).

Process $Q$ chronological events ($1 \le Q \le 200\,000$):
- **`1 s b w` (Place / Relocate):** Place container `s` in bay `b` with mass `w`. If serial `s` is **already** on the platform, remove the old container first (subtracting its previous mass from its previous bay) before placing the new one.
- **`2 s` (Depart):** Remove container `s` (guaranteed to currently exist on the platform).
- **`3 x` (Delivery Plan, $1 \le x \le 10^{15}$):** A tractor collects containers sequentially from bay `1` toward bay `M`. Output the **first bay `b`** where the cumulative mass $\sum_{i=1}^{b} \text{bayMass}[i] \ge x$ along with the surplus $\left(\sum_{i=1}^{b} \text{bayMass}[i]\right) - x$. If total mass on the platform is strictly less than $x$, output `NONE`.

If there are zero Type-`3` events, print nothing.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 3 7
101 2 30
102 4 20
103 2 10
3 35
1 104 1 25
3 35
1 101 5 30
3 60
2 102
3 90
```

#### Output:
```text
2 5
2 30
5 25
NONE
```

#### Bay State Evolution:
```text
Initial bays:        [  0,  40,   0,  20,   0 ]   (total = 60)
  -> Query 3 35:     prefix = [0, 40, ...]        -> stops at Bay 2, surplus = 40 - 35 = 5

Event 1 104 1 25:    [ 25,  40,   0,  20,   0 ]   (total = 85)
  -> Query 3 35:     prefix = [25, 65, ...]       -> stops at Bay 2, surplus = 65 - 35 = 30

Event 1 101 5 30:    (101 moves out of Bay 2 (-30) and into Bay 5 (+30))
                     [ 25,  10,   0,  20,  30 ]   (total = 85)
  -> Query 3 60:     prefix = [25, 35, 35, 55, 85]-> stops at Bay 5, surplus = 85 - 60 = 25

Event 2 102:         (102 leaves Bay 4 (-20))
                     [ 25,  10,   0,   0,  30 ]   (total = 65)
  -> Query 3 90:     total (65) < 90              -> NONE
```

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
4 2 8
7 1 5
8 3 5
3 10
1 9 3 6
3 10
1 8 1 1
3 6
2 7
3 7
3 8
```

#### Output:
```text
3 0
3 6
1 0
3 0
NONE
```

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Bays $M$ & Events $Q$ | $1 \le M, Q \le 200\,000$ | Linear bay scans per query ($\mathcal{O}(M \cdot Q) \approx 4 \times 10^{10}$) **TLE**. Need $\mathcal{O}(\log M)$ per event. |
| Serial numbers $s$ | $1 \le s \le 10^9$ | Sparse large IDs $\implies$ store active containers in a **Hash Map** (never an array of size $10^9$). |
| Mass $w$, target $x$ | $1 \le w \le 10^9$, $1 \le x \le 10^{15}$ | Total platform mass can reach $(K + Q) \times 10^9 \approx 3 \times 10^{14}$. **Use 64-bit types** (`long` / `long long`). |
| Zero-mass bays | Bays can hold `0` kg | Prefix sums are still **non-decreasing**, so binary lifting naturally skips empty bays! |

---

## 4. Visual Architecture: Hash Map + Fenwick Tree Binary Lifting

Think of the platform as **two cleanly decoupled layers**:

1. **Container Directory (`serialMap`: `serial -> (bay, mass)`):**
   - Multiple containers in the same bay contribute independently by weight, so we **only** need to know `bayMass[b]` (not the list of serials in bay `b`).
   - Whenever serial `s` arrives, relocates, or departs, `serialMap` gives us `(oldBay, oldMass)` in $\mathcal{O}(1)$ so we convert any event into at most two **point updates** on `bayMass[]` + the Fenwick Tree `bit[]`!

2. **Fenwick Tree (BIT) Binary Lifting (`findPrefix(x)` in $\mathcal{O}(\log M)$):**
   Because every `bayMass[i] >= 0`, prefix sums $\text{prefix}(idx) = \sum_{i=1}^{idx} \text{bayMass}[i]$ are **monotonically non-decreasing**.
   - First check `if (totalMass < x)` $\implies$ return `"NONE"` in $\mathcal{O}(1)$!
   - Otherwise (`totalMass >= x`), find the **largest index `idx` whose prefix sum is strictly `< x`**:
     Walk powers of two `step = maxPow2` (`1 << 17 = 131072` for $M \le 200\,000$) down to `1`:
     - If `idx + step <= M` and `accum + bit[idx + step] < x`:
       - Advance `idx += step`
       - Accumulate `accum += bit[idx]`
   - Why does `accum + bit[idx + step]` give `prefix(idx + step)` in $\mathcal{O}(1)$?!
     Because BIT node `bit[idx + step]` covers **exactly** `[idx + 1 .. idx + step]` whenever `step` is a power of two strictly smaller than the lowest set bit of `idx` (or `idx == 0`)!
   - Once the loop ends:
     - `targetBay = idx + 1` is the **first** bay whose cumulative mass reaches $\ge x$!
     - `surplus = (accum + bayMass[targetBay]) - x` in $\mathcal{O}(1)$ (zero extra BIT queries needed)!

```text
  BIT Binary Lifting Example:  bayMass = [0, 25, 10, 0, 20, 30],  x = 60  (M = 5, step = 4 -> 2 -> 1)

  Start: idx = 0, accum = 0
    step = 4: nxt = 4, bit[4] = sum(1..4) = 55.  0 + 55 < 60? YES! -> idx = 4, accum = 55
    step = 2: nxt = 6 (> M = 5) -> skip
    step = 1: nxt = 5, bit[5] = bayMass[5] = 30. 55 + 30 < 60? NO! -> stay at idx = 4

  Answer: targetBay = 4 + 1 = 5,  surplus = (55 + bayMass[5]) - 60 = 85 - 60 = 25!
```

---

## 5. Flowchart of Optimal $\mathcal{O}((K + Q) \log M)$ Solution

```mermaid
flowchart TD
    Start(["Start: Read M, K, Q & seed K initial containers"]) --> Loop{"Next event"}
    Loop -- "All Q done" --> Done(["Flush buffered output lines (nothing if empty)"])

    Loop -- "Type 1: s b w" --> Exists{"Is s in serialMap?"}
    Exists -- "Yes" --> SubOld["addBit(oldBay, -oldMass)"] --> AddNew["Update serialMap[s] = (b, w); addBit(b, +w)"] --> Loop
    Exists -- "No" --> AddNew

    Loop -- "Type 2: s" --> Rem["Lookup (oldBay, oldMass); addBit(oldBay, -oldMass); erase s"] --> Loop

    Loop -- "Type 3: x" --> CheckTot{"totalMass < x?"}
    CheckTot -- "Yes" --> OutNone["Append 'NONE'"] --> Loop
    CheckTot -- "No" --> Lift["Binary lift idx=0, accum=0 across step = maxPow2 .. 1 where nxt<=M & accum+bit[nxt]<x"]
    Lift --> OutAns["targetBay = idx + 1; surplus = (accum + bayMass[targetBay]) - x; Append 'targetBay surplus'"] --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Lift fill:#6A1B9A,stroke:#4A148C,color:#fff
    style OutAns fill:#2E7D32,stroke:#1B5E20,color:#fff
    style OutNone fill:#C62828,stroke:#8E0000,color:#fff
    style Done fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Sample Testcase 0)

| Event | Container Map Change | `bayMass[1..5]` | `totalMass` | Query Result |
| :--- | :--- | :---: | :-: | :--- |
| Init | `101:(2,30), 102:(4,20), 103:(2,10)` | `[0, 40, 0, 20, 0]` | `60` | — |
| `3 35` | — | `[0, 40, 0, 20, 0]` | `60` | `idx=1 (accum=0) -> Bay 2, surplus=5` |
| `1 104 1 25` | `+ 104:(1,25)` | `[25, 40, 0, 20, 0]` | `85` | — |
| `3 35` | — | `[25, 40, 0, 20, 0]` | `85` | `idx=1 (accum=25) -> Bay 2, surplus=30` |
| `1 101 5 30` | `101: (2,30) -> (5,30)` | `[25, 10, 0, 20, 30]` | `85` | — |
| `3 60` | — | `[25, 10, 0, 20, 30]` | `85` | `idx=4 (accum=55) -> Bay 5, surplus=25` |
| `2 102` | `- 102:(4,20)` | `[25, 10, 0, 0, 30]` | `65` | — |
| `3 90` | — | `[25, 10, 0, 0, 30]` | `65` | `65 < 90 -> NONE` |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Array of Bays + Linear Prefix Sweep ($\mathcal{O}(M \cdot Q)$ Time, $\mathcal{O}(K + Q + M)$ Space)
- **Concept:** Maintain `serialMap` and `bayMass[1..M]` in $\mathcal{O}(1)$ per update. On every `3 x` query, scan `b = 1 .. M` summing `bayMass[b]` until `sum >= x`.
- **Why it fails:** Up to $M = 200{,}000$ bays scanned across $Q = 200{,}000$ queries costs $4 \times 10^{10}$ additions (**TLE**).
- **Pseudocode:**
```text
function solve_Naive(M, K, Q):
    bayMass = [0] * (M + 1)
    map = empty HashMap

    for (s, b, w) in initial:
        map[s] = (b, w)
        bayMass[b] += w

    for event in events:
        if type == 1 (s, b, w):
            if s in map:
                (ob, ow) = map[s]
                bayMass[ob] -= ow
            map[s] = (b, w)
            bayMass[b] += w
        else if type == 2 (s):
            (ob, ow) = map[s]
            bayMass[ob] -= ow
            delete map[s]
        else if type == 3 (x):
            sum = 0
            for b from 1 to M:
                sum += bayMass[b]
                if sum >= x:
                    print(b, sum - x)
                    break
            if sum < x: print("NONE")
```

---

### Method 2: Better — Fenwick Tree + Binary Search ($\mathcal{O}((K + Q) \log^2 M)$ Time, $\mathcal{O}(K + Q + M)$ Space)
- **Improvement:** Maintain a Fenwick Tree `bit[1..M]` for $\mathcal{O}(\log M)$ updates and prefix queries. On query `3 x`, binary search `lo = 1 .. hi = M` checking `bitQuery(mid) >= x`.
- **Why we can still improve:** Calling `bitQuery(mid)` inside binary search costs $\mathcal{O}(\log^2 M)$ ($\sim 18 \times 18 = 324$ steps per query) instead of a single walk!
- **Pseudocode:**
```text
function query_BinSearch(x):
    if bitQuery(M) < x: return "NONE"
    lo = 1, hi = M
    while lo < hi:
        mid = (lo + hi) / 2
        if bitQuery(mid) >= x: hi = mid
        else: lo = mid + 1
    return (lo, bitQuery(lo) - x)
```

---

### Method 3: Pro — Fenwick Tree Binary Lifting ($\mathcal{O}((K + Q) \log M)$ Time, $\mathcal{O}(K + Q + M)$ Space)
- **The Key Optimization:** Descend power-of-2 steps directly on `bit[]` in **one single $\mathcal{O}(\log M)$ loop** ($\le 18$ iterations!), simultaneously tracking `accum = prefixSum(idx)` so `surplus` requires zero additional queries.
- **Pseudocode:**
```text
function query_BinaryLifting(x):
    if totalMass < x: return "NONE"
    idx = 0
    accum = 0
    step = highestPowerOf2(M)
    while step > 0:
        nxt = idx + step
        if nxt <= M and accum + bit[nxt] < x:
            idx = nxt
            accum += bit[nxt]
        step >>= 1
    targetBay = idx + 1
    surplus = (accum + bayMass[targetBay]) - x
    return (targetBay, surplus)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered reader for handling up to ~800k integers cleanly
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

    static int M;
    static long[] bayMass;
    static long[] bit;
    static long totalMass = 0;

    // Point-update Fenwick Tree + direct bayMass + global totalMass in O(log M)
    static void addBay(int idx, long delta) {
        bayMass[idx] += delta;
        totalMass += delta;
        for (int i = idx; i <= M; i += i & -i) {
            bit[i] += delta;
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        M = fs.nextInt();
        int K = fs.nextInt();
        int Q = fs.nextInt();

        bayMass = new long[M + 1];
        bit = new long[M + 1];

        // Precompute highest power of 2 <= M for Fenwick binary lifting
        int maxPow2 = 1;
        while ((maxPow2 << 1) <= M) {
            maxPow2 <<= 1;
        }

        // Map serial -> slot index in primitive arrays to minimize object allocations
        HashMap<Integer, Integer> serialSlot = new HashMap<>((K + Q) * 2 + 16);
        int[] cBay = new int[K + Q + 5];
        long[] cMass = new long[K + Q + 5];
        int nextSlot = 0;

        // Step 1: Load K initial containers
        for (int i = 0; i < K; i++) {
            int s = fs.nextInt();
            int b = fs.nextInt();
            long w = fs.nextLong();

            int slot = nextSlot++;
            serialSlot.put(s, slot);
            cBay[slot] = b;
            cMass[slot] = w;
            addBay(b, w);
        }

        StringBuilder sb = new StringBuilder();

        // Step 2: Process Q events online
        for (int q = 0; q < Q; q++) {
            int type = fs.nextInt();
            if (type == 1) {
                int s = fs.nextInt();
                int b = fs.nextInt();
                long w = fs.nextLong();

                Integer existing = serialSlot.get(s);
                if (existing != null) {
                    // Remove existing container from its previous bay before relocating
                    int slot = existing;
                    addBay(cBay[slot], -cMass[slot]);
                    cBay[slot] = b;
                    cMass[slot] = w;
                    addBay(b, w);
                } else {
                    int slot = nextSlot++;
                    serialSlot.put(s, slot);
                    cBay[slot] = b;
                    cMass[slot] = w;
                    addBay(b, w);
                }
            } else if (type == 2) {
                int s = fs.nextInt();
                Integer existing = serialSlot.remove(s);
                if (existing != null) {
                    int slot = existing;
                    addBay(cBay[slot], -cMass[slot]);
                }
            } else {
                long x = fs.nextLong();
                if (totalMass < x) {
                    sb.append("NONE\n");
                } else {
                    // Step 3: Fenwick binary lifting finds largest idx with prefixSum(idx) < x
                    int idx = 0;
                    long accum = 0;
                    for (int step = maxPow2; step > 0; step >>= 1) {
                        int nxt = idx + step;
                        if (nxt <= M && accum + bit[nxt] < x) {
                            idx = nxt;
                            accum += bit[nxt];
                        }
                    }
                    int targetBay = idx + 1;
                    long surplus = (accum + bayMass[targetBay]) - x;
                    sb.append(targetBay).append(' ').append(surplus).append('\n');
                }
            }
        }

        // Step 4: Print output only if at least one type-3 query occurred
        if (sb.length() > 0) {
            System.out.print(sb.toString());
        }
    }
}
```

---

### Python (3.12.11)

```python
import sys


def solve() -> None:
    # Step 1: Parse all integers rapidly from standard input
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = map(int, data)
    M = next(it)
    K = next(it)
    Q = next(it)

    bay_mass = [0] * (M + 1)
    bit = [0] * (M + 1)
    total_mass = 0

    # Highest power of 2 <= M for Fenwick binary lifting
    max_pow2 = 1 << (M.bit_length() - 1)

    def add_bay(idx: int, delta: int) -> None:
        nonlocal total_mass
        bay_mass[idx] += delta
        total_mass += delta
        i = idx
        while i <= M:
            bit[i] += delta
            i += i & -i

    # Active container registry: serial -> (bay, mass)
    containers: dict[int, tuple[int, int]] = {}

    # Step 2: Insert initial K containers
    for _ in range(K):
        s = next(it)
        b = next(it)
        w = next(it)
        containers[s] = (b, w)
        add_bay(b, w)

    out: list[str] = []

    # Step 3: Process Q platform events
    for _ in range(Q):
        ev_type = next(it)
        if ev_type == 1:
            s = next(it)
            b = next(it)
            w = next(it)
            old = containers.get(s)
            if old is not None:
                # Lift the old container out of its previous bay first
                add_bay(old[0], -old[1])
            containers[s] = (b, w)
            add_bay(b, w)
        elif ev_type == 2:
            s = next(it)
            old_b, old_w = containers.pop(s)
            add_bay(old_b, -old_w)
        else:
            x = next(it)
            if total_mass < x:
                out.append("NONE")
            else:
                # Step 4: Binary lift on Fenwick Tree to find first bay with prefixSum >= x
                idx = 0
                accum = 0
                step = max_pow2
                while step > 0:
                    nxt = idx + step
                    if nxt <= M and accum + bit[nxt] < x:
                        idx = nxt
                        accum += bit[nxt]
                    step >>= 1
                target_bay = idx + 1
                surplus = (accum + bay_mass[target_bay]) - x
                out.append(f"{target_bay} {surplus}")

    # Step 5: Emit output only if query events were present
    if out:
        sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

// Fast buffered integer scanner over stdin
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

// MurmurHash3 32-bit finalizer to avoid open-addressing hash clustering on serials
static inline uint32_t hashSerial(uint32_t x) {
    x ^= x >> 16;
    x *= 0x85ebca6bu;
    x ^= x >> 13;
    x *= 0xc2b2ae35u;
    x ^= x >> 16;
    return x;
}

// Capacity 2^20 = 1,048,576 (> 3 * max total inserts 300,000), keeping load < 30%
#define HASH_CAP (1u << 20)
#define HASH_MASK (HASH_CAP - 1u)

static int M;
static long long* bayMass;
static long long* bit;
static long long totalMass = 0;

static uint8_t* hState;   // 0 = empty, 1 = active, 2 = tombstone
static int* hKey;
static int* hBay;
static long long* hMass;

// Point update across bayMass, totalMass, and Fenwick Tree
static inline void addBay(int idx, long long delta) {
    bayMass[idx] += delta;
    totalMass += delta;
    for (int i = idx; i <= M; i += i & -i) {
        bit[i] += delta;
    }
}

// Insert new container or relocate existing container with serial s
static void placeContainer(int s, int b, long long w) {
    uint32_t idx = hashSerial((uint32_t)s) & HASH_MASK;
    int firstTomb = -1;

    while (1) {
        uint8_t st = hState[idx];
        if (st == 0) {
            uint32_t pos = (firstTomb != -1) ? (uint32_t)firstTomb : idx;
            hState[pos] = 1;
            hKey[pos] = s;
            hBay[pos] = b;
            hMass[pos] = w;
            addBay(b, w);
            return;
        }
        if (st == 1 && hKey[idx] == s) {
            // Relocate existing serial: remove old contribution first
            addBay(hBay[idx], -hMass[idx]);
            hBay[idx] = b;
            hMass[idx] = w;
            addBay(b, w);
            return;
        }
        if (st == 2 && firstTomb == -1) {
            firstTomb = (int)idx;
        }
        idx = (idx + 1u) & HASH_MASK;
    }
}

// Remove active container with serial s
static void removeContainer(int s) {
    uint32_t idx = hashSerial((uint32_t)s) & HASH_MASK;
    while (1) {
        uint8_t st = hState[idx];
        if (st == 0) return;
        if (st == 1 && hKey[idx] == s) {
            addBay(hBay[idx], -hMass[idx]);
            hState[idx] = 2; // Mark deleted with tombstone
            return;
        }
        idx = (idx + 1u) & HASH_MASK;
    }
}

int main(void) {
    M = (int)nextLL();
    int K = (int)nextLL();
    int Q = (int)nextLL();

    // Step 1: Allocate Fenwick Tree and open-addressing serial hash table
    bayMass = (long long*)calloc((size_t)(M + 1), sizeof(long long));
    bit = (long long*)calloc((size_t)(M + 1), sizeof(long long));
    hState = (uint8_t*)calloc(HASH_CAP, sizeof(uint8_t));
    hKey = (int*)malloc(HASH_CAP * sizeof(int));
    hBay = (int*)malloc(HASH_CAP * sizeof(int));
    hMass = (long long*)malloc(HASH_CAP * sizeof(long long));

    int maxPow2 = 1;
    while ((maxPow2 << 1) <= M) maxPow2 <<= 1;

    // Step 2: Load K initial containers
    for (int i = 0; i < K; i++) {
        int s = (int)nextLL();
        int b = (int)nextLL();
        long long w = nextLL();
        placeContainer(s, b, w);
    }

    // Step 3: Process Q events online
    for (int q = 0; q < Q; q++) {
        int type = (int)nextLL();
        if (type == 1) {
            int s = (int)nextLL();
            int b = (int)nextLL();
            long long w = nextLL();
            placeContainer(s, b, w);
        } else if (type == 2) {
            int s = (int)nextLL();
            removeContainer(s);
        } else {
            long long x = nextLL();
            if (totalMass < x) {
                puts("NONE");
            } else {
                // Step 4: Binary lift on Fenwick Tree to locate target bay in O(log M)
                int idx = 0;
                long long accum = 0;
                for (int step = maxPow2; step > 0; step >>= 1) {
                    int nxt = idx + step;
                    if (nxt <= M && accum + bit[nxt] < x) {
                        idx = nxt;
                        accum += bit[nxt];
                    }
                }
                int targetBay = idx + 1;
                long long surplus = (accum + bayMass[targetBay]) - x;
                printf("%d %lld\n", targetBay, surplus);
            }
        }
    }

    // Step 5: Release dynamically allocated buffers
    free(bayMass);
    free(bit);
    free(hState);
    free(hKey);
    free(hBay);
    free(hMass);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <cstdint>
#include <iostream>
#include <unordered_map>
#include <vector>
using namespace std;

// Custom SplitMix64 hash prevents hash-collision attacks on unordered_map<int, ...>
struct SafeHash {
    size_t operator()(uint64_t x) const noexcept {
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return static_cast<size_t>(x ^ (x >> 31));
    }
};

struct ContainerInfo {
    int bay;
    long long mass;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int M, K, Q;
    if (!(cin >> M >> K >> Q)) return 0;

    vector<long long> bayMass(M + 1, 0);
    vector<long long> bit(M + 1, 0);
    long long totalMass = 0;

    auto addBay = [&](int idx, long long delta) {
        bayMass[idx] += delta;
        totalMass += delta;
        for (int i = idx; i <= M; i += i & -i) {
            bit[i] += delta;
        }
    };

    // Highest power of 2 <= M for Fenwick binary lifting
    int maxPow2 = 1;
    while ((maxPow2 << 1) <= M) maxPow2 <<= 1;

    unordered_map<int, ContainerInfo, SafeHash> containers;
    containers.reserve(static_cast<size_t>(K + Q) + 16);

    // Step 1: Register K initial containers
    for (int i = 0; i < K; i++) {
        int s, b;
        long long w;
        cin >> s >> b >> w;
        containers[s] = {b, w};
        addBay(b, w);
    }

    // Step 2: Process Q events online
    for (int q = 0; q < Q; q++) {
        int type;
        cin >> type;
        if (type == 1) {
            int s, b;
            long long w;
            cin >> s >> b >> w;

            auto it = containers.find(s);
            if (it != containers.end()) {
                // Remove old container contribution before moving to new bay
                addBay(it->second.bay, -it->second.mass);
                it->second = {b, w};
            } else {
                containers.emplace(s, ContainerInfo{b, w});
            }
            addBay(b, w);
        } else if (type == 2) {
            int s;
            cin >> s;
            auto it = containers.find(s);
            if (it != containers.end()) {
                addBay(it->second.bay, -it->second.mass);
                containers.erase(it);
            }
        } else {
            long long x;
            cin >> x;
            if (totalMass < x) {
                cout << "NONE\n";
            } else {
                // Step 3: Fenwick binary lifting to find first bay with prefixSum >= x
                int idx = 0;
                long long accum = 0;
                for (int step = maxPow2; step > 0; step >>= 1) {
                    int nxt = idx + step;
                    if (nxt <= M && accum + bit[nxt] < x) {
                        idx = nxt;
                        accum += bit[nxt];
                    }
                }
                int targetBay = idx + 1;
                long long surplus = (accum + bayMass[targetBay]) - x;
                cout << targetBay << ' ' << surplus << '\n';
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
    // Fast byte-buffered input scanner compatible with Mono C# (mcs 5.4)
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

    private static int M;
    private static long[] bayMass;
    private static long[] bit;
    private static long totalMass = 0;

    // Update bayMass, totalMass, and Fenwick Tree in O(log M)
    private static void AddBay(int idx, long delta) {
        bayMass[idx] += delta;
        totalMass += delta;
        for (int i = idx; i <= M; i += i & -i) {
            bit[i] += delta;
        }
    }

    static void Main(String[] args) {
        M = (int)NextLong();
        int K = (int)NextLong();
        int Q = (int)NextLong();

        bayMass = new long[M + 1];
        bit = new long[M + 1];

        int maxPow2 = 1;
        while ((maxPow2 << 1) <= M) {
            maxPow2 <<= 1;
        }

        // Map serial -> slot index into primitive arrays
        Dictionary<int, int> serialSlot = new Dictionary<int, int>(K + Q + 16);
        int[] cBay = new int[K + Q + 5];
        long[] cMass = new long[K + Q + 5];
        int nextSlot = 0;

        // Step 1: Load initial K containers
        for (int i = 0; i < K; i++) {
            int s = (int)NextLong();
            int b = (int)NextLong();
            long w = NextLong();

            int slot = nextSlot++;
            serialSlot[s] = slot;
            cBay[slot] = b;
            cMass[slot] = w;
            AddBay(b, w);
        }

        StringBuilder sb = new StringBuilder();

        // Step 2: Process Q events online
        for (int q = 0; q < Q; q++) {
            int type = (int)NextLong();
            if (type == 1) {
                int s = (int)NextLong();
                int b = (int)NextLong();
                long w = NextLong();

                int slot;
                if (serialSlot.TryGetValue(s, out slot)) {
                    // Lift existing container out of its old bay first
                    AddBay(cBay[slot], -cMass[slot]);
                    cBay[slot] = b;
                    cMass[slot] = w;
                    AddBay(b, w);
                } else {
                    slot = nextSlot++;
                    serialSlot[s] = slot;
                    cBay[slot] = b;
                    cMass[slot] = w;
                    AddBay(b, w);
                }
            } else if (type == 2) {
                int s = (int)NextLong();
                int slot;
                if (serialSlot.TryGetValue(s, out slot)) {
                    AddBay(cBay[slot], -cMass[slot]);
                    serialSlot.Remove(s);
                }
            } else {
                long x = NextLong();
                if (totalMass < x) {
                    sb.Append("NONE\n");
                } else {
                    // Step 3: Fenwick binary lifting for O(log M) prefix lower-bound
                    int idx = 0;
                    long accum = 0;
                    for (int step = maxPow2; step > 0; step >>= 1) {
                        int nxt = idx + step;
                        if (nxt <= M && accum + bit[nxt] < x) {
                            idx = nxt;
                            accum += bit[nxt];
                        }
                    }
                    int targetBay = idx + 1;
                    long surplus = (accum + bayMass[targetBay]) - x;
                    sb.Append(targetBay).Append(' ').Append(surplus).Append('\n');
                }
            }
        }

        // Step 4: Print output only when query lines exist
        if (sb.Length > 0) {
            Console.Write(sb.ToString());
        }
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    // Step 1: Zero-allocation scanner for numbers up to 10^15 (exact in IEEE-754 number)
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

    const M = nextInt();
    if (M === -1) return;
    const K = nextInt();
    const Q = nextInt();

    const bayMass = new Float64Array(M + 1);
    const bit = new Float64Array(M + 1);
    let totalMass = 0;

    function addBay(idx, delta) {
        bayMass[idx] += delta;
        totalMass += delta;
        for (let i = idx; i <= M; i += i & -i) {
            bit[i] += delta;
        }
    }

    // Precompute highest power of 2 <= M for Fenwick binary lifting
    let maxPow2 = 1;
    while ((maxPow2 << 1) <= M) maxPow2 <<= 1;

    // Map serial -> slot index into typed arrays (fast lookup, minimal GC)
    const serialSlot = new Map();
    const cBay = new Int32Array(K + Q + 5);
    const cMass = new Float64Array(K + Q + 5);
    let nextSlot = 0;

    // Step 2: Load initial K containers
    for (let i = 0; i < K; i++) {
        const s = nextInt();
        const b = nextInt();
        const w = nextInt();
        const slot = nextSlot++;
        serialSlot.set(s, slot);
        cBay[slot] = b;
        cMass[slot] = w;
        addBay(b, w);
    }

    const out = [];

    // Step 3: Process Q platform events
    for (let q = 0; q < Q; q++) {
        const type = nextInt();
        if (type === 1) {
            const s = nextInt();
            const b = nextInt();
            const w = nextInt();
            let slot = serialSlot.get(s);
            if (slot !== undefined) {
                // Lift old container out of its bay before placing new one
                addBay(cBay[slot], -cMass[slot]);
                cBay[slot] = b;
                cMass[slot] = w;
                addBay(b, w);
            } else {
                slot = nextSlot++;
                serialSlot.set(s, slot);
                cBay[slot] = b;
                cMass[slot] = w;
                addBay(b, w);
            }
        } else if (type === 2) {
            const s = nextInt();
            const slot = serialSlot.get(s);
            if (slot !== undefined) {
                addBay(cBay[slot], -cMass[slot]);
                serialSlot.delete(s);
            }
        } else {
            const x = nextInt();
            if (totalMass < x) {
                out.push("NONE");
            } else {
                // Step 4: Binary lift on Fenwick Tree to find first bay reaching x
                let idx = 0;
                let accum = 0;
                for (let step = maxPow2; step > 0; step >>= 1) {
                    const nxt = idx + step;
                    if (nxt <= M && accum + bit[nxt] < x) {
                        idx = nxt;
                        accum += bit[nxt];
                    }
                }
                const targetBay = idx + 1;
                const surplus = (accum + bayMass[targetBay]) - x;
                out.push(targetBay + " " + surplus);
            }
        }
    }

    // Step 5: Print output only if there was at least one Type-3 query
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

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}((K + Q) \log M)$ | Each Type-`1` or Type-`2` event executes at most two $\mathcal{O}(\log M)$ Fenwick updates + $\mathcal{O}(1)$ Hash Map ops. Each Type-`3` query performs one binary-lifting sweep of $\lfloor \log_2 M \rfloor + 1 \le 18$ steps. |
| **Space Complexity** | $\mathcal{O}(M + K + Q)$ | `bayMass` & `bit` use $\mathcal{O}(M)$, and the container map holds at most $K + Q$ active entries. |

---

## 10. Edge Cases & Common Pitfalls

1. **Forgetting to Subtract the Old Container Before Relocating (`1 s b w`):**
   - **Pitfall:** Overwriting `containers[s]` without calling `addBay(oldBay, -oldMass)` first leaves phantom weight in `oldBay`!
   - **Fix:** Always remove `(oldBay, oldMass)` if `s` already exists on the platform.
2. **32-Bit Overflow on `totalMass`, `bit[]`, and `x`:**
   - **Pitfall:** $x \le 10^{15}$ and total platform mass $\le 3 \times 10^{14}$ far exceed 32-bit `int` ($2.14 \times 10^9$).
   - **Fix:** Use 64-bit types (`long` / `long long` / `Float64Array`) everywhere for weights, BIT nodes, and sums.
3. **Printing a Trailing Blank Line When Zero Queries Occur:**
   - **Pitfall:** Problem requires printing **nothing** when there are no Type-`3` events.
   - **Fix:** Guard final output with `if (out.length > 0)` (Java/Python/C#/JS).
4. **Using Binary Lifting Incorrectly for `>= x`:**
   - **Pitfall:** Checking `<= x` instead of `< x` in binary lifting returns the bay *after* an exact match (missing `surplus == 0` cases!).
   - **Fix:** Find the largest `idx` with `prefixSum(idx) < x`, then return `targetBay = idx + 1`.

---

## 11. Key Takeaways & Interview Tips

- **Fenwick Binary Lifting vs. Segment Tree:** Whenever you only need **point updates** and **monotone prefix lower-bound queries**, Fenwick Binary Lifting gives the same $\mathcal{O}(\log M)$ speed as walking a Segment Tree with **half the memory** and ~15 lines of iterative code!
- In C/C++ interviews, mentioning **custom integer hashing** (SplitMix64 / Murmur finalizer) to prevent hash collision timeouts shows strong systems awareness.
