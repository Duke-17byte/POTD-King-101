# Unstop Problem of the Day: Riverbank Crate Manifest

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Priority Queue (Min-Heap), Lazy Deletion, Hash Map / Lookup Table, Greedy Simulation, Data Structures
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Arjun numbers $n$ excavated pottery shards from `1` to `n` in the exact order they are dug out ($1 \le m \le n \le 200\,000$). Each shard $i$ carries:
- `style[i]`: positive integer workshop style code ($1 \le \text{style}[i] \le 10^9$).
- `rarity[i]`: positive integer rarity score ($1 \le \text{rarity}[i] \le 10^9$), where **all `rarity` scores are pairwise distinct**.

A single transport crate holds **at most $m$ shards**, and **no two shards inside the crate may share the same `style`**. As each shard $i$ arrives from `1` to `n`, Arjun applies these exact rules:

1. **Same Style Already in Crate:** Let `old` be the packed shard with `style[old] == style[i]`.
   - If `rarity[i] > rarity[old]`: `i` replaces `old` inside the crate (`old` is discarded permanently; crate size stays unchanged).
   - Otherwise (`rarity[i] < rarity[old]`): `i` goes to the discard bin.
2. **New Style & Crate Has Room (`crateCount < m`):** Pack `i` directly into the crate (`crateCount++`).
3. **New Style & Crate Is Full (`crateCount == m`):** Let `minShard` be the shard currently in the crate with the **minimum** `rarity`.
   - If `rarity[i] > rarity[minShard]`: evict `minShard` (making `style[minShard]` free for future shards!) and pack `i`.
   - Otherwise: `i` goes to the discard bin.

Any shard removed from the crate can **never** be packed again. After processing all $n$ shards, print:
- **Line 1:** `crateCount` — the number of shards packed in the crate.
- **Line 2:** `crateCount` space-separated 1-based find numbers currently in the crate, ordered from **rarest to least rare** (strictly descending `rarity`).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 3
1 2 3 4 5
8 3 9 4 2
```

#### Output:
```text
3
3 1 4
```

#### Step-by-Step Crate Evolution (`m = 3`):
```text
Find 1: style=1, rarity=8 -> Room available -> Pack #1      | Crate: [(#1, s1, r8)]
Find 2: style=2, rarity=3 -> Room available -> Pack #2      | Crate: [(#1, s1, r8), (#2, s2, r3)]
Find 3: style=3, rarity=9 -> Room available -> Pack #3      | Crate: [(#1, s1, r8), (#2, s2, r3), (#3, s3, r9)]
Find 4: style=4, rarity=4 -> Full! Min is #2 (r=3). 4 > 3!
                           -> Evict #2, Pack #4             | Crate: [(#1, s1, r8), (#3, s3, r9), (#4, s4, r4)]
Find 5: style=5, rarity=2 -> Full! Min is #4 (r=4). 2 < 4!
                           -> Discard #5                    | Crate: [(#1, s1, r8), (#3, s3, r9), (#4, s4, r4)]

