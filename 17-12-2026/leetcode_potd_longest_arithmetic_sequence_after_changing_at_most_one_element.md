# Longest Arithmetic Sequence After Changing at Most One Element (LeetCode 3872)

> **Date:** 17-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Longest Arithmetic Sequence After Changing at Most One Element](https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/description/?envType=daily-question&envId=2026-12-17)  
> **Topics:** `Array` · `Dynamic Programming` · `State Machine` · `Prefix & Suffix DP`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

You are given an integer array `nums`.

A **subarray** is arithmetic if it has at least `2` elements and the difference between every pair of consecutive elements is identical (`a[k+1] - a[k] == d` for all valid `k`).

You are allowed to **replace at most one element** in `nums` with **any integer** (positive, zero, or negative).

Return the maximum length of a **contiguous arithmetic subarray** in `nums` after performing at most one replacement.

### Key Observations

1. **Contiguous Subarray (Not Subsequence):** Elements must stay in consecutive indices `[l..r]`.
2. **Replacement Must Be an Integer:** When bridging `nums[i - 1]` and `nums[i + 1]` by editing `nums[i]`, the gap `nums[i + 1] - nums[i - 1]` **must be even** so the midpoint `(nums[i - 1] + nums[i + 1]) / 2` is an integer!
3. **Guaranteed Minimum Length $\min(N, 3)$:** Any `3` consecutive elements `[a, b, c]` can always become arithmetic in 1 edit by replacing `c` with `2*b - a` (or `a` with `2*b - c`), so for $N \ge 3$ the answer is always **at least `3`**.

---

## 2. Examples & Visual Walkthroughs

### Example 1

**Input:** `nums = [9, 7, 5, 10, 1]`  
**Output:** `5`

```text
Original :  [ 9,   7,   5,  10,   1 ]
               -2   -2   +5   -9
                          ^
                      anomaly!

Bridge across index 3: (1 - 5) = -4 (even!) -> integer step = -2
Replace nums[3] (10) with 5 + (-2) = 3:
Modified :  [ 9,   7,   5,   3,   1 ]
               -2   -2   -2   -2       <-- length = 5!
```

---

### Example 2

**Input:** `nums = [1, 2, 6, 7]`  
**Output:** `3`

```text
Original :  [ 1,  2,  6,  7 ]
              +1  +4  +1

Option A — Bridge index 1: (6 - 1) = 5 (odd! cannot bridge with an integer)
Option B — Bridge index 2: (7 - 2) = 5 (odd! cannot bridge with an integer)
Option C — Extend [2, 6] to the left by replacing nums[0] = 1 with -2:
Modified :  [ -2,  2,  6,  7 ]
               |<------>|      step = +4, length = 3!
```

*(Equivalently, replacing `nums[1] = 2` with `5` turns `[5, 6, 7]` into an arithmetic subarray of length `3`.)*

---

### Example 3 (Why Two Distinct 1-Edit States Are Needed at Index `i`)

**Input:** `nums = [1, 4, 5, 7]`  
**Output:** `4`

Look at index `i = 2` (`nums[2] = 5`), keeping `nums[2]` unmodified:
- **Path A (Edit at index `0`):** Replace `1 -> 3` to get `[3, 4, 5]` (length `3`, common difference **`+1`**).
- **Path B (Edit at index `1`):** Replace `4 -> 3` to get `[1, 3, 5]` (length `3`, common difference **`+2`**).

Both subarrays end at `i = 2` (`5` unmodified) with length `3`, **but they have different common differences (`+1` vs `+2`)**!  
When `i = 3` (`7`) arrives, `7 - 5 = +2` matches **Path B** to achieve `[1, 3, 5, 7]` of length **`4`**!

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Implies |
| :--- | :--- | :--- |
| Array Length ($N$) | $4 \le N \le 10^5$ | $\mathcal{O}(N^2)$ is too slow; requires $\mathcal{O}(N)$ linear time. |
| Element Values | $1 \le \text{nums}[i] \le 10^5$ | Differences stay within $[-10^5, 10^5]$. Using 64-bit `long` / `long long` for differences guards against overflow even for `±10^9` follow-ups. |
| Parity Check | `(cur - prev2) & 1 == 0` | Bitwise `& 1` safely checks evenness for both positive and negative integers. |

---

## 4. Visual Architecture & $\mathcal{O}(1)$-Space State Machine

Why can we drop the $\mathcal{O}(N)$ `left[]` and `right[]` arrays down to **$\mathcal{O}(1)$ extra space** in a single pass?

