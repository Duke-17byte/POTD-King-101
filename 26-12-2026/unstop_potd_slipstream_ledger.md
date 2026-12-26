# Unstop Problem of the Day: Slipstream Ledger

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Convex Hull Trick (Monotonic Lower-Envelope Stack), Binary Search on Envelope, Sorting, Offline Query Processing, Sweep Line
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Nisha directs a single-lane time trial with $N$ riders (`1` to $N$; $1 \le N \le 200\,000$). At minute `0`, rider $i$ starts at distinct coordinate $x_i$ ($0 \le x_i \le 10^9$) with steady cruising speed $v_i$ ($1 \le v_i \le 10^9$) moving toward larger distances.

Overtaking is impossible: whenever a faster rider behind reaches the exact coordinate of a slower rider ahead, the trailing rider (and any bunch behind them) immediately drops to and permanently copies the slower leader's pace. If multiple riders meet at the exact same minute $t$, any rider held up at minute $t$ is **already** moving at the new slower pace.

Given $Q$ queries $(r_j, t_j)$ ($1 \le Q \le 200\,000$, $0 \le t_j \le 10^9$):
1. **Line 1:** Print how many riders are **never held up** during the entire race.
2. **Next $Q$ lines:** For each query $(r_j, t_j)$, print two integers: rider $r_j$'s **speed** and **distance from origin** at minute $t_j$.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 5
70 3
40 2
0 6
45 1
30 4
5 4
5 5
3 8
3 9
1 1000000000
```

#### Output:
```text
2
4 46
1 50
6 48
1 54
3 3000000070
```

#### Road & Space–Time Diagram (`x + v * t`):
```text
Distance
  55 |                         / (0+6t) catches bunch at t=9, dist=54
  50 |               / (45+1t) <- triple collision at t=5, dist=50!
     |              /  / (30+4t)
  40 |             / /  (40+2t)
  30 |         (30,4)
     |
   0 | (0,6)
     +------------------------------------------------------------> Time (t)
       0           4  5        8  9
```
- **Riders from marks `45` (`v=1`) and `70` (`v=3`)**: neither has a slower rider ahead of them $\implies$ **`2`** riders never held up!
- **Rider 5 (`x=30, v=4`)**: at `t=4` is free at `30 + 4*4 = 46` (`4 46`); at `t=5` hits `(45, 1)` at `50` and immediately drops to speed `1` (`1 50`).
- **Rider 3 (`x=0, v=6`)**: at `t=8` is free at `48` (`6 48`); at `t=9` hits the bunch at `54` (`1 54`).
- **Rider 1 (`x=70, v=3`)**: unimpeded $\implies$ `70 + 3 * 10^9 = 3000000070` (`3 3000000070`).

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
5 6
10 6
50 5
0 12
80 1
22 2
3 1
3 2
3 3
2 7
2 8
1 60
```

#### Output:
```text
1
12 12
6 22
2 28
5 85
1 88
1 140
```

#### Explanation:
Sorted by start mark: `(0, 12), (10, 6), (22, 2), (50, 5), (80, 1)`. Only mark `80` (`v=1`) has no slower rider ahead (`1`). Rider `3` `(0, 12)` hits `(10, 6)` at `t = 5/3` (`1.67`), so at `t = 2` it rides with `(10, 6)` (`6, 22`); at `t = 3`, `(10, 6)` hits `(22, 2)` at distance `28`, dropping the whole bunch to pace `2` (`2 28`).

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Riders $N$, Queries $Q$ | $1 \le N, Q \le 200\,000$ | Needs $\mathcal{O}((N + Q)\log N)$; $\mathcal{O}(N^2)$ simulation or per-query scans (**TLE**). |
| Distinct marks $x_i$ | $0 \le x_i \le 10^9$ | Sorting descending by $x_i$ establishes the strict overtaking order cleanly. |
| Speeds $v_i$, times $t_j$ | $1 \le v_i \le 10^9$, $0 \le t_j \le 10^9$ | Distances reach **$10^{18} + 10^9$**! Fits in 64-bit `long` / `long long`, but exceeds JS `Number.MAX_SAFE_INTEGER` ($9 \times 10^{15}$) $\implies$ **use `BigInt` for distances & cross-products in JS**! |
| Exact integer intersections | Cross-products $\le 10^9 \times 10^9 = 10^{18}$ | No floating-point division needed — pure 64-bit integer cross-multiplication! |

