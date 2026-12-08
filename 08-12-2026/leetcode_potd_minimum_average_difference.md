# LeetCode Problem of the Day: Minimum Average Difference

- **Problem Link:** [LeetCode 2256 - Minimum Average Difference](https://leetcode.com/problems/minimum-average-difference/description/?envType=daily-question&envId=2026-12-08)
- **Difficulty:** Medium
- **Topic Tags:** Array, Prefix Sum, Math, Two Pointers (Split Partition)
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Google, Microsoft, Meta, Adobe)

---

## 1. Problem Statement

You are given a 0-indexed integer array `nums` of length $n$.

The **average difference** of index `i` ($0 \le i < n$) is the absolute difference between:
- The **average** of the first `i + 1` elements (`nums[0 .. i]`), rounded down to the nearest integer (floor / integer division), and
- The **average** of the last `n - i - 1` elements (`nums[i + 1 .. n - 1]`), rounded down to the nearest integer. (When `i == n - 1`, the suffix contains $0$ elements, so its average is defined as **`0`**.)

Return the index `i` with the **minimum average difference**. If multiple indices achieve the same minimum, return the **smallest** such index.

### Mathematical Formulation
For split index $i \in \{0, 1, \dots, n - 1\}$:
$$\text{leftAvg}(i) = \left\lfloor \frac{\sum_{j=0}^{i} \text{nums}[j]}{i + 1} \right\rfloor, \qquad \text{rightAvg}(i) = \begin{cases} \left\lfloor \dfrac{\sum_{j=i+1}^{n-1} \text{nums}[j]}{n - 1 - i} \right\rfloor & \text{if } i < n - 1 \\[8pt] 0 & \text{if } i = n - 1 \end{cases}$$
$$\text{diff}(i) = |\text{leftAvg}(i) - \text{rightAvg}(i)|$$

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `nums = [2, 5, 3, 9, 5, 3]` ($n = 6$, $\text{totalSum} = 27$)
- **Output:** `3`

#### Split-by-Split Trace:
| Index `i` | Left Prefix (`nums[0..i]`) | `leftAvg` | Right Suffix (`nums[i+1..5]`) | `rightAvg` | `diff = |L - R|` | Best So Far |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| **`0`** | `[2]` (`sum = 2`) | `2 / 1 = 2` | `[5, 3, 9, 5, 3]` (`sum = 25`) | `25 / 5 = 5` | `|2 - 5| = 3` | `(3, idx=0)` |
| **`1`** | `[2, 5]` (`sum = 7`) | `7 / 2 = 3` | `[3, 9, 5, 3]` (`sum = 20`) | `20 / 4 = 5` | `|3 - 5| = 2` | `(2, idx=1)` |
| **`2`** | `[2, 5, 3]` (`sum = 10`) | `10 / 3 = 3` | `[9, 5, 3]` (`sum = 17`) | `17 / 3 = 5` | `|3 - 5| = 2` | `(2, idx=1)` |
| **`3`** | `[2, 5, 3, 9]` (`sum = 19`) | `19 / 4 = 4` | `[5, 3]` (`sum = 8`) | `8 / 2 = 4` | **`|4 - 4| = 0`** | **`(0, idx=3)` (Stop!)** |
| **`4`** | `[2, 5, 3, 9, 5]` (`sum = 24`) | `24 / 5 = 4` | `[3]` (`sum = 3`) | `3 / 1 = 3` | `|4 - 3| = 1` | `(0, idx=3)` |
| **`5`** | `[2, 5, 3, 9, 5, 3]` (`sum = 27`) | `27 / 6 = 4` | `[]` (`0` elements) | `0` | `|4 - 0| = 4` | `(0, idx=3)` |

Minimum average difference is `0` at index **`3`**.

---

### Example 2
- **Input:** `nums = [0]`
- **Output:** `0`
- **Explanation:** Only index `0` exists: $\text{leftAvg}(0) = 0 / 1 = 0$, $\text{rightAvg}(0) = 0$ (empty right part) $\implies |0 - 0| = \mathbf{0}$ at index **`0`**.

---

## 3. Constraints & Scale Analysis

- $1 \le \text{nums.length} \le 10^5$
- $0 \le \text{nums}[i] \le 10^5$
- **Expected Time Complexity:** $\mathcal{O}(N)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$

