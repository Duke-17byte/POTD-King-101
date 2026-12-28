# Minimum Lights to Illuminate a Road (LeetCode 3964)

> **Date:** 28-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Minimum Lights to Illuminate a Road](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/description/?envType=daily-question&envId=2026-12-28)  
> **Topics:** `Array` · `Difference Array` · `Prefix Sum` · `Greedy` · `Intervals`  
> **Optimal Complexity:** $\mathcal{O}(n)$ Time · $\mathcal{O}(n)$ Space

---

## 1. Problem Statement

You are given an integer array `lights` of length $n$, representing positions $0, 1, \dots, n - 1$ along a straight road:
- If `lights[i] == 0`, there is **no working bulb** at position `i`.
- If `lights[i] = v > 0`, there is a working bulb at position `i` that illuminates every position in the closed interval $[\max(0, i - v),\ \min(n - 1, i + v)]$.

You may install **additional bulbs** at any position `j` ($0 \le j < n$). Each newly installed bulb has a fixed radius of **`1`**, so placing a bulb at `j` illuminates positions $[\max(0, j - 1),\ \min(n - 1, j + 1)]$ (at most $3$ consecutive positions).

Return the **minimum number of additional bulbs** needed so that every position from `0` to `n - 1` is illuminated by at least one bulb.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`lights = [0, 0, 0, 0]`)
- **Input:** `lights = [0, 0, 0, 0]`
- **Output:** `2`
- **Visual Walkthrough:**
  ```text
  Position:   0    1    2    3
  Existing:   0    0    0    0      -> Dark cells: [0, 1, 2, 3] (length = 4)
  Add #1 @ 1: [ *    #    * ]  .    -> Covers [0, 1, 2]
  Add #2 @ 3:   .    .  [ *    # ]  -> Covers [2, 3]
  ```
- **Explanation:** No existing bulbs are working, forming one contiguous unlit segment of length `4`. Each new bulb covers at most `3` positions, so $\lceil 4 / 3 \rceil = 2$ bulbs are required.

---

### Example 2 (`lights = [0, 0, 0, 2, 0]`)
- **Input:** `lights = [0, 0, 0, 2, 0]`
- **Output:** `1`
- **Visual Walkthrough:**
  ```text
  Position:   0    1    2    3    4
  Existing:   0    0    0   (2)   0
  Bulb @ 3:   .  [ *    *    *    * ]   -> Range [3-2, 3+2] = [1, 4] already lit!
  Remaining:  0                         -> Dark segment: [0] (length = 1)
  Add #1 @ 0: [#    *]  .    .    .     -> Covers [0, 1] (or place @ 1 to cover [0, 1, 2])
  ```
- **Explanation:** The working bulb at index `3` covers `[1, 4]`. Only index `0` remains dark, requiring $\lceil 1 / 3 \rceil = 1$ additional bulb.

---

### Example 3 (`lights = [0, 0, 1, 0, 0, 0, 1, 0, 0]`)
- **Input:** `lights = [0, 0, 1, 0, 0, 0, 1, 0, 0]`
- **Output:** `3`
- **Visual Walkthrough:**
  ```text
  Position:   0   1   2   3   4   5   6   7   8
  Existing:   0   0  (1)  0   0   0  (1)  0   0
  Lit mask:   _  [L   L   L]  _  [L   L   L]  _
  Dark gaps: [0]             [4]             [8]
  ```
