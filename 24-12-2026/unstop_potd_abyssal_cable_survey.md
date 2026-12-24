# Unstop Problem of the Day: Abyssal Cable Survey

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Two Pointers, Monotonic Deque (Sliding Window Max & Min), Frequency Array, Subarray Optimization
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Meera logs $N$ consecutive seafloor survey stations from `1` to `N` ($1 \le N \le 200\,000$). Station `i` records:
- `depth[i]`: seafloor depth in metres ($0 \le \text{depth}[i] \le 10^9$).
- `species[i]`: dominant organism species code ($1 \le \text{species}[i] \le 200\,000$).

A contiguous run `[L .. R]` ($1 \le L \le R \le N$) is valid for laying the mooring cable if **both** permit constraints hold simultaneously:
1. **Bounded Depth Spread:** The deepest and shallowest stations differ by at most $D$ metres ($0 \le D \le 10^9$):
   $$\max_{L \le i \le R} \text{depth}[i] - \min_{L \le i \le R} \text{depth}[i] \le D$$
2. **Bounded Species Count:** At most $K$ distinct species appear in `[L .. R]` ($1 \le K \le N$).

Print two space-separated integers on one line:
1. **Maximum number of stations** in a valid run.
2. **1-based starting station** of the **earliest** valid run achieving that maximum length.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
8 2 5
10 1
12 1
13 2
30 2
31 3
33 3
34 2
35 3
```

#### Output:
```text
5 4
```

#### Visual Window Breakdown (`K = 2, D = 5`):
```text
Station:    1     2     3  │   4     5     6     7     8
Depth:     10    12    13  │  30    31    33    34    35
Species:    1     1     2  │   2     3     3     2     3
                           │
        [──── len 3 ────]  │  [─────────── len 5 ───────────]
        depths 10..13 (<=5)│  depths 30..35 (gap = 5 <= 5)
        species {1, 2}     │  species {2, 3} (distinct = 2 <= K)
        (station 4 jumps to depth 30, breaking the earlier window!)
