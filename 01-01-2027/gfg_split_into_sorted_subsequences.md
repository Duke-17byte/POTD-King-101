# GeeksforGeeks Problem of the Day: Split into Sorted Subsequences

- **Problem Link:** [GeeksforGeeks - Split into Sorted Subsequences](https://www.geeksforgeeks.org/problems/split-into-subsequences/1)
- **Difficulty:** Medium
- **Topic Tags:** Greedy, Binary Search (`upper_bound`), Patience Sorting, Dilworth's Theorem, Dynamic Programming
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Uber)

---

## 1. Problem Statement

Given an integer array `arr[]` of size $n$ ($1 \le n \le 10^5$, $-10^9 \le \text{arr}[i] \le 10^9$), partition all elements of `arr[]` into the **minimum possible number of strictly decreasing subsequences** such that every element belongs to exactly one subsequence (`s[0] > s[1] > ...`).

Return that minimum number of subsequences.

---

## 2. Examples & Visual Explanations

### Example 1 (`arr = [5, 2, 7, 8, 6]`)
- **Input:** `arr = [5, 2, 7, 8, 6]`
- **Output:** `3`
- **Visual Subsequence Partition & `tails[]` Evolution:**
  ```text
  Read 5 -> No tail > 5   -> Open Subseq #1: [5]              tails = [5]
  Read 2 -> First tail >2 -> Append to #1:   [5, 2]           tails = [2]
  Read 7 -> No tail > 7   -> Open Subseq #2: [7]              tails = [2, 7]
  Read 8 -> No tail > 8   -> Open Subseq #3: [8]              tails = [2, 7, 8]
  Read 6 -> First tail >6 -> Append to #2:   [7, 6]           tails = [2, 6, 8]

  Final partition: [5, 2],  [7, 6],  [8]  ->  3 strictly decreasing subsequences!
  ```

---

### Example 2 (`arr = [3, 5, 2, 1]`)
- **Input:** `arr = [3, 5, 2, 1]`
- **Output:** `2`
- **Visual Walkthrough:**
  ```text
  Read 3 -> tails = [3]       ([3])
  Read 5 -> tails = [3, 5]    ([3], [5])
  Read 2 -> replace 3 with 2  ([3, 2], [5])    -> tails = [2, 5]
  Read 1 -> replace 2 with 1  ([3, 2, 1], [5]) -> tails = [1, 5]
  ```
- **Output:** `2` (`[3, 2, 1]` and `[5]`, or `[3, 1]` and `[5, 2]`).

---

### Example 3 (`arr = [5, 5, 5]`)
- **Input:** `arr = [5, 5, 5]`
- **Output:** `3`
- **Explanation:** Subsequences must be **strictly decreasing** (`5 > 5` is false!). Thus duplicate `5`s can never share a subsequence, requiring `3` separate subsequences (`[5]`, `[5]`, `[5]`).

---

## 3. Constraints & Scale Analysis

- $1 \le n \le 10^5$
- $-10^9 \le \text{arr}[i] \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n \log n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

---

## 4. Visual Architecture: Greedy Tail Replacement + Dilworth's Theorem

Maintain a list `tails[]` containing the **current last element** of each active strictly decreasing subsequence, kept sorted in **non-decreasing order** (`tails[0] <= tails[1] <= ... <= tails[m - 1]`).

### Why Always Replace the Smallest Tail Strictly Greater Than `x` (`upper_bound`)?
When `x = arr[i]` arrives:
1. To keep a subsequence strictly decreasing, `x` can only extend a subsequence whose current tail $t$ satisfies **$t > x$** (strictly greater!).
2. **Greedy Choice:** Among all valid tails $> x$, picking the **smallest** valid tail preserves larger tails (which are more versatile for future larger values) and keeps `tails[]` monotonically **non-decreasing**:
   - Let `lo = upper_bound(tails, x)` = first index where `tails[lo] > x`.
   - Since `tails[lo - 1] <= x < tails[lo]`, replacing `tails[lo] = x` preserves sorted order!
   - If `lo == tails.size()` (no tail $> x$), `x` cannot extend any existing subsequence $\implies$ push `x` as a brand-new subsequence!

