# GeeksforGeeks Problem of the Day: Total Point Counts from Intervals

- **Problem Link:** [GeeksforGeeks - Total Point Counts from Intervals](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)
- **Difficulty:** Easy
- **Topic Tags:** Arrays, Difference Array, Prefix Sum, Range Update
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Google, Flipkart)

---

## 1. Problem Statement

You are given an integer $n$ representing $n$ points numbered from **`0` to `n - 1`** (all initialized to `0`), and a 2D list `intervals` of length $m$, where each `intervals[i] = [l, r, count]` instructs you to **add `count`** to every point in the **inclusive** range `[l, r]`.

Return an array of size $n$ containing the final count at every point after applying all $m$ interval updates.

---

## 2. Examples & Visual Explanations

### Example 1 (Overlapping Weighted Intervals)
- **Input:** `n = 5`, `intervals = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]`
- **Output:** `[9, 14, 12, 12, 7]`
- **Visual:**
  ```text
  Index:            0     1     2     3     4
  Initial:        [ 0,    0,    0,    0,    0 ]
  [0, 1, 9]:      + 9   + 9
  [1, 3, 5]:            + 5   + 5   + 5
  [2, 4, 7]:                  + 7   + 7   + 7
  ───────────────────────────────────────────
  Final Counts:   [ 9,   14,   12,   12,    7 ]
  ```

---

### Example 2 (Boundary Touching at `r = n - 1`)
- **Input:** `n = 4`, `intervals = [[0, 2, 2], [1, 3, 3]]`
- **Output:** `[2, 5, 5, 3]`
- **Visual:**
  ```text
  Index:            0     1     2     3
  [0, 2, 2]:      [ 2,    2,    2,    0 ]
  [1, 3, 3]:      [ 0,    3,    3,    3 ]
  ────────────────────────────────────────
  Final Counts:   [ 2,    5,    5,    3 ]
  ```

---

## 3. Constraints

- $1 \le n, m \le 10^5$ *(where $m = \text{intervals.size()}$)*
- $\text{intervals}[i].\text{size}() = 3$
- $0 \le l \le r \le n - 1$
- $1 \le \text{count} \le 10^4$
- **Maximum possible value at any point:** $10^5 \times 10^4 = 10^9 \le \text{INT\_MAX}$ (`2,147,483,647`), so 32-bit `int` does not overflow.
- **Expected Time Complexity:** $\mathcal{O}(m + n)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$ *(beyond the returned array of size $n$)*

---

## 4. Visual Architecture: In-Place Difference Array + Prefix Sum

Updating `[l .. r]` element-by-element takes $\mathcal{O}(n)$ per interval ($\mathcal{O}(m \cdot n) = 10^{10}$ total — **TLE**).

Instead, remember that **prefix sum** and **difference array** are exact inverses:
- Placing `+count` at `l` starts adding `+count` to every index $\ge l$ during a prefix-sum sweep.
- Placing `-count` at `r + 1` (whenever `r + 1 < n`) cancels that `+count` for every index $\ge r + 1$.
- Together, ONLY `[l .. r]` receives `+count` in **$\mathcal{O}(1)$ time per interval**!

```text
  Applying [l, r, count] to res[0 .. n - 1]:

     Index:     0 ... l-1    l     l+1 ... r    r+1 ... n-1
     res[]:             0   +cnt     0 ... 0   -cnt ...  0
                            ▲                    ▲
                       Starts here          Cancels here (if r + 1 < n)

  After running one prefix sum  res[i] += res[i - 1]  (for i = 1 .. n - 1):
     res[]:     0 ...   0   +cnt   +cnt ... +cnt  0 ...  0
                            └──── exactly [l, r] ───┘
```

> [!TIP]
> **True $\mathcal{O}(1)$ Auxiliary Space:**  
> Instead of allocating a separate `diff[n + 1]` array and copying into `res[n]`, store the difference markers **directly inside the `n`-sized output array `res`** and accumulate `res[i] += res[i - 1]` in-place! Simply guard `if (r + 1 < n) res[r + 1] -= count;`.

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1** (`n = 5`, `intervals = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]`):

### Phase 1: Populate Difference Markers Inside `res[0..4]`

