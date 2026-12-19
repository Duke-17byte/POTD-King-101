# GeeksforGeeks Problem of the Day: Minimize the Heights

- **Problem Link:** [GeeksforGeeks - Minimize the Heights II](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)
- **Difficulty:** Medium
- **Topic Tags:** Arrays, Greedy Algorithm, Sorting, Interval Minimization
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Adobe, Flipkart)

---

## 1. Problem Statement

Given an integer array `arr[]` denoting the heights of $n$ towers and a positive integer `k`.

For **each** tower, you must perform **exactly one** of the following operations **once**:
1. **Increase** its height by `k` (`arr[i] + k`).
2. **Decrease** its height by `k` (`arr[i] - k`).

Find out the **minimum possible difference** between the height of the **shortest** and **tallest** towers after modifying every tower.

> [!IMPORTANT]
> **Critical Non-Negative Constraint (`Minimize the Heights II`):**  
> After performing the operations, **the resultant array must NOT contain any negative integers** (`arr[i] - k >= 0`, i.e., you can only decrease tower `i` if `arr[i] >= k`).  
> Also, modifying a tower is **mandatory**, not optional — every tower must become either `arr[i] + k` or `arr[i] - k`.

---

## 2. Examples & Visual Explanations

### Example 1 (Standard Partition)
- **Input:** `k = 2`, `arr = [1, 5, 8, 10]`
- **Output:** `5`
- **Visual:**
  ```text
  Original:   [ 1,   5,   8,  10 ]   (initial span = 10 - 1 = 9)
               +2   -2   -2   -2
  Modified:   [ 3,   3,   6,   8 ]   (all >= 0, valid!)
                ▲              ▲
               min            max    (new span = 8 - 3 = 5)
  ```
- **Explanation:** Increasing `1` to `3` and decreasing `5, 8, 10` to `3, 6, 8` keeps all heights non-negative and shrinks the range to `8 - 3 = 5`.

---

### Example 2 (Prefix `+k`, Suffix `-k`)
- **Input:** `k = 3`, `arr = [3, 9, 12, 16, 20]`
- **Output:** `11`
- **Visual:**
  ```text
  Original:   [ 3,   9,  12,  16,  20 ]   (initial span = 20 - 3 = 17)
               +3   +3   -3   -3   -3
  Modified:   [ 6,  12,   9,  13,  17 ]   (all >= 0, valid!)
                ▲                   ▲
               min                 max    (new span = 17 - 6 = 11)
  ```
- **Explanation:** Increasing `[3, 9]` by `3` gives `[6, 12]` and decreasing `[12, 16, 20]` by `3` gives `[9, 13, 17]`. The minimum is `6` and maximum is `17`, giving `17 - 6 = 11`.

---

### Example 3 (Why Negative Heights Must Be Explicitly Guarded!)
- **Input:** `k = 6`, `arr = [1, 5, 7, 10]`
- **Output:** `9`
- **Why Forgetting `arr[i + 1] < k` Fails:**
  ```text
  Baseline (all +6):  [ 7, 11, 13, 16 ]  ->  16 - 7 = 9  (valid)
  Cut i = 0 (+ | -):  [ 7, -1,  1,  4 ]  ->  5 - 6 = -1 < 0  (INVALID!)
      If NOT skipped, a buggy code computes max(4, 7) - min(7, -1) = 8 < 9 (WRONG!)
  Cut i = 1 (+ | -):  [ 7, 11,  1,  4 ]  ->  11 - 1 = 10 (valid)
  Cut i = 2 (+ | -):  [ 7, 11, 13,  4 ]  ->  13 - 4 = 9  (valid)
  ```
- **Lesson:** Always skip any suffix start where `arr[i + 1] < k`, otherwise a negative height `arr[i + 1] - k` can falsely produce a smaller wrong answer!

---

## 3. Constraints