- **Explanation:** Notice there are three separate dark gaps (`[0]`, `[4]`, `[8]`), each separated by `3` already-lit positions. Because a new bulb has radius `1` (width `3`), it cannot bridge across a `3`-cell lit zone. Hence each dark gap needs its own bulb: $1 + 1 + 1 = 3$.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array length ($n$) | $1 \le n \le 10^5$ | $\mathcal{O}(n^2)$ direct interval marking will **TLE** when many bulbs have large radii. We need $\mathcal{O}(n)$ or $\mathcal{O}(n \log n)$. |
| Bulb range (`lights[i]`) | $0 \le \text{lights}[i] \le n$ | Ranges stay small enough that `i + lights[i] + 1 <= 2n + 1 <= 200,001`, fitting safely inside signed `32`-bit `int`. |
| Minimum answer | $0$ | When existing bulbs already illuminate `[0 .. n - 1]`. |
| Maximum answer | $\lceil n / 3 \rceil$ | When `lights` is all zeros, placing a bulb every `3` slots covers `[0 .. n - 1]`. |

---

## 4. Visual Architecture: Difference Array + Contiguous Dark Segments

We split the problem into two clean $\mathcal{O}(n)$ phases:

### Phase 1: Range Marking in $\mathcal{O}(1)$ Per Bulb via Difference Array
Instead of looping over every cell in $[\text{left}, \text{right}]$ for every bulb, allocate `diff` of size `n + 1`:
- For each `i` with `v = lights[i] > 0`:
  - `left = max(0, i - v)`
  - `right = min(n - 1, i + v)`
  - Add `+1` at `diff[left]` (illumination starts at `left`)
  - Subtract `-1` at `diff[right + 1]` (illumination ends right after `right`)

When we run a prefix sum `active += diff[i]`, any index `i` with `active > 0` is already lit, and `active == 0` is dark.

```text
  lights = [0, 0, 0, 2, 0]   (n = 5)
  Index:     0    1    2    3    4    5(sentinel)
  diff[]:  [ 0,  +1,   0,   0,   0,  -1 ]
             |    |    |    |    |
  prefix:    0    1    1    1    1
  State:   DARK  LIT  LIT  LIT  LIT
```

### Phase 2: Why Every Dark Segment Is Independent ($\lceil \text{len} / 3 \rceil$)
Every existing bulb with `v >= 1` covers at least `2` cells at a boundary (e.g., index `0` and `1`) or `3` cells in the interior (`j - 1`, `j`, `j + 1`). Therefore:
1. Two distinct dark segments are always separated by **at least `3` lit cells**.
2. A new bulb has radius `1` (maximum span = `3` consecutive indices). It can **never** stretch from one dark segment across `3` lit cells to help cover the next dark segment!
3. Inside a single contiguous dark segment of length $L$:
   - The leftmost uncovered index `s` is best covered by placing a bulb at `s + 1`, covering `{s, s + 1, s + 2}` (`3` cells at once).
   - Repeating greedily consumes `3` dark cells per bulb, so the exact minimum for a segment of length $L$ is:
     $$\left\lceil \frac{L}{3} \right\rceil = \frac{L + 2}{3} \quad (\text{integer division})$$

---

## 5. Flowchart of Optimal $\mathcal{O}(n)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: minLights(lights)"]) --> Init["n = lights.length; diff = array of size n + 1 filled with 0"]
    Init --> Loop1{"For i = 0 to n - 1"}
    Loop1 -- "Next i" --> CheckV{"lights[i] > 0?"}
    CheckV -- "No" --> Loop1
    CheckV -- "Yes" --> Mark["left = max(0, i - lights[i]); right = min(n - 1, i + lights[i]); diff[left] += 1; diff[right + 1] -= 1"] --> Loop1

    Loop1 -- "Done" --> Init2["active = 0, unlitLen = 0, extraBulbs = 0"]
    Init2 --> Loop2{"For i = 0 to n - 1"}
    Loop2 -- "Next i" --> Pref["active += diff[i]"]
    Pref --> IsDark{"active == 0?"}
    IsDark -- "Yes" --> IncLen["unlitLen += 1"] --> Loop2
    IsDark -- "No" --> HasGap{"unlitLen > 0?"}
    HasGap -- "Yes" --> AddGap["extraBulbs += (unlitLen + 2) / 3; unlitLen = 0"] --> Loop2
    HasGap -- "No" --> Loop2

    Loop2 -- "Done" --> Tail{"unlitLen > 0?"}
    Tail -- "Yes" --> AddTail["extraBulbs += (unlitLen + 2) / 3"] --> Ret(["Return extraBulbs"])
    Tail -- "No" --> Ret

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Mark fill:#6A1B9A,stroke:#4A148C,color:#fff
    style AddGap fill:#2E7D32,stroke:#1B5E20,color:#fff
    style AddTail fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace Table

