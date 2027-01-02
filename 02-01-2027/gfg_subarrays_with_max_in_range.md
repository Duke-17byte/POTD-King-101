# GeeksforGeeks Problem of the Day: Subarrays with Max in Range

- **Problem Link:** [GeeksforGeeks - Number of Subarrays with Maximum Values in Given Range](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Two Pointers, Inclusion-Exclusion, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Given an array `arr[]` of $n$ integers and an inclusive range `[l, r]`, count the total number of contiguous non-empty subarrays `[start .. end]` whose **maximum element** satisfies:
$$l \le \max_{start \le k \le end} \text{arr}[k] \le r$$

---

## 2. Examples & Visual Explanations

### Example 1 (`arr = [2, 1, 4, 3], l = 2, r = 3`)
- **Input:** `arr = [2, 1, 4, 3]`, `l = 2`, `r = 3`
- **Output:** `3`
- **Visual Walkthrough (`lastBad`, `lastInRange`):**
  ```text
  i = 0 (val = 2 in [2,3]) -> lastBad = -1, lastInRange = 0  -> +(0 - (-1)) = +1  ([2])
  i = 1 (val = 1 < 2)       -> lastBad = -1, lastInRange = 0  -> +(0 - (-1)) = +1  ([2, 1])
  i = 2 (val = 4 > 3)       -> lastBad = 2,  lastInRange = 0  -> +0 (4 resets valid zone!)
  i = 3 (val = 3 in [2,3]) -> lastBad = 2,  lastInRange = 3  -> +(3 - 2)    = +1  ([3])
  ──────────────────────────────────────────────────────────────────────────────────
  Total Valid Subarrays = 3:  [2], [2, 1], [3]
  ```

---

### Example 2 (`arr = [1, 2, 3, 4, 5], l = 2, r = 5`)
- **Input:** `arr = [1, 2, 3, 4, 5]`, `l = 2`, `r = 5`
- **Output:** `14`
- **Explanation:** Total subarrays in length `5` is $\frac{5 \times 6}{2} = 15$. Every value except `1` itself lies in `[2, 5]`, so only `[1]` has max `< 2` $\implies 15 - 1 = 14$.

---

## 3. Constraints & Scale Analysis

- $1 \le n \le 10^5$
- $0 \le \text{arr}[i] \le 10^9$
- $0 \le l \le r \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$

> [!WARNING]
> **Beware Intermediate Integer Overflow in `atMost(r) - atMost(l - 1)`!**  
> Even if the final answer fits in a 32-bit `int`, `atMost(r)` alone can reach $\frac{n(n+1)}{2} \approx 5 \times 10^9 > 2^{31} - 1$ when $n = 10^5$! Always accumulate counts in a 64-bit `long` / `long long` (and prefer the single-pass `lastInRange - lastBad` trick below).

---

## 4. Visual Architecture: Single-Pass Boundary Pointers (`lastBad`, `lastInRange`)

Fix the right endpoint `i` of a subarray `[start .. i]`. For its maximum element to lie inside `[l, r]`, **two** conditions must hold simultaneously:
1. **Upper Bound (`<= r`):** No element in `[start .. i]` may exceed `r`. Thus `start` must be strictly past the most recent invalid index **`lastBad`** (`arr[lastBad] > r`):
   $$\text{start} > \text{lastBad}$$
2. **Lower Bound (`>= l`):** At least one element in `[start .. i]` must be $\ge l$. Since everything after `lastBad` is already $\le r$, that means `[start .. i]` must include the most recent index **`lastInRange`** where $l \le \text{arr}[k] \le r$:
   $$\text{start} \le \text{lastInRange}$$

Combining both bounds gives the exact window of valid starting indices ending at `i`:
```text
  Index:   ...   lastBad   (lastBad + 1   ...   lastInRange)   ...   i
                    ▲       └──────── valid starts ────────┘        ▲
              arr[...] > r                                     current end

  If lastInRange > lastBad:
      number of valid subarrays ending at i = (lastInRange - lastBad)
```

- When `arr[i] > r`: set `lastBad = i` (now `lastInRange < lastBad`, so `0` subarrays end at `i`).
- When `l <= arr[i] <= r`: set `lastInRange = i` (guaranteed `lastInRange > lastBad`, adds `lastInRange - lastBad`).
- When `arr[i] < l`: keep previous pointers; if `lastInRange > lastBad`, `i` extends all valid subarrays ending at `i - 1`, adding `lastInRange - lastBad`!

---

## 5. Flowchart of Optimal Single-Pass $\mathcal{O}(n)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: countSubarrays(arr, l, r)"]) --> Init["lastBad = -1, lastInRange = -1, total = 0"]
    Init --> Loop{"For i = 0 to n - 1"}
    Loop -- "Done" --> Ret(["Return total"])
    Loop -- "Next arr[i]" --> Big{"arr[i] > r?"}
    Big -- "Yes" --> SetBad["lastBad = i"] --> CheckValid
    Big -- "No" --> InR{"arr[i] >= l?"}
    InR -- "Yes" --> SetGood["lastInRange = i"] --> CheckValid
    InR -- "No" --> CheckValid
    CheckValid{"lastInRange > lastBad?"}
    CheckValid -- "Yes" --> Add["total += (lastInRange - lastBad)"] --> Loop
    CheckValid -- "No" --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style SetBad fill:#C62828,stroke:#8E0000,color:#fff
    style SetGood fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Add fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`arr = [2, 0, 5, 1, 3, 2]`**, **`l = 2, r = 4`**:

| `i` | `arr[i]` | Category | `lastBad` | `lastInRange` | Added (`max(0, lastInRange - lastBad)`) | New Subarrays Ending at `i` | Running `total` |
| :-: | :-: | :---: | :-: | :-: | :-: | :--- | :-: |
| `0` | `2` | in `[2, 4]` | `-1` | `0` | `0 - (-1) = 1` | `[2]` | `1` |
| `1` | `0` | `< 2` | `-1` | `0` | `0 - (-1) = 1` | `[2, 0]` | `2` |
| `2` | `5` | `> 4` (Bad) | `2` | `0` | `0` | — | `2` |
| `3` | `1` | `< 2` | `2` | `0` | `0` | — | `2` |
| `4` | `3` | in `[2, 4]` | `2` | `4` | `4 - 2 = 2` | `[1, 3]`, `[3]` | `4` |
| `5` | `2` | in `[2, 4]` | `2` | `5` | `5 - 2 = 3` | `[1, 3, 2]`, `[3, 2]`, `[2]` | **`7`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Enumerate All Subarrays & Track Running Max ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** Fix starting index `i` and expand ending index `j = i .. n - 1`, updating `curMax = max(curMax, arr[j])` and counting whenever `l <= curMax <= r`.
- **Why it fails:** Quadratic $\mathcal{O}(n^2) \approx 5 \times 10^9$ iterations at $n = 10^5$ (**TLE**).
- **Pseudocode:**
```text
function countSubarrays_Naive(arr, l, r):
    ans = 0
    for i from 0 to len(arr) - 1:
        curMax = -INF
        for j from i to len(arr) - 1:
            curMax = max(curMax, arr[j])
            if curMax > r: break
            if curMax >= l: ans += 1
    return ans
```

---

### Method 2: Better — Prefix Inclusion-Exclusion (`atMost(r) - atMost(l - 1)`) ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Space)
- **Improvement:** Count subarrays with `max <= r` and subtract those with `max <= l - 1`. Each pass counts maximal contiguous stretches where `arr[i] <= bound`.
- **Minor Drawback:** Performs 2 passes over `arr` and requires subtracting two $\mathcal{O}(n^2)$-scale sums (needing 64-bit accumulators when `n = 10^5`).
- **Pseudocode:**
```text
function atMost(arr, bound):
    streak = 0, cnt = 0
    for x in arr:
        if x <= bound:
            streak += 1
            cnt += streak
        else:
            streak = 0
    return cnt

function countSubarrays_TwoPass(arr, l, r):
    return atMost(arr, r) - atMost(arr, l - 1)
```

---

### Method 3: Pro — Single-Pass Boundary Tracking (`lastInRange - lastBad`) ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Maintain only `lastBad` (latest `> r`) and `lastInRange` (latest in `[l, r]`) in a **single** linear scan, adding `lastInRange - lastBad` whenever `lastInRange > lastBad`. Zero subtraction cancellation, zero extra memory, single cache-friendly pass!
- **Pseudocode:**
```text
function countSubarrays_Pro(arr, l, r):
    lastBad = -1
    lastInRange = -1
    total = 0

    for i from 0 to len(arr) - 1:
        if arr[i] > r:
            lastBad = i
        else if arr[i] >= l:
            lastInRange = i

        if lastInRange > lastBad:
            total += lastInRange - lastBad

    return total
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int countSubarrays(int[] arr, int l, int r) {
        // Step 1: Track the most recent index breaking the upper limit (> r)
        // and the most recent index qualifying inside [l, r]
        int lastBad = -1;
        int lastInRange = -1;

        // Accumulate in long to safely prevent any intermediate overflow
        long total = 0;

        // Step 2: Single pass over all right endpoints i
        for (int i = 0; i < arr.length; i++) {
            int val = arr[i];

            if (val > r) {
                // Element exceeds r -> no valid subarray can cross index i
                lastBad = i;
            } else if (val >= l) {
                // Element lies within [l, r] -> updates rightmost qualifying peak
                lastInRange = i;
            }

            // Step 3: Valid starts for subarrays ending at i lie strictly in (lastBad .. lastInRange]
            if (lastInRange > lastBad) {
                total += (lastInRange - lastBad);
            }
        }

        // Step 4: Cast total count to int per GFG signature
        return (int) total;
    }
}
```

---

### Python 3

```python
class Solution:
    def countSubarrays(self, arr, l, r):
        # Step 1: Track latest index > r (invalid) and latest index in [l, r] (valid anchor)
        last_bad = -1
        last_in_range = -1
        total = 0

        # Step 2: Sweep each possible subarray right endpoint i
        for i, val in enumerate(arr):
            if val > r:
                # Breaks upper bound r -> resets valid window
                last_bad = i
            elif val >= l:
                # Falls inside [l, r] -> satisfies lower bound l
                last_in_range = i

            # Step 3: Every start index in (last_bad .. last_in_range] forms a valid subarray ending at i
            if last_in_range > last_bad:
                total += last_in_range - last_bad

        # Step 4: Return total valid subarrays
        return total
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    int countSubarrays(vector<int>& arr, int l, int r) {
        // Step 1: Maintain latest barrier (> r) and latest in-range anchor ([l, r])
        int lastBad = -1;
        int lastInRange = -1;
        long long total = 0;

        // Step 2: Single O(n) pass treating each index i as the subarray's right end
        int n = static_cast<int>(arr.size());
        for (int i = 0; i < n; i++) {
            int val = arr[i];

            if (val > r) {
                // Element > r invalidates all subarrays containing i
                lastBad = i;
            } else if (val >= l) {
                // Element in [l, r] establishes a valid maximum anchor
                lastInRange = i;
            }

            // Step 3: Count valid left starts (lastBad < start <= lastInRange)
            if (lastInRange > lastBad) {
                total += static_cast<long long>(lastInRange - lastBad);
            }
        }

        // Step 4: Return total count
        return static_cast<int>(total);
    }
};
```

---

### C#

```csharp
class Solution {
    public int countSubarrays(int[] arr, int l, int r) {
        // Step 1: Track latest index > r and latest index inside [l, r]
        int lastBad = -1;
        int lastInRange = -1;
        long total = 0;

        // Step 2: Linear pass fixing the right endpoint i
        for (int i = 0; i < arr.Length; i++) {
            int val = arr[i];

            if (val > r) {
                // Exceeds upper bound r -> reset barrier
                lastBad = i;
            } else if (val >= l) {
                // Lies in [l, r] -> update valid anchor
                lastInRange = i;
            }

            // Step 3: Add all valid starting positions in (lastBad .. lastInRange]
            if (lastInRange > lastBad) {
                total += (lastInRange - lastBad);
            }
        }

        // Step 4: Cast result to int
        return (int)total;
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number[]} arr
     * @param {number} l
     * @param {number} r
     * @returns {number}
     */
    countSubarrays(arr, l, r) {
        // Step 1: Track latest barrier (> r) and latest qualifying anchor ([l, r])
        let lastBad = -1;
        let lastInRange = -1;
        let total = 0;

        // Step 2: Sweep each ending index i in a single pass
        for (let i = 0; i < arr.length; i++) {
            const val = arr[i];

            if (val > r) {
                // Cannot include index i in any valid subarray
                lastBad = i;
            } else if (val >= l) {
                // Qualifies as a valid maximum element inside [l, r]
                lastInRange = i;
            }

            // Step 3: Valid starts ending at i are exactly indices (lastBad, lastInRange]
            if (lastInRange > lastBad) {
                total += lastInRange - lastBad;
            }
        }

        // Step 4: Return total valid subarrays
        return total;
    }
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Auxiliary Space | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Nested Loops** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ | TLE at $n = 10^5$. |
| **Method 2: `atMost(r) - atMost(l-1)`** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ | Requires 2 passes and 64-bit sums before subtraction. |
| **Method 3: Boundary Pointers (Optimal)** | **$\mathcal{O}(n)$** | **$\mathcal{O}(1)$** | **1 pass**, constant `2`-variable state, zero subtraction edge cases! |

---

## 10. Edge Cases & Common Pitfalls

1. **Forgetting Elements Strictly Smaller Than `l` (`arr[i] < l`) Still Extend Valid Subarrays:**
   - **Pitfall:** Resetting count when `arr[i] < l` misses subarrays like `[2, 1]` in `[2, 1, 4, 3]` (`l = 2, r = 3`).
   - **Fix:** Elements `< l` leave BOTH `lastBad` and `lastInRange` unchanged, so `lastInRange - lastBad` still counts `[start .. i]`!
2. **Negative or Zero Bounds (`l = 0, r = 0`):**
   - **Check:** Works identically when `l == r` (e.g., `[0, 0, 0]` with `l = 0, r = 0` gives `6`).
3. **All Elements Exceed `r` (`[10, 20, 30]`, `l = 2, r = 5`):**
   - **Check:** `lastInRange` remains `-1` while `lastBad` advances, so `lastInRange > lastBad` is never true and `0` is returned.

---

## 11. Key Takeaways & Interview Tips

- **Two Equivalent Mental Models:** Knowing **both** Inclusion-Exclusion (`atMost(r) - atMost(l - 1)`) and Single-Pass Boundary Pointers (`lastInRange - lastBad`) lets you ace this exact problem (also **LeetCode 795: Number of Subarrays with Bounded Maximum**) and its generalizations cleanly!
- Notice how fixing the **right endpoint `i`** turns 2D subarray counting (`(start, end)`) into a simple 1D prefix-window count at each `i`.
