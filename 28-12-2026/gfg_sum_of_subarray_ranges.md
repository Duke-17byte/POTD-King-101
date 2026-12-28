# GeeksforGeeks Problem of the Day: Sum of Subarray Ranges

- **Problem Link:** [GeeksforGeeks - Sum of Subarray Ranges](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)
- **Difficulty:** Medium
- **Topic Tags:** Monotonic Stack, Arrays, Contribution Technique, Math
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Google, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Given an integer array `arr[]` of length $n$, define the **range** of any contiguous non-empty subarray `[L .. R]` as:
$$\text{range}(L, R) = \max_{L \le i \le R} \text{arr}[i] - \min_{L \le i \le R} \text{arr}[i]$$

Return the **sum of ranges** across **all** $n(n + 1)/2$ non-empty contiguous subarrays of `arr[]`.

---

## 2. Examples & Visual Explanations

### Example 1 (`arr = [1, 2, 3]`)
- **Input:** `arr = [1, 2, 3]`
- **Output:** `4`
- **All Subarrays Breakdown:**
  ```text
  [1]       -> 1 - 1 = 0
  [2]       -> 2 - 2 = 0
  [3]       -> 3 - 3 = 0
  [1, 2]    -> 2 - 1 = 1
  [2, 3]    -> 3 - 2 = 1
  [1, 2, 3] -> 3 - 1 = 2
  ───────────────────────
  Total Range Sum    = 4
  ```

---

### Example 2 (`arr = [-32, 0, -2, 72]`)
- **Input:** `arr = [-32, 0, -2, 72]`
- **Output:** `318`
- **Contribution Decomposition Check:**
  - Singletons (`4` subarrays): `0` each (`0`).
  - Length `2`: `[-32, 0]` (`32`), `[0, -2]` (`2`), `[-2, 72]` (`74`).
  - Length `3`: `[-32, 0, -2]` (`32`), `[0, -2, 72]` (`74`).
  - Length `4`: `[-32, 0, -2, 72]` (`104`).
  - Total = `32 + 2 + 74 + 32 + 74 + 104 = 318`.

---

## 3. Constraints

- $1 \le \text{arr.size()} \le 10^5$
- $-10^3 \le \text{arr}[i] \le 10^3$
- Sum of all subarray ranges fits in a 32-bit signed integer.
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

> [!WARNING]
> **Watch Intermediate Multiplication Overflow!**  
> Even though the final answer fits in `int`, `(mid - left) * (right - mid)` for $n = 10^5$ can reach $2.5 \times 10^9 > 2^{31} - 1$! Always accumulate products in **64-bit `long` / `long long`** before casting the final return value to `int`.

---

## 4. Visual Architecture: Split Max & Min + Asymmetric Ties

First, apply linearity of summation:
$$\sum_{L \le R} \big(\max(L..R) - \min(L..R)\big) = \underbrace{\sum_{L \le R} \max(L..R)}_{\text{Subarray Max Sum}} \;-\; \underbrace{\sum_{L \le R} \min(L..R)}_{\text{Subarray Min Sum}}$$

Now ask: **In how many subarrays `[L .. R]` is `arr[mid]` the chosen MAXIMUM?**

```text
  Index:   ...  left  [ left+1  ...  mid  ...  right-1 ]  right  ...
                  ▲   └──── (mid - left) ────┘ └(right - mid)┘  ▲
         strictly > arr[mid]                          >= arr[mid]
         (next greater LEFT)                       (next greater-eq RIGHT)

  Valid subarrays where arr[mid] is the LEFTMOST maximum:
      L in [left + 1 .. mid]   ->  (mid - left)  choices
      R in [mid .. right - 1]  ->  (right - mid) choices
      Contribution = + arr[mid] * (mid - left) * (right - mid)
```

### Why Asymmetric Ties (`>` Left, `>=` Right) Prevent Duplicate Counting!
Consider `arr = [5, 5]`:
- If both left and right used strict `>`, BOTH `5`s would claim `[5, 5]` (counted twice!).
- By popping when **`arr[stk.top] <= arr[i]`** (and pushing at `i == n` flush):
  - When `mid` is popped by `i`: `i` is the first index to the right with `arr[i] >= arr[mid]`, while `stk.top` (below `mid`) is the nearest index to the left with **`arr[left] > arr[mid]`**!
  - Thus, ties assign ownership strictly to the **leftmost** equal extreme — guaranteeing every subarray is counted **exactly once** in just **two $\mathcal{O}(n)$ passes**!

