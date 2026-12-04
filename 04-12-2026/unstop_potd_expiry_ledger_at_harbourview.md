# Unstop Problem of the Day: Expiry Ledger at Harbourview

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Priority Queue / Min-Heap, Hash Map, Greedy (FEFO - First Expired First Out), Simulation, Lazy Expiration
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Bloomberg, Uber)

---

## 1. Problem Statement

Nisha manages the central pharmacy of Harbourview General Hospital, processing a chronological register of $N$ entries occurring on non-decreasing days $t_1 \le t_2 \le \dots \le t_N$:

1. **Supply Delivery (`S day medicine units expiry`):**
   - A new sealed batch of `medicine` arrives on `day` containing `units` units.
   - The batch is **usable** on any day up to and including `expiry` (`day <= expiry`). Starting from `expiry + 1`, all remaining units expire permanently.
2. **Ward Request (`D day medicine units`):**
   - A ward requests `units` units of `medicine` on `day`.
   - **FEFO Dispensing Policy (First-Expired, First-Out):**
     - Expired batches (`expiry < day`) are permanently discarded.
     - Usable batches (`expiry >= day`) are consumed in **ascending order of expiry day** (nearest expiry first).
     - Partially used batches retain their remaining units in the inventory for later requests.
     - Once all usable batches of `medicine` are exhausted, any unfulfilled portion is recorded as `missing`. Nothing is carried over.

For every `D` request entry in order, print `<handed_out> <missing>`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
8
S 1 100 3 2
S 1 200 5 9
D 2 100 5
D 2 200 2
S 3 100 6 4
D 4 100 4
D 5 200 10
D 5 100 1
```

#### Chronological Inventory Trace:
| Day | Entry | Action & Inventory State `(expiry, units)` | Output |
| :-: | :--- | :--- | :---: |
| `1` | `S 1 100 3 2` | `Med 100`: push `(exp=2, units=3)` | — |
| `1` | `S 1 200 5 9` | `Med 200`: push `(exp=9, units=5)` | — |
| `2` | `D 2 100 5` | `Med 100` uses `(exp=2 >= 2, 3 units)`. Need `5` $\implies$ `3` served, `2` missing. | **`3 2`** |
| `2` | `D 2 200 2` | `Med 200` uses `2` from `(exp=9, 5)` $\implies$ `(exp=9, 3)` remains. | **`2 0`** |
| `3` | `S 3 100 6 4` | `Med 100`: push `(exp=4, units=6)` | — |
| `4` | `D 4 100 4` | `Med 100` uses `4` from `(exp=4 >= 4, 6)` $\implies$ `(exp=4, 2)` remains. | **`4 0`** |
| `5` | `D 5 200 10` | `Med 200` uses remaining `3` from `(exp=9 >= 5, 3)` $\implies$ `3` served, `7` missing. | **`3 7`** |
| `5` | `D 5 100 1` | `Med 100` top `(exp=4 < 5, 2)` is **EXPIRED!** Discarded $\implies$ `0` served, `1` missing. | **`0 1`** |

#### Output:
```text
3 2
2 0
4 0
3 7
0 1
```

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
5
S 1 7 10 5
S 2 7 4 3
D 3 7 6
D 4 7 5
D 6 7 4
```

- Day 3 (`D 3 7 6`): Heap for `Med 7` has `[(3, 4), (5, 10)]`. Consumes all `4` from `(exp=3)`, then `2` from `(exp=5)`, leaving `(5, 8)` $\implies$ **`6 0`**.
- Day 4 (`D 4 7 5`): Consumes `5` from `(5, 8)`, leaving `(5, 3)` $\implies$ **`5 0`**.
- Day 6 (`D 6 7 4`): Top batch `(5, 3)` has `5 < 6` (expired!), popped and discarded $\implies$ **`0 4`**.

#### Output:
```text
6 0
5 0
0 4
```

---

## 3. Constraints & Scale Analysis

- $1 \le N \le 200\,000$
- $1 \le \text{day}, \text{medicine}, \text{units}, \text{expiry} \le 10^9$
- Days are monotonically **non-decreasing** across entries.

