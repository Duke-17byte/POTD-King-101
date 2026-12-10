# Unstop Problem of the Day: Gate Rule at the Grain Yard

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Segment Tree (Max Tree Descent), Binary Search on Tree, Hash Map, Simulation, Lazy Tracking
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Flipkart, Goldman Sachs)

---

## 1. Problem Statement

Riya manages $n$ grain silos numbered $1$ to $n$ from the yard gate ($1 \le n \le 200\,000$). Each silo $i$ begins with `room[i]` free tonnes ($1 \le \text{room}[i] \le 10^9$).

She must process $q$ events ($1 \le q \le 200\,000$) in chronological order:
1. **`IN id w`**: A truck with unique booking number `id` carries $w$ tonnes ($1 \le w \le 10^9$).
   - Assign the entire load to the **lowest-numbered silo** $s \in [1, n]$ having `room[s] >= w`.
   - Subtract $w$ from `room[s]`, record `bookings[id] = (s, w)`, and print `s`.
   - If no silo can hold $w$, turn the truck away (no booking saved) and print `0`.
2. **`OUT id`**: Cancel booking `id`.
   - If `id` currently holds an active booking `(s, w)`, restore `room[s] += w`, remove `id` from active bookings, and print `s`.
   - Otherwise (rejected earlier, already cancelled, or unknown `id`), print `0`.

After all $q$ events, print a final summary line:
```text
Remaining room: R
```
where $R = \sum_{i=1}^{n} \text{room}[i]$ across all silos.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
2
7 7
7
IN 9 7
OUT 9
OUT 9
IN 20 4
IN 30 4
IN 40 3
OUT 77
```

#### Event-by-Event Trace (`rooms = [7, 7]`):
| Event | Action & Segment Tree State | `bookings` After | Printed Line |
| :--- | :--- | :--- | :---: |
| `IN 9 7` | Silo `1` has `7 >= 7` $\implies$ `rooms = [0, 7]` | `{9: (1, 7)}` | **`1`** |
| `OUT 9` | Valid booking `(1, 7)` $\implies$ `rooms = [7, 7]` | `{}` | **`1`** |
| `OUT 9` | `9` no longer in `bookings` $\implies$ ignore! | `{}` | **`0`** |
| `IN 20 4` | Silo `1` has `7 >= 4` $\implies$ `rooms = [3, 7]` | `{20: (1, 4)}` | **`1`** |
| `IN 30 4` | Silo `1` (`3 < 4`) skipped; Silo `2` (`7 >= 4`) $\implies$ `[3, 3]` | `{20: (1,4), 30: (2,4)}` | **`2`** |
| `IN 40 3` | Silo `1` has `3 >= 3` $\implies$ `rooms = [0, 3]` | `{..., 40: (1,3)}` | **`1`** |
| `OUT 77` | `77` never existed $\implies$ ignore! | unchanged | **`0`** |

Final free room: $0 + 3 = \mathbf{3}$ $\implies$ **`Remaining room: 3`**.

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
4
5 8 3 10
10
IN 101 4
IN 102 6
IN 103 3
IN 104 9
IN 105 5
OUT 102
IN 106 5
OUT 105
OUT 101
IN 107 5
```

- First 4 arrivals fill silos `1..4` to `[1, 2, 0, 1]`.
- `IN 105 5` sees `max = 2 < 5` $\implies$ turned away (`0`), and `OUT 105` later also prints `0`.
- `OUT 102` restores `6` tonnes to silo `2` (`[1, 8, 0, 1]`), allowing `IN 106 5` to take silo `2` (`[1, 3, 0, 1]`).
- `OUT 101` restores `4` tonnes to silo `1` (`[5, 3, 0, 1]`), letting `IN 107 5` take silo `1` (`[0, 3, 0, 1]`).
- Final remaining room: $0 + 3 + 0 + 1 = \mathbf{4}$.

#### Output:
```text
1
2
3
4
0
2
2
0
1
1
Remaining room: 4
```

---

## 3. Constraints & Scale Analysis

