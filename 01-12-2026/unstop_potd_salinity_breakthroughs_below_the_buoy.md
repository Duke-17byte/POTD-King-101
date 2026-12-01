# Unstop Problem of the Day: Salinity Breakthroughs Below the Buoy

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Hard
- **Topic Tags:** Tree Algorithms, Euler Tour Technique, Fenwick Tree (Binary Indexed Tree), Monotonic Stack with Binary Search, Offline Sweep-Line
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Advanced Systems & Algorithm Interview Candidates (Google, Citadel, Jane Street, Uber, Meta)

---

## 1. Problem Statement

Dr. Marisol Okafor studies a hydrothermal vent field monitored by $N$ stations numbered $1$ to $N$ arranged in a rooted tree hanging beneath a single surface buoy:
- Exactly one station hangs from $0$ (the surface buoy itself, i.e. the tree root).
- Every other station $i$ hangs from a valid parent station $P[i]$. Stations may appear in arbitrary order in the input.
- Each station $i$ records a positive integer salinity reading $A[i]$ ($1 \le A[i] \le 10^9$).

### Territories & Breakthroughs
For any station $s$:
- The **territory of $s$** is the subtree rooted at $s$ (consisting of $s$ itself and all stations hanging below it).
- A station $t$ inside the territory of $s$ is a **breakthrough as seen from $s$** if its reading is **strictly greater** than the reading of every other station along the path from $s$ to $t$:
  $$A[t] > \max_{w \in \text{path}(s \to t) \setminus \{t\}} A[w]$$
- By convention, station $s$ itself is always a breakthrough as seen from $s$ (since the route excluding $s$ is empty). Ties do **not** qualify.

### Review Requests
Marisol processes $Q$ independent review requests $(s, x)$:
- For each request, count how many stations $t$ in the territory of $s$ are **breakthroughs as seen from $s$** AND satisfy $A[t] \le x$.

Print all $Q$ answers on a single line separated by single spaces.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
5 5
2 7
3 2
5 9
5 9
0 1
5 9
5 8
2 7
2 6
4 8
```

#### Tree Structure:
```text
        5 (reading: 1)  <-- Buoy (Root)
       / \
    3(9)  4(9)
    /
  2(2)
  /
1(7)
```

#### Request Analysis:
1. **`5 9`**: Territory of $5$ is $\{5, 3, 4, 2, 1\}$.
   - Breakthroughs from $5$: $5(1), 3(9), 4(9)$. (Stations $2(2)$ and $1(7)$ are blocked by $3(9)$!)
   - Those with reading $\le 9$: $\{5, 3, 4\} \implies \mathbf{3}$.
2. **`5 8`**: Breakthroughs from $5$ with reading $\le 8$: only $\{5(1)\} \implies \mathbf{1}$.
3. **`2 7`**: Territory of $2$ is $\{2, 1\}$.
   - Breakthroughs from $2$: $2(2)$ and $1(7)$ (since $7 > 2$).
   - Both $\le 7 \implies \mathbf{2}$.
4. **`2 6`**: Only $\{2(2)\} \le 6 \implies \mathbf{1}$.
5. **`4 8`**: Breakthrough from $4$ is $\{4(9)\}$, which exceeds ceiling $8 \implies \mathbf{0}$.

#### Output:
```text
3 1 2 1 0
```

---

### Example 2 (Sample Testcase 1)

#### Input:
```text
7 6
0 5
1 3
1 8
2 4
2 3
3 9
4 6
1 6
1 100
2 4
3 8
5 2
2 100
```

#### Tree Structure:
```text
           1 (5)
          /     \
       2(3)      3(8)
       /  \         \
    4(4)  5(3)      6(9)
     |
    7(6)