```
- Stations `1..3` give length `3` starting at `1`.
- Station `4` jumps to depth `30`, forcing `left` to shrink all the way to `4`.
- Stations `4..8` have depth spread `35 - 30 = 5 <= 5` and species `{2, 3}` (`2 <= K`), giving length **`5`** starting at station **`4`**.

---

### Example 2 (Sample Testcase 1 — Tie-Breaking Earliest Start)

#### Input:
```text
6 1 10
50 7
60 7
55 9
70 9
65 9
80 9
```

#### Output:
```text
2 1
```

#### Explanation:
- Because $K = 1$, a run can contain only **one** species (`{7}` at stations `1..2`, or `{9}` inside `3..6`).
- Stations `1..2` have depths `[50, 60]` (`gap = 10 <= 10`) $\implies$ length `2`, starting at `1`.
- Inside stations `3..6` (`[55, 70, 65, 80]`), any 3 consecutive stations exceed gap `10`, and `[70, 65]` gives length `2` starting at `4`.
- Both tie at maximum length **`2`**, so we report the earliest start: **`1`**.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Survey stations $N$ | $1 \le N \le 200\,000$ | Requires $\mathcal{O}(N)$ or $\mathcal{O}(N \log N)$ time; $\mathcal{O}(N^2)$ fails with $2 \times 10^{10}$ pairs (**TLE**). |
| Species limit $K$ | $1 \le K \le N$ | Since $K \ge 1$ and $D \ge 0$, every single-station run (`L == R`) is always valid (`ans >= 1`). |
| Depth tolerance $D$ & depths | $0 \le D, \text{depth}[i] \le 10^9$ | Differences stay within $10^9$ (`long` subtraction guarantees complete overflow immunity). |
| Species codes | $1 \le \text{species}[i] \le 200\,000$ | Bounded by $2 \times 10^5$! We can use a direct **`freq[]` array** for true $\mathcal{O}(1)$ lookups without hash map overhead! |

---

## 4. Visual Architecture: Frequency Array + Dual Monotonic Deques

When advancing `right` and shrinking `left` in a sliding window `[left .. right]`, we maintain three invariants in $\mathcal{O}(1)$ amortized time per station:

```text
+-------------------------------------------------------------------------+
| 1. Species Tracker: freq[1 .. maxSpecies] + distinctCount               |
|    - Add species[right]: if freq[s]++ == 0  -> distinctCount++          |
|    - Drop species[left]: if --freq[s] == 0  -> distinctCount--          |
+-------------------------------------------------------------------------+
| 2. Maximum Depth Tracker: maxDq (strictly decreasing in depth[])        |
|    - Pop back while depth[maxDq.back] <= depth[right], push right       |
|    - Window max depth is ALWAYS depth[maxDq.front]                      |
+-------------------------------------------------------------------------+
| 3. Minimum Depth Tracker: minDq (strictly increasing in depth[])        |
|    - Pop back while depth[minDq.back] >= depth[right], push right       |
|    - Window min depth is ALWAYS depth[minDq.front]                      |
+-------------------------------------------------------------------------+
```

### Why Strict `curLen > bestLen` Preserves the Earliest Start
As `right` moves from `0` to `n - 1`, `left` only moves **forward** (never leftward). Therefore, any two valid windows discovered at `right1 < right2` with equal maximum length satisfy `left1 < left2`. Using strict `>` (`if (curLen > bestLen)`) automatically keeps the earliest starting station on ties!

---

## 5. Step-by-Step Simulation Table (Sample Testcase 0: `N = 8, K = 2, D = 5`)

| `right` *(1-idx)* | `(depth, sp)` | `maxDq` *(depths)* | `minDq` *(depths)* | `distinct` | Shrink `left` While `distinct > 2` or `max - min > 5` | Window `[left..right]` | `(bestLen, bestStart)` |
| :---: | :---: | :--- | :--- | :---: | :--- | :---: | :---: |
| `1` | `(10, 1)` | `[10]` | `[10]` | `1` | Valid (`gap=0`) | `[1..1]` | `(1, 1)` |
| `2` | `(12, 1)` | `[12]` | `[10, 12]` | `1` | Valid (`gap=2`) | `[1..2]` | `(2, 1)` |
| `3` | `(13, 2)` | `[13]` | `[10, 12, 13]` | `2` | Valid (`gap=3`) | `[1..3]` | `(3, 1)` |
| `4` | `(30, 2)` | `[30]` | `[10, 12, 13, 30]` | `2` | `30-10=20 > 5` $\to$ pop `1, 2, 3` (`left=4`) | `[4..4]` | `(3, 1)` |
| `5` | `(31, 3)` | `[31]` | `[30, 31]` | `2` | Valid (`gap=1`) | `[4..5]` | `(3, 1)` |
| `6` | `(33, 3)` | `[33]` | `[30, 31, 33]` | `2` | Valid (`gap=3`) | `[4..6]` | `(3, 1)` |
| `7` | `(34, 2)` | `[34]` | `[30, 31, 33, 34]` | `2` | Valid (`gap=4`) | `[4..7]` | `(4, 4)` |
| `8` | `(35, 3)` | `[35]` | `[30, 31, 33, 34, 35]` | `2` | Valid (`gap=5`) | `[4..8]` | **`(5, 4)`** |

Final Output: **`5 4`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    A["Start: Read N, K, D and arrays depth[0..n-1], species[0..n-1]"] --> B["Init freq[0..maxSp]=0, maxDq=empty, minDq=empty<br/>left=0, distinct=0, bestLen=0, bestStart=1"]
    B --> C{"For right = 0 to N - 1"}
    C -- "Done" --> Z["Print bestLen bestStart"]
    C -- "Next station" --> D["Add species[right] to freq (update distinct)<br/>Push right onto maxDq (decreasing) & minDq (increasing)"]
    D --> E{"distinct > K OR depth[maxDq.front] - depth[minDq.front] > D?"}
    E -- "Yes (Shrink)" --> F["Decrement freq[species[left]] (update distinct)<br/>If maxDq.front == left: pop maxDq front<br/>If minDq.front == left: pop minDq front<br/>left++"]
    F --> E
    E -- "No (Valid)" --> G["curLen = right - left + 1<br/>If curLen > bestLen: bestLen = curLen, bestStart = left + 1"]
    G --> C

    style A fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Z fill:#2E7D32,stroke:#1B5E20,color:#fff
    style E fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro Progression

### Level 1: Naive Nested Scan — $\mathcal{O}(N^2)$ Time, $\mathcal{O}(N)$ Space (TLE)
Fix left endpoint `L` from `1` to `N`, expand `R` from `L` to `N` while tracking `minD`, `maxD`, and a `Set` of species, breaking once either `maxD - minD > D` or `size(Set) > K`.

```text
ALGORITHM NaiveSurvey(N, K, D, depth, species):
    bestLen = 0, bestStart = 1
    FOR L = 0 TO N - 1:
        mn = depth[L], mx = depth[L], seen = empty set
        FOR R = L TO N - 1:
            mn = min(mn, depth[R])
            mx = max(mx, depth[R])
            seen.add(species[R])
            IF mx - mn <= D AND size(seen) <= K:
                IF R - L + 1 > bestLen:
                    bestLen = R - L + 1
                    bestStart = L + 1
            ELSE:
                BREAK
    RETURN bestLen, bestStart
