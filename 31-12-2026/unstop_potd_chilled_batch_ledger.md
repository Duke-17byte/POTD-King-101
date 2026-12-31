# Unstop Problem of the Day: Chilled Batch Ledger

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Min-Heap (Priority Queue), Lazy Deletion, Hash Map, Simulation
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

Nisha manages a hospital vaccine cold storage logbook with $Q$ chronological entries ($1 \le Q \le 200\,000$, non-decreasing `day` $\le 10^9$):
- **`day A id expiry doses` (Arrival):** A new batch with unique `id` ($1 \le \text{id} \le 10^9$), last usable day `expiry` ($\text{day} \le \text{expiry} \le 10^9$), and `doses` doses ($1 \le \text{doses} \le 10^9$) enters storage. It remains usable on any day $\le \text{expiry}$, and spoils permanently once $\text{day} > \text{expiry}$.
- **`day U doses` (Ward Request):** A ward requests `doses` doses on `day`. Nurses dispense from active usable batches ordered by:
  1. **Smallest `expiry` first** (soonest to expire),
  2. **Smallest `id` first** on ties.
  For every request, output `(total doses handed over) (id of the batch supplying the final dose)`, or `0 -1` if zero doses could be supplied.
- **`day R id` (Recall):** Manufacturer withdraws batch `id` (which arrived earlier), removing all of its remaining doses immediately (no-op if already empty or spoiled).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6
1 A 900 2 5
1 A 901 4 5
3 U 3
5 U 1
5 A 902 7 1
6 U 3
```

#### Output:
```text
3 901
0 -1
1 902
```

#### Cold-Room Stock Simulation:
```text
Day 1: + Batch 900 (exp=2, rem=5), + Batch 901 (exp=4, rem=5)
       Heap top -> (exp=2, id=900)

Day 3: Request U 3:
       - Top is 900 (exp=2 < 3 -> SPOILED! Discard from heap)
       - Next is 901 (exp=4 >= 3, rem=5): take 3 -> rem[901]=2 -> Print "3 901"

Day 5: Request U 1:
       - Top is 901 (exp=4 < 5 -> SPOILED! Discard from heap)
       - Heap empty -> Print "0 -1"
Day 5: + Batch 902 (exp=7, rem=1)

Day 6: Request U 3:
       - Top is 902 (exp=7 >= 6, rem=1): take 1 (exhausted, pop) -> Print "1 902"