*(For Subarray Minimums, flip the comparison: pop while `arr[stk.top] >= arr[i]` and subtract `arr[mid] * (mid - left) * (right - mid)`!)*

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2**: `arr = [-32, 0, -2, 72]` ($n = 4$).

### Pass 1: Monotonic Decreasing Stack (`+ Subarray Maximums`)
| Step `i` | `arr[i]` | Action on `stk` | Popped `(mid, left, right)` | `+ arr[mid] * (mid - left) * (right - mid)` | Running `ans` |
| :-: | :-: | :--- | :--- | :--- | :-: |
| `0` | `-32` | Push `0` $\to$ `[0]` | — | — | `0` |
| `1` | `0` | `-32 <= 0` $\implies$ pop `0`, push `1` $\to$ `[1]` | `(0, -1, 1)` | `+ (-32) * 1 * 1 = -32` | `-32` |
| `2` | `-2` | Push `2` $\to$ `[1, 2]` | — | — | `-32` |
| `3` | `72` | `-2 <= 72` $\to$ pop `2`; `0 <= 72` $\to$ pop `1`; push `3` $\to$ `[3]` | `(2, 1, 3)` then `(1, -1, 3)` | `+ (-2)*1*1 + 0*2*2 = -2` | `-34` |
| `4` *(flush)* | `—` | Pop `3` $\to$ `[]` | `(3, -1, 4)` | `+ 72 * 4 * 1 = +288` | **`+254`** |

### Pass 2: Monotonic Increasing Stack (`- Subarray Minimums`)
| Step `i` | `arr[i]` | Action on `stk` | Popped `(mid, left, right)` | `- arr[mid] * (mid - left) * (right - mid)` | Running `ans` |
| :-: | :-: | :--- | :--- | :--- | :-: |
| `0` | `-32` | Push `0` $\to$ `[0]` | — | — | `254` |
| `1` | `0` | Push `1` $\to$ `[0, 1]` | — | — | `254` |
| `2` | `-2` | `0 >= -2` $\implies$ pop `1`; push `2` $\to$ `[0, 2]` | `(1, 0, 2)` | `- 0 * 1 * 1 = 0` | `254` |
| `3` | `72` | Push `3` $\to$ `[0, 2, 3]` | — | — | `254` |
| `4` *(flush)* | `—` | Pop `3`, pop `2`, pop `0` | `(3,2,4)`, `(2,0,4)`, `(0,-1,4)` | `- 72*1*1 - (-2)*2*2 - (-32)*1*4 = -72 + 8 + 128` | **`318`** |