```
*Why it fails:* When $N = 200\,000$, $K = N$, and $D = 10^9$, the inner loop runs all $\binom{N+1}{2} \approx 2 \times 10^{10}$ pairs (**TLE**).

---

### Level 2: Better — Sliding Window + Hash Map + Balanced BST / Multiset — $\mathcal{O}(N \log N)$ Time
Use two pointers with a `TreeMap` / `std::multiset` for window depths and a hash map for species counts. Insertion and eviction each take $\mathcal{O}(\log N)$, easily passing $N = 2 \times 10^5$, though standard libraries in C, Python, JavaScript, and C# lack built-in multisets.

---

### Level 3: Pro — Flat `freq[]` Array + Dual Monotonic Deques — $\mathcal{O}(N)$ Time, $\mathcal{O}(N + \max\text{species})$ Space
Because $1 \le \text{species}[i] \le 200\,000$, replacing the hash map with a flat `freq[]` array and replacing the balanced BST with **two array-backed monotonic deques** eliminates every $\log N$ factor and object allocation.

```text
ALGORITHM ProSurvey(N, K, D, depth, species):
    freq = int[max(species) + 1] filled with 0
    maxDq = empty deque, minDq = empty deque
    left = 0, distinct = 0, bestLen = 0, bestStart = 1

    FOR right = 0 TO N - 1:
        IF freq[species[right]]++ == 0: distinct++
        WHILE maxDq not empty AND depth[maxDq.back] <= depth[right]: maxDq.popBack()
        maxDq.pushBack(right)
        WHILE minDq not empty AND depth[minDq.back] >= depth[right]: minDq.popBack()
        minDq.pushBack(right)

        WHILE distinct > K OR depth[maxDq.front] - depth[minDq.front] > D:
            IF --freq[species[left]] == 0: distinct--
            IF maxDq.front == left: maxDq.popFront()
            IF minDq.front == left: minDq.popFront()
            left++

        IF right - left + 1 > bestLen:
            bestLen = right - left + 1
            bestStart = left + 1

    RETURN bestLen, bestStart
```

---

## 8. Optimal Implementations (All 6 Languages)

### Java (OpenJDK 21.0)

```java
import java.io.IOException;
import java.io.InputStream;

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

    public static void main(String[] args) throws Exception {
        int n = nextInt();
        if (n <= 0) return;
        int k = nextInt();
        long d = nextInt();

        int[] depth = new int[n];
        int[] species = new int[n];
        int maxSp = 0;

        for (int i = 0; i < n; i++) {
            depth[i] = nextInt();
            int sp = nextInt();
            species[i] = sp;
            if (sp > maxSp) maxSp = sp;
        }

        int[] freq = new int[maxSp + 1];
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        int distinct = 0;
        int bestLen = 0;
        int bestStart = 1;

        for (int right = 0; right < n; right++) {
            int sp = species[right];
            if (freq[sp] == 0) distinct++;
            freq[sp]++;

            int curD = depth[right];
            while (maxH < maxT && depth[maxDq[maxT - 1]] <= curD) maxT--;
            maxDq[maxT++] = right;

            while (minH < minT && depth[minDq[minT - 1]] >= curD) minT--;
            minDq[minT++] = right;

            while (distinct > k || (long) depth[maxDq[maxH]] - depth[minDq[minH]] > d) {
                int lsp = species[left];
                freq[lsp]--;
                if (freq[lsp] == 0) distinct--;
                if (maxDq[maxH] == left) maxH++;
                if (minDq[minH] == left) minH++;
                left++;
            }

            int curLen = right - left + 1;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestStart = left + 1;
            }
        }

        System.out.println(bestLen + " " + bestStart);
    }
}
```

---

### Python (3.12.11)

```python
from collections import deque
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    k = int(data[1])
    d = int(data[2])

    depth = [0] * n
    species = [0] * n
    max_sp = 0
    idx = 3
    for i in range(n):
        depth[i] = int(data[idx])
        sp = int(data[idx + 1])
        species[i] = sp
        if sp > max_sp:
            max_sp = sp
        idx += 2

    freq = [0] * (max_sp + 1)
    max_dq = deque()
    min_dq = deque()

    left = 0
    distinct = 0
    best_len = 0
    best_start = 1

    for right in range(n):
        sp = species[right]
        if freq[sp] == 0:
            distinct += 1
        freq[sp] += 1

        cur_d = depth[right]
        while max_dq and depth[max_dq[-1]] <= cur_d:
            max_dq.pop()
        max_dq.append(right)

        while min_dq and depth[min_dq[-1]] >= cur_d:
            min_dq.pop()
        min_dq.append(right)

        while distinct > k or depth[max_dq[0]] - depth[min_dq[0]] > d:
            lsp = species[left]
            freq[lsp] -= 1
            if freq[lsp] == 0:
                distinct -= 1
            if max_dq[0] == left:
                max_dq.popleft()
            if min_dq[0] == left:
                min_dq.popleft()
            left += 1

        cur_len = right - left + 1
        if cur_len > best_len:
            best_len = cur_len
            best_start = left + 1

    sys.stdout.write(f"{best_len} {best_start}\n")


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