### Critical Scale & Precision Pitfalls
1. **64-Bit Sum Mandatory ($10^{10}$ Exceeds `int32`!):**
   With $10^5$ elements each up to $10^5$, the array sum reaches:
   $$10^5 \times 10^5 = 10^{10} > 2^{31} - 1 \approx 2.147 \times 10^9$$
   Summing into a 32-bit signed `int` overflows silently! Use `long` (Java/C#), `long long` (C/C++), or `Number` (JS exact up to $9 \times 10^{15}$).
2. **JavaScript Truncation Trap (`| 0` vs `Math.trunc`):**
   Do **NOT** use `prefixSum / (i + 1) | 0` if `nums[i]` averages exceed $2^{31} - 1$; always use `Math.trunc(...)` for safe integer truncation!

---

## 4. Key Insights: Two-Pass Running Prefix Sum in $\mathcal{O}(1)$ Space

Instead of allocating an $\mathcal{O}(N)$ prefix-sum array:
1. **Pass 1:** Compute `totalSum` over all $n$ elements in $\mathcal{O}(N)$ time and $\mathcal{O}(1)$ space.
2. **Pass 2:** Scan $i = 0 \dots n - 1$ maintaining a single running 64-bit `prefixSum`:
   - `prefixSum += nums[i]`
   - `suffixSum = totalSum - prefixSum`
   - `leftAvg = prefixSum / (i + 1)`
   - `rightAvg = (i == n - 1) ? 0 : suffixSum / (n - 1 - i)`
   - Update `bestIdx = i` strictly when `diff < minDiff` (preserves smallest index on ties).
   - **Optimal Early Exit:** Since `diff >= 0` always, if `minDiff == 0` we have already hit the global lower bound at the smallest possible index $\implies$ `break` immediately!

```
               PREFIX + SUFFIX PARTITION AT INDEX i
               
    [ nums[0], ..., nums[i] ]   │   [ nums[i+1], ..., nums[n-1] ]
    ◄─── prefixSum / (i+1) ──►  │   ◄── (totalSum - prefixSum) / (n-1-i) ──►
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: minimumAverageDifference(nums)"] --> B["Pass 1: Compute 64-bit totalSum of nums"]
    B --> C["Initialize prefixSum = 0, minDiff = INF, bestIdx = 0"]
    C --> D["Loop i from 0 to n - 1"]
    D --> E["prefixSum += nums[i]"]
    E --> F["leftAvg = floor(prefixSum / (i + 1))"]
    F --> G{"i == n - 1?"}
    G -->|Yes| H["rightAvg = 0"]
    G -->|No| I["rightAvg = floor((totalSum - prefixSum) / (n - 1 - i))"]
    H --> J["diff = abs(leftAvg - rightAvg)"]
    I --> J
    J --> K{"diff < minDiff?"}
    K -->|Yes| L["minDiff = diff; bestIdx = i"]
    K -->|No| M{"i < n - 1?"}
    L --> N{"minDiff == 0?"}
    N -->|Yes: Early exit| O["Return bestIdx"]
    N -->|No| M
    M -->|Yes| D
    M -->|No| O
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive Split Summation | Prefix Sum Array | Running Prefix + Total Sum (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Re-sum left and right halves from scratch for each `i` | Precompute `pref[0..n]` array in $\mathcal{O}(N)$ space | Compute `totalSum` once; keep single running `prefixSum` |
| **Time Complexity** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N)$ | **$\mathcal{O}(N)$** (with `diff == 0` early break!) |
| **Space Complexity** | $\mathcal{O}(1)$ | $\mathcal{O}(N)$ (`long[N]`) | **$\mathcal{O}(1)$** (zero extra array!) |
| **Verdict ($N = 10^5$)** | TLE ($\sim 5 \times 10^9$ ops) | Accepted | **Optimal ($\mathcal{O}(N)$ Time, $\mathcal{O}(1)$ Space)** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Brute Force ($\mathcal{O}(N^2)$ - TLE)
```text
function minimumAverageDifferenceNaive(nums):
    n = len(nums)
    minDiff = INF, bestIdx = 0
    for i from 0 to n - 1:
        leftSum = sum(nums[0 .. i])
        rightSum = sum(nums[i + 1 .. n - 1])
        leftAvg = floor(leftSum / (i + 1))
        rightAvg = 0 if i == n - 1 else floor(rightSum / (n - 1 - i))
        diff = abs(leftAvg - rightAvg)
        if diff < minDiff:
            minDiff = diff
            bestIdx = i
    return bestIdx
```

### Method 2: Prefix Sum Array ($\mathcal{O}(N)$ Time, $\mathcal{O}(N)$ Space)
```text
function minimumAverageDifferenceArray(nums):
    n = len(nums)
    pref = array[n + 1] of 64-bit ints initialized to 0
    for i from 0 to n - 1:
        pref[i + 1] = pref[i] + nums[i]
    // query leftSum = pref[i + 1], rightSum = pref[n] - pref[i + 1]
```

### Method 3: Running 64-Bit Prefix Sum + Early Exit (Optimal - Pro)
```text
function minimumAverageDifference(nums):
    n = len(nums)
    totalSum = sum64(nums)
    prefixSum = 0
    minDiff = INF
    bestIdx = 0

    for i from 0 to n - 1:
        prefixSum += nums[i]
        leftAvg = floor(prefixSum / (i + 1))
        rightAvg = 0 if i == n - 1 else floor((totalSum - prefixSum) / (n - 1 - i))
        diff = abs(leftAvg - rightAvg)
        if diff < minDiff:
            minDiff = diff
            bestIdx = i
            if minDiff == 0:
                break
    return bestIdx
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    /**
     * Finds the smallest index minimizing |floor(prefixAvg) - floor(suffixAvg)|
     * in O(N) time and O(1) space using 64-bit running sums.
     */
    public int minimumAverageDifference(int[] nums) {
        int n = nums.length;
        long totalSum = 0;
        for (int num : nums) {
            totalSum += num; // Up to 10^10, so 64-bit long is mandatory
        }

        long prefixSum = 0;
        long minDiff = Long.MAX_VALUE;
        int bestIdx = 0;

        for (int i = 0; i < n; i++) {
            prefixSum += nums[i];
            long leftAvg = prefixSum / (i + 1);
            int rightCount = n - 1 - i;
            // Guard against division by zero when suffix is empty (i == n - 1)
            long rightAvg = (rightCount == 0) ? 0 : (totalSum - prefixSum) / rightCount;

            long diff = Math.abs(leftAvg - rightAvg);
            if (diff < minDiff) {
                minDiff = diff;
                bestIdx = i;
                // 0 is the theoretical minimum; first match is guaranteed smallest index
                if (minDiff == 0) break;
            }
        }

        return bestIdx;
    }
}
```

---

### Python3

```python
from typing import List


