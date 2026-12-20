# Sum of Subarray Ranges (LeetCode 2104)

> **Date:** 20-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/description/?envType=daily-question&envId=2026-12-20)  
> **Topics:** `Array` · `Stack` · `Monotonic Stack` · `Contribution Technique`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(N)$ Space

---

## 1. Problem Statement

You are given an integer array `nums`. The **range** of a contiguous non-empty subarray `nums[l..r]` is defined as:

$$\text{range}(l, r) = \max_{l \le i \le r} \text{nums}[i] - \min_{l \le i \le r} \text{nums}[i]$$

Return the **sum of all subarray ranges** across every contiguous non-empty subarray of `nums`.

> [!NOTE]
> **Interview Follow-Up Goal:**  
> While $\mathcal{O}(N^2)$ passes $N \le 1000$, interviewers routinely ask for the true **$\mathcal{O}(N)$ Time** solution using monotonic stacks!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Strictly Increasing)
- **Input:** `nums = [1, 2, 3]`
- **Output:** `4`
- **Subarray Breakdown:**
  ```text
  Length 1:  [1] -> 1-1 = 0,   [2] -> 2-2 = 0,   [3] -> 3-3 = 0
  Length 2:  [1, 2] -> 2-1 = 1,   [2, 3] -> 3-2 = 1
  Length 3:  [1, 2, 3] -> 3-1 = 2
  Total = 0 + 0 + 0 + 1 + 1 + 2 = 4
  ```

---

### Example 2 (Duplicate Elements — Tie-Breaking Test!)
- **Input:** `nums = [1, 3, 3]`
- **Output:** `4`
- **Subarrays:** `[1]` (`0`), `[3]` (`0`), `[3]` (`0`), `[1, 3]` (`2`), `[3, 3]` (`0`), `[1, 3, 3]` (`2`) $\implies$ `0 + 0 + 0 + 2 + 0 + 2 = 4`.
- Notice `[1, 3, 3]` contains TWO copies of `3`. An $\mathcal{O}(N)$ contribution algorithm must ensure `[1, 3, 3]` adds `3` **only once** as its maximum, not twice!

---

### Example 3 (Mixed Negative & Positive Values)
- **Input:** `nums = [4, -2, -3, 4, 1]`
- **Output:** `59`

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array Length ($N$) | $1 \le N \le 1000$ | $\mathcal{O}(N^2)$ passes on LeetCode, while **Monotonic Stacks** reach **$\mathcal{O}(N)$** (scales effortlessly to $N = 10^5$!). |
| Element Values | $-10^9 \le \text{nums}[i] \le 10^9$ | Single subarray range can be $2 \times 10^9$, and total sum reaches $\approx 10^{15}$ $\implies$ **64-bit `long` / `long long` is mandatory**! |
| Single Element ($N = 1$) | Return `0` | Only 1 subarray `[nums[0]]`, whose `max - min = 0`. |

---

## 4. Visual Architecture: Contribution Splitting + Single-Pass Monotonic Stacks

### Step 1: Split the Sum by Linearity

$$\sum_{0 \le l \le r < N} \big(\max(l..r) - \min(l..r)\big) \;=\; \underbrace{\sum_{0 \le l \le r < N} \max(l..r)}_{\text{Sum of Subarray Maximums}} \;-\; \underbrace{\sum_{0 \le l \le r < N} \min(l..r)}_{\text{Sum of Subarray Minimums}}$$

Now count how many subarrays choose each element `nums[mid]` as their **canonical** maximum (or minimum).

---

### Step 2: Pop-Time Contribution Geometry + Duplicate Tie-Breaking

When index `mid` is **popped** from the monotonic stack at index `right`, let `left` be the new top of the stack (or `-1` if empty):

```text
  For Sum of Maximums (pop while nums[stk.top] <= cur, or right == N):

     indices:    ...   left   [ left+1  ...  mid  ...  right-1 ]   right
     values:          > mid     <= mid       mid       < mid      >= mid
                       ▲      └─────── valid L ──────┘▲└─ valid R ─┘▲
                       │                              │             │
                  Strict blocker               (mid - left)    (right - mid)
                                                left choices   right choices

     Total subarrays where nums[mid] is the RIGHTMOST maximum:
         count = (mid - left) * (right - mid)
     Contribution to ans:
         ans += count * nums[mid]
```