Let's trace **`lights = [0, 0, 0, 0, 1, 0, 0, 0, 0]`** ($n = 9$).

### Phase 1: Building `diff`
- Only `i = 4` has `lights[4] = 1 > 0`.
- `left = max(0, 4 - 1) = 3`, `right = min(8, 4 + 1) = 5`.
- `diff[3] += 1`, `diff[6] -= 1`.
- Resulting `diff` (`0..9`): `[0, 0, 0, +1, 0, 0, -1, 0, 0, 0]`.

### Phase 2: Prefix Sum & Dark-Segment Flush

| Index `i` | `diff[i]` | `active` | Cell Status | `unlitLen` (after `i`) | Bulbs Flushed `(L + 2) / 3` | Running `extraBulbs` |
| :-: | :-: | :-: | :---: | :-: | :-: | :-: |
| `0` | `0` | `0` | DARK | `1` | — | `0` |
| `1` | `0` | `0` | DARK | `2` | — | `0` |
| `2` | `0` | `0` | DARK | `3` | — | `0` |
| `3` | `+1` | `1` | LIT | reset to `0` | `(3 + 2) / 3 = 1` | `1` |
| `4` | `0` | `1` | LIT | `0` | — | `1` |
| `5` | `0` | `1` | LIT | `0` | — | `1` |
| `6` | `-1` | `0` | DARK | `1` | — | `1` |
| `7` | `0` | `0` | DARK | `2` | — | `1` |
| `8` | `0` | `0` | DARK | `3` | — | `1` |
| **End** | — | — | Flush tail | — | `(3 + 2) / 3 = 1` | **`2`** |