At index $i \ge 2$ (`cur = nums[i]`, `prev = nums[i-1]`, `prev2 = nums[i-2]`, `dCur = cur - prev`), **every** valid arithmetic subarray ending at $i$ belongs to one of **4 exact roles**:

```text
+------------------------------------------------------------------------------+
|  1. dp0 (0 edits, keep cur):                                                 |
|       dCur == prevD0 ? prevDp0 + 1 : 2                                       |
|                                                                              |
|  2. dp1Tail (edit cur itself to match prevDp0's step):                       |
|       prevDp0 + 1                                                            |
|                                                                              |
|  3. dp1Unmod (1 edit strictly at <= i - 2; BOTH prev and cur unmodified):    |
|       Step MUST equal dCur! Best of:                                         |
|         (a) 3                       [edit nums[i-2] -> 2*prev - cur]         |
|         (b) prevDp1Unmod + 1        (if dCur == prevD0)                      |
|         (c) prevDp1EdLen + 1        (if prevDp1EdValid && dCur==prevDp1EdStep|
|                                                                              |
|  4. dp1Ed (1 edit RIGHT ON prev = nums[i-1], keeping prev2 and cur):         |
|       Valid iff (cur - prev2) is EVEN! Let step = (cur - prev2) / 2:         |
|         (prev2Dp0 >= 2 && step == prev2D0) ? prev2Dp0 + 2 : 3                |
+------------------------------------------------------------------------------+
```

### Why Are No Other States Possible?

- If `nums[i]` is edited, the preceding elements must be unmodified (`dp1Tail = prevDp0 + 1`). And if later elements continue from this edited `nums[i]`, step $i+1$ sees `nums[i]` as the edited element (`dp1Ed` at $i+1$)!
- If `nums[i]` is kept and the edit happened at `i - 1`, `dp1Ed` captures its exact step `(cur - prev2) / 2`.
- If `nums[i]` is kept and the edit happened at `<= i - 2`, then **both** `nums[i - 1]` and `nums[i]` are unmodified, so the common difference is **uniquely forced** to be `nums[i] - nums[i - 1]` (`dp1Unmod`)!

---

## 5. Flowchart of Optimal $\mathcal{O}(1)$-Space Algorithm

```mermaid
flowchart TD
    A["Start: n = nums.length"] --> B{"n <= 3?"}
    B -- Yes --> C["Return n"]
    B -- No --> D["Init ans = 3, prevDp0 = 2, prevD0 = nums[1]-nums[0],<br/>prev2Dp0 = 1, prevDp1Unmod = 2, prevDp1EdValid = false"]
    D --> E["Loop i from 2 to n - 1"]
    E --> F["dCur = nums[i] - nums[i-1]<br/>dp0 = (dCur == prevD0) ? prevDp0 + 1 : 2<br/>dp1Tail = prevDp0 + 1"]
    F --> G["Compute dp1Unmod = max(3, extend prevDp1Unmod, extend prevDp1Ed)"]
    G --> H{"(nums[i] - nums[i-2]) even?"}
    H -- Yes --> I["dp1EdValid = true, step = (nums[i]-nums[i-2])/2<br/>dp1EdLen = (prev2Dp0>=2 && step==prev2D0) ? prev2Dp0+2 : 3"]
    H -- No --> J["dp1EdValid = false"]
    I --> K["Update ans = max(ans, dp0, dp1Tail, dp1Unmod, dp1EdLen)"]
    J --> K
    K --> L["Roll states to next i"]
    L --> M{"More elements?"}
    M -- Yes --> E
    M -- No --> N["Return ans"]
```

---

## 6. Step-by-Step Simulation Table

Tracing **`nums = [9, 7, 5, 10, 1]`** (Answer: **`5`**):

- Before loop (`i = 1`): `prevDp0 = 2`, `prevD0 = 7 - 9 = -2`, `prev2Dp0 = 1`, `prevDp1Unmod = 2`, `prevDp1EdValid = false`, `ans = 3`.

| `i` | `cur` | `dCur` | `dp0` | `dp1Tail` | `dp1Unmod` | `cur - prev2` | `dp1Ed` (`len, step`) | `ans` | Meaning |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- | :-: | :--- |
| `2` | `5` | `-2` | `3` | `3` | `3` | `-4` *(even)* | `3, step=-2` | **`3`** | `[9, 7, 5]` has 0 edits (`dp0=3`) |
| `3` | `10` | `+5` | `2` | `4` | `4` *(prevDp1Ed+1? no, +5!=-2; tail=4)* | `+3` *(odd)* | `invalid` | **`4`** | `[9, 7, 5, 3(edited)]` via `dp1Tail=4` |
| `4` | `1` | `-9` | `2` | `3` | `3` | `-4` *(even)* | `prev2Dp0(3)+2 = 5, step=-2` | **`5`** | Bridge `[9,7,5]` over `10->3` to `1`! |

