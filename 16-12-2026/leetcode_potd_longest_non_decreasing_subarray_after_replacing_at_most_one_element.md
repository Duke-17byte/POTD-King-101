# Longest Non-Decreasing Subarray After Replacing at Most One Element (LeetCode 3738)

> **Date:** 16-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Longest Non-Decreasing Subarray After Replacing at Most One Element](https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/description/?envType=daily-question&envId=2026-12-16)  
> **Topics:** `Array` · `Dynamic Programming` · `State Machine` · `Prefix & Suffix DP`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

You are given an integer array `nums`.

You are allowed to **replace at most one element** in `nums` with **any** integer value of your choice (positive, negative, or zero).

Return the length of the **longest non-decreasing subarray** that can be obtained after performing at most one replacement.

### Key Definitions

1. **Subarray:** A contiguous, non-empty slice `nums[l..r]` (cannot skip elements).
2. **Non-Decreasing:** Every adjacent pair inside the subarray satisfies `a <= b` (equal consecutive values are valid).
3. **Unrestricted Replacement Value:** You may replace the chosen element with *any* integer—not just values from `nums`. For instance, `[5, 1]` becomes `[1, 1]` (or `[5, 5]`), so **any array of length $N \ge 2$ always has an answer of at least $2$**.

---

## 2. Examples & Visual Walkthroughs

### Example 1

**Input:** `nums = [1, 2, 3, 1, 2]`  
**Output:** `4`

```text
Original :  [ 1,  2,  3,  1,  2 ]
                         ^
                 drop happens here (3 -> 1)

Option A: Replace index 3 (1 -> 3)
Modified :  [ 1,  2,  3,  3,  2 ]
             |<--------->|   length = 4   (Best!)

Option B: Replace index 2 (3 -> 1)
Modified :  [ 1,  2,  1,  1,  2 ]
                     |<----->|   length = 3
```

Replacing the `1` at index `3` with `3` yields `[1, 2, 3, 3]`, a contiguous non-decreasing subarray of length **4**.

---

### Example 2

**Input:** `nums = [2, 2, 2, 2, 2]`  
**Output:** `5`

All elements are already non-decreasing ($2 \le 2 \le 2 \le 2 \le 2$). With **0 replacements**, the entire array of length **5** is valid.

---

### Example 3 (Why "Repair Previous" vs. "Replace Current" Both Matter)

**Input:** `nums = [10, 20, 5, 15, 30]`  
**Output:** `4`

```text
Original :  [ 10,  20,   5,  15,  30 ]
                   ^     ^
             broken edge (20 > 5)

Choice 1 — Replace index 2 (5 -> 20) so it follows 20:
Modified :  [ 10,  20,  20,  15,  30 ]
             |<---------->|   length = 3   (stuck because 20 > 15!)

Choice 2 — Replace index 1 (20 -> 5) so 10..20 is skipped and 5..15..30 connects:
Modified :  [ 10,   5,   5,  15,  30 ]
                   |<------------->|   length = 4   (Best!)
```

Notice the subtle trap:
- You **cannot** bridge `10` (`idx 0`) across `20` to `5` (`idx 2`) because `10 > 5`.
- However, replacing `20` with `5` creates `[5, 5, 15, 30]` starting at index `1` — length **4**!
- Meanwhile, replacing `5` (`idx 2`) with `20` extends `[10, 20]` to `[10, 20, 20]` (length **3**), which then **breaks** at `15` because `20 > 15`.

This is exactly why tracking *both* ways to use your 1 replacement is essential.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array Length ($N$) | $1 \le N \le 10^5$ | $\mathcal{O}(N^2)$ ($\approx 10^{10}$ ops) will **TLE**. We need $\mathcal{O}(N)$ Time. |
| Element Values | $-10^9 \le \text{nums}[i] \le 10^9$ | Values are large and can be negative, so avoid fixed value-range counting arrays. We only compare (`>=`), so **no integer overflow** occurs! |
| Extra Memory | Target $\mathcal{O}(1)$ | A rolling 4-variable state machine beats $\mathcal{O}(N)$ prefix/suffix arrays in cache locality and memory. |

---

## 4. Visual Architecture & Key Insights