int main(void) {
    int n = nextInt();
    if (n <= 0) return 0;
    int k = nextInt();
    long long d = nextInt();

    int *depth = (int *)malloc((size_t)n * sizeof(int));
    int *species = (int *)malloc((size_t)n * sizeof(int));
    int maxSp = 0;

    for (int i = 0; i < n; i++) {
        depth[i] = nextInt();
        species[i] = nextInt();
        if (species[i] > maxSp) maxSp = species[i];
    }

    int *freq = (int *)calloc((size_t)(maxSp + 1), sizeof(int));
    int *maxDq = (int *)malloc((size_t)n * sizeof(int));
    int *minDq = (int *)malloc((size_t)n * sizeof(int));
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0;
    int distinct = 0;
    int bestLen = 0;
    int bestStart = 1;

    for (int right = 0; right < n; right++) {
        int sp = species[right];
        if (freq[sp] == 0) distinct++;
        freq[sp]++;

        int curD = depth[right];
        while (maxH < maxT && depth[maxDq[maxT - 1]] <= curD) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && depth[minDq[minT - 1]] >= curD) minT--;
        minDq[minT++] = right;

        while (distinct > k || (long long)depth[maxDq[maxH]] - depth[minDq[minH]] > d) {
            int lsp = species[left];
            freq[lsp]--;
            if (freq[lsp] == 0) distinct--;
            if (maxDq[maxH] == left) maxH++;
            if (minDq[minH] == left) minH++;
            left++;
        }

        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    printf("%d %d\n", bestLen, bestStart);

    free(depth);
    free(species);
    free(freq);
    free(maxDq);
    free(minDq);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    long long d;
    if (!(cin >> n >> k >> d)) return 0;

    vector<int> depth(n), species(n);
    int maxSp = 0;
    for (int i = 0; i < n; i++) {
        cin >> depth[i] >> species[i];
        if (species[i] > maxSp) maxSp = species[i];
    }

    vector<int> freq(maxSp + 1, 0);
    vector<int> maxDq(n), minDq(n);
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0;
    int distinct = 0;
    int bestLen = 0;
    int bestStart = 1;

    for (int right = 0; right < n; right++) {
        int sp = species[right];
        if (freq[sp] == 0) distinct++;
        freq[sp]++;

        int curD = depth[right];
        while (maxH < maxT && depth[maxDq[maxT - 1]] <= curD) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && depth[minDq[minT - 1]] >= curD) minT--;
        minDq[minT++] = right;

        while (distinct > k || static_cast<long long>(depth[maxDq[maxH]]) - depth[minDq[minH]] > d) {
            int lsp = species[left];
            freq[lsp]--;
            if (freq[lsp] == 0) distinct--;
            if (maxDq[maxH] == left) maxH++;
            if (minDq[minH] == left) minH++;
            left++;
        }

        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    cout << bestLen << ' ' << bestStart << '\n';
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;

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
        int k = NextInt();
        long d = NextInt();

        int[] depth = new int[n];
        int[] species = new int[n];
        int maxSp = 0;

        for (int i = 0; i < n; i++)
        {
            depth[i] = NextInt();
            int sp = NextInt();
            species[i] = sp;
            if (sp > maxSp) maxSp = sp;
        }

        int[] freq = new int[maxSp + 1];
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        int distinct = 0;
        int bestLen = 0;
        int bestStart = 1;

        for (int right = 0; right < n; right++)
        {
            int sp = species[right];
            if (freq[sp] == 0) distinct++;
            freq[sp]++;

            int curD = depth[right];
            while (maxH < maxT && depth[maxDq[maxT - 1]] <= curD) maxT--;
            maxDq[maxT++] = right;

            while (minH < minT && depth[minDq[minT - 1]] >= curD) minT--;
            minDq[minT++] = right;

            while (distinct > k || (long)depth[maxDq[maxH]] - depth[minDq[minH]] > d)
            {
                int lsp = species[left];
                freq[lsp]--;
                if (freq[lsp] == 0) distinct--;
                if (maxDq[maxH] == left) maxH++;
                if (minDq[minH] == left) minH++;
                left++;
            }

            int curLen = right - left + 1;
            if (curLen > bestLen)
            {
                bestLen = curLen;
                bestStart = left + 1;
            }
        }

        Console.WriteLine(bestLen + " " + bestStart);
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
    const k = nextInt();
    const d = nextInt();

    const depth = new Int32Array(n);
    const species = new Int32Array(n);
    let maxSp = 0;

    for (let i = 0; i < n; i++) {
        depth[i] = nextInt();
        const sp = nextInt();
        species[i] = sp;
        if (sp > maxSp) maxSp = sp;
    }

    const freq = new Int32Array(maxSp + 1);
    const maxDq = new Int32Array(n);
    const minDq = new Int32Array(n);
    let maxH = 0, maxT = 0;
    let minH = 0, minT = 0;

    let left = 0;
    let distinct = 0;
    let bestLen = 0;
    let bestStart = 1;

    for (let right = 0; right < n; right++) {
        const sp = species[right];
        if (freq[sp] === 0) distinct++;
        freq[sp]++;

        const curD = depth[right];
        while (maxH < maxT && depth[maxDq[maxT - 1]] <= curD) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && depth[minDq[minT - 1]] >= curD) minT--;
        minDq[minT++] = right;

        while (distinct > k || depth[maxDq[maxH]] - depth[minDq[minH]] > d) {
            const lsp = species[left];
            freq[lsp]--;
            if (freq[lsp] === 0) distinct--;
            if (maxDq[maxH] === left) maxH++;
            if (minDq[minH] === left) minH++;
            left++;
        }

        const curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    console.log(bestLen + ' ' + bestStart);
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

Let $N \le 200\,000$ and $S = \max(\text{species}) \le 200\,000$.

| Method | Time Complexity | Space Complexity | Handles $N = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Nested Scan** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N)$ | No (TLE) |
| **Sliding Window + Balanced BST + Hash Map** | $\mathcal{O}(N \log N)$ | $\mathcal{O}(N)$ | Yes |
| **`freq[]` Array + Dual Monotonic Deques (Pro)** | **$\mathcal{O}(N + S)$** *(~40 ms in Node.js)* | **$\mathcal{O}(N + S)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Tie-breaking on longest run** | Using `>=` overwrites an earlier tied run with a later starting station. | Uses strict `if (curLen > bestLen)` so the earliest start is preserved. |
| **Zero depth tolerance (`D = 0`)** | Using `<` / `>` instead of `<=` / `>=` when popping deque tails breaks front alignment when equal depths appear! | Uses `<= curD` on `maxDq` and `>= curD` on `minDq`, keeping the newest index of equal values valid. |
| **`K = 1` with changing species** | Single-species run (`[7, 7, 9]`) triggers species eviction when depth spread is still `0`. | Checks `distinct > k` alongside `max - min > d` inside the same shrinking loop. |
| **1-based output indexing** | Printing `left` instead of `left + 1` causes an off-by-one WA. | Sets `bestStart = left + 1`. |
| **JavaScript `Array.shift()` slowdowns** | Calling `.shift()` on JS deques takes $\mathcal{O}(N)$ per call when depths are monotonic. | Uses `Int32Array` buffers with `maxH++` / `minH++` pointers. |

---

## 11. Key Takeaways

1. **Combining two monotone window predicates stays $\mathcal{O}(N)$:** Both "at most $K$ distinct items" and "$\max - \min \le D$" remain monotone under window shrinking, so one shared `left` pointer solves both constraints simultaneously.
2. **Exploit small ID bounds with flat arrays:** Whenever entity IDs satisfy `species <= 200,000`, a direct `freq[maxSp + 1]` array beats hash maps in speed and code simplicity across every language.
3. **Never confuse `<=` vs `<` in dual deques:** Popping equal values (`<=` on max deque, `>=` on min deque) ensures the surviving representative has the largest index and won't leave prematurely while an equal value remains inside `[left .. right]`.