Look at `i = 4`: `prev2Dp0` holds `dp0` from `i = 2` (`[9, 7, 5]`, length `3`, step `-2`), and `(1 - 5) / 2 == -2 == prev2D0`, producing `3 + 2 = 5` in $\mathcal{O}(1)$ space!

---

## 7. From Naive to Pro: Algorithmic Progression

### Approach 1: Brute Force (Naive — $\mathcal{O}(N^3)$ / $\mathcal{O}(N^2)$ Time, $\mathcal{O}(1)$ Space)

For every index `idx`, replace `nums[idx]` with a candidate value (matching its left neighbor step or bridging left-to-right), and scan the longest arithmetic subarray across the array.

```text
ALGORITHM BruteForce(nums):
    n = length(nums)
    IF n <= 3: RETURN n
    ans = 3
    FOR l FROM 0 TO n - 1:
        FOR r FROM l + 3 TO n - 1:
            Check if subarray nums[l..r] can be arithmetic in <= 1 edit
            by testing candidate step from (l,l+1), (l+1,l+2), or (l,l+2)/2
    RETURN ans
```
- **Complexity:** $\mathcal{O}(N^3)$ (or $\mathcal{O}(N^2)$ if scanning from each start), **TLE** for $N = 10^5$.

---

### Approach 2: Prefix + Suffix Split-and-Bridge DP (Better — $\mathcal{O}(N)$ Time, $\mathcal{O}(N)$ Space)

Precompute `left[i]` (longest 0-edit arithmetic subarray ending at `i`) and `right[i]` (longest 0-edit arithmetic subarray starting at `i`), then test every index `i` as a single replacement site (either extending `left[i-1] + 1`, `1 + right[i+1]`, or bridging if `nums[i+1] - nums[i-1]` is even).

```text
ALGORITHM PrefixSuffixDP(nums):
    n = length(nums)
    IF n <= 3: RETURN n
    left[0..n-1] = 1, right[0..n-1] = 1

    FOR i FROM 1 TO n - 1:
        left[i] = (i >= 2 AND nums[i]-nums[i-1] == nums[i-1]-nums[i-2]) ? left[i-1] + 1 : 2
    FOR i FROM n - 2 DOWNTO 0:
        right[i] = (i+2 < n AND nums[i+1]-nums[i] == nums[i+2]-nums[i+1]) ? right[i+1] + 1 : 2

    ans = max(max(left), max(right))
    FOR i FROM 0 TO n - 1:
        IF i > 0: ans = max(ans, left[i - 1] + 1)
        IF i + 1 < n: ans = max(ans, right[i + 1] + 1)
    FOR i FROM 1 TO n - 2:
        diff = nums[i + 1] - nums[i - 1]
        IF diff % 2 == 0:
            step = diff / 2
            lAdd = (left[i - 1] == 1 OR nums[i - 1] - nums[i - 2] == step) ? left[i - 1] : 1
            rAdd = (right[i + 1] == 1 OR nums[i + 2] - nums[i + 1] == step) ? right[i + 1] : 1
            ans = max(ans, lAdd + 1 + rAdd)
    RETURN ans
```
- **Pros:** Intuitive two-sided decomposition.
- **Cons:** Makes 4 passes and allocates two $\mathcal{O}(N)$ arrays.

---

### Approach 3: Single-Pass Rolling State-Machine DP (Pro — $\mathcal{O}(N)$ Time, $\mathcal{O}(1)$ Space)

Eliminate both `left[]` and `right[]` arrays completely by rolling the 4 scalar DP states across a single left-to-right pass!