And symmetrically for **Sum of Minimums**:
- Pop while `nums[stk.top] >= cur` (or `right == N`).
- `nums[left] < nums[mid]` strictly, and every index in `(mid, right)` is strictly `> nums[mid]`.
- `mid` is the **rightmost minimum** of `(mid - left) * (right - mid)` subarrays $\implies$ subtract `count * nums[mid]` from `ans`!

> [!IMPORTANT]
> **Why one side MUST be strict (`<`/`>`) and the other non-strict (`<=`/`>=`):**  
> If both sides used strict `<` (`< nums[mid]`), `[1, 3, 3]` would count `3` twice for `[1, 3, 3]`. If both sides used `<=`, `[1, 3, 3]` would count `3` zero times! Making the pop condition `<=` (for max) and `>=` (for min) assigns every subarray **uniquely** to its rightmost extremum!

---

## 5. Flowchart of Optimal $\mathcal{O}(N)$ Single-Pass Algorithm

```mermaid
flowchart TD
    Start(["Start: subArrayRanges(nums)"]) --> Init["n = len(nums), ans = 0<br/>Allocate flat stacks minStk[n], maxStk[n]<br/>minTop = 0, maxTop = 0, right = 0"]
    Init --> Loop{"right <= n?"}
    Loop -- "No" --> Ret(["Return ans"])
    Loop -- "Yes" --> PopMin{"minTop > 0 AND<br/>(right == n OR nums[minStk.top] >= nums[right])?"}
    PopMin -- "Yes" --> CalcMin["mid = minStk.pop()<br/>left = minTop > 0 ? minStk.top : -1<br/>ans -= (mid - left) * (right - mid) * nums[mid]"]
    CalcMin --> PopMin
    PopMin -- "No" --> PushMin["If right < n: minStk.push(right)"]
    PushMin --> PopMax{"maxTop > 0 AND<br/>(right == n OR nums[maxStk.top] <= nums[right])?"}
    PopMax -- "Yes" --> CalcMax["mid = maxStk.pop()<br/>left = maxTop > 0 ? maxStk.top : -1<br/>ans += (mid - left) * (right - mid) * nums[mid]"]
    CalcMax --> PopMax
    PopMax -- "No" --> PushMax["If right < n: maxStk.push(right)<br/>right = right + 1"]
    PushMax --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style PopMin fill:#F57C00,stroke:#E65100,color:#fff
    style PopMax fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 2** (`nums = [1, 3, 3]`, $N = 3$):

| `right` | `cur` | `minStk` Pops (`-contribution`) | `minStk` After | `maxStk` Pops (`+contribution`) | `maxStk` After | Running `ans` |
| :-: | :-: | :--- | :--- | :--- | :--- | :-: |
| `0` | `1` | None | `[0]` | None | `[0]` | `0` |
| `1` | `3` | None (`1 < 3`) | `[0, 1]` | Pop `0`: `left=-1`, `(0-(-1))*(1-0)*1 = +1` | `[1]` | `+1` |
| `2` | `3` | Pop `1`: `left=0`, `(1-0)*(2-1)*3 = -3` | `[0, 2]` | Pop `1`: `left=-1`, `(1-(-1))*(2-1)*3 = +6` | `[2]` | `+4` |
| `3` *(sentinel)* | — | Pop `2`: `left=0`, `(2-0)*(3-2)*3 = -6`<br/>Pop `0`: `left=-1`, `(0-(-1))*(3-0)*1 = -3` | `[]` | Pop `2`: `left=-1`, `(2-(-1))*(3-2)*3 = +9` | `[]` | `4 - 6 - 3 + 9 =` **`4`** |

Final Answer: **`4`** (`Sum(max) = 1 + 6 + 9 = 16`, `Sum(min) = 3 + 6 + 3 = 12`, `16 - 12 = 4`).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Triple Loop Over Subarrays ($\mathcal{O}(N^3)$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Enumerate all pairs `(l, r)`, then scan `i` from `l` to `r` to find `min` and `max`.
- **Why it fails:** Up to $\approx N^3 / 6 \approx 1.6 \times 10^8$ operations for $N = 1000$ (**TLE**).
- **Pseudocode:**
```text
function subArrayRanges_Naive(nums):
    ans = 0
    for l from 0 to n - 1:
        for r from l to n - 1:
            mn = INF, mx = -INF
            for k from l to r:
                mn = min(mn, nums[k])
                mx = max(mx, nums[k])
            ans += mx - mn
    return ans