- $1 \le k \le 10^7$
- $1 \le \text{arr.size()} \le 10^5$
- $1 \le \text{arr}[i] \le 10^7$
- Resultant heights must all satisfy `h >= 0`.
- **Expected Time Complexity:** $\mathcal{O}(n \log n)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$ *(ignoring in-place sort recursion stack)*

---

## 4. Visual Architecture & Greedy Partition Proof

### Step 1: Sort the Array ($a_0 \le a_1 \le \dots \le a_{n-1}$)

In the unsorted array, tall and short towers are mixed. Sorting puts them in non-decreasing order so we can reason cleanly about endpoints.

### Step 2: Why Only Prefix `+k` / Suffix `-k` Cuts Matter (Exchange Argument)

Suppose some optimal valid assignment shifts a subset of elements by `+k` and the rest by `-k`, landing every modified height inside $[\text{minH}, \text{maxH}]$ with $\text{minH} \ge 0$.

Can there be an "inversion" $x < y$ where the shorter tower $a_x$ goes **down** (`-k`) while the taller tower $a_y$ goes **up** (`+k`)?
- Since $a_x - k \ge \text{minH} \ge 0$ and $a_y + k \le \text{maxH}$ and $a_x \le a_y$:
  - Flipping $a_x$ to $a_x + k$ stays inside $[\text{minH}, \text{maxH}]$ because $\text{minH} \le a_x - k < a_x + k \le a_y + k \le \text{maxH}$.
  - Flipping $a_y$ to $a_y - k$ stays inside $[\text{minH}, \text{maxH}]$ and $\ge 0$ because $0 \le \text{minH} \le a_x - k \le a_y - k < a_y + k \le \text{maxH}$.
- Swapping every such pair removes all inversions without widening $[\text{minH}, \text{maxH}]$!

Therefore, an optimal solution is ALWAYS one of:
1. **All `+k` (or all `-k`):** Difference is simply `arr[n - 1] - arr[0]` (always valid via all `+k`).
2. **A single cut at index `i` ($0 \le i \le n - 2$):**
   - Left prefix `[0 .. i]` shifted **UP** by `+k`: values lie in `[arr[0] + k, arr[i] + k]`.
   - Right suffix `[i + 1 .. n - 1]` shifted **DOWN** by `-k`: values lie in `[arr[i + 1] - k, arr[n - 1] - k]`.

```text
  Sorted arr:  [ a[0], ..., a[i]  |  a[i+1], ..., a[n-1] ]
                 ───────── +k ────     ────── -k ──────
                 minL = a[0] + k       minR = a[i+1] - k   (must be >= 0!)
                 maxL = a[i] + k       maxR = a[n-1] - k

  New global minimum:  minH = min(a[0] + k, a[i+1] - k)
  New global maximum:  maxH = max(a[i] + k, a[n-1] - k)
  Candidate answer:    maxH - minH
```

> [!TIP]
> **Why `if (arr[i + 1] < k) continue;` never misses an optimal valid state:**  
> If `arr[i + 1] < k`, then `arr[i + 1]` cannot take `-k`. Any valid solution that gives `+k` to `arr[i + 1]` (and keeps no inversions) corresponds to a later cut `i' >= i + 1`, which the loop naturally evaluates when `i` advances!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2** (`k = 3`, `arr = [3, 9, 12, 16, 20]`):

- Sorted `arr`: `[3, 9, 12, 16, 20]` (`n = 5`)
- Initial baseline: `ans = 20 - 3 = 17`
- Fixed helpers: `smallest = arr[0] + 3 = 6`, `largest = arr[4] - 3 = 17`