```text
ALGORITHM LongestArithmeticPro(nums):
    n = length(nums)
    IF n <= 3: RETURN n

    ans = 3
    prevDp0 = 2, prevD0 = nums[1] - nums[0]
    prev2Dp0 = 1, prev2D0 = 0
    prevDp1Unmod = 2
    prevDp1EdValid = false, prevDp1EdLen = 0, prevDp1EdStep = 0

    FOR i FROM 2 TO n - 1:
        dCur = nums[i] - nums[i - 1]
        dp0 = (dCur == prevD0) ? prevDp0 + 1 : 2
        dp1Tail = prevDp0 + 1

        dp1Unmod = 3
        IF dCur == prevD0: dp1Unmod = max(dp1Unmod, prevDp1Unmod + 1)
        IF prevDp1EdValid AND dCur == prevDp1EdStep:
            dp1Unmod = max(dp1Unmod, prevDp1EdLen + 1)

        bridge = nums[i] - nums[i - 2]
        dp1EdValid = (bridge % 2 == 0)
        IF dp1EdValid:
            dp1EdStep = bridge / 2
            dp1EdLen = (prev2Dp0 >= 2 AND dp1EdStep == prev2D0) ? prev2Dp0 + 2 : 3

        ans = max(ans, dp0, dp1Tail, dp1Unmod, dp1EdValid ? dp1EdLen : 0)
        Roll states to next i
    RETURN ans
```
- **Why it is Pro-grade:** $\mathcal{O}(N)$ time, strictly **$\mathcal{O}(1)$ auxiliary space**, **1 single pass**, and zero input mutation.

---

## 8. Best Optimized Implementations

### Java (Java 21)

```java
class Solution {
    public int longestArithmetic(int[] nums) {
        int n = nums.length;
        // Any array of length <= 3 can always form a full arithmetic sequence in <= 1 edit
        if (n <= 3) {
            return n;
        }

        int ans = 3;

        int prevDp0 = 2;
        long prevD0 = (long) nums[1] - nums[0];
        int prev2Dp0 = 1;
        long prev2D0 = 0L;

        int prevDp1Unmod = 2;
        boolean prevDp1EdValid = false;
        int prevDp1EdLen = 0;
        long prevDp1EdStep = 0L;

        for (int i = 2; i < n; i++) {
            long dCur = (long) nums[i] - nums[i - 1];

            // 1. 0-edit arithmetic run ending at i
            int dp0 = (dCur == prevD0) ? prevDp0 + 1 : 2;

            // 2. Edit nums[i] itself to continue the 0-edit run ending at i - 1
            int dp1Tail = prevDp0 + 1;

            // 3. Edit occurred at <= i - 2; both nums[i - 1] and nums[i] stay unmodified (step = dCur)
            int dp1Unmod = 3;
            if (dCur == prevD0 && prevDp1Unmod + 1 > dp1Unmod) {
                dp1Unmod = prevDp1Unmod + 1;
            }
            if (prevDp1EdValid && dCur == prevDp1EdStep && prevDp1EdLen + 1 > dp1Unmod) {
                dp1Unmod = prevDp1EdLen + 1;
            }

            // 4. Edit occurred at nums[i - 1], bridging nums[i - 2] and nums[i]
            long bridge = (long) nums[i] - nums[i - 2];
            boolean dp1EdValid = false;
            int dp1EdLen = 0;
            long dp1EdStep = 0L;
            if ((bridge & 1L) == 0L) {
                dp1EdValid = true;
                dp1EdStep = bridge / 2L;
                dp1EdLen = (prev2Dp0 >= 2 && dp1EdStep == prev2D0) ? prev2Dp0 + 2 : 3;
            }

            if (dp0 > ans) ans = dp0;
            if (dp1Tail > ans) ans = dp1Tail;
            if (dp1Unmod > ans) ans = dp1Unmod;
            if (dp1EdValid && dp1EdLen > ans) ans = dp1EdLen;

            // Roll state forward
            prev2Dp0 = prevDp0;
            prev2D0 = prevD0;
            prevDp0 = dp0;
            prevD0 = dCur;
            prevDp1Unmod = dp1Unmod;
            prevDp1EdValid = dp1EdValid;
            prevDp1EdLen = dp1EdLen;
            prevDp1EdStep = dp1EdStep;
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
    def longestArithmetic(self, nums: List[int]) -> int:
        n = len(nums)
        # Any array of length <= 3 can always become arithmetic in <= 1 replacement
        if n <= 3:
            return n

        ans = 3

        prev_dp0 = 2
        prev_d0 = nums[1] - nums[0]
        prev2_dp0 = 1
        prev2_d0 = 0

        prev_dp1_unmod = 2
        prev_dp1_ed_valid = False
        prev_dp1_ed_len = 0
        prev_dp1_ed_step = 0

        for i in range(2, n):
            cur = nums[i]
            prev = nums[i - 1]
            prev2 = nums[i - 2]
            d_cur = cur - prev

            # 1. 0-edit run ending at i
            dp0 = prev_dp0 + 1 if d_cur == prev_d0 else 2

            # 2. Replace nums[i] itself to continue prev_dp0
            dp1_tail = prev_dp0 + 1

            # 3. Edit <= i - 2; both prev and cur unmodified (forced step = d_cur)
            dp1_unmod = 3
            if d_cur == prev_d0 and prev_dp1_unmod + 1 > dp1_unmod:
                dp1_unmod = prev_dp1_unmod + 1
            if prev_dp1_ed_valid and d_cur == prev_dp1_ed_step and prev_dp1_ed_len + 1 > dp1_unmod:
                dp1_unmod = prev_dp1_ed_len + 1

            # 4. Edit at nums[i - 1], bridging prev2 and cur
            bridge = cur - prev2
            if (bridge & 1) == 0:
                dp1_ed_valid = True
                dp1_ed_step = bridge // 2
                dp1_ed_len = prev2_dp0 + 2 if (prev2_dp0 >= 2 and dp1_ed_step == prev2_d0) else 3
            else:
                dp1_ed_valid = False
                dp1_ed_len = 0
                dp1_ed_step = 0

            if dp0 > ans:
                ans = dp0
            if dp1_tail > ans:
                ans = dp1_tail
            if dp1_unmod > ans:
                ans = dp1_unmod
            if dp1_ed_valid and dp1_ed_len > ans:
                ans = dp1_ed_len

            prev2_dp0 = prev_dp0
            prev2_d0 = prev_d0
            prev_dp0 = dp0
            prev_d0 = d_cur
            prev_dp1_unmod = dp1_unmod
            prev_dp1_ed_valid = dp1_ed_valid
            prev_dp1_ed_len = dp1_ed_len
            prev_dp1_ed_step = dp1_ed_step

        return ans
```