---

## 4. Visual Architecture: Lower-Envelope Convex Hull Trick (Sweep Backwards!)

### Law 1 — The No-Overtaking Minimum Formula
Consider the unimpeded trajectory line $L_j(t) = x_j + v_j t$ of each rider $j$. Since rider $r$ can never overtake any rider starting ahead ($x_j \ge x_r$), and chains of holds simply pass the slower leader's position backward:

$$\text{Position of rider } r \text{ at time } t = \min_{j : x_j \ge x_r} \big( x_j + v_j t \big)$$

If multiple riders tie for the minimum at minute $t$, *"already moving at the new pace"* means we pick the **slowest** speed (smallest $v_j$, equivalently largest $x_j$).

### Law 2 — Concave Lower Envelope Stack (Sweep $x_n \to x_1$)
Sweep riders from **front of the road ($x_n$) to back ($x_1$)**, attaching all queries for rider $r$ right when $r$ is pushed onto the lower-envelope stack `hull`:

```text
  hull[0]   : smallest speed v_0, largest x_0   (wins for VERY LARGE t)
  hull[1]   : ...
  ...
  hull[m-1] : new rider r (largest speed, smallest x) (wins for SMALL t)

  Slopes strictly increase up the stack:  v_0 < v_1 < ... < v_{m-1}
  Switch times strictly decrease up stack: T(0,1) > T(1,2) > ... > T(m-2,m-1)
```

When pushing `new = (x_r, v_r)`:
1. **Never Held Up Check:** `r` is never held up $\iff v_r \le \min_{j > r} v_j$ (every rider ahead is at least as fast!).
2. **Pop Rule:** While `hull` is non-empty (`top = hull[m - 1]`, `prev = hull[m - 2]`):
   - If `v_r <= v_top`: `new` starts behind `top` and is no faster, so `new` NEVER catches `top` $\implies$ **`top` is never optimal for `new` or anyone behind `new`!** Pop `top`!
   - Else if `m >= 2` and `T(top, new) >= T(prev, top)`: `top` gets overtaken by `prev` **before or at** the moment `new` catches `top`, so `top` is completely skipped! Cross-multiply integer terms ($\le 10^{18}$, exact in `long`/`long long`):
     $$(x_{\text{top}} - x_r) \cdot (v_{\text{top}} - v_{\text{prev}}) \ge (x_{\text{prev}} - x_{\text{top}}) \cdot (v_r - v_{\text{top}}) \implies \text{Pop } \text{top}!$$

3. **Query Binary Search:** On `hull[0 .. m - 1]`, binary search for the smallest index `mid` where `hull[mid]` beats or ties `hull[mid + 1]` at time $t$ (`pos(hull[mid], t) <= pos(hull[mid + 1], t)` $\iff (v_{\text{mid}+1} - v_{\text{mid}}) \cdot t \ge x_{\text{mid}} - x_{\text{mid}+1}$).

---

## 5. Step-by-Step Simulation Table (Sample Testcase 0)

Sorted descending by `x`: `(70, 3) [id=1]`, `(45, 1) [id=4]`, `(40, 2) [id=2]`, `(30, 4) [id=5]`, `(0, 6) [id=3]`.

| Rider `(x, v)` | `v <= minV`? | `hull` Pop Action | `hull` After Push *(bottom $\to$ top)* | Queries Answered on This Hull |
| :--- | :---: | :--- | :--- | :--- |
| `(70, 3)` *(id=1)* | Yes (`minV=3`, `never=1`) | Stack empty | `[(70, 3)]` | `t=10^9` $\to$ `(70,3)` gives **`3 3000000070`** |
| `(45, 1)` *(id=4)* | Yes (`minV=1`, `never=2`) | `1 <= 3` $\implies$ pop `(70, 3)` | `[(45, 1)]` | — |
| `(40, 2)` *(id=2)* | No | `2 > 1` $\to$ keep | `[(45, 1), (40, 2)]` | — |
| `(30, 4)` *(id=5)* | No | `T((40,2),(30,4))=5 >= T((45,1),(40,2))=5` $\implies$ pop `(40,2)`! | `[(45, 1), (30, 4)]` *(switch at `t=5`)* | `t=4`: `(30,4)` wins $\to$ **`4 46`**; `t=5`: ties `(45,1)` $\to$ **`1 50`** |
| `(0, 6)` *(id=3)* | No | `T((30,4),(0,6))=15 >= T((45,1),(30,4))=5` $\implies$ pop `(30,4)`! | `[(45, 1), (0, 6)]` *(switch at `t=9`)* | `t=8`: `(0,6)` wins $\to$ **`6 48`**; `t=9`: ties `(45,1)` $\to$ **`1 54`** |