### Scale Implications
1. **Sparse Catalogue IDs ($10^9$):** `medicine` IDs cannot index a flat array. A **Hash Map** (`medicine -> Min-Heap`) handles up to $200\,000$ active medicines cleanly in $\mathcal{O}(1)$ average lookup time.
2. **Amortized Heap Eviction:** Each batch delivered (`S`) is pushed into its medicine's Min-Heap **once** and popped at most **once** (either when expired or when completely depleted). Partial consumption simply decrements the top batch's remaining `units` in place (or re-pushes once in C++).

---

## 4. Key Insights & Greedy FEFO Architecture

### Insight 1: Per-Medicine Min-Heap Ordered by `expiry` Ascending
Whenever a ward requests `units` of `medicine`:
1. Retrieve `pq = inventory.get(medicine)`.
2. While `pq` is non-empty and `remaining > 0`:
   - Inspect `top = pq.peek()`:
   - **Expiration Cleanup:** If `top.expiry < day`, discard it permanently (`pq.pop()`). Because timestamps `day` are **non-decreasing**, an expired batch can **never** become usable on any future request!
   - **Full Consumption:** If `top.units <= remaining`:
     - `handed += top.units`, `remaining -= top.units`, `pq.pop()`.
   - **Partial Consumption:** Otherwise (`top.units > remaining`):
     - `handed += remaining`, `top.units -= remaining`, `remaining = 0` (stop loop!).
3. Print `handed` and `remaining` (`missing`).

### Why Partial Consumption Is $\mathcal{O}(\log N)$ Worst-Case
Even if we don't mutate the heap top in-place (like in C++ `std::priority_queue` where `top()` is `const`), a `D` request causes **at most ONE** partial batch remainder to be popped and pushed back! Thus total heap insertions across all $N$ entries never exceed $2N$.

```
               FEFO DISPENSING FLOW (PER MEDICINE)
               
  Delivery (S):  inventory[med].push( (expiry, units) )
  
  Request  (D):  While rem > 0 and heap not empty:
                    top = heap.peek()
                    ├── top.expiry < day   ──► heap.pop() (Expired forever)
                    ├── top.units <= rem   ──► handed += top.units; rem -= top.units; heap.pop()
                    └── top.units > rem    ──► handed += rem; top.units -= rem; rem = 0 (DONE)
                 Output: handed, rem
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read N entries"] --> B["Initialize HashMap inventory: medicine -> MinHeap(expiry, units)"]
    B --> C["Loop through each entry"]
    C --> D{"Entry Type?"}
    D -->|"S day med units exp"| E["inventory[med].push(exp, units)"]
    D -->|"D day med req"| F["handed = 0, rem = req; pq = inventory.get(med)"]
    F --> G{"pq not empty AND rem > 0?"}
    G -->|Yes| H["top = pq.peek()"]
    H --> I{"top.expiry < day?"}
    I -->|Yes: Expired| J["pq.pop()"]
    J --> G
    I -->|No: Usable| K{"top.units <= rem?"}
    K -->|Yes| L["handed += top.units; rem -= top.units; pq.pop()"]
    L --> G
    K -->|No: Partial| M["handed += rem; top.units -= rem; rem = 0"]
    M --> G
    G -->|No| N["Record output: handed + ' ' + rem"]
    E --> O{"More entries?"}
    N --> O
    O -->|Yes| C
    O -->|No| P["Print all request lines"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive List Scan per Request | Sorted List Insertion | Hash Map + Per-Medicine Min-Heap (Pro) |
| :--- | :--- | :--- | :--- |
| **Supply `S`** | $\mathcal{O}(1)$ append | $\mathcal{O}(K)$ sorted insert | **$\mathcal{O}(\log N)$** heap push |
| **Request `D`** | $\mathcal{O}(K \log K)$ sort + scan | $\mathcal{O}(K)$ shift elements | **Amortized $\mathcal{O}(\log N)$** |
| **Total Time ($N=2 \cdot 10^5$)** | $\mathcal{O}(N^2)$ (TLE) | $\mathcal{O}(N^2)$ (TLE) | **$\mathcal{O}(N \log N)$** ($< 200\text{ ms}$) |
| **Space Complexity** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | **$\mathcal{O}(N)$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive List Scan ($\mathcal{O}(N^2)$ - TLE)
```text
function solveNaive(entries):
    batches = map() // med -> list of (exp, units)
    for entry in entries:
        if entry is S(day, med, units, exp):
            batches[med].append((exp, units))
        else: // D(day, med, req)
            sort batches[med] by exp ascending
            handed = 0, rem = req
            for b in batches[med]:
                if b.exp >= day and b.units > 0 and rem > 0:
                    take = min(b.units, rem)
                    b.units -= take
                    rem -= take
                    handed += take
            print(handed, rem)