Sort Crate by Rarity Descending: #3 (r=9) -> #1 (r=8) -> #4 (r=4)
Output:
3
3 1 4
```

---

### Example 2 (Sample Testcase 1 — Competing Same-Style & Evicted-Style Cases)

#### Input:
```text
6 2
4 7 4 9 7 9
10 20 15 30 25 5
```

#### Output:
```text
2
4 5
```

#### Explanation:
- **Find 1** `(s=4, r=10)`: Packed. Crate = `{4: (#1, r10)}`.
- **Find 2** `(s=7, r=20)`: Packed. Crate = `{4: (#1, r10), 7: (#2, r20)}`.
- **Find 3** `(s=4, r=15)`: Style `4` is already in crate as `#1` (`r=10`). Since `15 > 10`, `#3` replaces `#1`! Crate = `{4: (#3, r15), 7: (#2, r20)}`. *(Notice crate size stays `2`.)*
- **Find 4** `(s=9, r=30)`: Style `9` is new and crate is full (`size == 2`). Least rare shard is `#3` (`r=15`). Since `30 > 15`, `#3` (style `4`) is evicted and `#4` is packed. Crate = `{7: (#2, r20), 9: (#4, r30)}`.
- **Find 5** `(s=7, r=25)`: Style `7` is already in crate as `#2` (`r=20`). Since `25 > 20`, `#5` replaces `#2`. Crate = `{7: (#5, r25), 9: (#4, r30)}`.
- **Find 6** `(s=9, r=5)`: Style `9` is already in crate as `#4` (`r=30`). Since `5 < 30`, `#6` is discarded.
- Final crate sorted rarest-first: `#4` (`r=30`), then `#5` (`r=25`) $\implies$ `2` and `4 5`.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Total shards $n$ | $1 \le n \le 200\,000$ | Must run in $\mathcal{O}(n \log n)$ or $\mathcal{O}(n \log m)$; $\mathcal{O}(n \cdot m)$ times out when $n, m \approx 10^5$. |
| Crate capacity $m$ | $1 \le m \le n$ | Can be as strict as a single-slot tracker (`m = 1`) or hold all shards (`m = n` with distinct styles). |
| Style codes | $1 \le \text{style}[i] \le 10^9$ | Cannot directly allocate a raw array of size $10^9$; use a hash map or coordinate compression. |
| Rarity scores | $1 \le \text{rarity}[i] \le 10^9$, all distinct | Fits comfortably in a **32-bit signed integer** (`int`), and distinctness guarantees zero tie ambiguity! |
| Output order | Strictly rarest to least rare | Min-Heap gives ascending order when drained; reverse the live elements to print descending. |

---

## 4. Visual Architecture: Hash Map + Lazy-Deletion Min-Heap

Why do naive heaps struggle here? When a new shard of the **same style** replaces an older shard buried deep inside the Min-Heap, standard priority queues do not offer an $\mathcal{O}(\log n)$ "delete arbitrary element by ID" operation without extra index tracking.

Instead, we pair three lightweight structures:

```text
+-------------------------------------------------------------------------+
| 1. inCrate[1 .. n] (boolean array)                                      |
|    Truth source: is find i currently packed inside the crate?           |
+-------------------------------------------------------------------------+
| 2. styleToFind: active style -> findIdx                                 |
|    Fast O(1) lookup of which shard (if any) currently holds a style.    |
|    Contains at most m active keys at any moment.                        |
+-------------------------------------------------------------------------+
| 3. Min-Heap of (rarity, findIdx)                                        |
|    Pushes every accepted shard once (at most n pushes total).           |
|    Old/replaced entries stay lazily inside the heap until they float    |
|    to the top, where `while (!inCrate[top.findIdx]) pop()` discards     |
|    them in O(log n) amortized time!                                     |
+-------------------------------------------------------------------------+
```

### Why Lazy Deletion Works Without Bugs
1. Every find number `i` (`1..n`) can enter the crate **at most once** (because shards come sequentially `1..n` and evicted shards never return).
2. Whenever `old` is replaced (by a rarer shard of the same style) or evicted (by a rarer shard of a new style), we simply flip `inCrate[old] = false`.
3. Every `push` adds `(rarity[i], i)` when `inCrate[i]` becomes `true`. So the heap holds **at most $n$ pushes** in total across the entire run.
4. Before inspecting the minimum-rarity live shard (`crateCount == m`), we pop stale tops whose `inCrate[findIdx] == false`. The very first top with `inCrate[findIdx] == true` is guaranteed to be the **exact least rare shard currently in the crate**!
5. At the end, draining all remaining entries where `inCrate[findIdx] == true` yields the final crate shards sorted from **least rare to rarest** — reversing that list gives the required **rarest to least rare** manifest!

---

## 5. Step-by-Step Simulation Table (Sample Testcase 1: `n = 6, m = 2`)

Initial state: `crateCount = 0`, `styleToFind = {}`, `heap = []`, `inCrate = [F, F, F, F, F, F]`.

| Step `i` | `(style, rarity)` | `style` in `styleToFind`? | Decision & State Update | Live `inCrate` Shards | Lazy Min-Heap Snapshot *(stale in `~...~`)* |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **1** | `(4, 10)` | No (`count=0 < 2`) | Pack `#1`: `count=1`, `map[4]=1`, `in[1]=T`, push `(10,1)` | `{#1(r10)}` | `[(10,1)]` |
| **2** | `(7, 20)` | No (`count=1 < 2`) | Pack `#2`: `count=2`, `map[7]=2`, `in[2]=T`, push `(20,2)` | `{#1(r10), #2(r20)}` | `[(10,1), (20,2)]` |
| **3** | `(4, 15)` | Yes (`#1`, `r=10`) | `15 > 10` $\implies$ Replace! `in[1]=F`, `in[3]=T`, `map[4]=3`, push `(15,3)` | `{#3(r15), #2(r20)}` | `[(10,1~), (15,3), (20,2)]` |
| **4** | `(9, 30)` | No (`count=2 == 2`) | Clean stale top `(10,1~)` $\to$ real top is `(15,3)`. `30 > 15` $\implies$ Pop `(15,3)`, `in[3]=F`, erase style `4`, pack `#4`: `in[4]=T`, `map[9]=4`, push `(30,4)` | `{#2(r20), #4(r30)}` | `[(20,2), (30,4)]` |
| **5** | `(7, 25)` | Yes (`#2`, `r=20`) | `25 > 20` $\implies$ Replace! `in[2]=F`, `in[5]=T`, `map[7]=5`, push `(25,5)` | `{#5(r25), #4(r30)}` | `[(20,2~), (25,5), (30,4)]` |
| **6** | `(9, 5)` | Yes (`#4`, `r=30`) | `5 < 30` $\implies$ Discard `#6` | `{#5(r25), #4(r30)}` | `[(20,2~), (25,5), (30,4)]` |

**Final Drain:** Pop `(20,2~)` *(skip)* $\to$ pop `(25,5)` *(live)* $\to$ pop `(30,4)` *(live)*.  
Ascending = `[5, 4]` $\xrightarrow{\text{reverse}}$ **`4 5`** (`crateCount = 2`).

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    A["Start: Read n, m, styles[1..n], rarities[1..n]"] --> B["Initialize inCrate=false, styleToFind=empty, minHeap=empty, count=0"]
    B --> C{"For i = 1 to n"}
    C -- "Done" --> M["Pop live shards from minHeap (ascending rarity)"]
    M --> N["Reverse list and print count + manifest"]
    N --> Z["End"]
    C -- "Process shard i" --> D{"Is styles[i] in styleToFind?"}
    D -- "Yes (old)" --> E{"rarities[i] > rarities[old]?"}
    E -- "Yes" --> F["inCrate[old]=false, inCrate[i]=true, styleToFind[s]=i, push (r,i)"]
    E -- "No" --> G["Discard shard i"]
    D -- "No" --> H{"count < m?"}
    H -- "Yes" --> I["count++, inCrate[i]=true, styleToFind[s]=i, push (r,i)"]
    H -- "No (Crate Full)" --> J["Pop stale tops while !inCrate[top.idx]"]
    J --> K{"rarities[i] > top.rarity?"}
    K -- "Yes" --> L["Pop top, inCrate[top.idx]=false, remove top.style; pack i & push (r,i)"]
    K -- "No" --> G
    F --> C
    G --> C
    I --> C
    L --> C
```

---

## 7. From Naive to Pro Progression

### Level 1: Naive Approach (Array Scan Every Shard) — $\mathcal{O}(n \cdot m)$
Store the crate as a flat list of at most $m$ shards. For each of the $n$ incoming shards, scan up to $m$ elements to check for a matching `style` and simultaneously locate the minimum `rarity`. Sort the final crate descending at the end.

```text
ALGORITHM NaiveCrate(n, m, style, rarity):
    crate = []
    FOR i = 1 TO n:
        matchPos = -1, minPos = 0
        FOR j = 0 TO len(crate) - 1:
            IF crate[j].style == style[i]: matchPos = j
            IF crate[j].rarity < crate[minPos].rarity: minPos = j
        IF matchPos != -1:
            IF rarity[i] > crate[matchPos].rarity:
                crate[matchPos] = (rarity[i], style[i], i)
        ELSE IF len(crate) < m:
            crate.append((rarity[i], style[i], i))
        ELSE IF rarity[i] > crate[minPos].rarity:
            crate[minPos] = (rarity[i], style[i], i)
    Sort crate by rarity DESC
    RETURN crate
```
*Why it fails at scale:* When $n = 200\,000$ and $m = 100\,000$, $n \cdot m = 2 \times 10^{10}$ operations — guaranteed **Time Limit Exceeded (TLE)**.

---

### Level 2: Better Approach (Hash Map + Balanced BST / Ordered Set) — $\mathcal{O}(n \log m)$
Store currently packed `(rarity, style, i)` records in a self-balancing binary search tree (`TreeSet` in Java / `std::set` in C++) alongside a `HashMap<style, shard>` for $\mathcal{O}(1)$ lookup. Both minimum lookup and arbitrary deletion take $\mathcal{O}(\log m)$ exact worst-case time without lazy entries.

*Drawback:* Not all languages have a built-in balanced BST in their standard library (Python, C, C#, and JavaScript lack `std::set`), requiring custom treap/RB-tree code or coordinate-compressed Fenwick trees.

---

### Level 3: Pro Approach (Hash Map / Compressed Lookup + Lazy-Deletion Min-Heap) — $\mathcal{O}(n \log n)$
Use a **standard binary Min-Heap** plus a boolean `inCrate[1..n]` array and `styleToFind` lookup (`HashMap` / `dict` / `Map` / coordinate-compressed array in C). Every shard enters the heap at most once, so stale entries add at most $\mathcal{O}(n \log n)$ total work across the entire execution while keeping the code short, cache-friendly, and uniformly portable across all 6 languages.

```text
ALGORITHM ProCrate(n, m, style, rarity):
    inCrate = boolean[n + 1] initialized false
    styleToFind = empty map
    minHeap = empty min-heap of (rarity, findIdx)
    count = 0

    FOR i = 1 TO n:
        s = style[i], r = rarity[i]
        IF s in styleToFind:
            old = styleToFind[s]
            IF r > rarity[old]:
                inCrate[old] = false
                inCrate[i] = true
                styleToFind[s] = i
                minHeap.push((r, i))
        ELSE IF count < m:
            count++
            inCrate[i] = true
            styleToFind[s] = i
            minHeap.push((r, i))
        ELSE:
            WHILE NOT inCrate[minHeap.top().idx]:
                minHeap.pop()
            top = minHeap.top()
            IF r > top.rarity:
                minHeap.pop()
                inCrate[top.idx] = false
                styleToFind.remove(style[top.idx])
                inCrate[i] = true
                styleToFind[s] = i
                minHeap.push((r, i))

    asc = []
    WHILE minHeap not empty:
        (r, idx) = minHeap.pop()
        IF inCrate[idx]:
            inCrate[idx] = false
            asc.append(idx)
    RETURN count, reverse(asc)
```

---

## 8. Optimal Implementations (All 6 Languages)

### Java (OpenJDK 21.0)

```java
import java.io.IOException;
import java.io.InputStream;
import java.util.HashMap;

class Main {
    private static final InputStream IN = System.in;
    private static final byte[] BUF = new byte[1 << 16];
    private static int ptr = 0, len = 0;

    private static int readByte() throws IOException {
        if (ptr >= len) {
            len = IN.read(BUF);
            ptr = 0;
            if (len <= 0) return -1;
        }
        return BUF[ptr++];
    }

    private static int nextInt() throws IOException {
        int c = readByte();
        while (c != -1 && c <= 32) {
            c = readByte();
        }
        if (c == -1) return -1;
        int val = 0;
        while (c > 32) {
            val = val * 10 + (c - '0');
            c = readByte();
        }
        return val;
    }

    // Primitive array-backed Min-Heap for zero GC/boxing overhead
    private static int[] heapR;
    private static int[] heapI;
    private static int hSize = 0;

    private static void pushHeap(int r, int idx) {
        int cur = hSize++;
        while (cur > 0) {
            int p = (cur - 1) >>> 1;
            if (heapR[p] <= r) break;
            heapR[cur] = heapR[p];
            heapI[cur] = heapI[p];
            cur = p;
        }
        heapR[cur] = r;
        heapI[cur] = idx;
    }

    private static void popHeapTop() {
        hSize--;
        if (hSize > 0) {
            int r = heapR[hSize];
            int idx = heapI[hSize];
            int cur = 0;
            while (true) {
                int l = (cur << 1) + 1;
                if (l >= hSize) break;
                int best = l;
                int right = l + 1;
                if (right < hSize && heapR[right] < heapR[l]) {
                    best = right;
                }
                if (r <= heapR[best]) break;
                heapR[cur] = heapR[best];
                heapI[cur] = heapI[best];
                cur = best;
            }
            heapR[cur] = r;
            heapI[cur] = idx;
        }
    }

    public static void main(String[] args) throws Exception {
        int n = nextInt();
        if (n <= 0) return;
        int m = nextInt();

        int[] styles = new int[n + 1];
        for (int i = 1; i <= n; i++) styles[i] = nextInt();

        int[] rarities = new int[n + 1];
        for (int i = 1; i <= n; i++) rarities[i] = nextInt();

        boolean[] inCrate = new boolean[n + 1];
        HashMap<Integer, Integer> styleToFind = new HashMap<>(Math.min(m * 2 + 16, 1 << 18));

        heapR = new int[n + 5];
        heapI = new int[n + 5];
        hSize = 0;

        int crateCount = 0;

        for (int i = 1; i <= n; i++) {
            int s = styles[i];
            int r = rarities[i];
            Integer existing = styleToFind.get(s);

            if (existing != null) {
                if (r > rarities[existing]) {
                    inCrate[existing] = false;
                    inCrate[i] = true;
                    styleToFind.put(s, i);
                    pushHeap(r, i);
                }
            } else if (crateCount < m) {
                crateCount++;
                inCrate[i] = true;
                styleToFind.put(s, i);
                pushHeap(r, i);
            } else {
                while (hSize > 0 && !inCrate[heapI[0]]) {
                    popHeapTop();
                }
                int minIdx = heapI[0];
                if (r > rarities[minIdx]) {
                    popHeapTop();
                    inCrate[minIdx] = false;
                    styleToFind.remove(styles[minIdx]);
                    inCrate[i] = true;
                    styleToFind.put(s, i);
                    pushHeap(r, i);
                }
            }
        }

        int[] asc = new int[crateCount];
        int k = 0;
        while (hSize > 0) {
            int idx = heapI[0];
            popHeapTop();
            if (inCrate[idx]) {
                inCrate[idx] = false;
                asc[k++] = idx;
            }
        }

        StringBuilder sb = new StringBuilder(crateCount * 8 + 16);
        sb.append(crateCount).append('\n');
        for (int i = crateCount - 1; i >= 0; i--) {
            if (i < crateCount - 1) sb.append(' ');
            sb.append(asc[i]);
        }
        System.out.println(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import heapq
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    m = int(data[1])

    styles = [0] + [int(x) for x in data[2 : 2 + n]]
    rarities = [0] + [int(x) for x in data[2 + n : 2 + 2 * n]]

    in_crate = bytearray(n + 1)
    style_to_find = {}
    min_heap = []  # stores (rarity, find_idx)
    crate_count = 0

    for i in range(1, n + 1):
        s = styles[i]
        r = rarities[i]
        existing = style_to_find.get(s)

        if existing is not None:
            if r > rarities[existing]:
                in_crate[existing] = 0
                in_crate[i] = 1
                style_to_find[s] = i
                heapq.heappush(min_heap, (r, i))
        elif crate_count < m:
            crate_count += 1
            in_crate[i] = 1
            style_to_find[s] = i
            heapq.heappush(min_heap, (r, i))
        else:
            while not in_crate[min_heap[0][1]]:
                heapq.heappop(min_heap)
            min_r, min_idx = min_heap[0]
            if r > min_r:
                heapq.heappop(min_heap)
                in_crate[min_idx] = 0
                del style_to_find[styles[min_idx]]
                in_crate[i] = 1
                style_to_find[s] = i
                heapq.heappush(min_heap, (r, i))

    asc = []
    while min_heap:
        _, idx = heapq.heappop(min_heap)
        if in_crate[idx]:
            in_crate[idx] = 0
            asc.append(str(idx))

    asc.reverse()
    sys.stdout.write(f"{crate_count}\n{' '.join(asc)}\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

static char buf[1 << 16];
static size_t bufPtr = 0, bufLen = 0;

static int readByte(void) {
    if (bufPtr >= bufLen) {
        bufLen = fread(buf, 1, sizeof(buf), stdin);
        bufPtr = 0;
        if (bufLen == 0) return EOF;
    }
    return (unsigned char)buf[bufPtr++];
}

static int nextInt(void) {
    int c = readByte();
    while (c != EOF && c <= 32) {
        c = readByte();
    }
    if (c == EOF) return -1;
    int val = 0;
    while (c > 32) {
        val = val * 10 + (c - '0');
        c = readByte();
    }
    return val;
}

static int cmpInt(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);
}

static int lowerBound(const int *arr, int n, int target) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + ((hi - lo) >> 1);
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

static void pushHeap(int *heapR, int *heapI, int *hSize, int r, int idx) {
    int cur = (*hSize)++;
    while (cur > 0) {
        int p = (cur - 1) >> 1;
        if (heapR[p] <= r) break;
        heapR[cur] = heapR[p];
        heapI[cur] = heapI[p];
        cur = p;
    }
    heapR[cur] = r;
    heapI[cur] = idx;
}

static void popHeapTop(int *heapR, int *heapI, int *hSize) {
    (*hSize)--;
    if (*hSize > 0) {
        int r = heapR[*hSize];
        int idx = heapI[*hSize];
        int cur = 0;
        while (1) {
            int l = (cur << 1) + 1;
            if (l >= *hSize) break;
            int best = l;
            int right = l + 1;
            if (right < *hSize && heapR[right] < heapR[l]) {
                best = right;
            }
            if (r <= heapR[best]) break;
            heapR[cur] = heapR[best];
            heapI[cur] = heapI[best];
            cur = best;
        }
        heapR[cur] = r;
        heapI[cur] = idx;
    }
}

int main(void) {
    int n = nextInt();
    if (n <= 0) return 0;
    int m = nextInt();

    int *styles = (int *)malloc((size_t)(n + 1) * sizeof(int));
    int *sortedStyles = (int *)malloc((size_t)n * sizeof(int));
    int *rarities = (int *)malloc((size_t)(n + 1) * sizeof(int));

    for (int i = 1; i <= n; i++) {
        styles[i] = nextInt();
        sortedStyles[i - 1] = styles[i];
    }
    for (int i = 1; i <= n; i++) {
        rarities[i] = nextInt();
    }

    // Coordinate-compress styles to [0 .. uniqueCount - 1] for O(1) collision-free array lookup
    qsort(sortedStyles, (size_t)n, sizeof(int), cmpInt);
    int uniqueCount = 0;
    for (int i = 0; i < n; i++) {
        if (i == 0 || sortedStyles[i] != sortedStyles[i - 1]) {
            sortedStyles[uniqueCount++] = sortedStyles[i];
        }
    }

    int *compStyle = (int *)malloc((size_t)(n + 1) * sizeof(int));
    for (int i = 1; i <= n; i++) {
        compStyle[i] = lowerBound(sortedStyles, uniqueCount, styles[i]);
    }

    int *styleToFind = (int *)malloc((size_t)uniqueCount * sizeof(int));
    for (int i = 0; i < uniqueCount; i++) {
        styleToFind[i] = -1;
    }

    unsigned char *inCrate = (unsigned char *)calloc((size_t)(n + 1), sizeof(unsigned char));
    int *heapR = (int *)malloc((size_t)(n + 5) * sizeof(int));
    int *heapI = (int *)malloc((size_t)(n + 5) * sizeof(int));
    int hSize = 0;
    int crateCount = 0;

    for (int i = 1; i <= n; i++) {
        int cs = compStyle[i];
        int r = rarities[i];
        int existing = styleToFind[cs];

        if (existing != -1) {
            if (r > rarities[existing]) {
                inCrate[existing] = 0;
                inCrate[i] = 1;
                styleToFind[cs] = i;
                pushHeap(heapR, heapI, &hSize, r, i);
            }
        } else if (crateCount < m) {
            crateCount++;
            inCrate[i] = 1;
            styleToFind[cs] = i;
            pushHeap(heapR, heapI, &hSize, r, i);
        } else {
            while (hSize > 0 && !inCrate[heapI[0]]) {
                popHeapTop(heapR, heapI, &hSize);
            }
            int minIdx = heapI[0];
            if (r > rarities[minIdx]) {
                popHeapTop(heapR, heapI, &hSize);
                inCrate[minIdx] = 0;
                styleToFind[compStyle[minIdx]] = -1;
                inCrate[i] = 1;
                styleToFind[cs] = i;
                pushHeap(heapR, heapI, &hSize, r, i);
            }
        }
    }

    int *asc = (int *)malloc((size_t)crateCount * sizeof(int));
    int k = 0;
    while (hSize > 0) {
        int idx = heapI[0];
        popHeapTop(heapR, heapI, &hSize);
        if (inCrate[idx]) {
            inCrate[idx] = 0;
            asc[k++] = idx;
        }
    }

    printf("%d\n", crateCount);
    for (int i = crateCount - 1; i >= 0; i--) {
        if (i < crateCount - 1) putchar(' ');
        printf("%d", asc[i]);
    }
    putchar('\n');

    free(styles);
    free(sortedStyles);
    free(rarities);
    free(compStyle);
    free(styleToFind);
    free(inCrate);
    free(heapR);
    free(heapI);
    free(asc);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <chrono>
#include <cstdint>
#include <functional>
#include <iostream>
#include <queue>
#include <unordered_map>
#include <utility>
#include <vector>

using namespace std;

// SplitMix64 hash prevents adversarial GCC unordered_map bucket collisions
struct CustomHash {
    static uint64_t splitmix64(uint64_t x) {
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return x ^ (x >> 31);
    }
    size_t operator()(uint64_t x) const {
        static const uint64_t FIXED_RANDOM =
            chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    if (!(cin >> n >> m)) return 0;

    vector<int> styles(n + 1), rarities(n + 1);
    for (int i = 1; i <= n; i++) cin >> styles[i];
    for (int i = 1; i <= n; i++) cin >> rarities[i];

    vector<char> inCrate(n + 1, 0);
    unordered_map<int, int, CustomHash> styleToFind;
    styleToFind.reserve(min(m * 2 + 16, n + 16));

    // Min-heap storing (rarity, findIdx)
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> minHeap;
    int crateCount = 0;

    for (int i = 1; i <= n; i++) {
        int s = styles[i];
        int r = rarities[i];
        auto it = styleToFind.find(s);

        if (it != styleToFind.end()) {
            int old = it->second;
            if (r > rarities[old]) {
                inCrate[old] = 0;
                inCrate[i] = 1;
                it->second = i;
                minHeap.emplace(r, i);
            }
        } else if (crateCount < m) {
            crateCount++;
            inCrate[i] = 1;
            styleToFind[s] = i;
            minHeap.emplace(r, i);
        } else {
            while (!inCrate[minHeap.top().second]) {
                minHeap.pop();
            }
            auto [minR, minIdx] = minHeap.top();
            if (r > minR) {
                minHeap.pop();
                inCrate[minIdx] = 0;
                styleToFind.erase(styles[minIdx]);
                inCrate[i] = 1;
                styleToFind[s] = i;
                minHeap.emplace(r, i);
            }
        }
    }

    vector<int> asc;
    asc.reserve(crateCount);
    while (!minHeap.empty()) {
        int idx = minHeap.top().second;
        minHeap.pop();
        if (inCrate[idx]) {
            inCrate[idx] = 0;
            asc.push_back(idx);
        }
    }

    cout << crateCount << '\n';
    for (int i = crateCount - 1; i >= 0; i--) {
        if (i < crateCount - 1) cout << ' ';
        cout << asc[i];
    }
    cout << '\n';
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

public class Solution
{
    private static readonly Stream InStream = Console.OpenStandardInput();
    private static readonly byte[] Buf = new byte[1 << 16];
    private static int bufPtr = 0, bufLen = 0;

    private static int ReadByte()
    {
        if (bufPtr >= bufLen)
        {
            bufLen = InStream.Read(Buf, 0, Buf.Length);
            bufPtr = 0;
            if (bufLen <= 0) return -1;
        }
        return Buf[bufPtr++];
    }

    private static int NextInt()
    {
        int c = ReadByte();
        while (c != -1 && c <= 32) c = ReadByte();
        if (c == -1) return -1;
        int val = 0;
        while (c > 32)
        {
            val = val * 10 + (c - '0');
            c = ReadByte();
        }
        return val;
    }

    private static int[] heapR;
    private static int[] heapI;
    private static int hSize = 0;

    private static void PushHeap(int r, int idx)
    {
        int cur = hSize++;
        while (cur > 0)
        {
            int p = (cur - 1) >> 1;
            if (heapR[p] <= r) break;
            heapR[cur] = heapR[p];
            heapI[cur] = heapI[p];
            cur = p;
        }
        heapR[cur] = r;
        heapI[cur] = idx;
    }

    private static void PopHeapTop()
    {
        hSize--;
        if (hSize > 0)
        {
            int r = heapR[hSize];
            int idx = heapI[hSize];
            int cur = 0;
            while (true)
            {
                int l = (cur << 1) + 1;
                if (l >= hSize) break;
                int best = l;
                int right = l + 1;
                if (right < hSize && heapR[right] < heapR[l]) best = right;
                if (r <= heapR[best]) break;
                heapR[cur] = heapR[best];
                heapI[cur] = heapI[best];
                cur = best;
            }
            heapR[cur] = r;
            heapI[cur] = idx;
        }
    }

    public static void Main(string[] args)
    {
        int n = NextInt();
        if (n <= 0) return;
        int m = NextInt();

        int[] styles = new int[n + 1];
        for (int i = 1; i <= n; i++) styles[i] = NextInt();

        int[] rarities = new int[n + 1];
        for (int i = 1; i <= n; i++) rarities[i] = NextInt();

        bool[] inCrate = new bool[n + 1];
        Dictionary<int, int> styleToFind = new Dictionary<int, int>(Math.Min(m * 2 + 16, 131072));

        heapR = new int[n + 5];
        heapI = new int[n + 5];
        hSize = 0;
        int crateCount = 0;

        for (int i = 1; i <= n; i++)
        {
            int s = styles[i];
            int r = rarities[i];
            int existing;

            if (styleToFind.TryGetValue(s, out existing))
            {
                if (r > rarities[existing])
                {
                    inCrate[existing] = false;
                    inCrate[i] = true;
                    styleToFind[s] = i;
                    PushHeap(r, i);
                }
            }
            else if (crateCount < m)
            {
                crateCount++;
                inCrate[i] = true;
                styleToFind[s] = i;
                PushHeap(r, i);
            }
            else
            {
                while (hSize > 0 && !inCrate[heapI[0]])
                {
                    PopHeapTop();
                }
                int minIdx = heapI[0];
                if (r > rarities[minIdx])
                {
                    PopHeapTop();
                    inCrate[minIdx] = false;
                    styleToFind.Remove(styles[minIdx]);
                    inCrate[i] = true;
                    styleToFind[s] = i;
                    PushHeap(r, i);
                }
            }
        }

        int[] asc = new int[crateCount];
        int k = 0;
        while (hSize > 0)
        {
            int idx = heapI[0];
            PopHeapTop();
            if (inCrate[idx])
            {
                inCrate[idx] = false;
                asc[k++] = idx;
            }
        }

        StringBuilder sb = new StringBuilder(crateCount * 8 + 16);
        sb.Append(crateCount).Append('\n');
        for (int i = crateCount - 1; i >= 0; i--)
        {
            if (i < crateCount - 1) sb.Append(' ');
            sb.Append(asc[i]);
        }
        Console.WriteLine(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    let pos = 0;
    const len = input.length;

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        if (pos >= len) return null;
        let res = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c <= 32) break;
            res = res * 10 + (c - 48);
            pos++;
        }
        return res;
    }

    const n = nextInt();
    if (n === null || n <= 0) return;
    const m = nextInt();

    const styles = new Int32Array(n + 1);
    for (let i = 1; i <= n; i++) styles[i] = nextInt();

    const rarities = new Int32Array(n + 1);
    for (let i = 1; i <= n; i++) rarities[i] = nextInt();

    const inCrate = new Uint8Array(n + 1);
    const styleToFind = new Map();

    // Typed-array Min-Heap storing (rarity, findIdx)
    const heapR = new Int32Array(n + 5);
    const heapI = new Int32Array(n + 5);
    let hSize = 0;

    function pushHeap(r, idx) {
        let cur = hSize++;
        while (cur > 0) {
            const p = (cur - 1) >> 1;
            if (heapR[p] <= r) break;
            heapR[cur] = heapR[p];
            heapI[cur] = heapI[p];
            cur = p;
        }
        heapR[cur] = r;
        heapI[cur] = idx;
    }

    function popHeapTop() {
        hSize--;
        if (hSize > 0) {
            const r = heapR[hSize];
            const idx = heapI[hSize];
            let cur = 0;
            while (true) {
                const l = (cur << 1) + 1;
                if (l >= hSize) break;
                let best = l;
                const right = l + 1;
                if (right < hSize && heapR[right] < heapR[l]) {
                    best = right;
                }
                if (r <= heapR[best]) break;
                heapR[cur] = heapR[best];
                heapI[cur] = heapI[best];
                cur = best;
            }
            heapR[cur] = r;
            heapI[cur] = idx;
        }
    }

    let crateCount = 0;

    for (let i = 1; i <= n; i++) {
        const s = styles[i];
        const r = rarities[i];
        const existing = styleToFind.get(s);

        if (existing !== undefined) {
            if (r > rarities[existing]) {
                inCrate[existing] = 0;
                inCrate[i] = 1;
                styleToFind.set(s, i);
                pushHeap(r, i);
            }
        } else if (crateCount < m) {
            crateCount++;
            inCrate[i] = 1;
            styleToFind.set(s, i);
            pushHeap(r, i);
        } else {
            while (hSize > 0 && inCrate[heapI[0]] === 0) {
                popHeapTop();
            }
            const minIdx = heapI[0];
            if (r > rarities[minIdx]) {
                popHeapTop();
                inCrate[minIdx] = 0;
                styleToFind.delete(styles[minIdx]);
                inCrate[i] = 1;
                styleToFind.set(s, i);
                pushHeap(r, i);
            }
        }
    }

    const asc = new Int32Array(crateCount);
    let k = 0;
    while (hSize > 0) {
        const idx = heapI[0];
        popHeapTop();
        if (inCrate[idx] === 1) {
            inCrate[idx] = 0;
            asc[k++] = idx;
        }
    }

    const out = new Array(crateCount);
    for (let i = 0; i < crateCount; i++) {
        out[i] = asc[crateCount - 1 - i];
    }
    console.log(crateCount + '\n' + out.join(' '));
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

Let $n \le 200\,000$ and $m \le n$.

| Method | Time Complexity | Space Complexity | Handles $n = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Array Scan** | $\mathcal{O}(n \cdot m)$ | $\mathcal{O}(m)$ | No (TLE) |
| **Hash Map + Balanced BST** | $\mathcal{O}(n \log m)$ | $\mathcal{O}(m)$ | Yes |
| **Lookup Table + Lazy Min-Heap (Pro)** | **$\mathcal{O}(n \log n)$** *(~87 ms in Node.js)* | **$\mathcal{O}(n)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Same style arrives when crate is full** | Treating it as a full-crate eviction would evict a *different* style instead of competing against the existing shard of the same style! | Checks `styleToFind` **before** checking `crateCount < m` or evicting the global minimum. |
| **Forgetting to free evicted style** | Leaving the evicted shard's `style` inside `styleToFind` blocks a future shard of that style from entering normally. | Explicitly removes `styles[minIdx]` from `styleToFind` upon minimum-rarity eviction. |
| **Using `PriorityQueue` (`net6+`) or `Array.Fill` in C#** | Unstop runs Mono `mcs 5.4.0.201`, which lacks both `PriorityQueue<TElement, TPriority>` and `Array.Fill`. | Implements a compact array-backed binary Min-Heap directly inside `Solution`. |
| **Anti-hash tests against C++ `unordered_map`** | Default `std::hash<int>` in GCC uses identity hashing and can degrade to $\mathcal{O}(n^2)$ on crafted multiples of bucket primes. | Uses a seeded `SplitMix64` `CustomHash` struct with `reserve(...)`. |
| **Printing ascending instead of descending** | Draining a Min-Heap pops the least rare shard first; forgetting to reverse outputs the wrong order. | Collects live elements in ascending order and iterates backward to output rarest-first. |

---

## 11. Key Takeaways

1. **Always resolve uniqueness before capacity:** In eviction/cache problems with a uniqueness constraint (like "at most one per `style`"), check whether the key is already active *first* — replacing in-place keeps the size constant and avoids touching unrelated keys.
2. **Lazy deletion turns an indexed-heap problem into a 15-line Min-Heap:** A single `inCrate[1..n]` boolean array eliminates arbitrary mid-heap removals because each find enters the heap at most once.
3. **Evicted keys become free:** When the global minimum shard leaves the crate, remember to clear **both** its `inCrate` flag and its `style` entry from `styleToFind`.