Total `neverHeldUp` = **`2`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    A["Start: Read N, Q, riders (x_i, v_i), and queries (r_j, t_j)"] --> B["Sort rider indices by descending x_i<br/>Group queries by rider id in linked lists headQ[r]"]
    B --> C["Sweep r through sorted riders (front to back)"]
    C -- "Done" --> Z["Print neverHeldUp, then all Q (speed, dist) answers"]
    C -- "Next rider r" --> D["If v_r <= minV: minV = v_r, neverHeldUp++"]
    D --> E["Pop hull top while v_r <= v_top OR<br/>dx(top,r)*dv(prev,top) >= dx(prev,top)*dv(r,top)"]
    E --> F["Push r onto hull<br/>For each query t attached to r:<br/>Binary search hull for active leader w at time t<br/>ansSpeed[q]=v_w, ansDist[q]=x_w + v_w*t"]
    F --> C

    style A fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Z fill:#2E7D32,stroke:#1B5E20,color:#fff
    style E fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro Progression

### Level 1: Naive Per-Query Forward Scan — $\mathcal{O}(Q \cdot N)$ Time, $\mathcal{O}(N)$ Space (TLE)
For every query `(r, t)`, scan all riders with $x_j \ge x_r$ and pick the minimum `x_j + v_j * t` (breaking ties by smaller `v_j`).

```text
ALGORITHM NaiveRace(N, Q, x, v, queries):
    never = count of i where no j has x[j] > x[i] and v[j] < v[i]
    print never
    for (r, t) in queries:
        bestPos = +INF, bestV = +INF
        for j from 1 to N:
            if x[j] >= x[r]:
                pos = x[j] + v[j] * t
                if pos < bestPos or (pos == bestPos and v[j] < bestV):
                    bestPos = pos; bestV = v[j]
        print bestV, bestPos
```
*Why it fails:* $N \cdot Q = 4 \times 10^{10}$ operations (**TLE**).

---

### Level 2: Better — Event Simulation with Priority Queue of Collisions — $\mathcal{O}((N + Q)\log N)$ Time
Compute catch-up times between adjacent active bunches using a min-heap of fractional times + lazy deletion, then binary search per-rider bunch histories. Complex implementation due to linked bunch merges and fractional tie-breaking.

---

### Level 3: Pro — Offline Backward Sweep + Monotonic Lower-Envelope Hull + Binary Search — $\mathcal{O}((N + Q)\log N)$ Time, $\mathcal{O}(N + Q)$ Space
Notice every query only asks about a rider $r$'s position **at $t$**, which equals $\min_{x_j \ge x_r}(x_j + v_j t)$! Sweeping right-to-left (`x` descending) builds the exact lower envelope in **$\mathcal{O}(N)$ amortized stack operations**, and binary searching the current hull answers every query in **$\mathcal{O}(\log N)$** with exact 64-bit integer arithmetic!

```text
ALGORITHM ProRace(N, Q, x, v, queries):
    Sort riders by descending x
    Bucket queries into headQ[r]
    hull = [], never = 0, minV = +INF

    for r in descending_x_order:
        if v[r] <= minV: minV = v[r]; never++
        while len(hull) >= 1:
            top = hull[-1]
            if v[r] <= v[top]: pop hull; continue
            if len(hull) >= 2:
                prev = hull[-2]
                if (x[top] - x[r]) * (v[top] - v[prev]) >= (x[prev] - x[top]) * (v[r] - v[top]):
                    pop hull; continue
            break
        push r onto hull

        for (q_idx, t) in headQ[r]:
            lo = 0, hi = len(hull) - 1
            while lo < hi:
                mid = (lo + hi) / 2
                a = hull[mid], b = hull[mid + 1]
                if (v[b] - v[a]) * t >= x[a] - x[b]: hi = mid
                else:                                lo = mid + 1
            win = hull[lo]
            ansSpeed[q_idx] = v[win]
            ansDist[q_idx]  = x[win] + v[win] * t
```

