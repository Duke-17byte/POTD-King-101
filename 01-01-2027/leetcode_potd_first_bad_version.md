# First Bad Version (LeetCode 278)

> **Date:** 01-01-2027  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [First Bad Version](https://leetcode.com/problems/first-bad-version/description/?envType=daily-question&envId=2027-01-01)  
> **Topics:** `Binary Search` · `Interactive` · `Monotonic Predicate`  
> **Optimal Complexity:** $\mathcal{O}(\log n)$ Time ($\le 31$ API Calls) · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

You are a product manager leading a team to develop a new product. Since each version is developed based on the previous version, all versions **after** a bad version are **also bad**.

Suppose you have `n` versions `[1, 2, ..., n]` ($1 \le \text{bad} \le n \le 2^{31} - 1$), and you are given an API `bool isBadVersion(version)` which returns whether `version` is bad.

Implement a function to find the **first bad version** while **minimizing the number of calls** to the API.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`n = 5, bad = 4`)
- **Input:** `n = 5, bad = 4`
- **Output:** `4`
- **Visual Search Trace:**
  ```text
  Versions:    1       2       3       4       5
  Status:     [F]     [F]     [F]     [T]     [T]
                                      ▲
                                First Bad = 4

  Step 1: left = 1, right = 5 -> mid = 3 -> isBadVersion(3) = false -> left = 4
  Step 2: left = 4, right = 5 -> mid = 4 -> isBadVersion(4) = true  -> right = 4
  Loop ends (left == right == 4) -> Return 4!  (Only 2 API calls)
  ```

---

### Example 2 (`n = 1, bad = 1`)
- **Input:** `n = 1, bad = 1`
- **Output:** `1`
- **Explanation:** `left = 1, right = 1` immediately exits the `while (left < right)` loop and returns `1` with **0** redundant API calls!

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Total versions ($n$) | $1 \le \text{bad} \le n \le 2^{31} - 1$ | **Overflow Trap!** `n = 2,147,483,647` means `(left + right) / 2` **overflows signed 32-bit `int`** (`> 2^31 - 1`) and becomes negative! Use **`left + (right - left) / 2`**. |
| API monotonicity | `[F, F, ..., F, T, T, ..., T]` | Classic binary-search lower-bound pattern (`first index where predicate is true`). |
| Optimal API budget | $\le \lceil \log_2 n \rceil \le 31$ calls | Linear scan ($\mathcal{O}(n)$) makes up to `2.14 billion` calls (**TLE**). |

---

## 4. Visual Architecture: Lower-Bound Binary Search (`left < right`)

Because versions form a monotonic boolean sequence `[false, ..., false, true, ..., true]`, maintain the loop invariant:
- **The first bad version ALWAYS lies inside `[left .. right]`.**

At each step (`left < right`):
1. Compute the overflow-safe midpoint `mid = left + (right - left) / 2` (using floor division, so `left <= mid < right` strictly!).
2. Query `isBadVersion(mid)`:
   - **`true`:** `mid` *might* be the very first bad version, and nothing strictly greater than `mid` can be the first. Shrink search to **`right = mid`**.
   - **`false`:** `mid` and every version `< mid` are guaranteed good! Discard them safely via **`left = mid + 1`**.
3. When `left == right`, the interval has shrunk to one single version — guaranteed to be the **first bad version**!

```text
  Invariant:  [ ... known good (< left) ... | left ... candidate range ... right ]
                                                           ▲
                                                          mid
               ├── isBadVersion(mid) == true   ──► right = mid     (keep mid!)
               └── isBadVersion(mid) == false  ──► left = mid + 1  (discard mid!)
```

---

## 5. Flowchart of Optimal $\mathcal{O}(\log n)$ Solution

```mermaid
flowchart TD
    Start(["Start: firstBadVersion(n)"]) --> Init["left = 1, right = n"]
    Init --> Loop{"left < right?"}
    Loop -- "No (left == right)" --> Ret(["Return left"])
    Loop -- "Yes" --> Mid["mid = left + (right - left) / 2"]
    Mid --> API{"isBadVersion(mid)?"}
    API -- "True" --> ShrinkR["right = mid"] --> Loop
    API -- "False" --> ShrinkL["left = mid + 1"] --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style API fill:#6A1B9A,stroke:#4A148C,color:#fff
    style ShrinkR fill:#EF6C00,stroke:#E65100,color:#fff
    style ShrinkL fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`n = 10, bad = 7`** (`[1..6] = false`, `[7..10] = true`):

| Iteration | `left` | `right` | `mid = left + (right - left) / 2` | `isBadVersion(mid)` | Update |
| :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `1` | `10` | `1 + (9 / 2) = 5` | `false` | `left = 5 + 1 = 6` |
| 2 | `6` | `10` | `6 + (4 / 2) = 8` | `true` | `right = 8` |
| 3 | `6` | `8` | `6 + (2 / 2) = 7` | `true` | `right = 7` |
| 4 | `6` | `7` | `6 + (1 / 2) = 6` | `false` | `left = 6 + 1 = 7` |
| Exit | **`7`** | **`7`** | `left == right` | — | **Return `7` (4 calls)** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Linear Scan ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** Check `isBadVersion(1)`, `isBadVersion(2)`, ..., returning the first version where the API responds `true`.
- **Why it fails:** Takes up to $2.14 \times 10^9$ API calls when `bad ≈ n = 2^31 - 1` (**TLE**).
- **Pseudocode:**
```text
function firstBadVersion_Naive(n):
    for v from 1 to n - 1:
        if isBadVersion(v):
            return v
    return n