---

### C

```c
int longestArithmetic(int* nums, int numsSize) {
    // Any array of size <= 3 can always be made arithmetic with <= 1 replacement
    if (numsSize <= 3) {
        return numsSize;
    }

    int ans = 3;

    int prevDp0 = 2;
    long long prevD0 = (long long)nums[1] - nums[0];
    int prev2Dp0 = 1;
    long long prev2D0 = 0;

    int prevDp1Unmod = 2;
    int prevDp1EdValid = 0;
    int prevDp1EdLen = 0;
    long long prevDp1EdStep = 0;

    for (int i = 2; i < numsSize; i++) {
        long long dCur = (long long)nums[i] - nums[i - 1];

        // 1. 0-edit arithmetic run ending at i
        int dp0 = (dCur == prevD0) ? (prevDp0 + 1) : 2;

        // 2. Replace nums[i] itself to continue prevDp0
        int dp1Tail = prevDp0 + 1;

        // 3. Edit <= i - 2; nums[i - 1] and nums[i] both unmodified
        int dp1Unmod = 3;
        if (dCur == prevD0 && prevDp1Unmod + 1 > dp1Unmod) {
            dp1Unmod = prevDp1Unmod + 1;
        }
        if (prevDp1EdValid && dCur == prevDp1EdStep && prevDp1EdLen + 1 > dp1Unmod) {
            dp1Unmod = prevDp1EdLen + 1;
        }

        // 4. Edit at nums[i - 1], bridging nums[i - 2] and nums[i]
        long long bridge = (long long)nums[i] - nums[i - 2];
        int dp1EdValid = 0;
        int dp1EdLen = 0;
        long long dp1EdStep = 0;
        if ((bridge & 1LL) == 0) {
            dp1EdValid = 1;
            dp1EdStep = bridge / 2;
            dp1EdLen = (prev2Dp0 >= 2 && dp1EdStep == prev2D0) ? (prev2Dp0 + 2) : 3;
        }

        if (dp0 > ans) ans = dp0;
        if (dp1Tail > ans) ans = dp1Tail;
        if (dp1Unmod > ans) ans = dp1Unmod;
        if (dp1EdValid && dp1EdLen > ans) ans = dp1EdLen;

        prev2Dp0 = prevDp0;
        prev2D0 = prevD0;
        prevDp0 = dp0;
        prevD0 = dCur;
        prevDp1Unmod = dp1Unmod;
        prevDp1EdValid = dp1EdValid;
        prevDp1EdLen = dp1EdLen;
        prevDp1EdStep = dp1EdStep;
    }

    return ans;
}
```

---

### C++ (C++17)

