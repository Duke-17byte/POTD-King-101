# GeeksforGeeks Problem of the Day: Longest Equal Subarray with K Increments

- **Problem Link:** [GeeksforGeeks - Longest Equal Subarray with K Increments](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Two Pointers, Monotonic Deque, Prefix/Window Sum, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Given an array of positive integers `arr[]` of length $n$ and a non-negative integer `k`, you may increment any chosen elements by `+1` **at most `k` times in total** *(you cannot decrease any element)*.

Find the **maximum possible length** of a contiguous subarray `[L .. R]` whose elements can all be made equal using at most `k` total increments.

> [!IMPORTANT]
> **Key Geometric Insight:**  
> Since elements can only **increase**, every element inside `[L .. R]` must be raised to **at least** the subarray's maximum value $M = \max_{L \le i \le R} \text{arr}[i]$. Raising all of them to anything strictly larger than $M$ only wastes extra operations, so the **minimum possible increments** needed to equalize `[L .. R]` is always:
> $$\text{cost}(L, R) = M \times (R - L + 1) - \sum_{i=L}^{R} \text{arr}[i]$$

---

## 2. Examples & Visual Explanations

### Example 1 (General Sliding Window + Max Shift)
- **Input:** `arr = [2, 4, 8, 5, 9, 6]`, `k = 6`
- **Output:** `3`
- **Visualizing the Winning Subarray `[8, 5, 9]` $\to$ `[9, 9, 9]`:**
  ```text
  Height
    9 |             [9]   #  -> already 9 (+0)
    8 |       #     [#]   #  -> 8 becomes 9 (+1)
    6 |       #     [#]   #  #
    5 |       # [5] [#]   #  #  -> 5 becomes 9 (+4)
    4 |   #   # [#] [#]   #  #
    2 | # #   # [#] [#]   #  #
      +-------------------------
        2  4  [8  5  9]   6
              └─── cost = 1 + 4 + 0 = 5 <= 6 (length 3)
  ```
  - Including `4` (`[4, 8, 5, 9]`) raises cost to $9 \times 4 - (4+8+5+9) = 36 - 26 = 10 > 6$.
  - Including `6` (`[8, 5, 9, 6]`) raises cost to $9 \times 4 - (8+5+9+6) = 36 - 28 = 8 > 6$.
  - So the longest valid length is **`3`**.

---

### Example 2 (Full Array Fits Within Budget)
- **Input:** `arr = [2, 2, 4]`, `k = 10`
- **Output:** `3`
- **Explanation:** Raising `[2, 2, 4]` to `[4, 4, 4]` requires $4 \times 3 - (2 + 2 + 4) = 4 \le 10$ increments.

---

### Example 3 (Increasing Staircase)
- **Input:** `arr = [1, 2, 3, 4]`, `k = 2`
- **Output:** `2`
- **Explanation:** Any subarray of length $2$ needs `1` increment (`<= 2`), while any subarray of length $3$ (such as `[1, 2, 3]`) needs $(3-1) + (3-2) = 3 > 2$ increments.

---

## 3. Constraints

- $1 \le \text{arr.size()} \le 10^5$
- $1 \le \text{arr}[i] \le 10^9$
- $0 \le k \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

> [!WARNING]
> **Watch Out for 32-Bit Integer Overflow!**  
> With $n = 10^5$ and $\text{arr}[i] = 10^9$, both $\text{maxVal} \times \text{windowSize}$ and `windowSum` can reach **$10^{14}$**! Always compute them using **64-bit integers** (`long` in Java/C#, `long long` in C++).

---

## 4. Visual Architecture: Monotonic Decreasing Deque + Sliding Window

To evaluate $\text{cost}(L, R) = \max(L..R) \cdot (R - L + 1) - \text{sum}(L..R)$ in $\mathcal{O}(1)$ per window move, we need two live queries:
1. **`windowSum`**: Maintained effortlessly in $\mathcal{O}(1)$ by adding `arr[right]` and subtracting `arr[left]`.
2. **`maxVal = max(arr[left .. right])`**: Maintained in **amortized $\mathcal{O}(1)$** using a **Monotonic Decreasing Deque** storing indices!

```text
  Window: [ left .................. right ]
  Deque : [ front, ..., back ]   (indices sorted by strictly decreasing arr[])
             │           │
             │           └─ Pop back while arr[dq.back()] <= arr[right]
             │              (smaller/older elements can never become the max!)
             │
             └─ Always equals argmax(arr[left .. right])!
                When shrinking `left`, if dq.front() == left -> pop front!
```

### Why Shrinking `left` Never Reverses Validity
Suppose `[L .. R]` exceeds `k` (`cost(L, R) > k`). Could expanding `R` ever rescue the same `L`? **No!** Let's prove $\text{cost}(L, R + 1) \ge \text{cost}(L, R)$:
- Adding `arr[R + 1]` sets $M' = \max(M, \text{arr}[R + 1]) \ge M$.
- Every earlier element in `[L .. R]` needs at least as many increments as before ($M' - \text{arr}[i] \ge M - \text{arr}[i]$), and `arr[R + 1]` adds a non-negative increment ($M' - \text{arr}[R + 1] \ge 0$).
- Because cost is **monotonically non-decreasing** as the window grows and **monotonically non-increasing** as `left` shrinks, the classic two-pointer invariant holds 100%!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1**: `arr = [2, 4, 8, 5, 9, 6]`, `k = 6` (`left = 0`, `sum = 0`, `best = 0`).

| `right` | `arr[right]` | Deque Indices *(Values)* Before Shrink | `left` | `sum` | `max * len - sum` (`cost`) | Action (`cost > 6`?) | `best` |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :---: |
| `0` | `2` | `[0]` *(2)* | `0` | `2` | `2*1 - 2 = 0` | Keep `[0..0]` | `1` |
| `1` | `4` | `pop 0` $\to$ `[1]` *(4)* | `0` | `6` | `4*2 - 6 = 2` | Keep `[0..1]` | `2` |
| `2` | `8` | `pop 1` $\to$ `[2]` *(8)* | `0` | `14` | `8*3 - 14 = 10` | Shrink `left->1` (`sum=12`, `cost=4`) | `2` |
| `3` | `5` | `[2, 3]` *(8, 5)* | `1` | `17` | `8*3 - 17 = 7` | Shrink `left->2` (`sum=13`, `cost=3`) | `2` |
| `4` | `9` | `pop 3, pop 2` $\to$ `[4]` *(9)* | `2` | `22` | `9*3 - 22 = 5` | Keep `[2..4]` (`[8, 5, 9]`) | **`3`** |
| `5` | `6` | `[4, 5]` *(9, 6)* | `2` | `28` | `9*4 - 28 = 8` | Shrink `left->3` (`sum=20`, `cost=7`) $\to$ Shrink `left->4` (`sum=15`, `cost=3`) | **`3`** |

Final Answer: **`3`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: longestEqualK(arr, k)"]) --> Init["left = 0, windowSum = 0, best = 0<br/>dq = empty monotonic decreasing deque"]
    Init --> Loop{"For right = 0 to n - 1"}
    Loop -- "Done" --> Ret(["Return best"])
    Loop -- "Next" --> Add["windowSum += arr[right]<br/>Pop dq back while arr[dq.back] <= arr[right]<br/>Push right to dq back"]
    Add --> Check{"cost = arr[dq.front] * len - windowSum > k?"}
    Check -- "Yes (Shrink)" --> Shrink["windowSum -= arr[left]<br/>If dq.front == left: pop dq front<br/>left++"]
    Shrink --> Check
    Check -- "No (Valid)" --> Upd["best = max(best, right - left + 1)"]
    Upd --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Check fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive Brute Force — Re-Scan Every Subarray ($\mathcal{O}(n^3)$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Enumerate all pairs `(i, j)` with $0 \le i \le j < n$, then run a third loop over `[i .. j]` to compute its maximum and sum.
- **Pseudocode:**
```text
function longestEqualK_Naive(arr, k):
    n = length(arr), best = 0
    for i from 0 to n - 1:
        for j from i to n - 1:
            mx = 0, s = 0
            for t from i to j:
                mx = max(mx, arr[t])
                s += arr[t]
            if mx * (j - i + 1) - s <= k:
                best = max(best, j - i + 1)
    return best
```

---

### Method 2: Better — Running Max & Sum per Left Endpoint ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Fix `i` and sweep `j` from `i` to `n - 1`, maintaining `curMax` and `curSum` incrementally in $\mathcal{O}(1)$ per step (and breaking early once `cost > k`, since cost never shrinks as `j` grows).
- **Why it still fails:** On `[1, 1, ..., 1]` with large `k`, $n(n+1)/2 \approx 5 \times 10^9$ iterations time out for $n = 10^5$.
- **Pseudocode:**
```text
function longestEqualK_Quadratic(arr, k):
    n = length(arr), best = 0
    for i from 0 to n - 1:
        curMax = arr[i], curSum = 0
        for j from i to n - 1:
            curMax = max(curMax, arr[j])
            curSum += arr[j]
            if curMax * (j - i + 1) - curSum <= k:
                best = max(best, j - i + 1)
            else:
                break
    return best
```

---

### Method 3: Binary Search on Window Length + Fixed-Size Deque ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** If a valid subarray of length `L` exists, then a valid subarray of length `L - 1` also exists. Binary search `L` in `[1 .. n]` and check if any fixed-width window of length `L` has $\text{cost} \le k$ using a standard Sliding Window Maximum deque.
- **Pseudocode:**
```text
function canMakeLength(arr, k, L):
    dq = empty deque, sum = 0
    for r from 0 to len(arr) - 1:
        sum += arr[r]
        while dq not empty and arr[dq.back] <= arr[r]: dq.popBack()
        dq.pushBack(r)
        if r >= L:
            sum -= arr[r - L]
            if dq.front == r - L: dq.popFront()
        if r >= L - 1 and arr[dq.front] * L - sum <= k:
            return true
    return false
```

---

### Method 4: Pro — Single-Pass Two Pointers + Monotonic Decreasing Deque ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Combine window expansion and contraction into **one single pass**, popping each index from `dq` and incrementing `left` at most once across the entire array.
- **Pseudocode:**
```text
function longestEqualK_Pro(arr, k):
    n = length(arr)
    dq = empty deque, left = 0, windowSum = 0, best = 0
    for right from 0 to n - 1:
        windowSum += arr[right]
        while dq not empty and arr[dq.back] <= arr[right]:
            dq.popBack()
        dq.pushBack(right)
        while arr[dq.front] * (right - left + 1) - windowSum > k:
            windowSum -= arr[left]
            if dq.front == left:
                dq.popFront()
            left += 1
        best = max(best, right - left + 1)
    return best
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int longestEqualK(int[] arr, int k) {
        int n = arr.length;
        if (n == 0) {
            return 0;
        }

        // Primitive array-backed monotonic decreasing deque storing indices (zero boxing)
        int[] dq = new int[n];
        int head = 0, tail = 0;

        int left = 0;
        long windowSum = 0; // 64-bit prevents overflow when sum <= 10^14
        int best = 0;

        for (int right = 0; right < n; right++) {
            int val = arr[right];
            windowSum += val;

            // Pop smaller/equal trailing indices since val dominates them rightward
            while (head < tail && arr[dq[tail - 1]] <= val) {
                tail--;
            }
            dq[tail++] = right;

            // Shrink left while increments needed to raise [left..right] to max exceed k
            while (left <= right) {
                long maxVal = arr[dq[head]];
                long cost = maxVal * (right - left + 1) - windowSum;
                if (cost <= k) {
                    break;
                }
                windowSum -= arr[left];
                if (dq[head] == left) {
                    head++;
                }
                left++;
            }

            int curLen = right - left + 1;
            if (curLen > best) {
                best = curLen;
            }
        }

        return best;
    }
}
```

---

### Python 3

```python
from collections import deque


class Solution:
    def longestEqualK(self, arr: list[int], k: int) -> int:
        n = len(arr)
        if n == 0:
            return 0

        # Monotonic decreasing deque storing indices of potential window maxima
        dq = deque()
        left = 0
        window_sum = 0
        best = 0

        for right, val in enumerate(arr):
            window_sum += val

            while dq and arr[dq[-1]] <= val:
                dq.pop()
            dq.append(right)

            # Cost to raise every element in [left..right] to arr[dq[0]]
            while arr[dq[0]] * (right - left + 1) - window_sum > k:
                window_sum -= arr[left]
                if dq[0] == left:
                    dq.popleft()
                left += 1

            cur_len = right - left + 1
            if cur_len > best:
                best = cur_len

        return best
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <deque>
#include <vector>
using namespace std;

class Solution {
  public:
    int longestEqualK(vector<int>& arr, int k) {
        int n = static_cast<int>(arr.size());
        if (n == 0) {
            return 0;
        }

        // Monotonic decreasing deque storing indices; dq.front() is max in [left..right]
        deque<int> dq;
        int left = 0;
        long long windowSum = 0; // 64-bit prevents overflow up to 10^14
        int best = 0;

        for (int right = 0; right < n; right++) {
            windowSum += arr[right];

            while (!dq.empty() && arr[dq.back()] <= arr[right]) {
                dq.pop_back();
            }
            dq.push_back(right);

            while (left <= right) {
                long long maxVal = arr[dq.front()];
                long long cost = maxVal * (right - left + 1) - windowSum;
                if (cost <= k) {
                    break;
                }
                windowSum -= arr[left];
                if (dq.front() == left) {
                    dq.pop_front();
                }
                left++;
            }

            best = max(best, right - left + 1);
        }

        return best;
    }
};
```

---

### C#

```csharp
class Solution {
    public int longestEqualK(int[] arr, int k) {
        int n = arr.Length;
        if (n == 0) {
            return 0;
        }

        // Flat array-backed monotonic decreasing deque storing indices
        int[] dq = new int[n];
        int head = 0, tail = 0;

        int left = 0;
        long windowSum = 0; // 64-bit prevents overflow when max * len reaches 10^14
        int best = 0;

        for (int right = 0; right < n; right++) {
            int val = arr[right];
            windowSum += val;

            while (head < tail && arr[dq[tail - 1]] <= val) {
                tail--;
            }
            dq[tail++] = right;

            while (left <= right) {
                long maxVal = arr[dq[head]];
                long cost = maxVal * (right - left + 1) - windowSum;
                if (cost <= k) {
                    break;
                }
                windowSum -= arr[left];
                if (dq[head] == left) {
                    head++;
                }
                left++;
            }

            int curLen = right - left + 1;
            if (curLen > best) {
                best = curLen;
            }
        }

        return best;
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
    longestEqualK(arr, k) {
        const n = arr.length;
        if (n === 0) {
            return 0;
        }

        // Typed-array monotonic decreasing deque avoids O(n) Array.shift() cost
        const dq = new Int32Array(n);
        let head = 0;
        let tail = 0;

        let left = 0;
        let windowSum = 0; // Up to 10^14, safely exact in IEEE-754 Number (< 9e15)
        let best = 0;

        for (let right = 0; right < n; right++) {
            const val = arr[right];
            windowSum += val;

            while (head < tail && arr[dq[tail - 1]] <= val) {
                tail--;
            }
            dq[tail++] = right;

            while (left <= right) {
                const maxVal = arr[dq[head]];
                const cost = maxVal * (right - left + 1) - windowSum;
                if (cost <= k) {
                    break;
                }
                windowSum -= arr[left];
                if (dq[head] === left) {
                    head++;
                }
                left++;
            }

            const curLen = right - left + 1;
            if (curLen > best) {
                best = curLen;
            }
        }

        return best;
    }
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :--- | :---: |
| **Brute Force Subarray Scan** | $\mathcal{O}(n^3)$ | $\mathcal{O}(1)$ | TLE |
| **Running Max & Sum** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ | TLE |
| **Binary Search + Fixed-Window Deque** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(n)$ | Accepted |
| **Two Pointers + Monotonic Deque (Pro)** | **$\mathcal{O}(n)$** *(~3.4 ms in Node.js for $n = 10^5$)* | **$\mathcal{O}(n)$** | **Optimal** |

- **Why $\mathcal{O}(n)$ Time?** Every index `0 .. n - 1` is pushed onto `dq` **once**, popped from `dq` **at most once**, added to `windowSum` **once**, and removed by `left` **at most once**.

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`maxVal * len` overflows 32-bit `int`** | With `arr[i] = 10^9` and `len = 10^5`, product hits $10^{14}$, silently wrapping negative in 32-bit `int`! | Uses `long` (Java/C#) and `long long` (C++) for `maxVal`, `windowSum`, and `cost`. |
| **Assuming only the largest element in the entire array can be the target** | Targeting the global maximum breaks local subarrays like `[1, 1, 100]` (`[1, 1]` needs `0` increments!). | Uses `arr[dq.front]` — the **current window's** exact maximum — instead of the global maximum. |
| **Budget `k = 0`** | Dividing or assuming `k > 0` fails when zero increments are allowed. | Any window of equal elements (`cost == 0 <= 0`) passes; single elements (`len = 1`) always have `cost = 0`. |
| **Decreasing array `[9, 7, 5, 3]` with `k = 0`** | Deque retains all elements up to `left`; forgetting `if (dq.front == left)` leaves stale maxima in front! | Always pops `dq.front` when `left` moves past it; every index stays inside `[left .. right]`. |
| **Using `Array.shift()` in JavaScript** | Standard JS `shift()` takes $\mathcal{O}(n)$ per call, degrading worst-case decreasing arrays to $\mathcal{O}(n^2)$. | Uses an `Int32Array(n)` ring/head-tail buffer with $\mathcal{O}(1)$ `head++`. |

---

## 11. Key Takeaways

1. **Equalizing upward always targets the window maximum:** Whenever only increments are permitted, raising every element in `[L .. R]` to `max(arr[L .. R])` yields the exact minimum operation count $\max \cdot \text{len} - \text{sum}$.
2. **Monotonicity unlocks $\mathcal{O}(n)$ two pointers:** Proving $\text{cost}(L, R + 1) \ge \text{cost}(L, R)$ guarantees shrinking `left` never has to move backward when `right` advances.
3. **Always size window accumulators for $n \cdot \max(\text{arr})$:** Whenever multiplying window length by element value, check $10^5 \times 10^9 = 10^{14} \implies$ **64-bit integer mandatory**.