### Dual Proof via Dilworth's Theorem
By **Dilworth's Theorem**, the minimum number of **strictly decreasing chains** ($a_i > a_j$) needed to cover `arr` equals the length of the **longest antichain** — i.e., the **Longest Non-Decreasing Subsequence (LNDS)** ($a_{i_1} \le a_{i_2} \le \dots \le a_{i_k}$)!
And patience sorting with `upper_bound` computes the **exact length of the LNDS**!

> [!IMPORTANT]
> **`upper_bound` vs `lower_bound` Trap!**  
> Using `lower_bound` (`>= x`) computes **Longest Strictly Increasing Subsequence** (`[5, 5, 5] -> 1`), which assumes non-increasing subsequences (`[5, 5, 5]`). Because this problem asks for **strictly decreasing** subsequences, you **MUST** use **`upper_bound`** (`tails[mid] > x`)!

---

## 5. Flowchart of Optimal $\mathcal{O}(n \log n)$ Solution

```mermaid
flowchart TD
    Start(["Start: minDecreasingSub(arr)"]) --> Init["Initialize empty list tails = []"]
    Init --> Loop{"For each x in arr"}
    Loop -- "Done" --> Ret(["Return tails.length"])
    Loop -- "Next x" --> BSearch["Binary search tails for first idx with tails[idx] > x (upper_bound)"]
    BSearch --> Check{"idx == tails.length?"}
    Check -- "Yes (No tail > x)" --> Push["tails.append(x)"] --> Loop
    Check -- "No" --> Replace["tails[idx] = x"] --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style BSearch fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Push fill:#C62828,stroke:#8E0000,color:#fff
    style Replace fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`arr = [4, 6, 4, 2, 7, 3]`**:

| Step | `x = arr[i]` | `tails` Before | `upper_bound` (`tails[idx] > x`) | Action | `tails` After | Active Subsequences |
| :-: | :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | `4` | `[]` | `0` (`== len`) | Append `4` | `[4]` | `[4]` |
| 2 | `6` | `[4]` | `1` (`== len`) | Append `6` | `[4, 6]` | `[4], [6]` |
| 3 | `4` | `[4, 6]` | `1` (`tails[1]=6 > 4`) | Replace `tails[1] = 4` | `[4, 4]` | `[4], [6, 4]` |
| 4 | `2` | `[4, 4]` | `0` (`tails[0]=4 > 2`) | Replace `tails[0] = 2` | `[2, 4]` | `[4, 2], [6, 4]` |
| 5 | `7` | `[2, 4]` | `2` (`== len`) | Append `7` | `[2, 4, 7]` | `[4, 2], [6, 4], [7]` |
| 6 | `3` | `[2, 4, 7]` | `1` (`tails[1]=4 > 3`) | Replace `tails[1] = 3` | `[2, 3, 7]` | `[4, 2], [6, 4, 3], [7]` |

Result: **`3`** (`[4, 2]`, `[6, 4, 3]`, `[7]`; dual LNDS is `[4, 4, 7]` of length `3`).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Exhaustive Partition Backtracking ($\mathcal{O}(n^n)$ Worst Case, $\mathcal{O}(n)$ Space)
- **Concept:** Try assigning each `arr[i]` to every existing strictly decreasing subsequence whose tail is `> arr[i]`, or open a new subsequence, keeping the global minimum count.
- **Why it fails:** Exponential explosion for even $n = 20$.
- **Pseudocode:**
```text
function minDecreasingSub_Naive(arr):
    tails = []
    best = len(arr)
    function dfs(idx):
        if len(tails) >= best: return
        if idx == len(arr):
            best = len(tails); return
        for j from 0 to len(tails) - 1:
            if tails[j] > arr[idx]:
                old = tails[j]; tails[j] = arr[idx]
                dfs(idx + 1)
                tails[j] = old
        tails.append(arr[idx]); dfs(idx + 1); tails.pop()
    dfs(0)
    return best