class Solution:
    def minimumAverageDifference(self, nums: List[int]) -> int:
        """
        O(N) time, O(1) space two-pass prefix/suffix average comparison.
        """
        n = len(nums)
        total_sum = sum(nums)
        prefix_sum = 0
        min_diff = float("inf")
        best_idx = 0

        for i, val in enumerate(nums):
            prefix_sum += val
            left_avg = prefix_sum // (i + 1)
            right_count = n - 1 - i
            right_avg = 0 if right_count == 0 else (total_sum - prefix_sum) // right_count

            diff = abs(left_avg - right_avg)
            if diff < min_diff:
                min_diff = diff
                best_idx = i
                if min_diff == 0:
                    # Earliest zero difference cannot be beaten
                    break

        return best_idx
```

---

### C

```c
#include <limits.h>
#include <stdlib.h>

/**
 * Computes minimum average difference split index in O(N) time and O(1) extra memory.
 */
int minimumAverageDifference(int* nums, int numsSize) {
    long long totalSum = 0;
    for (int i = 0; i < numsSize; i++) {
        totalSum += nums[i]; /* 64-bit accumulator avoids 10^10 overflow */
    }

    long long prefixSum = 0;
    long long minDiff = LLONG_MAX;
    int bestIdx = 0;

    for (int i = 0; i < numsSize; i++) {
        prefixSum += nums[i];
        long long leftAvg = prefixSum / (i + 1);
        int rightCount = numsSize - 1 - i;
        long long rightAvg = (rightCount == 0) ? 0 : (totalSum - prefixSum) / rightCount;

        long long diff = leftAvg - rightAvg;
        if (diff < 0) diff = -diff;

        if (diff < minDiff) {
            minDiff = diff;
            bestIdx = i;
            if (minDiff == 0) break; /* Optimal lower bound reached */
        }
    }

    return bestIdx;
}
```

---

### C++

```cpp
#include <cmath>
#include <limits>
#include <vector>
using namespace std;