To achieve $\mathcal{O}(N)$ time and $\mathcal{O}(1)$ space in a single left-to-right pass, think carefully about **what the optimal non-decreasing subarray ending at index $i$ can look like** once at most one replacement has been spent.

At index $i$, every valid non-decreasing subarray ending at $i$ falls into one of **three exact categories**:

```text
Category 1: dp0         -> 0 replacements used; nums[i] kept as-is.
Category 2: dp1Rep      -> 1 replacement used RIGHT NOW ON nums[i] itself!
Category 3: dp1Keep     -> 1 replacement used STRICTLY BEFORE i; nums[i] kept as-is.
```

### Why Separate `dp1Rep` and `dp1Keep`?

Because **their ending values differ**!
- If a subarray ends by **replacing `nums[i]`** (`dp1Rep`), its actual ending value is `nums[i-1]` (we set `nums[i] = nums[i-1]` so it is as small as possible while remaining $\ge \text{nums}[i-1]$). That value is NOT `nums[i]`!
- If a subarray ends by **keeping `nums[i]` unchanged** (`dp1Keep`), its ending value is genuinely `nums[i]`, so when step $i+1$ checks `nums[i+1] >= nums[i]`, it can safely extend `dp1Keep`!

Wait — what happens on the *next* step when `dp1Rep` was used at index $i-1$? That corresponds to **having replaced `nums[i-1]`** and **keeping `nums[i]`**!
Let's check when you can replace `nums[i-1]` and still keep `nums[i]`:

1. **Case A (Bridge `nums[i-2]` to `nums[i]`):**  
   If $i \ge 2$ and `nums[i-2] <= nums[i]`, we can replace `nums[i-1]` with any value $x \in [\text{nums}[i-2], \text{nums}[i]]$, seamlessly connecting the unbroken 0-replacement run ending at $i-2$ (`dp0Prev2`) through `[i-1]` to `[i]`!
   $$\text{length} = \text{dp0Prev2} + 2$$
2. **Case B (Start fresh with `nums[i-1]` replaced):**  
   Even if $i = 1$ OR `nums[i-2] > nums[i]`, we can always start a brand-new 2-element subarray `[i-1, i]` by setting `nums[i-1] = nums[i]`.
   $$\text{length} = 2$$

Putting all transitions together at index $i \ge 1$:

```text
+-----------------------------------------------------------------------------+
|  Transition Rules at index i  (cur = nums[i], prev = nums[i-1])             |
+-----------------------------------------------------------------------------+
|  1. newDp0 (0 replacements, keep cur):                                      |
|       cur >= prev ? dp0 + 1 : 1                                             |
|                                                                             |
|  2. newDp1Rep (replace cur -> prev):                                        |
|       dp0 + 1                                                               |
|     (cannot continue from dp1Keep/dp1Rep because we only get 1 replacement!) |
|                                                                             |
|  3. newDp1Keep (1 replacement earlier, keep cur):                           |
|       best of:                                                              |
|         (a) 2                                    [replace prev -> cur]      |
|         (b) dp1Keep + 1     (if cur >= prev)     [extend earlier repair]    |
|         (c) dp0Prev2 + 2    (if i>=2 & cur >= nums[i-2]) [bridge over prev] |
+-----------------------------------------------------------------------------+
```

Notice how **clean and airtight** this is:
- `dp1Rep` is purely `dp0 + 1` at index $i$, so we don't even need to carry `dp1Rep` forward into $i+1$! Why? Because any sequence that kept `nums[i+1]` after replacing `nums[i]` at step $i$ is *automatically computed* as `(c)` (`dp0Prev2 + 2`) or `(a)` (`2`) at step $i+1$!
- We only need **4 scalar integers**: `dp0Prev2`, `dp0`, `dp1Keep`, and `ans`!

---

## 5. Flowchart of Optimal Algorithm