```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int longestArithmetic(std::vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        // Any array of length <= 3 can always form a full arithmetic sequence in <= 1 edit
        if (n <= 3) {
            return n;
        }

        int ans = 3;

        int prevDp0 = 2;
        long long prevD0 = static_cast<long long>(nums[1]) - nums[0];
        int prev2Dp0 = 1;
        long long prev2D0 = 0;

        int prevDp1Unmod = 2;
        bool prevDp1EdValid = false;
        int prevDp1EdLen = 0;
        long long prevDp1EdStep = 0;

        for (int i = 2; i < n; ++i) {
            long long dCur = static_cast<long long>(nums[i]) - nums[i - 1];

            // 1. 0-edit arithmetic subarray ending at i
            int dp0 = (dCur == prevD0) ? prevDp0 + 1 : 2;

            // 2. Replace nums[i] itself to continue prevDp0
            int dp1Tail = prevDp0 + 1;

            // 3. Edit <= i - 2; both nums[i - 1] and nums[i] unmodified
            int dp1Unmod = 3;
            if (dCur == prevD0) {
                dp1Unmod = std::max(dp1Unmod, prevDp1Unmod + 1);
            }
            if (prevDp1EdValid && dCur == prevDp1EdStep) {
                dp1Unmod = std::max(dp1Unmod, prevDp1EdLen + 1);
            }

            // 4. Edit at nums[i - 1], bridging nums[i - 2] and nums[i]
            long long bridge = static_cast<long long>(nums[i]) - nums[i - 2];
            bool dp1EdValid = false;
            int dp1EdLen = 0;
            long long dp1EdStep = 0;
            if ((bridge & 1LL) == 0) {
                dp1EdValid = true;
                dp1EdStep = bridge / 2;
                dp1EdLen = (prev2Dp0 >= 2 && dp1EdStep == prev2D0) ? prev2Dp0 + 2 : 3;
            }

            ans = std::max({ans, dp0, dp1Tail, dp1Unmod, dp1EdLen});

            prev2Dp0 = prevDp0;
            prev2D0 = prevD0;
            prevDp0 = dp0;
            prevD0 = dCur;
            prevDp1Unmod = dp1Unmod;
            prevDp1EdValid = dp1EdValid;
            prevDp1EdLen = dp1EdLen;
            prevDp1EdStep = dp1EdStep;
        }

        return ans;
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int LongestArithmetic(int[] nums) {
        int n = nums.Length;
        // Any array of size <= 3 can always become arithmetic with <= 1 replacement
        if (n <= 3) {
            return n;
        }

        int ans = 3;

        int prevDp0 = 2;
        long prevD0 = (long)nums[1] - nums[0];
        int prev2Dp0 = 1;
        long prev2D0 = 0L;

        int prevDp1Unmod = 2;
        bool prevDp1EdValid = false;
        int prevDp1EdLen = 0;
        long prevDp1EdStep = 0L;

        for (int i = 2; i < n; i++) {
            long dCur = (long)nums[i] - nums[i - 1];

            // 1. 0-edit arithmetic run ending at i
            int dp0 = (dCur == prevD0) ? prevDp0 + 1 : 2;

            // 2. Replace nums[i] itself to continue prevDp0
            int dp1Tail = prevDp0 + 1;

            // 3. Edit <= i - 2; both nums[i - 1] and nums[i] stay unmodified
            int dp1Unmod = 3;
            if (dCur == prevD0 && prevDp1Unmod + 1 > dp1Unmod) {
                dp1Unmod = prevDp1Unmod + 1;
            }
            if (prevDp1EdValid && dCur == prevDp1EdStep && prevDp1EdLen + 1 > dp1Unmod) {
                dp1Unmod = prevDp1EdLen + 1;
            }

            // 4. Edit at nums[i - 1], bridging nums[i - 2] and nums[i]
            long bridge = (long)nums[i] - nums[i - 2];
            bool dp1EdValid = false;
            int dp1EdLen = 0;
            long dp1EdStep = 0L;
            if ((bridge & 1L) == 0L) {
                dp1EdValid = true;
                dp1EdStep = bridge / 2L;
                dp1EdLen = (prev2Dp0 >= 2 && dp1EdStep == prev2D0) ? prev2Dp0 + 2 : 3;
            }

            ans = Math.Max(ans, Math.Max(dp0, Math.Max(dp1Tail, Math.Max(dp1Unmod, dp1EdLen))));

            prev2Dp0 = prevDp0;
            prev2D0 = prevD0;
            prevDp0 = dp0;
            prevD0 = dCur;
            prevDp1Unmod = dp1Unmod;
            prevDp1EdValid = dp1EdValid;
            prevDp1EdLen = dp1EdLen;
            prevDp1EdStep = dp1EdStep;
        }

        return ans;
    }
}
```