Final Answer: **`2`** (place extra bulbs at index `1` covering `[0..2]` and index `7` covering `[6..8]`).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Exhaustive Subset Search ($\mathcal{O}(2^n \cdot n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** First mark all positions covered by existing bulbs in `lit[]`. Then try every subset of the $n$ positions to place radius-`1` bulbs (via bitmask or backtracking), check if all $n$ positions are covered, and record the minimum subset size.
- **Why it fails:** Exponential $\mathcal{O}(2^n \cdot n)$ explodes immediately beyond $n = 20$.
- **Pseudocode:**
```text
function minLights_Naive(lights):
    n = len(lights)
    baseLit = markExisting(lights)       // O(n^2)
    best = n

    function dfs(idx, usedBulbs, curLit):
        if idx == n:
            if allTrue(curLit):
                best = min(best, usedBulbs)
            return
        // Choice 1: skip placing a bulb at idx
        dfs(idx + 1, usedBulbs, curLit)
        // Choice 2: place a radius-1 bulb at idx
        nextLit = copy(curLit)
        markRange(nextLit, max(0, idx - 1), min(n - 1, idx + 1))
        dfs(idx + 1, usedBulbs + 1, nextLit)

    dfs(0, 0, baseLit)
    return best
```

---

### Method 2: Better — Direct Marking + Greedy Jump ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Recognize the greedy property: scan left-to-right; whenever position `i` is dark, placing a bulb at `min(n - 1, i + 1)` covers `[i, min(n - 1, i + 2)]`, so we add `1` bulb and jump straight to `i + 3`.
- **Bottleneck:** Marking `[i - v, i + v]` one index at a time with an inner loop still costs $\mathcal{O}(n^2)$ worst-case when many bulbs have `lights[i] ≈ n`.
- **Pseudocode:**
```text
function minLights_Better(lights):
    n = len(lights)
    lit = [false] * n

    // Step 1: Direct marking -> O(n^2) worst case
    for i from 0 to n - 1:
        if lights[i] > 0:
            left = max(0, i - lights[i])
            right = min(n - 1, i + lights[i])
            for j from left to right:
                lit[j] = true

    // Step 2: Greedy left-to-right scan
    ans = 0
    i = 0
    while i < n:
        if not lit[i]:
            ans += 1
            i += 3        // bulb at i + 1 covers i, i + 1, i + 2
        else:
            i += 1
    return ans
```

---

### Method 3: Pro — Difference Array + Contiguous Dark-Segment Formula ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Replace the $\mathcal{O}(n)$ inner marking loop with two $\mathcal{O}(1)$ boundary updates on a difference array `diff[n + 1]`. Then sweep left-to-right once to track `active` illumination count and accumulate `(unlitLen + 2) / 3` for each contiguous dark stretch.
- **Pseudocode:**
```text
function minLights_Pro(lights):
    n = len(lights)
    diff = [0] * (n + 1)

    // Phase 1: Record coverage intervals in O(1) each
    for i from 0 to n - 1:
        if lights[i] > 0:
            left = max(0, i - lights[i])
            right = min(n - 1, i + lights[i])
            diff[left] += 1
            diff[right + 1] -= 1

    // Phase 2: Prefix sum + greedy ceiling per contiguous dark run
    active = 0
    unlitLen = 0
    extraBulbs = 0

    for i from 0 to n - 1:
        active += diff[i]
        if active == 0:
            unlitLen += 1
        else if unlitLen > 0:
            extraBulbs += (unlitLen + 2) / 3
            unlitLen = 0

    if unlitLen > 0:
        extraBulbs += (unlitLen + 2) / 3

    return extraBulbs
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public int minLights(int[] lights) {
        int n = lights.length;

        // Step 1: Create a difference array of size n + 1 to mark intervals in O(1)
        int[] diff = new int[n + 1];

        // Step 2: Register each working bulb's illumination range [left, right]
        for (int i = 0; i < n; i++) {
            int radius = lights[i];
            if (radius > 0) {
                int left = Math.max(0, i - radius);          // Clamp left boundary to 0
                int right = Math.min(n - 1, i + radius);     // Clamp right boundary to n - 1
                diff[left] += 1;                             // Illumination starts at 'left'
                diff[right + 1] -= 1;                        // Illumination ends after 'right'
            }
        }

        // Step 3: Sweep prefix sum across the road to find contiguous dark segments
        int activeLights = 0;   // Number of existing bulbs currently illuminating index i
        int unlitRun = 0;       // Length of the current contiguous dark segment
        int extraBulbs = 0;     // Total new radius-1 bulbs required

        for (int i = 0; i < n; i++) {
            activeLights += diff[i]; // Update running coverage count at position i

            if (activeLights == 0) {
                // Position i is dark; extend the current unlit segment
                unlitRun++;
            } else {
                // Position i is lit; flush any preceding dark segment
                if (unlitRun > 0) {
                    extraBulbs += (unlitRun + 2) / 3; // ceil(unlitRun / 3)
                    unlitRun = 0;
                }
            }
        }

        // Step 4: Flush a trailing dark segment if the road ends in darkness
        if (unlitRun > 0) {
            extraBulbs += (unlitRun + 2) / 3;
        }

        return extraBulbs;
    }
}
```

---

### Python 3

```python
class Solution:
    def minLights(self, lights: list[int]) -> int:
        n = len(lights)

        # Step 1: Allocate a difference array of size n + 1 for O(1) range updates
        diff = [0] * (n + 1)

        # Step 2: Add +1 at interval start and -1 right after interval end for each working bulb
        for i, radius in enumerate(lights):
            if radius > 0:
                left = max(0, i - radius)          # Clamp left boundary to road start (0)
                right = min(n - 1, i + radius)     # Clamp right boundary to road end (n - 1)
                diff[left] += 1                    # Coverage begins at 'left'
                diff[right + 1] -= 1               # Coverage stops after 'right'

        # Step 3: Sweep left-to-right computing prefix sums and counting dark stretches
        active_lights = 0   # Number of working bulbs covering current index
        unlit_run = 0       # Length of current consecutive dark positions
        extra_bulbs = 0     # Minimum additional radius-1 bulbs needed

        for i in range(n):
            active_lights += diff[i]  # Running sum yields active bulb count at i

            if active_lights == 0:
                # Current position is dark; grow the dark segment
                unlit_run += 1
            elif unlit_run > 0:
                # Hit a lit cell after a dark segment -> place ceil(unlit_run / 3) bulbs
                extra_bulbs += (unlit_run + 2) // 3
                unlit_run = 0

        # Step 4: Handle any dark segment reaching the end of the road
        if unlit_run > 0:
            extra_bulbs += (unlit_run + 2) // 3

        return extra_bulbs
```

---

### C

```c
#include <stdlib.h>

int minLights(int* lights, int lightsSize) {
    int n = lightsSize;

    // Step 1: Zero-initialized difference array of size n + 1
    int* diff = (int*)calloc((size_t)(n + 1), sizeof(int));

    // Step 2: Record each existing bulb's illuminated interval [left, right]
    for (int i = 0; i < n; i++) {
        int radius = lights[i];
        if (radius > 0) {
            int left = i - radius;
            if (left < 0) left = 0;                  // Clamp left boundary to 0

            int right = i + radius;
            if (right > n - 1) right = n - 1;        // Clamp right boundary to n - 1

            diff[left] += 1;                         // Start illuminating at 'left'
            diff[right + 1] -= 1;                    // Stop illuminating after 'right'
        }
    }

    // Step 3: Compute prefix sum to detect dark segments and sum ceil(len / 3)
    int activeLights = 0;   // Count of working bulbs covering position i
    int unlitRun = 0;       // Length of current contiguous unlit gap
    int extraBulbs = 0;     // Total additional bulbs needed

    for (int i = 0; i < n; i++) {
        activeLights += diff[i];

        if (activeLights == 0) {
            // Position i is uncovered; extend dark streak
            unlitRun++;
        } else if (unlitRun > 0) {
            // Closed a dark streak; each bulb covers up to 3 positions
            extraBulbs += (unlitRun + 2) / 3;
            unlitRun = 0;
        }
    }

    // Step 4: Flush trailing unlit segment if present
    if (unlitRun > 0) {
        extraBulbs += (unlitRun + 2) / 3;
    }

    // Step 5: Free dynamically allocated difference array before returning
    free(diff);
    return extraBulbs;
}
```

---

### C++

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
public:
    int minLights(vector<int>& lights) {
        int n = static_cast<int>(lights.size());

        // Step 1: Difference array of size n + 1 to mark all intervals in O(1) per bulb
        vector<int> diff(n + 1, 0);

        // Step 2: Populate difference events for every working bulb (lights[i] > 0)
        for (int i = 0; i < n; i++) {
            int radius = lights[i];
            if (radius > 0) {
                int left = max(0, i - radius);       // Clamp start to index 0
                int right = min(n - 1, i + radius);  // Clamp end to index n - 1
                diff[left] += 1;                     // Begin illumination
                diff[right + 1] -= 1;                // End illumination
            }
        }

        // Step 3: Prefix-sum pass to accumulate bulbs needed per dark gap
        int activeLights = 0;   // Active existing bulbs covering position i
        int unlitRun = 0;       // Current consecutive unlit count
        int extraBulbs = 0;     // Minimum additional bulbs required

        for (int i = 0; i < n; i++) {
            activeLights += diff[i];

            if (activeLights == 0) {
                // Dark cell -> extend current unlit run
                unlitRun++;
            } else if (unlitRun > 0) {
                // Lit cell ends dark run -> accumulate ceil(unlitRun / 3)
                extraBulbs += (unlitRun + 2) / 3;
                unlitRun = 0;
            }
        }

        // Step 4: Handle dark segment extending to the end of the road
        if (unlitRun > 0) {
            extraBulbs += (unlitRun + 2) / 3;
        }

        return extraBulbs;
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int MinLights(int[] lights) {
        int n = lights.Length;

        // Step 1: Difference array of size n + 1 to accumulate range updates in O(n)
        int[] diff = new int[n + 1];

        // Step 2: Register the [left, right] span for every existing working bulb
        for (int i = 0; i < n; i++) {
            int radius = lights[i];
            if (radius > 0) {
                int left = Math.Max(0, i - radius);      // Clamp to left end
                int right = Math.Min(n - 1, i + radius); // Clamp to right end
                diff[left] += 1;                         // Illumination enters at 'left'
                diff[right + 1] -= 1;                    // Illumination exits after 'right'
            }
        }

        // Step 3: Sweep prefix sum to identify dark segments and add ceil(len / 3)
        int activeLights = 0;   // Working bulbs illuminating current index
        int unlitRun = 0;       // Length of current contiguous unlit run
        int extraBulbs = 0;     // Minimum extra bulbs required

        for (int i = 0; i < n; i++) {
            activeLights += diff[i];

            if (activeLights == 0) {
                // Unlit position; extend dark gap length
                unlitRun++;
            } else if (unlitRun > 0) {
                // Lit position ends the gap; flush ceil(unlitRun / 3) bulbs
                extraBulbs += (unlitRun + 2) / 3;
                unlitRun = 0;
            }
        }

        // Step 4: Flush any remaining dark segment at the right boundary
        if (unlitRun > 0) {
            extraBulbs += (unlitRun + 2) / 3;
        }

        return extraBulbs;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number[]} lights
 * @return {number}
 */
var minLights = function(lights) {
    const n = lights.length;

    // Step 1: Typed difference array of size n + 1 for fast O(1) interval updates
    const diff = new Int32Array(n + 1);

    // Step 2: Mark the illuminated range [left, right] for each working bulb
    for (let i = 0; i < n; i++) {
        const radius = lights[i];
        if (radius > 0) {
            const left = Math.max(0, i - radius);       // Clamp to 0
            const right = Math.min(n - 1, i + radius);  // Clamp to n - 1
            diff[left] += 1;                            // Start coverage at 'left'
            diff[right + 1] -= 1;                       // Stop coverage after 'right'
        }
    }

    // Step 3: Sweep prefix sums to count consecutive dark stretches
    let activeLights = 0;   // Number of existing bulbs covering position i
    let unlitRun = 0;       // Current contiguous unlit segment length
    let extraBulbs = 0;     // Total new radius-1 bulbs needed

    for (let i = 0; i < n; i++) {
        activeLights += diff[i];

        if (activeLights === 0) {
            // Current cell is unlit; extend the dark stretch
            unlitRun++;
        } else if (unlitRun > 0) {
            // Lit cell ends the dark stretch; add ceil(unlitRun / 3)
            extraBulbs += ((unlitRun + 2) / 3) | 0;
            unlitRun = 0;
        }
    }

    // Step 4: Flush a trailing dark segment if one reaches index n - 1
    if (unlitRun > 0) {
        extraBulbs += ((unlitRun + 2) / 3) | 0;
    }

    return extraBulbs;
};
```

---

### TypeScript

```typescript
function minLights(lights: number[]): number {
    const n: number = lights.length;

    // Step 1: Difference array of size n + 1 to mark illumination ranges in O(1)
    const diff = new Int32Array(n + 1);

    // Step 2: Register [left, right] coverage for every active bulb (lights[i] > 0)
    for (let i = 0; i < n; i++) {
        const radius: number = lights[i];
        if (radius > 0) {
            const left: number = Math.max(0, i - radius);       // Clamp left bound to 0
            const right: number = Math.min(n - 1, i + radius);  // Clamp right bound to n - 1
            diff[left] += 1;                                    // Illumination enters at 'left'
            diff[right + 1] -= 1;                               // Illumination exits after 'right'
        }
    }

    // Step 3: Prefix-sum sweep over [0 .. n - 1] to sum ceil(gap / 3) per dark gap
    let activeLights: number = 0;   // Existing bulbs covering current index i
    let unlitRun: number = 0;       // Length of current contiguous unlit run
    let extraBulbs: number = 0;     // Minimum additional radius-1 bulbs needed

    for (let i = 0; i < n; i++) {
        activeLights += diff[i];

        if (activeLights === 0) {
            // Position i is not lit; increment dark run length
            unlitRun++;
        } else if (unlitRun > 0) {
            // Lit position closes the dark run; compute integer ceil(unlitRun / 3)
            extraBulbs += ((unlitRun + 2) / 3) | 0;
            unlitRun = 0;
        }
    }

    // Step 4: Flush trailing unlit segment at the end of the road
    if (unlitRun > 0) {
        extraBulbs += ((unlitRun + 2) / 3) | 0;
    }

    return extraBulbs;
}
```

---

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}(n)$ | One pass over `lights` to fill `diff` ($\mathcal{O}(1)$ per bulb), followed by one linear sweep over `0 .. n - 1` to compute prefix sums and flush dark gaps. |
| **Space Complexity** | $\mathcal{O}(n)$ | Single difference array `diff` of length `n + 1`. |

---

## 10. Edge Cases & Common Pitfalls

1. **Treating `lights[i] == 0` as a Bulb of Radius `0`:**
   - **Pitfall:** Updating `diff[i]++` and `diff[i + 1]--` when `lights[i] == 0` mistakenly marks position `i` as illuminated!
   - **Fix:** Only register an interval when `lights[i] > 0`.
2. **Array Index Out of Bounds on `diff[right + 1]`:**
   - **Pitfall:** Allocating `diff` of size `n` instead of `n + 1` causes an out-of-bounds crash when `right == n - 1`.
   - **Fix:** Always allocate `diff` with size `n + 1` (and clamp `right` to `n - 1`).
3. **Forgetting the Trailing Dark Segment:**
   - **Pitfall:** Only flushing `(unlitRun + 2) / 3` inside the loop when hitting a lit cell silently drops any dark segment at the end of the road (`[0, 0, 0, 0]`).
   - **Fix:** Always check `if (unlitRun > 0)` after the loop finishes.
4. **Confusing Radius with Diameter:**
   - **Pitfall:** Dividing `unlitRun` by `1` or `2` instead of `3`.
   - **Fix:** A bulb of radius `1` placed at `j` illuminates `{j - 1, j, j + 1}` — **`3` positions**, hence `(unlitRun + 2) / 3`.

---

## 11. Key Takeaways & Interview Tips

- Whenever a problem gives many overlapping 1D intervals `[i - r, i + r]` and asks which indices are covered (`0` vs `> 0`), reach immediately for a **Difference Array + Prefix Sum** to eliminate the $\mathcal{O}(n^2)$ marking bottleneck.
- Explaining *why* contiguous dark segments are independent (every lit island has width $\ge 2$ at boundaries and $\ge 3$ inside, never allowing a radius-`1` bulb to bridge two dark gaps) is the cleanest mathematical justification you can give an interviewer.
- In interviews, check whether `lights` can be modified in-place? No — even if you overwrite `lights`, `lights[i]` can still refer to cells ahead before you process them, so keeping a clean `diff[n + 1]` array (`~400 KB` for $n = 10^5$) is both safer and clearer.