```

### Method 2: Hash Map + Min-Heap with Lazy Expiration (Optimal - Pro)
```text
function solveOptimal(entries):
    heaps = map() // med -> MinHeap ordered by expiry ascending

    for entry in entries:
        if entry is S(day, med, units, exp):
            heaps[med].push([exp, units])
        else: // D(day, med, req)
            handed = 0, rem = req
            if med in heaps:
                pq = heaps[med]
                while pq not empty and rem > 0:
                    top = pq.peek()
                    if top.exp < day:
                        pq.pop() // Permanently expired
                        continue
                    if top.units <= rem:
                        handed += top.units
                        rem -= top.units
                        pq.pop()
                    else:
                        handed += rem
                        top.units -= rem
                        rem = 0
            print(handed, rem)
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

        public FastScanner(InputStream in) {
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

        public char nextChar() throws IOException {
            int c = read();
            while (c <= ' ') {
                if (c == -1) return 0;
                c = read();
            }
            return (char) c;
        }

        public int nextInt() throws IOException {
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

    static class Batch implements Comparable<Batch> {
        int expiry;
        int units;

        public Batch(int expiry, int units) {
            this.expiry = expiry;
            this.units = units;
        }

        @Override
        public int compareTo(Batch o) {
            return Integer.compare(this.expiry, o.expiry);
        }
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        int n = sc.nextInt();
        if (n <= 0) return;

        Map<Integer, PriorityQueue<Batch>> inventory = new HashMap<>();
        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < n; i++) {
            char type = sc.nextChar();
            int day = sc.nextInt();
            int med = sc.nextInt();
            int units = sc.nextInt();

            if (type == 'S') {
                int exp = sc.nextInt();
                inventory.computeIfAbsent(med, k -> new PriorityQueue<>())
                         .add(new Batch(exp, units));
            } else {
                PriorityQueue<Batch> pq = inventory.get(med);
                int handed = 0;
                int rem = units;

                if (pq != null) {
                    while (!pq.isEmpty() && rem > 0) {
                        Batch top = pq.peek();
                        if (top.expiry < day) {
                            pq.poll(); // Discard permanently expired batch
                            continue;
                        }
                        if (top.units <= rem) {
                            handed += top.units;
                            rem -= top.units;
                            pq.poll();
                        } else {
                            handed += rem;
                            top.units -= rem; // Mutate remaining units in-place
                            rem = 0;
                        }
                    }
                }
                sb.append(handed).append(' ').append(rem).append('\n');
            }
        }

        System.out.print(sb);
    }
}
```

---

### Python (3.12.11)

```python
import sys
import heapq

def main():
    input_data = sys.stdin.read().split()
    if not input_data:
        return

    n = int(input_data[0])
    idx = 1

    inventory = {}  # med -> min-heap of [expiry, units]
    out = []

    for _ in range(n):
        op = input_data[idx]
        day = int(input_data[idx + 1])
        med = int(input_data[idx + 2])
        units = int(input_data[idx + 3])

        if op == 'S':
            exp = int(input_data[idx + 4])
            idx += 5
            pq = inventory.get(med)
            if pq is None:
                inventory[med] = [[exp, units]]
            else:
                heapq.heappush(pq, [exp, units])
        else:
            idx += 4
            pq = inventory.get(med)
            handed = 0
            rem = units

            if pq:
                while pq and rem > 0:
                    top = pq[0]
                    if top[0] < day:
                        heapq.heappop(pq)
                        continue
                    if top[1] <= rem:
                        handed += top[1]
                        rem -= top[1]
                        heapq.heappop(pq)
                    else:
                        handed += rem
                        top[1] -= rem
                        rem = 0

            out.append(f"{handed} {rem}")

    sys.stdout.write("\n".join(out) + "\n")