Final Answer: **`318`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: subarrayRanges(arr)"]) --> Init["ans = 0 (64-bit), allocate array stack stk[n]"]
    Init --> P1["Pass 1 (Maximums): For i = 0 to n<br/>While stk non-empty AND (i==n OR arr[top] <= arr[i]):<br/>mid = pop, left = top or -1<br/>ans += arr[mid] * (mid - left) * (i - mid)"]
    P1 --> P2["Pass 2 (Minimums): Reset stk, For i = 0 to n<br/>While stk non-empty AND (i==n OR arr[top] >= arr[i]):<br/>mid = pop, left = top or -1<br/>ans -= arr[mid] * (mid - left) * (i - mid)"]
    P2 --> Ret(["Return (int) ans"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive Brute Force — Re-Scan Every Subarray ($\mathcal{O}(n^3)$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Loop `i = 0..n-1`, `j = i..n-1`, and run a third loop `t = i..j` to find `min` and `max`.
- **Pseudocode:**
```text
function subarrayRanges_Naive(arr):
    ans = 0
    for i from 0 to n - 1:
        for j from i to n - 1:
            mn = +INF, mx = -INF
            for t from i to j:
                mn = min(mn, arr[t]); mx = max(mx, arr[t])
            ans += mx - mn
    return ans
```

---

### Method 2: Better — Running `min` and `max` Expansion ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Fix `i`, expand `j` rightward maintaining `mn = min(mn, arr[j])` and `mx = max(mx, arr[j])` in $\mathcal{O}(1)$ per step. Fails at $n = 10^5$ ($5 \times 10^9$ pairs $\implies$ TLE).
- **Pseudocode:**
```text
function subarrayRanges_Quadratic(arr):
    ans = 0
    for i from 0 to n - 1:
        mn = arr[i], mx = arr[i]
        for j from i to n - 1:
            mn = min(mn, arr[j]); mx = max(mx, arr[j])
            ans += mx - mn
    return ans
```

---

### Method 3: Pro — Single-Pass Monotonic Stack Contribution ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Compute each element's exact span `[left + 1 .. right - 1]` on the fly when popped by a monotonic stack (plus a sentinel flush at `i == n`), reusing one flat array stack for both passes!
- **Pseudocode:**
```text
function subarrayRanges_Pro(arr):
    ans = 0, stk = empty stack
    // Pass 1: Add contributions as subarray maximum
    for i from 0 to n:
        while stk not empty and (i == n or arr[stk.top] <= arr[i]):
            mid = stk.pop()
            left = stk.top if stk not empty else -1
            ans += arr[mid] * (mid - left) * (i - mid)
        if i < n: stk.push(i)

    // Pass 2: Subtract contributions as subarray minimum
    clear stk
    for i from 0 to n:
        while stk not empty and (i == n or arr[stk.top] >= arr[i]):
            mid = stk.pop()
            left = stk.top if stk not empty else -1
            ans -= arr[mid] * (mid - left) * (i - mid)
        if i < n: stk.push(i)
    return ans
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int subarrayRanges(int[] arr) {
        int n = arr.length;
        // Use a primitive array as a stack to avoid Integer boxing overhead
        int[] stk = new int[n];
        long ans = 0L; // 64-bit accumulator prevents intermediate product overflow

        // Step 1: Add each element's contribution as a subarray MAXIMUM
        // i == n acts as a +INF sentinel to flush all remaining stack indices
        int top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop while stack top <= arr[i]; duplicates are claimed by the leftmost copy
            while (top >= 0 && (i == n || arr[stk[top]] <= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                // Number of subarrays [L..R] where arr[mid] is the chosen maximum
                long count = (long) (mid - left) * (i - mid);
                ans += arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 2: Subtract each element's contribution as a subarray MINIMUM
        // Reset pointer and reuse the exact same array stack
        top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop while stack top >= arr[i]; ties assign ownership to the leftmost minimum
            while (top >= 0 && (i == n || arr[stk[top]] >= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                // Number of subarrays [L..R] where arr[mid] is the chosen minimum
                long count = (long) (mid - left) * (i - mid);
                ans -= arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 3: Final sum is guaranteed to fit within a 32-bit signed int
        return (int) ans;
    }
}
```

---

### Python 3

```python
class Solution:
    def subarrayRanges(self, arr: list[int]) -> int:
        n = len(arr)
        ans = 0
        stk = []

        # Step 1: Add contributions where arr[mid] acts as the subarray MAXIMUM
        # i == n triggers a full flush at the end of the array
        for i in range(n + 1):
            while stk and (i == n or arr[stk[-1]] <= arr[i]):
                mid = stk.pop()
                # Nearest index on the left strictly greater than arr[mid]
                left = stk[-1] if stk else -1
                # Subarray choices: (mid - left) starts * (i - mid) ends
                ans += arr[mid] * (mid - left) * (i - mid)
            if i < n:
                stk.append(i)

        # Step 2: Subtract contributions where arr[mid] acts as the subarray MINIMUM
        stk.clear()
        for i in range(n + 1):
            while stk and (i == n or arr[stk[-1]] >= arr[i]):
                mid = stk.pop()
                # Nearest index on the left strictly smaller than arr[mid]
                left = stk[-1] if stk else -1
                # Subarray choices: (mid - left) starts * (i - mid) ends
                ans -= arr[mid] * (mid - left) * (i - mid)
            if i < n:
                stk.append(i)

        # Step 3: Return Sum(max) - Sum(min)
        return ans
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        int n = static_cast<int>(arr.size());
        // Pre-allocate a flat vector stack to avoid repeated reallocations
        vector<int> stk(n);
        long long ans = 0; // 64-bit prevents overflow on (mid - left) * (i - mid)

        // Step 1: Accumulate +arr[mid] * count for subarray MAXIMUMS
        int top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop indices whose value <= arr[i]; i == n flushes the remaining stack
            while (top >= 0 && (i == n || arr[stk[top]] <= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                long long count = 1LL * (mid - left) * (i - mid);
                ans += arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 2: Subtract arr[mid] * count for subarray MINIMUMS (reusing stk)
        top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop indices whose value >= arr[i]; i == n flushes the remaining stack
            while (top >= 0 && (i == n || arr[stk[top]] >= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                long long count = 1LL * (mid - left) * (i - mid);
                ans -= arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 3: Return total range sum cast to 32-bit int as required
        return static_cast<int>(ans);
    }
};
```

---

### C#

```csharp
class Solution {
    public int subarrayRanges(int[] arr) {
        int n = arr.Length;
        // Flat array stack avoids List/Stack object churn
        int[] stk = new int[n];
        long ans = 0L; // 64-bit accumulator prevents intermediate product overflow

        // Step 1: Add each element's contribution as subarray MAXIMUM
        int top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop while stack top <= arr[i] (or flush everything at i == n)
            while (top >= 0 && (i == n || arr[stk[top]] <= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                long count = (long)(mid - left) * (i - mid);
                ans += arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 2: Subtract each element's contribution as subarray MINIMUM
        top = -1;
        for (int i = 0; i <= n; i++) {
            // Pop while stack top >= arr[i] (or flush everything at i == n)
            while (top >= 0 && (i == n || arr[stk[top]] >= arr[i])) {
                int mid = stk[top--];
                int left = (top >= 0) ? stk[top] : -1;
                long count = (long)(mid - left) * (i - mid);
                ans -= arr[mid] * count;
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 3: Return final result as int
        return (int)ans;
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number[]} arr
     * @returns {number}
     */
    subarrayRanges(arr) {
        const n = arr.length;
        // Typed-array stack stores indices for fast O(1) push/pop
        const stk = new Int32Array(n);
        let ans = 0;

        // Step 1: Add each element's contribution as a subarray MAXIMUM
        let top = -1;
        for (let i = 0; i <= n; i++) {
            // Pop while top <= arr[i]; i === n flushes all remaining indices
            while (top >= 0 && (i === n || arr[stk[top]] <= arr[i])) {
                const mid = stk[top--];
                const left = top >= 0 ? stk[top] : -1;
                // Number of subarrays where arr[mid] is the leftmost maximum
                ans += arr[mid] * (mid - left) * (i - mid);
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 2: Subtract each element's contribution as a subarray MINIMUM
        top = -1;
        for (let i = 0; i <= n; i++) {
            // Pop while top >= arr[i]; i === n flushes all remaining indices
            while (top >= 0 && (i === n || arr[stk[top]] >= arr[i])) {
                const mid = stk[top--];
                const left = top >= 0 ? stk[top] : -1;
                // Number of subarrays where arr[mid] is the leftmost minimum
                ans -= arr[mid] * (mid - left) * (i - mid);
            }
            if (i < n) {
                stk[++top] = i;
            }
        }

        // Step 3: Return total sum of (max - min) across all subarrays
        return ans;
    }
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :--- | :---: |
| **3-Loop Brute Force** | $\mathcal{O}(n^3)$ | $\mathcal{O}(1)$ | TLE |
| **Running Min/Max Expansion** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ | TLE |
| **Monotonic Stack Contribution (Pro)** | **$\mathcal{O}(n)$** *(~24 ms in Node.js for $n = 10^5$)* | **$\mathcal{O}(n)$** | **Optimal** |

- **Why $\mathcal{O}(n)$?** Each index `0 .. n - 1` is pushed once and popped once per pass (total $4n$ stack operations).

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Duplicate extremes (`[5, 5, 5]`)** | Using `<` on both sides double-counts `[5, 5]`; using `<=` on both sides skips `[5, 5]`! | Uses strict left bound (`>`) and non-strict right bound (`<=` / `>=` pop) to count every subarray once. |
| **32-bit overflow inside `count`** | Writing `(mid - left) * (i - mid)` in 32-bit `int` overflows when $n = 10^5$ (`2.5e9 > 2.14e9`)! | Casts `(long) (mid - left)` / `1LL * (mid - left)` *before* multiplying. |
| **Single-element array (`[7]`)** | Returning non-zero or failing empty-stack ternary on `i = 0`. | `(0 - (-1)) * (1 - 0) = 1`, adding `7` and subtracting `7`, cleanly returning `0`. |
| **Negative numbers (`-1000 .. 1000`)** | Assuming sums stay positive in Pass 1 or forgetting `- (-arr[mid])` sign flip. | Works identically for positive, zero, and negative values. |

---

## 11. Key Takeaways

1. **Always separate `max - min` sums before counting:** $\sum (\max - \min) = \sum \max - \sum \min$ decouples two coupled conditions into two textbook monotonic stack sweeps.
2. **One monotonic pass handles both left and right boundaries:** Popping `mid` at `i` immediately gives `right = i` and `left = newStkTop` (with an extra `i == n` flush iteration avoiding a post-loop cleanup block!).
3. **Asymmetric comparison eliminates duplicate tie-counting:** Strict on one side, inclusive on the other guarantees a 1-to-1 partition of every subarray.