```

---

### Example 2 (Sample Testcase 1 — Multi-Batch Partial Pulls & Recall)

#### Input:
```text
8
1 A 501 5 10
1 A 502 3 4
2 U 6
3 U 6
4 R 501
4 A 503 9 7
5 U 5
6 U 4
```

#### Output:
```text
6 501
6 501
5 503
2 503
```

#### Explanation:
- **Day 2 (`U 6`):** Batch `502` (`exp = 3`) supplies `4` doses (`rem = 0`), then Batch `501` (`exp = 5`) supplies `2` doses (`rem = 8`) $\implies$ `6 501`.
- **Day 3 (`U 6`):** Batch `501` supplies `6` more doses (`rem = 2`) $\implies$ `6 501`.
- **Day 4 (`R 501`, `A 503`):** Lazy recall sets `rem[501] = 0`; batch `503` (`exp = 9, rem = 7`) arrives.
- **Day 5 (`U 5`):** Spoiled/recalled top `501` (`rem == 0`) is lazily discarded; `503` supplies `5` doses (`rem = 2`) $\implies$ `5 503`.
- **Day 6 (`U 4`):** `503` supplies remaining `2` doses $\implies$ `2 503`.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Log entries $Q$ | $1 \le Q \le 200\,000$ | Linear stock scans ($\mathcal{O}(Q^2)$) **TLE**. Need $\mathcal{O}(\log Q)$ Min-Heap operations. |
| Day, ID, Expiry, Doses | $1 \le \text{day}, \text{id}, \text{expiry}, \text{doses} \le 10^9$ | Sparse `id` up to $10^9$ $\implies$ map `id -> slot` via a **Hash Map**; keep `doses`/`rem` in 64-bit types for headroom. |
| Chronological days | `day` never decreases | Once `expiry < currentDay`, a batch stays spoiled **forever**, so popping it permanently from the heap is always safe! |

---

## 4. Visual Architecture: Min-Heap + Lazy Deletion (`bRem[slot] = 0`)

Instead of searching inside a heap to delete a recalled batch (`O(n)` scan), pair two lightweight structures:
1. **Batch Table + Hash Map (`idToSlot`):**
   Every arriving batch gets a sequential `slot = 0, 1, ...` storing `bId[slot]`, `bExp[slot]`, and `bRem[slot]`.
   - **`A` (Arrival):** Create `slot`, push `slot` into the Min-Heap ordered by `(bExp[slot], bId[slot])`.
   - **`R` (Recall):** Look up `slot = idToSlot[id]` in $\mathcal{O}(1)$ and simply set **`bRem[slot] = 0`**!
2. **Min-Heap Lazy Cleanup on `U` (Request):**
   Whenever we inspect the heap's top `slot`:
   - If `bRem[slot] == 0` (already emptied or recalled) **OR** `bExp[slot] < day` (spoiled), pop and ignore it!
   - Otherwise, dispense `take = min(need, bRem[slot])`, update `bRem[slot] -= take`, `given += take`, `lastId = bId[slot]`, and pop `slot` if `bRem[slot] == 0`.

```text
  Arrival (A id exp doses) ──► allocate slot ──► push slot to MinHeap (exp asc, id asc)
                                     │
  Recall  (R id)           ──► lookup slot   ──► set bRem[slot] = 0  (O(1) Lazy Delete!)
                                     │
  Request (U doses)        ──► peek MinHeap top:
                                 ├── bRem[top] == 0 or bExp[top] < day ──► POP (lazy discard)
                                 └── usable! take min(need, bRem[top]), update lastId
```

Each of the $\le Q$ batches enters and leaves the heap **at most once**, guaranteeing **$\mathcal{O}(Q \log Q)$** total time!

---

## 5. Flowchart of Optimal $\mathcal{O}(Q \log Q)$ Solution

```mermaid
flowchart TD
    Start(["Start: Read Q entries"]) --> Loop{"Next entry"}
    Loop -- "Done" --> End(["Print buffered output"])

    Loop -- "A: day id exp doses" --> Add["Create slot: (id, exp, doses), map id -> slot, push slot to MinHeap"] --> Loop
    Loop -- "R: day id" --> Recall["slot = idToSlot[id]; bRem[slot] = 0"] --> Loop
    Loop -- "U: day doses" --> Req["need = doses, given = 0, lastId = -1"]
    Req --> While{"need > 0 AND heap not empty?"}
    While -- "No" --> Emit["Append 'given lastId'"] --> Loop
    While -- "Yes" --> Top["top = heap.peek()"]
    Top --> Valid{"bRem[top] == 0 OR bExp[top] < day?"}
    Valid -- "Yes" --> Pop["heap.pop()"] --> While
    Valid -- "No" --> Take["take = min(need, bRem[top]); bRem[top] -= take; need -= take; given += take; lastId = bId[top]"]
    Take --> Empty{"bRem[top] == 0?"}
    Empty -- "Yes" --> Pop2["heap.pop()"] --> While
    Empty -- "No" --> While

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Take fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Emit fill:#2E7D32,stroke:#1B5E20,color:#fff
    style End fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Sample Testcase 1)

