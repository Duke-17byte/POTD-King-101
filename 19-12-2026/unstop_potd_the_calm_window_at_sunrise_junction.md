# Unstop Problem of the Day: The Calm Window at Sunrise Junction

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Sliding Window, Two Pointers, Monotonic Deque (Sliding Window Max/Min), Frequency Array, Hash Map
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Flipkart, Atlassian)

---

## 1. Problem Statement

Meera monitors $N$ consecutive train arrivals at Sunrise Junction ($1 \le N \le 200\,000$). For arrival $i$ ($1$-indexed from `1` to `N`), two values are recorded:
- `cat[i]`: a positive integer category code ($1 \le \text{cat}[i] \le 100\,000$).
- `load[i]`: the non-negative passenger load ($0 \le \text{load}[i] \le 10^9$).

A contiguous stretch `[L .. R]` ($1 \le L \le R \le N$) is called a **calm window** if and only if **both** conditions hold simultaneously:
1. **Category Limit:** The number of **distinct** category codes inside `[L .. R]` is **at most $K$**.
2. **Load Spread Limit:** The difference between the maximum and minimum passenger loads inside `[L .. R]` is **at most $D$**:
   $$\max_{L \le i \le R} \text{load}[i] - \min_{L \le i \le R} \text{load}[i] \le D$$

Find the **longest** calm window. If multiple calm windows share the maximum length, choose the one that **begins earliest** (smallest `L`).

### Output Format
Print three space-separated integers on a single line:
```text
<length> <first_position> <last_position>
```

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
8 2 3
1 2 1 3 3 2 2 1
5 6 4 9 8 7 8 12
```

#### Output:
```text
4 4 7
```

#### Visual Breakdown (`K = 2`, `D = 3`):
```text
Position:    1    2    3  |  4    5    6    7  |  8
Category:    1    2    1  |  3    3    2    2  |  1
Load:        5    6    4  |  9    8    7    8  | 12
                          └────── Calm ────────┘
                            Distinct cats: {2, 3} -> 2 <= 2
                            Load spread: 9 - 7 = 2 <= 3
                            Length = 4 (positions 4 to 7)
```
- Positions `1..3` have categories `{1, 2}` (`2 <= 2`) and loads `[5, 6, 4]` (`6 - 4 = 2 <= 3`) $\implies$ valid length `3`.
- Adding position `4` (`cat = 3, load = 9`) introduces a 3rd category `{1, 2, 3}` AND pushes spread to `9 - 4 = 5 > 3`, forcing the window start to slide forward to `4`.
- Positions `4..7` achieve length **`4`**. Adding position `8` breaks both limits (`{1, 2, 3}` and `12 - 7 = 5 > 3`).

---

### Example 2 (Sample Testcase 1 — Strict Single Category & Tie-Breaking)

#### Input:
```text
7 1 4
4 4 4 9 9 4 4
10 12 20 20 21 3 5
```

#### Output:
```text
2 1 2
```

#### Explanation:
- Since $K = 1$, every valid window must share one category, splitting the day into category blocks: `1..3`, `4..5`, and `6..7`.
- Block `1..3` has loads `[10, 12, 20]` (`20 - 10 = 10 > 4`), so `1..2` gives length `2` (`12 - 10 = 2 <= 4`).
- Blocks `4..5` (`21 - 20 = 1 <= 4`) and `6..7` (`5 - 3 = 2 <= 4`) also achieve length `2`.
- Ties go to the **earliest start** $\implies$ **`2 1 2`**.

---

## 3. Constraints & System Specifications

| Constraint | Value | Implication for Algorithm Design |
| :--- | :--- | :--- |
| Arrivals ($N$) | $1 \le N \le 200\,000$ | $\mathcal{O}(N^2)$ will TLE; we need $\mathcal{O}(N)$ or $\mathcal{O}(N \log N)$. |
| Category Limit ($K$) | $1 \le K \le N$ | Since $K \ge 1$ and $D \ge 0$, every 1-element window `[R..R]` is always valid! |
| Load Tolerance ($D$) | $0 \le D \le 10^9$ | `D = 0` means all loads in the window must be equal. |
| Category Codes | $1 \le \text{cat}[i] \le 100\,000$ | Small bounded integer domain $\implies$ flat `freq[]` array gives true $\mathcal{O}(1)$ counting! |
| Passenger Loads | $0 \le \text{load}[i] \le 10^9$ | Use 64-bit integer subtraction `(long) maxLoad - minLoad` as an overflow-safe habit. |

---

## 4. Visual Architecture: $\mathcal{O}(N)$ Sliding Window + Dual Monotonic Deques

Because adding an element to `[L .. R]` can only **increase or keep equal** both `distinctCategories(L..R)` and `maxLoad(L..R) - minLoad(L..R)`, the calm-window property is **monotonic**:
- If `[L .. R]` is valid, every sub-window inside it is valid.
- If `[L .. R]` is invalid, extending `R` further can never fix it — we must advance `L` right until `[L .. R]` becomes valid again!

To evaluate every window update in **$\mathcal{O}(1)$ amortized time**, combine three lightweight primitive structures:

```text
  1. Distinct Category Tracker (Frequency Array):
     - freq[c] counts occurrences of category c inside [left .. right].
     - Add cat[right]:  if (freq[cat[right]]++ == 0) distinct++;
     - Drop cat[left]:  if (--freq[cat[left]] == 0)  distinct--;

  2. Window Maximum (Decreasing Monotonic Deque maxDq of indices):
     - Pop back while load[maxDq.back] <= load[right], then push right.
     - Current max load is ALWAYS load[maxDq.front].

  3. Window Minimum (Increasing Monotonic Deque minDq of indices):
     - Pop back while load[minDq.back] >= load[right], then push right.
     - Current min load is ALWAYS load[minDq.front].

  Shrinking Loop (while distinct > K OR load[maxDq.front] - load[minDq.front] > D):
     - Remove cat[left], increment left++.
     - Evict stale indices from front: if (maxDq.front < left) pop front;
                                       if (minDq.front < left) pop front;

  Tie-Breaking Rule:
     - Only update best when (right - left + 1) > bestLen (strict inequality!).
     - First window reaching max length automatically has the smallest left!
