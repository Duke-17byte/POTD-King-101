# Bulb Switcher (LeetCode 319)

> **Date:** 24-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Bulb Switcher](https://leetcode.com/problems/bulb-switcher/description/?envType=daily-question&envId=2026-12-24)  
> **Topics:** `Math` · `Number Theory` · `Brainteaser`  
> **Optimal Complexity:** $\mathcal{O}(1)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

There are `n` bulbs initially **off** (`[off, off, ..., off]`). You perform `n` rounds:
- **Round 1:** Turn **on** every bulb (multiples of `1`).
- **Round 2:** Toggle every `2`-nd bulb (`2, 4, 6, ...`).
- **Round 3:** Toggle every `3`-rd bulb (`3, 6, 9, ...`).
- **Round `i`:** Toggle every `i`-th bulb (`i, 2i, 3i, ...`).
- **Round `n`:** Toggle only the `n`-th bulb.

Return **how many bulbs remain on** after all `n` rounds.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`n = 3`)
- **Input:** `n = 3`
- **Output:** `1`
- **Round-by-Round Visual:**
  ```text
  Start   : [ OFF, OFF, OFF ]
  Round 1 : [  ON,  ON,  ON ]   (toggle multiples of 1: #1, #2, #3)
  Round 2 : [  ON, OFF,  ON ]   (toggle multiples of 2: #2)
  Round 3 : [  ON, OFF, OFF ]   (toggle multiples of 3: #3)
  ─────────────────────────────────────────────────────────────────
  Final   : Bulb #1 is ON  ---> Answer = 1
  ```

---

### Example 2 (`n = 0`)
- **Input:** `n = 0`
- **Output:** `0`
- **Explanation:** Zero bulbs exist, so `0` bulbs remain on.

---

### Example 3 (`n = 9` — Spot the Pattern!)
- **Input:** `n = 9`
- **Output:** `3`
- **Final Bulb States for `1..9`:**
  ```text
  Bulb #:    1    2    3    4    5    6    7    8    9
  State :   ON   off  off   ON  off  off  off  off   ON
             ▲              ▲                        ▲
            1^2            2^2                      3^2
  ```
  - Only bulbs **`1`, `4`, and `9`** remain **ON** — notice they are **all the perfect squares $\le 9$**!

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Number of bulbs ($n$) | $0 \le n \le 10^9$ | Direct simulation allocates $10^9$ elements (**MLE**) and performs $\sum_{i=1}^n \lfloor n/i \rfloor \approx n \ln n \approx 2 \times 10^{10}$ toggles (**TLE**)! |
| Edge Value | $n = 0$ | Must cleanly return `0` without negative indices or division by zero. |
| Large Integer Safety | $\sqrt{10^9} \approx 31\,622.78$ | Fits inside 32-bit `int`; IEEE-754 `double` is exact for integers up to $9 \times 10^{15}$, so `(int)sqrt(n)` has zero precision error up to $10^9$. |

---

## 4. Visual Architecture: Why Only Perfect Squares Stay ON!

Ask one crisp question about bulb number $b$ ($1 \le b \le n$):
1. Bulb $b$ starts **OFF**, so it ends **ON** if and only if it is toggled an **odd** number of times.
2. Round $i$ toggles bulb $b$ if and only if $b$ is a multiple of $i$ — meaning **$i$ is a positive divisor of $b$**!
3. Therefore:
   $$\text{Bulb } b \text{ ends ON} \iff b \text{ has an ODD number of divisors!}$$

Now look at how divisors always come in pairs $(d, b/d)$:

```text
  Non-Square: b = 12 (6 divisors -> EVEN -> OFF)
  ┌─── 1  ×  12 ───┐
  ├─── 2  ×   6 ───┤   Every pair contributes 2 distinct divisors!
  └─── 3  ×   4 ───┘   Total toggles = 2 + 2 + 2 = 6 (EVEN -> OFF)

  Perfect Square: b = 9 (3 divisors -> ODD -> ON!)
  ┌─── 1  ×   9 ───┐   Contributes 2 distinct divisors (1, 9)
  └─── 3  ×   3 ───┘   Paired WITH ITSELF -> contributes only 1 divisor (3)!
                       Total toggles = 2 + 1 = 3 (ODD -> ON!)
```

### Closing the Proof
- Whenever $b$ is **not** a perfect square, every factor pair $(d, b/d)$ has $d \neq b/d$, so total divisors are always **even** $\implies$ **OFF**.
- Whenever $b = k^2$ **is** a perfect square, every factor pair except $(k, k)$ contributes $2$ divisors, while $(k, k)$ contributes $1$ divisor $\implies$ total divisors are **odd** $\implies$ **ON**.
- Hence, we simply count how many positive integers $k$ satisfy $k^2 \le n$:
  $$1^2, \; 2^2, \; 3^2, \; \dots, \; \lfloor \sqrt{n} \rfloor^2 \le n \implies \text{Answer} = \lfloor \sqrt{n} \rfloor$$

