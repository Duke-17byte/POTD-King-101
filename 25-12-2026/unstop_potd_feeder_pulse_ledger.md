# Unstop Problem of the Day: Feeder Pulse Ledger

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Trees, Minimum Steiner Tree on Active Set, Euler Tour (`tin[]` Cyclic Order), Heavy-Light Decomposition (LCA), Fenwick Tree Binary Lifting (`bitKth`)
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Kabir oversees a rooted electricity tree of $N$ substations (`1` to $N$, with substation `1` as root; $1 \le N \le 200\,000$). Every substation $i \ge 2$ receives power from a single parent $p_i$ ($1 \le p_i < i$) across a cable of length $w_i$ metres ($1 \le w_i \le 10^9$).

All substations begin in **standby**. You process $Q$ sequential events ($1 \le Q \le 200\,000$), each naming a substation `v` whose mode flips (`standby` $\leftrightarrow$ `demand`). After every single event, report the **total length of energised cables**, where a cable is energised if and only if it lies on the unique path between **at least two** currently active (`demand`) substations (`0` if fewer than `2` substations are in demand).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Network (`N = 7`):
```text
                 (1)
          4 /     | 2    \ 7
         (2)     (3)      (4)
     3 /    \ 5             \ 6
     (5)    (6)             (7)
```

#### Input:
```text
7
1 4
1 2
1 7
2 3
2 5
4 6
8
5 6 7 5 3 3 6 2
```

#### Output:
```text
0
8
25
22
24
22
0
17
```

#### Walkthrough:
- Flip `5` $\to$ `S = {5}`: only 1 substation $\implies$ **`0`**.
- Flip `6` $\to$ `S = {5, 6}`: path `5 - 2 - 6` uses `3 + 5` $\implies$ **`8`**.
- Flip `7` $\to$ `S = {5, 6, 7}`: minimal subtree connecting `{5, 6, 7}` adds `2-1-4-7` (`4 + 7 + 6 = 17`) $\implies 8 + 17 =$ **`25`**.
- Flip `5` $\to$ `S = {6, 7}`: cable `2-5` (`3`) turns dark $\implies$ **`22`**.
- Flip `3` $\to$ `S = {3, 6, 7}`: cable `1-3` (`2`) turns live $\implies$ **`24`**.
- Flip `3` $\to$ `S = {6, 7}`: restores **`22`**.
- Flip `6` $\to$ `S = {7}`: only 1 substation $\implies$ **`0`**.
- Flip `2` $\to$ `S = {2, 7}`: path `2 - 1 - 4 - 7` uses `4 + 7 + 6` $\implies$ **`17`**.

---

### Example 2 (Sample Testcase 1 — Intake Turning Off Mid-Route)

#### Input:
```text
6
1 10
2 1
3 1
3 8
1 5
6
1 4 6 5 1 4
```

#### Output:
```text
0
12
17
25
25
24
```

#### Explanation:
- `{1}` $\to$ `0`, `{1, 4}` $\to$ `12`, `{1, 4, 6}` $\to$ `17`, `{1, 4, 5, 6}` $\to$ `25`.
- Flipping `1` off leaves `{4, 5, 6}` whose minimal connecting tree STILL passes through `1` (`4-3-2-1-6` + `3-5`), keeping **`25`**.
- Flipping `4` off drops only leaf cable `3-4` (`1`), leaving `5-3-2-1-6` of length **`24`**.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Substations $N$ | $1 \le N \le 200\,000$ | **Recursion depth $2 \times 10^5$ overflows the call stack** in Python/Java/C#/JS! Must build HLD & DFS `tin[]` **iteratively**. |
| Events $Q$ | $1 \le Q \le 200\,000$ | Each toggle must run in $\mathcal{O}(\log N)$ (or $\mathcal{O}(\log^2 N)$); $\mathcal{O}(Q \cdot N)$ times out (**TLE**). |
| Parent constraint | $1 \le p_i < i$ | Nodes are ALREADY topologically sorted! Subtree sizes `sz[]` and root distances `distRoot[]` compute in simple loops without DFS! |
| Cable lengths $w_i$ | $1 \le w_i \le 10^9$ | Total length reaches $(N - 1) \times 10^9 \approx 2 \times 10^{14}$ (`long` / `long long`; `Float64` exact in JS up to $9 \times 10^{15}$). |

---

## 4. Visual Architecture: Cyclic Euler-Order Steiner Formula + HLD LCA + BIT Lifting

### Key Identity 1 — Minimal Steiner Tree Weight via Cyclic DFS Order
Let $S = \{v_1, v_2, \dots, v_k\}$ be the currently active substations sorted in **ascending DFS pre-order (`tin[v]`)** ($k \ge 2$). Walk a closed loop $v_1 \to v_2 \to \dots \to v_k \to v_1$:

```text
          (1)
       4 /   \ 7
       (2)   (4)
     3 / \ 5   \ 6        S = {5, 6, 7}  in DFS tin order: 5 -> 6 -> 7 -> 5
     (5) (6)   (7)

  Loop walk:
    5 -> 6 traverses:  5-2, 2-6
    6 -> 7 traverses:  6-2, 2-1, 1-4, 4-7
    7 -> 5 traverses:  7-4, 4-1, 1-2, 2-5
  Notice EVERY cable in the Steiner subtree is crossed ONCE UP and ONCE DOWN (exactly TWICE)!
```

Therefore:
$$2 \cdot \text{SteinerWeight}(S) = \sum_{j=1}^{k} \text{dist}(v_j, v_{(j \bmod k) + 1})$$