---

### JavaScript (Node.js)

```javascript
/**
 * @param {number[]} nums
 * @return {number}
 */
var longestArithmetic = function(nums) {
    const n = nums.length;
    // Any array of length <= 3 can always become arithmetic in <= 1 replacement
    if (n <= 3) return n;

    let ans = 3;

    let prevDp0 = 2;
    let prevD0 = nums[1] - nums[0];
    let prev2Dp0 = 1;
    let prev2D0 = 0;

    let prevDp1Unmod = 2;
    let prevDp1EdValid = false;
    let prevDp1EdLen = 0;
    let prevDp1EdStep = 0;

    for (let i = 2; i < n; i++) {
        const dCur = nums[i] - nums[i - 1];

        // 1. 0-edit arithmetic run ending at i
        const dp0 = (dCur === prevD0) ? prevDp0 + 1 : 2;

        // 2. Replace nums[i] itself to continue prevDp0
        const dp1Tail = prevDp0 + 1;

        // 3. Edit <= i - 2; both nums[i - 1] and nums[i] stay unmodified
        let dp1Unmod = 3;
        if (dCur === prevD0 && prevDp1Unmod + 1 > dp1Unmod) {
            dp1Unmod = prevDp1Unmod + 1;
        }
        if (prevDp1EdValid && dCur === prevDp1EdStep && prevDp1EdLen + 1 > dp1Unmod) {
            dp1Unmod = prevDp1EdLen + 1;
        }

        // 4. Edit at nums[i - 1], bridging nums[i - 2] and nums[i]
        const bridge = nums[i] - nums[i - 2];
        let dp1EdValid = false;
        let dp1EdLen = 0;
        let dp1EdStep = 0;
        if ((bridge & 1) === 0) {
            dp1EdValid = true;
            dp1EdStep = bridge / 2;
            dp1EdLen = (prev2Dp0 >= 2 && dp1EdStep === prev2D0) ? prev2Dp0 + 2 : 3;
        }

        if (dp0 > ans) ans = dp0;
        if (dp1Tail > ans) ans = dp1Tail;
        if (dp1Unmod > ans) ans = dp1Unmod;
        if (dp1EdValid && dp1EdLen > ans) ans = dp1EdLen;

        prev2Dp0 = prevDp0;
        prev2D0 = prevD0;
        prevDp0 = dp0;
        prevD0 = dCur;
        prevDp1Unmod = dp1Unmod;
        prevDp1EdValid = dp1EdValid;
        prevDp1EdLen = dp1EdLen;
        prevDp1EdStep = dp1EdStep;
    }

    return ans;
};
```

---

### TypeScript

```typescript
function longestArithmetic(nums: number[]): number {
    const n = nums.length;
    // Any array of length <= 3 can always become arithmetic in <= 1 replacement
    if (n <= 3) return n;

    let ans = 3;

    let prevDp0 = 2;
    let prevD0 = nums[1] - nums[0];
    let prev2Dp0 = 1;
    let prev2D0 = 0;

    let prevDp1Unmod = 2;
    let prevDp1EdValid = false;
    let prevDp1EdLen = 0;
    let prevDp1EdStep = 0;

    for (let i = 2; i < n; i++) {
        const dCur = nums[i] - nums[i - 1];

        // 1. 0-edit arithmetic run ending at i
        const dp0 = dCur === prevD0 ? prevDp0 + 1 : 2;

        // 2. Replace nums[i] itself to continue prevDp0
        const dp1Tail = prevDp0 + 1;

        // 3. Edit <= i - 2; both nums[i - 1] and nums[i] stay unmodified
        let dp1Unmod = 3;
        if (dCur === prevD0 && prevDp1Unmod + 1 > dp1Unmod) {
            dp1Unmod = prevDp1Unmod + 1;
        }
        if (prevDp1EdValid && dCur === prevDp1EdStep && prevDp1EdLen + 1 > dp1Unmod) {
            dp1Unmod = prevDp1EdLen + 1;
        }

        // 4. Edit at nums[i - 1], bridging nums[i - 2] and nums[i]
        const bridge = nums[i] - nums[i - 2];
        let dp1EdValid = false;
        let dp1EdLen = 0;
        let dp1EdStep = 0;
        if ((bridge & 1) === 0) {
            dp1EdValid = true;
            dp1EdStep = bridge / 2;
            dp1EdLen = prev2Dp0 >= 2 && dp1EdStep === prev2D0 ? prev2Dp0 + 2 : 3;
        }

        if (dp0 > ans) ans = dp0;
        if (dp1Tail > ans) ans = dp1Tail;
        if (dp1Unmod > ans) ans = dp1Unmod;
        if (dp1EdValid && dp1EdLen > ans) ans = dp1EdLen;

        prev2Dp0 = prevDp0;
        prev2D0 = prevD0;
        prevDp0 = dp0;
        prevD0 = dCur;
        prevDp1Unmod = dp1Unmod;
        prevDp1EdValid = dp1EdValid;
        prevDp1EdLen = dp1EdLen;
        prevDp1EdStep = dp1EdStep;
    }

    return ans;
}
```