```

---

### Method 2: Better — Exponential Search ($\mathcal{O}(\log(\text{bad}))$ Time, $\mathcal{O}(1)$ Space)
- **Improvement:** Probe powers of two (`v = 1, 2, 4, 8, ...`) until `isBadVersion(min(v, n))` is `true`, then binary search `[prev + 1 .. min(v, n)]`.
- **Trade-off:** Beats standard binary search slightly when `bad` is tiny (`bad = 3`), **but** uses up to `2 * log2(n)` calls when `bad ≈ n`.
- **Pseudocode:**
```text
function firstBadVersion_Exp(n):
    if isBadVersion(1): return 1
    bound = 1
    while bound < n and not isBadVersion(bound):
        bound = min(n, bound * 2)
    return binarySearch(bound / 2 + 1, bound)
```

---

### Method 3: Pro — Overflow-Safe Lower-Bound Binary Search ($\mathcal{O}(\log n)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Maintain `[left .. right]` with `left + (right - left) / 2` to guarantee zero integer overflow up to $n = 2^{31} - 1$ and strictly $\le 31$ API calls on any input.
- **Pseudocode:**
```text
function firstBadVersion_Pro(n):
    left = 1
    right = n
    while left < right:
        mid = left + (right - left) / 2
        if isBadVersion(mid):
            right = mid
        else:
            left = mid + 1
    return left
```

---

## 8. Multi-Language Implementations

### Java

```java
/* The isBadVersion API is defined in the parent class VersionControl.
      boolean isBadVersion(int version); */

public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        // Step 1: Maintain search interval [left .. right] guaranteed to contain the first bad version
        int left = 1;
        int right = n;

        // Step 2: Shrink interval until left and right converge on a single version
        while (left < right) {
            // Compute midpoint safely without overflowing 32-bit signed int (left + right > 2^31 - 1)
            int mid = left + (right - left) / 2;

            if (isBadVersion(mid)) {
                // Step 3a: mid is bad, so the first bad version is at mid or earlier
                right = mid;
            } else {
                // Step 3b: mid is good, so every version <= mid is good; search strictly to the right
                left = mid + 1;
            }
        }

        // Step 4: Convergence guarantees left == right is the first bad version
        return left;
    }
}
```

---

### Python 3

```python
# The isBadVersion API is already defined for the user.
# def isBadVersion(version: int) -> bool:


class Solution:
    def firstBadVersion(self, n: int) -> int:
        # Step 1: Initialize inclusive search boundaries [1 .. n]
        left, right = 1, n

        # Step 2: Binary search for the leftmost version where isBadVersion returns True
        while left < right:
            mid = left + ((right - left) >> 1)

            if isBadVersion(mid):
                # Step 3a: mid is bad; keep mid in the candidate range
                right = mid
            else:
                # Step 3b: mid is good; discard [left .. mid]
                left = mid + 1

        # Step 4: left == right pinpoints the first bad version
        return left
```

---

### C

```c
#include <stdbool.h>

// Forward declaration of isBadVersion API.
bool isBadVersion(int version);

int firstBadVersion(int n) {
    // Step 1: Search window [left .. right] always contains the first bad version
    int left = 1;
    int right = n;

    // Step 2: Shrink until left == right
    while (left < right) {
        // Avoid signed 32-bit integer overflow when n approaches INT_MAX
        int mid = left + (right - left) / 2;

        if (isBadVersion(mid)) {
            // Step 3a: mid is bad -> first bad version cannot exceed mid
            right = mid;
        } else {
            // Step 3b: mid is good -> first bad version must be >= mid + 1
            left = mid + 1;
        }
    }

    // Step 4: Return the unique remaining candidate
    return left;
}
```

---

### C++

```cpp
// The API isBadVersion is defined for you.
// bool isBadVersion(int version);

class Solution {
  public:
    int firstBadVersion(int n) {
        // Step 1: Define search range [1 .. n]
        int left = 1;
        int right = n;

        // Step 2: Perform lower-bound binary search
        while (left < right) {
            // Overflow-safe midpoint calculation (left + right can exceed INT_MAX)
            int mid = left + (right - left) / 2;

            if (isBadVersion(mid)) {
                // Step 3a: mid is bad, so keep it as the upper bound
                right = mid;
            } else {
                // Step 3b: mid is good, so advance past mid
                left = mid + 1;
            }
        }

        // Step 4: Converged on the first bad version
        return left;
    }
};
```

---

### C#

```csharp
/* The isBadVersion API is defined in the parent class VersionControl.
      bool IsBadVersion(int version); */