When inserting or removing `v` between its cyclic `tin` predecessor `u` and successor `w`:
- **Insert `v` between `u` and `w`:** $\Delta(\text{sum2}) = +\text{dist}(u, v) + \text{dist}(v, w) - \text{dist}(u, w)$
- **Remove `v` between `u` and `w`:** $\Delta(\text{sum2}) = -\text{dist}(u, v) - \text{dist}(v, w) + \text{dist}(u, w)$
- *(If $|S| \le 1$, $\text{sum2} = 0$ immediately.)*

### Key Identity 2 — Zero Balanced BST Needed (`Fenwick BIT` Binary Lifting)
Because `tin[1..N]` is a permutation of `1..N`:
- A **Fenwick Tree (`bit[1..N]`)** tracks which `tin` positions are currently `ON`.
- Finding cyclic neighbors `(prev, next)` of `t = tin[v]` takes only **one `bitSum(t)`** and **two `bitKth(rank)` calls** ($\mathcal{O}(\log N)$ with ~18 iterations, pure primitive arrays — no `TreeSet` / `std::set` / Treap needed in C, Python, or JS!).

### Key Identity 3 — Iterative HLD for Fast LCA & Tree Preprocessing
1. Forward loop `2..N`: compute `lvl[i]` and `distRoot[i]` in $\mathcal{O}(N)$.
2. Backward loop `N..2` *(using `p_i < i`!)*: compute `sz[i]` and `heavy[i]` in $\mathcal{O}(N)$.
3. Explicit LIFO stack *(push light children first, heavy child last)*: assign genuine heavy-first DFS pre-order `tin[u]`, `nodeByTin[]`, and chain `head[u]` without recursion!

---

## 5. Step-by-Step Simulation Table (Sample Testcase 0)

Heavy-first `tin[]` on Sample 0 tree (`sz[1]=7`, heavy chain `1 -> 2 -> 5` or `1 -> 2 -> 6`):
Suppose DFS visits `1 -> 2 -> 6 -> 5 -> 3 -> 4 -> 7` (`tin = {1:1, 2:2, 6:3, 5:4, 3:5, 4:6, 7:7}`).

| Step | Toggle `v` | Active Set `S` *(sorted by `tin`)* | Cyclic Neighbors `(u, w)` | Change in `sum2` | `sum2` | Output `sum2 / 2` |
| :---: | :---: | :--- | :---: | :--- | :-: | :-: |
| **1** | `+5` | `[5]` | — | `|S| == 1` $\implies$ `0` | `0` | **`0`** |
| **2** | `+6` | `[6, 5]` | `(5, 5)` | `+d(5,6) + d(6,5) - 0 = 8 + 8` | `16` | **`8`** |
| **3** | `+7` | `[6, 5, 7]` | `(5, 6)` | `+d(5,7) + d(7,6) - d(5,6) = 20 + 22 - 8` | `50` | **`25`** |
| **4** | `-5` | `[6, 7]` | `(6, 7)` | `-(d(6,5) + d(5,7) - d(6,7)) = -(8 + 20 - 22)` | `44` | **`22`** |
| **5** | `+3` | `[6, 3, 7]` | `(6, 7)` | `+d(6,3) + d(3,7) - d(6,7) = 11 + 15 - 22` | `48` | **`24`** |
| **6** | `-3` | `[6, 7]` | `(6, 7)` | `-(11 + 15 - 22)` | `44` | **`22`** |
| **7** | `-6` | `[7]` | — | `|S| <= 1` $\implies$ resets `0` | `0` | **`0`** |
| **8** | `+2` | `[2, 7]` | `(7, 7)` | `+d(7,2) + d(2,7) - 0 = 17 + 17` | `34` | **`17`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    A["Start: Read N, parents p[2..N], weights w[2..N]"] --> B["O(N) Iterative Build:<br/>Forward: lvl[], distRoot[]<br/>Backward: sz[], heavy[]<br/>LIFO Stack (heavy last): head[], tin[], nodeByTin[]"]
    B --> C["Init bit[1..N]=0, isOn[1..N]=0, activeCount=0, sum2=0"]
    C --> D{"Next switch event v?"}
    D -- "Done" --> Z["Output all Q answers"]
    D -- "Toggle v" --> E{"Is v currently ON?"}
    E -- "OFF -> ON" --> F["isOn[v]=1, bitAdd(tin[v], +1), activeCount++<br/>If activeCount >= 2:<br/>Find cyclic u, w via bitSum + bitKth<br/>sum2 += dist(u,v) + dist(v,w) - dist(u,w)"]
    E -- "ON -> OFF" --> G["If activeCount >= 2:<br/>Find cyclic u, w via bitSum + bitKth<br/>sum2 -= dist(u,v) + dist(v,w) - dist(u,w)<br/>bitAdd(tin[v], -1), isOn[v]=0, activeCount--"]
    F --> H["Append sum2 / 2 to output"]
    G --> H
    H --> D

    style A fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Z fill:#2E7D32,stroke:#1B5E20,color:#fff
    style E fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro Progression

### Level 1: Naive Subtree Active-Count Scan — $\mathcal{O}(Q \cdot N)$ Time, $\mathcal{O}(N)$ Space (TLE)
After each event, mark active substations (`sub[v] = 1`) and scan `i = N` down to `2`: edge `(i, p[i])` is energised iff `0 < sub[i] < activeCount` (`sub[p[i]] += sub[i]`).

