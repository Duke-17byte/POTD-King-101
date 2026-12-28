# Unstop Problem of the Day: Relay Flights Over the Foothill Airstrips

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Shortest Path (Dijkstra), Disjoint Set Union (DSU / Next-Unvisited Jump), Dual Priority Queues, Event Simulation, Interval Graphs
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

You are given $n$ airstrips numbered $1 \dots n$ in a single west-to-east line ($1 \le n \le 200\,000$). Each strip $j$ has three fixed properties:
- **Reach** $a_j$ ($0 \le a_j \le n$): when supplies land at $j$ for the **first time**, relay flights immediately depart to every strip $u$ in $[\max(1, j - a_j),\ \min(n, j + a_j)]$.
- **Flight time** $t_j$ ($1 \le t_j \le 10^9$): every relay departing from $j$ takes exactly $t_j$ minutes to arrive at its destination.
- **Opening minute** $o_j$ ($0 \le o_j \le 10^9$): an aircraft reaching strip $u$ at minute $\text{arr}$ cannot land before $o_u$, so it lands at $\max(\text{arr}, o_u)$.

There are $k$ morning plan entries $(x, s)$ ($1 \le k \le 200\,000$, $0 \le s \le 10^9$), each meaning an aircraft is due at strip $x$ at minute $s$.

Print **two lines**:
1. $n$ space-separated integers: the **first landing minute** of strips $1 \dots n$ (or `-1` if never reached). Use 64-bit integers since chained flight times can reach $\sim 2 \times 10^{14}$.
2. Two integers: `(number of reached strips) (strip with the latest first landing, breaking ties by smallest strip number)`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6 1
2 3 0
1 5 6
1 2 0
2 1 0
1 4 0
1 2 0
1 0
```

#### Output:
```text
0 6 3 5 6 6
6 2
```

#### Relay Timeline Simulation:
```text
Minute 0: Plan arrives at strip 1 (o[1]=0) -> Strip 1 lands at 0!
          Strip 1 launches relays (t=3) to [1..3] arriving at minute 3.

Minute 3: Relay hits [1..3] at minute 3:
          - Strip 1 already landed (ignore).
          - Strip 2 (o[2]=6) arrives at 3, must circle -> lands at 6!
          - Strip 3 (o[3]=0) arrives at 3 -> lands at 3!
          Strip 3 immediately launches relays (t=2) to [2..4] arriving at minute 5.

Minute 5: Relay hits [2..4] at minute 5:
          - Strip 2 will land at 6 anyway (5 < 6).
          - Strip 4 (o[4]=0) arrives at 5 -> lands at 5!
          Strip 4 launches relays (t=1) to [2..6] arriving at minute 6.

Minute 6: - Strip 2 lands at 6 (launches [1..3] arriving at 11 -> all already claimed).
          - Relay from strip 4 hits [2..6] at minute 6 -> Strips 5 and 6 land at 6!

First landings: [0, 6, 3, 5, 6, 6]
Reached = 6, Latest minute = 6 (strips 2, 5, 6 tie -> smallest ID = 2).
```

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
7 2
0 2 0
0 3 0
0 1 9
1 2 0
1 6 0
2 2 0
0 1 0
2 4
6 1
```

#### Output:
```text
-1 4 9 3 3 1 3
6 3
```

#### Explanation:
- Strip `6` arrives & lands at `1`, launching `[4..7]` with $t_6 = 2$ (arrives at minute `3`). Strips `4, 5, 7` open at `0`, so all three land at **`3`**.
- Strip `2` arrives & lands at **`4`**; since $a_2 = 0$, it relays nowhere.
- Strip `4` launches `[3..5]` with $t_4 = 2$ arriving at `5`. Strip `3` has $o_3 = 9$, so it circles and lands at **`9`**.
- Strip `1` is never reached (`-1`). Six strips are reached, and strip `3` lands latest at minute `9`.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Strips $n$ & plan entries $k$ | $1 \le n, k \le 200\,000$ | Explicit range edges can total $n^2 = 4 \times 10^{10}$ (**TLE / MLE**). Must solve in $\mathcal{O}((n + k) \log n)$. |
| Flight time $t_j$ | $1 \le t_j \le 10^9$ | Strictly positive ($t_j \ge 1$), ensuring relay arrival timestamps strictly advance (`landTime + t_j > landTime`). |
| Max landing minute | Up to $\sim 2 \times 10^{14}$ | Exceeds 32-bit `int` ($2.14 \times 10^9$). **Must use 64-bit integers** (`long` / `long long`). |
| Opening time $o_j$, arrival $s$ | $0 \le o_j, s \le 10^9$ | Wait-to-open rule: `landTime = max(arrTime, o[j])`. |

---

## 4. Visual Architecture: Dual-Event-Stream Dijkstra + DSU Range Skip

### Why Naive DSU-Dijkstra Fails (The Subtle Trap!)
In plain range-BFS or unit-edge range-Dijkstra, the first vertex popped claims `[L, R]`. **Why does that break here?**
Suppose strip `1` lands at minute `0` with huge flight time $t_1 = 100$ (arriving at strip `3` at minute `100`), while strip `2` lands at minute `1` with tiny flight time $t_2 = 2$ (arriving at strip `3` at minute `3`).
- Strip `1` launches **before** strip `2`, yet strip `2`'s relay **arrives earlier** (`3 < 100`)!

### The Two-Key Insights That Make It $\mathcal{O}((n + k) \log n)$
1. **Monotonicity of Opening Time:** For any strip $u$, $\text{land}(A) = \max(A, o_u)$ is non-decreasing in arrival time $A$. Therefore, the **globally earliest arrival** reaching strip $u$ **always produces its minimum possible landing time**! Once $u$ sees its earliest arrival, no future (larger) arrival can ever beat it.
2. **Split Events into Two Chronological Min-Heaps:**
   - **`arrPQ` (Arrival Events):** Stores `(arrTime, L, R)` — either a morning plan entry `(minS, x, x)` or a launched relay `(landTime + t_j, L_j, R_j)`.
   - **`landPQ` (Landing Events):** Stores `(landTime, j)` — a claimed strip waiting until `max(arrTime, o_j)` to officially land and launch its own relay.