```

---

### Method 2: Better — Greedy Linear Tail Scan or $\mathcal{O}(n^2)$ LNDS DP ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Either scan `tails[]` linearly for the first `tails[j] > arr[i]`, or compute the Longest Non-Decreasing Subsequence via classic $\mathcal{O}(n^2)$ DP (`dp[i] = max(dp[j] + 1)` over `arr[j] <= arr[i]`).
- **Why it still TLEs:** For $n = 10^5$, $\mathcal{O}(n^2) \approx 5 \times 10^9$ operations exceeds time limits on strictly increasing inputs.
- **Pseudocode:**
```text
function minDecreasingSub_Better(arr):
    tails = []
    for x in arr:
        placed = false
        for j from 0 to len(tails) - 1:
            if tails[j] > x:
                tails[j] = x; placed = true; break
        if not placed:
            tails.append(x)
    return len(tails)
```

---

### Method 3: Pro — Patience Sorting with `upper_bound` Binary Search ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Since `tails[]` remains sorted non-decreasingly, replace the $\mathcal{O}(n)$ linear search with an $\mathcal{O}(\log n)$ **binary search** (`upper_bound`, first index where `tails[idx] > x`).
- **Pseudocode:**
```text
function minDecreasingSub_Pro(arr):
    tails = []
    for x in arr:
        lo = 0, hi = len(tails)
        while lo < hi:
            mid = (lo + hi) / 2
            if tails[mid] <= x: lo = mid + 1
            else: hi = mid
        if lo == len(tails): tails.append(x)
        else: tails[lo] = x
    return len(tails)
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayList;

class Solution {
    public int minDecreasingSub(ArrayList<Integer> arr) {
        // Step 1: Track the smallest current tail for each active strictly decreasing subsequence
        // Invariant: 'tails' is always sorted in non-decreasing order
        ArrayList<Integer> tails = new ArrayList<>();

        // Step 2: Process each element in order
        for (int x : arr) {
            // Binary search (upper_bound): find the first index where tails.get(idx) > x
            int lo = 0, hi = tails.size();
            while (lo < hi) {
                int mid = (lo + hi) >>> 1;
                if (tails.get(mid) <= x) {
                    lo = mid + 1;
                } else {
                    hi = mid;
                }
            }

            // Step 3: If no tail is strictly greater than x, start a new subsequence;
            // otherwise greedily append x to the tightest valid tail
            if (lo == tails.size()) {
                tails.add(x);
            } else {
                tails.set(lo, x);
            }
        }

        // Step 4: Number of tails equals minimum strictly decreasing subsequences
        return tails.size();
    }
}
```

---

### Python 3

```python
from bisect import bisect_right


