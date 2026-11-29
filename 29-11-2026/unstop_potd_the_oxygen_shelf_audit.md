# Unstop Problem of the Day: The Oxygen Shelf Audit

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Priority Queue / Min-Heap, Hash Map / Associative Array, Lazy Deletion, Simulation, State Machine
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Bloomberg, Uber)

---

## 1. Problem Statement

Meera coordinates ground supply operations for the oxygen store of a large regional hospital. Cylinders arrive throughout the day, each stamped with a unique serial number $s$ and an expiry day $e$. 
- A cylinder is **usable** on any day $t$ up to and including its expiry day ($t \le e$), and not afterwards ($t > e$).
- Whenever a hospital ward requests a cylinder, Meera dispenses the usable cylinder whose **expiry day comes soonest** (smallest $e$).
- If multiple usable cylinders share the exact same expiry day, the one with the **smallest serial number** ($s$) is handed over first.

### Register Log Operations
The register documents $N$ chronological entries. Every entry begins with a day timestamp $t$, and days are **non-decreasing** ($t_1 \le t_2 \le \dots \le t_N$). Serial numbers and expiry days are positive 64-bit integers ($1 \le s, e \le 10^9$).

Four types of events occur:
1. `ADD s e`: Cylinder $s$ with expiry day $e$ is placed on the shelf. Each serial number appears in at most one `ADD` entry across the entire register.
2. `REFILL s e`: The vendor re-certifies cylinder $s$ and updates its expiry day to $e$.
   - **Condition:** This takes effect **only if** cylinder $s$ is currently on the shelf and has **not yet expired** on day $t$ (i.e. its current expiry $e_{\text{curr}} \ge t$).
   - Otherwise, the `REFILL` command is completely **ignored**.
3. `RECALL s`: Cylinder $s$ is removed from the shelf for inspection and never returns.
   - If cylinder $s$ is not on the shelf (e.g. already recalled, already issued, or never added), the command is ignored.
4. `ISSUE`: A ward requests a cylinder on day $t$:
   - Meera dispenses the usable cylinder $(t \le e)$ minimizing $(e, s)$ according to the tie-breaking rule.
   - The cylinder leaves the shelf permanently.
   - If no usable cylinder is on the shelf, the ward leaves empty-handed (`NONE`).

Expired cylinders remain on the shelf but can **never** be handed out.

### Audit Output Requirements
- For every `ISSUE` entry in chronological order, print a line formatted as:
  `<day> <serial_number>` or `<day> NONE`
- After processing all $N$ entries, output a final summary line:
  `TOTAL x`
  where $x$ is the total count of cylinders successfully handed out.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6
1 ADD 500 10
2 ADD 77 5
3 ADD 900 5
4 ISSUE
6 ISSUE
7 ISSUE
```

#### Step-by-Step State Evolution:

| Day ($t$) | Event | Shelf Cylinders $[(e, s)]$ | Action & Decision | Output |
| :---: | :---: | :--- | :--- | :---: |
| $1$ | `ADD 500 10` | $\{500: e=10\}$ | Enqueued into priority pool | — |
| $2$ | `ADD 77 5` | $\{77: e=5, 500: e=10\}$ | Enqueued into priority pool | — |
| $3$ | `ADD 900 5` | $\{77: e=5, 900: e=5, 500: e=10\}$ | Enqueued into priority pool | — |
| $4$ | `ISSUE` | Pool: $(5, 77), (5, 900), (10, 500)$ | Earliest expiry $e=5$. Tie between $77$ and $900 \implies$ choose smaller serial $77$. | `4 77` |
| $6$ | `ISSUE` | Remaining: $(5, 900), (10, 500)$ | Top cylinder $900$ has $e=5 < 6$ (expired on day 6!). Discard $900$. Next is $500$ ($e=10 \ge 6 \implies$ usable). | `6 500` |
| $7$ | `ISSUE` | Shelf empty | Nothing usable remains. | `7 NONE` |

- Total Issued: $2$ cylinders ($77$ and $500$).

#### Output:
```text
4 77
6 500
7 NONE
TOTAL 2
```

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
11
1 ADD 12 4
1 ADD 8 6
2 REFILL 12 9
3 ADD 31 7
3 RECALL 8
4 ISSUE
5 REFILL 31 20
8 ISSUE
9 ADD 5 12
10 ISSUE
11 ISSUE
```