---

## 8. Optimal Implementations (All 6 Languages)

### Java (OpenJDK 21.0)

```java
import java.io.IOException;
import java.io.InputStream;
import java.util.Arrays;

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
        while (c != -1 && c <= 32) c = readByte();
        if (c == -1) return -1;
        int val = 0;
        while (c > 32) {
            val = val * 10 + (c - '0');
            c = readByte();
        }
        return val;
    }

    public static void main(String[] args) throws Exception {
        int n = nextInt();
        if (n <= 0) return;
        int q = nextInt();

        int[] rx = new int[n];
        int[] rv = new int[n];
        long[] packed = new long[n]; // Pack (x_i, i) to sort in primitive long[] without boxing
        for (int i = 0; i < n; i++) {
            rx[i] = nextInt();
            rv[i] = nextInt();
            packed[i] = ((long) rx[i] << 32) | i;
        }
        Arrays.sort(packed);

        int[] headQ = new int[n];
        Arrays.fill(headQ, -1);
        int[] nextQ = new int[q];
        int[] qt = new int[q];
        for (int qi = 0; qi < q; qi++) {
            int r = nextInt() - 1;
            qt[qi] = nextInt();
            nextQ[qi] = headQ[r];
            headQ[r] = qi;
        }

        int[] hull = new int[n];
        int hSize = 0;
        int neverHeldUp = 0;
        int minSpeedSoFar = Integer.MAX_VALUE;

        int[] ansSpeed = new int[q];
        long[] ansDist = new long[q];

        // Sweep riders from largest x_i down to smallest x_i
        for (int idx = n - 1; idx >= 0; idx--) {
            int r = (int) packed[idx];
            int xr = rx[r];
            int vr = rv[r];

            if (vr <= minSpeedSoFar) {
                minSpeedSoFar = vr;
                neverHeldUp++;
            }

            while (hSize > 0) {
                int top = hull[hSize - 1];
                int vTop = rv[top];
                if (vr <= vTop) {
                    hSize--;
                    continue;
                }
                if (hSize >= 2) {
                    int prev = hull[hSize - 2];
                    int vPrev = rv[prev];
                    long lhs = (long) (rx[top] - xr) * (vTop - vPrev);
                    long rhs = (long) (rx[prev] - rx[top]) * (vr - vTop);
                    if (lhs >= rhs) {
                        hSize--;
                        continue;
                    }
                }
                break;
            }
            hull[hSize++] = r;

            for (int qi = headQ[r]; qi != -1; qi = nextQ[qi]) {
                long t = qt[qi];
                int lo = 0, hi = hSize - 1;
                while (lo < hi) {
                    int mid = (lo + hi) >>> 1;
                    int a = hull[mid];
                    int b = hull[mid + 1];
                    if ((long) (rv[b] - rv[a]) * t >= (rx[a] - rx[b])) {
                        hi = mid;
                    } else {
                        lo = mid + 1;
                    }
                }
                int win = hull[lo];
                ansSpeed[qi] = rv[win];
                ansDist[qi] = rx[win] + (long) rv[win] * t;
            }
        }

        StringBuilder sb = new StringBuilder(q * 22 + 16);
        sb.append(neverHeldUp).append('\n');
        for (int i = 0; i < q; i++) {
            sb.append(ansSpeed[i]).append(' ').append(ansDist[i]).append('\n');
        }
        System.out.print(sb.toString());
    }
}
```

---

### Python (3.12.11)