| Cut `i` | Prefix `+3` | Suffix `-3` | `arr[i + 1] >= 3`? | `minH = min(6, arr[i+1]-3)` | `maxH = max(17, arr[i]+3)` | `maxH - minH` | Best `ans` |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *Init* | `[3..20] + 3` | — | Yes | `6` | `23` | `17` | `17` |
| `0` | `[6]` | `[6, 9, 13, 17]` | Yes (`9 >= 3`) | `min(6, 6) = 6` | `max(17, 6) = 17` | `17 - 6 = 11` | **`11`** |
| `1` | `[6, 12]` | `[9, 13, 17]` | Yes (`12 >= 3`) | `min(6, 9) = 6` | `max(17, 12) = 17` | `17 - 6 = 11` | **`11`** |
| `2` | `[6, 12, 15]` | `[13, 17]` | Yes (`16 >= 3`) | `min(6, 13) = 6` | `max(17, 15) = 17` | `17 - 6 = 11` | **`11`** |
| `3` | `[6, 12, 15, 19]` | `[17]` | Yes (`20 >= 3`) | `min(6, 17) = 6` | `max(17, 19) = 19` | `19 - 6 = 13` | **`11`** |

Final Answer: **`11`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: getMinDiff(arr, k)"]) --> SizeChk{"n <= 1?"}
    SizeChk -- "Yes" --> RetZero(["Return 0"])
    SizeChk -- "No" --> Sort["Sort arr in ascending order"]
    Sort --> Init["ans = arr[n - 1] - arr[0]<br/>smallest = arr[0] + k<br/>largest = arr[n - 1] - k<br/>i = 0"]
    Init --> Loop{"i < n - 1?"}
    Loop -- "No" --> RetAns(["Return ans"])
    Loop -- "Yes" --> NegChk{"arr[i + 1] < k?"}
    NegChk -- "Yes (would go < 0)" --> Next["i = i + 1"]
    NegChk -- "No (valid >= 0)" --> Calc["minH = min(smallest, arr[i + 1] - k)<br/>maxH = max(largest, arr[i] + k)<br/>ans = min(ans, maxH - minH)"]
    Calc --> Next
    Next --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetZero fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetAns fill:#2E7D32,stroke:#1B5E20,color:#fff
    style NegChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Exhaustive $2^n$ Choice Enumeration ($\mathcal{O}(n \cdot 2^n)$ Time — TLE)
- **Concept:** Try both `+k` and `-k` at every index `0..n-1` via recursion or a bitmask. Reject any branch where a tower becomes `< 0`, otherwise compute `max(modified) - min(modified)`.
- **Why it fails:** With $n \le 10^5$, $2^n$ is astronomically large (**TLE** for $n > 25$).
- **Pseudocode:**
```text
function getMinDiff_Naive(arr, k):
    best = INF
    function dfs(idx, curMin, curMax):
        if idx == n:
            best = min(best, curMax - curMin)
            return
        // Option 1: increase by k
        dfs(idx + 1, min(curMin, arr[idx] + k), max(curMax, arr[idx] + k))
        // Option 2: decrease by k (only if non-negative)
        if arr[idx] >= k:
            dfs(idx + 1, min(curMin, arr[idx] - k), max(curMax, arr[idx] - k))

    dfs(0, INF, -INF)
    return best
```

---

### Method 2: Better — Sort + Cut Scan Without Endpoint Optimization ($\mathcal{O}(n^2)$ Time — TLE)
- **Concept:** Apply the exchange argument: sort `arr`, start with `ans = arr[n - 1] - arr[0]`, and for each split `i` from `0` to `n - 2`, explicitly shift `0..i` by `+k` and `i+1..n-1` by `-k` (skipping if any element `< 0`), scanning all $n$ modified values to compute `max - min`.
- **Why it is still too slow:** Re-scanning $n$ elements for each of the $n - 1$ cuts costs $\mathcal{O}(n^2) \approx 10^{10}$ operations (**TLE**).
- **Pseudocode:**
```text
function getMinDiff_Better(arr, k):
    sort(arr)
    ans = arr[n - 1] - arr[0]
    for i from 0 to n - 2:
        if arr[i + 1] < k: continue
        curMin = INF, curMax = -INF
        for j from 0 to i:
            curMin = min(curMin, arr[j] + k)
            curMax = max(curMax, arr[j] + k)
        for j from i + 1 to n - 1:
            curMin = min(curMin, arr[j] - k)
            curMax = max(curMax, arr[j] - k)
        ans = min(ans, curMax - curMin)
    return ans
```