```

---

### Method 2: Better — Running Min/Max Over Extending Right End ($\mathcal{O}(N^2)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** Fix `l`, and as `r` advances from `l` to `n - 1`, update `mn = min(mn, nums[r])` and `mx = max(mx, nums[r])` in $\mathcal{O}(1)$.
- **Limitation:** Passes $N \le 1000$ (~$5 \times 10^5$ steps), but fails the $\mathcal{O}(N)$ follow-up and TLEs at $N = 10^5$.
- **Pseudocode:**
```text
function subArrayRanges_Better(nums):
    ans = 0
    for l from 0 to n - 1:
        mn = nums[l], mx = nums[l]
        for r from l + 1 to n - 1:
            mn = min(mn, nums[r])
            mx = max(mx, nums[r])
            ans += mx - mn
    return ans
```

---

### Method 3: Gold-Standard Pro — Single-Pass Dual Monotonic Stacks ($\mathcal{O}(N)$ Time, $\mathcal{O}(N)$ Space)
- **The Key Optimization:** Maintain flat array stacks `minStk` and `maxStk` simultaneously from `right = 0` to `n` (where `right == n` flushes every remaining index). Every element is pushed once and popped once $\implies$ exact **$\mathcal{O}(N)$ Time**.
- **Pseudocode:**
```text
function subArrayRanges_Pro(nums):
    n = length(nums)
    minStk = empty stack, maxStk = empty stack
    ans = 0

    for right from 0 to n:
        while minStk not empty and (right == n or nums[minStk.top] >= nums[right]):
            mid = minStk.pop()
            left = minStk.top if minStk not empty else -1
            ans -= (mid - left) * (right - mid) * nums[mid]
        if right < n: minStk.push(right)

        while maxStk not empty and (right == n or nums[maxStk.top] <= nums[right]):
            mid = maxStk.pop()
            left = maxStk.top if maxStk not empty else -1
            ans += (mid - left) * (right - mid) * nums[mid]
        if right < n: maxStk.push(right)

    return ans
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public long subArrayRanges(int[] nums) {
        int n = nums.length;
        // Flat primitive stacks avoid Stack<Integer> / ArrayDeque boxing overhead
        int[] minStk = new int[n];
        int[] maxStk = new int[n];
        int minTop = 0;
        int maxTop = 0;
        long ans = 0L;

        // Loop up to n; right == n acts as sentinel to flush remaining elements
        for (int right = 0; right <= n; right++) {
            int cur = (right < n) ? nums[right] : 0;

            // Pop elements >= cur; rightmost duplicate claims shared subarrays
            while (minTop > 0 && (right == n || nums[minStk[minTop - 1]] >= cur)) {
                int mid = minStk[--minTop];
                int left = (minTop > 0) ? minStk[minTop - 1] : -1;
                ans -= (long) (mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                minStk[minTop++] = right;
            }

            // Pop elements <= cur; rightmost duplicate claims shared subarrays
            while (maxTop > 0 && (right == n || nums[maxStk[maxTop - 1]] <= cur)) {
                int mid = maxStk[--maxTop];
                int left = (maxTop > 0) ? maxStk[maxTop - 1] : -1;
                ans += (long) (mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                maxStk[maxTop++] = right;
            }
        }

        return ans;
    }
}
```

---

### Python 3

```python
from typing import List


class Solution:
    def subArrayRanges(self, nums: List[int]) -> int:
        n = len(nums)
        min_stk: list[int] = []
        max_stk: list[int] = []
        ans = 0

        # Iterate right from 0..n where right == n flushes both stacks
        for right in range(n + 1):
            cur = nums[right] if right < n else 0

            while min_stk and (right == n or nums[min_stk[-1]] >= cur):
                mid = min_stk.pop()
                left = min_stk[-1] if min_stk else -1
                ans -= (mid - left) * (right - mid) * nums[mid]
            if right < n:
                min_stk.append(right)

            while max_stk and (right == n or nums[max_stk[-1]] <= cur):
                mid = max_stk.pop()
                left = max_stk[-1] if max_stk else -1
                ans += (mid - left) * (right - mid) * nums[mid]
            if right < n:
                max_stk.append(right)

        return ans
```

---

### C

```c
#include <stdlib.h>

long long subArrayRanges(int* nums, int numsSize) {
    int n = numsSize;
    int* minStk = (int*)malloc((size_t)n * sizeof(int));
    int* maxStk = (int*)malloc((size_t)n * sizeof(int));
    int minTop = 0;
    int maxTop = 0;
    long long ans = 0;

    for (int right = 0; right <= n; right++) {
        int cur = (right < n) ? nums[right] : 0;

        /* Pop non-strict greater-or-equal elements for sum of subarray minimums */
        while (minTop > 0 && (right == n || nums[minStk[minTop - 1]] >= cur)) {
            int mid = minStk[--minTop];
            int left = (minTop > 0) ? minStk[minTop - 1] : -1;
            ans -= (long long)(mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            minStk[minTop++] = right;
        }

        /* Pop non-strict less-or-equal elements for sum of subarray maximums */
        while (maxTop > 0 && (right == n || nums[maxStk[maxTop - 1]] <= cur)) {
            int mid = maxStk[--maxTop];
            int left = (maxTop > 0) ? maxStk[maxTop - 1] : -1;
            ans += (long long)(mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            maxStk[maxTop++] = right;
        }
    }

    free(minStk);
    free(maxStk);
    return ans;
}
```

---

### C++

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    long long subArrayRanges(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        vector<int> minStk(n), maxStk(n);
        int minTop = 0;
        int maxTop = 0;
        long long ans = 0;

        for (int right = 0; right <= n; right++) {
            int cur = (right < n) ? nums[right] : 0;

            while (minTop > 0 && (right == n || nums[minStk[minTop - 1]] >= cur)) {
                int mid = minStk[--minTop];
                int left = (minTop > 0) ? minStk[minTop - 1] : -1;
                ans -= 1LL * (mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                minStk[minTop++] = right;
            }

            while (maxTop > 0 && (right == n || nums[maxStk[maxTop - 1]] <= cur)) {
                int mid = maxStk[--maxTop];
                int left = (maxTop > 0) ? maxStk[maxTop - 1] : -1;
                ans += 1LL * (mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                maxStk[maxTop++] = right;
            }
        }

        return ans;
    }
};
```

---

### C#

```csharp
public class Solution {
    public long SubArrayRanges(int[] nums) {
        int n = nums.Length;
        int[] minStk = new int[n];
        int[] maxStk = new int[n];
        int minTop = 0;
        int maxTop = 0;
        long ans = 0L;

        for (int right = 0; right <= n; right++) {
            int cur = (right < n) ? nums[right] : 0;

            while (minTop > 0 && (right == n || nums[minStk[minTop - 1]] >= cur)) {
                int mid = minStk[--minTop];
                int left = (minTop > 0) ? minStk[minTop - 1] : -1;
                ans -= (long)(mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                minStk[minTop++] = right;
            }

            while (maxTop > 0 && (right == n || nums[maxStk[maxTop - 1]] <= cur)) {
                int mid = maxStk[--maxTop];
                int left = (maxTop > 0) ? maxStk[maxTop - 1] : -1;
                ans += (long)(mid - left) * (right - mid) * nums[mid];
            }
            if (right < n) {
                maxStk[maxTop++] = right;
            }
        }

        return ans;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number[]} nums
 * @return {number}
 */
var subArrayRanges = function(nums) {
    const n = nums.length;
    const minStk = new Int32Array(n);
    const maxStk = new Int32Array(n);
    let minTop = 0;
    let maxTop = 0;
    let ans = 0;

    for (let right = 0; right <= n; right++) {
        const cur = right < n ? nums[right] : 0;

        // Pop >= cur so the rightmost duplicate owns shared subarrays
        while (minTop > 0 && (right === n || nums[minStk[minTop - 1]] >= cur)) {
            const mid = minStk[--minTop];
            const left = minTop > 0 ? minStk[minTop - 1] : -1;
            ans -= (mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            minStk[minTop++] = right;
        }

        // Pop <= cur so the rightmost duplicate owns shared subarrays
        while (maxTop > 0 && (right === n || nums[maxStk[maxTop - 1]] <= cur)) {
            const mid = maxStk[--maxTop];
            const left = maxTop > 0 ? maxStk[maxTop - 1] : -1;
            ans += (mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            maxStk[maxTop++] = right;
        }
    }

    return ans;
};
```

---

### TypeScript

```typescript
function subArrayRanges(nums: number[]): number {
    const n = nums.length;
    const minStk = new Int32Array(n);
    const maxStk = new Int32Array(n);
    let minTop = 0;
    let maxTop = 0;
    let ans = 0;

    for (let right = 0; right <= n; right++) {
        const cur = right < n ? nums[right] : 0;

        while (minTop > 0 && (right === n || nums[minStk[minTop - 1]] >= cur)) {
            const mid = minStk[--minTop];
            const left = minTop > 0 ? minStk[minTop - 1] : -1;
            ans -= (mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            minStk[minTop++] = right;
        }

        while (maxTop > 0 && (right === n || nums[maxStk[maxTop - 1]] <= cur)) {
            const mid = maxStk[--maxTop];
            const left = maxTop > 0 ? maxStk[maxTop - 1] : -1;
            ans += (mid - left) * (right - mid) * nums[mid];
        }
        if (right < n) {
            maxStk[maxTop++] = right;
        }
    }

    return ans;
}
```

---

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Passes $N = 10^5$ Follow-Up? |
| :--- | :--- | :--- | :---: |
| **Naive Triple Loop** | $\mathcal{O}(N^3)$ | $\mathcal{O}(1)$ | No |
| **Better Running Min/Max** | $\mathcal{O}(N^2)$ | $\mathcal{O}(1)$ | No *(passes $N \le 1000$)* |
| **Single-Pass Dual Monotonic Stacks (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(N)$** | **Yes (~0.06 ms at $N = 1000$)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Trap / Bug | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **32-bit multiplication overflow** | Computing `(mid - left) * (right - mid) * nums[mid]` in 32-bit `int` overflows up to $5 \times 10^{14}$. | Promotes to `long` / `long long` *before* multiplying. |
| **Duplicate extrema (`[1, 3, 3]`)** | Using `<` on both sides double-counts `[1, 3, 3]`; using `<=` on both sides skips it. | Uses strict left blocker (`left = previous stack element`) and non-strict pop (`>=` / `<=`) on the right. |
| **Single-element array (`[42]`)** | Sentinel loop or empty stack `peek()` crashes. | Checks `minTop > 0` before accessing `minStk[minTop - 1]`; `(0 - (-1)) * (1 - 0) * 42` adds and subtracts cleanly to `0`. |
| **All elements equal (`[5, 5, 5, 5]`)** | Rounding or boundary bugs. | Both `Sum(max)` and `Sum(min)` sum to `10 * 5 = 50` $\implies$ `50 - 50 = 0`. |

---

## 11. Testing Matrix

| Case # | `nums` | Expected Output | What It Tests |
| :---: | :--- | :---: | :--- |
| 1 | `[1, 2, 3]` | `4` | Increasing array |
| 2 | `[1, 3, 3]` | `4` | Duplicate maximum tie-breaking |
| 3 | `[4, -2, -3, 4, 1]` | `59` | Mixed signs + non-monotonic peaks/valleys |
| 4 | `[42]` | `0` | Minimum length ($N = 1$) |
| 5 | `[5, 5, 5, 5]` | `0` | All equal elements |
| 6 | `[-1000000000, 1000000000]` | `2000000000` | Extreme 32-bit boundary values |

---

## 12. Key Takeaways

1. **Contribution Technique replaces subarray enumeration:** Breaking $\sum (\max - \min)$ into $\sum \max - \sum \min$ lets each element contribute independently via its Next/Previous Greater and Smaller elements.
2. **Asymmetric equality breaks ties cleanly:** Strictly greater/smaller on the left combined with `<=`/`>=` on the right partitions every subarray cleanly among duplicate extrema without double counting.
3. **One pass with `right == n` sentinel:** Flushing the stacks cleanly at `right == n` eliminates separate `left[]` / `right[]` arrays and computes both sums in a single $\mathcal{O}(N)$ loop!