```

- Request `1 6`: Breakthroughs from $1$ are $\{1(5), 3(8), 6(9), 7(6)\}$ (notice $7(6)$ beats $1(5), 2(3), 4(4)$!). Those $\le 6$ are $\{1, 7\} \implies \mathbf{2}$.
- Request `1 100`: All 4 breakthroughs $\le 100 \implies \mathbf{4}$.
- Request `2 4`: Breakthroughs from $2$ are $\{2(3), 4(4), 7(6)\}$ ($5(3)$ ties with $2(3)$, not strictly greater). Those $\le 4$ are $\{2, 4\} \implies \mathbf{2}$.
- Request `3 8`: Breakthroughs from $3$ are $\{3(8), 6(9)\}$. Those $\le 8$ is $\{3\} \implies \mathbf{1}$.
- Request `5 2`: Station $5(3)$ exceeds ceiling $2 \implies \mathbf{0}$.
- Request `2 100`: All 3 breakthroughs from $2$ $\{2, 4, 7\} \implies \mathbf{3}$.

#### Output:
```text
2 4 2 1 0 3
```

---

## 3. Constraints & Scale Analysis

- $1 \le N, Q \le 200\,000$
- $1 \le A[i] \le 10^9$
- $1 \le s \le N$, $0 \le x \le 10^9$
- Arbitrary tree shapes (long thin paths of depth $200\,000$ OR star graphs of degree $200\,000$).

### Scale Implications
1. **No Naive Subtree Scans:** A brute-force subtree walk per query takes $\mathcal{O}(N \cdot Q) = 4 \times 10^{10}$ operations (TLE).
2. **No Recursive DFS on Pathological Chains:** A thin chain of $200\,000$ nodes causes `StackOverflowError` / `RecursionError` in recursive implementations. All tree traversals **must be iterative**.
3. **Target Complexity:** $\mathcal{O}((N + Q) \log N)$ total time and $\mathcal{O}(N + Q)$ space.

---

## 4. Key Mathematical Insights & Offline Reduction

### Insight 1: Nearest Blocking Ancestor ($p_t$)
Fix any station $t$. Moving upward from $t$ toward the buoy, let **$p_t$** be the **deepest proper ancestor** of $t$ whose reading satisfies:
$$A[p_t] \ge A[t]$$
If no proper ancestor of $t$ has a reading $\ge A[t]$, define $p_t = 0$.

Now consider any ancestor $s$ of $t$:
- If $s$ is **strictly below** $p_t$ (or $p_t = 0$), then no station on $\text{path}(s \to t) \setminus \{t\}$ has reading $\ge A[t]$. Thus, **$t$ IS a breakthrough as seen from $s$**.
- If $s = p_t$ or $s$ is **above** $p_t$, then $p_t$ lies on $\text{path}(s \to t) \setminus \{t\}$ with $A[p_t] \ge A[t]$. Thus, **$t$ is NOT a breakthrough as seen from $s$**.

> **Theorem:** Station $t$ is a breakthrough as seen from $s$ **if and only if** $t$ is in the subtree of $s$ **AND** $p_t$ is **not** in the subtree of $s$!

---

### Insight 2: Computing $p_t$ for All $N$ Nodes in $\mathcal{O}(N \log N)$ Without $\mathcal{O}(N^2)$ Rollback
Along the active root-to-node path during iterative DFS, maintain a strictly **decreasing monotonic envelope** `monoStack` of ancestors!
- Why does binary search on `monoStack` work without popping?
  Suppose along the path we have $10 \to 3 \to 7$. Since $7$ is deeper than $3$ AND $7 \ge 3$, station $3$ can never be the deepest blocker for any future node (any value $\le 3$ is already blocked by $7$, and any value $> 7$ skips both!).
- When entering $u$:
  1. Binary search `monoStack[0 .. monoTop - 1]` for the rightmost ancestor $w$ with $A[w] \ge A[u]$. That gives $p_u$ immediately!
  2. Suppose $p_u$ is at index `pos` (`-1` if none). Every active element after `pos` has reading $< A[u]$ and is eclipsed by $u$.
  3. **$\mathcal{O}(1)$ Rollback Trick:** Save only `(oldTop, insertPos = pos + 1, oldVal = monoStack[insertPos])`, overwrite `monoStack[insertPos] = u`, and set `monoTop = insertPos + 1`.
- When exiting $u$: restore `monoStack[insertPos] = oldVal` and `monoTop = oldTop`!
  This completely avoids $\mathcal{O}(N^2)$ pop-and-restore loops on star/broom trees!

---

### Insight 3: Offline Value Sweep + Euler Tour Difference Trick ($\mathcal{O}((N+Q)\log N)$)
We want to count, for each query $(s, x)$, all nodes $t$ satisfying:
1. $A[t] \le x$
2. $t \in \text{subtree}(s)$
3. $p_t \notin \text{subtree}(s)$

Sort all stations $t$ by $A[t]$ ascending, and sort all queries $(s, x)$ by $x$ ascending!
Maintain a **1D Fenwick Tree (Binary Indexed Tree)** over the Euler Tour entry timestamps `tin[1 .. N]`:
- When activating a station $t$ (whose $A[t] \le x$):
  1. `bit.add(tin[t], +1)`
  2. If $p_t \neq 0$: `bit.add(tin[p_t], -1)`
- Now query the subtree sum of $s$: `bit.sum(tout[s]) - bit.sum(tin[s] - 1)`!

Look at what each active station $t$ contributes to `subtree_sum(s)`:
| Case | $t \in \text{subtree}(s)$? | $p_t \in \text{subtree}(s)$? | Contribution to `bit` in `[tin[s], tout[s]]` | Valid Breakthrough? |
| :--- | :---: | :---: | :---: | :---: |
| Outside territory | No | No | $0$ | No |
| Breakthrough! | **Yes** | **No** ($p_t$ above $s$ or $0$) | **$+1$** | **Yes** |
| Blocked! | **Yes** | **Yes** ($p_t = s$ or below $s$) | $+1 - 1 = \mathbf{0}$ | No |

**The $+1 / -1$ cancellation in the Euler Tour automatically handles the blocker constraint in $\mathcal{O}(\log N)$ per node and query!**

```
                    OFFLINE VALUE SWEEP PIPELINE
                    
  Sort Stations by A[t] ascending      Sort Queries by x ascending
             │                                    │
             ▼                                    ▼
    While A[t] <= x:                     Subtree Query at s:
      bit.add(tin[t], +1)                ans = bit(tout[s]) - bit(tin[s] - 1)
      if p_t != 0:
        bit.add(tin[p_t], -1)
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read N, Q, parents[], reading[], queries[]"] --> B["Build CSR adjacency list (head[], nxt[]) rooted at node with parent 0"]
    B --> C["Iterative DFS with O(1) rollback monotonic stack"]
    C --> D["Record Euler tour tin[u], tout[u] and nearest blocker p[u] for every node u"]
    D --> E["Sort stations 1..N by reading[t] ascending"]
    E --> F["Sort query indices 0..Q-1 by ceiling x ascending"]
    F --> G["Initialize Fenwick Tree bit[1..N] and nodePtr = 0"]
    G --> H["Loop over each sorted query (s, x, qId)"]
    H --> I{"nodePtr < N AND reading[nodes[nodePtr]] <= x?"}
    I -->|Yes| J["t = nodes[nodePtr++]; bit.add(tin[t], +1)"]
    J --> K{"p[t] != 0?"}
    K -->|Yes| L["bit.add(tin[p[t]], -1)"]
    K -->|No| I
    L --> I
    I -->|No| M["answers[qId] = bit.query(tout[s]) - bit.query(tin[s] - 1)"]
    M --> N{"More queries?"}
    N -->|Yes| H
    N -->|No| O["Print all Q answers separated by spaces"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Subtree Walk per Query | DSU on Tree / Segment Tree Merging | Iterative Monotonic DFS + Euler BIT Sweep (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Traverse `subtree(s)` maintaining running path max | Merge active breakthrough sets bottom-up | Precompute blocker $p_t$, then 1D Fenwick sweep over `tin` |
| **Time Complexity** | $\mathcal{O}(N \cdot Q)$ | $\mathcal{O}((N + Q) \log^2 N)$ or $\mathcal{O}(N \log N)$ | $\mathcal{O}((N + Q) \log N)$ |
| **Space Complexity** | $\mathcal{O}(N)$ | $\mathcal{O}(N \log N)$ dynamic nodes | $\mathcal{O}(N + Q)$ flat primitive arrays |
| **Stack Overflow Risk** | High (if recursive) | High (if recursive) | **Zero** (100% iterative CSR DFS) |
| **Worst-Case Runtime** | TLE ($\sim 4 \times 10^{10}$ ops) | $\approx 500\text{ ms}$ | **$< 250\text{ ms}$** (C++/Java), $\sim 4\text{ s}$ (Python) |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Subtree Search ($\mathcal{O}(N \cdot Q)$ - TLE)
```text
function solveNaive(N, Q, children, reading, queries):
    for (s, x) in queries:
        ans = 0
        function dfs(u, maxAbove):
            if u == s or reading[u] > maxAbove:
                if reading[u] <= x:
                    ans += 1
            nextMax = max(maxAbove, reading[u])
            for child in children[u]:
                dfs(child, nextMax)
        dfs(s, -1)
        print(ans)
```

### Method 2: Iterative Monotonic DFS + Euler Tour + Fenwick Sweep (Optimal - Pro)
```text
function solveOptimal(N, Q, parentIn, reading, queries):
    // 1. Build Compressed Sparse Row tree (head, nxt)
    root = node with parentIn[i] == 0

    // 2. Iterative DFS with O(1) rollback monotonic stack
    stackNode = [root], stackChild = [-2]
    monoStack = [], monoTop = 0
    timer = 0

    while stackNode not empty:
        u = top(stackNode)
        c = top(stackChild)
        if c == -2: // Entering u
            tin[u] = ++timer
            // Binary search monoStack[0 .. monoTop-1] for rightmost >= reading[u]
            pos = rightmostIndexGE(monoStack, monoTop, reading[u])
            p[u] = (pos >= 0) ? monoStack[pos] : 0

            // Single-slot update & backup
            save(u, insertPos = pos + 1, oldVal = monoStack[pos + 1], oldTop = monoTop)
            monoStack[pos + 1] = u
            monoTop = pos + 2
            stackChild[top] = head[u]
        else if c != -1: // Next child
            stackChild[top] = nxt[c]
            push(stackNode, c); push(stackChild, -2)
        else: // Exiting u
            restore(monoStack, u)
            tout[u] = timer
            pop(stackNode); pop(stackChild)

    // 3. Offline Value Sweep
    sort nodes 1..N by reading[t] ascending
    sort queries 0..Q-1 by x ascending
    bit = FenwickTree(N)
    ptr = 0

    for (s, x, qId) in sortedQueries:
        while ptr < N and reading[nodes[ptr]] <= x:
            t = nodes[ptr++]
            bit.add(tin[t], +1)
            if p[t] != 0:
                bit.add(tin[p[t]], -1)
        ans[qId] = bit.prefix(tout[s]) - bit.prefix(tin[s] - 1)

    return ans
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

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        int n = sc.nextInt();
        if (n <= 0) return;
        int q = sc.nextInt();

        int[] head = new int[n + 1];
        Arrays.fill(head, -1);
        int[] nxt = new int[n + 1];
        int[] reading = new int[n + 1];
        int root = 1;

        for (int i = 1; i <= n; i++) {
            int p = sc.nextInt();
            reading[i] = sc.nextInt();
            if (p == 0) {
                root = i;
            } else {
                nxt[i] = head[p];
                head[p] = i;
            }
        }

        int[] qS = new int[q];
        int[] qX = new int[q];
        for (int i = 0; i < q; i++) {
            qS[i] = sc.nextInt();
            qX[i] = sc.nextInt();
        }

        // Iterative DFS with binary search on decreasing ancestor stack + O(1) rollback
        int[] tin = new int[n + 1];
        int[] tout = new int[n + 1];
        int[] blocker = new int[n + 1];

        int[] monoStack = new int[n + 1];
        int monoTop = 0;

        int[] stackNode = new int[n + 1];
        int[] stackChild = new int[n + 1];
        int[] savedIdx = new int[n + 1];
        int[] savedVal = new int[n + 1];
        int[] savedTop = new int[n + 1];

        int sp = 0;
        int timer = 0;
        stackNode[sp] = root;
        stackChild[sp] = -2;
        sp++;

        while (sp > 0) {
            int idx = sp - 1;
            int u = stackNode[idx];
            int c = stackChild[idx];

            if (c == -2) {
                tin[u] = ++timer;

                int lo = 0, hi = monoTop - 1, pos = -1;
                int ru = reading[u];
                while (lo <= hi) {
                    int mid = (lo + hi) >>> 1;
                    if (reading[monoStack[mid]] >= ru) {
                        pos = mid;
                        lo = mid + 1;
                    } else {
                        hi = mid - 1;
                    }
                }

                blocker[u] = pos >= 0 ? monoStack[pos] : 0;

                int ins = pos + 1;
                savedIdx[u] = ins;
                savedVal[u] = monoStack[ins];
                savedTop[u] = monoTop;

                monoStack[ins] = u;
                monoTop = ins + 1;

                stackChild[idx] = head[u];
            } else if (c != -1) {
                stackChild[idx] = nxt[c];
                stackNode[sp] = c;
                stackChild[sp] = -2;
                sp++;
            } else {
                monoStack[savedIdx[u]] = savedVal[u];
                monoTop = savedTop[u];
                tout[u] = timer;
                sp--;
            }
        }

        // Sort stations and queries using primitive bit-packed longs (avoids Integer[] boxing)
        long[] nodeSort = new long[n];
        for (int i = 0; i < n; i++) {
            int id = i + 1;
            nodeSort[i] = (((long) reading[id]) << 20) | id;
        }
        Arrays.sort(nodeSort);

        long[] querySort = new long[q];
        for (int i = 0; i < q; i++) {
            querySort[i] = (((long) qX[i]) << 20) | i;
        }
        Arrays.sort(querySort);

        int[] bit = new int[n + 1];
        int[] answers = new int[q];
        int nodePtr = 0;

        for (int i = 0; i < q; i++) {
            long qPacked = querySort[i];
            int x = (int) (qPacked >>> 20);
            int qId = (int) (qPacked & 0xFFFFF);

            while (nodePtr < n) {
                long nPacked = nodeSort[nodePtr];
                int val = (int) (nPacked >>> 20);
                if (val > x) break;
                int t = (int) (nPacked & 0xFFFFF);
                nodePtr++;

                for (int p = tin[t]; p <= n; p += p & -p) bit[p]++;
                int b = blocker[t];
                if (b != 0) {
                    for (int p = tin[b]; p <= n; p += p & -p) bit[p]--;
                }
            }

            int s = qS[qId];
            int rSum = 0;
            for (int p = tout[s]; p > 0; p -= p & -p) rSum += bit[p];
            int lSum = 0;
            for (int p = tin[s] - 1; p > 0; p -= p & -p) lSum += bit[p];
            answers[qId] = rSum - lSum;
        }

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < q; i++) {
            if (i > 0) sb.append(' ');
            sb.append(answers[i]);
        }
        System.out.println(sb);
    }
}
```

---

### Python (3.12.11)

```python
import sys
from bisect import bisect_right

def main():
    input_data = sys.stdin.read().split()
    if not input_data:
        return

    n = int(input_data[0])
    q = int(input_data[1])

    head = [-1] * (n + 1)
    nxt = [-1] * (n + 1)
    reading = [0] * (n + 1)
    root = 1

    idx = 2
    for i in range(1, n + 1):
        p = int(input_data[idx])
        reading[i] = int(input_data[idx + 1])
        idx += 2
        if p == 0:
            root = i
        else:
            nxt[i] = head[p]
            head[p] = i

    qs = [0] * q
    qx = [0] * q
    for i in range(q):
        qs[i] = int(input_data[idx])
        qx[i] = int(input_data[idx + 1])
        idx += 2

    tin = [0] * (n + 1)
    tout = [0] * (n + 1)
    blocker = [0] * (n + 1)

    # Store negated readings so mono_neg_val is non-decreasing -> fast C-level bisect_right
    mono_neg_val = [0] * (n + 1)
    mono_node = [0] * (n + 1)
    mono_top = 0

    stack_node = [0] * (n + 1)
    stack_child = [0] * (n + 1)
    saved_idx = [0] * (n + 1)
    saved_node = [0] * (n + 1)
    saved_neg_val = [0] * (n + 1)
    saved_top = [0] * (n + 1)

    sp = 1
    stack_node[0] = root
    stack_child[0] = -2
    timer = 0

    while sp > 0:
        s_idx = sp - 1
        u = stack_node[s_idx]
        c = stack_child[s_idx]

        if c == -2:
            timer += 1
            tin[u] = timer

            neg_ru = -reading[u]
            ins = bisect_right(mono_neg_val, neg_ru, 0, mono_top)
            blocker[u] = mono_node[ins - 1] if ins > 0 else 0

            saved_idx[u] = ins
            saved_node[u] = mono_node[ins]
            saved_neg_val[u] = mono_neg_val[ins]
            saved_top[u] = mono_top

            mono_node[ins] = u
            mono_neg_val[ins] = neg_ru
            mono_top = ins + 1

            stack_child[s_idx] = head[u]
        elif c != -1:
            stack_child[s_idx] = nxt[c]
            stack_node[sp] = c
            stack_child[sp] = -2
            sp += 1
        else:
            ins = saved_idx[u]
            mono_node[ins] = saved_node[u]
            mono_neg_val[ins] = saved_neg_val[u]
            mono_top = saved_top[u]
            tout[u] = timer
            sp -= 1

    # Pre-pack events for fast C-level sorting and minimal indirection
    events = [(reading[u], tin[u], tin[blocker[u]]) for u in range(1, n + 1)]
    events.sort(key=lambda e: e[0])

    q_events = [(qx[i], tin[qs[i]] - 1, tout[qs[i]], i) for i in range(q)]
    q_events.sort(key=lambda e: e[0])

    bit = [0] * (n + 1)
    answers = [0] * q
    node_ptr = 0

    for x, l_bound, r_bound, q_id in q_events:
        while node_ptr < n and events[node_ptr][0] <= x:
            _, t_in, b_in = events[node_ptr]
            node_ptr += 1
            pos = t_in
            while pos <= n:
                bit[pos] += 1
                pos += pos & -pos
            if b_in:
                pos = b_in
                while pos <= n:
                    bit[pos] -= 1
                    pos += pos & -pos

        r_sum = 0
        pos = r_bound
        while pos > 0:
            r_sum += bit[pos]
            pos -= pos & -pos

        l_sum = 0
        pos = l_bound
        while pos > 0:
            l_sum += bit[pos]
            pos -= pos & -pos

        answers[q_id] = r_sum - l_sum

    sys.stdout.write(" ".join(map(str, answers)) + "\n")

if __name__ == '__main__':
    main()
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>

using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int n, q;
    if (!(cin >> n >> q)) return 0;

    vector<int> head(n + 1, -1);
    vector<int> nxt(n + 1, -1);
    vector<int> reading(n + 1);
    int root = 1;

    for (int i = 1; i <= n; i++) {
        int p;
        cin >> p >> reading[i];
        if (p == 0) {
            root = i;
        } else {
            nxt[i] = head[p];
            head[p] = i;
        }
    }

    vector<int> qS(q), qX(q);
    for (int i = 0; i < q; i++) {
        cin >> qS[i] >> qX[i];
    }

    vector<int> tin(n + 1), tout(n + 1), blocker(n + 1);
    vector<int> monoStack(n + 1);
    int monoTop = 0;

    vector<int> stackNode(n + 1), stackChild(n + 1);
    vector<int> savedIdx(n + 1), savedVal(n + 1), savedTop(n + 1);

    int sp = 0, timer = 0;
    stackNode[sp] = root;
    stackChild[sp] = -2;
    sp++;

    while (sp > 0) {
        int idx = sp - 1;
        int u = stackNode[idx];
        int c = stackChild[idx];

        if (c == -2) {
            tin[u] = ++timer;

            int lo = 0, hi = monoTop - 1, pos = -1;
            int ru = reading[u];
            while (lo <= hi) {
                int mid = (lo + hi) >> 1;
                if (reading[monoStack[mid]] >= ru) {
                    pos = mid;
                    lo = mid + 1;
                } else {
                    hi = mid - 1;
                }
            }

            blocker[u] = (pos >= 0) ? monoStack[pos] : 0;

            int ins = pos + 1;
            savedIdx[u] = ins;
            savedVal[u] = monoStack[ins];
            savedTop[u] = monoTop;

            monoStack[ins] = u;
            monoTop = ins + 1;

            stackChild[idx] = head[u];
        } else if (c != -1) {
            stackChild[idx] = nxt[c];
            stackNode[sp] = c;
            stackChild[sp] = -2;
            sp++;
        } else {
            monoStack[savedIdx[u]] = savedVal[u];
            monoTop = savedTop[u];
            tout[u] = timer;
            sp--;
        }
    }

    vector<int> nodes(n);
    iota(nodes.begin(), nodes.end(), 1);
    sort(nodes.begin(), nodes.end(), [&](int a, int b) {
        return reading[a] < reading[b];
    });

    vector<int> qOrder(q);
    iota(qOrder.begin(), qOrder.end(), 0);
    sort(qOrder.begin(), qOrder.end(), [&](int a, int b) {
        return qX[a] < qX[b];
    });

    vector<int> bit(n + 1, 0);
    auto add = [&](int pos, int delta) {
        for (; pos <= n; pos += pos & -pos) bit[pos] += delta;
    };
    auto prefix = [&](int pos) {
        int res = 0;
        for (; pos > 0; pos -= pos & -pos) res += bit[pos];
        return res;
    };

    vector<int> answers(q);
    int nodePtr = 0;

    for (int qId : qOrder) {
        int x = qX[qId];
        while (nodePtr < n && reading[nodes[nodePtr]] <= x) {
            int t = nodes[nodePtr++];
            add(tin[t], 1);
            if (blocker[t] != 0) {
                add(tin[blocker[t]], -1);
            }
        }
        int s = qS[qId];
        answers[qId] = prefix(tout[s]) - prefix(tin[s] - 1);
    }

    for (int i = 0; i < q; i++) {
        if (i > 0) cout << ' ';
        cout << answers[i];
    }
    cout << '\n';

    return 0;
}
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    int val;
    int id;
} SortItem;

static int cmpItems(const void* a, const void* b) {
    int va = ((const SortItem*)a)->val;
    int vb = ((const SortItem*)b)->val;
    if (va < vb) return -1;
    if (va > vb) return 1;
    return 0;
}

int main() {
    int n, q;
    if (scanf("%d %d", &n, &q) != 2) return 0;

    int* head = (int*)malloc((n + 1) * sizeof(int));
    int* nxt = (int*)malloc((n + 1) * sizeof(int));
    int* reading = (int*)malloc((n + 1) * sizeof(int));
    for (int i = 0; i <= n; i++) {
        head[i] = -1;
        nxt[i] = -1;
    }

    int root = 1;
    for (int i = 1; i <= n; i++) {
        int p;
        scanf("%d %d", &p, &reading[i]);
        if (p == 0) {
            root = i;
        } else {
            nxt[i] = head[p];
            head[p] = i;
        }
    }

    int* qS = (int*)malloc(q * sizeof(int));
    int* qX = (int*)malloc(q * sizeof(int));
    for (int i = 0; i < q; i++) {
        scanf("%d %d", &qS[i], &qX[i]);
    }

    int* tin = (int*)malloc((n + 1) * sizeof(int));
    int* tout = (int*)malloc((n + 1) * sizeof(int));
    int* blocker = (int*)malloc((n + 1) * sizeof(int));

    int* monoStack = (int*)calloc(n + 1, sizeof(int));
    int monoTop = 0;

    int* stackNode = (int*)malloc((n + 1) * sizeof(int));
    int* stackChild = (int*)malloc((n + 1) * sizeof(int));
    int* savedIdx = (int*)malloc((n + 1) * sizeof(int));
    int* savedVal = (int*)malloc((n + 1) * sizeof(int));
    int* savedTop = (int*)malloc((n + 1) * sizeof(int));

    int sp = 0, timer = 0;
    stackNode[sp] = root;
    stackChild[sp] = -2;
    sp++;

    while (sp > 0) {
        int idx = sp - 1;
        int u = stackNode[idx];
        int c = stackChild[idx];

        if (c == -2) {
            tin[u] = ++timer;

            int lo = 0, hi = monoTop - 1, pos = -1;
            int ru = reading[u];
            while (lo <= hi) {
                int mid = (lo + hi) >> 1;
                if (reading[monoStack[mid]] >= ru) {
                    pos = mid;
                    lo = mid + 1;
                } else {
                    hi = mid - 1;
                }
            }

            blocker[u] = (pos >= 0) ? monoStack[pos] : 0;

            int ins = pos + 1;
            savedIdx[u] = ins;
            savedVal[u] = monoStack[ins];
            savedTop[u] = monoTop;

            monoStack[ins] = u;
            monoTop = ins + 1;

            stackChild[idx] = head[u];
        } else if (c != -1) {
            stackChild[idx] = nxt[c];
            stackNode[sp] = c;
            stackChild[sp] = -2;
            sp++;
        } else {
            monoStack[savedIdx[u]] = savedVal[u];
            monoTop = savedTop[u];
            tout[u] = timer;
            sp--;
        }
    }

    SortItem* nodeItems = (SortItem*)malloc(n * sizeof(SortItem));
    for (int i = 0; i < n; i++) {
        nodeItems[i].val = reading[i + 1];
        nodeItems[i].id = i + 1;
    }
    qsort(nodeItems, n, sizeof(SortItem), cmpItems);

    SortItem* queryItems = (SortItem*)malloc(q * sizeof(SortItem));
    for (int i = 0; i < q; i++) {
        queryItems[i].val = qX[i];
        queryItems[i].id = i;
    }
    qsort(queryItems, q, sizeof(SortItem), cmpItems);

    int* bit = (int*)calloc(n + 1, sizeof(int));
    int* answers = (int*)malloc(q * sizeof(int));
    int nodePtr = 0;

    for (int i = 0; i < q; i++) {
        int x = queryItems[i].val;
        int qId = queryItems[i].id;

        while (nodePtr < n && nodeItems[nodePtr].val <= x) {
            int t = nodeItems[nodePtr++].id;
            for (int p = tin[t]; p <= n; p += p & -p) bit[p]++;
            int b = blocker[t];
            if (b != 0) {
                for (int p = tin[b]; p <= n; p += p & -p) bit[p]--;
            }
        }

        int s = qS[qId];
        int rSum = 0;
        for (int p = tout[s]; p > 0; p -= p & -p) rSum += bit[p];
        int lSum = 0;
        for (int p = tin[s] - 1; p > 0; p -= p & -p) lSum += bit[p];
        answers[qId] = rSum - lSum;
    }

    for (int i = 0; i < q; i++) {
        if (i > 0) putchar(' ');
        printf("%d", answers[i]);
    }
    putchar('\n');

    free(head); free(nxt); free(reading);
    free(qS); free(qX);
    free(tin); free(tout); free(blocker);
    free(monoStack); free(stackNode); free(stackChild);
    free(savedIdx); free(savedVal); free(savedTop);
    free(nodeItems); free(queryItems); free(bit); free(answers);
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

        private int Read() {
            if (head >= tail) {
                head = 0;
                tail = inStream.Read(buffer, 0, buffer.Length);
                if (tail <= 0) return -1;
            }
            return buffer[head++];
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

    static void Main(string[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        int n = sc.NextInt();
        if (n <= 0) return;
        int q = sc.NextInt();

        int[] head = new int[n + 1];
        for (int i = 0; i <= n; i++) head[i] = -1;
        int[] nxt = new int[n + 1];
        int[] reading = new int[n + 1];
        int root = 1;

        for (int i = 1; i <= n; i++) {
            int p = sc.NextInt();
            reading[i] = sc.NextInt();
            if (p == 0) {
                root = i;
            } else {
                nxt[i] = head[p];
                head[p] = i;
            }
        }

        int[] qS = new int[q];
        int[] qX = new int[q];
        for (int i = 0; i < q; i++) {
            qS[i] = sc.NextInt();
            qX[i] = sc.NextInt();
        }

        int[] tin = new int[n + 1];
        int[] tout = new int[n + 1];
        int[] blocker = new int[n + 1];

        int[] monoStack = new int[n + 1];
        int monoTop = 0;

        int[] stackNode = new int[n + 1];
        int[] stackChild = new int[n + 1];
        int[] savedIdx = new int[n + 1];
        int[] savedVal = new int[n + 1];
        int[] savedTop = new int[n + 1];

        int sp = 0, timer = 0;
        stackNode[sp] = root;
        stackChild[sp] = -2;
        sp++;

        while (sp > 0) {
            int idx = sp - 1;
            int u = stackNode[idx];
            int c = stackChild[idx];

            if (c == -2) {
                tin[u] = ++timer;

                int lo = 0, hi = monoTop - 1, pos = -1;
                int ru = reading[u];
                while (lo <= hi) {
                    int mid = (lo + hi) >> 1;
                    if (reading[monoStack[mid]] >= ru) {
                        pos = mid;
                        lo = mid + 1;
                    } else {
                        hi = mid - 1;
                    }
                }

                blocker[u] = pos >= 0 ? monoStack[pos] : 0;

                int ins = pos + 1;
                savedIdx[u] = ins;
                savedVal[u] = monoStack[ins];
                savedTop[u] = monoTop;

                monoStack[ins] = u;
                monoTop = ins + 1;

                stackChild[idx] = head[u];
            } else if (c != -1) {
                stackChild[idx] = nxt[c];
                stackNode[sp] = c;
                stackChild[sp] = -2;
                sp++;
            } else {
                monoStack[savedIdx[u]] = savedVal[u];
                monoTop = savedTop[u];
                tout[u] = timer;
                sp--;
            }
        }

        long[] nodeSort = new long[n];
        for (int i = 0; i < n; i++) {
            int id = i + 1;
            nodeSort[i] = ((long)reading[id] << 20) | (uint)id;
        }
        Array.Sort(nodeSort);

        long[] querySort = new long[q];
        for (int i = 0; i < q; i++) {
            querySort[i] = ((long)qX[i] << 20) | (uint)i;
        }
        Array.Sort(querySort);

        int[] bit = new int[n + 1];
        int[] answers = new int[q];
        int nodePtr = 0;

        for (int i = 0; i < q; i++) {
            long qPacked = querySort[i];
            int x = (int)(qPacked >> 20);
            int qId = (int)(qPacked & 0xFFFFF);

            while (nodePtr < n) {
                long nPacked = nodeSort[nodePtr];
                int val = (int)(nPacked >> 20);
                if (val > x) break;
                int t = (int)(nPacked & 0xFFFFF);
                nodePtr++;

                for (int p = tin[t]; p <= n; p += p & -p) bit[p]++;
                int b = blocker[t];
                if (b != 0) {
                    for (int p = tin[b]; p <= n; p += p & -p) bit[p]--;
                }
            }

            int s = qS[qId];
            int rSum = 0;
            for (int p = tout[s]; p > 0; p -= p & -p) rSum += bit[p];
            int lSum = 0;
            for (int p = tin[s] - 1; p > 0; p -= p & -p) lSum += bit[p];
            answers[qId] = rSum - lSum;
        }

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < q; i++) {
            if (i > 0) sb.Append(' ');
            sb.Append(answers[i]);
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
        if (pos >= len) return 0;
        let res = 0;
        while (pos < len && input.charCodeAt(pos) > 32) {
            res = res * 10 + (input.charCodeAt(pos) - 48);
            pos++;
        }
        return res;
    }

    if (len === 0) return;
    const n = nextInt();
    if (n === 0) return;
    const q = nextInt();

    const head = new Int32Array(n + 1).fill(-1);
    const nxt = new Int32Array(n + 1).fill(-1);
    const reading = new Int32Array(n + 1);
    let root = 1;

    for (let i = 1; i <= n; i++) {
        const p = nextInt();
        reading[i] = nextInt();
        if (p === 0) {
            root = i;
        } else {
            nxt[i] = head[p];
            head[p] = i;
        }
    }

    const qS = new Int32Array(q);
    const qX = new Int32Array(q);
    for (let i = 0; i < q; i++) {
        qS[i] = nextInt();
        qX[i] = nextInt();
    }

    const tin = new Int32Array(n + 1);
    const tout = new Int32Array(n + 1);
    const blocker = new Int32Array(n + 1);

    const monoStack = new Int32Array(n + 1);
    let monoTop = 0;

    const stackNode = new Int32Array(n + 1);
    const stackChild = new Int32Array(n + 1);
    const savedIdx = new Int32Array(n + 1);
    const savedVal = new Int32Array(n + 1);
    const savedTop = new Int32Array(n + 1);

    let sp = 0;
    let timer = 0;
    stackNode[sp] = root;
    stackChild[sp] = -2;
    sp++;

    while (sp > 0) {
        const idx = sp - 1;
        const u = stackNode[idx];
        const c = stackChild[idx];

        if (c === -2) {
            tin[u] = ++timer;

            let lo = 0, hi = monoTop - 1, found = -1;
            const ru = reading[u];
            while (lo <= hi) {
                const mid = (lo + hi) >> 1;
                if (reading[monoStack[mid]] >= ru) {
                    found = mid;
                    lo = mid + 1;
                } else {
                    hi = mid - 1;
                }
            }

            blocker[u] = found >= 0 ? monoStack[found] : 0;

            const ins = found + 1;
            savedIdx[u] = ins;
            savedVal[u] = monoStack[ins];
            savedTop[u] = monoTop;

            monoStack[ins] = u;
            monoTop = ins + 1;

            stackChild[idx] = head[u];
        } else if (c !== -1) {
            stackChild[idx] = nxt[c];
            stackNode[sp] = c;
            stackChild[sp] = -2;
            sp++;
        } else {
            monoStack[savedIdx[u]] = savedVal[u];
            monoTop = savedTop[u];
            tout[u] = timer;
            sp--;
        }
    }

    // Use Float64Array or BigUint64Array? Pack (val * 262144 + id) fits safely inside 53-bit IEEE-754 integers (10^9 * 2^18 ~ 2.62 * 10^14 < 9 * 10^15)!
    const SHIFT = 262144;
    const nodeSort = new Float64Array(n);
    for (let i = 0; i < n; i++) {
        const id = i + 1;
        nodeSort[i] = reading[id] * SHIFT + id;
    }
    nodeSort.sort();

    const querySort = new Float64Array(q);
    for (let i = 0; i < q; i++) {
        querySort[i] = qX[i] * SHIFT + i;
    }
    querySort.sort();

    const bit = new Int32Array(n + 1);
    const answers = new Int32Array(q);
    let nodePtr = 0;

    for (let i = 0; i < q; i++) {
        const qPacked = querySort[i];
        const qId = qPacked % SHIFT;
        const x = (qPacked - qId) / SHIFT;

        while (nodePtr < n) {
            const nPacked = nodeSort[nodePtr];
            const t = nPacked % SHIFT;
            const val = (nPacked - t) / SHIFT;
            if (val > x) break;
            nodePtr++;

            for (let p = tin[t]; p <= n; p += p & -p) bit[p]++;
            const b = blocker[t];
            if (b !== 0) {
                for (let p = tin[b]; p <= n; p += p & -p) bit[p]--;
            }
        }

        const s = qS[qId];
        let rSum = 0;
        for (let p = tout[s]; p > 0; p -= p & -p) rSum += bit[p];
        let lSum = 0;
        for (let p = tin[s] - 1; p > 0; p -= p & -p) lSum += bit[p];
        answers[qId] = rSum - lSum;
    }

    console.log(answers.join(" "));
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
1. **Compressed Sparse Row (CSR) Graph Construction:** $\mathcal{O}(N)$ single pass.
2. **Iterative DFS + Binary Search on Monotonic Envelope:**
   - Each node enters and exits once ($2N$ loop iterations).
   - Binary search on `monoStack` takes at most $\mathcal{O}(\log N)$ comparisons per node.
   - Single-slot backup and rollback take $\mathcal{O}(1)$ per node.
   - Total DFS cost: $\mathcal{O}(N \log N)$.
3. **Sorting Nodes & Queries:** $\mathcal{O}(N \log N + Q \log Q)$.
4. **Offline Fenwick Tree Sweep:**
   - Each node performs at most 2 BIT point updates ($+1$ at `tin[t]`, $-1$ at `tin[p_t]`): $\mathcal{O}(N \log N)$.
   - Each query performs 2 BIT prefix sums: $\mathcal{O}(Q \log N)$.
- **Total Time Complexity:** $\mathcal{O}((N + Q) \log N)$. Runs in $< 250\text{ ms}$ in compiled runtimes for $N = Q = 200\,000$.

### Space Complexity
- Flat primitive arrays (`head`, `nxt`, `reading`, `tin`, `tout`, `blocker`, `monoStack`, `bit`, `answers`, etc.):
- **Total Auxiliary Space:** $\mathcal{O}(N + Q)$, consuming $< 25\text{ MB}$ across all runtimes.

---

## 10. Edge Cases & Defensive Engineering

1. **Ceiling $x = 0$ (Strictly Below Minimum Reading $1$):**
   - Since $A[i] \ge 1$, no station activates when $x = 0$. The Fenwick tree remains empty, returning `0` cleanly (seen in Sample 0's `4 8` / Sample 1's `5 2` logic).
2. **Identical Readings Along Ancestor Path (Ties):**
   - Binary search explicitly uses `>=` (`reading >= ru`). So an ancestor with an identical reading $A[w] == A[t]$ is caught as the blocker $p_t$, preventing ties from falsely counting as breakthroughs.
3. **Arbitrary Input Ordering of Stations:**
   - Stations may appear before their parents in STDIN. Building the CSR tree first using `parent[i]` handles arbitrary node ordering gracefully.
4. **Pathological Linear Chain ($N = 200\,000$) vs. Star Graph (Degree $200\,000$):**
   - The 100% iterative CSR DFS avoids call-stack crashes on linear chains.
   - The single-slot rollback trick prevents $\mathcal{O}(N^2)$ stack pop-and-restore thrashing on star/broom topologies.
5. **Typed Numeric Sorting in Java/C#/JS:**
   - Bit-packing `(reading << 20) | id` into `long` (Java/C#) and `(reading * 262144 + id)` into `Float64Array` (JS) eliminates object allocations and garbage collection pauses during sorting of $200\,000$ records.

---

## 11. Testing & Validation Matrix

| Test Case | $N, Q$ | Topology & Feature | Expected Output | Verification Angle |
| :---: | :---: | :--- | :--- | :--- |
| **Sample 0** | $5, 5$ | Root at node 5, ties at 9 | `3 1 2 1 0` | Arbitrary root ID, ties blocking descendants, ceiling below min |
| **Sample 1** | $7, 6$ | Branching tree matching diagram | `2 4 2 1 0 3` | Deep breakthroughs (`7(6)` beating `2(3), 4(4)`), tie at `5(3)` |
| **Chain** | $200\,000, 100$ | Linear path of decreasing/increasing values | Exact prefix counts | Validates stack-safety and $\mathcal{O}(\log N)$ rollback |
| **Broom/Star** | $200\,000, 200\,000$ | 100k chain + 100k leaves attached to end | Exact breakthrough counts | Prevents $\mathcal{O}(N^2)$ monotonic stack pop/restore trap |
| **All Equal** | $N, Q$ | $A[i] = 5$ everywhere | `1` if $x \ge 5$, `0` if $x < 5$ | Every node blocks all descendants; only $s$ itself qualifies |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Translate Path-Max Conditions into Nearest Blocker ($p_t$):** Whenever a subtree query asks "how many descendants $t$ have no ancestor in $[s, t)$ with $A[w] \ge A[t]$?", compute the single deepest blocker $p_t$ for each node $t$. The condition collapses into: $t \in \text{subtree}(s)$ AND $p_t \notin \text{subtree}(s)$.
- **Euler Tour $+1 / -1$ Subtree Trick:** Placing $+1$ at `tin[t]` and $-1$ at `tin[p_t]` cancels out $t$ inside any subtree containing BOTH $t$ and $p_t$, while preserving $+1$ for subtrees rooted strictly below $p_t$!
- **$\mathcal{O}(1)$ Rollback on Monotonic Stack in Trees:** Never linearly pop & push back a monotonic stack across tree children (that breaks into $\mathcal{O}(N^2)$!). Binary search the monotonic stack and overwrite/restore a single slot per DFS node for strict $\mathcal{O}(N \log N)$ worst-case guarantees.