if __name__ == '__main__':
    main()
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <unordered_map>

using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int n;
    if (!(cin >> n)) return 0;

    // med -> min-heap of (expiry, units)
    using Batch = pair<int, int>;
    unordered_map<int, priority_queue<Batch, vector<Batch>, greater<Batch>>> inventory;

    for (int i = 0; i < n; i++) {
        char op;
        int day, med, units;
        cin >> op >> day >> med >> units;

        if (op == 'S') {
            int exp;
            cin >> exp;
            inventory[med].push({exp, units});
        } else {
            int handed = 0;
            int rem = units;
            auto it = inventory.find(med);

            if (it != inventory.end()) {
                auto& pq = it->second;
                while (!pq.empty() && rem > 0) {
                    auto top = pq.top();
                    pq.pop();

                    if (top.first < day) {
                        continue; // Expired permanently
                    }

                    if (top.second <= rem) {
                        handed += top.second;
                        rem -= top.second;
                    } else {
                        handed += rem;
                        top.second -= rem;
                        rem = 0;
                        pq.push(top); // Re-push remaining portion
                    }
                }
            }

            cout << handed << ' ' << rem << '\n';
        }
    }

    return 0;
}
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

#define HASH_SIZE 524287

typedef struct {
    int expiry;
    int units;
} Batch;

typedef struct {
    Batch* data;
    int size;
    int cap;
} MinHeap;

static void heapPush(MinHeap* h, int exp, int units) {
    if (h->size == h->cap) {
        h->cap = h->cap ? h->cap * 2 : 4;
        h->data = (Batch*)realloc(h->data, h->cap * sizeof(Batch));
    }
    int idx = h->size++;
    h->data[idx].expiry = exp;
    h->data[idx].units = units;

    while (idx > 0) {
        int parent = (idx - 1) >> 1;
        if (h->data[idx].expiry < h->data[parent].expiry) {
            Batch tmp = h->data[idx];
            h->data[idx] = h->data[parent];
            h->data[parent] = tmp;
            idx = parent;
        } else {
            break;
        }
    }
}

static void heapPop(MinHeap* h) {
    Batch last = h->data[--h->size];
    if (h->size > 0) {
        h->data[0] = last;
        int idx = 0;
        while (1) {
            int l = (idx << 1) + 1;
            int r = (idx << 1) + 2;
            int best = idx;
            if (l < h->size && h->data[l].expiry < h->data[best].expiry) best = l;
            if (r < h->size && h->data[r].expiry < h->data[best].expiry) best = r;
            if (best != idx) {
                Batch tmp = h->data[idx];
                h->data[idx] = h->data[best];
                h->data[best] = tmp;
                idx = best;
            } else {
                break;
            }
        }
    }
}

typedef struct HashNode {
    int med;
    MinHeap heap;
    struct HashNode* next;
} HashNode;

static HashNode* buckets[HASH_SIZE];

static unsigned int hashKey(unsigned int x) {
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = (x >> 16) ^ x;
    return x % HASH_SIZE;
}

static MinHeap* getHeap(int med, int createIfMissing) {
    unsigned int b = hashKey((unsigned int)med);
    HashNode* curr = buckets[b];
    while (curr) {
        if (curr->med == med) return &curr->heap;
        curr = curr->next;
    }
    if (!createIfMissing) return NULL;
    HashNode* node = (HashNode*)calloc(1, sizeof(HashNode));
    node->med = med;
    node->next = buckets[b];
    buckets[b] = node;
    return &node->heap;
}