---

### Method 3: Gold-Standard Pro — Sorting + $\mathcal{O}(1)$ Endpoint Tracking ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Because `arr` is sorted:
  - Among the `+k` prefix `0..i`, the minimum is ALWAYS `arr[0] + k` (`smallest`) and the maximum is ALWAYS `arr[i] + k`.
  - Among the `-k` suffix `i+1..n-1`, the minimum is ALWAYS `arr[i + 1] - k` and the maximum is ALWAYS `arr[n - 1] - k` (`largest`).
  - We only compare 4 boundary numbers per cut in $\mathcal{O}(1)$!
- **Pseudocode:**
```text
function getMinDiff_Pro(arr, k):
    n = length(arr)
    if n <= 1:
        return 0

    sort(arr)
    ans = arr[n - 1] - arr[0]
    smallest = arr[0] + k
    largest = arr[n - 1] - k

    for i from 0 to n - 2:
        if arr[i + 1] < k:
            continue                // Suffix element would become negative
        minH = min(smallest, arr[i + 1] - k)
        maxH = max(largest, arr[i] + k)
        ans = min(ans, maxH - minH)

    return ans
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    public int getMinDiff(int[] arr, int k) {
        int n = arr.length;
        if (n <= 1) {
            return 0;
        }

        // Sort tower heights so optimal assignments reduce to prefix +k and suffix -k
        Arrays.sort(arr);

        // Baseline: shift every tower in the same direction (e.g., all +k)
        int ans = arr[n - 1] - arr[0];
        int smallest = arr[0] + k;
        int largest = arr[n - 1] - k;

        // Try partitioning at every boundary i: [0..i] get +k, [i+1..n-1] get -k
        for (int i = 0; i < n - 1; i++) {
            // Heights cannot become negative after subtracting k
            if (arr[i + 1] < k) {
                continue;
            }

            int minH = Math.min(smallest, arr[i + 1] - k);
            int maxH = Math.max(largest, arr[i] + k);
            ans = Math.min(ans, maxH - minH);
        }

        return ans;
    }
}
```

---

### Python 3