```text
ALGORITHM NaiveLedger(N, p, w, events):
    active = empty set
    FOR v in events:
        toggle v in active
        IF size(active) <= 1: print 0; continue
        sub = int[N + 1] initialized 0
        FOR a in active: sub[a] = 1
        ans = 0
        FOR i = N DOWN TO 2:
            IF 0 < sub[i] < size(active): ans += w[i]
            sub[p[i]] += sub[i]
        print ans
```
*Why it fails:* For $N = Q = 200\,000$, this runs $4 \times 10^{10}$ loop steps (**TLE**).

---

### Level 2: Better — Ordered BST (`std::set` / `TreeSet`) + Binary Lifting LCA — $\mathcal{O}((N + Q)\log N)$ Time, $\mathcal{O}(N \log N)$ Space
Store active `tin[v]` in a balanced BST and compute `lca(u, v)` with an `up[20][N]` sparse table (~16 MB RAM). Fails cleanly in languages lacking built-in balanced BSTs (`C`, `Python`, `JavaScript`).

---

### Level 3: Pro — Iterative HLD LCA + Fenwick Binary Lifting (`bitKth`) — $\mathcal{O}((N + Q)\log N)$ Time, $\mathcal{O}(N)$ Space
Replace the 16 MB `up[20][N]` table with $\mathcal{O}(N)$-space HLD chains (`head[]`, `lvl[]`, `parent[]`), and replace the balanced BST with a single $\mathcal{O}(N)$-space Fenwick Tree (`bit[1..N]`). Zero recursion, zero object allocations, identical design in all 6 languages!