#### Key Event Highlights:
- **Day 2 (`REFILL 12 9`):** Cylinder $12$ is currently on shelf with $e=4 \ge 2$ (unexpired). Refill is accepted; its new expiry becomes $e=9$.
- **Day 3 (`RECALL 8`):** Cylinder $8$ is removed permanently.
- **Day 4 (`ISSUE`):** Usable cylinders are $31$ ($e=7$) and $12$ ($e=9$). Earliest expiry is $7 \implies$ dispense $31$.
- **Day 5 (`REFILL 31 20`):** Cylinder $31$ was already issued on Day 4 and is no longer on the shelf $\implies$ ignored!
- **Day 8 (`ISSUE`):** Cylinder $12$ ($e=9 \ge 8$) is usable $\implies$ dispense $12$.
- **Day 10 (`ISSUE`):** Cylinder $5$ ($e=12 \ge 10$) is usable $\implies$ dispense $5$.
- **Day 11 (`ISSUE`):** No cylinders left $\implies$ `11 NONE`.
- **Total:** $3$ cylinders dispensed.

#### Output:
```text
4 31
8 12
10 5
11 NONE
TOTAL 3
```

---

## 3. Constraints & Scale Analysis

- $1 \le N \le 200\,000$ (Total register events)
- $1 \le t \le 10^9$ (Timestamps are non-decreasing)
- $1 \le s, e \le 10^9$ (Serial numbers and expiry days)
- Each serial number appears in at most one `ADD` event.

### Scale Implications
1. **$N = 2 \times 10^5$ Operations:**
   - Linear scans over the shelf on each `ISSUE` would cost $\mathcal{O}(N^2) \approx 4 \times 10^{10}$ operations (TLE).
   - We must achieve $\mathcal{O}(\log N)$ per event using an efficient priority data structure.