```mermaid
flowchart TD
    A["Start: n = nums.length"] --> B{"n <= 2?"}
    B -- Yes --> C["Return n (at most 1 edit always fixes <= 2 elements)"]
    B -- No --> D["Init: dp0Prev2 = 0, dp0 = 1, dp1Keep = 1, ans = 1"]
    D --> E["Loop i from 1 to n - 1"]
    E --> F{"cur = nums[i] >= nums[i-1]?"}
    F -- Yes --> G["newDp0 = dp0 + 1<br/>newDp1Keep = dp1Keep + 1"]
    F -- No --> H["newDp0 = 1<br/>newDp1Keep = 2"]
    G --> I["newDp1Rep = dp0 + 1"]
    H --> I
    I --> J{"i >= 2 AND cur >= nums[i-2]?"}
    J -- Yes --> K["newDp1Keep = max(newDp1Keep, dp0Prev2 + 2)"]
    J -- No --> L["Keep newDp1Keep"]
    K --> M["ans = max(ans, newDp0, newDp1Rep, newDp1Keep)"]
    L --> M
    M --> N["Shift state: dp0Prev2 = dp0, dp0 = newDp0, dp1Keep = newDp1Keep"]
    N --> O{"More elements?"}
    O -- Yes --> E
    O -- No --> P["Return ans"]
```

---

## 6. Step-by-Step Simulation Table

Let's trace **`nums = [1, 2, 10, 3, 4]`** (Answer: **`5`**, by replacing `10` with `2` or `3`):

- Initial before loop: `dp0Prev2 = 0`, `dp0 = 1`, `dp1Keep = 1`, `ans = 1`.

| `i` | `cur` | `prev` | `dp0Prev2` | `dp0` | `dp1Keep` | `newDp0` | `newDp1Rep` | `newDp1Keep` Breakdown | `newDp1Keep` | `ans` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| `1` | `2` | `1` | `0` | `1` | `1` | `1 + 1 = 2` | `1 + 1 = 2` | `max(2, 1+1=2)` | `2` | **`2`** |
| `2` | `10` | `2` | `1` | `2` | `2` | `2 + 1 = 3` | `2 + 1 = 3` | `max(2, 2+1=3, 1+2=3)` | `3` | **`3`** |
| `3` | `3` | `10` | `2` | `3` | `3` | `1` *(drop!)* | `3 + 1 = 4` | `max(2, bridge 3>=2: 2+2=4)` | **`4`** | **`4`** |
| `4` | `4` | `3` | `3` | `1` | `4` | `1 + 1 = 2` | `1 + 1 = 2` | `max(2, extend 4>=3: 4+1=5)` | **`5`** | **`5`** |

Look at indices `3` and `4`:
- At `i = 3` (`cur = 3 < prev = 10`):
  - `newDp1Rep = 4` represents replacing `3 -> 10` (`[1, 2, 10, 10]`).
  - `newDp1Keep = 4` represents keeping `3` and bridging over `10` (`3 >= nums[1] = 2`, so `[1, 2, (2..3), 3]`).
- At `i = 4` (`cur = 4 >= prev = 3`):
  - Extending `newDp1Keep` gives `4 + 1 = 5`, matching `[1, 2, 3, 3, 4]`!

---

## 7. From Naive to Pro: Algorithm Progression

### Approach 1: Brute Force (Naive)

Try every index $r$ to replace with an ideal bridging value (or replace with its neighbor), and for each modified array, scan the longest non-decreasing subarray. Or even simpler: for every subarray `[l..r]`, check whether it contains at most 1 element whose removal/replacement restores non-decreasing order.

```text
ALGORITHM BruteForce(nums):
    n = length(nums)
    IF n <= 2: RETURN n
    ans = 2

    FOR i FROM 0 TO n - 1:
        // Replace nums[i] with its left neighbor (if i > 0) or right neighbor (if i < n - 1)
        FOR candidate IN { (i > 0 ? nums[i-1] : nums[i+1]), (i < n-1 ? nums[i+1] : nums[i-1]) }:
            old = nums[i]
            nums[i] = candidate
            cur = 1
            FOR j FROM 1 TO n - 1:
                IF nums[j] >= nums[j - 1]:
                    cur = cur + 1
                ELSE:
                    cur = 1
                ans = MAX(ans, cur)
            nums[i] = old

    RETURN ans
```
- **Why it works:** Replacing `nums[i]` optimally to either connect left (`nums[i-1]`) or match right (`nums[i+1]`) always covers the maximum possible contiguous run involving `i`.
- **Why it is too slow:** Trying $N$ indices and scanning $N$ elements each time takes $\mathcal{O}(N^2)$ operations ($\sim 10^{10}$ for $N = 10^5$), exceeding time limits.

---

### Approach 2: Prefix + Suffix Split-and-Bridge DP (Better)