```python
class Solution:
    def getMinDiff(self, arr: list[int], k: int) -> int:
        n = len(arr)
        if n <= 1:
            return 0

        # Sort heights ascending to test contiguous prefix (+k) / suffix (-k) splits
        arr.sort()

        # Baseline when all towers move in the same direction
        ans = arr[-1] - arr[0]
        smallest = arr[0] + k
        largest = arr[-1] - k

        # Evaluate every cut between index i and i + 1
        for i in range(n - 1):
            # Resultant height arr[i + 1] - k must remain non-negative
            if arr[i + 1] < k:
                continue

            min_h = min(smallest, arr[i + 1] - k)
            max_h = max(largest, arr[i] + k)
            diff = max_h - min_h
            if diff < ans:
                ans = diff

        return ans
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        int n = static_cast<int>(arr.size());
        if (n <= 1) {
            return 0;
        }

        // Sort tower heights to enable greedy prefix (+k) / suffix (-k) partitioning
        sort(arr.begin(), arr.end());

        // Baseline: shifting all towers by +k keeps original difference
        int ans = arr[n - 1] - arr[0];
        int smallest = arr[0] + k;
        int largest = arr[n - 1] - k;

        for (int i = 0; i < n - 1; i++) {
            // Skip cuts that would produce a negative tower height
            if (arr[i + 1] < k) {
                continue;
            }

            int minH = min(smallest, arr[i + 1] - k);
            int maxH = max(largest, arr[i] + k);
            ans = min(ans, maxH - minH);
        }

        return ans;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    public int getMinDiff(int[] arr, int k) {
        int n = arr.Length;
        if (n <= 1) {
            return 0;
        }

        // Sort ascending so only contiguous prefix (+k) and suffix (-k) cuts need checking
        Array.Sort(arr);

        // Baseline: modify all towers in the same direction
        int ans = arr[n - 1] - arr[0];
        int smallest = arr[0] + k;
        int largest = arr[n - 1] - k;

        for (int i = 0; i < n - 1; i++) {
            // Enforce non-negative modified height constraint
            if (arr[i + 1] < k) {
                continue;
            }

            int minH = Math.Min(smallest, arr[i + 1] - k);
            int maxH = Math.Max(largest, arr[i] + k);
            ans = Math.Min(ans, maxH - minH);
        }

        return ans;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[]} arr
 * @param {number} k
 * @returns {number}
 */

class Solution {
    getMinDiff(arr, k) {
        const n = arr.length;
        if (n <= 1) {
            return 0;
        }

        // Numeric ascending sort (default Array.prototype.sort() sorts lexicographically!)
        arr.sort((a, b) => a - b);

        // Baseline difference when all towers are shifted in the same direction
        let ans = arr[n - 1] - arr[0];
        const smallest = arr[0] + k;
        const largest = arr[n - 1] - k;

        for (let i = 0; i < n - 1; i++) {
            // Decreasing arr[i + 1] by k must not drop below 0
            if (arr[i + 1] < k) {
                continue;
            }

            const minH = Math.min(smallest, arr[i + 1] - k);
            const maxH = Math.max(largest, arr[i] + k);
            const diff = maxH - minH;
            if (diff < ans) {
                ans = diff;
            }
        }

        return ans;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Auxiliary Space | Status on $n = 10^5$ |
| :--- | :--- | :--- | :---: |
| **Naive $2^n$ Choice Search** | $\mathcal{O}(n \cdot 2^n)$ | $\mathcal{O}(n)$ | TLE |
| **Sort + $\mathcal{O}(n)$ Scan per Cut** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ *(in-place sort)* | TLE |
| **Sort + $\mathcal{O}(1)$ Endpoint Tracking (Pro)** | **$\mathcal{O}(n \log n)$** | **$\mathcal{O}(1)$** *(sort stack only)* | **AC (~10–130 ms)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Single tower (`n == 1`)** | Loop `0..n-2` never runs or reads invalid index. | Explicit early check `if (n <= 1) return 0;`, and `arr[n - 1] - arr[0]` is `0`. |
| **Negative height after `-k` (`arr[i+1] < k`)** | Returning a falsely smaller span using an illegal negative tower height (e.g., `k = 6, arr = [1, 5, 7, 10]`). | Skips cut whenever `arr[i + 1] < k`, guaranteeing all `-k` elements stay `>= 0`. |
| **`k` larger than all towers (`k > arr[n - 1]`)** | Subtracting `k` from any tower violates `>= 0`. | Every `arr[i + 1] < k` skips; `ans` remains `arr[n - 1] - arr[0]` (all `+k`). |
| **All towers equal (`[5, 5, 5]`)** | Unnecessary splits. | `ans = 5 - 5 = 0`, already optimal! |
| **JavaScript `arr.sort()` trap** | `arr.sort()` without comparator sorts `[10, 2]` as `["10", "2"]`. | Uses explicit numeric comparator `arr.sort((a, b) => a - b)`. |
| **Modifying `arr[i]` instead of reading original** | Mutating `arr[i] += k` in-place corrupts `arr[i + 1]` or later reads. | Keeps `arr` untouched after sorting and computes `arr[i] + k` / `arr[i + 1] - k` on the fly. |

---

## 11. Key Takeaways

1. **Sorting unlocks structure via the Exchange Argument:** Whenever minimizing `max - min` under `+k / -k` shifts, an optimal solution never decreases a smaller element while increasing a larger one — reducing $2^n$ possibilities to $n - 1$ cuts!
2. **Only 4 candidates determine the span at any cut:** `arr[0] + k`, `arr[i + 1] - k`, `arr[i] + k`, and `arr[n - 1] - k`.
3. **Know the GFG variant difference:** **Minimize the Heights I** allows negative heights; **Minimize the Heights II** (this problem, `minimize-the-heights3351`) forbids them — hence the essential `if (arr[i + 1] < k) continue;` guard.