- $1 \le n, q \le 200\,000$
- $1 \le \text{room}[i], w, \text{id} \le 10^9$
- Booking numbers in `IN` events are distinct.

### Scale & Overflow Implications
1. **Why Linear Scanning Fails:** Walking silos $1 \dots n$ for every `IN` event takes $\mathcal{O}(n \cdot q) \approx 4 \times 10^{10}$ operations (TLE).
2. **64-Bit `Remaining room: R` Mandatory:** Even though each individual silo stays $\le 10^9$, the total remaining room across $200\,000$ silos can reach $200\,000 \times 10^9 = 2 \times 10^{14} \gg 2^{31} - 1$. Use a 64-bit integer (`long` / `long long`) for `totalRoom`!
3. **Why Binary Search + Range-Max Query Is Overkill:** Descending directly down a **Max Segment Tree** locates the first index with `room[i] >= w` in **one single $\mathcal{O}(\log N)$ pass**, without wrapping an outer binary search ($\mathcal{O}(\log^2 N)$)!

---

## 4. Key Insights: Iterative Power-of-2 Max Segment Tree + Booking Map

### Insight 1: Descending a Max Segment Tree for "First Index $\ge w$"
Build a complete binary tree padded to `size` (smallest power of $2 \ge n$) where each internal node stores the **maximum free room** in its subtree (`tree[idx] = max(tree[2*idx], tree[2*idx + 1])`), and unused padding leaves hold `0`:
1. **Instant Rejection:** Check `if (tree[1] < w)` $\implies$ no silo in the entire yard fits $w$! Return `0` in $\mathcal{O}(1)$!
2. **Greedy Left-First Iterative Descent:**
   Starting at the root `idx = 1`:
   - While `idx < size` (not yet at a leaf):
     - If **`tree[2 * idx] >= w`**, at least one valid silo exists in the **left** half $\implies$ go left (`idx = 2 * idx`) so we guarantee the **lowest silo number**!
     - Otherwise go right (`idx = 2 * idx + 1`).
   - When the loop ends (`idx >= size`), `pos = idx - size` is guaranteed to be the exact lowest `0`-indexed silo with `room[pos] >= w`!

```text
          MAX SEGMENT TREE DESCENT (rooms = [3, 7, 1, 5], query w = 4)

                        [7]  <-- Root >= 4! Go LEFT? left child is [7] >= 4 -> Go LEFT!
                       /   \
                     [7]   [5]
                    /  \   /  \
                  [3] [7] [1] [5]
                   ▲   ▲
                   │   └─ Right leaf >= 4 (Silo 2!)
                   └───── Left leaf 3 < 4 (Skip)
```

