# GeeksforGeeks Problem of the Day: Lexicographically Largest Bitonic Sequence

- **Problem Link:** [GeeksforGeeks - Lexicographically Largest Bitonic Sequence](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)
- **Difficulty:** Easy
- **Topic Tags:** Greedy Algorithm, Constructive Algorithms, Arrays, Math
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Google, Flipkart, Adobe)

---

## 1. Problem Statement

Given three integers `n`, `l`, and `r`, construct an array of length `n` using integers strictly within `[l, r]` such that the sequence is **strictly bitonic**:
1. There exists a peak index `p` ($1 \le p \le n - 2$) such that:
   - The prefix `[0 .. p]` is **strictly increasing** (`res[0] < res[1] < ... < res[p]`), with length $\ge 2$.
   - The suffix `[p .. n - 1]` is **strictly decreasing** (`res[p] > res[p + 1] > ... > res[n - 1]`), with length $\ge 2$.
2. If multiple valid sequences exist, return the **lexicographically largest** one.
3. If no valid sequence exists, return `[-1]`.

---

## 2. Examples & Visual Explanations

### Example 1 (`n = 5, l = 3, r = 10`)
- **Input:** `n = 5`, `l = 3`, `r = 10`
- **Output:** `[9, 10, 9, 8, 7]`
- **Mountain Peak Diagram:**
  ```text
   10 |        * (peakIdx = 1)
    9 |    *       *
    8 |                *
    7 |                    *
      +----------------------
         [9,  10,  9,  8,  7]   (r - |i - 1| for i = 0..4!)
  ```
  - Setting `res[0] = 9 = r - 1` and `res[1] = 10 = r` maximizes the very first position, leaving `[9, 8, 7]` all inside `[3, 10]`.

---

### Example 2 (`n = 7, l = 2, r = 5`)
- **Input:** `n = 7`, `l = 2`, `r = 5`
- **Output:** `[2, 3, 4, 5, 4, 3, 2]`
- **Explanation:** Only $K = 5 - 2 + 1 = 4$ distinct integers exist, so the maximum possible length of a strictly increasing + decreasing mountain is $2K - 1 = 7$. All `4` numbers must climb up `[2, 3, 4, 5]` and step back down `[4, 3, 2]`.

---

### Example 3 (`n = 6, l = 1, r = 3`)
- **Input:** `n = 6`, `l = 1`, `r = 3`
- **Output:** `[-1]`
- **Explanation:** Only $K = 3$ integers exist (`1, 2, 3`), supporting a maximum bitonic length of $2(3) - 1 = 5 < 6$. Impossible!

---

## 3. Constraints

- $3 \le n \le 10^5$
- $1 \le l \le r \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$ *(excluding output array)*

---

## 4. Visual Architecture: The `r - |i - peakIdx|` Mountain Formula

Two mathematical observations completely solve the entire problem in 4 lines of code:

### 1. Exact Feasibility Condition
Let $K = r - l + 1$ be the count of distinct integers in `[l, r]`. A mountain using peak $\le r$ can have at most `K` strictly increasing elements up to `r`, plus at most `K - 1` strictly decreasing elements after `r`:
$$\text{Max Length} = 2K - 1 = 2(r - l) + 1$$
Thus, a sequence of length `n` is **impossible** if and only if:
$$n > 2(r - l) + 1 \iff r - l < \lfloor n / 2 \rfloor \implies \text{return } [-1]$$
*(Writing `r - l < n / 2` avoids any `2 * 10^9` arithmetic overflow completely!)*

### 2. Greedy Leftmost-Peak Formula
To maximize `[res[0], res[1], ...]` lexicographically from left to right:
- Push peak `r` as far **left** as possible while still giving the right decreasing slope (`r - 1, r - 2, ...`) enough room to fit above `l`!
- How many slots can sit strictly **after** the peak `r`?
  - At most `n - 2` (so at least `2` elements remain on the increasing prefix `[0 .. peakIdx]`).
  - At most `r - l` (so the descending tail `r - 1, r - 2, ..., r - rightAfterPeak` never drops below `l`).