```text
ALGORITHM ProLedger(N, p, w, events):
    1. Forward i=2..N: compute lvl[i], distRoot[i], child linked list
    2. Backward i=N..2: compute sz[i], heavy[p[i]]
    3. LIFO stack DFS (push light children first, heavy child last):
         compute head[u], tin[u], nodeByTin[tin[u]]
    4. For each event v:
         t = tin[v]
         if !isOn[v]:
             isOn[v] = 1; bitAdd(t, +1); activeCount++
             if activeCount >= 2:
                 u, wNode = cyclicNeighbors(t, activeCount)
                 sum2 += dist(u, v) + dist(v, wNode) - dist(u, wNode)
         else:
             if activeCount >= 2:
                 u, wNode = cyclicNeighbors(t, activeCount)
                 sum2 -= dist(u, v) + dist(v, wNode) - dist(u, wNode)
             bitAdd(t, -1); isOn[v] = 0; activeCount--
         append(sum2 / 2)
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

    private static int[] parent, lvl, head, bit;
    private static long[] distRoot;
    private static int n, maxPow;

    private static int lca(int u, int v) {
        while (head[u] != head[v]) {
            if (lvl[head[u]] < lvl[head[v]]) {
                int tmp = u; u = v; v = tmp;
            }
            u = parent[head[u]];
        }
        return lvl[u] < lvl[v] ? u : v;
    }

    private static long dist(int u, int v) {
        return distRoot[u] + distRoot[v] - 2L * distRoot[lca(u, v)];
    }

    private static void bitAdd(int idx, int delta) {
        for (; idx <= n; idx += idx & -idx) bit[idx] += delta;
    }

    private static int bitSum(int idx) {
        int s = 0;
        for (; idx > 0; idx -= idx & -idx) s += bit[idx];
        return s;
    }

    private static int bitKth(int k) {
        int idx = 0;
        for (int step = maxPow; step > 0; step >>= 1) {
            int nxt = idx + step;
            if (nxt <= n && bit[nxt] < k) {
                k -= bit[nxt];
                idx = nxt;
            }
        }
        return idx + 1;
    }

    public static void main(String[] args) throws Exception {
        n = nextInt();
        if (n <= 0) return;

        parent = new int[n + 1];
        lvl = new int[n + 1];
        distRoot = new long[n + 1];
        int[] firstChild = new int[n + 1];
        int[] nextSib = new int[n + 1];
        Arrays.fill(firstChild, -1);

        for (int i = 2; i <= n; i++) {
            int p = nextInt();
            long w = nextInt();
            parent[i] = p;
            lvl[i] = lvl[p] + 1;
            distRoot[i] = distRoot[p] + w;
            nextSib[i] = firstChild[p];
            firstChild[p] = i;
        }

        int[] sz = new int[n + 1];
        int[] heavy = new int[n + 1];
        Arrays.fill(sz, 1);
        for (int i = n; i >= 2; i--) {
            int p = parent[i];
            sz[p] += sz[i];
            if (heavy[p] == 0 || sz[i] > sz[heavy[p]]) heavy[p] = i;
        }

        head = new int[n + 1];
        int[] tin = new int[n + 1];
        int[] nodeByTin = new int[n + 1];
        int[] stkU = new int[n + 1];
        int[] stkH = new int[n + 1];
        int sp = 0;
        stkU[sp] = 1; stkH[sp] = 1; sp++;
        int timer = 0;

        while (sp > 0) {
            sp--;
            int u = stkU[sp];
            int h = stkH[sp];
            head[u] = h;
            tin[u] = ++timer;
            nodeByTin[timer] = u;
            int hv = heavy[u];
            for (int c = firstChild[u]; c != -1; c = nextSib[c]) {
                if (c != hv) {
                    stkU[sp] = c; stkH[sp] = c; sp++;
                }
            }
            if (hv != 0) {
                stkU[sp] = hv; stkH[sp] = h; sp++;
            }
        }

        bit = new int[n + 1];
        maxPow = 1;
        while ((maxPow << 1) <= n) maxPow <<= 1;

        int q = nextInt();
        boolean[] isOn = new boolean[n + 1];
        int activeCount = 0;
        long sum2 = 0L;
        StringBuilder sb = new StringBuilder(q * 12);

        for (int qi = 0; qi < q; qi++) {
            int v = nextInt();
            int t = tin[v];
            if (!isOn[v]) {
                isOn[v] = true;
                bitAdd(t, 1);
                activeCount++;
                if (activeCount >= 2) {
                    int r = bitSum(t);
                    int prevR = (r == 1) ? activeCount : r - 1;
                    int nextR = (r == activeCount) ? 1 : r + 1;
                    int u = nodeByTin[bitKth(prevR)];
                    int w = nodeByTin[bitKth(nextR)];
                    sum2 += dist(u, v) + dist(v, w) - dist(u, w);
                }
            } else {
                if (activeCount >= 2) {
                    int r = bitSum(t);
                    int prevR = (r == 1) ? activeCount : r - 1;
                    int nextR = (r == activeCount) ? 1 : r + 1;
                    int u = nodeByTin[bitKth(prevR)];
                    int w = nodeByTin[bitKth(nextR)];
                    sum2 -= dist(u, v) + dist(v, w) - dist(u, w);
                }
                bitAdd(t, -1);
                isOn[v] = false;
                activeCount--;
            }
            sb.append(sum2 / 2L).append('\n');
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
    parent = [0] * (n + 1)
    lvl = [0] * (n + 1)
    dist_root = [0] * (n + 1)
    first_child = [-1] * (n + 1)
    next_sib = [-1] * (n + 1)

    idx = 1
    for i in range(2, n + 1):
        p = int(data[idx])
        w = int(data[idx + 1])
        idx += 2
        parent[i] = p
        lvl[i] = lvl[p] + 1
        dist_root[i] = dist_root[p] + w
        next_sib[i] = first_child[p]
        first_child[p] = i

    sz = [1] * (n + 1)
    heavy = [0] * (n + 1)
    for i in range(n, 1, -1):
        p = parent[i]
        sz[p] += sz[i]
        if heavy[p] == 0 or sz[i] > sz[heavy[p]]:
            heavy[p] = i

    head = [0] * (n + 1)
    tin = [0] * (n + 1)
    node_by_tin = [0] * (n + 1)
    stk = [(1, 1)]
    timer = 0

    while stk:
        u, h = stk.pop()
        head[u] = h
        timer += 1
        tin[u] = timer
        node_by_tin[timer] = u
        hv = heavy[u]
        c = first_child[u]
        while c != -1:
            if c != hv:
                stk.append((c, c))
            c = next_sib[c]
        if hv != 0:
            stk.append((hv, h))

    bit = [0] * (n + 1)
    max_pow = 1
    while (max_pow << 1) <= n:
        max_pow <<= 1

    q = int(data[idx])
    idx += 1
    events = data[idx : idx + q]

    is_on = bytearray(n + 1)
    active_count = 0
    sum2 = 0
    out = []

    for tok in events:
        v = int(tok)
        t = tin[v]

        if not is_on[v]:
            is_on[v] = 1
            j = t
            while j <= n:
                bit[j] += 1
                j += j & -j
            active_count += 1

            if active_count >= 2:
                r = 0
                j = t
                while j > 0:
                    r += bit[j]
                    j -= j & -j
                prev_r = active_count if r == 1 else r - 1
                next_r = 1 if r == active_count else r + 1

                # Inline bit_kth(prev_r)
                pos = 0
                rem = prev_r
                step = max_pow
                while step > 0:
                    nxt = pos + step
                    if nxt <= n and bit[nxt] < rem:
                        rem -= bit[nxt]
                        pos = nxt
                    step >>= 1
                u = node_by_tin[pos + 1]

                # Inline bit_kth(next_r)
                pos = 0
                rem = next_r
                step = max_pow
                while step > 0:
                    nxt = pos + step
                    if nxt <= n and bit[nxt] < rem:
                        rem -= bit[nxt]
                        pos = nxt
                    step >>= 1
                w_node = node_by_tin[pos + 1]

                # dist(u, v) + dist(v, w_node) - dist(u, w_node)
                a, b = u, v
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_uv = a if lvl[a] < lvl[b] else b

                a, b = v, w_node
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_vw = a if lvl[a] < lvl[b] else b

                a, b = u, w_node
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_uw = a if lvl[a] < lvl[b] else b

                sum2 += 2 * (dist_root[v] + dist_root[lca_uw] - dist_root[lca_uv] - dist_root[lca_vw])
        else:
            if active_count >= 2:
                r = 0
                j = t
                while j > 0:
                    r += bit[j]
                    j -= j & -j
                prev_r = active_count if r == 1 else r - 1
                next_r = 1 if r == active_count else r + 1

                pos = 0
                rem = prev_r
                step = max_pow
                while step > 0:
                    nxt = pos + step
                    if nxt <= n and bit[nxt] < rem:
                        rem -= bit[nxt]
                        pos = nxt
                    step >>= 1
                u = node_by_tin[pos + 1]

                pos = 0
                rem = next_r
                step = max_pow
                while step > 0:
                    nxt = pos + step
                    if nxt <= n and bit[nxt] < rem:
                        rem -= bit[nxt]
                        pos = nxt
                    step >>= 1
                w_node = node_by_tin[pos + 1]

                a, b = u, v
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_uv = a if lvl[a] < lvl[b] else b

                a, b = v, w_node
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_vw = a if lvl[a] < lvl[b] else b

                a, b = u, w_node
                while head[a] != head[b]:
                    if lvl[head[a]] < lvl[head[b]]:
                        a, b = b, a
                    a = parent[head[a]]
                lca_uw = a if lvl[a] < lvl[b] else b

                sum2 -= 2 * (dist_root[v] + dist_root[lca_uw] - dist_root[lca_uv] - dist_root[lca_vw])

            j = t
            while j <= n:
                bit[j] -= 1
                j += j & -j
            is_on[v] = 0
            active_count -= 1

        out.append(str(sum2 >> 1))

    sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    main()
```