---

## 5. Flowchart (Mathematical Reduction & No-`sqrt` Fallback)

```mermaid
flowchart TD
    Start(["Start: bulbSwitch(n)"]) --> Base{"n == 0?"}
    Base -- "Yes" --> Ret0(["Return 0"])
    Base -- "No" --> Formula["Only bulbs k^2 <= n have odd divisor count"]
    Formula --> Choice{"Using built-in sqrt?"}
    Choice -- "Yes (O(1))" --> Sqrt(["Return floor(sqrt(n))"])
    Choice -- "No (O(log n) Binary Search)" --> BSearch["lo = 1, hi = min(n, 46340), ans = 0<br/>While lo <= hi:<br/>mid = lo + (hi - lo)/2<br/>If mid <= n / mid: ans = mid, lo = mid + 1<br/>Else: hi = mid - 1"]
    BSearch --> RetB(["Return ans"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Sqrt fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret0 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetB fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. Step-by-Step Simulation Table (`n = 10`)

Tracing every bulb `b` from `1` to `10` across rounds `1..10`:

| Bulb `b` | Rounds That Toggle `b` (Divisors of `b`) | Toggle Count | Parity | Final State | Perfect Square? |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **`1`** | `{1}` | `1` | **Odd** | **ON** | Yes ($1^2$) |
| `2` | `{1, 2}` | `2` | Even | off | No |
| `3` | `{1, 3}` | `2` | Even | off | No |
| **`4`** | `{1, 2, 4}` | `3` | **Odd** | **ON** | Yes ($2^2$) |
| `5` | `{1, 5}` | `2` | Even | off | No |
| `6` | `{1, 2, 3, 6}` | `4` | Even | off | No |
| `7` | `{1, 7}` | `2` | Even | off | No |
| `8` | `{1, 2, 4, 8}` | `4` | Even | off | No |
| **`9`** | `{1, 3, 9}` | `3` | **Odd** | **ON** | Yes ($3^2$) |
| `10` | `{1, 2, 5, 10}` | `4` | Even | off | No |

Total **ON** bulbs for `n = 10`: **`3`** (`1, 4, 9`), matching $\lfloor \sqrt{10} \rfloor = 3$.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Simulate Every Round Directly ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space — TLE & MLE)
- **Concept:** Create a boolean array of size `n + 1` initialized to `false`. For each round `r` from `1` to `n`, toggle every multiple `r, 2r, 3r, ... <= n`.
- **Why it fails:** Total toggles follow the Harmonic Series $\sum_{r=1}^n \lfloor n/r \rfloor \approx n \ln n$, which exceeds $2 \times 10^{10}$ operations and $1$ GB RAM at $n = 10^9$.
- **Pseudocode:**
```text
function bulbSwitch_Naive(n):
    on = boolean array[n + 1] initialized false
    for r from 1 to n:
        for b = r to n step r:
            on[b] = NOT on[b]
    return count of true in on[1..n]
```

---

### Method 2: Better — Count Divisors per Bulb ($\mathcal{O}(n \sqrt{n})$ Time, $\mathcal{O}(1)$ Space — TLE)
- **Concept:** Eliminate the $\mathcal{O}(n)$ boolean array by checking whether each `b` in `1..n` has an odd number of divisors.
- **Pseudocode:**
```text
function bulbSwitch_Divisors(n):
    ans = 0
    for b from 1 to n:
        divs = 0
        for d from 1 while d * d <= b:
            if b % d == 0:
                divs += (d * d == b ? 1 : 2)
        if divs % 2 == 1:
            ans += 1
    return ans
```

---

### Method 3: Square Counting ($\mathcal{O}(\sqrt{n})$ Time, $\mathcal{O}(1)$ Space — Passes!)
- **Concept:** Directly count integers `k >= 1` such that `k * k <= n`.
- **Pseudocode:**
```text
function bulbSwitch_SquareLoop(n):
    k = 1
    while k <= n / k:     // Avoids k * k integer overflow!
        k += 1
    return k - 1