| Entry | `idToSlot` / `bRem` State | Min-Heap Contents `(exp, id)` | Action / Output |
| :--- | :--- | :--- | :--- |
| `1 A 501 5 10` | `501 -> rem=10` | `[(5, 501)]` | Pushed `501` |
| `1 A 502 3 4` | `501:10, 502:4` | `[(3, 502), (5, 501)]` | `502` on top (earlier expiry) |
| `2 U 6` | `502:0, 501:8` | `[(5, 501)]` | `502` gives `4` (popped), `501` gives `2` $\implies$ **`6 501`** |
| `3 U 6` | `501:2` | `[(5, 501)]` | `501` gives `6` (`rem=2`) $\implies$ **`6 501`** |
| `4 R 501` | `501:0` (lazy!) | `[(5, 501)]` | Marked `rem[501] = 0` in $\mathcal{O}(1)$ |
| `4 A 503 9 7` | `501:0, 503:7` | `[(5, 501), (9, 503)]` | Pushed `503` |
| `5 U 5` | `503:2` | `[(9, 503)]` | `501` lazily popped (`rem==0`), `503` gives `5` $\implies$ **`5 503`** |
| `6 U 4` | `503:0` | `[]` | `503` gives remaining `2` (popped) $\implies$ **`2 503`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Unsorted Batch List + Linear Scan Per Request ($\mathcal{O}(Q^2)$ Time, $\mathcal{O}(Q)$ Space)
- **Concept:** Append arriving batches to a list. On `R id`, scan or lookup and zero out doses. On `U doses`, repeatedly scan the list to pick the usable batch with minimum `(expiry, id)` until `doses` are filled.
- **Why it fails:** Repeatedly scanning up to $200{,}000$ batches costs $\mathcal{O}(Q^2)$ operations (**TLE**).
- **Pseudocode:**
```text
function solve_Naive(entries):
    batches = []
    for entry in entries:
        if entry is A(id, exp, doses):
            batches.append((id, exp, doses))
        else if entry is R(id):
            find batch with id and set doses = 0
        else if entry is U(day, need):
            given = 0, lastId = -1
            while need > 0:
                best = index of usable batch (rem > 0 and exp >= day) with smallest (exp, id)
                if none found: break
                take = min(need, batches[best].rem)
                batches[best].rem -= take
                need -= take; given += take; lastId = batches[best].id
            print(given, lastId)
```

---