| Interval `[l, r, count]` | `res[l] += count` | `r + 1 < 5`? | `res[r + 1] -= count` | `res` After Update |
| :---: | :--- | :---: | :--- | :--- |
| *Init* | — | — | — | `[0, 0, 0, 0, 0]` |
| `[0, 1, 9]` | `res[0] += 9` | Yes (`2 < 5`) | `res[2] -= 9` | `[9, 0, -9, 0, 0]` |
| `[1, 3, 5]` | `res[1] += 5` | Yes (`4 < 5`) | `res[4] -= 5` | `[9, 5, -9, 0, -5]` |
| `[2, 4, 7]` | `res[2] += 7` | No (`5 < 5` is false) | *(skipped)* | **`[9, 5, -2, 0, -5]`** |

### Phase 2: In-Place Prefix Sum Sweep (`i = 1 .. 4`)

| Index `i` | `res[i]` Before | `res[i - 1]` | `res[i] += res[i - 1]` | `res[0..4]` State |
| :-: | :-: | :-: | :-: | :--- |
| `0` | `9` | — | `9` | `[9, 5, -2, 0, -5]` |
| `1` | `5` | `9` | `5 + 9 = 14` | `[9, 14, -2, 0, -5]` |
| `2` | `-2` | `14` | `-2 + 14 = 12` | `[9, 14, 12, 0, -5]` |
| `3` | `0` | `12` | `0 + 12 = 12` | `[9, 14, 12, 12, -5]` |
| `4` | `-5` | `12` | `-5 + 12 = 7` | **`[9, 14, 12, 12, 7]`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: pointCounts(n, intervals)"]) --> Alloc["Allocate res[0..n-1] filled with 0"]
    Alloc --> MarkLoop{"More [l, r, c] in intervals?"}
    MarkLoop -- "Yes" --> AddL["res[l] += c"]
    AddL --> BoundChk{"r + 1 < n?"}
    BoundChk -- "Yes" --> SubR["res[r + 1] -= c"]
    BoundChk -- "No" --> MarkLoop
    SubR --> MarkLoop
    MarkLoop -- "No" --> PrefInit["i = 1"]
    PrefInit --> PrefLoop{"i < n?"}
    PrefLoop -- "Yes" --> Accum["res[i] += res[i - 1]<br/>i = i + 1"]
    Accum --> PrefLoop
    PrefLoop -- "No" --> Ret(["Return res"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style BoundChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Direct Loop Inside Each Interval ($\mathcal{O}(m \cdot n)$ Time, $\mathcal{O}(1)$ Auxiliary Space — TLE)
- **Concept:** For every interval `[l, r, c]`, loop `i` from `l` to `r` and increment `res[i] += c`.
- **Why it fails:** When $m = 10^5$ intervals each span `[0, n - 1]` ($n = 10^5$), total operations reach $10^{10}$ (**TLE**).
- **Pseudocode:**
```text
function pointCounts_Naive(n, intervals):
    res = array of size n filled with 0
    for [l, r, c] in intervals:
        for i from l to r:
            res[i] += c
    return res
```

---

### Method 2: Better — Separate Difference Array (`diff[n + 1]`) ($\mathcal{O}(m + n)$ Time, $\mathcal{O}(n)$ Extra Space)
- **Concept:** Record `+c` at `diff[l]` and `-c` at `diff[r + 1]` inside a dedicated `n + 1` array so `r == n - 1` needs no boundary check, then compute prefix sums into `res[0..n-1]`.
- **Limitation:** Uses an extra `n + 1` array on top of the returned `n`-element array.
- **Pseudocode:**
```text
function pointCounts_Better(n, intervals):
    diff = array of size n + 1 filled with 0
    for [l, r, c] in intervals:
        diff[l] += c
        diff[r + 1] -= c

    res = array of size n
    running = 0
    for i from 0 to n - 1:
        running += diff[i]
        res[i] = running
    return res
```

---

### Method 3: Gold-Standard Pro — In-Place Difference Array Inside Output Array ($\mathcal{O}(m + n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **The Key Optimization:** Store difference updates directly in `res[0..n-1]` (skipping `r + 1` when `r + 1 >= n`), then accumulate prefix sums in-place. Zero extra memory beyond the output container!
- **Pseudocode:**
```text
function pointCounts_Pro(n, intervals):
    res = array of size n filled with 0
    for [l, r, c] in intervals:
        res[l] += c
        if r + 1 < n:
            res[r + 1] -= c

    for i from 1 to n - 1:
        res[i] += res[i - 1]

    return res
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int[] pointCounts(int n, int[][] intervals) {
        int[] res = new int[n];

        // Mark difference boundaries directly inside the output array
        for (int[] iv : intervals) {
            int l = iv[0];
            int r = iv[1];
            int count = iv[2];
            res[l] += count;
            if (r + 1 < n) {
                res[r + 1] -= count;
            }
        }

        // Convert differences into final point counts via an in-place prefix sum
        for (int i = 1; i < n; i++) {
            res[i] += res[i - 1];
        }

        return res;
    }
}
```

---

### Python 3

```python
class Solution:
    def pointCounts(self, n: int, intervals: list[list[int]]) -> list[int]:
        res = [0] * n

        # Mark +count at interval start and -count right after interval end
        for l, r, count in intervals:
            res[l] += count
            if r + 1 < n:
                res[r + 1] -= count

        # Reconstruct point counts via an in-place prefix sum sweep
        for i in range(1, n):
            res[i] += res[i - 1]

        return res
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    vector<int> pointCounts(int n, vector<vector<int>> &intervals) {
        vector<int> res(n, 0);

        // Apply O(1) difference boundaries directly in the output vector
        for (const auto& iv : intervals) {
            int l = iv[0];
            int r = iv[1];
            int count = iv[2];
            res[l] += count;
            if (r + 1 < n) {
                res[r + 1] -= count;
            }
        }

        // Sweep prefix sums in-place
        for (int i = 1; i < n; i++) {
            res[i] += res[i - 1];
        }

        return res;
    }
};
```

---

### C#

```csharp
class Solution {
    public int[] pointCounts(int n, int[][] intervals) {
        int[] res = new int[n];

        // Record difference markers in-place inside res
        foreach (int[] iv in intervals) {
            int l = iv[0];
            int r = iv[1];
            int count = iv[2];
            res[l] += count;
            if (r + 1 < n) {
                res[r + 1] -= count;
            }
        }

        // Propagate counts across intervals with an in-place prefix sum
        for (int i = 1; i < n; i++) {
            res[i] += res[i - 1];
        }

        return res;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number} n
 * @param {number[][]} intervals
 * @returns {number[]}
 */

class Solution {
    pointCounts(n, intervals) {
        const res = new Array(n).fill(0);

        // Mark range start (+count) and post-end (-count) directly in res
        for (let i = 0; i < intervals.length; i++) {
            const iv = intervals[i];
            const l = iv[0];
            const r = iv[1];
            const count = iv[2];
            res[l] += count;
            if (r + 1 < n) {
                res[r + 1] -= count;
            }
        }

        // Propagate cumulative counts in-place
        for (let i = 1; i < n; i++) {
            res[i] += res[i - 1];
        }

        return res;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Auxiliary Space *(excl. output)* | Passes $n, m = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Naive Range Loop** | $\mathcal{O}(m \cdot n)$ | $\mathcal{O}(1)$ | No (TLE) |
| **Separate `diff[n + 1]` Array** | $\mathcal{O}(m + n)$ | $\mathcal{O}(n)$ | Yes |
| **In-Place Difference Array (Pro)** | **$\mathcal{O}(m + n)$** | **$\mathcal{O}(1)$** | **Yes (~10 ms in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`r == n - 1` (interval reaches the last point)** | Writing `res[r + 1] -= count` throws `ArrayIndexOutOfBoundsException` on an `n`-sized array! | Explicitly guards `if (r + 1 < n)` before writing `res[r + 1]`. |
| **Single-point intervals (`l == r`)** | Using `< r` or forgetting `r + 1` leaks `count` to later points. | Adds `+count` at `l` and subtracts `-count` at `l + 1`, affecting ONLY point `l`. |
| **Single-point array (`n = 1`)** | Prefix loop `for (i = 1; i < n; ...)` crashes if unguarded. | Loop `1 .. n - 1` runs `0` times cleanly and returns `[sum of counts]`. |
| **Temporary negative values inside `res`** | Misinterpreting intermediate `res[i] < 0` before prefix sum as a bug. | Negative entries at `r + 1` cancel earlier `+count` markers during the prefix sweep so final values are always $\ge 0$. |

---

## 11. Key Takeaways

1. **Batch range additions turn into two point updates:** Anytime all range updates happen *before* all queries, a **Difference Array + Prefix Sum** beats Segment Trees and Fenwick Trees (`O(m + n)` vs `O((m + n) log n)`).
2. **Use the output array itself for $\mathcal{O}(1)$ auxiliary space:** Only `if (r + 1 < n)` is needed to drop the auxiliary `diff[n + 1]` buffer completely.
3. **Check maximum value bounds:** Here $m \le 10^5$ and $\text{count} \le 10^4$ guarantee $\le 10^9 < 2^{31} - 1$, keeping `int[]` safe without overflow.