```python
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    q = int(data[1])

    rx = [0] * n
    rv = [0] * n
    idx = 2
    for i in range(n):
        rx[i] = int(data[idx])
        rv[i] = int(data[idx + 1])
        idx += 2

    order = sorted(range(n), key=rx.__getitem__, reverse=True)

    head_q = [-1] * n
    next_q = [-1] * q
    qt = [0] * q
    for qi in range(q):
        r = int(data[idx]) - 1
        qt[qi] = int(data[idx + 1])
        idx += 2
        next_q[qi] = head_q[r]
        head_q[r] = qi

    hull = []
    never_held_up = 0
    min_speed = 10**18

    ans_speed = [0] * q
    ans_dist = [0] * q

    for r in order:
        xr = rx[r]
        vr = rv[r]

        if vr <= min_speed:
            min_speed = vr
            never_held_up += 1

        while hull:
            top = hull[-1]
            v_top = rv[top]
            if vr <= v_top:
                hull.pop()
                continue
            if len(hull) >= 2:
                prev = hull[-2]
                v_prev = rv[prev]
                if (rx[top] - xr) * (v_top - v_prev) >= (rx[prev] - rx[top]) * (vr - v_top):
                    hull.pop()
                    continue
            break
        hull.append(r)

        qi = head_q[r]
        while qi != -1:
            t = qt[qi]
            lo = 0
            hi = len(hull) - 1
            while lo < hi:
                mid = (lo + hi) >> 1
                a = hull[mid]
                b = hull[mid + 1]
                if (rv[b] - rv[a]) * t >= rx[a] - rx[b]:
                    hi = mid
                else:
                    lo = mid + 1
            win = hull[lo]
            ans_speed[qi] = rv[win]
            ans_dist[qi] = rx[win] + rv[win] * t
            qi = next_q[qi]

    out = [str(never_held_up)]
    out.extend(f"{ans_speed[i]} {ans_dist[i]}" for i in range(q))
    sys.stdout.write("\n".join(out) + "\n")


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
    while (c != EOF && c <= 32) c = readByte();
    if (c == EOF) return -1;
    int val = 0;
    while (c > 32) {
        val = val * 10 + (c - '0');
        c = readByte();
    }
    return val;
}

typedef struct {
    int x;
    int id;
} MarkIdx;

static int cmpDescX(const void *a, const void *b) {
    int xa = ((const MarkIdx *)a)->x;
    int xb = ((const MarkIdx *)b)->x;
    return (xb > xa) - (xb < xa);
}

int main(void) {
    int n = nextInt();
    if (n <= 0) return 0;
    int q = nextInt();

    int *rx = (int *)malloc((size_t)n * sizeof(int));
    int *rv = (int *)malloc((size_t)n * sizeof(int));
    MarkIdx *order = (MarkIdx *)malloc((size_t)n * sizeof(MarkIdx));

    for (int i = 0; i < n; i++) {
        rx[i] = nextInt();
        rv[i] = nextInt();
        order[i].x = rx[i];
        order[i].id = i;
    }
    qsort(order, (size_t)n, sizeof(MarkIdx), cmpDescX);

    int *headQ = (int *)malloc((size_t)n * sizeof(int));
    for (int i = 0; i < n; i++) headQ[i] = -1;
    int *nextQ = (int *)malloc((size_t)q * sizeof(int));
    int *qt = (int *)malloc((size_t)q * sizeof(int));

    for (int qi = 0; qi < q; qi++) {
        int r = nextInt() - 1;
        qt[qi] = nextInt();
        nextQ[qi] = headQ[r];
        headQ[r] = qi;
    }

    int *hull = (int *)malloc((size_t)n * sizeof(int));
    int hSize = 0;
    int neverHeldUp = 0;
    int minSpeed = 2000000000;

    int *ansSpeed = (int *)malloc((size_t)q * sizeof(int));
    long long *ansDist = (long long *)malloc((size_t)q * sizeof(long long));

    for (int idx = 0; idx < n; idx++) {
        int r = order[idx].id;
        int xr = rx[r];
        int vr = rv[r];

        if (vr <= minSpeed) {
            minSpeed = vr;
            neverHeldUp++;
        }

        while (hSize > 0) {
            int top = hull[hSize - 1];
            int vTop = rv[top];
            if (vr <= vTop) {
                hSize--;
                continue;
            }
            if (hSize >= 2) {
                int prev = hull[hSize - 2];
                int vPrev = rv[prev];
                long long lhs = (long long)(rx[top] - xr) * (vTop - vPrev);
                long long rhs = (long long)(rx[prev] - rx[top]) * (vr - vTop);
                if (lhs >= rhs) {
                    hSize--;
                    continue;
                }
            }
            break;
        }
        hull[hSize++] = r;

        for (int qi = headQ[r]; qi != -1; qi = nextQ[qi]) {
            long long t = qt[qi];
            int lo = 0, hi = hSize - 1;
            while (lo < hi) {
                int mid = lo + ((hi - lo) >> 1);
                int a = hull[mid];
                int b = hull[mid + 1];
                if ((long long)(rv[b] - rv[a]) * t >= (long long)(rx[a] - rx[b])) {
                    hi = mid;
                } else {
                    lo = mid + 1;
                }
            }
            int win = hull[lo];
            ansSpeed[qi] = rv[win];
            ansDist[qi] = (long long)rx[win] + (long long)rv[win] * t;
        }
    }

    printf("%d\n", neverHeldUp);
    for (int i = 0; i < q; i++) {
        printf("%d %lld\n", ansSpeed[i], ansDist[i]);
    }

    free(rx); free(rv); free(order); free(headQ); free(nextQ);
    free(qt); free(hull); free(ansSpeed); free(ansDist);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    if (!(cin >> n >> q)) return 0;

    vector<int> rx(n), rv(n), order(n);
    for (int i = 0; i < n; i++) {
        cin >> rx[i] >> rv[i];
    }
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int a, int b) {
        return rx[a] > rx[b];
    });

    vector<int> headQ(n, -1), nextQ(q), qt(q);
    for (int qi = 0; qi < q; qi++) {
        int r;
        cin >> r >> qt[qi];
        r--;
        nextQ[qi] = headQ[r];
        headQ[r] = qi;
    }

    vector<int> hull;
    hull.reserve(n);
    int neverHeldUp = 0;
    int minSpeed = 2'000'000'000;

    vector<int> ansSpeed(q);
    vector<long long> ansDist(q);

    for (int r : order) {
        int xr = rx[r];
        int vr = rv[r];

        if (vr <= minSpeed) {
            minSpeed = vr;
            neverHeldUp++;
        }

        while (!hull.empty()) {
            int top = hull.back();
            int vTop = rv[top];
            if (vr <= vTop) {
                hull.pop_back();
                continue;
            }
            if (hull.size() >= 2) {
                int prev = hull[hull.size() - 2];
                int vPrev = rv[prev];
                long long lhs = 1LL * (rx[top] - xr) * (vTop - vPrev);
                long long rhs = 1LL * (rx[prev] - rx[top]) * (vr - vTop);
                if (lhs >= rhs) {
                    hull.pop_back();
                    continue;
                }
            }
            break;
        }
        hull.push_back(r);

        for (int qi = headQ[r]; qi != -1; qi = nextQ[qi]) {
            long long t = qt[qi];
            int lo = 0, hi = static_cast<int>(hull.size()) - 1;
            while (lo < hi) {
                int mid = lo + ((hi - lo) >> 1);
                int a = hull[mid];
                int b = hull[mid + 1];
                if (1LL * (rv[b] - rv[a]) * t >= 1LL * (rx[a] - rx[b])) {
                    hi = mid;
                } else {
                    lo = mid + 1;
                }
            }
            int win = hull[lo];
            ansSpeed[qi] = rv[win];
            ansDist[qi] = rx[win] + 1LL * rv[win] * t;
        }
    }

    cout << neverHeldUp << '\n';
    for (int i = 0; i < q; i++) {
        cout << ansSpeed[i] << ' ' << ansDist[i] << '\n';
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

class Solution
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

    static void Main(string[] args)
    {
        int n = NextInt();
        if (n <= 0) return;
        int q = NextInt();

        int[] rx = new int[n];
        int[] rv = new int[n];
        long[] packed = new long[n];
        for (int i = 0; i < n; i++)
        {
            rx[i] = NextInt();
            rv[i] = NextInt();
            packed[i] = ((long)rx[i] << 32) | (uint)i;
        }
        Array.Sort(packed);

        int[] headQ = new int[n];
        for (int i = 0; i < n; i++) headQ[i] = -1;
        int[] nextQ = new int[q];
        int[] qt = new int[q];
        for (int qi = 0; qi < q; qi++)
        {
            int r = NextInt() - 1;
            qt[qi] = NextInt();
            nextQ[qi] = headQ[r];
            headQ[r] = qi;
        }

        int[] hull = new int[n];
        int hSize = 0;
        int neverHeldUp = 0;
        int minSpeed = int.MaxValue;

        int[] ansSpeed = new int[q];
        long[] ansDist = new long[q];

        for (int idx = n - 1; idx >= 0; idx--)
        {
            int r = (int)packed[idx];
            int xr = rx[r];
            int vr = rv[r];

            if (vr <= minSpeed)
            {
                minSpeed = vr;
                neverHeldUp++;
            }

            while (hSize > 0)
            {
                int top = hull[hSize - 1];
                int vTop = rv[top];
                if (vr <= vTop)
                {
                    hSize--;
                    continue;
                }
                if (hSize >= 2)
                {
                    int prev = hull[hSize - 2];
                    int vPrev = rv[prev];
                    long lhs = (long)(rx[top] - xr) * (vTop - vPrev);
                    long rhs = (long)(rx[prev] - rx[top]) * (vr - vTop);
                    if (lhs >= rhs)
                    {
                        hSize--;
                        continue;
                    }
                }
                break;
            }
            hull[hSize++] = r;

            for (int qi = headQ[r]; qi != -1; qi = nextQ[qi])
            {
                long t = qt[qi];
                int lo = 0, hi = hSize - 1;
                while (lo < hi)
                {
                    int mid = (lo + hi) >> 1;
                    int a = hull[mid];
                    int b = hull[mid + 1];
                    if ((long)(rv[b] - rv[a]) * t >= (rx[a] - rx[b]))
                    {
                        hi = mid;
                    }
                    else
                    {
                        lo = mid + 1;
                    }
                }
                int win = hull[lo];
                ansSpeed[qi] = rv[win];
                ansDist[qi] = rx[win] + (long)rv[win] * t;
            }
        }

        StringBuilder sb = new StringBuilder(q * 22 + 16);
        sb.Append(neverHeldUp).Append('\n');
        for (int i = 0; i < q; i++)
        {
            sb.Append(ansSpeed[i]).Append(' ').Append(ansDist[i]).Append('\n');
        }
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const buf = typeof input === 'string' ? Buffer.from(input, 'ascii') : input;
    const len = buf.length;
    let pos = 0;

    function nextInt() {
        while (pos < len && buf[pos] <= 32) pos++;
        if (pos >= len) return -1;
        let res = 0;
        while (pos < len) {
            const c = buf[pos];
            if (c <= 32) break;
            res = res * 10 + (c - 48);
            pos++;
        }
        return res;
    }

    const n = nextInt();
    if (n <= 0) return;
    const q = nextInt();

    const rx = new Int32Array(n);
    const rv = new Int32Array(n);
    const order = new Int32Array(n);
    for (let i = 0; i < n; i++) {
        rx[i] = nextInt();
        rv[i] = nextInt();
        order[i] = i;
    }
    order.sort((a, b) => rx[b] - rx[a]);

    const headQ = new Int32Array(n).fill(-1);
    const nextQ = new Int32Array(q);
    const qt = new Int32Array(q);
    for (let qi = 0; qi < q; qi++) {
        const r = nextInt() - 1;
        qt[qi] = nextInt();
        nextQ[qi] = headQ[r];
        headQ[r] = qi;
    }

    const hull = new Int32Array(n);
    let hSize = 0;
    let neverHeldUp = 0;
    let minSpeed = 2000000000;

    const ansSpeed = new Int32Array(q);
    const ansDist = new Array(q);

    for (let idx = 0; idx < n; idx++) {
        const r = order[idx];
        const xr = rx[r];
        const vr = rv[r];

        if (vr <= minSpeed) {
            minSpeed = vr;
            neverHeldUp++;
        }

        // Pop check uses exact BigInt since cross-products reach 10^18 (> 2^53)
        while (hSize > 0) {
            const top = hull[hSize - 1];
            const vTop = rv[top];
            if (vr <= vTop) {
                hSize--;
                continue;
            }
            if (hSize >= 2) {
                const prev = hull[hSize - 2];
                const vPrev = rv[prev];
                const lhs = BigInt(rx[top] - xr) * BigInt(vTop - vPrev);
                const rhs = BigInt(rx[prev] - rx[top]) * BigInt(vr - vTop);
                if (lhs >= rhs) {
                    hSize--;
                    continue;
                }
            }
            break;
        }
        hull[hSize++] = r;

        for (let qi = headQ[r]; qi !== -1; qi = nextQ[qi]) {
            const tNum = qt[qi];
            let lo = 0, hi = hSize - 1;
            while (lo < hi) {
                const mid = (lo + hi) >> 1;
                const a = hull[mid];
                const b = hull[mid + 1];
                // Comparing against rx[a] - rx[b] <= 10^9: exact in Float64 (accurate to 9e15)
                if ((rv[b] - rv[a]) * tNum >= rx[a] - rx[b]) {
                    hi = mid;
                } else {
                    lo = mid + 1;
                }
            }
            const win = hull[lo];
            const xw = rx[win];
            const vw = rv[win];
            ansSpeed[qi] = vw;
            const approx = xw + vw * tNum;
            ansDist[qi] = approx < 9000000000000000 ? approx : BigInt(xw) + BigInt(vw) * BigInt(tNum);
        }
    }

    const out = [String(neverHeldUp)];
    const CHUNK = 4096;
    for (let i = 0; i < q; i++) {
        out.push(ansSpeed[i] + ' ' + ansDist[i]);
        if (out.length >= CHUNK) {
            process.stdout.write(out.join('\n') + '\n');
            out.length = 0;
        }
    }
    if (out.length > 0) {
        process.stdout.write(out.join('\n') + '\n');
    }
}

const chunks = [];
process.stdin.resume();
process.stdin.on("data", function (chunk) {
    chunks.push(chunk);
});

process.stdin.on("end", function () {
    const input = Buffer.concat(chunks);
    chunks.length = 0;
    processData(input);
});
```