int main() {
    int n;
    if (scanf("%d", &n) != 1) return 0;

    char op[4];
    for (int i = 0; i < n; i++) {
        int day, med, units;
        scanf("%s %d %d %d", op, &day, &med, &units);

        if (op[0] == 'S') {
            int exp;
            scanf("%d", &exp);
            MinHeap* h = getHeap(med, 1);
            heapPush(h, exp, units);
        } else {
            MinHeap* h = getHeap(med, 0);
            int handed = 0;
            int rem = units;

            if (h) {
                while (h->size > 0 && rem > 0) {
                    if (h->data[0].expiry < day) {
                        heapPop(h);
                        continue;
                    }
                    if (h->data[0].units <= rem) {
                        handed += h->data[0].units;
                        rem -= h->data[0].units;
                        heapPop(h);
                    } else {
                        handed += rem;
                        h->data[0].units -= rem;
                        rem = 0;
                    }
                }
            }
            printf("%d %d\n", handed, rem);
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
using System.Collections.Generic;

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

        public char NextChar() {
            int c = Read();
            while (c <= ' ') {
                if (c == -1) return '\0';
                c = Read();
            }
            return (char)c;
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
    }

    class Batch {
        public int Expiry;
        public int Units;
        public Batch(int expiry, int units) {
            Expiry = expiry;
            Units = units;
        }
    }

    class BatchMinHeap {
        private readonly List<Batch> data = new List<Batch>();
        public int Count => data.Count;

        public void Push(Batch b) {
            data.Add(b);
            int idx = data.Count - 1;
            while (idx > 0) {
                int p = (idx - 1) >> 1;
                if (data[idx].Expiry < data[p].Expiry) {
                    Batch tmp = data[idx];
                    data[idx] = data[p];
                    data[p] = tmp;
                    idx = p;
                } else break;
            }
        }

        public Batch Peek() => data[0];

        public void Pop() {
            int lastIdx = data.Count - 1;
            Batch last = data[lastIdx];
            data.RemoveAt(lastIdx);
            if (data.Count > 0) {
                data[0] = last;
                int idx = 0, n = data.Count;
                while (true) {
                    int l = (idx << 1) + 1;
                    int r = (idx << 1) + 2;
                    int best = idx;
                    if (l < n && data[l].Expiry < data[best].Expiry) best = l;
                    if (r < n && data[r].Expiry < data[best].Expiry) best = r;
                    if (best != idx) {
                        Batch tmp = data[idx];
                        data[idx] = data[best];
                        data[best] = tmp;
                        idx = best;
                    } else break;
                }
            }
        }
    }

    static void Main(string[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        int n = sc.NextInt();
        if (n <= 0) return;

        var inventory = new Dictionary<int, BatchMinHeap>();
        var sb = new StringBuilder();

        for (int i = 0; i < n; i++) {
            char op = sc.NextChar();
            int day = sc.NextInt();
            int med = sc.NextInt();
            int units = sc.NextInt();

            if (op == 'S') {
                int exp = sc.NextInt();
                if (!inventory.TryGetValue(med, out BatchMinHeap pq)) {
                    pq = new BatchMinHeap();
                    inventory[med] = pq;
                }
                pq.Push(new Batch(exp, units));
            } else {
                int handed = 0;
                int rem = units;
                if (inventory.TryGetValue(med, out BatchMinHeap pq)) {
                    while (pq.Count > 0 && rem > 0) {
                        Batch top = pq.Peek();
                        if (top.Expiry < day) {
                            pq.Pop();
                            continue;
                        }
                        if (top.Units <= rem) {
                            handed += top.Units;
                            rem -= top.Units;
                            pq.Pop();
                        } else {
                            handed += rem;
                            top.Units -= rem;
                            rem = 0;
                        }
                    }
                }
                sb.Append(handed).Append(' ').Append(rem).Append('\n');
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

    function nextToken() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        if (cursor >= len) return null;
        const start = cursor;
        while (cursor < len && input.charCodeAt(cursor) > 32) cursor++;
        return input.slice(start, cursor);
    }

    const nTok = nextToken();
    if (!nTok) return;
    const n = parseInt(nTok, 10);

    const inventory = new Map();

    function pushHeap(h, exp, units) {
        h.push([exp, units]);
        let idx = h.length - 1;
        while (idx > 0) {
            const p = (idx - 1) >> 1;
            if (h[idx][0] < h[p][0]) {
                const tmp = h[idx];
                h[idx] = h[p];
                h[p] = tmp;
                idx = p;
            } else break;
        }
    }

    function popHeap(h) {
        const last = h.pop();
        if (h.length > 0) {
            h[0] = last;
            let idx = 0;
            const size = h.length;
            while (true) {
                const l = (idx << 1) + 1;
                const r = (idx << 1) + 2;
                let best = idx;
                if (l < size && h[l][0] < h[best][0]) best = l;
                if (r < size && h[r][0] < h[best][0]) best = r;
                if (best !== idx) {
                    const tmp = h[idx];
                    h[idx] = h[best];
                    h[best] = tmp;
                    idx = best;
                } else break;
            }
        }
    }

    const out = [];
    for (let i = 0; i < n; i++) {
        const op = nextToken();
        const day = parseInt(nextToken(), 10);
        const med = parseInt(nextToken(), 10);
        const units = parseInt(nextToken(), 10);

        if (op === 'S') {
            const exp = parseInt(nextToken(), 10);
            let h = inventory.get(med);
            if (!h) {
                h = [];
                inventory.set(med, h);
            }
            pushHeap(h, exp, units);
        } else {
            const h = inventory.get(med);
            let handed = 0;
            let rem = units;

            if (h) {
                while (h.length > 0 && rem > 0) {
                    const top = h[0];
                    if (top[0] < day) {
                        popHeap(h);
                        continue;
                    }
                    if (top[1] <= rem) {
                        handed += top[1];
                        rem -= top[1];
                        popHeap(h);
                    } else {
                        handed += rem;
                        top[1] -= rem;
                        rem = 0;
                    }
                }
            }
            out.push(`${handed} ${rem}`);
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

### Time Complexity
- **Supply Delivery (`S`):** Hash map lookup $\mathcal{O}(1)$ + Min-Heap push $\mathcal{O}(\log N)$.
- **Ward Request (`D`):**
  - Each batch added by `S` is popped at most once across the entire simulation (amortized $\mathcal{O}(\log N)$ per batch).
  - At most one batch is partially consumed per `D` request ($\mathcal{O}(1)$ in-place update or $\mathcal{O}(\log N)$ re-push).
- **Total Time Complexity:** $\mathcal{O}(N \log N)$ across all $N = 200\,000$ entries ($< 200\text{ ms}$).

### Space Complexity
- Hash map + Min-Heaps store at most $N$ batch entries concurrently:
- **Total Auxiliary Space:** $\mathcal{O}(N)$ ($\approx 12\text{ MB}$).

---

## 10. Edge Cases & Defensive Engineering

1. **Request on Same Day as Expiry (`expiry == day`):**
   - Problem specifies *"usable up to and including day expiry"*. Condition `top.expiry < day` strictly discards only past expirations, keeping `expiry == day` valid.
2. **Request for Unstocked Medicine:**
   - If `medicine` never appeared in an `S` entry, `inventory.get(med)` is missing/null, returning `0 units` cleanly.
3. **Splitting a Large Request Across Many Small Batches:**
   - `while (!pq.isEmpty() && rem > 0)` drains as many batches as needed sequentially in ascending expiry order.
4. **Equal-Expiry Batches:**
   - Either batch yields the exact same outcome regardless of tie-breaking order.

---

## 11. Testing & Validation Matrix

| Test Case | $N$ | Key Scenario | Expected Output | Verification Angle |
| :---: | :---: | :--- | :--- | :--- |
| **Sample 0** | $8$ | Multiple medicines, partial + expired batches | `3 2`, `2 0`, `4 0`, `3 7`, `0 1` | Same-day expiry validity + expiration discard |
| **Sample 1** | $5$ | Out-of-order expiries (`exp=5` before `exp=3`) | `6 0`, `5 0`, `0 4` | FEFO priority ordering across multiple batches |
| **Unknown Med** | $2$ | `D 1 999 10` before any `S` | `0 10` | Missing medicine ID safe handling |
| **Stress** | $200\,000$ | Sparse $10^9$ IDs + interleaved `S`/`D` | Exact dispensed & missing counts | Verifies $\mathcal{O}(N \log N)$ runtime $< 0.3\text{ s}$ |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **FEFO Policy $\implies$ Min-Heap Keyed by Expiry:** Priority queues ordered by nearest expiry automate multi-batch fulfillment and expiry eviction simultaneously.
- **Monotonic Time Allows Permanent Eviction:** Because `day` never decreases, any batch with `expiry < day` can be discarded forever upon inspection.
- **In-Place Mutation Saves Re-Heapification:** Mutating `top.units -= rem` on the heap root directly avoids unnecessary pop-and-push cycles on partial requests.