public class Solution : VersionControl {
    public int FirstBadVersion(int n) {
        // Step 1: Initialize search boundaries [1 .. n]
        int left = 1;
        int right = n;

        // Step 2: Narrow range down to the single transition index
        while (left < right) {
            // Safe midpoint formula avoids Int32 overflow near Int32.MaxValue
            int mid = left + (right - left) / 2;

            if (IsBadVersion(mid)) {
                // Step 3a: mid is bad -> search [left .. mid]
                right = mid;
            } else {
                // Step 3b: mid is good -> search [mid + 1 .. right]
                left = mid + 1;
            }
        }

        // Step 4: left == right is the first bad version
        return left;
    }
}
```

---

### JavaScript

```javascript
/**
 * Definition for isBadVersion()
 *
 * @param {integer} version number
 * @return {boolean} whether the version is bad
 * isBadVersion = function(version) {
 *     ...
 * };
 */

/**
 * @param {function} isBadVersion()
 * @return {function}
 */
var solution = function(isBadVersion) {
    /**
     * @param {integer} n Total versions
     * @return {integer} The first bad version
     */
    return function(n) {
        // Step 1: Track candidate interval [left .. right]
        let left = 1;
        let right = n;

        // Step 2: Binary search until only one version remains
        while (left < right) {
            // Avoid (left + right) >> 1 which overflows signed 32-bit bitwise shifts near 2^31 - 1
            const mid = left + Math.floor((right - left) / 2);

            if (isBadVersion(mid)) {
                // Step 3a: mid is bad; retain mid as a candidate
                right = mid;
            } else {
                // Step 3b: mid is good; exclude everything <= mid
                left = mid + 1;
            }
        }

        // Step 4: Return the first bad version
        return left;
    };
};
```

---

### TypeScript

```typescript
/**
 * The isBadVersion API is defined in the parent class VersionControl.
 * isBadVersion(version: number): boolean {
 *     ...
 * };
 */

var solution = function(isBadVersion: (version: number) => boolean) {
    return function(n: number): number {
        // Step 1: Initialize search boundaries [1 .. n]
        let left: number = 1;
        let right: number = n;

        // Step 2: Binary search for the first bad version
        while (left < right) {
            // Safe floor midpoint without 32-bit signed bitwise overflow
            const mid: number = left + Math.floor((right - left) / 2);

            if (isBadVersion(mid)) {
                // Step 3a: mid is bad, keep mid in [left .. mid]
                right = mid;
            } else {
                // Step 3b: mid is good, advance left boundary past mid
                left = mid + 1;
            }
        }

        // Step 4: Converged on the exact transition version
        return left;
    };
};
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Space Complexity | Max API Calls ($n = 2^{31} - 1$) |
| :--- | :---: | :---: | :---: |
| **Method 1: Linear Scan** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ | $\sim 2.14 \times 10^9$ (**TLE**) |
| **Method 2: Exponential Search** | $\mathcal{O}(\log(\text{bad}))$ | $\mathcal{O}(1)$ | Up to $62$ |
| **Method 3: Binary Search (Optimal)** | **$\mathcal{O}(\log n)$** | **$\mathcal{O}(1)$** | **$\le 31$** |

---

## 10. Edge Cases & Common Pitfalls

1. **Integer Overflow on `(left + right) / 2` (or `>> 1` in JS):**
   - **Pitfall:** When `n = 2147483647` and `bad = 2147483647`, `left + right` overflows signed 32-bit `int` (or `>> 1` in JS converts `4294967293 >> 1` into `-2`!) causing **Time Limit Exceeded / wrong version queries**.
   - **Fix:** Always use `left + (right - left) / 2` (or `left + Math.floor((right - left) / 2)` in JS/TS).
2. **Setting `right = mid - 1` Instead of `right = mid`:**
   - **Pitfall:** When `mid` happens to be the **first** bad version (`n = 5, bad = 4`, first `mid = 3 -> left = 4`, next `mid = 4`), setting `right = mid - 1` skips past `4` and returns `3` or misses `4`!
   - **Fix:** Since `mid` itself is known to be bad, keep `mid` inside the candidate window: `right = mid`.
3. **Infinite Loop When `while (left <= right)` Uses `right = mid`:**
   - **Pitfall:** Using `while (left <= right)` with `right = mid` loops forever when `left == right == bad`.
   - **Fix:** Use strict **`while (left < right)`** and return `left`.

---

## 11. Key Takeaways & Interview Tips

- **Lower-Bound Binary Search Template (`left < right`, `right = mid`, `left = mid + 1`):** This exact 8-line template solves almost every *"find the minimum `x` such that monotonic `check(x)` is `true`"* problem on LeetCode!
- Always check **32-bit integer overflow** on `(left + right)` in every binary search problem, even when `n` is within `int`!