class Solution:
    def minDecreasingSub(self, arr):
        # Step 1: Maintain non-decreasing list of current subsequence tails
        tails = []

        # Step 2: For each value, binary search for the smallest tail strictly > x
        for x in arr:
            # bisect_right returns the first index where tails[idx] > x (upper_bound)
            idx = bisect_right(tails, x)

            # Step 3: Open a new strictly decreasing subsequence if no valid tail exists;
            # otherwise extend that subsequence by updating its tail to x
            if idx == len(tails):
                tails.append(x)
            else:
                tails[idx] = x

        # Step 4: Total active subsequences is the minimum partition count
        return len(tails)
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
  public:
    int minDecreasingSub(vector<int>& A) {
        // Step 1: Store ending values of active strictly decreasing subsequences (sorted <=)
        vector<int> tails;
        tails.reserve(A.size());

        // Step 2: Greedily attach each element to the smallest tail strictly greater than it
        for (int x : A) {
            // upper_bound finds the first position where *it > x (strict decrease preserved)
            auto it = upper_bound(tails.begin(), tails.end(), x);

            // Step 3: Either open a new subsequence at the end or tighten the found tail
            if (it == tails.end()) {
                tails.push_back(x);
            } else {
                *it = x;
            }
        }

        // Step 4: Return minimum number of strictly decreasing subsequences
        return static_cast<int>(tails.size());
    }
};
```

---

### C#

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int minDecreasingSub(List<int> arr) {
        // Step 1: Maintain active strictly decreasing subsequence tails (kept sorted non-decreasing)
        List<int> tails = new List<int>();

        // Step 2: Process every element using upper_bound binary search
        foreach (int x in arr) {
            int lo = 0, hi = tails.Count;
            while (lo < hi) {
                int mid = (lo + hi) >> 1;
                if (tails[mid] <= x) {
                    lo = mid + 1;
                } else {
                    hi = mid;
                }
            }

            // Step 3: Open a new subsequence if no tail > x, else update tightest valid tail
            if (lo == tails.Count) {
                tails.Add(x);
            } else {
                tails[lo] = x;
            }
        }

        // Step 4: Return total subsequences created
        return tails.Count;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[]} arr
 * @returns {number}
 */

class Solution {
    minDecreasingSub(arr) {
        // Step 1: Maintain tails of active strictly decreasing subsequences in sorted order
        const tails = [];

        // Step 2: Binary search (upper_bound) for first index where tails[idx] > x
        for (let i = 0; i < arr.length; i++) {
            const x = arr[i];
            let lo = 0, hi = tails.length;
            while (lo < hi) {
                const mid = (lo + hi) >> 1;
                if (tails[mid] <= x) {
                    lo = mid + 1;
                } else {
                    hi = mid;
                }
            }

            // Step 3: Start a new subsequence if no tail > x; otherwise replace tails[lo]
            if (lo === tails.length) {
                tails.push(x);
            } else {
                tails[lo] = x;
            }
        }

        // Step 4: Return minimum number of strictly decreasing subsequences
        return tails.length;
    }
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Auxiliary Space | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Partition Backtracking** | $\mathcal{O}(n^n)$ | $\mathcal{O}(n)$ | Exponential blowup beyond small $n$. |
| **Method 2: Linear Tail Scan / DP** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | Times out for $n = 10^5$. |
| **Method 3: Patience Sorting (`upper_bound`)** | **$\mathcal{O}(n \log n)$** | **$\mathcal{O}(n)$** | Optimal; $\le 17$ comparisons per element. |

---

## 10. Edge Cases & Common Pitfalls

1. **Using `lower_bound` (`tails[mid] < x`) Instead of `upper_bound` (`tails[mid] <= x`):**
   - **Pitfall:** On `[5, 5, 5]`, `lower_bound` returns `1` instead of `3` because it allows equal values into the same subsequence!
   - **Fix:** Always advance `lo = mid + 1` when `tails[mid] <= x` (`upper_bound` / `bisect_right`).
2. **Strictly Increasing Array (`[1, 2, 3, 4]`):**
   - **Result:** `4` — no element can follow an earlier smaller one in a strictly decreasing sequence.
3. **Strictly Decreasing Array (`[4, 3, 2, 1]`):**
   - **Result:** `1` — the entire array forms a single strictly decreasing subsequence.
4. **Negative & Zero Values (`[-5, -5, -2, -10]`):**
   - **Check:** Works seamlessly without shifting or offset because comparisons depend solely on relative order (`<=` vs `>`).

---

## 11. Key Takeaways & Interview Tips

- **Dilworth's Theorem Summary Card:**
  - Min **strictly decreasing** partition $\iff$ Length of **Longest Non-Decreasing Subsequence** $\iff$ Patience Sorting with **`upper_bound`**.
  - Min **non-increasing** partition $\iff$ Length of **Longest Strictly Increasing Subsequence** $\iff$ Patience Sorting with **`lower_bound`**.
- Knowing this one-line distinction (`upper_bound` vs `lower_bound`) immediately clears up the #1 bug in subsequence-partition interviews!