Precompute two arrays of size $N$:
- `left[i]` = length of the longest 0-replacement non-decreasing subarray **ending** at `i`.
- `right[i]` = length of the longest 0-replacement non-decreasing subarray **starting** at `i`.

Then for each candidate position `i` to replace:
1. Attach to left side only (`left[i-1] + 1`).
2. Attach to right side only (`1 + right[i+1]`).
3. Bridge both sides if `nums[i-1] <= nums[i+1]` (`left[i-1] + 1 + right[i+1]`).

```text
ALGORITHM PrefixSuffixDP(nums):
    n = length(nums)
    IF n <= 2: RETURN n

    left  = array of size n filled with 1
    right = array of size n filled with 1
    ans = 1

    FOR i FROM 1 TO n - 1:
        IF nums[i] >= nums[i - 1]:
            left[i] = left[i - 1] + 1
        ans = MAX(ans, left[i])

    FOR i FROM n - 2 DOWNTO 0:
        IF nums[i] <= nums[i + 1]:
            right[i] = right[i + 1] + 1

    FOR i FROM 0 TO n - 1:
        IF i > 0:
            ans = MAX(ans, left[i - 1] + 1)
        IF i + 1 < n:
            ans = MAX(ans, 1 + right[i + 1])
        IF i > 0 AND i + 1 < n AND nums[i - 1] <= nums[i + 1]:
            ans = MAX(ans, left[i - 1] + 1 + right[i + 1])

    RETURN ans
```
- **Pros:** Very intuitive "split left + replace middle + stitch right" geometry; runs in $\mathcal{O}(N)$ time.
- **Cons:** Makes 3 full passes over memory and allocates two $\mathcal{O}(N)$ arrays (`left` and `right`).

---

### Approach 3: Single-Pass Rolling State-Machine DP (Pro — Optimal)

Eliminate all auxiliary arrays by keeping only 3 rolling DP values (`dp0Prev2`, `dp0`, `dp1Keep`) and `ans` in CPU registers during a single left-to-right pass!

```text
ALGORITHM LongestSubarrayPro(nums):
    n = length(nums)
    IF n <= 2: RETURN n

    dp0Prev2 = 0     // unbroken run ending at i - 2
    dp0      = 1     // unbroken run ending at i - 1
    dp1Keep  = 1     // <= 1-edit run ending at i - 1 (keeping nums[i-1])
    ans      = 1

    FOR i FROM 1 TO n - 1:
        cur  = nums[i]
        prev = nums[i - 1]

        newDp0    = (cur >= prev) ? (dp0 + 1) : 1
        newDp1Rep = dp0 + 1

        newDp1Keep = 2
        IF cur >= prev:
            newDp1Keep = MAX(newDp1Keep, dp1Keep + 1)
        IF i >= 2 AND cur >= nums[i - 2]:
            newDp1Keep = MAX(newDp1Keep, dp0Prev2 + 2)

        ans = MAX(ans, newDp0, newDp1Rep, newDp1Keep)

        dp0Prev2 = dp0
        dp0      = newDp0
        dp1Keep  = newDp1Keep

    RETURN ans
```
- **Why it is Pro-grade:** $\mathcal{O}(N)$ time, strictly **$\mathcal{O}(1)$ auxiliary space**, **1 pass**, zero heap allocations, and does not mutate the input array.

---

## 8. Best Optimized Implementations

### Java (Java 21)