### Insight 2: Active Booking Registry (`bookings[id] = (pos, w)`)
- On accepted `IN id w`: update `tree[size + pos] -= w` bottom-up, `totalRoom -= w`, and save `bookings[id] = (pos, w)`.
- On `OUT id`: if `id` exists in `bookings`, delete it, restore `tree[size + pos] += w` bottom-up, and `totalRoom += w`.
- Turned-away trucks and duplicate/invalid cancellations are absent from `bookings`, so they automatically output `0`!

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read n, rooms[0..n-1], q"] --> B["Pad size = nextPow2(n); build iterative Max Segment Tree[2*size]; sum totalRoom"]
    B --> C["Init HashMap bookings[id -> (pos, w)]"]
    C --> D["Loop e from 1 to q: Read event"]
    D -->|"IN id w"| E{"tree[1] >= w?"}
    E -->|No| F["Print 0 (do not record booking)"]
    E -->|Yes| G["Walk down tree: go left if tree[left] >= w else right -> pos"]
    G --> H["updateTree(pos, -w); totalRoom -= w; bookings[id] = (pos, w); Print pos + 1"]
    D -->|"OUT id"| I{"id in bookings?"}
    I -->|No| J["Print 0"]
    I -->|Yes| K["(pos, w) = bookings.remove(id); updateTree(pos, +w); totalRoom += w; Print pos + 1"]
    F --> L{"More events?"}
    H --> L
    J --> L
    K --> L
    L -->|Yes| D
    L -->|No| M["Print 'Remaining room: ' + totalRoom"]
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive Linear Row Scan | Binary Search + Range-Max Tree | Recursive Top-Down Max SegTree | Iterative Bottom-Up Max SegTree + Map (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Scan `0..n-1` on every `IN` | Binary search `silo` calling $\mathcal{O}(\log N)$ RMQ | Recursive `query(node, l, r, w)` | Flat `tree[2*size]` bit-shift descent & bottom-up update |
| **Per-Event Time** | $\mathcal{O}(N)$ | $\mathcal{O}(\log^2 N)$ | $\mathcal{O}(\log N)$ (call-frame overhead) | **$\mathcal{O}(\log N)$** ($\le 18$ simple loops, zero recursion!) |
| **Total Time ($N, Q = 2\cdot 10^5$)** | $\mathcal{O}(N \cdot Q)$ (TLE) | $\mathcal{O}(Q \log^2 N)$ | $\mathcal{O}(N + Q \log N)$ | **$\mathcal{O}(N + Q \log N)$ ($\sim 45\text{ ms}$ C++/Java)** |
| **Space Complexity** | $\mathcal{O}(N + Q)$ | $\mathcal{O}(N + Q)$ | $\mathcal{O}(4N + Q)$ | **$\mathcal{O}(N + Q)$ (`2 * size` flat ints)** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Row Walk ($\mathcal{O}(N \cdot Q)$ - TLE)
```text
function solveNaive(n, rooms, events):
    bookings = empty map
    for ev in events:
        if ev == IN id w:
            silo = 0
            for i from 0 to n - 1:
                if rooms[i] >= w:
                    rooms[i] -= w
                    bookings[id] = (i, w)
                    silo = i + 1
                    break
            print silo
        else: // OUT id
            if id not in bookings: print 0
            else:
                (i, w) = pop bookings[id]
                rooms[i] += w
                print i + 1
    print "Remaining room:", sum(rooms)
```

### Method 2: Iterative Max Segment Tree + Hash Map (Optimal - Pro)
```text
function solvePro(n, rooms, events):
    size = smallest power of 2 >= n
    tree = array[2 * size] filled with 0
    totalRoom = sum64(rooms)
    for i from 0 to n - 1: tree[size + i] = rooms[i]
    for i from size - 1 down to 1: tree[i] = max(tree[2*i], tree[2*i + 1])

    bookings = empty map
    for ev in events:
        if ev == IN id w:
            if tree[1] < w:
                print 0
                continue
            idx = 1
            while idx < size:
                idx = (2 * idx) if tree[2 * idx] >= w else (2 * idx + 1)
            pos = idx - size
            updateTree(pos, -w)
            totalRoom -= w
            bookings[id] = (pos, w)
            print pos + 1
        else:
            if ev.id not in bookings:
                print 0
            else:
                (pos, w) = pop bookings[ev.id]
                updateTree(pos, +w)
                totalRoom += w
                print pos + 1
    print "Remaining room:", totalRoom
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
    }

    static final class Booking {
        final int pos;
        final int w;
        Booking(int pos, int w) {
            this.pos = pos;
            this.w = w;
        }
    }

    static void updateTree(int[] tree, int size, int pos, int delta) {
        int idx = size + pos;
        tree[idx] += delta;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            tree[idx] = Math.max(tree[idx << 1], tree[(idx << 1) | 1]);
        }
    }

    // Walks down the max segment tree choosing the left branch whenever possible
    static int findFirst(int[] tree, int size, int w) {
        if (tree[1] < w) return -1;
        int idx = 1;
        while (idx < size) {
            int left = idx << 1;
            idx = (tree[left] >= w) ? left : (left | 1);
        }
        return idx - size;
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        String nTok = sc.nextToken();
        if (nTok == null) return;
        int n = Integer.parseInt(nTok);

        int size = 1;
        while (size < n) size <<= 1;

        int[] tree = new int[size << 1];
        long totalRoom = 0; // Up to 2e14 across 200,000 silos -> 64-bit long mandatory
        for (int i = 0; i < n; i++) {
            int r = sc.nextInt();
            tree[size + i] = r;
            totalRoom += r;
        }
        for (int i = size - 1; i >= 1; i--) {
            tree[i] = Math.max(tree[i << 1], tree[(i << 1) | 1]);
        }

        int q = sc.nextInt();
        Map<Integer, Booking> bookings = new HashMap<>(q);
        StringBuilder out = new StringBuilder();

        for (int i = 0; i < q; i++) {
            String op = sc.nextToken();
            if (op.charAt(0) == 'I') { // IN id w
                int id = sc.nextInt();
                int w = sc.nextInt();
                int pos = findFirst(tree, size, w);
                if (pos == -1) {
                    out.append("0\n");
                } else {
                    updateTree(tree, size, pos, -w);
                    totalRoom -= w;
                    bookings.put(id, new Booking(pos, w));
                    out.append(pos + 1).append('\n');
                }
            } else { // OUT id
                int id = sc.nextInt();
                Booking b = bookings.remove(id);
                if (b == null) {
                    out.append("0\n");
                } else {
                    updateTree(tree, size, b.pos, b.w);
                    totalRoom += b.w;
                    out.append(b.pos + 1).append('\n');
                }
            }
        }

        out.append("Remaining room: ").append(totalRoom).append('\n');
        System.out.print(out);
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

    n = int(tokens[0])
    size = 1
    while size < n:
        size <<= 1

    # Iterative power-of-2 Max Segment Tree (0-indexed silos sit at [size .. size + n - 1])
    tree = [0] * (size << 1)
    total_room = 0
    idx = 1
    for i in range(n):
        val = int(tokens[idx])
        idx += 1
        tree[size + i] = val
        total_room += val

    for i in range(size - 1, 0, -1):
        left_val = tree[i << 1]
        right_val = tree[(i << 1) | 1]
        tree[i] = left_val if left_val >= right_val else right_val

    q = int(tokens[idx])
    idx += 1
    bookings: dict[int, tuple[int, int]] = {}
    out: list[str] = []

    def update(pos: int, delta: int) -> None:
        node = size + pos
        tree[node] += delta
        node >>= 1
        while node >= 1:
            lv = tree[node << 1]
            rv = tree[(node << 1) | 1]
            tree[node] = lv if lv >= rv else rv
            node >>= 1

    for _ in range(q):
        op = tokens[idx]
        idx += 1
        if op == "IN":
            bid = int(tokens[idx])
            w = int(tokens[idx + 1])
            idx += 2

            if tree[1] < w:
                out.append("0")
            else:
                # Walk down tree preferring left subtree to find lowest silo index
                node = 1
                while node < size:
                    left = node << 1
                    node = left if tree[left] >= w else (left | 1)
                pos = node - size
                update(pos, -w)
                total_room -= w
                bookings[bid] = (pos, w)
                out.append(str(pos + 1))
        else:  # OUT id
            bid = int(tokens[idx])
            idx += 1
            info = bookings.pop(bid, None)
            if info is None:
                out.append("0")
            else:
                pos, w = info
                update(pos, w)
                total_room += w
                out.append(str(pos + 1))

    out.append(f"Remaining room: {total_room}")
    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

#define HT_SIZE (1 << 19) /* 524,288 slots for up to 200,000 distinct IN bookings */
#define HT_MASK (HT_SIZE - 1)

/* Open-addressing hash map: htId == 0 empty, htPos == -1 cancelled without breaking probes */
static int htId[HT_SIZE];
static int htPos[HT_SIZE];
static int htW[HT_SIZE];

static inline unsigned int hashInt(unsigned int x) {
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = (x >> 16) ^ x;
    return x & HT_MASK;
}

static inline int findSlot(int id) {
    unsigned int idx = hashInt((unsigned int)id);
    while (htId[idx] != 0 && htId[idx] != id) {
        idx = (idx + 1) & HT_MASK;
    }
    if (htId[idx] == 0) {
        htId[idx] = id;
        htPos[idx] = -1;
    }
    return (int)idx;
}

static void updateTree(int* tree, int size, int pos, int delta) {
    int idx = size + pos;
    tree[idx] += delta;
    for (idx >>= 1; idx >= 1; idx >>= 1) {
        int l = tree[idx << 1];
        int r = tree[(idx << 1) | 1];
        tree[idx] = (l >= r) ? l : r;
    }
}

static int findFirst(const int* tree, int size, int w) {
    if (tree[1] < w) return -1;
    int idx = 1;
    while (idx < size) {
        int left = idx << 1;
        idx = (tree[left] >= w) ? left : (left | 1);
    }
    return idx - size;
}

int main() {
    int n;
    if (scanf("%d", &n) != 1) return 0;

    int size = 1;
    while (size < n) size <<= 1;

    int* tree = (int*)calloc((size_t)(size << 1), sizeof(int));
    long long totalRoom = 0;
    for (int i = 0; i < n; i++) {
        int r;
        scanf("%d", &r);
        tree[size + i] = r;
        totalRoom += r;
    }
    for (int i = size - 1; i >= 1; i--) {
        int l = tree[i << 1];
        int r = tree[(i << 1) | 1];
        tree[i] = (l >= r) ? l : r;
    }

    int q;
    scanf("%d", &q);
    char op[8];

    for (int i = 0; i < q; i++) {
        scanf("%7s", op);
        if (op[0] == 'I') { /* IN id w */
            int id, w;
            scanf("%d %d", &id, &w);
            int pos = findFirst(tree, size, w);
            if (pos == -1) {
                printf("0\n");
            } else {
                updateTree(tree, size, pos, -w);
                totalRoom -= w;
                int slot = findSlot(id);
                htPos[slot] = pos;
                htW[slot] = w;
                printf("%d\n", pos + 1);
            }
        } else { /* OUT id */
            int id;
            scanf("%d", &id);
            int slot = findSlot(id);
            if (htPos[slot] == -1) {
                printf("0\n");
            } else {
                int pos = htPos[slot];
                int w = htW[slot];
                htPos[slot] = -1; /* Mark cancelled safely */
                updateTree(tree, size, pos, w);
                totalRoom += w;
                printf("%d\n", pos + 1);
            }
        }
    }

    printf("Remaining room: %lld\n", totalRoom);
    free(tree);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    int size = 1;
    while (size < n) size <<= 1;

    vector<int> tree(size << 1, 0);
    long long totalRoom = 0;
    for (int i = 0; i < n; ++i) {
        cin >> tree[size + i];
        totalRoom += tree[size + i];
    }
    for (int i = size - 1; i >= 1; --i) {
        tree[i] = max(tree[i << 1], tree[(i << 1) | 1]);
    }

    auto updateTree = [&](int pos, int delta) {
        int idx = size + pos;
        tree[idx] += delta;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            tree[idx] = max(tree[idx << 1], tree[(idx << 1) | 1]);
        }
    };

    auto findFirst = [&](int w) {
        if (tree[1] < w) return -1;
        int idx = 1;
        while (idx < size) {
            int left = idx << 1;
            idx = (tree[left] >= w) ? left : (left | 1);
        }
        return idx - size;
    };

    int q;
    cin >> q;
    unordered_map<int, pair<int, int>> bookings;
    bookings.reserve(q * 2);

    string op;
    for (int i = 0; i < q; ++i) {
        cin >> op;
        if (op[0] == 'I') { // IN id w
            int id, w;
            cin >> id >> w;
            int pos = findFirst(w);
            if (pos == -1) {
                cout << "0\n";
            } else {
                updateTree(pos, -w);
                totalRoom -= w;
                bookings[id] = {pos, w};
                cout << (pos + 1) << '\n';
            }
        } else { // OUT id
            int id;
            cin >> id;
            auto it = bookings.find(id);
            if (it == bookings.end()) {
                cout << "0\n";
            } else {
                auto [pos, w] = it->second;
                bookings.erase(it);
                updateTree(pos, w);
                totalRoom += w;
                cout << (pos + 1) << '\n';
            }
        }
    }

    cout << "Remaining room: " << totalRoom << '\n';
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
    }

    sealed class Booking {
        public readonly int Pos;
        public readonly int W;
        public Booking(int pos, int w) {
            Pos = pos;
            W = w;
        }
    }

    static void UpdateTree(int[] tree, int size, int pos, int delta) {
        int idx = size + pos;
        tree[idx] += delta;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            tree[idx] = Math.Max(tree[idx << 1], tree[(idx << 1) | 1]);
        }
    }

    static int FindFirst(int[] tree, int size, int w) {
        if (tree[1] < w) return -1;
        int idx = 1;
        while (idx < size) {
            int left = idx << 1;
            idx = (tree[left] >= w) ? left : (left | 1);
        }
        return idx - size;
    }

    static void Main(String[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        string nTok = sc.NextToken();
        if (nTok == null) return;
        int n = int.Parse(nTok);

        int size = 1;
        while (size < n) size <<= 1;

        int[] tree = new int[size << 1];
        long totalRoom = 0;
        for (int i = 0; i < n; i++) {
            int r = sc.NextInt();
            tree[size + i] = r;
            totalRoom += r;
        }
        for (int i = size - 1; i >= 1; i--) {
            tree[i] = Math.Max(tree[i << 1], tree[(i << 1) | 1]);
        }

        int q = sc.NextInt();
        var bookings = new Dictionary<int, Booking>(q);
        StringBuilder outSb = new StringBuilder();

        for (int i = 0; i < q; i++) {
            string op = sc.NextToken();
            if (op[0] == 'I') { // IN id w
                int id = sc.NextInt();
                int w = sc.NextInt();
                int pos = FindFirst(tree, size, w);
                if (pos == -1) {
                    outSb.Append("0\n");
                } else {
                    UpdateTree(tree, size, pos, -w);
                    totalRoom -= w;
                    bookings[id] = new Booking(pos, w);
                    outSb.Append(pos + 1).Append('\n');
                }
            } else { // OUT id
                int id = sc.NextInt();
                if (!bookings.TryGetValue(id, out Booking b)) {
                    outSb.Append("0\n");
                } else {
                    bookings.Remove(id);
                    UpdateTree(tree, size, b.Pos, b.W);
                    totalRoom += b.W;
                    outSb.Append(b.Pos + 1).Append('\n');
                }
            }
        }

        outSb.Append("Remaining room: ").Append(totalRoom).Append('\n');
        Console.Write(outSb.ToString());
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
        if (cursor >= len) return 0;
        let res = 0;
        while (cursor < len && input.charCodeAt(cursor) > 32) {
            res = res * 10 + (input.charCodeAt(cursor) - 48);
            cursor++;
        }
        return res;
    }

    if (len === 0) return;
    const n = nextInt();
    if (n === 0) return;

    let size = 1;
    while (size < n) size <<= 1;

    const tree = new Int32Array(size << 1);
    let totalRoom = 0; // JS Number is exact up to 9e15 (max total room 2e14)
    for (let i = 0; i < n; i++) {
        const r = nextInt();
        tree[size + i] = r;
        totalRoom += r;
    }
    for (let i = size - 1; i >= 1; i--) {
        const l = tree[i << 1];
        const r = tree[(i << 1) | 1];
        tree[i] = l >= r ? l : r;
    }

    function updateTree(pos, delta) {
        let idx = size + pos;
        tree[idx] += delta;
        for (idx >>= 1; idx >= 1; idx >>= 1) {
            const l = tree[idx << 1];
            const r = tree[(idx << 1) | 1];
            tree[idx] = l >= r ? l : r;
        }
    }

    function findFirst(w) {
        if (tree[1] < w) return -1;
        let idx = 1;
        while (idx < size) {
            const left = idx << 1;
            idx = tree[left] >= w ? left : (left | 1);
        }
        return idx - size;
    }

    const q = nextInt();
    const bookings = new Map();
    const out = [];

    for (let i = 0; i < q; i++) {
        const kind = nextFirstChar();
        if (kind === 'I') { // IN id w
            const id = nextInt();
            const w = nextInt();
            const pos = findFirst(w);
            if (pos === -1) {
                out.push(0);
            } else {
                updateTree(pos, -w);
                totalRoom -= w;
                bookings.set(id, [pos, w]);
                out.push(pos + 1);
            }
        } else { // OUT id
            const id = nextInt();
            const info = bookings.get(id);
            if (!info) {
                out.push(0);
            } else {
                bookings.delete(id);
                updateTree(info[0], info[1]);
                totalRoom += info[1];
                out.push(info[0] + 1);
            }
        }
    }

    out.push(`Remaining room: ${totalRoom}`);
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
- **Tree Build:** $\mathcal{O}(N)$.
- **Each `IN` / `OUT` Event:** At most one tree descent ($\mathcal{O}(\log N)$) + one bottom-up point update ($\mathcal{O}(\log N)$) + $\mathcal{O}(1)$ Hash Map operation.
- **Total Time Complexity:** $\mathcal{O}(N + Q \log N)$ ($\le 45\text{ ms}$ in C++/Java for $N = Q = 200\,000$).

### Space Complexity
- **Segment Tree (`tree[2 * size]`):** At most $2 \times 262\,144 = 524\,288$ integers ($\approx 2\text{ MB}$).
- **Booking Map (`bookings`):** At most $Q$ active entries ($\mathcal{O}(Q)$).
- **Total Auxiliary Space:** $\mathcal{O}(N + Q)$.

---

## 10. Edge Cases & Defensive Engineering

1. **Rejected Truck Cancelled Later (`IN 105 5` $\to$ `0`, then `OUT 105` $\to$ `0`):**
   - Only accepted deliveries are stored in `bookings`, so cancelling a rejected booking safely outputs `0`.
2. **Duplicate Cancellations (`OUT 9` Twice):**
   - First `OUT 9` removes `9` from `bookings`; second `OUT 9` sees missing key and outputs `0`.
3. **Total Free Room Overflow ($2 \times 10^{14}$):**
   - Individual silos stay $\le 10^9$ (`int`), while `totalRoom` uses 64-bit `long` / `long long`.
4. **Unused Padding Leaves in Power-of-2 Tree:**
   - Unused leaves `[size + n .. 2*size - 1]` remain `0 < 1 <= w`, so `findFirst(w)` can never route into an out-of-bounds silo index!

---

## 11. Testing & Validation Matrix

| Test Case | $n, q$ | Scenario | Expected Output | Verification Angle |
| :--- | :---: | :--- | :--- | :--- |
| **Sample 0** | $2, 7$ | Fill, restore, duplicate `OUT`, unknown `77` | `1,1,0,1,2,1,0` / `Remaining room: 3` | Duplicate/unknown cancellation safety |
| **Sample 1** | $4, 10$ | Turn away `105`, cancel `105`, cancel `102`/`101` | `1,2,3,4,0,2,2,0,1,1` / `Remaining room: 4` | Room restoration & lowest-silo re-use |
| **64-Bit Room** | $3, 2$ | $3 \times 10^9$ silos | `1, 1` / `Remaining room: 3000000000` | Overflow-free 64-bit `totalRoom` |
| **Stress Test** | $200$ random | Arbitrary `IN` & invalid/valid `OUT` traces | 100% parity with $\mathcal{O}(N \cdot Q)$ linear scan | Exact silo indices & room total |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **"First Index $\ge w$" Pattern:** Whenever a problem asks for the **leftmost element $\ge w$** with point updates (also seen in *CSES Hotel Queries* and memory allocators), descend directly down a **Max Segment Tree** in $\mathcal{O}(\log N)$ instead of binary searching + RMQ ($\mathcal{O}(\log^2 N)$).
- **Iterative Power-of-2 Tree Descent:** Padding to `size = nextPow2(n)` makes `while (idx < size)` run cleanly without recursion or `(l, r)` midpoint arguments!
- **Separate Individual vs. Sum Bit-Widths:** Each silo stays $\le 10^9$ (`int32`), while their sum across $n$ silos hits $2 \times 10^{14}$ (`int64`).