At every step, pop whichever queue has the **smaller timestamp**:
- If `landPQ.top <= arrPQ.top`: pop `(landTime, j)`, finalize `ans[j] = landTime`, and if $a_j > 0$, push `(landTime + t_j, L_j, R_j)` into `arrPQ`.
- Otherwise: pop `(arrTime, L, R)` from `arrPQ`. Because we always process the globally smallest timestamp first, **every arrival popped from `arrPQ` is guaranteed to be processed in non-decreasing order of `arrTime`!** Jump across **unclaimed** strips in `[L, R]` using DSU `parent[u] = find(u + 1)`, mark each claimed permanently, and push `(max(arrTime, o[u]), u)` into `landPQ`.

```text
  Morning Plan (minS[x], x, x) ──► ┌──────────────────────────┐
                                   │ arrPQ (arrTime, L, R)    │
  Relays (d[j] + t[j], L, R)  ───► └────────────┬─────────────┘
                                                │ pop smallest arrTime
                                                ▼
                                   DSU finds each UNCLAIMED u in [L..R]
                                   marks u claimed: parent[u] = find(u + 1)
                                                │
                                                ▼ push (max(arrTime, o[u]), u)
                                   ┌──────────────────────────┐
                                   │ landPQ (landTime, u)     │
                                   └────────────┬─────────────┘
                                                │ pop smallest landTime
                                                ▼
                                   ans[u] = landTime; push relay to arrPQ!
```

Every strip $u \in [1..n]$ is claimed by DSU **at most once**, pushed into `landPQ` **at most once**, and launches **at most one** interval into `arrPQ`!

---

## 5. Flowchart of Optimal Solution

```mermaid
flowchart TD
    Start(["Start: Read n, k, strips[1..n], plans"]) --> Init["Precompute minPlan[x] = min(s) for each x; Init DSU parent[1..n+1] = i; Push (minPlan[x], x, x) to arrPQ"]
    Init --> Loop{"arrPQ or landPQ non-empty?"}
    Loop -- "No" --> Collect["Scan ans[1..n]: count reached != -1, track latestTime & smallest-ID latestStrip"]
    Collect --> End(["Print ans[1..n] and 'reached latestStrip'"])

    Loop -- "Yes" --> Cmp{"landPQ non-empty AND (arrPQ empty OR landPQ.top <= arrPQ.top)?"}
    Cmp -- "Yes (Landing Event)" --> PopLand["Pop (landTime, j) from landPQ; ans[j] = landTime"]
    PopLand --> HasReach{"a[j] > 0?"}
    HasReach -- "Yes" --> PushArr["Push (landTime + t[j], max(1, j - a[j]), min(n, j + a[j])) to arrPQ"] --> Loop
    HasReach -- "No" --> Loop

    Cmp -- "No (Arrival Event)" --> PopArr["Pop (arrTime, L, R) from arrPQ; u = find(L)"]
    PopArr --> DSUCheck{"u <= R?"}
    DSUCheck -- "No" --> Loop
    DSUCheck -- "Yes" --> Claim["parent[u] = find(u + 1); Push (max(arrTime, o[u]), u) to landPQ; u = parent[u]"] --> DSUCheck

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style PopLand fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Claim fill:#2E7D32,stroke:#1B5E20,color:#fff
    style End fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (Sample Testcase 0)

Input: $n = 6, k = 1$, plan `(1, 0)`, strips:
`1:(2,3,0), 2:(1,5,6), 3:(1,2,0), 4:(2,1,0), 5:(1,4,0), 6:(1,2,0)`.

| Step | Event Popped | Queue | DSU Claims Made | Pushes Triggered | `ans[1..6]` |
| :---: | :--- | :---: | :--- | :--- | :--- |
| Init | — | — | none | `arrPQ.push(0, 1, 1)` | `[-1,-1,-1,-1,-1,-1]` |
| 1 | `(0, 1, 1)` | `arrPQ` | `1` (`parent[1]=2`) | `landPQ.push(max(0,0)=0, 1)` | `[-1,-1,-1,-1,-1,-1]` |
| 2 | `(0, 1)` | `landPQ` | — | `ans[1]=0`; `arrPQ.push(0+3=3, 1, 3)` | `[0,-1,-1,-1,-1,-1]` |
| 3 | `(3, 1, 3)` | `arrPQ` | `2` (`parent[2]=3`), `3` (`parent[3]=4`) | `landPQ.push(6, 2)`, `landPQ.push(3, 3)` | `[0,-1,-1,-1,-1,-1]` |
| 4 | `(3, 3)` | `landPQ` | — | `ans[3]=3`; `arrPQ.push(3+2=5, 2, 4)` | `[0,-1,3,-1,-1,-1]` |
| 5 | `(5, 2, 4)` | `arrPQ` | `4` (`parent[4]=5`) (skips `2, 3`) | `landPQ.push(max(5,0)=5, 4)` | `[0,-1,3,-1,-1,-1]` |
| 6 | `(5, 4)` | `landPQ` | — | `ans[4]=5`; `arrPQ.push(5+1=6, 2, 6)` | `[0,-1,3,5,-1,-1]` |
| 7 | `(6, 2)` | `landPQ` | — | `ans[2]=6`; `arrPQ.push(6+5=11, 1, 3)` | `[0,6,3,5,-1,-1]` |
| 8 | `(6, 2, 6)` | `arrPQ` | `5`, `6` (`parent[5]=parent[6]=7`) | `landPQ.push(6, 5)`, `landPQ.push(6, 6)` | `[0,6,3,5,-1,-1]` |
| 9 | `(6, 5)` | `landPQ` | — | `ans[5]=6`; `arrPQ.push(10, 4, 6)` | `[0,6,3,5,6,-1]` |
| 10 | `(6, 6)` | `landPQ` | — | `ans[6]=6`; `arrPQ.push(8, 5, 6)` | `[0,6,3,5,6,6]` |
| 11–13 | `(8,5,6), (10,4,6), (11,1,3)` | `arrPQ` | All skipped (`find >= 7`) | — | **`[0,6,3,5,6,6]`** |

Summary: `6` strips reached; latest minute is `6` (strips `2, 5, 6` tie $\implies$ smallest strip **`2`**).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Explicit Edge Graph + Standard Dijkstra ($\mathcal{O}(n^2 \log n)$ Time, $\mathcal{O}(n^2)$ Space)
- **Concept:** Construct explicit directed edges `j -> u` with flight duration `t[j]` for every $u \in [\max(1, j - a[j]), \min(n, j + a[j])]$, then run standard Dijkstra starting from morning plan arrivals.
- **Why it fails:** Up to $4 \times 10^{10}$ edges cause immediate **Memory Limit Exceeded** and **Time Limit Exceeded**.
- **Pseudocode:**
```text
function solve_Naive(n, k, strips, plans):
    adj = list of n+1 empty lists
    for j from 1 to n:
        if strips[j].a > 0:
            for u from max(1, j - strips[j].a) to min(n, j + strips[j].a):
                if u != j:
                    adj[j].append((u, strips[j].t))

    dist = [INF] * (n + 1)
    pq = MinHeap()
    for (x, s) in plans:
        land = max(s, strips[x].o)
        if land < dist[x]:
            dist[x] = land
            pq.push((land, x))

    while pq not empty:
        (d, j) = pq.pop()
        if d != dist[j]: continue
        for (u, w) in adj[j]:
            nd = max(d + w, strips[u].o)
            if nd < dist[u]:
                dist[u] = nd
                pq.push((nd, u))
    return formatOutput(dist)