```java
class Solution {
    public int longestSubarray(int[] nums) {
        int n = nums.length;
        // Any array of length 1 or 2 can be made fully non-decreasing in <= 1 replacement.
        if (n <= 2) {
            return n;
        }

        int dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
        int dp0 = 1;      // Longest 0-edit subarray ending at i - 1
        int dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
        int ans = 1;

        for (int i = 1; i < n; i++) {
            int cur = nums[i];
            int prev = nums[i - 1];

            // 1. Keep cur with 0 replacements so far.
            int newDp0 = (cur >= prev) ? dp0 + 1 : 1;

            // 2. Replace cur with prev, extending the 0-edit run ending at i - 1.
            int newDp1Rep = dp0 + 1;

            // 3. Keep cur with 1 replacement made strictly before i:
            //    Baseline 2 comes from replacing prev with cur: [cur, cur].
            int newDp1Keep = 2;
            if (cur >= prev && dp1Keep + 1 > newDp1Keep) {
                newDp1Keep = dp1Keep + 1;
            }
            if (i >= 2 && cur >= nums[i - 2] && dp0Prev2 + 2 > newDp1Keep) {
                newDp1Keep = dp0Prev2 + 2;
            }

            if (newDp0 > ans) ans = newDp0;
            if (newDp1Rep > ans) ans = newDp1Rep;
            if (newDp1Keep > ans) ans = newDp1Keep;

            dp0Prev2 = dp0;
            dp0 = newDp0;
            dp1Keep = newDp1Keep;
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
    def longestSubarray(self, nums: List[int]) -> int:
        n = len(nums)
        # Any array of length <= 2 can be fixed with at most one replacement.
        if n <= 2:
            return n

        dp0_prev2 = 0  # Longest 0-edit subarray ending at i - 2
        dp0 = 1        # Longest 0-edit subarray ending at i - 1
        dp1_keep = 1   # Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
        ans = 1

        for i in range(1, n):
            cur = nums[i]
            prev = nums[i - 1]

            # 1. Keep cur with 0 edits.
            new_dp0 = dp0 + 1 if cur >= prev else 1

            # 2. Replace cur with prev, extending 0-edit run ending at i - 1.
            new_dp1_rep = dp0 + 1

            # 3. Keep cur with 1 earlier edit (baseline 2 by setting nums[i-1] = cur).
            new_dp1_keep = 2
            if cur >= prev and dp1_keep + 1 > new_dp1_keep:
                new_dp1_keep = dp1_keep + 1
            if i >= 2 and cur >= nums[i - 2] and dp0_prev2 + 2 > new_dp1_keep:
                new_dp1_keep = dp0_prev2 + 2

            if new_dp0 > ans:
                ans = new_dp0
            if new_dp1_rep > ans:
                ans = new_dp1_rep
            if new_dp1_keep > ans:
                ans = new_dp1_keep

            dp0_prev2 = dp0
            dp0 = new_dp0
            dp1_keep = new_dp1_keep

        return ans
```

---

### C