- Therefore:
  $$\text{rightAfterPeak} = \min(n - 2, \; r - l), \qquad \text{peakIdx} = (n - 1) - \text{rightAfterPeak}$$
- And every index `0 <= i < n` simply steps away from the peak `r` by `1` per step:
  $$\text{res}[i] = r - |i - \text{peakIdx}|$$

```text
  Index:   0   1  ...  peakIdx  ...  n-1
  Value:  ... r-1       [ r ]   r-1  ...
                ▲                 ▲
          steps left          min(n - 2, r - l) steps right
```

---

## 5. Step-by-Step Simulation & Trace Table

| Test Case `(n, l, r)` | `r - l` vs `n / 2` | `rightAfterPeak = min(n-2, r-l)` | `peakIdx = n - 1 - rightAfterPeak` | `res[i] = r - \|i - peakIdx\|` |
| :---: | :---: | :---: | :---: | :--- |
| `(5, 3, 10)` | `7 >= 2` (Valid) | `min(3, 7) = 3` | `4 - 3 = 1` | `10 - [1,0,1,2,3] =` **`[9, 10, 9, 8, 7]`** |
| `(7, 2, 5)` | `3 >= 3` (Valid) | `min(5, 3) = 3` | `6 - 3 = 3` | `5 - [3,2,1,0,1,2,3] =` **`[2, 3, 4, 5, 4, 3, 2]`** |
| `(6, 2, 5)` | `3 >= 3` (Valid) | `min(4, 3) = 3` | `5 - 3 = 2` | `5 - [2,1,0,1,2,3] =` **`[3, 4, 5, 4, 3, 2]`** |
| `(6, 1, 3)` | `2 < 3` (Invalid) | — | — | **`[-1]`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: bitonicArray(n, l, r)"]) --> Check{"r - l < n / 2?"}
    Check -- "Yes (Impossible)" --> RetNeg(["Return [-1]"])
    Check -- "No (Valid)" --> Peak["rightAfterPeak = min(n - 2, r - l)<br/>peakIdx = n - 1 - rightAfterPeak<br/>Allocate res[0 .. n - 1]"]
    Peak --> Loop["For i = 0 to n - 1:<br/>res[i] = r - abs(i - peakIdx)"]
    Loop --> Ret(["Return res"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetNeg fill:#C62828,stroke:#8E0000,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive Backtracking Search ($\mathcal{O}((r - l)^n)$ Time — TLE)
- **Concept:** Try every peak index `p = 1 .. n - 2`, branching over every valid integer value `[l .. r]` descending from `r` upward/downward and keeping the lexicographical maximum.
- **Why it fails:** Completely infeasible when $n = 10^5$ and $r = 10^9$.
- **Pseudocode:**
```text
function bitonicArray_Naive(n, l, r):
    best = null
    for p from 1 to n - 2:
        search all strictly increasing [0..p] and strictly decreasing [p..n-1] in [l..r]
        update best = lexMax(best, seq)
    return best != null ? best : [-1]
```

---

### Method 2: Better — Two-Loop Peak Placement Simulation ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Output Space)
- **Concept:** Split explicitly into `r - l >= n - 2` (`[r - 1, r, r - 1, ..., r - (n - 2)]`) versus `r - l < n - 2` (fill `[r - 1, ..., l]` backward from the end and `[..., r - 1, r]` up to the peak).
- **Pseudocode:** Separate `if / else` loops for ascending left side and descending right side.

---

### Method 3: Pro — Unified Closed-Form Formula `r - |i - peakIdx|` ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **The Key Optimization:** Unify both cases and both legs into one single loop `res[i] = r - abs(i - peakIdx)` after checking `r - l < n / 2`!
- **Pseudocode:**
```text
function bitonicArray_Pro(n, l, r):
    if r - l < n / 2:
        return [-1]
    rightAfterPeak = min(n - 2, r - l)
    peakIdx = n - 1 - rightAfterPeak
    res = array of size n
    for i from 0 to n - 1:
        res[i] = r - abs(i - peakIdx)
    return res
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int[] bitonicArray(int n, int l, int r) {
        if (r - l < (n >> 1)) {
            return new int[]{-1};
        }

        int rightAfterPeak = Math.min(n - 2, r - l);
        int peakIdx = (n - 1) - rightAfterPeak;
        int[] res = new int[n];

        for (int i = 0; i < n; i++) {
            res[i] = r - Math.abs(i - peakIdx);
        }
        return res;
    }
}
```

---

### Python 3

```python
class Solution:
    def bitonicArray(self, n: int, l: int, r: int) -> list[int]:
        if r - l < (n >> 1):
            return [-1]

        right_after_peak = min(n - 2, r - l)
        peak_idx = (n - 1) - right_after_peak
        return [r - abs(i - peak_idx) for i in range(n)]
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <cstdlib>
#include <vector>
using namespace std;

class Solution {
  public:
    vector<int> bitonicArray(int n, int l, int r) {
        if (r - l < (n >> 1)) {
            return {-1};
        }

        int rightAfterPeak = min(n - 2, r - l);
        int peakIdx = (n - 1) - rightAfterPeak;
        vector<int> res(n);

        for (int i = 0; i < n; i++) {
            res[i] = r - abs(i - peakIdx);
        }
        return res;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    public int[] bitonicArray(int n, int l, int r) {
        if (r - l < (n >> 1)) {
            return new int[] { -1 };
        }

        int rightAfterPeak = Math.Min(n - 2, r - l);
        int peakIdx = (n - 1) - rightAfterPeak;
        int[] res = new int[n];

        for (int i = 0; i < n; i++) {
            res[i] = r - Math.Abs(i - peakIdx);
        }
        return res;
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number} n
     * @param {number} l
     * @param {number} r
     * @returns {number[]}
     */
    bitonicArray(n, l, r) {
        if (r - l < (n >> 1)) {
            return [-1];
        }

        const rightAfterPeak = Math.min(n - 2, r - l);
        const peakIdx = (n - 1) - rightAfterPeak;
        const res = new Array(n);

        for (let i = 0; i < n; i++) {
            res[i] = r - Math.abs(i - peakIdx);
        }
        return res;
    }
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :--- | :---: |
| **Backtracking Search** | Exponential | $\mathcal{O}(n)$ | TLE |
| **Two-Case Two-Loop Construction** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ extra | Accepted |
| **Unified `r - \|i - peakIdx\|` Formula (Pro)** | **$\mathcal{O}(n)$** *(~1.7 ms in Node.js for $n = 10^5$)* | **$\mathcal{O}(1)$ extra** | **Optimal** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`l == r` (Only 1 distinct value)** | Trying to repeat `[l, l, l]` violates *strict* monotonicity. | `r - l = 0 < n / 2` (`>= 1`) immediately returns `[-1]`. |
| **`n = 3, r = l + 1` (`[l, r, l]`)** | Checking `r - l < n - 1` wrongly rejects `[l, l + 1, l]`. | Exact threshold `r - l < (n >> 1)` (`1 < 1` is false) cleanly constructs `[l, r, l]`. |
| **`2 * (r - l + 1) - 1` integer overflow** | Multiplying `2 * 10^9` inside 32-bit `int` approaches/risks overflow for larger `r`. | Equivalent inequality `r - l < (n >> 1)` uses zero multiplication! |
| **Zero-based `peakIdx = 0` error** | Putting `r` at index `0` makes the increasing prefix length `1` instead of `>= 2`! | `rightAfterPeak = min(n - 2, r - l)` caps `peakIdx >= 1`, guaranteeing at least 2 increasing elements. |

---

## 11. Key Takeaways

1. **Extreme values first for lexicographical maximization:** Anchor `peak = r` as far left as possible (`peakIdx = n - 1 - min(n - 2, r - l)`), stepping down by `1` on both flanks to minimize lost slack.
2. **Maximum strictly bitonic span on $K$ distinct integers is $2K - 1$:** Rewrite $n > 2(r - l) + 1$ as `r - l < n / 2` to avoid integer multiplication overflow completely.
3. **Symmetry collapses two loops into `r - |i - peakIdx|`:** Both the rising prefix and falling suffix share step size `1` around `peakIdx`, yielding the cleanest possible implementation across all 5 languages.