---

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Passes | Mutates Input? |
| :--- | :--- | :--- | :---: | :---: |
| **Brute Force** | $\mathcal{O}(N^3)$ | $\mathcal{O}(1)$ | $N^2$ | No |
| **Prefix + Suffix DP** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | $4$ | No |
| **Rolling State-Machine DP (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(1)$** | **$1$** | **No** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Input Example | Expected | Why Pitfalls Happen Here |
| :--- | :--- | :---: | :--- |
| **Odd bridge gap** | `[1, 2, 4, 8]` | `3` | `4 - 1 = 3` is odd — changing `2` cannot connect `1` and `4` using an integer! Always check `(bridge & 1) == 0`. |
| **Negative bridge gap** | `[9, 7, 5, 10, 1]` | `5` | Using `bridge % 2 == 1` misses negative odd numbers (`-3 % 2 == -1`); always test `bridge % 2 == 0` or `(bridge & 1) == 0`. |
| **Two competing steps at `i`** | `[1, 4, 5, 7]` | `4` | Both `[3, 4, 5]` (step `1`) and `[1, 3, 5]` (step `2`) end at `5`; keeping `dp1Unmod` and `dp1Ed` separate preserves step `2` for `7`! |
| **Edit at index `0` or `N - 1`** | `[100, 2, 4, 6, 8]` | `5` | Handled naturally by `dp1Unmod` (base `3` starting at `i=2`, extending `prevDp1Unmod+1`) and `dp1Tail = prevDp0 + 1`. |
| **Constant array** | `[5, 5, 5, 5]` | `4` | Zero common difference `step = 0` is completely valid. |

---

## 11. Testing Matrix

| Case # | Input Array | Best Replacement | Resulting Subarray | Expected Output |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `[9, 7, 5, 10, 1]` | `nums[3]: 10 -> 3` | `[9, 7, 5, 3, 1]` | `5` |
| 2 | `[1, 2, 6, 7]` | `nums[0]: 1 -> -2` | `[-2, 2, 6]` | `3` |
| 3 | `[1, 2, 4, 8]` | `nums[2]: 4 -> 3` | `[1, 2, 3]` | `3` |
| 4 | `[1, 4, 5, 7]` | `nums[1]: 4 -> 3` | `[1, 3, 5, 7]` | `4` |
| 5 | `[5, 5, 5, 5]` | None needed | `[5, 5, 5, 5]` | `4` |
| 6 | `[100, 2, 4, 6, 8]` | `nums[0]: 100 -> 0` | `[0, 2, 4, 6, 8]` | `5` |
| 7 | `[2, 4, 6, 8, 100]` | `nums[4]: 100 -> 10` | `[2, 4, 6, 8, 10]` | `5` |
| 8 | `[1, 3, 99, 7, 9, 11]` | `nums[2]: 99 -> 5` | `[1, 3, 5, 7, 9, 11]` | `6` |

---

## 12. Key Takeaways

1. **Integer Midpoint Constraint:** Replacing `nums[i]` to join `nums[i - 1]` and `nums[i + 1]` is valid **if and only if** `nums[i + 1] - nums[i - 1]` is **even**.
2. **Track "Edit at $i-1$" Separately from "Edit $\le i-2$":** Once two adjacent elements are unmodified, the arithmetic step is locked to `nums[i] - nums[i - 1]`. Separating `dp1Ed` from `dp1Unmod` captures every valid arithmetic sequence in a single $\mathcal{O}(1)$-space pass!
3. **Always Verify Parity on Negative Differences:** Use `(bridge & 1) == 0` (or `bridge % 2 == 0`), never `bridge % 2 == 1`.