```

---

### Method 4: Interview Follow-Up (No Built-in `sqrt`) — Integer Binary Search ($\mathcal{O}(\log n)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** If an interviewer asks for $\lfloor \sqrt{n} \rfloor$ **without** `sqrt()`, binary search `k` in `[1 .. min(n, 46340)]` using `mid <= n / mid` (overflow-free!).
- **Pseudocode:**
```text
function bulbSwitch_BinarySearch(n):
    if n == 0: return 0
    lo = 1, hi = min(n, 46340), ans = 1
    while lo <= hi:
        mid = lo + (hi - lo) / 2
        if mid <= n / mid:
            ans = mid
            lo = mid + 1
        else:
            hi = mid - 1
    return ans
```

---

### Method 5: Pro — Exact Integer Square Root Closed Form ($\mathcal{O}(1)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** Directly evaluate $\lfloor \sqrt{n} \rfloor$ using exact integer square root (`math.isqrt` in Python) or hardware `sqrt(n)` (exact in 53-bit IEEE-754 `double` for all $n \le 10^9$).
- **Pseudocode:**
```text
function bulbSwitch_Pro(n):
    return floor(sqrt(n))
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public int bulbSwitch(int n) {
        // Only perfect squares <= n have an odd number of divisors; cast truncates floor
        return (int) Math.sqrt(n);
    }
}
```

---

### Python 3

```python
import math


class Solution:
    def bulbSwitch(self, n: int) -> int:
        # math.isqrt computes exact floor(sqrt(n)) using pure integer arithmetic
        return math.isqrt(n)
```

---

### C

```c
#include <math.h>

int bulbSwitch(int n) {
    // IEEE-754 double is exact for all integers up to 2^53, safely covering n <= 10^9
    return (int)sqrt((double)n);
}
```

---

### C++

```cpp
#include <cmath>

class Solution {
public:
    int bulbSwitch(int n) {
        // Count of bulbs left ON equals count of perfect squares <= n: floor(sqrt(n))
        return static_cast<int>(std::sqrt(static_cast<double>(n)));
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int BulbSwitch(int n) {
        // Truncate Math.Sqrt(n) to obtain floor(sqrt(n)) in O(1) time
        return (int)Math.Sqrt(n);
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number} n
 * @return {number}
 */
var bulbSwitch = function(n) {
    // Number of perfect squares <= n equals Math.floor(Math.sqrt(n))
    return Math.floor(Math.sqrt(n));
};
```

---

### TypeScript

```typescript
function bulbSwitch(n: number): number {
    // Return floor(sqrt(n)), counting perfect squares in [1 .. n]
    return Math.floor(Math.sqrt(n));
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Space Complexity | Handles $n = 10^9$? |
| :--- | :--- | :--- | :---: |
| **Round-by-Round Simulation** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(n)$ | No (TLE / MLE) |
| **Per-Bulb Divisor Count** | $\mathcal{O}(n \sqrt{n})$ | $\mathcal{O}(1)$ | No (TLE) |
| **Count Perfect Squares Loop** | $\mathcal{O}(\sqrt{n})$ | $\mathcal{O}(1)$ | Yes |
| **Binary Search (No `sqrt`)** | $\mathcal{O}(\log n)$ | $\mathcal{O}(1)$ | Yes |
| **Closed-Form $\lfloor\sqrt{n}\rfloor$ (Pro)** | **$\mathcal{O}(1)$** | **$\mathcal{O}(1)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`n = 0`** | Initializing a loop `ans = 1` or dividing by `0` breaks on `n = 0`. | `sqrt(0)` cleanly returns `0` in all languages. |
| **Squares and neighbors (`k^2 - 1`, `k^2`, `k^2 + 1`)** | Fear of `sqrt(9)` returning `2.9999999999999996` and truncating to `2`. | IEEE-754 hardware `sqrt` rounds to nearest representable `double`; exact integer roots (`<= 2^53`) represent cleanly without underflow. For huge 64-bit numbers ($> 2^{53}$), use `math.isqrt` or integer binary search (`mid <= n / mid`). |
| **`k * k` overflow in binary search / loop** | In 32-bit `int`, `46341 * 46341` overflows `2^31 - 1` (`2,147,483,647`). | Use `mid <= n / mid` (or `long long` / `long`) whenever implementing `sqrt` manually. |

---

## 11. Key Takeaways

1. **Swap perspectives from "rounds" to "bulbs":** Tracking every round touches $\mathcal{O}(n \log n)$ states, whereas asking "how many times is bulb `b` toggled?" immediately reveals divisor counting!
2. **Factor pairing turns parity into geometry:** Divisors always pair $(d, b/d)$, so an odd count exists **if and only if** one pair collapses to $d = b/d \iff b = d^2$.
3. **Know both $\mathcal{O}(1)$ `sqrt` and $\mathcal{O}(\log n)$ binary search:** In live interviews, expect the follow-up *"Great, now write it without calling `Math.sqrt`."* Keeping `mid <= n / mid` ready earns an instant pass!