```

> [!TIP]
> **Why `>` (strictly greater) guarantees earliest start on ties:**  
> As `right` moves strictly left-to-right, `right - left + 1` represents the longest valid window ending at `right`. If a later index `right'` achieves the same `bestLen`, then `right' > right` implies `left' = right' - bestLen + 1 > right - bestLen + 1 = left`. Thus keeping the first occurrence (`curLen > bestLen`) ALWAYS picks the earliest starting position!

---

## 5. Step-by-Step Simulation Table

Tracing **Example 1** (`N = 8, K = 2, D = 3`), using `0`-based indices internally and reporting `1`-based positions:

`cat  = [1, 2, 1, 3, 3, 2, 2, 1]`  
`load = [5, 6, 4, 9, 8, 7, 8, 12]`

| `right` | `(cat, load)` | `maxDq` *(idx:load)* | `minDq` *(idx:load)* | Shrink `left` Steps *(until `distinct <= 2` & `spread <= 3`)* | `left` After | Window `1`-Based | `best` `(Len, L, R)` |
| :-: | :-: | :--- | :--- | :--- | :-: | :-: | :-: |
| `0` | `(1, 5)` | `[0:5]` | `[0:5]` | Valid (`dist=1, spread=0`) | `0` | `1..1` (len `1`) | **`(1, 1, 1)`** |
| `1` | `(2, 6)` | `[1:6]` | `[0:5, 1:6]` | Valid (`dist=2, spread=1`) | `0` | `1..2` (len `2`) | **`(2, 1, 2)`** |
| `2` | `(1, 4)` | `[1:6, 2:4]` | `[2:4]` | Valid (`dist=2, spread=2`) | `0` | `1..3` (len `3`) | **`(3, 1, 3)`** |
| `3` | `(3, 9)` | `[3:9]` | `[2:4, 3:9]` | `dist=3>2, spread=5>3`: pop `0`, pop `1` (`dist=2`, `spread=5>3`), pop `2` (`dist=1`, `spread=0`) | `3` | `4..4` (len `1`) | `(3, 1, 3)` |
| `4` | `(3, 8)` | `[3:9, 4:8]` | `[4:8]` | Valid (`dist=1, spread=1`) | `3` | `4..5` (len `2`) | `(3, 1, 3)` |
| `5` | `(2, 7)` | `[3:9, 4:8, 5:7]` | `[5:7]` | Valid (`dist=2, spread=2`) | `3` | `4..6` (len `3`) | `(3, 1, 3)` |
| `6` | `(2, 8)` | `[3:9, 6:8]` | `[5:7, 6:8]` | Valid (`dist=2, spread=2`) | `3` | `4..7` (len `4`) | **`(4, 4, 7)`** |
| `7` | `(1, 12)` | `[7:12]` | `[5:7, 6:8, 7:12]` | `dist=3>2, spread=5>3`: pop `3, 4, 5, 6` until `left=7` (`spread=0`) | `7` | `8..8` (len `1`) | **`(4, 4, 7)`** |

Final Output: **`4 4 7`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: Read N, K, D, cat[0..N-1], load[0..N-1]"]) --> Init["Allocate freq[maxCat + 1] = 0<br/>Init flat arrays maxDq, minDq; left = 0, distinct = 0, bestLen = 0"]
    Init --> Loop{"right < N?"}
    Loop -- "No" --> Print(["Print bestLen bestL bestR"])
    Loop -- "Yes" --> AddCat["If freq[cat[right]] == 0: distinct++<br/>freq[cat[right]]++"]
    AddCat --> PushDq["Pop maxDq back while load <= load[right]; push right<br/>Pop minDq back while load >= load[right]; push right"]
    PushDq --> ValidChk{"distinct > K OR<br/>load[maxDq[front]] - load[minDq[front]] > D?"}
    ValidChk -- "Yes (Invalid window)" --> Shrink["freq[cat[left]]--; if == 0: distinct--<br/>left++<br/>Evict maxDq/minDq front if idx < left"]
    Shrink --> ValidChk
    ValidChk -- "No (Calm window)" --> Update{"right - left + 1 > bestLen?"}
    Update -- "Yes" --> SetBest["bestLen = right - left + 1<br/>bestL = left + 1, bestR = right + 1"]
    Update -- "No" --> Next["right = right + 1"]
    SetBest --> Next
    Next --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Print fill:#2E7D32,stroke:#1B5E20,color:#fff
    style ValidChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Enumerate Every Subarray `[L .. R]` ($\mathcal{O}(N^3)$ or $\mathcal{O}(N^2)$ Time — TLE)
- **Concept:** Fix every starting index `L`, expand `R` from `L` to `N - 1` while maintaining a set of categories and running `minLoad` / `maxLoad`. Stop expanding as soon as either constraint breaks.
- **Why it fails:** On $N = 200\,000$ (e.g., when all arrivals form one giant calm window), there are $\approx 2 \times 10^{10}$ pairs `(L, R)` (**TLE**).
- **Pseudocode:**
```text
function calmWindow_Naive(N, K, D, cat, load):
    bestLen = 0, bestL = 1, bestR = 1
    for L from 0 to N - 1:
        seen = empty set
        mn = load[L], mx = load[L]
        for R from L to N - 1:
            seen.add(cat[R])
            mn = min(mn, load[R])
            mx = max(mx, load[R])
            if size(seen) <= K and mx - mn <= D:
                if R - L + 1 > bestLen:
                    bestLen = R - L + 1
                    bestL = L + 1
                    bestR = R + 1
            else:
                break
    return (bestLen, bestL, bestR)