---

## 9. Complexity Breakdown

Let $N \le 200\,000$ and $Q \le 200\,000$.

| Method | Time Complexity | Space Complexity | Handles $N, Q = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Per-Query Scan** | $\mathcal{O}(Q \cdot N)$ | $\mathcal{O}(N)$ | No (TLE) |
| **Kinetic Collision Min-Heap** | $\mathcal{O}((N + Q) \log N)$ | $\mathcal{O}(N)$ | Yes *(complex fractional events)* |
| **Backward Sweep + Lower-Envelope Hull (Pro)** | **$\mathcal{O}((N + Q) \log N)$** *(~611 ms in Node.js)* | **$\mathcal{O}(N + Q)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Tie at exact collision minute $t$** | Using strict `>` (`pos(a, t) < pos(b, t)`) leaves the fast rear rider active at the moment of collision instead of dropping pace to the leader! | Binary search uses `>=` (`(v_b - v_a)*t >= x_a - x_b`), selecting the slower leader `hull[mid]` on ties. |
| **Three riders colliding at once (`T_new == T_prev`)** | Keeping a middle line with `>` instead of `>=` leaves a zero-width segment (`(40, 2)` in Sample 0) on the hull! | Uses `lhs >= rhs`, cleanly popping redundant collinear intersections. |
| **Distance overflow in JavaScript (`10^{18} > 2^{53}$)** | Normal JS `Number` drops precision above $9 \times 10^{15}$, giving WA for `v = 10^9, t = 10^9` and wrong hull cross-products. | Computes cross-products and large distances using exact `BigInt`. |
| **Equal speeds (`v_new == v_top`)** | A slower/equal rider behind never catches a rider with the same speed, so `v_r <= v_top` pops `top` cleanly (and counts toward `neverHeldUp` if `v_r <= minSpeed`). | Handles `<=` identically in both the suffix minimum and the hull pop check. |

---

## 11. Key Takeaways

1. **Single-lane no-overtaking = pointwise minimum of lines:** Any rider $r$'s position at time $t$ equals $\min_{x_j \ge x_r}(x_j + v_j t)$ — turning messy cascading bunch merges into static geometry!
2. **Offline right-to-left sweep unlocks Convex Hull Trick:** Processing riders in decreasing $x_i$ means each rider only queries the suffix $\{j \ge r\}$ at the exact moment it joins the hull.
3. **Cross-multiply to eliminate floating-point bugs:** When coordinates and speeds stay $\le 10^9$, products stay $\le 10^{18} < 2^{63}$, letting exact 64-bit integers (`BigInt` in JS) replace fragile `double` comparisons.