```c
int longestSubarray(int* nums, int numsSize) {
    // Any array of length <= 2 can be made non-decreasing with at most 1 edit.
    if (numsSize <= 2) {
        return numsSize;
    }

    int dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
    int dp0 = 1;      // Longest 0-edit subarray ending at i - 1
    int dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
    int ans = 1;

    for (int i = 1; i < numsSize; i++) {
        int cur = nums[i];
        int prev = nums[i - 1];

        // 1. Keep cur with 0 replacements.
        int newDp0 = (cur >= prev) ? (dp0 + 1) : 1;

        // 2. Replace cur with prev.
        int newDp1Rep = dp0 + 1;

        // 3. Keep cur with 1 earlier replacement (replacing prev -> cur always gives >= 2).
        int newDp1Keep = 2;
        if (cur >= prev && dp1Keep + 1 > newDp1Keep) {
            newDp1Keep = dp1Keep + 1;
        }
        if (i >= 2 && cur >= nums[i - 2] && dp0Prev2 + 2 > newDp1Keep) {
            newDp1Keep = dp0Prev2 + 2;
        }

        if (newDp0 > ans) ans = newDp0;
        if (newDp1Rep > ans) ans = newDp1Rep;
        if (newDp1Keep > ans) ans = newDp1Keep;

        dp0Prev2 = dp0;
        dp0 = newDp0;
        dp1Keep = newDp1Keep;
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
    int longestSubarray(std::vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        // Arrays of size 0, 1, or 2 always become fully valid in <= 1 replacement.
        if (n <= 2) {
            return n;
        }

        int dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
        int dp0 = 1;      // Longest 0-edit subarray ending at i - 1
        int dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
        int ans = 1;

        for (int i = 1; i < n; ++i) {
            int cur = nums[i];
            int prev = nums[i - 1];

            // 1. Keep cur with 0 replacements.
            int newDp0 = (cur >= prev) ? dp0 + 1 : 1;

            // 2. Replace cur with prev.
            int newDp1Rep = dp0 + 1;

            // 3. Keep cur with 1 replacement earlier.
            int newDp1Keep = 2;
            if (cur >= prev) {
                newDp1Keep = std::max(newDp1Keep, dp1Keep + 1);
            }
            if (i >= 2 && cur >= nums[i - 2]) {
                newDp1Keep = std::max(newDp1Keep, dp0Prev2 + 2);
            }

            ans = std::max({ans, newDp0, newDp1Rep, newDp1Keep});

            dp0Prev2 = dp0;
            dp0 = newDp0;
            dp1Keep = newDp1Keep;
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
    public int LongestSubarray(int[] nums) {
        int n = nums.Length;
        // Any array of length <= 2 can be made non-decreasing with at most 1 edit.
        if (n <= 2) {
            return n;
        }

        int dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
        int dp0 = 1;      // Longest 0-edit subarray ending at i - 1
        int dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
        int ans = 1;

        for (int i = 1; i < n; i++) {
            int cur = nums[i];
            int prev = nums[i - 1];

            // 1. Keep cur with 0 replacements.
            int newDp0 = (cur >= prev) ? dp0 + 1 : 1;

            // 2. Replace cur with prev.
            int newDp1Rep = dp0 + 1;

            // 3. Keep cur with 1 replacement earlier.
            int newDp1Keep = 2;
            if (cur >= prev && dp1Keep + 1 > newDp1Keep) {
                newDp1Keep = dp1Keep + 1;
            }
            if (i >= 2 && cur >= nums[i - 2] && dp0Prev2 + 2 > newDp1Keep) {
                newDp1Keep = dp0Prev2 + 2;
            }

            ans = Math.Max(ans, Math.Max(newDp0, Math.Max(newDp1Rep, newDp1Keep)));

            dp0Prev2 = dp0;
            dp0 = newDp0;
            dp1Keep = newDp1Keep;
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
var longestSubarray = function(nums) {
    const n = nums.length;
    // Arrays of length <= 2 can always be fixed in at most 1 replacement.
    if (n <= 2) return n;

    let dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
    let dp0 = 1;      // Longest 0-edit subarray ending at i - 1
    let dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
    let ans = 1;

    for (let i = 1; i < n; i++) {
        const cur = nums[i];
        const prev = nums[i - 1];

        // 1. Keep cur with 0 replacements.
        const newDp0 = (cur >= prev) ? dp0 + 1 : 1;

        // 2. Replace cur with prev.
        const newDp1Rep = dp0 + 1;

        // 3. Keep cur with 1 earlier replacement.
        let newDp1Keep = 2;
        if (cur >= prev && dp1Keep + 1 > newDp1Keep) {
            newDp1Keep = dp1Keep + 1;
        }
        if (i >= 2 && cur >= nums[i - 2] && dp0Prev2 + 2 > newDp1Keep) {
            newDp1Keep = dp0Prev2 + 2;
        }

        if (newDp0 > ans) ans = newDp0;
        if (newDp1Rep > ans) ans = newDp1Rep;
        if (newDp1Keep > ans) ans = newDp1Keep;

        dp0Prev2 = dp0;
        dp0 = newDp0;
        dp1Keep = newDp1Keep;
    }

    return ans;
};
```

---

### TypeScript

```typescript
function longestSubarray(nums: number[]): number {
    const n = nums.length;
    // Arrays of length <= 2 can always be fixed in at most 1 replacement.
    if (n <= 2) return n;

    let dp0Prev2 = 0; // Longest 0-edit subarray ending at i - 2
    let dp0 = 1;      // Longest 0-edit subarray ending at i - 1
    let dp1Keep = 1;  // Longest <=1-edit subarray ending at i - 1 keeping nums[i - 1]
    let ans = 1;

    for (let i = 1; i < n; i++) {
        const cur = nums[i];
        const prev = nums[i - 1];

        // 1. Keep cur with 0 replacements.
        const newDp0 = cur >= prev ? dp0 + 1 : 1;

        // 2. Replace cur with prev.
        const newDp1Rep = dp0 + 1;

        // 3. Keep cur with 1 earlier replacement.
        let newDp1Keep = 2;
        if (cur >= prev && dp1Keep + 1 > newDp1Keep) {
            newDp1Keep = dp1Keep + 1;
        }
        if (i >= 2 && cur >= nums[i - 2] && dp0Prev2 + 2 > newDp1Keep) {
            newDp1Keep = dp0Prev2 + 2;
        }

        if (newDp0 > ans) ans = newDp0;
        if (newDp1Rep > ans) ans = newDp1Rep;
        if (newDp1Keep > ans) ans = newDp1Keep;

        dp0Prev2 = dp0;
        dp0 = newDp0;
        dp1Keep = newDp1Keep;
    }

    return ans;
}
```