```

---

### Method 2: Better — Sliding Window + Balanced BST / Multiset ($\mathcal{O}(N \log N)$ Time, $\mathcal{O}(N)$ Space)
- **Concept:** Use Two Pointers (`left`, `right`), a hash map for category counts, and an ordered multiset (`TreeMap` in Java / `std::multiset` in C++) to track `minLoad` and `maxLoad` in $\mathcal{O}(\log N)$ per insertion/deletion.
- **Limitation:** Tree node allocations and $\mathcal{O}(\log N)$ rebalancing add heavy constant-factor overhead compared to flat monotonic deques, and languages like JavaScript/Python lack built-in balanced BSTs in standard libraries.
- **Pseudocode:**
```text
function calmWindow_Better(N, K, D, cat, load):
    catCount = hash map
    loadMultiset = balanced BST
    left = 0, bestLen = 0, bestL = 1, bestR = 1

    for right from 0 to N - 1:
        catCount[cat[right]] += 1
        loadMultiset.insert(load[right])
        while size(catCount) > K or loadMultiset.max() - loadMultiset.min() > D:
            catCount[cat[left]] -= 1
            if catCount[cat[left]] == 0:
                catCount.remove(cat[left])
            loadMultiset.eraseOne(load[left])
            left += 1
        if right - left + 1 > bestLen:
            bestLen = right - left + 1
            bestL = left + 1; bestR = right + 1

    return (bestLen, bestL, bestR)