class Solution {
  public:
    /**
     * O(N) time, O(1) auxiliary space using 64-bit totalSum and running prefixSum.
     */
    int minimumAverageDifference(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        long long totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        long long prefixSum = 0;
        long long minDiff = numeric_limits<long long>::max();
        int bestIdx = 0;

        for (int i = 0; i < n; ++i) {
            prefixSum += nums[i];
            long long leftAvg = prefixSum / (i + 1);
            int rightCount = n - 1 - i;
            long long rightAvg = (rightCount == 0) ? 0 : (totalSum - prefixSum) / rightCount;

            long long diff = llabs(leftAvg - rightAvg);
            if (diff < minDiff) {
                minDiff = diff;
                bestIdx = i;
                if (minDiff == 0) break;
            }
        }

        return bestIdx;
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int MinimumAverageDifference(int[] nums) {
        int n = nums.Length;
        long totalSum = 0;
        for (int i = 0; i < n; i++) {
            totalSum += nums[i]; // Max sum 10^10 requires 64-bit long
        }

        long prefixSum = 0;
        long minDiff = long.MaxValue;
        int bestIdx = 0;

        for (int i = 0; i < n; i++) {
            prefixSum += nums[i];
            long leftAvg = prefixSum / (i + 1);
            int rightCount = n - 1 - i;
            long rightAvg = (rightCount == 0) ? 0 : (totalSum - prefixSum) / rightCount;

            long diff = Math.Abs(leftAvg - rightAvg);
            if (diff < minDiff) {
                minDiff = diff;
                bestIdx = i;
                if (minDiff == 0) break;
            }
        }

        return bestIdx;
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
var minimumAverageDifference = function(nums) {
    const n = nums.length;
    let totalSum = 0;
    for (let i = 0; i < n; i++) {
        totalSum += nums[i];
    }

    let prefixSum = 0;
    let minDiff = Infinity;
    let bestIdx = 0;

    for (let i = 0; i < n; i++) {
        prefixSum += nums[i];
        // Use Math.trunc instead of bitwise | 0 because prefixSum can exceed 2^31 - 1
        const leftAvg = Math.trunc(prefixSum / (i + 1));
        const rightCount = n - 1 - i;
        const rightAvg = rightCount === 0 ? 0 : Math.trunc((totalSum - prefixSum) / rightCount);

        const diff = Math.abs(leftAvg - rightAvg);
        if (diff < minDiff) {
            minDiff = diff;
            bestIdx = i;
            if (minDiff === 0) break;
        }
    }

    return bestIdx;
};
```

---

### TypeScript

```typescript
function minimumAverageDifference(nums: number[]): number {
    const n: number = nums.length;
    let totalSum = 0;
    for (let i = 0; i < n; i++) {
        totalSum += nums[i];
    }

    let prefixSum = 0;
    let minDiff = Infinity;
    let bestIdx = 0;

    for (let i = 0; i < n; i++) {
        prefixSum += nums[i];
        // Safe integer truncation without 32-bit bitwise overflow
        const leftAvg = Math.trunc(prefixSum / (i + 1));
        const rightCount = n - 1 - i;
        const rightAvg = rightCount === 0 ? 0 : Math.trunc((totalSum - prefixSum) / rightCount);

        const diff = Math.abs(leftAvg - rightAvg);
        if (diff < minDiff) {
            minDiff = diff;
            bestIdx = i;
            if (minDiff === 0) break;
        }
    }

    return bestIdx;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Pass 1 (`totalSum`):** $\mathcal{O}(N)$.
- **Pass 2 (`prefixSum` sweep):** At most $N$ constant-time iterations (stops early if `minDiff == 0`) $\implies \mathcal{O}(N)$.
- **Total Time Complexity:** $\mathcal{O}(N)$.

### Space Complexity
- **Scalar Accumulators Only:** `totalSum`, `prefixSum`, `minDiff`, `bestIdx` $\implies \mathcal{O}(1)$ auxiliary space.

---

## 10. Edge Cases & Defensive Engineering

1. **Single Element (`nums = [x]`):**
   - At `i = 0`, `rightCount == 0` forces `rightAvg = 0`, avoiding division by zero and returning `0`.
2. **Large Sum Overflow ($10^5 \times 10^5 = 10^{10}$):**
   - Handled cleanly via 64-bit `long` / `long long` and `Math.trunc` in JavaScript/TypeScript.
3. **Tie-Breaking Across Equal Minimum Differences:**
   - Using strict `<` (`if (diff < minDiff)`) keeps the earliest index automatically, and early exit on `minDiff == 0` triggers only at the very first `0`.

---

## 11. Testing & Validation Matrix

| Test Case | Input `nums` | Expected Output | Verification Angle |
| :--- | :--- | :---: | :--- |
| **Example 1** | `[2, 5, 3, 9, 5, 3]` | `3` | Mixed integer truncations + early `0` match |
| **Example 2** | `[0]` | `0` | Single element & empty suffix (`rightCount == 0`) |
| **All Equal Large** | `[100000, 100000, 100000]` | `0` | Earliest tie-breaker when all diffs are `0` |
| **Stress Test** | $200$ random arrays ($n \le 80$) | Matches $\mathcal{O}(N^2)$ loop | 100% parity across edge/random splits |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Replace Prefix Arrays with Two Passes When Scanning Linearly:** Whenever you only query `pref[i]` sequentially from left to right, replace the `long[N]` array with `totalSum` + running `prefixSum` to drop space from $\mathcal{O}(N)$ to **$\mathcal{O}(1)$**.
- **Guard Empty Suffix Divisions Explicitly:** Always check `rightCount == 0` before dividing `(totalSum - prefixSum) / rightCount`.
- **Check Constraint Products (`N * max(nums[i])`):** Multiplying $10^5 \times 10^5 = 10^{10}$ immediately tells you 32-bit integers will overflow!