### Method 2: Better — Ordered Balanced Tree (`TreeSet` / `std::set`) ($\mathcal{O}(Q \log Q)$ Time, $\mathcal{O}(Q)$ Space)
- **Improvement:** Store active batches in a balanced BST ordered by `(expiry, id)`. On `R id` or spoilage, explicitly `erase((expiry, id))` immediately.
- **Trade-off:** Same $\mathcal{O}(Q \log Q)$ complexity, **but** BST node allocations have higher constant-factor overhead than a contiguous array Min-Heap (and aren't natively available in C or Python stdlib!).

---

### Method 3: Pro — Min-Heap + Hash Map Lazy Deletion ($\mathcal{O}(Q \log Q)$ Time, $\mathcal{O}(Q)$ Space)
- **The Key Optimization:** Store batch metadata in flat arrays indexed by arrival `slot`, index active slots in a binary Min-Heap ordered by `(expiry, id)`, and implement recalls in $\mathcal{O}(1)$ by setting `bRem[slot] = 0` (discarding lazily at heap pop).
- **Pseudocode:**
```text
function solve_Pro(entries):
    idToSlot = empty HashMap
    heap = MinHeap ordered by (bExp[slot], bId[slot])

    for entry in entries:
        if entry is A(id, exp, doses):
            slot = nextSlot++
            bId[slot] = id; bExp[slot] = exp; bRem[slot] = doses
            idToSlot[id] = slot
            heap.push(slot)
        else if entry is R(id):
            bRem[idToSlot[id]] = 0
        else if entry is U(day, need):
            given = 0; lastId = -1
            while need > 0 and heap not empty:
                top = heap.peek()
                if bRem[top] == 0 or bExp[top] < day:
                    heap.pop(); continue
                take = min(need, bRem[top])
                bRem[top] -= take; need -= take
                given += take; lastId = bId[top]
                if bRem[top] == 0: heap.pop()
            print(given, lastId)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner for mixed numeric and single-letter tokens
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

        char nextOp() throws IOException {
            int c;
            do {
                c = readByte();
            } while (c <= ' ');
            return (char) c;
        }
    }

    static int[] bId, bExp;
    static long[] bRem;
    static int[] heap;
    static int heapSize = 0;

    // Heap ordering: earliest expiry first, then smallest batch id on ties
    static boolean less(int slotA, int slotB) {
        if (bExp[slotA] != bExp[slotB]) return bExp[slotA] < bExp[slotB];
        return bId[slotA] < bId[slotB];
    }

    static void pushHeap(int slot) {
        int i = heapSize++;
        heap[i] = slot;
        while (i > 0) {
            int p = (i - 1) >>> 1;
            if (less(heap[i], heap[p])) {
                int tmp = heap[i]; heap[i] = heap[p]; heap[p] = tmp;
                i = p;
            } else break;
        }
    }

    static void popHeap() {
        heap[0] = heap[--heapSize];
        int i = 0;
        while (true) {
            int best = i;
            int l = 2 * i + 1, r = 2 * i + 2;
            if (l < heapSize && less(heap[l], heap[best])) best = l;
            if (r < heapSize && less(heap[r], heap[best])) best = r;
            if (best != i) {
                int tmp = heap[i]; heap[i] = heap[best]; heap[best] = tmp;
                i = best;
            } else break;
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int Q = fs.nextInt();

        // Step 1: Allocate flat batch arrays and slot-based primitive Min-Heap
        bId = new int[Q];
        bExp = new int[Q];
        bRem = new long[Q];
        heap = new int[Q + 5];

        HashMap<Integer, Integer> idToSlot = new HashMap<>(Q * 2 + 16);
        int numBatches = 0;
        StringBuilder sb = new StringBuilder();

        // Step 2: Process Q chronological logbook entries
        for (int q = 0; q < Q; q++) {
            int day = fs.nextInt();
            char op = fs.nextOp();

            if (op == 'A') {
                // Arrival: register batch and push slot to Min-Heap
                int id = fs.nextInt();
                int exp = fs.nextInt();
                long doses = fs.nextLong();

                int slot = numBatches++;
                bId[slot] = id;
                bExp[slot] = exp;
                bRem[slot] = doses;
                idToSlot.put(id, slot);
                pushHeap(slot);
            } else if (op == 'R') {
                // Recall: lazily zero out remaining doses in O(1)
                int id = fs.nextInt();
                Integer slot = idToSlot.get(id);
                if (slot != null) {
                    bRem[slot] = 0;
                }
            } else {
                // Request: dispense up to requested doses from earliest usable batches
                long need = fs.nextLong();
                long given = 0;
                int lastId = -1;

                while (need > 0 && heapSize > 0) {
                    int top = heap[0];
                    // Discard recalled, emptied, or spoiled batches lazily
                    if (bRem[top] == 0 || bExp[top] < day) {
                        popHeap();
                        continue;
                    }
                    long take = Math.min(need, bRem[top]);
                    bRem[top] -= take;
                    need -= take;
                    given += take;
                    lastId = bId[top];
                    if (bRem[top] == 0) {
                        popHeap();
                    }
                }

                sb.append(given).append(' ').append(lastId).append('\n');
            }
        }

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
import heapq


def solve() -> None:
    # Step 1: Read all tokens from stdin as raw byte tokens for maximum speed
    tokens = sys.stdin.buffer.read().split()
    if not tokens:
        return

    Q = int(tokens[0])
    ptr = 1

    b_rem: list[int] = []          # Remaining doses indexed by arrival slot
    id_to_slot: dict[int, int] = {}
    heap: list[tuple[int, int, int]] = []  # (expiry, id, slot)

    out: list[str] = []

    # Step 2: Process Q chronological entries
    for _ in range(Q):
        day = int(tokens[ptr])
        op = tokens[ptr + 1]

        if op == b"A":
            bid = int(tokens[ptr + 2])
            exp = int(tokens[ptr + 3])
            doses = int(tokens[ptr + 4])
            ptr += 5

            slot = len(b_rem)
            b_rem.append(doses)
            id_to_slot[bid] = slot
            heapq.heappush(heap, (exp, bid, slot))

        elif op == b"R":
            bid = int(tokens[ptr + 2])
            ptr += 3
            # Lazy recall: zero remaining doses in O(1)
            slot = id_to_slot.get(bid)
            if slot is not None:
                b_rem[slot] = 0

        else:  # op == b"U"
            need = int(tokens[ptr + 2])
            ptr += 3
            given = 0
            last_id = -1

            # Step 3: Draw from soonest-expiring (tie-break smallest id) usable batches
            while need > 0 and heap:
                exp, bid, slot = heap[0]
                if b_rem[slot] == 0 or exp < day:
                    heapq.heappop(heap)
                    continue

                rem = b_rem[slot]
                take = need if need < rem else rem
                b_rem[slot] = rem - take
                need -= take
                given += take
                last_id = bid

                if b_rem[slot] == 0:
                    heapq.heappop(heap)

            out.append(f"{given} {last_id}")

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

// Fast buffered input scanner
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

static char nextOp(void) {
    int c;
    do {
        c = nextByte();
    } while (c <= ' ');
    return (char)c;
}

// MurmurHash3 32-bit finalizer for id -> slot lookup (ids are unique, never deleted from map)
static inline uint32_t hashInt(uint32_t x) {
    x ^= x >> 16;
    x *= 0x85ebca6bu;
    x ^= x >> 13;
    x *= 0xc2b2ae35u;
    x ^= x >> 16;
    return x;
}

#define HASH_CAP (1u << 19)
#define HASH_MASK (HASH_CAP - 1u)

static int* bId;
static int* bExp;
static long long* bRem;
static int* heap;
static int heapSize = 0;

static inline int lessSlot(int a, int b) {
    if (bExp[a] != bExp[b]) return bExp[a] < bExp[b];
    return bId[a] < bId[b];
}

static void pushHeap(int slot) {
    int i = heapSize++;
    heap[i] = slot;
    while (i > 0) {
        int p = (i - 1) >> 1;
        if (lessSlot(heap[i], heap[p])) {
            int tmp = heap[i]; heap[i] = heap[p]; heap[p] = tmp;
            i = p;
        } else break;
    }
}

static void popHeap(void) {
    heap[0] = heap[--heapSize];
    int i = 0;
    while (1) {
        int best = i;
        int l = 2 * i + 1, r = 2 * i + 2;
        if (l < heapSize && lessSlot(heap[l], heap[best])) best = l;
        if (r < heapSize && lessSlot(heap[r], heap[best])) best = r;
        if (best != i) {
            int tmp = heap[i]; heap[i] = heap[best]; heap[best] = tmp;
            i = best;
        } else break;
    }
}

int main(void) {
    int Q = (int)nextLL();

    bId = (int*)malloc((size_t)Q * sizeof(int));
    bExp = (int*)malloc((size_t)Q * sizeof(int));
    bRem = (long long*)malloc((size_t)Q * sizeof(long long));
    heap = (int*)malloc((size_t)(Q + 5) * sizeof(int));

    int* hKey = (int*)calloc(HASH_CAP, sizeof(int));   // 0 = empty (id >= 1)
    int* hSlot = (int*)malloc(HASH_CAP * sizeof(int));
    int numBatches = 0;

    // Step 1: Process Q logbook entries
    for (int q = 0; q < Q; q++) {
        int day = (int)nextLL();
        char op = nextOp();

        if (op == 'A') {
            int id = (int)nextLL();
            int exp = (int)nextLL();
            long long doses = nextLL();

            int slot = numBatches++;
            bId[slot] = id;
            bExp[slot] = exp;
            bRem[slot] = doses;

            // Insert (id -> slot) into open-addressing map
            uint32_t idx = hashInt((uint32_t)id) & HASH_MASK;
            while (hKey[idx] != 0) idx = (idx + 1u) & HASH_MASK;
            hKey[idx] = id;
            hSlot[idx] = slot;

            pushHeap(slot);
        } else if (op == 'R') {
            int id = (int)nextLL();
            uint32_t idx = hashInt((uint32_t)id) & HASH_MASK;
            while (hKey[idx] != 0 && hKey[idx] != id) idx = (idx + 1u) & HASH_MASK;
            if (hKey[idx] == id) {
                bRem[hSlot[idx]] = 0; // Lazy recall
            }
        } else {
            long long need = nextLL();
            long long given = 0;
            int lastId = -1;

            // Step 2: Dispense from earliest-expiring usable batches
            while (need > 0 && heapSize > 0) {
                int top = heap[0];
                if (bRem[top] == 0 || bExp[top] < day) {
                    popHeap();
                    continue;
                }
                long long take = (need < bRem[top]) ? need : bRem[top];
                bRem[top] -= take;
                need -= take;
                given += take;
                lastId = bId[top];
                if (bRem[top] == 0) {
                    popHeap();
                }
            }
            printf("%lld %d\n", given, lastId);
        }
    }

    free(bId);
    free(bExp);
    free(bRem);
    free(heap);
    free(hKey);
    free(hSlot);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <cstdint>
#include <iostream>
#include <queue>
#include <unordered_map>
#include <vector>
using namespace std;

// Safe SplitMix64 hash prevents hash-collision slowdowns on integer batch IDs
struct SafeHash {
    size_t operator()(uint64_t x) const noexcept {
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return static_cast<size_t>(x ^ (x >> 31));
    }
};

struct HeapNode {
    int exp;
    int id;
    int slot;
    // Invert comparison so std::priority_queue pops smallest (exp, id) first
    bool operator>(const HeapNode& other) const {
        if (exp != other.exp) return exp > other.exp;
        return id > other.id;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int Q;
    if (!(cin >> Q)) return 0;

    vector<long long> bRem;
    bRem.reserve(Q);

    unordered_map<int, int, SafeHash> idToSlot;
    idToSlot.reserve(static_cast<size_t>(Q) + 16);

    priority_queue<HeapNode, vector<HeapNode>, greater<HeapNode>> pq;

    // Step 1: Stream all Q logbook entries chronologically
    for (int q = 0; q < Q; q++) {
        int day;
        char op;
        cin >> day >> op;

        if (op == 'A') {
            int id, exp;
            long long doses;
            cin >> id >> exp >> doses;

            int slot = static_cast<int>(bRem.size());
            bRem.push_back(doses);
            idToSlot[id] = slot;
            pq.push({exp, id, slot});
        } else if (op == 'R') {
            int id;
            cin >> id;
            auto it = idToSlot.find(id);
            if (it != idToSlot.end()) {
                bRem[it->second] = 0; // Lazy deletion in O(1)
            }
        } else {
            long long need;
            cin >> need;
            long long given = 0;
            int lastId = -1;

            // Step 2: Satisfy ward request greedily from top of Min-Heap
            while (need > 0 && !pq.empty()) {
                const HeapNode top = pq.top();
                if (bRem[top.slot] == 0 || top.exp < day) {
                    pq.pop();
                    continue;
                }
                long long take = min(need, bRem[top.slot]);
                bRem[top.slot] -= take;
                need -= take;
                given += take;
                lastId = top.id;
                if (bRem[top.slot] == 0) {
                    pq.pop();
                }
            }
            cout << given << ' ' << lastId << '\n';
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

    private static char NextOp() {
        int c;
        do {
            c = ReadByte();
        } while (c <= ' ');
        return (char)c;
    }

    private static int[] bId, bExp, heap;
    private static long[] bRem;
    private static int heapSize = 0;

    private static bool LessSlot(int a, int b) {
        if (bExp[a] != bExp[b]) return bExp[a] < bExp[b];
        return bId[a] < bId[b];
    }

    private static void PushHeap(int slot) {
        int i = heapSize++;
        heap[i] = slot;
        while (i > 0) {
            int p = (i - 1) >> 1;
            if (LessSlot(heap[i], heap[p])) {
                int tmp = heap[i]; heap[i] = heap[p]; heap[p] = tmp;
                i = p;
            } else break;
        }
    }

    private static void PopHeap() {
        heap[0] = heap[--heapSize];
        int i = 0;
        while (true) {
            int best = i;
            int l = 2 * i + 1, r = 2 * i + 2;
            if (l < heapSize && LessSlot(heap[l], heap[best])) best = l;
            if (r < heapSize && LessSlot(heap[r], heap[best])) best = r;
            if (best != i) {
                int tmp = heap[i]; heap[i] = heap[best]; heap[best] = tmp;
                i = best;
            } else break;
        }
    }

    static void Main(String[] args) {
        int Q = (int)NextLong();

        bId = new int[Q];
        bExp = new int[Q];
        bRem = new long[Q];
        heap = new int[Q + 5];

        Dictionary<int, int> idToSlot = new Dictionary<int, int>(Q + 16);
        int numBatches = 0;
        StringBuilder sb = new StringBuilder();

        // Step 1: Process Q logbook entries in chronological order
        for (int q = 0; q < Q; q++) {
            int day = (int)NextLong();
            char op = NextOp();

            if (op == 'A') {
                int id = (int)NextLong();
                int exp = (int)NextLong();
                long doses = NextLong();

                int slot = numBatches++;
                bId[slot] = id;
                bExp[slot] = exp;
                bRem[slot] = doses;
                idToSlot[id] = slot;
                PushHeap(slot);
            } else if (op == 'R') {
                int id = (int)NextLong();
                int slot;
                if (idToSlot.TryGetValue(id, out slot)) {
                    bRem[slot] = 0; // Lazy recall
                }
            } else {
                long need = NextLong();
                long given = 0;
                int lastId = -1;

                // Step 2: Dispense doses greedily by soonest expiry, then smallest id
                while (need > 0 && heapSize > 0) {
                    int top = heap[0];
                    if (bRem[top] == 0 || bExp[top] < day) {
                        PopHeap();
                        continue;
                    }
                    long take = need < bRem[top] ? need : bRem[top];
                    bRem[top] -= take;
                    need -= take;
                    given += take;
                    lastId = bId[top];
                    if (bRem[top] == 0) {
                        PopHeap();
                    }
                }

                sb.Append(given).Append(' ').Append(lastId).Append('\n');
            }
        }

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
    // Step 1: Zero-allocation scanner for integers and single-character ops ('A', 'U', 'R')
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

    function nextOp() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        return pos < len ? input[pos++] : "";
    }

    const Q = nextInt();
    if (Q === -1) return;

    const bId = new Int32Array(Q);
    const bExp = new Int32Array(Q);
    const bRem = new Float64Array(Q);
    const heap = new Int32Array(Q + 5);
    let heapSize = 0;

    function less(a, b) {
        if (bExp[a] !== bExp[b]) return bExp[a] < bExp[b];
        return bId[a] < bId[b];
    }

    function pushHeap(slot) {
        let i = heapSize++;
        heap[i] = slot;
        while (i > 0) {
            const p = (i - 1) >> 1;
            if (less(heap[i], heap[p])) {
                const tmp = heap[i]; heap[i] = heap[p]; heap[p] = tmp;
                i = p;
            } else break;
        }
    }

    function popHeap() {
        heap[0] = heap[--heapSize];
        let i = 0;
        while (true) {
            let best = i;
            const l = 2 * i + 1, r = 2 * i + 2;
            if (l < heapSize && less(heap[l], heap[best])) best = l;
            if (r < heapSize && less(heap[r], heap[best])) best = r;
            if (best !== i) {
                const tmp = heap[i]; heap[i] = heap[best]; heap[best] = tmp;
                i = best;
            } else break;
        }
    }

    const idToSlot = new Map();
    let numBatches = 0;
    const out = [];

    // Step 2: Stream Q chronological logbook entries
    for (let q = 0; q < Q; q++) {
        const day = nextInt();
        const op = nextOp();

        if (op === "A") {
            const id = nextInt();
            const exp = nextInt();
            const doses = nextInt();

            const slot = numBatches++;
            bId[slot] = id;
            bExp[slot] = exp;
            bRem[slot] = doses;
            idToSlot.set(id, slot);
            pushHeap(slot);
        } else if (op === "R") {
            const id = nextInt();
            const slot = idToSlot.get(id);
            if (slot !== undefined) {
                bRem[slot] = 0; // Lazy deletion
            }
        } else {
            let need = nextInt();
            let given = 0;
            let lastId = -1;

            // Step 3: Draw doses greedily from earliest-expiring usable batches
            while (need > 0 && heapSize > 0) {
                const top = heap[0];
                if (bRem[top] === 0 || bExp[top] < day) {
                    popHeap();
                    continue;
                }
                const take = need < bRem[top] ? need : bRem[top];
                bRem[top] -= take;
                need -= take;
                given += take;
                lastId = bId[top];
                if (bRem[top] === 0) {
                    popHeap();
                }
            }
            out.push(given + " " + lastId);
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

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}(Q \log Q)$ | Each arriving batch enters the Min-Heap **once** and is popped **at most once** ($\le Q$ pushes and $\le Q$ pops). Each recall sets `bRem[slot] = 0` in $\mathcal{O}(1)$ average time. |
| **Space Complexity** | $\mathcal{O}(Q)$ | Flat batch arrays, `idToSlot` map, and `heap` each hold at most $Q \le 200\,000$ entries. |

---

## 10. Edge Cases & Common Pitfalls

1. **Off-by-One on Last Usable Day (`expiry == day`):**
   - **Rule:** Batches are usable **up to and including** `expiry`. Only `expiry < day` is spoiled!
   - **Fix:** Check `bExp[top] < day` (strict `<`), **not** `<= day`.
2. **Recall Naming an Already Spoiled or Empty Batch:**
   - **Pitfall:** Crashing or corrupting heap indices when trying to remove an already-popped batch.
   - **Fix:** Setting `bRem[slot] = 0` is safe and idempotent whether the batch is still inside the heap or already popped!
3. **Nothing Supplied (`given == 0`):**
   - **Pitfall:** Printing `0 0` or omitting the fallback batch ID.
   - **Fix:** Initialize `lastId = -1` before the `while` loop so failed requests output `0 -1`.
4. **Equal Expiry Tie-Break:**
   - **Fix:** Always break ties by **smaller `id`** in the heap comparator.

---

## 11. Key Takeaways & Interview Tips

- **Lazy Deletion Pattern:** Whenever a Priority Queue problem includes random-access removals by ID (like recalls, cancellations, or stock withdrawals), avoid $\mathcal{O}(n)$ heap scanning—keep an external state array (`bRem[slot] = 0`) and discard dead entries only when they reach the heap top!
- Because `day` only moves forward, expiration is **monotone**: a batch spoiled on day `d` can never become unspoiled later, justifying permanent lazy eviction.