```

---

### Method 2: Better — Implicit-Range Dijkstra ($\mathcal{O}(n^2 \log n)$ Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Eliminate the $\mathcal{O}(n^2)$ adjacency list by iterating `for u = max(1, j - a[j]) .. min(n, j + a[j])` directly on the fly when node `j` pops from the heap.
- **Why it still TLEs:** A strip with $a_j = n$ still scans all $n$ targets, and $n$ such strips still perform $n^2$ edge relaxations.
- **Pseudocode:**
```text
function solve_Better(n, k, strips, plans):
    dist = [INF] * (n + 1)
    pq = MinHeap()
    for (x, s) in plans:
        land = max(s, strips[x].o)
        if land < dist[x]:
            dist[x] = land
            pq.push((land, x))

    while pq not empty:
        (d, j) = pq.pop()
        if d != dist[j]: continue
        if strips[j].a == 0: continue
        for u from max(1, j - strips[j].a) to min(n, j + strips[j].a):
            nd = max(d + strips[j].t, strips[u].o)
            if nd < dist[u]:
                dist[u] = nd
                pq.push((nd, u))
    return formatOutput(dist)
```

---

### Method 3: Pro — Dual-Event-Stream (`arrPQ` + `landPQ`) + DSU Next-Unclaimed ($\mathcal{O}((n + k) \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Separate **arrival time** (`arrPQ`) from **waiting-to-open landing time** (`landPQ`). Because events pop in chronological order across both heaps, `arrPQ` reveals arrivals in strictly non-decreasing timestamp order, so the **first** arrival to reach any strip $u$ via DSU `find(L)` permanently finalizes `u`'s earliest arrival and landing minute!
- **Pseudocode:**
```text
function solve_Pro(n, k, strips, plans):
    minPlan = [INF] * (n + 1)
    for (x, s) in plans:
        minPlan[x] = min(minPlan[x], s)

    parent = [0, 1, 2, ..., n + 1]   // DSU next-unclaimed strip
    arrPQ = MinHeap()                // (arrTime, L, R)
    landPQ = MinHeap()               // (landTime, strip)

    for x from 1 to n:
        if minPlan[x] < INF:
            arrPQ.push((minPlan[x], x, x))

    ans = [-1] * (n + 1)
    while arrPQ not empty OR landPQ not empty:
        if landPQ not empty AND (arrPQ empty OR landPQ.top().time <= arrPQ.top().time):
            (landTime, j) = landPQ.pop()
            ans[j] = landTime
            if strips[j].a > 0:
                arrPQ.push((landTime + strips[j].t, max(1, j - strips[j].a), min(n, j + strips[j].a)))
        else:
            (arrTime, L, R) = arrPQ.pop()
            u = find(L)
            while u <= R:
                parent[u] = find(u + 1)      // Claim u forever
                landPQ.push((max(arrTime, strips[u].o), u))
                u = parent[u]

    return formatOutput(ans)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner to read ~10^6 numbers quickly without TLE
    static final class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[1 << 16];
        private int ptr = 0, len = 0;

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

    // Iterative path-compression DSU: maps claimed indices to the next unclaimed strip
    static int findNext(int[] parent, int x) {
        int root = x;
        while (parent[root] != root) {
            root = parent[root];
        }
        int curr = x;
        while (curr != root) {
            int nxt = parent[curr];
            parent[curr] = root;
            curr = nxt;
        }
        return root;
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int n = fs.nextInt();
        int k = fs.nextInt();

        // Step 1: Read strip properties (reach a, flight time t, opening minute o)
        int[] a = new int[n + 1];
        long[] t = new long[n + 1];
        long[] o = new long[n + 1];
        for (int j = 1; j <= n; j++) {
            a[j] = fs.nextInt();
            t[j] = fs.nextLong();
            o[j] = fs.nextLong();
        }

        // Step 2: Keep only the earliest planned direct arrival per strip
        final long INF = Long.MAX_VALUE / 4;
        long[] minPlan = new long[n + 1];
        Arrays.fill(minPlan, INF);
        for (int i = 0; i < k; i++) {
            int x = fs.nextInt();
            long s = fs.nextLong();
            if (s < minPlan[x]) {
                minPlan[x] = s;
            }
        }

        // Step 3: Initialize DSU over 1..n+1 (n+1 acts as a sentinel past the east end)
        int[] parent = new int[n + 2];
        for (int i = 1; i <= n + 1; i++) {
            parent[i] = i;
        }

        // Step 4: Primitive array min-heaps to avoid object allocation overhead
        // Max entries: arrPQ <= 2*n (at most n morning plans + n relays), landPQ <= n
        long[] arrT = new long[2 * n + 5];
        int[] arrL = new int[2 * n + 5];
        int[] arrR = new int[2 * n + 5];
        int arrSize = 0;

        long[] landT = new long[n + 5];
        int[] landU = new int[n + 5];
        int landSize = 0;

        // Seed arrPQ with earliest morning plan arrivals
        for (int x = 1; x <= n; x++) {
            if (minPlan[x] < INF) {
                int idx = arrSize++;
                arrT[idx] = minPlan[x];
                arrL[idx] = x;
                arrR[idx] = x;
                while (idx > 0) {
                    int p = (idx - 1) >>> 1;
                    if (arrT[idx] < arrT[p]) {
                        long tt = arrT[idx]; arrT[idx] = arrT[p]; arrT[p] = tt;
                        int tl = arrL[idx]; arrL[idx] = arrL[p]; arrL[p] = tl;
                        int tr = arrR[idx]; arrR[idx] = arrR[p]; arrR[p] = tr;
                        idx = p;
                    } else break;
                }
            }
        }

        long[] ans = new long[n + 1];
        Arrays.fill(ans, -1L);

        // Step 5: Process events in globally non-decreasing chronological order
        while (arrSize > 0 || landSize > 0) {
            boolean processLanding = landSize > 0 && (arrSize == 0 || landT[0] <= arrT[0]);

            if (processLanding) {
                // Pop earliest landing event from landPQ
                long curLand = landT[0];
                int j = landU[0];
                landSize--;
                if (landSize > 0) {
                    landT[0] = landT[landSize];
                    landU[0] = landU[landSize];
                    int idx = 0;
                    while (true) {
                        int best = idx;
                        int left = 2 * idx + 1, right = 2 * idx + 2;
                        if (left < landSize && landT[left] < landT[best]) best = left;
                        if (right < landSize && landT[right] < landT[best]) best = right;
                        if (best != idx) {
                            long tt = landT[idx]; landT[idx] = landT[best]; landT[best] = tt;
                            int tu = landU[idx]; landU[idx] = landU[best]; landU[best] = tu;
                            idx = best;
                        } else break;
                    }
                }

                // Record finalized first landing time for strip j
                ans[j] = curLand;

                // Dispatch relay flights if strip j has positive reach
                if (a[j] > 0) {
                    int L = Math.max(1, j - a[j]);
                    int R = Math.min(n, j + a[j]);
                    long nextArr = curLand + t[j];

                    int idx = arrSize++;
                    arrT[idx] = nextArr;
                    arrL[idx] = L;
                    arrR[idx] = R;
                    while (idx > 0) {
                        int p = (idx - 1) >>> 1;
                        if (arrT[idx] < arrT[p]) {
                            long tt = arrT[idx]; arrT[idx] = arrT[p]; arrT[p] = tt;
                            int tl = arrL[idx]; arrL[idx] = arrL[p]; arrL[p] = tl;
                            int tr = arrR[idx]; arrR[idx] = arrR[p]; arrR[p] = tr;
                            idx = p;
                        } else break;
                    }
                }
            } else {
                // Pop earliest arrival interval [L, R] from arrPQ
                long curArr = arrT[0];
                int L = arrL[0];
                int R = arrR[0];
                arrSize--;
                if (arrSize > 0) {
                    arrT[0] = arrT[arrSize];
                    arrL[0] = arrL[arrSize];
                    arrR[0] = arrR[arrSize];
                    int idx = 0;
                    while (true) {
                        int best = idx;
                        int left = 2 * idx + 1, right = 2 * idx + 2;
                        if (left < arrSize && arrT[left] < arrT[best]) best = left;
                        if (right < arrSize && arrT[right] < arrT[best]) best = right;
                        if (best != idx) {
                            long tt = arrT[idx]; arrT[idx] = arrT[best]; arrT[best] = tt;
                            int tl = arrL[idx]; arrL[idx] = arrL[best]; arrL[best] = tl;
                            int tr = arrR[idx]; arrR[idx] = arrR[best]; arrR[best] = tr;
                            idx = best;
                        } else break;
                    }
                }

                // Jump across only unclaimed strips in [L, R] via DSU
                int u = findNext(parent, L);
                while (u <= R) {
                    // Claim strip u permanently by pointing it to the next unclaimed strip
                    int nxt = findNext(parent, u + 1);
                    parent[u] = nxt;

                    // Compute strip u's landing minute (wait for opening minute o[u] if needed)
                    long nextLand = Math.max(curArr, o[u]);

                    // Push (nextLand, u) into landPQ
                    int idx = landSize++;
                    landT[idx] = nextLand;
                    landU[idx] = u;
                    while (idx > 0) {
                        int p = (idx - 1) >>> 1;
                        if (landT[idx] < landT[p]) {
                            long tt = landT[idx]; landT[idx] = landT[p]; landT[p] = tt;
                            int tu = landU[idx]; landU[idx] = landU[p]; landU[p] = tu;
                            idx = p;
                        } else break;
                    }

                    u = nxt;
                }
            }
        }

        // Step 6: Build output line 1 and summary metrics for line 2
        StringBuilder sb = new StringBuilder(n * 8);
        int reached = 0;
        long latestTime = -1;
        int latestStrip = -1;

        for (int j = 1; j <= n; j++) {
            if (j > 1) sb.append(' ');
            sb.append(ans[j]);
            if (ans[j] != -1) {
                reached++;
                if (ans[j] > latestTime) {
                    latestTime = ans[j];
                    latestStrip = j;
                }
            }
        }
        sb.append('\n').append(reached).append(' ').append(latestStrip).append('\n');
        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys
import heapq


def solve() -> None:
    # Step 1: Read all whitespace-separated integers quickly from standard input
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = map(int, data)
    n = next(it)
    k = next(it)

    # Step 2: Store strip properties (1-indexed)
    a = [0] * (n + 1)
    t = [0] * (n + 1)
    o = [0] * (n + 1)
    for j in range(1, n + 1):
        a[j] = next(it)
        t[j] = next(it)
        o[j] = next(it)

    # Step 3: Deduplicate morning plan arrivals by taking minimum planned minute per strip
    INF = 10**20
    min_plan = [INF] * (n + 1)
    for _ in range(k):
        x = next(it)
        s = next(it)
        if s < min_plan[x]:
            min_plan[x] = s

    # Step 4: Iterative path-compression DSU over 1..n+1 (avoids recursion overhead/limits)
    parent = list(range(n + 2))

    def find_next(x: int) -> int:
        root = x
        while parent[root] != root:
            root = parent[root]
        while x != root:
            nxt = parent[x]
            parent[x] = root
            x = nxt
        return root

    # Step 5: Seed arr_pq with (arrival_time, left_bound, right_bound)
    arr_pq: list[tuple[int, int, int]] = []
    for x in range(1, n + 1):
        if min_plan[x] < INF:
            heapq.heappush(arr_pq, (min_plan[x], x, x))

    land_pq: list[tuple[int, int]] = []  # (landing_time, strip_index)
    ans = [-1] * (n + 1)

    # Step 6: Simulate chronological arrivals and landings via two min-heaps
    while arr_pq or land_pq:
        if land_pq and (not arr_pq or land_pq[0][0] <= arr_pq[0][0]):
            # Landing event occurs first (or simultaneously) -> finalize strip j
            cur_land, j = heapq.heappop(land_pq)
            ans[j] = cur_land

            # Schedule relay flight arrival across [j - a[j], j + a[j]]
            reach = a[j]
            if reach > 0:
                left = j - reach if j - reach > 1 else 1
                right = j + reach if j + reach < n else n
                heapq.heappush(arr_pq, (cur_land + t[j], left, right))
        else:
            # Arrival event occurs first -> claim all unclaimed strips in [left, right]
            cur_arr, left, right = heapq.heappop(arr_pq)
            u = find_next(left)
            while u <= right:
                nxt = find_next(u + 1)
                parent[u] = nxt  # Permanently mark u as claimed

                # Wait until opening minute o[u] if arriving early
                land_time = cur_arr if cur_arr >= o[u] else o[u]
                heapq.heappush(land_pq, (land_time, u))
                u = nxt

    # Step 7: Compute reached strip count and latest landing (smallest index on ties)
    reached = 0
    latest_time = -1
    latest_strip = -1
    for j in range(1, n + 1):
        val = ans[j]
        if val != -1:
            reached += 1
            if val > latest_time:
                latest_time = val
                latest_strip = j

    # Step 8: Emit both output lines
    out_line1 = " ".join(str(ans[j]) for j in range(1, n + 1))
    sys.stdout.write(f"{out_line1}\n{reached} {latest_strip}\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    long long time;
    int l;
    int r;
} ArrEvent;

typedef struct {
    long long time;
    int u;
} LandEvent;

// Fast buffered integer reader over stdin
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

// Iterative path-compression DSU: jumps directly to next unclaimed strip
static int findNext(int* parent, int x) {
    int root = x;
    while (parent[root] != root) {
        root = parent[root];
    }
    int curr = x;
    while (curr != root) {
        int nxt = parent[curr];
        parent[curr] = root;
        curr = nxt;
    }
    return root;
}

static void pushArr(ArrEvent* heap, int* size, long long time, int l, int r) {
    int i = (*size)++;
    heap[i].time = time;
    heap[i].l = l;
    heap[i].r = r;
    while (i > 0) {
        int p = (i - 1) >> 1;
        if (heap[i].time < heap[p].time) {
            ArrEvent tmp = heap[i];
            heap[i] = heap[p];
            heap[p] = tmp;
            i = p;
        } else {
            break;
        }
    }
}

static ArrEvent popArr(ArrEvent* heap, int* size) {
    ArrEvent top = heap[0];
    heap[0] = heap[--(*size)];
    int n = *size;
    int i = 0;
    while (1) {
        int best = i;
        int left = 2 * i + 1;
        int right = 2 * i + 2;
        if (left < n && heap[left].time < heap[best].time) best = left;
        if (right < n && heap[right].time < heap[best].time) best = right;
        if (best != i) {
            ArrEvent tmp = heap[i];
            heap[i] = heap[best];
            heap[best] = tmp;
            i = best;
        } else {
            break;
        }
    }
    return top;
}

static void pushLand(LandEvent* heap, int* size, long long time, int u) {
    int i = (*size)++;
    heap[i].time = time;
    heap[i].u = u;
    while (i > 0) {
        int p = (i - 1) >> 1;
        if (heap[i].time < heap[p].time) {
            LandEvent tmp = heap[i];
            heap[i] = heap[p];
            heap[p] = tmp;
            i = p;
        } else {
            break;
        }
    }
}

static LandEvent popLand(LandEvent* heap, int* size) {
    LandEvent top = heap[0];
    heap[0] = heap[--(*size)];
    int n = *size;
    int i = 0;
    while (1) {
        int best = i;
        int left = 2 * i + 1;
        int right = 2 * i + 2;
        if (left < n && heap[left].time < heap[best].time) best = left;
        if (right < n && heap[right].time < heap[best].time) best = right;
        if (best != i) {
            LandEvent tmp = heap[i];
            heap[i] = heap[best];
            heap[best] = tmp;
            i = best;
        } else {
            break;
        }
    }
    return top;
}

int main(void) {
    int n = (int)nextLL();
    int k = (int)nextLL();

    // Step 1: Allocate arrays for strip definitions, plans, DSU, and both heaps
    int* a = (int*)malloc((size_t)(n + 1) * sizeof(int));
    long long* t = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* o = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* minPlan = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* ans = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    int* parent = (int*)malloc((size_t)(n + 2) * sizeof(int));

    ArrEvent* arrPQ = (ArrEvent*)malloc((size_t)(2 * n + 5) * sizeof(ArrEvent));
    LandEvent* landPQ = (LandEvent*)malloc((size_t)(n + 5) * sizeof(LandEvent));
    int arrSize = 0, landSize = 0;

    const long long INF = (long long)4e18;

    // Step 2: Read strip parameters and initialize DSU / answers
    for (int j = 1; j <= n; j++) {
        a[j] = (int)nextLL();
        t[j] = nextLL();
        o[j] = nextLL();
        minPlan[j] = INF;
        ans[j] = -1;
        parent[j] = j;
    }
    parent[n + 1] = n + 1;

    // Step 3: Aggregate earliest morning arrival per strip
    for (int i = 0; i < k; i++) {
        int x = (int)nextLL();
        long long s = nextLL();
        if (s < minPlan[x]) minPlan[x] = s;
    }

    for (int x = 1; x <= n; x++) {
        if (minPlan[x] < INF) {
            pushArr(arrPQ, &arrSize, minPlan[x], x, x);
        }
    }

    // Step 4: Dual-heap chronological event loop
    while (arrSize > 0 || landSize > 0) {
        if (landSize > 0 && (arrSize == 0 || landPQ[0].time <= arrPQ[0].time)) {
            // Strip j officially lands at cur.time and triggers relay flights
            LandEvent cur = popLand(landPQ, &landSize);
            int j = cur.u;
            ans[j] = cur.time;

            if (a[j] > 0) {
                int L = j - a[j];
                if (L < 1) L = 1;
                int R = j + a[j];
                if (R > n) R = n;
                pushArr(arrPQ, &arrSize, cur.time + t[j], L, R);
            }
        } else {
            // Arrival wave reaches interval [L, R]; claim only unclaimed strips
            ArrEvent cur = popArr(arrPQ, &arrSize);
            int u = findNext(parent, cur.l);
            while (u <= cur.r) {
                int nxt = findNext(parent, u + 1);
                parent[u] = nxt;

                long long landTime = (cur.time >= o[u]) ? cur.time : o[u];
                pushLand(landPQ, &landSize, landTime, u);
                u = nxt;
            }
        }
    }

    // Step 5: Compute summary values and print results
    int reached = 0;
    long long latestTime = -1;
    int latestStrip = -1;

    for (int j = 1; j <= n; j++) {
        if (j > 1) putchar(' ');
        printf("%lld", ans[j]);
        if (ans[j] != -1) {
            reached++;
            if (ans[j] > latestTime) {
                latestTime = ans[j];
                latestStrip = j;
            }
        }
    }
    printf("\n%d %d\n", reached, latestStrip);

    // Step 6: Clean up heap allocations
    free(a);
    free(t);
    free(o);
    free(minPlan);
    free(ans);
    free(parent);
    free(arrPQ);
    free(landPQ);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

struct ArrEvent {
    long long time;
    int l, r;
    // Invert comparison so priority_queue pops smallest arrival time first
    bool operator>(const ArrEvent& other) const {
        return time > other.time;
    }
};

struct LandEvent {
    long long time;
    int u;
    bool operator>(const LandEvent& other) const {
        return time > other.time;
    }
};

// Iterative path-compression DSU: jumps past already-claimed strips
int findNext(vector<int>& parent, int x) {
    int root = x;
    while (parent[root] != root) {
        root = parent[root];
    }
    int curr = x;
    while (curr != root) {
        int nxt = parent[curr];
        parent[curr] = root;
        curr = nxt;
    }
    return root;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    if (!(cin >> n >> k)) return 0;

    // Step 1: Read strip reach, flight time, and opening minute
    vector<int> a(n + 1);
    vector<long long> t(n + 1), o(n + 1);
    for (int j = 1; j <= n; j++) {
        cin >> a[j] >> t[j] >> o[j];
    }

    // Step 2: Keep earliest morning arrival per strip
    const long long INF = (long long)4e18;
    vector<long long> minPlan(n + 1, INF);
    for (int i = 0; i < k; i++) {
        int x;
        long long s;
        cin >> x >> s;
        if (s < minPlan[x]) {
            minPlan[x] = s;
        }
    }

    // Step 3: Initialize DSU and dual min-heaps
    vector<int> parent(n + 2);
    for (int i = 1; i <= n + 1; i++) {
        parent[i] = i;
    }

    priority_queue<ArrEvent, vector<ArrEvent>, greater<ArrEvent>> arrPQ;
    priority_queue<LandEvent, vector<LandEvent>, greater<LandEvent>> landPQ;

    for (int x = 1; x <= n; x++) {
        if (minPlan[x] < INF) {
            arrPQ.push({minPlan[x], x, x});
        }
    }

    vector<long long> ans(n + 1, -1);

    // Step 4: Chronological event loop across arrivals and landings
    while (!arrPQ.empty() || !landPQ.empty()) {
        if (!landPQ.empty() && (arrPQ.empty() || landPQ.top().time <= arrPQ.top().time)) {
            // Strip j lands and immediately launches relay flights
            auto [curLand, j] = landPQ.top();
            landPQ.pop();

            ans[j] = curLand;
            if (a[j] > 0) {
                int L = max(1, j - a[j]);
                int R = min(n, j + a[j]);
                arrPQ.push({curLand + t[j], L, R});
            }
        } else {
            // Arrival reaches [L, R]; claim each unclaimed strip once via DSU
            auto [curArr, L, R] = arrPQ.top();
            arrPQ.pop();

            int u = findNext(parent, L);
            while (u <= R) {
                int nxt = findNext(parent, u + 1);
                parent[u] = nxt;
                landPQ.push({max(curArr, o[u]), u});
                u = nxt;
            }
        }
    }

    // Step 5: Compute summary line and print answers
    int reached = 0;
    long long latestTime = -1;
    int latestStrip = -1;

    for (int j = 1; j <= n; j++) {
        if (j > 1) cout << ' ';
        cout << ans[j];
        if (ans[j] != -1) {
            reached++;
            if (ans[j] > latestTime) {
                latestTime = ans[j];
                latestStrip = j;
            }
        }
    }
    cout << '\n' << reached << ' ' << latestStrip << '\n';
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
    // Fast byte-buffered stdin reader compatible with Mono C# (mcs 5.4)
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

    // Iterative path-compression DSU over 1..n+1
    private static int FindNext(int[] parent, int x) {
        int root = x;
        while (parent[root] != root) {
            root = parent[root];
        }
        int curr = x;
        while (curr != root) {
            int nxt = parent[curr];
            parent[curr] = root;
            curr = nxt;
        }
        return root;
    }

    static void Main(String[] args) {
        int n = (int)NextLong();
        int k = (int)NextLong();

        // Step 1: Read strip reach, flight time, and opening time
        int[] a = new int[n + 1];
        long[] t = new long[n + 1];
        long[] o = new long[n + 1];
        for (int j = 1; j <= n; j++) {
            a[j] = (int)NextLong();
            t[j] = NextLong();
            o[j] = NextLong();
        }

        // Step 2: Deduplicate morning arrivals per strip by taking minimum s
        const long INF = long.MaxValue / 4;
        long[] minPlan = new long[n + 1];
        for (int i = 1; i <= n; i++) minPlan[i] = INF;

        for (int i = 0; i < k; i++) {
            int x = (int)NextLong();
            long s = NextLong();
            if (s < minPlan[x]) minPlan[x] = s;
        }

        // Step 3: Initialize DSU over 1..n+1
        int[] parent = new int[n + 2];
        for (int i = 1; i <= n + 1; i++) parent[i] = i;

        // Step 4: Custom parallel-array MinHeaps (compatible with Mono C# 5.4)
        long[] arrT = new long[2 * n + 5];
        int[] arrL = new int[2 * n + 5];
        int[] arrR = new int[2 * n + 5];
        int arrSize = 0;

        long[] landT = new long[n + 5];
        int[] landU = new int[n + 5];
        int landSize = 0;

        for (int x = 1; x <= n; x++) {
            if (minPlan[x] < INF) {
                int idx = arrSize++;
                arrT[idx] = minPlan[x];
                arrL[idx] = x;
                arrR[idx] = x;
                while (idx > 0) {
                    int p = (idx - 1) >> 1;
                    if (arrT[idx] < arrT[p]) {
                        long tt = arrT[idx]; arrT[idx] = arrT[p]; arrT[p] = tt;
                        int tl = arrL[idx]; arrL[idx] = arrL[p]; arrL[p] = tl;
                        int tr = arrR[idx]; arrR[idx] = arrR[p]; arrR[p] = tr;
                        idx = p;
                    } else break;
                }
            }
        }

        long[] ans = new long[n + 1];
        for (int j = 1; j <= n; j++) ans[j] = -1;

        // Step 5: Process events in chronological order
        while (arrSize > 0 || landSize > 0) {
            bool takeLand = landSize > 0 && (arrSize == 0 || landT[0] <= arrT[0]);

            if (takeLand) {
                // Pop earliest landing from landPQ
                long curLand = landT[0];
                int j = landU[0];
                landSize--;
                if (landSize > 0) {
                    landT[0] = landT[landSize];
                    landU[0] = landU[landSize];
                    int idx = 0;
                    while (true) {
                        int best = idx;
                        int left = 2 * idx + 1, right = 2 * idx + 2;
                        if (left < landSize && landT[left] < landT[best]) best = left;
                        if (right < landSize && landT[right] < landT[best]) best = right;
                        if (best != idx) {
                            long tt = landT[idx]; landT[idx] = landT[best]; landT[best] = tt;
                            int tu = landU[idx]; landU[idx] = landU[best]; landU[best] = tu;
                            idx = best;
                        } else break;
                    }
                }

                ans[j] = curLand;

                // Push outgoing relay arrival wave if strip j has positive reach
                if (a[j] > 0) {
                    int L = Math.Max(1, j - a[j]);
                    int R = Math.Min(n, j + a[j]);
                    long nextArr = curLand + t[j];

                    int idx = arrSize++;
                    arrT[idx] = nextArr;
                    arrL[idx] = L;
                    arrR[idx] = R;
                    while (idx > 0) {
                        int p = (idx - 1) >> 1;
                        if (arrT[idx] < arrT[p]) {
                            long tt = arrT[idx]; arrT[idx] = arrT[p]; arrT[p] = tt;
                            int tl = arrL[idx]; arrL[idx] = arrL[p]; arrL[p] = tl;
                            int tr = arrR[idx]; arrR[idx] = arrR[p]; arrR[p] = tr;
                            idx = p;
                        } else break;
                    }
                }
            } else {
                // Pop earliest arrival interval [L, R] from arrPQ
                long curArr = arrT[0];
                int L = arrL[0];
                int R = arrR[0];
                arrSize--;
                if (arrSize > 0) {
                    arrT[0] = arrT[arrSize];
                    arrL[0] = arrL[arrSize];
                    arrR[0] = arrR[arrSize];
                    int idx = 0;
                    while (true) {
                        int best = idx;
                        int left = 2 * idx + 1, right = 2 * idx + 2;
                        if (left < arrSize && arrT[left] < arrT[best]) best = left;
                        if (right < arrSize && arrT[right] < arrT[best]) best = right;
                        if (best != idx) {
                            long tt = arrT[idx]; arrT[idx] = arrT[best]; arrT[best] = tt;
                            int tl = arrL[idx]; arrL[idx] = arrL[best]; arrL[best] = tl;
                            int tr = arrR[idx]; arrR[idx] = arrR[best]; arrR[best] = tr;
                            idx = best;
                        } else break;
                    }
                }

                // Walk unclaimed strips in [L, R] using DSU skip
                int u = FindNext(parent, L);
                while (u <= R) {
                    int nxt = FindNext(parent, u + 1);
                    parent[u] = nxt;

                    long nextLand = Math.Max(curArr, o[u]);
                    int idx = landSize++;
                    landT[idx] = nextLand;
                    landU[idx] = u;
                    while (idx > 0) {
                        int p = (idx - 1) >> 1;
                        if (landT[idx] < landT[p]) {
                            long tt = landT[idx]; landT[idx] = landT[p]; landT[p] = tt;
                            int tu = landU[idx]; landU[idx] = landU[p]; landU[p] = tu;
                            idx = p;
                        } else break;
                    }

                    u = nxt;
                }
            }
        }

        // Step 6: Format both output lines efficiently
        StringBuilder sb = new StringBuilder(n * 8);
        int reached = 0;
        long latestTime = -1;
        int latestStrip = -1;

        for (int j = 1; j <= n; j++) {
            if (j > 1) sb.Append(' ');
            sb.Append(ans[j]);
            if (ans[j] != -1) {
                reached++;
                if (ans[j] > latestTime) {
                    latestTime = ans[j];
                    latestStrip = j;
                }
            }
        }
        sb.Append('\n').Append(reached).Append(' ').Append(latestStrip).Append('\n');
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    // Step 1: Zero-allocation integer scanner over input string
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

    const n = nextInt();
    if (n === -1) return;
    const k = nextInt();

    // Step 2: Store strip properties in typed arrays (Float64 holds exact ints up to 9e15)
    const a = new Int32Array(n + 1);
    const t = new Float64Array(n + 1);
    const o = new Float64Array(n + 1);
    for (let j = 1; j <= n; j++) {
        a[j] = nextInt();
        t[j] = nextInt();
        o[j] = nextInt();
    }

    // Step 3: Keep only the earliest planned arrival per strip
    const INF = 1e18;
    const minPlan = new Float64Array(n + 1);
    minPlan.fill(INF);
    for (let i = 0; i < k; i++) {
        const x = nextInt();
        const s = nextInt();
        if (s < minPlan[x]) minPlan[x] = s;
    }

    // Step 4: DSU next-unclaimed parent array over 1..n+1
    const parent = new Int32Array(n + 2);
    for (let i = 1; i <= n + 1; i++) parent[i] = i;

    function findNext(x) {
        let root = x;
        while (parent[root] !== root) root = parent[root];
        let curr = x;
        while (curr !== root) {
            const nxt = parent[curr];
            parent[curr] = root;
            curr = nxt;
        }
        return root;
    }

    // Step 5: Typed-array min-heaps for arrival intervals and pending landings
    const arrT = new Float64Array(2 * n + 5);
    const arrL = new Int32Array(2 * n + 5);
    const arrR = new Int32Array(2 * n + 5);
    let arrSize = 0;

    const landT = new Float64Array(n + 5);
    const landU = new Int32Array(n + 5);
    let landSize = 0;

    function pushArr(time, L, R) {
        let idx = arrSize++;
        arrT[idx] = time;
        arrL[idx] = L;
        arrR[idx] = R;
        while (idx > 0) {
            const p = (idx - 1) >> 1;
            if (arrT[idx] < arrT[p]) {
                let tmp = arrT[idx]; arrT[idx] = arrT[p]; arrT[p] = tmp;
                tmp = arrL[idx]; arrL[idx] = arrL[p]; arrL[p] = tmp;
                tmp = arrR[idx]; arrR[idx] = arrR[p]; arrR[p] = tmp;
                idx = p;
            } else break;
        }
    }

    function pushLand(time, u) {
        let idx = landSize++;
        landT[idx] = time;
        landU[idx] = u;
        while (idx > 0) {
            const p = (idx - 1) >> 1;
            if (landT[idx] < landT[p]) {
                let tmp = landT[idx]; landT[idx] = landT[p]; landT[p] = tmp;
                tmp = landU[idx]; landU[idx] = landU[p]; landU[p] = tmp;
                idx = p;
            } else break;
        }
    }

    // Seed initial morning plan arrivals
    for (let x = 1; x <= n; x++) {
        if (minPlan[x] < INF) pushArr(minPlan[x], x, x);
    }

    const ans = new Float64Array(n + 1);
    ans.fill(-1);

    // Step 6: Process chronological arrivals and landings
    while (arrSize > 0 || landSize > 0) {
        const takeLand = landSize > 0 && (arrSize === 0 || landT[0] <= arrT[0]);

        if (takeLand) {
            const curLand = landT[0];
            const j = landU[0];
            landSize--;
            if (landSize > 0) {
                landT[0] = landT[landSize];
                landU[0] = landU[landSize];
                let idx = 0;
                while (true) {
                    let best = idx;
                    const left = 2 * idx + 1, right = 2 * idx + 2;
                    if (left < landSize && landT[left] < landT[best]) best = left;
                    if (right < landSize && landT[right] < landT[best]) best = right;
                    if (best !== idx) {
                        let tmp = landT[idx]; landT[idx] = landT[best]; landT[best] = tmp;
                        tmp = landU[idx]; landU[idx] = landU[best]; landU[best] = tmp;
                        idx = best;
                    } else break;
                }
            }

            ans[j] = curLand;
            if (a[j] > 0) {
                const L = j - a[j] > 1 ? j - a[j] : 1;
                const R = j + a[j] < n ? j + a[j] : n;
                pushArr(curLand + t[j], L, R);
            }
        } else {
            const curArr = arrT[0];
            const L = arrL[0];
            const R = arrR[0];
            arrSize--;
            if (arrSize > 0) {
                arrT[0] = arrT[arrSize];
                arrL[0] = arrL[arrSize];
                arrR[0] = arrR[arrSize];
                let idx = 0;
                while (true) {
                    let best = idx;
                    const left = 2 * idx + 1, right = 2 * idx + 2;
                    if (left < arrSize && arrT[left] < arrT[best]) best = left;
                    if (right < arrSize && arrT[right] < arrT[best]) best = right;
                    if (best !== idx) {
                        let tmp = arrT[idx]; arrT[idx] = arrT[best]; arrT[best] = tmp;
                        tmp = arrL[idx]; arrL[idx] = arrL[best]; arrL[best] = tmp;
                        tmp = arrR[idx]; arrR[idx] = arrR[best]; arrR[best] = tmp;
                        idx = best;
                    } else break;
                }
            }

            // Visit and permanently claim each unclaimed strip in [L, R]
            let u = findNext(L);
            while (u <= R) {
                const nxt = findNext(u + 1);
                parent[u] = nxt;
                const landTime = curArr >= o[u] ? curArr : o[u];
                pushLand(landTime, u);
                u = nxt;
            }
        }
    }

    // Step 7: Format output lines
    const line1 = new Array(n);
    let reached = 0;
    let latestTime = -1;
    let latestStrip = -1;

    for (let j = 1; j <= n; j++) {
        const val = ans[j];
        line1[j - 1] = val;
        if (val !== -1) {
            reached++;
            if (val > latestTime) {
                latestTime = val;
                latestStrip = j;
            }
        }
    }

    process.stdout.write(line1.join(' ') + '\n' + reached + ' ' + latestStrip + '\n');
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
| **Time Complexity** | $\mathcal{O}((n + k) \log n)$ | Deduplicating morning plans takes $\mathcal{O}(k)$. Each strip is pushed into `arrPQ` (morning or relay) at most twice ($\le 2n$ pushes/pops) and into `landPQ` at most once ($\le n$ pushes/pops), giving $\mathcal{O}(n \log n)$ heap work. Total DSU `findNext` jumps across all `[L, R]` waves are amortized $\mathcal{O}(n \alpha(n))$. |
| **Space Complexity** | $\mathcal{O}(n)$ | Arrays `a, t, o, minPlan, ans, parent` and both min-heaps each occupy $\mathcal{O}(n)$ space ($\le 2n + 5$ entries). |

---

## 10. Edge Cases & Common Pitfalls

1. **Claiming Strips Upon `landPQ` Pop Instead of `arrPQ` Pop:**
   - **Pitfall:** Trying to mark `[L, R]` claimed directly when `landPQ` pops `(landTime, j)` fails when an earlier-landing strip has a longer flight time $t_j$ than a slightly later-landing strip with a tiny $t_{j'}$.
   - **Fix:** Claim strips only when their **earliest arrival** (`arrPQ`) pops.
2. **32-Bit Integer Overflow:**
   - **Pitfall:** Using `int` for `t`, `o`, `s`, or `ans` overflows when chained flight times accumulate up to $2 \times 10^{14}$.
   - **Fix:** Store all minute timestamps in 64-bit types (`long` / `long long` / `Float64Array`).
3. **Recursive DSU Stack Overflow:**
   - **Pitfall:** Recursive `find(x)` on a long claimed chain of length $200{,}000$ triggers `RecursionError` in Python or stack overflow in Java/C#.
   - **Fix:** Always implement iterative path compression!
4. **Java / C# / JS I/O Bottlenecks & Mono Compatibility:**
   - **Pitfall:** Using `Scanner` in Java, `string.split(/\s+/)` in JS, or .NET 6 `PriorityQueue` under `mcs 5.4` (Mono).
   - **Fix:** Use byte-buffered readers and self-contained primitive array heaps.
5. **Ties in Latest Landing Strip:**
   - **Pitfall:** Updating `latestStrip` with `>=` instead of strict `>` picks the largest strip ID instead of the smallest.
   - **Fix:** Iterate $j = 1 \dots n$ and update only on strict `ans[j] > latestTime`.

---

## 11. Key Takeaways & Interview Tips

- Whenever shortest-path transitions along a 1D line depend on **both** a range `[j - a_j, j + a_j]` **and** a source-dependent flight duration `t_j`, think about separating **arrival times** from **node firing times** into two heaps!
- Adding DSU "next-unvisited" (`parent[u] = find(u + 1)`) turns $\mathcal{O}(n^2)$ interval sweeps into linear $\mathcal{O}(n \alpha(n))$ work without needing a heavy segment tree!