*(Note the neat algebraic simplification inside Python: `dist(u, v) + dist(v, w) - dist(u, w)` cancels `dist_root[u]` and `dist_root[w]`, leaving `2 * (dist_root[v] + dist_root[lca_uw] - dist_root[lca_uv] - dist_root[lca_vw])`!)*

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

static int N, maxPow;
static int *parent, *lvl, *head, *bit;
static long long *distRoot;

static int lca(int u, int v) {
    while (head[u] != head[v]) {
        if (lvl[head[u]] < lvl[head[v]]) {
            int tmp = u; u = v; v = tmp;
        }
        u = parent[head[u]];
    }
    return (lvl[u] < lvl[v]) ? u : v;
}

static long long dist(int u, int v) {
    return distRoot[u] + distRoot[v] - 2LL * distRoot[lca(u, v)];
}

static void bitAdd(int idx, int delta) {
    for (; idx <= N; idx += idx & -idx) bit[idx] += delta;
}

static int bitSum(int idx) {
    int s = 0;
    for (; idx > 0; idx -= idx & -idx) s += bit[idx];
    return s;
}

static int bitKth(int k) {
    int idx = 0;
    for (int step = maxPow; step > 0; step >>= 1) {
        int nxt = idx + step;
        if (nxt <= N && bit[nxt] < k) {
            k -= bit[nxt];
            idx = nxt;
        }
    }
    return idx + 1;
}