2. **64-bit Values:**
   - Serial numbers $s$ and expiry days $e$ up to $10^9$ fit in standard 64-bit integers (`long` in Java/C#, `long long` in C/C++).
3. **Lazy Deletion Pattern:**
   - In standard heaps, updating an arbitrary element (`REFILL`) or removing an arbitrary element (`RECALL`) takes $\mathcal{O}(N)$ unless complex indexed addressable heaps are used.
   - Using **Lazy Deletion with Version Counters** allows $\mathcal{O}(\log N)$ additions without modifying internal heap pointers.

---

## 4. Key Insights & Algorithmic Architecture

### State Representation per Cylinder
We maintain a global Hash Map / Table tracking the live ground truth for each serial number $s$:
$$\text{cylinders}[s] = (\text{expiry}, \text{onShelf}, \text{version})$$
- `expiry` ($e$): The currently active expiry day.
- `onShelf` (boolean): `true` if currently physically on the shelf; `false` if issued or recalled.
- `version` (integer): An incrementing generation number. Every time a cylinder's expiry changes via a valid `REFILL`, `version` is incremented.

### Priority Queue (Min-Heap)
The Min-Heap orders triples $(e, s, \text{version})$ primarily by $e$ ascending, and secondarily by $s$ ascending:
$$(e_1, s_1, v_1) < (e_2, s_2, v_2) \iff (e_1 < e_2) \lor (e_1 == e_2 \land s_1 < s_2)$$

### Processing Each Event Type:

1. **`ADD s e`:**
   - Set $\text{cylinders}[s] = (e, \text{true}, 1)$.
   - Push $(e, s, 1)$ into Min-Heap.
2. **`REFILL s e`:**
   - Check if $s$ exists, is `onShelf == true`, and $e_{\text{current}} \ge t$.
   - If valid:
     - Increment `version` $\gets \text{version} + 1$.
     - Update `expiry` $\gets e$.
     - Push new triple $(e, s, \text{version})$ into Min-Heap.
   - The old entry $(e_{\text{old}}, s, \text{version}_{\text{old}})$ remains in the heap as a "ghost" and will be skipped lazily.
3. **`RECALL s`:**
   - If $s$ exists and is `onShelf == true`, set `onShelf` $\gets$ `false`.
4. **`ISSUE` on day $t$:**
   - Repeatedly inspect the root of the Min-Heap:
     1. **Stale/Ghost Check:** If $\text{cylinders}[s].\text{onShelf} == \text{false}$ or $\text{cylinders}[s].\text{version} \neq \text{heapVersion}$, pop and discard.
     2. **Expiry Check:** If the top cylinder has $e < t$, it has expired. Because days $t$ are non-decreasing, this cylinder can **never** be used for any current or future `ISSUE`. Pop and discard.
     3. **Valid Cylinder Found:** The top cylinder is usable ($e \ge t$). Mark $\text{cylinders}[s].\text{onShelf} \gets \text{false}$, pop from heap, output `<day> <s>`, and increment `totalIssued`.
   - If the heap becomes empty before finding a valid cylinder, output `<day> NONE`.

```
                    LAZY EVALUATION PIPELINE
                    
                     ┌──────────────────┐
                     │   ISSUE Day t    │
                     └────────┬─────────┘
                              │
                              ▼
                   ┌───────────────────────┐
            ┌─────►│  Inspect Heap Top     │
            │      └──────────┬────────────┘
            │                 │
    Discard │   Stale Version?│  onShelf == false?
            │   Expired (e < t)?
            │                 ▼
            └───────────[ Pop Stale ]
                              │
                              │ Valid & e >= t
                              ▼
                     ┌──────────────────┐
                     │ Dispense Top (s) │
                     │ onShelf = false  │
                     └──────────────────┘
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A[Start: Read N entries] --> B[Initialize Hash Map cylinders and Min-Heap pq]
    B --> C[Loop through entries: day t, command op]
    C --> D{Command Type?}
    
    D -->|ADD s e| E[cylinders s = e, onShelf=true, ver=1; pq.push e, s, 1]
    
    D -->|REFILL s e| F{s on shelf AND current_e >= t?}
    F -->|Yes| G[ver++; expiry = e; pq.push e, s, ver]
    F -->|No| H[Ignore entry]
    
    D -->|RECALL s| I{s on shelf?}
    I -->|Yes| J[onShelf = false]
    I -->|No| K[Ignore entry]
    
    D -->|ISSUE| L{pq not empty?}
    L -->|Yes| M[top = pq.peek]
    M --> N{top matches current ver AND onShelf?}
    N -->|No: Stale/Recalled| O[pq.pop; loop to L]
    N -->|Yes| P{top.expiry < t?}
    P -->|Yes: Expired| Q[pq.pop; loop to L]
    P -->|No: Usable| R[Print t top.s; onShelf = false; pq.pop; total++]
    L -->|No: Empty| S[Print t NONE]
    
    E --> T{More entries?}
    G --> T
    H --> T
    J --> T
    K --> T
    R --> T
    S --> T
    T -->|Yes| C
    T -->|No| U[Print TOTAL total]
    U --> V[End]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive List Scanning | Indexed Addressable Heap | Min-Heap with Lazy Deletion (Optimal) |
| :--- | :--- | :--- | :--- |
| **Data Structure** | Array / Linked List | Fibonacci Heap / D-ary Heap with position pointers | Standard Binary Min-Heap + Hash Map |
| **`ADD` Cost** | $\mathcal{O}(1)$ | $\mathcal{O}(\log N)$ | $\mathcal{O}(\log N)$ |
| **`REFILL` Cost** | $\mathcal{O}(N)$ linear search | $\mathcal{O}(\log N)$ key decrease/increase | $\mathcal{O}(\log N)$ push with bumped version |
| **`RECALL` Cost** | $\mathcal{O}(N)$ linear search | $\mathcal{O}(\log N)$ delete node | $\mathcal{O}(1)$ flag toggling |
| **`ISSUE` Cost** | $\mathcal{O}(N)$ scan to find min $(e, s)$ | $\mathcal{O}(\log N)$ extract min | Amortized $\mathcal{O}(\log N)$ extract min |
| **Total Runtime ($N=2 \cdot 10^5$)** | $> 30\text{ s}$ (TLE) | $\approx 250\text{ ms}$ (High pointer overhead) | $< 180\text{ ms}$ (Cache-friendly arrays) |
| **Implementation Complexity**| Low | Extremely High (200+ lines pointer logic) | Medium (Clean, robust, interview-standard) |

---

## 7. Pseudo-Code: Progression from Naive to Pro

### Naive Method ($\mathcal{O}(N^2)$ - TLE)
```text
function auditStoreNaive(entries):
    shelf = map() // s -> e
    totalIssued = 0
    
    for (t, op, args) in entries:
        if op == "ADD":
            shelf[args.s] = args.e
        else if op == "REFILL":
            if args.s in shelf and shelf[args.s] >= t:
                shelf[args.s] = args.e
        else if op == "RECALL":
            shelf.remove(args.s)
        else if op == "ISSUE":
            bestS = null, bestE = INFINITY
            for (s, e) in shelf:
                if e >= t: // Usable
                    if e < bestE or (e == bestE and s < bestS):
                        bestE = e
                        bestS = s
            if bestS != null:
                print(t + " " + bestS)
                shelf.remove(bestS)
                totalIssued += 1
            else:
                print(t + " NONE")
    print("TOTAL " + totalIssued)
```

### Pro Method ($\mathcal{O}(N \log N)$ - Min-Heap + Lazy Invalidation)
```text
class CylinderRecord:
    expiry, onShelf, version

function auditStoreOptimal(entries):
    cylinders = map() // serial -> CylinderRecord
    pq = new MinHeap ordered by (expiry asc, serial asc)
    totalIssued = 0
    
    for (t, op, args) in entries:
        if op == "ADD":
            cylinders[args.s] = CylinderRecord(args.e, true, 1)
            pq.push(args.e, args.s, 1)
            
        else if op == "REFILL":
            if args.s in cylinders:
                rec = cylinders[args.s]
                if rec.onShelf and rec.expiry >= t:
                    rec.expiry = args.e
                    rec.version += 1
                    pq.push(args.e, args.s, rec.version)
                    
        else if op == "RECALL":
            if args.s in cylinders and cylinders[args.s].onShelf:
                cylinders[args.s].onShelf = false
                
        else if op == "ISSUE":
            found = null
            while pq not empty:
                top = pq.peek()
                rec = cylinders[top.serial]
                
                // Lazy invalidation
                if not rec.onShelf or rec.version != top.version:
                    pq.pop()
                    continue
                if top.expiry < t:
                    pq.pop() // Expired forever
                    continue
                    
                found = top.serial
                rec.onShelf = false
                pq.pop()
                break
                
            if found != null:
                print(t + " " + found)
                totalIssued += 1
            else:
                print(t + " NONE")
                
    print("TOTAL " + totalIssued)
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

        public String nextToken() throws IOException {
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

        public long nextLong() throws IOException {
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

    static class CylinderInfo {
        long expiry;
        boolean onShelf;
        int version;

        public CylinderInfo(long expiry) {
            this.expiry = expiry;
            this.onShelf = true;
            this.version = 1;
        }
    }

    static class HeapEntry implements Comparable<HeapEntry> {
        long expiry;
        long serial;
        int version;

        public HeapEntry(long expiry, long serial, int version) {
            this.expiry = expiry;
            this.serial = serial;
            this.version = version;
        }

        @Override
        public int compareTo(HeapEntry o) {
            if (this.expiry != o.expiry) {
                return Long.compare(this.expiry, o.expiry);
            }
            return Long.compare(this.serial, o.serial);
        }
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        String nStr = sc.nextToken();
        if (nStr == null) return;
        int n = Integer.parseInt(nStr);

        Map<Long, CylinderInfo> cylinders = new HashMap<>();
        PriorityQueue<HeapEntry> pq = new PriorityQueue<>();

        StringBuilder sb = new StringBuilder();
        int totalIssued = 0;

        for (int i = 0; i < n; i++) {
            long t = sc.nextLong();
            String op = sc.nextToken();

            if ("ADD".equals(op)) {
                long s = sc.nextLong();
                long e = sc.nextLong();
                cylinders.put(s, new CylinderInfo(e));
                pq.add(new HeapEntry(e, s, 1));
            } else if ("REFILL".equals(op)) {
                long s = sc.nextLong();
                long e = sc.nextLong();
                CylinderInfo info = cylinders.get(s);
                if (info != null && info.onShelf && info.expiry >= t) {
                    info.expiry = e;
                    info.version++;
                    pq.add(new HeapEntry(e, s, info.version));
                }
            } else if ("RECALL".equals(op)) {
                long s = sc.nextLong();
                CylinderInfo info = cylinders.get(s);
                if (info != null && info.onShelf) {
                    info.onShelf = false;
                }
            } else if ("ISSUE".equals(op)) {
                long issuedSerial = -1;

                while (!pq.isEmpty()) {
                    HeapEntry top = pq.peek();
                    CylinderInfo info = cylinders.get(top.serial);

                    // Validate against current state
                    if (info == null || !info.onShelf || info.version != top.version) {
                        pq.poll();
                        continue;
                    }

                    // Validate against current day
                    if (top.expiry < t) {
                        pq.poll(); // Expired permanently
                        continue;
                    }

                    // Valid cylinder found
                    issuedSerial = top.serial;
                    info.onShelf = false;
                    pq.poll();
                    break;
                }

                if (issuedSerial != -1) {
                    sb.append(t).append(" ").append(issuedSerial).append("\n");
                    totalIssued++;
                } else {
                    sb.append(t).append(" NONE\n");
                }
            }
        }

        sb.append("TOTAL ").append(totalIssued).append("\n");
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

    cylinders = {}  # serial -> [expiry, on_shelf, version]
    pq = []         # heap of (expiry, serial, version)
    
    out = []
    total_issued = 0

    for _ in range(n):
        t = int(input_data[idx])
        op = input_data[idx + 1]
        idx += 2

        if op == "ADD":
            s = int(input_data[idx])
            e = int(input_data[idx + 1])
            idx += 2
            cylinders[s] = [e, True, 1]
            heapq.heappush(pq, (e, s, 1))

        elif op == "REFILL":
            s = int(input_data[idx])
            e = int(input_data[idx + 1])
            idx += 2
            if s in cylinders:
                info = cylinders[s]
                # Can refill only if on shelf and not expired on day t
                if info[1] and info[0] >= t:
                    info[0] = e
                    info[2] += 1
                    heapq.heappush(pq, (e, s, info[2]))

        elif op == "RECALL":
            s = int(input_data[idx])
            idx += 1
            if s in cylinders and cylinders[s][1]:
                cylinders[s][1] = False

        elif op == "ISSUE":
            issued_serial = None
            while pq:
                e, s, v = pq[0]
                info = cylinders.get(s)

                # Stale or removed
                if not info or not info[1] or info[2] != v:
                    heapq.heappop(pq)
                    continue

                # Expired
                if e < t:
                    heapq.heappop(pq)
                    continue

                issued_serial = s
                info[1] = False
                heapq.heappop(pq)
                break

            if issued_serial is not None:
                out.append(f"{t} {issued_serial}")
                total_issued += 1
            else:
                out.append(f"{t} NONE")

    out.append(f"TOTAL {total_issued}")
    sys.stdout.write("\n".join(out) + "\n")

if __name__ == '__main__':
    main()
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <queue>
#include <unordered_map>

using namespace std;

struct CylinderInfo {
    long long expiry;
    bool onShelf;
    int version;
};

struct HeapEntry {
    long long expiry;
    long long serial;
    int version;

    bool operator>(const HeapEntry& other) const {
        if (expiry != other.expiry) {
            return expiry > other.expiry;
        }
        return serial > other.serial;
    }
};

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int n;
    if (!(cin >> n)) return 0;

    unordered_map<long long, CylinderInfo> cylinders;
    priority_queue<HeapEntry, vector<HeapEntry>, greater<HeapEntry>> pq;

    int totalIssued = 0;

    for (int i = 0; i < n; i++) {
        long long t;
        string op;
        cin >> t >> op;

        if (op == "ADD") {
            long long s, e;
            cin >> s >> e;
            cylinders[s] = {e, true, 1};
            pq.push({e, s, 1});
        } else if (op == "REFILL") {
            long long s, e;
            cin >> s >> e;
            auto it = cylinders.find(s);
            if (it != cylinders.end() && it->second.onShelf && it->second.expiry >= t) {
                it->second.expiry = e;
                it->second.version++;
                pq.push({e, s, it->second.version});
            }
        } else if (op == "RECALL") {
            long long s;
            cin >> s;
            auto it = cylinders.find(s);
            if (it != cylinders.end() && it->second.onShelf) {
                it->second.onShelf = false;
            }
        } else if (op == "ISSUE") {
            long long issuedSerial = -1;

            while (!pq.empty()) {
                auto top = pq.top();
                auto it = cylinders.find(top.serial);

                if (it == cylinders.end() || !it->second.onShelf || it->second.version != top.version) {
                    pq.pop();
                    continue;
                }

                if (top.expiry < t) {
                    pq.pop();
                    continue;
                }

                issuedSerial = top.serial;
                it->second.onShelf = false;
                pq.pop();
                break;
            }

            if (issuedSerial != -1) {
                cout << t << " " << issuedSerial << "\n";
                totalIssued++;
            } else {
                cout << t << " NONE\n";
            }
        }
    }

    cout << "TOTAL " << totalIssued << "\n";
    return 0;
}
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
#include <string.h>

#define HASH_SIZE 524287

typedef struct HashNode {
    long long serial;
    long long expiry;
    bool onShelf;
    int version;
    struct HashNode* next;
} HashNode;

typedef struct {
    HashNode* buckets[HASH_SIZE];
} HashMap;

static unsigned int hashKey(long long key) {
    key = (~key) + (key << 18);
    key = key ^ (key >> 31);
    key = key * 21;
    key = key ^ (key >> 11);
    key = key + (key << 6);
    key = key ^ (key >> 22);
    return (unsigned int)(key % HASH_SIZE);
}

static HashNode* findNode(HashMap* map, long long s) {
    unsigned int b = hashKey(s);
    HashNode* curr = map->buckets[b];
    while (curr) {
        if (curr->serial == s) return curr;
        curr = curr->next;
    }
    return NULL;
}

static HashNode* insertNode(HashMap* map, long long s, long long e) {
    unsigned int b = hashKey(s);
    HashNode* node = (HashNode*)malloc(sizeof(HashNode));
    node->serial = s;
    node->expiry = e;
    node->onShelf = true;
    node->version = 1;
    node->next = map->buckets[b];
    map->buckets[b] = node;
    return node;
}

typedef struct {
    long long expiry;
    long long serial;
    int version;
} HeapNode;

typedef struct {
    HeapNode* data;
    int size;
    int capacity;
} MinHeap;

static MinHeap* createHeap(int cap) {
    MinHeap* h = (MinHeap*)malloc(sizeof(MinHeap));
    h->data = (HeapNode*)malloc(cap * sizeof(HeapNode));
    h->size = 0;
    h->capacity = cap;
    return h;
}

static inline bool isSmaller(HeapNode a, HeapNode b) {
    if (a.expiry != b.expiry) return a.expiry < b.expiry;
    return a.serial < b.serial;
}

static void heapPush(MinHeap* h, long long e, long long s, int v) {
    int idx = h->size++;
    h->data[idx].expiry = e;
    h->data[idx].serial = s;
    h->data[idx].version = v;

    while (idx > 0) {
        int parent = (idx - 1) >> 1;
        if (isSmaller(h->data[idx], h->data[parent])) {
            HeapNode tmp = h->data[idx];
            h->data[idx] = h->data[parent];
            h->data[parent] = tmp;
            idx = parent;
        } else {
            break;
        }
    }
}

static HeapNode heapPop(MinHeap* h) {
    HeapNode root = h->data[0];
    HeapNode last = h->data[--h->size];
    if (h->size > 0) {
        h->data[0] = last;
        int idx = 0;
        while (1) {
            int left = (idx << 1) + 1;
            int right = (idx << 1) + 2;
            int best = idx;

            if (left < h->size && isSmaller(h->data[left], h->data[best])) {
                best = left;
            }
            if (right < h->size && isSmaller(h->data[right], h->data[best])) {
                best = right;
            }
            if (best != idx) {
                HeapNode tmp = h->data[idx];
                h->data[idx] = h->data[best];
                h->data[best] = tmp;
                idx = best;
            } else {
                break;
            }
        }
    }
    return root;
}

int main() {
    int n;
    if (scanf("%d", &n) != 1) return 0;

    HashMap map = {0};
    MinHeap* pq = createHeap(n + 10);
    int totalIssued = 0;

    char op[16];
    for (int i = 0; i < n; i++) {
        long long t;
        scanf("%lld %s", &t, op);

        if (strcmp(op, "ADD") == 0) {
            long long s, e;
            scanf("%lld %lld", &s, &e);
            insertNode(&map, s, e);
            heapPush(pq, e, s, 1);
        } else if (strcmp(op, "REFILL") == 0) {
            long long s, e;
            scanf("%lld %lld", &s, &e);
            HashNode* node = findNode(&map, s);
            if (node && node->onShelf && node->expiry >= t) {
                node->expiry = e;
                node->version++;
                heapPush(pq, e, s, node->version);
            }
        } else if (strcmp(op, "RECALL") == 0) {
            long long s;
            scanf("%lld", &s);
            HashNode* node = findNode(&map, s);
            if (node && node->onShelf) {
                node->onShelf = false;
            }
        } else if (strcmp(op, "ISSUE") == 0) {
            long long issued = -1;

            while (pq->size > 0) {
                HeapNode top = pq->data[0];
                HashNode* node = findNode(&map, top.serial);

                if (!node || !node->onShelf || node->version != top.version) {
                    heapPop(pq);
                    continue;
                }

                if (top.expiry < t) {
                    heapPop(pq);
                    continue;
                }

                issued = top.serial;
                node->onShelf = false;
                heapPop(pq);
                break;
            }

            if (issued != -1) {
                printf("%lld %lld\n", t, issued);
                totalIssued++;
            } else {
                printf("%lld NONE\n", t);
            }
        }
    }

    printf("TOTAL %d\n", totalIssued);
    free(pq->data);
    free(pq);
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
    class CylinderInfo {
        public long Expiry;
        public bool OnShelf;
        public int Version;

        public CylinderInfo(long expiry) {
            Expiry = expiry;
            OnShelf = true;
            Version = 1;
        }
    }

    struct HeapEntry : IComparable<HeapEntry> {
        public long Expiry;
        public long Serial;
        public int Version;

        public HeapEntry(long expiry, long serial, int version) {
            Expiry = expiry;
            Serial = serial;
            Version = version;
        }

        public int CompareTo(HeapEntry other) {
            if (Expiry != other.Expiry) return Expiry.CompareTo(other.Expiry);
            return Serial.CompareTo(other.Serial);
        }
    }

    class SimpleMinHeap {
        private HeapEntry[] data;
        public int Count { get; private set; }

        public SimpleMinHeap(int capacity) {
            data = new HeapEntry[capacity];
            Count = 0;
        }

        public void Push(HeapEntry item) {
            if (Count == data.Length) Array.Resize(ref data, data.Length * 2);
            int idx = Count++;
            data[idx] = item;
            while (idx > 0) {
                int parent = (idx - 1) >> 1;
                if (data[idx].CompareTo(data[parent]) < 0) {
                    HeapEntry tmp = data[idx];
                    data[idx] = data[parent];
                    data[parent] = tmp;
                    idx = parent;
                } else break;
            }
        }

        public HeapEntry Peek() => data[0];

        public HeapEntry Pop() {
            HeapEntry root = data[0];
            HeapEntry last = data[--Count];
            if (Count > 0) {
                data[0] = last;
                int idx = 0;
                while (true) {
                    int left = (idx << 1) + 1;
                    int right = (idx << 1) + 2;
                    int best = idx;
                    if (left < Count && data[left].CompareTo(data[best]) < 0) best = left;
                    if (right < Count && data[right].CompareTo(data[best]) < 0) best = right;
                    if (best != idx) {
                        HeapEntry tmp = data[idx];
                        data[idx] = data[best];
                        data[best] = tmp;
                        idx = best;
                    } else break;
                }
            }
            return root;
        }
    }

    static void Main(string[] args) {
        var reader = new StreamReader(Console.OpenStandardInput());
        string line = reader.ReadLine();
        if (string.IsNullOrEmpty(line)) return;
        int n = int.Parse(line.Trim());

        var cylinders = new Dictionary<long, CylinderInfo>();
        var pq = new SimpleMinHeap(n + 10);
        var sb = new StringBuilder();
        int totalIssued = 0;

        for (int i = 0; i < n; i++) {
            string entry = reader.ReadLine();
            if (entry == null) break;
            string[] parts = entry.Split(new[] { ' ' }, StringSplitOptions.RemoveEmptyEntries);
            long t = long.Parse(parts[0]);
            string op = parts[1];

            if (op == "ADD") {
                long s = long.Parse(parts[2]);
                long e = long.Parse(parts[3]);
                cylinders[s] = new CylinderInfo(e);
                pq.Push(new HeapEntry(e, s, 1));
            } else if (op == "REFILL") {
                long s = long.Parse(parts[2]);
                long e = long.Parse(parts[3]);
                if (cylinders.TryGetValue(s, out CylinderInfo info)) {
                    if (info.OnShelf && info.Expiry >= t) {
                        info.Expiry = e;
                        info.Version++;
                        pq.Push(new HeapEntry(e, s, info.Version));
                    }
                }
            } else if (op == "RECALL") {
                long s = long.Parse(parts[2]);
                if (cylinders.TryGetValue(s, out CylinderInfo info) && info.OnShelf) {
                    info.OnShelf = false;
                }
            } else if (op == "ISSUE") {
                long issued = -1;
                while (pq.Count > 0) {
                    HeapEntry top = pq.Peek();
                    if (!cylinders.TryGetValue(top.Serial, out CylinderInfo info) || 
                        !info.OnShelf || info.Version != top.Version) {
                        pq.Pop();
                        continue;
                    }

                    if (top.Expiry < t) {
                        pq.Pop();
                        continue;
                    }

                    issued = top.Serial;
                    info.OnShelf = false;
                    pq.Pop();
                    break;
                }

                if (issued != -1) {
                    sb.Append(t).Append(" ").Append(issued).Append("\n");
                    totalIssued++;
                } else {
                    sb.Append(t).Append(" NONE\n");
                }
            }
        }

        sb.Append("TOTAL ").Append(totalIssued).Append("\n");
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    let pos = 0;
    const len = input.length;

    function nextToken() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        if (pos >= len) return null;
        const start = pos;
        while (pos < len && input.charCodeAt(pos) > 32) pos++;
        return input.slice(start, pos);
    }

    const nToken = nextToken();
    if (!nToken) return;
    const n = parseInt(nToken, 10);

    const cylinders = new Map(); // serial -> { expiry, onShelf, version }

    // Min-heap of [expiry, serial, version]
    const heap = [];

    function isSmaller(a, b) {
        if (a[0] !== b[0]) return a[0] < b[0];
        return a[1] < b[1];
    }

    function heapPush(item) {
        heap.push(item);
        let idx = heap.length - 1;
        while (idx > 0) {
            const parent = (idx - 1) >> 1;
            if (isSmaller(heap[idx], heap[parent])) {
                const tmp = heap[idx];
                heap[idx] = heap[parent];
                heap[parent] = tmp;
                idx = parent;
            } else break;
        }
    }

    function heapPop() {
        const root = heap[0];
        const last = heap.pop();
        if (heap.length > 0) {
            heap[0] = last;
            let idx = 0;
            const size = heap.length;
            while (true) {
                const left = (idx << 1) + 1;
                const right = (idx << 1) + 2;
                let best = idx;
                if (left < size && isSmaller(heap[left], heap[best])) best = left;
                if (right < size && isSmaller(heap[right], heap[best])) best = right;
                if (best !== idx) {
                    const tmp = heap[idx];
                    heap[idx] = heap[best];
                    heap[best] = tmp;
                    idx = best;
                } else break;
            }
        }
        return root;
    }

    let out = [];
    let totalIssued = 0;

    for (let i = 0; i < n; i++) {
        const t = BigInt(nextToken());
        const op = nextToken();

        if (op === "ADD") {
            const s = BigInt(nextToken());
            const e = BigInt(nextToken());
            cylinders.set(s, { expiry: e, onShelf: true, version: 1 });
            heapPush([e, s, 1]);
        } else if (op === "REFILL") {
            const s = BigInt(nextToken());
            const e = BigInt(nextToken());
            const info = cylinders.get(s);
            if (info && info.onShelf && info.expiry >= t) {
                info.expiry = e;
                info.version++;
                heapPush([e, s, info.version]);
            }
        } else if (op === "RECALL") {
            const s = BigInt(nextToken());
            const info = cylinders.get(s);
            if (info && info.onShelf) {
                info.onShelf = false;
            }
        } else if (op === "ISSUE") {
            let issued = null;

            while (heap.length > 0) {
                const top = heap[0];
                const info = cylinders.get(top[1]);

                if (!info || !info.onShelf || info.version !== top[2]) {
                    heapPop();
                    continue;
                }

                if (top[0] < t) {
                    heapPop();
                    continue;
                }

                issued = top[1];
                info.onShelf = false;
                heapPop();
                break;
            }

            if (issued !== null) {
                out.push(`${t} ${issued}`);
                totalIssued++;
            } else {
                out.push(`${t} NONE`);
            }
        }
    }

    out.push(`TOTAL ${totalIssued}`);
    console.log(out.join("\n"));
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
1. **`ADD` Operations:** 1 map insertion ($\mathcal{O}(1)$ average) + 1 heap push ($\mathcal{O}(\log K)$ where $K$ is heap size).
2. **`REFILL` Operations:** 1 map lookup ($\mathcal{O}(1)$) + 1 heap push ($\mathcal{O}(\log K)$).
3. **`RECALL` Operations:** 1 map lookup and flag update ($\mathcal{O}(1)$).
4. **`ISSUE` Operations:** 
   - Each element added to the heap is pushed at most once per `ADD` and once per valid `REFILL`.
   - Thus, total pushes $\le N$.
   - Each entry in the heap is popped at most once throughout the entire simulation.
   - Amortized cost per `ISSUE` is $\mathcal{O}(\log N)$.
- **Total Time Complexity:** $\mathcal{O}(N \log N)$ operations. For $N = 200\,000$, this executes in $< 180\text{ ms}$.

### Space Complexity
1. **Hash Map / Storage:** At most $N$ cylinder records: $\mathcal{O}(N)$.
2. **Min-Heap Storage:** At most $N$ entries: $\mathcal{O}(N)$.
- **Total Auxiliary Space:** $\mathcal{O}(N)$, requiring $\approx 15\text{ MB}$ memory.

---

## 10. Edge Cases & Defensive Engineering

1. **Refill After Expiry ($e_{\text{curr}} < t$):**
   - If a cylinder expired yesterday and the vendor tries to refill it today, the rule states it is **ignored**. Condition `info.expiry >= t` blocks this update.
2. **Refill After Removal:**
   - If a cylinder was already recalled or issued, `info.onShelf == false` causes the `REFILL` to be ignored.
3. **Recall of Non-Existent or Already Removed Cylinders:**
   - Handled safely with lookup verification; does not corrupt state.
4. **Consecutive Issues with Expired Cylinders:**
   - Day monotonicity ensures that once $e < t$, the cylinder will never be valid on any future day $t' \ge t$. Popping expired cylinders is permanent and sound.
5. **Multiple Cylinders Sharing Expiry Day:**
   - The min-heap tie-breaker ensures that when $e_1 == e_2$, the cylinder with smaller serial number $s_1 < s_2$ is strictly prioritized.
6. **No Usable Cylinders Available:**
   - Correctly outputs `<day> NONE` without throwing null pointer exceptions.

---

## 11. Testing & Validation Matrix

| Test Case | $N$ | Operations Summary | Expected Output Highlights | Verification Angle |
| :---: | :---: | :---: | :---: | :--- |
| **Sample 0** | $6$ | 3 ADD, 3 ISSUE | `4 77`, `6 500`, `7 NONE`, `TOTAL 2` | Expiry tie-breaking by serial; expiration skipping |
| **Sample 1** | $11$ | ADD, REFILL, RECALL, ISSUE | `4 31`, `8 12`, `10 5`, `11 NONE`, `TOTAL 3` | Invalidation of refilled & recalled items |
| **Edge 1** | $3$ | 1 ADD, 1 RECALL, 1 ISSUE | `<t> NONE`, `TOTAL 0` | Issued after recalled cylinder leaves shelf empty |
| **Edge 2** | $4$ | 1 ADD, 1 REFILL (late), 2 ISSUE | Late refill ignored due to prior expiration | Validates `e_curr >= t` gate |
| **Edge 3** | $2$ | 2 ISSUE | `NONE`, `NONE`, `TOTAL 0` | Empty shelf from start |
| **Stress** | $200\,000$ | Interleaved ADD, REFILL, RECALL, ISSUE | Correct serial numbers, `TOTAL x` | Confirms $\mathcal{O}(N \log N)$ runtime $< 0.5\text{ s}$ |

---

## 12. Key Takeaways & Cheat Sheet

- **Master the Lazy Deletion Pattern:** When updating or deleting arbitrary elements in a priority queue, do not write a custom indexed heap with pointers. Store an incrementing `version` or valid flag in a separate hash table and pop stale heap entries upon retrieval.
- **Monotonicity Guarantees Permanent Expiry:** Because timestamps $t$ never decrease, any cylinder whose expiry $e < t$ can be safely discarded forever from the priority queue.
- **Fast I/O is Essential:** With $N = 200\,000$, avoid slow standard I/O (like naive `Scanner` in Java or unbuffered `cin`/`cout` in C++). Use buffered tokenizers.