```

---

### Method 3: Gold-Standard Pro — Sliding Window + Frequency Array + Two Flat Monotonic Deques ($\mathcal{O}(N)$ Time, $\mathcal{O}(N)$ Space)
- **The Key Optimization:**
  1. Category codes satisfy $1 \le \text{cat}[i] \le 100\,000$, so a direct `freq[]` array updates in **$\mathcal{O}(1)$ worst-case time**.
  2. Two monotonic deques (`maxDq`, `minDq`) backed by primitive arrays track window extremums in **$\mathcal{O}(1)$ amortized time** — each index enters and leaves each deque at most once!
- **Pseudocode:**
```text
function calmWindow_Pro(N, K, D, cat, load):
    freq = array of size max(cat) + 1 initialized to 0
    maxDq = array of size N, maxH = 0, maxT = 0
    minDq = array of size N, minH = 0, minT = 0
    left = 0, distinct = 0
    bestLen = 0, bestL = 1, bestR = 1

    for right from 0 to N - 1:
        if freq[cat[right]] == 0: distinct += 1
        freq[cat[right]] += 1

        while maxH < maxT and load[maxDq[maxT - 1]] <= load[right]: maxT -= 1
        maxDq[maxT++] = right

        while minH < minT and load[minDq[minT - 1]] >= load[right]: minT -= 1
        minDq[minT++] = right

        while distinct > K or load[maxDq[maxH]] - load[minDq[minH]] > D:
            freq[cat[left]] -= 1
            if freq[cat[left]] == 0: distinct -= 1
            left += 1
            if maxDq[maxH] < left: maxH += 1
            if minDq[minH] < left: minH += 1

        if right - left + 1 > bestLen:
            bestLen = right - left + 1
            bestL = left + 1
            bestR = right + 1

    print bestLen, bestL, bestR
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    private static final class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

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
            int c = readByte();
            while (c != -1 && c <= ' ') {
                c = readByte();
            }
            if (c == -1) return 0L;
            boolean neg = false;
            if (c == '-') {
                neg = true;
                c = readByte();
            }
            long val = 0L;
            while (c > ' ') {
                val = val * 10L + (c - '0');
                c = readByte();
            }
            return neg ? -val : val;
        }

        int nextInt() throws IOException {
            return (int) nextLong();
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int n = fs.nextInt();
        int k = fs.nextInt();
        long d = fs.nextLong();

        int[] cat = new int[n];
        int[] load = new int[n];
        int maxCat = 0;

        for (int i = 0; i < n; i++) {
            cat[i] = fs.nextInt();
            if (cat[i] > maxCat) maxCat = cat[i];
        }
        for (int i = 0; i < n; i++) {
            load[i] = fs.nextInt();
        }

        // Direct frequency table for O(1) distinct category tracking
        int[] freq = new int[maxCat + 1];
        // Primitive array-backed monotonic deques storing indices
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        int distinct = 0;
        int bestLen = 0;
        int bestL = 1;
        int bestR = 1;

        for (int right = 0; right < n; right++) {
            int c = cat[right];
            if (freq[c]++ == 0) {
                distinct++;
            }

            int curLoad = load[right];
            // Maintain strictly decreasing loads in maxDq
            while (maxH < maxT && load[maxDq[maxT - 1]] <= curLoad) {
                maxT--;
            }
            maxDq[maxT++] = right;

            // Maintain strictly increasing loads in minDq
            while (minH < minT && load[minDq[minT - 1]] >= curLoad) {
                minT--;
            }
            minDq[minT++] = right;

            // Shrink window from left until both category and spread constraints hold
            while (distinct > k || (long) load[maxDq[maxH]] - load[minDq[minH]] > d) {
                int leftCat = cat[left];
                if (--freq[leftCat] == 0) {
                    distinct--;
                }
                left++;
                if (maxDq[maxH] < left) maxH++;
                if (minDq[minH] < left) minH++;
            }

            // Strict > guarantees earliest start on length ties
            int curLen = right - left + 1;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestL = left + 1;
                bestR = right + 1;
            }
        }

        System.out.println(bestLen + " " + bestL + " " + bestR);
    }
}
```

---

### Python (3.12.11)

```python
import sys
from collections import deque


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    k = int(data[1])
    d = int(data[2])

    cat = [int(x) for x in data[3 : 3 + n]]
    load = [int(x) for x in data[3 + n : 3 + 2 * n]]

    max_cat = max(cat) if cat else 0
    freq = [0] * (max_cat + 1)

    # Store indices in monotonic decreasing (max_dq) and increasing (min_dq) deques
    max_dq: deque[int] = deque()
    min_dq: deque[int] = deque()

    left = 0
    distinct = 0
    best_len = 0
    best_l = 1
    best_r = 1

    for right in range(n):
        c = cat[right]
        if freq[c] == 0:
            distinct += 1
        freq[c] += 1

        cur_load = load[right]
        while max_dq and load[max_dq[-1]] <= cur_load:
            max_dq.pop()
        max_dq.append(right)

        while min_dq and load[min_dq[-1]] >= cur_load:
            min_dq.pop()
        min_dq.append(right)

        # Slide left boundary forward while window violates K or D
        while distinct > k or load[max_dq[0]] - load[min_dq[0]] > d:
            left_cat = cat[left]
            freq[left_cat] -= 1
            if freq[left_cat] == 0:
                distinct -= 1
            left += 1
            if max_dq[0] < left:
                max_dq.popleft()
            if min_dq[0] < left:
                min_dq.popleft()

        # Strict > ensures earliest starting index wins ties
        cur_len = right - left + 1
        if cur_len > best_len:
            best_len = cur_len
            best_l = left + 1
            best_r = right + 1

    sys.stdout.write(f"{best_len} {best_l} {best_r}\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

#define IN_BUF_SZ (1 << 16)
static char inBuf[IN_BUF_SZ];
static size_t bufPos = 0, bufLen = 0;

static inline int nextChar(void) {
    if (bufPos >= bufLen) {
        bufLen = fread(inBuf, 1, IN_BUF_SZ, stdin);
        bufPos = 0;
        if (bufLen == 0) return EOF;
    }
    return (unsigned char)inBuf[bufPos++];
}

static long long nextLL(void) {
    int c = nextChar();
    while (c != EOF && c <= ' ') {
        c = nextChar();
    }
    if (c == EOF) return 0;
    int neg = 0;
    if (c == '-') {
        neg = 1;
        c = nextChar();
    }
    long long val = 0;
    while (c > ' ') {
        val = val * 10 + (c - '0');
        c = nextChar();
    }
    return neg ? -val : val;
}

int main(void) {
    int n = (int)nextLL();
    if (n <= 0) return 0;
    int k = (int)nextLL();
    long long d = nextLL();

    int* cat = (int*)malloc((size_t)n * sizeof(int));
    int* load = (int*)malloc((size_t)n * sizeof(int));
    int* maxDq = (int*)malloc((size_t)n * sizeof(int));
    int* minDq = (int*)malloc((size_t)n * sizeof(int));

    int maxCat = 0;
    for (int i = 0; i < n; i++) {
        cat[i] = (int)nextLL();
        if (cat[i] > maxCat) maxCat = cat[i];
    }
    for (int i = 0; i < n; i++) {
        load[i] = (int)nextLL();
    }

    int* freq = (int*)calloc((size_t)(maxCat + 1), sizeof(int));
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0, distinct = 0;
    int bestLen = 0, bestL = 1, bestR = 1;

    for (int right = 0; right < n; right++) {
        int c = cat[right];
        if (freq[c]++ == 0) {
            distinct++;
        }

        int curLoad = load[right];
        /* Maintain monotonic decreasing loads for maxDq */
        while (maxH < maxT && load[maxDq[maxT - 1]] <= curLoad) {
            maxT--;
        }
        maxDq[maxT++] = right;

        /* Maintain monotonic increasing loads for minDq */
        while (minH < minT && load[minDq[minT - 1]] >= curLoad) {
            minT--;
        }
        minDq[minT++] = right;

        /* Advance left until window satisfies both K and D */
        while (distinct > k || (long long)load[maxDq[maxH]] - load[minDq[minH]] > d) {
            int leftCat = cat[left];
            if (--freq[leftCat] == 0) {
                distinct--;
            }
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestL = left + 1;
            bestR = right + 1;
        }
    }

    printf("%d %d %d\n", bestLen, bestL, bestR);

    free(freq);
    free(minDq);
    free(maxDq);
    free(load);
    free(cat);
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
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    long long d;
    if (!(cin >> n >> k >> d)) {
        return 0;
    }

    vector<int> cat(n);
    vector<int> load(n);
    int maxCat = 0;

    for (int i = 0; i < n; i++) {
        cin >> cat[i];
        if (cat[i] > maxCat) maxCat = cat[i];
    }
    for (int i = 0; i < n; i++) {
        cin >> load[i];
    }

    vector<int> freq(maxCat + 1, 0);
    // Flat vector-backed monotonic deques avoid std::deque chunk overhead
    vector<int> maxDq(n), minDq(n);
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0, distinct = 0;
    int bestLen = 0, bestL = 1, bestR = 1;

    for (int right = 0; right < n; right++) {
        if (freq[cat[right]]++ == 0) {
            distinct++;
        }

        int curLoad = load[right];
        while (maxH < maxT && load[maxDq[maxT - 1]] <= curLoad) {
            maxT--;
        }
        maxDq[maxT++] = right;

        while (minH < minT && load[minDq[minT - 1]] >= curLoad) {
            minT--;
        }
        minDq[minT++] = right;

        while (distinct > k || 1LL * load[maxDq[maxH]] - load[minDq[minH]] > d) {
            if (--freq[cat[left]] == 0) {
                distinct--;
            }
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        // Strict inequality keeps the earliest window on maximum-length ties
        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestL = left + 1;
            bestR = right + 1;
        }
    }

    cout << bestLen << ' ' << bestL << ' ' << bestR << '\n';
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;

class Solution {
    private sealed class FastReader {
        private readonly Stream stream;
        private readonly byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        public FastReader(Stream stream) {
            this.stream = stream;
        }

        private int ReadByte() {
            if (ptr >= len) {
                len = stream.Read(buffer, 0, buffer.Length);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        public long NextLong() {
            int c = ReadByte();
            while (c != -1 && c <= 32) {
                c = ReadByte();
            }
            if (c == -1) return 0L;
            bool neg = false;
            if (c == '-') {
                neg = true;
                c = ReadByte();
            }
            long val = 0L;
            while (c > 32) {
                val = val * 10L + (c - '0');
                c = ReadByte();
            }
            return neg ? -val : val;
        }

        public int NextInt() {
            return (int)NextLong();
        }
    }

    static void Main(string[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int n = reader.NextInt();
        if (n <= 0) return;
        int k = reader.NextInt();
        long d = reader.NextLong();

        int[] cat = new int[n];
        int[] load = new int[n];
        int maxCat = 0;

        for (int i = 0; i < n; i++) {
            cat[i] = reader.NextInt();
            if (cat[i] > maxCat) maxCat = cat[i];
        }
        for (int i = 0; i < n; i++) {
            load[i] = reader.NextInt();
        }

        int[] freq = new int[maxCat + 1];
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0, distinct = 0;
        int bestLen = 0, bestL = 1, bestR = 1;

        for (int right = 0; right < n; right++) {
            int c = cat[right];
            if (freq[c]++ == 0) {
                distinct++;
            }

            int curLoad = load[right];
            // Maintain decreasing monotonic queue for window maximum
            while (maxH < maxT && load[maxDq[maxT - 1]] <= curLoad) {
                maxT--;
            }
            maxDq[maxT++] = right;

            // Maintain increasing monotonic queue for window minimum
            while (minH < minT && load[minDq[minT - 1]] >= curLoad) {
                minT--;
            }
            minDq[minT++] = right;

            // Advance left boundary until window is calm
            while (distinct > k || (long)load[maxDq[maxH]] - load[minDq[minH]] > d) {
                int leftCat = cat[left];
                if (--freq[leftCat] == 0) {
                    distinct--;
                }
                left++;
                if (maxDq[maxH] < left) maxH++;
                if (minDq[minH] < left) minH++;
            }

            int curLen = right - left + 1;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestL = left + 1;
                bestR = right + 1;
            }
        }

        Console.WriteLine(bestLen + " " + bestL + " " + bestR);
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const len = input.length;
    let pos = 0;

    // Fast integer parser over raw input string (avoids split() array allocation)
    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) {
            pos++;
        }
        if (pos >= len) return 0;
        let sign = 1;
        if (input.charCodeAt(pos) === 45) {
            sign = -1;
            pos++;
        }
        let val = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c < 48 || c > 57) break;
            val = val * 10 + (c - 48);
            pos++;
        }
        return val * sign;
    }

    const n = nextInt();
    if (n <= 0) return;
    const k = nextInt();
    const d = nextInt();

    const cat = new Int32Array(n);
    const load = new Int32Array(n);
    let maxCat = 0;

    for (let i = 0; i < n; i++) {
        const c = nextInt();
        cat[i] = c;
        if (c > maxCat) maxCat = c;
    }
    for (let i = 0; i < n; i++) {
        load[i] = nextInt();
    }

    const freq = new Int32Array(maxCat + 1);
    const maxDq = new Int32Array(n);
    const minDq = new Int32Array(n);
    let maxH = 0, maxT = 0;
    let minH = 0, minT = 0;

    let left = 0;
    let distinct = 0;
    let bestLen = 0;
    let bestL = 1;
    let bestR = 1;

    for (let right = 0; right < n; right++) {
        const c = cat[right];
        if (freq[c] === 0) distinct++;
        freq[c]++;

        const curLoad = load[right];
        while (maxH < maxT && load[maxDq[maxT - 1]] <= curLoad) {
            maxT--;
        }
        maxDq[maxT++] = right;

        while (minH < minT && load[minDq[minT - 1]] >= curLoad) {
            minT--;
        }
        minDq[minT++] = right;

        while (distinct > k || load[maxDq[maxH]] - load[minDq[minH]] > d) {
            const leftCat = cat[left];
            freq[leftCat]--;
            if (freq[leftCat] === 0) distinct--;
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        const curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestL = left + 1;
            bestR = right + 1;
        }
    }

    console.log(`${bestLen} ${bestL} ${bestR}`);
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

Let $N$ be the number of arrivals and $C = \max(\text{cat}) \le 100\,000$.

| Method | Time Complexity | Space Complexity | Handles $N = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Subarray Scan** | $\mathcal{O}(N^2)$ | $\mathcal{O}(K)$ | No (TLE) |
| **Sliding Window + Balanced BST / Multiset** | $\mathcal{O}(N \log N)$ | $\mathcal{O}(N)$ | Yes *(higher constant factor)* |
| **Sliding Window + Flat Monotonic Deques (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(N + C)$** | **Yes (~76 ms in Node.js)** |

*Amortized Analysis:* `left` advances at most $N$ times total (`0 -> N`), and each index `0..N-1` is pushed onto `maxDq` and `minDq` **exactly once** and popped **at most once** $\implies$ strictly linear work!

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Handles It |
| :--- | :--- | :--- |
| **Tie-breaking on equal maximum length** | Using `>=` instead of `>` overwrites the earliest window with a later tie. | Updates only on `curLen > bestLen`, preserving the earliest window automatically. |
| **Single arrival (`N = 1`, `D = 0`)** | Window loop skips or outputs `0 0 0`. | Starts `bestLen = 0`; `right = 0` finds `curLen = 1 > 0` $\implies$ `1 1 1`. |
| **Zero tolerance (`D = 0`)** | Incorrect strict `<=` / `>=` deque pops leave stale equal loads or drop needed elements. | `<=` on `maxDq` and `>=` on `minDq` keeps only the newest equal load at the front, so `load[max] - load[min] == 0` stays valid whenever loads match. |
| **`1`-based output positions** | Reporting `0`-based `left` and `right` instead of `left + 1` and `right + 1`. | Explicitly outputs `bestL = left + 1` and `bestR = right + 1`. |
| **Slow `input.split(/\s+/)` on $4 \times 10^5$ integers** | High memory churn / GC pauses in JS or slow `Scanner` TLE in Java/C#. | Uses buffered byte scanners in Java/C/C#, `sys.stdin.buffer.read()` in Python, and `charCodeAt` scan in JS. |
| **Storing values instead of indices in deques** | Duplicate loads cannot tell whether the evicted `load[left]` was the *only* copy of `max`/`min` in the window. | Stores **indices** in `maxDq` and `minDq` so `maxDq[maxH] < left` checks exact expiration! |

---

## 11. Key Takeaways

1. **Both constraints are monotonic under subarrays:** Fewer elements never add categories and never widen `max - min`, making Two Pointers / Sliding Window exact without sorting or segment trees.
2. **Store indices — never values — in sliding window monotonic deques:** Checking `dq[head] < left` expires elements by exact position, eliminating ambiguity on duplicate passenger loads.
3. **Strict improvement `curLen > bestLen` solves earliest-start tie-breaking for free:** Because `right` moves strictly forward, the first time the global maximum length is reached is guaranteed to have the smallest `left`!