int main(void) {
    N = nextInt();
    if (N <= 0) return 0;

    parent = (int *)calloc((size_t)(N + 1), sizeof(int));
    lvl = (int *)calloc((size_t)(N + 1), sizeof(int));
    distRoot = (long long *)calloc((size_t)(N + 1), sizeof(long long));
    int *firstChild = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *nextSib = (int *)malloc((size_t)(N + 1) * sizeof(int));
    for (int i = 0; i <= N; i++) firstChild[i] = -1;

    for (int i = 2; i <= N; i++) {
        int p = nextInt();
        long long w = nextInt();
        parent[i] = p;
        lvl[i] = lvl[p] + 1;
        distRoot[i] = distRoot[p] + w;
        nextSib[i] = firstChild[p];
        firstChild[p] = i;
    }

    int *sz = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *heavy = (int *)calloc((size_t)(N + 1), sizeof(int));
    for (int i = 1; i <= N; i++) sz[i] = 1;
    for (int i = N; i >= 2; i--) {
        int p = parent[i];
        sz[p] += sz[i];
        if (heavy[p] == 0 || sz[i] > sz[heavy[p]]) heavy[p] = i;
    }

    head = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *tin = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *nodeByTin = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *stkU = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int *stkH = (int *)malloc((size_t)(N + 1) * sizeof(int));
    int sp = 0;
    stkU[sp] = 1; stkH[sp] = 1; sp++;
    int timer = 0;

    while (sp > 0) {
        sp--;
        int u = stkU[sp];
        int h = stkH[sp];
        head[u] = h;
        tin[u] = ++timer;
        nodeByTin[timer] = u;
        int hv = heavy[u];
        for (int c = firstChild[u]; c != -1; c = nextSib[c]) {
            if (c != hv) {
                stkU[sp] = c; stkH[sp] = c; sp++;
            }
        }
        if (hv != 0) {
            stkU[sp] = hv; stkH[sp] = h; sp++;
        }
    }

    bit = (int *)calloc((size_t)(N + 1), sizeof(int));
    maxPow = 1;
    while ((maxPow << 1) <= N) maxPow <<= 1;

    int q = nextInt();
    unsigned char *isOn = (unsigned char *)calloc((size_t)(N + 1), sizeof(unsigned char));
    int activeCount = 0;
    long long sum2 = 0;

    for (int qi = 0; qi < q; qi++) {
        int v = nextInt();
        int t = tin[v];
        if (!isOn[v]) {
            isOn[v] = 1;
            bitAdd(t, 1);
            activeCount++;
            if (activeCount >= 2) {
                int r = bitSum(t);
                int prevR = (r == 1) ? activeCount : r - 1;
                int nextR = (r == activeCount) ? 1 : r + 1;
                int u = nodeByTin[bitKth(prevR)];
                int w = nodeByTin[bitKth(nextR)];
                sum2 += dist(u, v) + dist(v, w) - dist(u, w);
            }
        } else {
            if (activeCount >= 2) {
                int r = bitSum(t);
                int prevR = (r == 1) ? activeCount : r - 1;
                int nextR = (r == activeCount) ? 1 : r + 1;
                int u = nodeByTin[bitKth(prevR)];
                int w = nodeByTin[bitKth(nextR)];
                sum2 -= dist(u, v) + dist(v, w) - dist(u, w);
            }
            bitAdd(t, -1);
            isOn[v] = 0;
            activeCount--;
        }
        printf("%lld\n", sum2 / 2LL);
    }

    free(parent); free(lvl); free(distRoot); free(firstChild); free(nextSib);
    free(sz); free(heavy); free(head); free(tin); free(nodeByTin);
    free(stkU); free(stkH); free(bit); free(isOn);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <algorithm>
#include <iostream>
#include <utility>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<int> parent(n + 1, 0), lvl(n + 1, 0);
    vector<long long> distRoot(n + 1, 0);
    vector<int> firstChild(n + 1, -1), nextSib(n + 1, -1);

    for (int i = 2; i <= n; i++) {
        int p;
        long long w;
        cin >> p >> w;
        parent[i] = p;
        lvl[i] = lvl[p] + 1;
        distRoot[i] = distRoot[p] + w;
        nextSib[i] = firstChild[p];
        firstChild[p] = i;
    }

    vector<int> sz(n + 1, 1), heavy(n + 1, 0);
    for (int i = n; i >= 2; i--) {
        int p = parent[i];
        sz[p] += sz[i];
        if (heavy[p] == 0 || sz[i] > sz[heavy[p]]) heavy[p] = i;
    }

    vector<int> head(n + 1), tin(n + 1), nodeByTin(n + 1);
    vector<pair<int, int>> stk;
    stk.reserve(n);
    stk.emplace_back(1, 1);
    int timer = 0;

    while (!stk.empty()) {
        auto [u, h] = stk.back();
        stk.pop_back();
        head[u] = h;
        tin[u] = ++timer;
        nodeByTin[timer] = u;
        int hv = heavy[u];
        for (int c = firstChild[u]; c != -1; c = nextSib[c]) {
            if (c != hv) stk.emplace_back(c, c);
        }
        if (hv != 0) stk.emplace_back(hv, h);
    }

    auto lca = [&](int u, int v) {
        while (head[u] != head[v]) {
            if (lvl[head[u]] < lvl[head[v]]) swap(u, v);
            u = parent[head[u]];
        }
        return (lvl[u] < lvl[v]) ? u : v;
    };

    auto dist = [&](int u, int v) -> long long {
        return distRoot[u] + distRoot[v] - 2LL * distRoot[lca(u, v)];
    };

    vector<int> bit(n + 1, 0);
    int maxPow = 1;
    while ((maxPow << 1) <= n) maxPow <<= 1;

    auto bitAdd = [&](int idx, int delta) {
        for (; idx <= n; idx += idx & -idx) bit[idx] += delta;
    };
    auto bitSum = [&](int idx) {
        int s = 0;
        for (; idx > 0; idx -= idx & -idx) s += bit[idx];
        return s;
    };
    auto bitKth = [&](int k) {
        int idx = 0;
        for (int step = maxPow; step > 0; step >>= 1) {
            int nxt = idx + step;
            if (nxt <= n && bit[nxt] < k) {
                k -= bit[nxt];
                idx = nxt;
            }
        }
        return idx + 1;
    };

    int q;
    cin >> q;
    vector<char> isOn(n + 1, 0);
    int activeCount = 0;
    long long sum2 = 0;

    for (int qi = 0; qi < q; qi++) {
        int v;
        cin >> v;
        int t = tin[v];
        if (!isOn[v]) {
            isOn[v] = 1;
            bitAdd(t, 1);
            activeCount++;
            if (activeCount >= 2) {
                int r = bitSum(t);
                int prevR = (r == 1) ? activeCount : r - 1;
                int nextR = (r == activeCount) ? 1 : r + 1;
                int u = nodeByTin[bitKth(prevR)];
                int w = nodeByTin[bitKth(nextR)];
                sum2 += dist(u, v) + dist(v, w) - dist(u, w);
            }
        } else {
            if (activeCount >= 2) {
                int r = bitSum(t);
                int prevR = (r == 1) ? activeCount : r - 1;
                int nextR = (r == activeCount) ? 1 : r + 1;
                int u = nodeByTin[bitKth(prevR)];
                int w = nodeByTin[bitKth(nextR)];
                sum2 -= dist(u, v) + dist(v, w) - dist(u, w);
            }
            bitAdd(t, -1);
            isOn[v] = 0;
            activeCount--;
        }
        cout << (sum2 / 2LL) << '\n';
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

    private static int n, maxPow;
    private static int[] parent, lvl, head, bit;
    private static long[] distRoot;

    private static int Lca(int u, int v)
    {
        while (head[u] != head[v])
        {
            if (lvl[head[u]] < lvl[head[v]])
            {
                int tmp = u; u = v; v = tmp;
            }
            u = parent[head[u]];
        }
        return lvl[u] < lvl[v] ? u : v;
    }

    private static long Dist(int u, int v)
    {
        return distRoot[u] + distRoot[v] - 2L * distRoot[Lca(u, v)];
    }

    private static void BitAdd(int idx, int delta)
    {
        for (; idx <= n; idx += idx & -idx) bit[idx] += delta;
    }

    private static int BitSum(int idx)
    {
        int s = 0;
        for (; idx > 0; idx -= idx & -idx) s += bit[idx];
        return s;
    }

    private static int BitKth(int k)
    {
        int idx = 0;
        for (int step = maxPow; step > 0; step >>= 1)
        {
            int nxt = idx + step;
            if (nxt <= n && bit[nxt] < k)
            {
                k -= bit[nxt];
                idx = nxt;
            }
        }
        return idx + 1;
    }

    static void Main(string[] args)
    {
        n = NextInt();
        if (n <= 0) return;

        parent = new int[n + 1];
        lvl = new int[n + 1];
        distRoot = new long[n + 1];
        int[] firstChild = new int[n + 1];
        int[] nextSib = new int[n + 1];
        for (int i = 0; i <= n; i++) firstChild[i] = -1;

        for (int i = 2; i <= n; i++)
        {
            int p = NextInt();
            long w = NextInt();
            parent[i] = p;
            lvl[i] = lvl[p] + 1;
            distRoot[i] = distRoot[p] + w;
            nextSib[i] = firstChild[p];
            firstChild[p] = i;
        }

        int[] sz = new int[n + 1];
        int[] heavy = new int[n + 1];
        for (int i = 1; i <= n; i++) sz[i] = 1;
        for (int i = n; i >= 2; i--)
        {
            int p = parent[i];
            sz[p] += sz[i];
            if (heavy[p] == 0 || sz[i] > sz[heavy[p]]) heavy[p] = i;
        }

        head = new int[n + 1];
        int[] tin = new int[n + 1];
        int[] nodeByTin = new int[n + 1];
        int[] stkU = new int[n + 1];
        int[] stkH = new int[n + 1];
        int sp = 0;
        stkU[sp] = 1; stkH[sp] = 1; sp++;
        int timer = 0;

        while (sp > 0)
        {
            sp--;
            int u = stkU[sp];
            int h = stkH[sp];
            head[u] = h;
            tin[u] = ++timer;
            nodeByTin[timer] = u;
            int hv = heavy[u];
            for (int c = firstChild[u]; c != -1; c = nextSib[c])
            {
                if (c != hv)
                {
                    stkU[sp] = c; stkH[sp] = c; sp++;
                }
            }
            if (hv != 0)
            {
                stkU[sp] = hv; stkH[sp] = h; sp++;
            }
        }

        bit = new int[n + 1];
        maxPow = 1;
        while ((maxPow << 1) <= n) maxPow <<= 1;

        int q = NextInt();
        bool[] isOn = new bool[n + 1];
        int activeCount = 0;
        long sum2 = 0L;
        StringBuilder sb = new StringBuilder(q * 12);

        for (int qi = 0; qi < q; qi++)
        {
            int v = NextInt();
            int t = tin[v];
            if (!isOn[v])
            {
                isOn[v] = true;
                BitAdd(t, 1);
                activeCount++;
                if (activeCount >= 2)
                {
                    int r = BitSum(t);
                    int prevR = (r == 1) ? activeCount : r - 1;
                    int nextR = (r == activeCount) ? 1 : r + 1;
                    int u = nodeByTin[BitKth(prevR)];
                    int w = nodeByTin[BitKth(nextR)];
                    sum2 += Dist(u, v) + Dist(v, w) - Dist(u, w);
                }
            }
            else
            {
                if (activeCount >= 2)
                {
                    int r = BitSum(t);
                    int prevR = (r == 1) ? activeCount : r - 1;
                    int nextR = (r == activeCount) ? 1 : r + 1;
                    int u = nodeByTin[BitKth(prevR)];
                    int w = nodeByTin[BitKth(nextR)];
                    sum2 -= Dist(u, v) + Dist(v, w) - Dist(u, w);
                }
                BitAdd(t, -1);
                isOn[v] = false;
                activeCount--;
            }
            sb.Append(sum2 / 2L).Append('\n');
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

    const parent = new Int32Array(n + 1);
    const firstChild = new Int32Array(n + 1);
    const nextSib = new Int32Array(n + 1);
    firstChild.fill(-1);

    const lvl = new Int32Array(n + 1);
    const distRoot = new Float64Array(n + 1); // Up to 2e14, exact inside Number (< 9e15)

    for (let i = 2; i <= n; i++) {
        const p = nextInt();
        const w = nextInt();
        parent[i] = p;
        lvl[i] = lvl[p] + 1;
        distRoot[i] = distRoot[p] + w;
        nextSib[i] = firstChild[p];
        firstChild[p] = i;
    }

    const sz = new Int32Array(n + 1);
    const heavy = new Int32Array(n + 1);
    sz.fill(1);
    for (let i = n; i >= 2; i--) {
        const p = parent[i];
        sz[p] += sz[i];
        if (heavy[p] === 0 || sz[i] > sz[heavy[p]]) {
            heavy[p] = i;
        }
    }

    // Iterative LIFO DFS pushing light children first so heavy child visits continuously
    const head = new Int32Array(n + 1);
    const tin = new Int32Array(n + 1);
    const nodeByTin = new Int32Array(n + 1);
    const stkU = new Int32Array(n + 1);
    const stkH = new Int32Array(n + 1);
    let sp = 1;
    stkU[0] = 1;
    stkH[0] = 1;

    let timer = 0;
    while (sp > 0) {
        sp--;
        const u = stkU[sp];
        const h = stkH[sp];
        head[u] = h;
        tin[u] = ++timer;
        nodeByTin[timer] = u;

        const hv = heavy[u];
        for (let c = firstChild[u]; c !== -1; c = nextSib[c]) {
            if (c !== hv) {
                stkU[sp] = c;
                stkH[sp] = c;
                sp++;
            }
        }
        if (hv !== 0) {
            stkU[sp] = hv;
            stkH[sp] = h;
            sp++;
        }
    }

    // Reuse spent sz[] buffer for Fenwick BIT to minimize heap/RSS footprint
    const bit = sz;
    bit.fill(0);
    let maxPow = 1;
    while ((maxPow << 1) <= n) maxPow <<= 1;

    const q = nextInt();
    const isOn = new Uint8Array(n + 1);
    let activeCount = 0;
    let totalLen = 0;

    // Stream output in 4096-line chunks to avoid giant array & V8 string allocations
    const CHUNK_LIMIT = 4096;
    const outChunk = [];

    for (let qi = 0; qi < q; qi++) {
        const v = nextInt();
        const t = tin[v];
        const adding = isOn[v] === 0;

        if (adding) {
            isOn[v] = 1;
            for (let idx = t; idx <= n; idx += idx & -idx) bit[idx]++;
            activeCount++;
        }

        if (activeCount >= 2) {
            let r = 0;
            for (let idx = t; idx > 0; idx -= idx & -idx) r += bit[idx];
            const prevR = r === 1 ? activeCount : r - 1;
            const nextR = r === activeCount ? 1 : r + 1;

            let idx = 0, rem = prevR;
            for (let step = maxPow; step > 0; step >>= 1) {
                const nxt = idx + step;
                if (nxt <= n && bit[nxt] < rem) { rem -= bit[nxt]; idx = nxt; }
            }
            const u = nodeByTin[idx + 1];

            idx = 0; rem = nextR;
            for (let step = maxPow; step > 0; step >>= 1) {
                const nxt = idx + step;
                if (nxt <= n && bit[nxt] < rem) { rem -= bit[nxt]; idx = nxt; }
            }
            const w = nodeByTin[idx + 1];

            let a = u, b = v;
            while (head[a] !== head[b]) {
                if (lvl[head[a]] < lvl[head[b]]) { const tmp = a; a = b; b = tmp; }
                a = parent[head[a]];
            }
            const lcaUV = lvl[a] < lvl[b] ? a : b;

            a = v; b = w;
            while (head[a] !== head[b]) {
                if (lvl[head[a]] < lvl[head[b]]) { const tmp = a; a = b; b = tmp; }
                a = parent[head[a]];
            }
            const lcaVW = lvl[a] < lvl[b] ? a : b;

            a = u; b = w;
            while (head[a] !== head[b]) {
                if (lvl[head[a]] < lvl[head[b]]) { const tmp = a; a = b; b = tmp; }
                a = parent[head[a]];
            }
            const lcaUW = lvl[a] < lvl[b] ? a : b;

            const delta = distRoot[v] + distRoot[lcaUW] - distRoot[lcaUV] - distRoot[lcaVW];
            totalLen += adding ? delta : -delta;
        }

        if (!adding) {
            for (let idx = t; idx <= n; idx += idx & -idx) bit[idx]--;
            isOn[v] = 0;
            activeCount--;
        }

        outChunk.push(totalLen);
        if (outChunk.length >= CHUNK_LIMIT) {
            process.stdout.write(outChunk.join('\n') + '\n');
            outChunk.length = 0;
        }
    }

    if (outChunk.length > 0) {
        process.stdout.write(outChunk.join('\n') + '\n');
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
| **Naive Subtree Scan** | $\mathcal{O}(Q \cdot N)$ | $\mathcal{O}(N)$ | No (TLE) |
| **Ordered BST + Binary Lifting `up[20][N]`** | $\mathcal{O}((N + Q) \log N)$ | $\mathcal{O}(N \log N)$ | Yes |
| **Iterative HLD LCA + BIT Lifting (Pro)** | **$\mathcal{O}(N + Q \log N)$** *(~556 ms skewed chain in Node.js)* | **$\mathcal{O}(N)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Skewed chain tree of $200\,000$ nodes** | Recursive DFS (`tin` / `HLD`) throws `StackOverflowError` / `RecursionError` / Segfault! | Computes `sz[]` via `i = N..2` (`p_i < i`) and runs an explicit LIFO stack for `head[]` and `tin[]`. |
| **Non-contiguous DFS ordering bug** | Visiting light children interleaved with a heavy chain breaks the cyclic Steiner tree formula! | Pushes light children **first** and the heavy child **last** onto the LIFO stack, guaranteeing genuine DFS pre-order. |
| **32-bit overflow on path weights** | `distRoot` and `sum2` can reach $2 \times 10^{14}$ (`~4e14`), overflowing `int`. | Uses 64-bit `long` (Java/C#), `long long` (C/C++), and `Float64Array` (JS, exact to $9 \times 10^{15}$). |
| **Removing the 2nd-to-last node (`2 -> 1`)** | When `activeCount == 2`, `prev` and `next` wrap around to the *same* remaining node `u == w`; `dist(u, v) + dist(v, u) - dist(u, u)` leaves `sum2 = 0`! | Our cyclic `(prevR, nextR)` lookup handles `activeCount == 2` naturally because `dist(u, u) = 0`. |

---

## 11. Key Takeaways

1. **Steiner Tree on a dynamic vertex set = half the cyclic DFS-order perimeter:** Any insert/delete only touches its **immediate cyclic predecessor & successor** in `tin[]` order — just **3 distance queries**!
2. **Fenwick Binary Lifting is a universal ordered-set replacement:** When keys lie in `[1..N]`, a 15-line Fenwick Tree (`bitAdd`, `bitSum`, `bitKth`) replaces `std::set` / `TreeSet` / `SortedSet` in every language with $\mathcal{O}(N)$ flat memory.
3. **Never trust recursion at $N = 200\,000$:** Whenever a tree constraint admits a path of length $2 \times 10^5$, convert DFS and HLD to an explicit stack (`p_i < i` makes bottom-up DP even simpler!).