---

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Passes | Mutates Input? |
| :--- | :--- | :--- | :---: | :---: |
| **Brute Force (Try Edits)** | $\mathcal{O}(N^2)$ | $\mathcal{O}(1)$ | $N$ | Temporary |
| **Prefix + Suffix DP** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | $3$ | No |
| **Rolling State-Machine DP (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(1)$** | **$1$** | **No** |

- **Why Space is Strictly $\mathcal{O}(1)$:** Only 8 primitive integers (`n`, `dp0Prev2`, `dp0`, `dp1Keep`, `ans`, `i`, `cur`, `prev`, plus loop locals) are allocated on the stack regardless of whether $N = 1$ or $N = 10^5$.

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Input Example | Expected | Why Pitfalls Happen Here |
| :--- | :--- | :---: | :--- |
| **Single element** | `[42]` | `1` | Early return `if (n <= 2) return n` handles $N = 1$ cleanly. |
| **Two descending elements** | `[5, 1]` | `2` | Replace `5 -> 1` (or `1 -> 5`); any length-2 array has answer `2`. |
| **Strictly decreasing** | `[5, 4, 3, 2, 1]` | `2` | You can fix 1 dip (`[4, 4]`), never 2 dips; answer is `2`. |
| **All equal elements** | `[2, 2, 2, 2, 2]` | `5` | Equal neighbors satisfy `cur >= prev`; `newDp0` reaches `n`. |
| **Negative & extreme values** | `[-1000000000, 1000000000, -1000000000]` | `3` | Replace index `2` with `1000000000` (unrestricted replacement!). Never assume replacement must stay inside existing min/max. |
| **Valley vs. Peak anomaly** | `[10, 20, 5, 15, 30]` | `4` | Changing `5 -> 20` only reaches length 3 (`[10, 20, 20]`), whereas changing `20 -> 5` yields `[5, 5, 15, 30]` (length 4). `newDp1Keep = 2` baseline captures repairing `nums[i-1]` even when `nums[i] < nums[i-2]`. |

---

## 11. Testing Matrix

| Case # | Input Array | Best Replacement | Resulting Subarray | Expected Output |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `[1, 2, 3, 1, 2]` | `nums[3]: 1 -> 3` | `[1, 2, 3, 3]` | `4` |
| 2 | `[2, 2, 2, 2, 2]` | None needed | `[2, 2, 2, 2, 2]` | `5` |
| 3 | `[5, 4, 3, 2, 1]` | `nums[0]: 5 -> 4` | `[4, 4]` | `2` |
| 4 | `[1]` | None needed | `[1]` | `1` |
| 5 | `[5, 1]` | `nums[0]: 5 -> 1` | `[1, 1]` | `2` |
| 6 | `[10, 20, 5, 15, 30]` | `nums[1]: 20 -> 5` | `[5, 5, 15, 30]` | `4` |
| 7 | `[1, 2, 10, 3, 4]` | `nums[2]: 10 -> 2` | `[1, 2, 2, 3, 4]` | `5` |
| 8 | `[1, 2, 10, 1, 2]` | `nums[3]: 1 -> 10` | `[1, 2, 10, 10]` | `4` |

---

## 12. Key Takeaways

1. **Distinguish "edited at $i$" from "edited before $i$":** Because `nums[i]`'s value controls whether future elements `nums[i+1]` can extend the run, keeping `dp1Rep` separate from `dp1Keep` avoids invalid transitions.
2. **Bridging a single glitch only depends on $i - 2$:** Repairing `nums[i-1]` links `nums[i]` directly back to the unbroken chain at $i-2$, which is why remembering just `dp0Prev2` collapses Prefix + Suffix arrays down to $\mathcal{O}(1)$ space.
3. **Always capture fresh 2-element repairs:** Setting `newDp1Keep = 2` handles modifying `nums[i-1]` to `nums[i]` even when the element at $i-2$ was larger than `nums[i]`.
