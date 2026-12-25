# Bulb Switcher II (LeetCode 672)

> **Date:** 25-12-2026  
> **Difficulty:** Medium  
> **Platform:** LeetCode (POTD)  
> **Link:** [Bulb Switcher II](https://leetcode.com/problems/bulb-switcher-ii/description/?envType=daily-question&envId=2026-12-25)  
> **Topics:** `Math` · `Bit Manipulation` · `Breadth-First Search` · `Linear Algebra over F2`  
> **Optimal Complexity:** $\mathcal{O}(1)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

There is a room with `n` bulbs numbered `1` to `n`, all initially turned **on** (`1`). Four buttons are available, and you will make **exact `presses` total button presses** (repeating buttons is allowed):

1. **Button 1 (All):** Flips every bulb (`1, 2, 3, 4, ...`).
2. **Button 2 (Even):** Flips every even-labeled bulb (`2, 4, 6, ...`).
3. **Button 3 (Odd):** Flips every odd-labeled bulb (`1, 3, 5, ...`).
4. **Button 4 (`3k + 1`):** Flips bulbs `1, 4, 7, 10, ...` (`i % 3 == 1` in 1-based numbering).

Return the **number of different possible status configurations** of all `n` bulbs after performing `presses` operations.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`n = 1, presses = 1`)
- **Input:** `n = 1`, `presses = 1`
- **Output:** `2`
- **Configurations:**
  - Press Button 1 (or 3 or 4): `[off]`
  - Press Button 2 (flips even only): `[on]`

---

### Example 2 (`n = 2, presses = 1`)
- **Input:** `n = 2`, `presses = 1`
- **Output:** `3`
- **Configurations:**
  - Press Button 1 $\to$ `[off, off]`
  - Press Button 2 $\to$ `[on, off]`
  - Press Button 3 or Button 4 $\to$ `[off, on]`

---

### Example 3 (`n = 3, presses = 1`)
- **Input:** `n = 3`, `presses = 1`
- **Output:** `4`
- **Configurations:**
  - `B1` $\to$ `[off, off, off]`
  - `B2` $\to$ `[on, off, on]`
  - `B3` $\to$ `[off, on, off]`
  - `B4` $\to$ `[off, on, on]`

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Number of bulbs ($n$) | $1 \le n \le 1000$ | Brute-force simulation over $1000$ bulbs and $1000$ steps explodes exponentially ($4^{1000}$), yet symmetry collapses **all $n$ bulbs** to just the first **3**! |
| Number of presses | $0 \le \text{presses} \le 1000$ | Only button press **parities** ($0$ or $1$ mod $2$) affect the state, and any parity achievable in $\ge 3$ presses stays reachable forever! |

---

## 4. Visual Architecture: Period-6 Symmetry & $\mathbb{F}_2^3$ Linear Reduction

Look at which buttons affect each bulb `1 .. 6` (every larger bulb `b` behaves identically to `((b - 1) % 6) + 1`, because every button depends only on `b mod 2` and `b mod 3`, and $\text{lcm}(2, 3) = 6$):

| Bulb `b` | Parity / Mod 3 | Buttons Affecting `b` | Flip Mask `(x1, x2, x3, x4)` in $\mathbb{F}_2$ | Dependency on Bulbs `1..3` |
| :-: | :---: | :--- | :--- | :--- |
| **`1`** | `(odd, 1)` | `B1, B3, B4` | $f_1 = x_1 \oplus x_3 \oplus x_4$ | Independent bit `f1` |
| **`2`** | `(even, 2)` | `B1, B2` | $f_2 = x_1 \oplus x_2$ | Independent bit `f2` |
| **`3`** | `(odd, 0)` | `B1, B3` | $f_3 = x_1 \oplus x_3$ | Independent bit `f3` |
| `4` | `(even, 1)` | `B1, B2, B4` | $f_4 = x_1 \oplus x_2 \oplus x_4$ | **$f_4 = f_1 \oplus f_2 \oplus f_3$** |
| `5` | `(odd, 2)` | `B1, B3` | $f_5 = x_1 \oplus x_3$ | **$f_5 = f_3$** |
| `6` | `(even, 0)` | `B1, B2` | $f_6 = x_1 \oplus x_2$ | **$f_6 = f_2$** |

```text
  All n bulbs (1 .. 1000) collapse to just 3 independent bits: (f1, f2, f3)!
  - Bulb 1 -> f1          - Bulb 4 -> f1 ^ f2 ^ f3
  - Bulb 2 -> f2          - Bulb 5 -> f3
  - Bulb 3 -> f3          - Bulb 6 -> f2     ... repeats every 6!

  Maximum possible configurations for ANY n and ANY presses <= 2^3 = 8!
```

### Two Fundamental Button Identities
1. **Self-Cancellation:** Pressing any button twice restores the bulbs ($B_i \oplus B_i = 0$). So any state reachable in $p$ presses is ALSO reachable in $p + 2, p + 4, \dots$ presses!
2. **Hidden Zero Cycle (`B1 ^ B2 ^ B3 = 0`):** Flipping All (`B1`), Even (`B2`), and Odd (`B3`) toggles every bulb twice = **no change in 3 presses**! That allows shifting press-count parity when $\text{presses} \ge 3$!

---

## 5. Flowchart of the Exact $\mathcal{O}(1)$ Solution

```mermaid
flowchart TD
    Start(["Start: flipLights(n, presses)"]) --> P0{"presses == 0?"}
    P0 -- "Yes" --> R1(["Return 1"])
    P0 -- "No" --> N1{"n == 1?"}
    N1 -- "Yes" --> R2(["Return 2"])
    N1 -- "No" --> N2{"n == 2?"}
    N2 -- "Yes" --> P1_2{"presses == 1?"}
    P1_2 -- "Yes" --> R3(["Return 3"])
    P1_2 -- "No" --> R4(["Return 4"])
    N2 -- "No (n >= 3)" --> P1{"presses == 1?"}
    P1 -- "Yes" --> R4b(["Return 4"])
    P1 -- "No" --> P2{"presses == 2?"}
    P2 -- "Yes" --> R7(["Return 7"])
    P2 -- "No (presses >= 3)" --> R8(["Return 8"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style R1 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R2 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R3 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R4 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R4b fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R7 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R8 fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. Reachability Matrix (`n >= 3`): Why `presses = 2` Gives `7` and `presses >= 3` Gives `8`

Look at the 4 button flip vectors on `(f1, f2, f3)`:
- `B1 = (1, 1, 1)` · `B2 = (0, 1, 0)` · `B3 = (1, 0, 1)` · `B4 = (1, 0, 0)`

| State `(f1, f2, f3)` | `presses = 0` | `presses = 1` | `presses = 2` | `presses = 3` |
| :---: | :---: | :--- | :--- | :--- |
| `(0, 0, 0)` | Initial | — | `B1 + B1` | `B1 + B2 + B3` |
| `(1, 1, 1)` | — | `B1` | `B2 + B3` | `B1 + B1 + B1` |
| `(0, 1, 0)` | — | `B2` | `B1 + B3` | `B2 + B1 + B1` |
| `(1, 0, 1)` | — | `B3` | `B1 + B2` | `B3 + B1 + B1` |
| `(1, 0, 0)` | — | `B4` | **MISSING!** | `B4 + B1 + B1` |
| `(0, 1, 1)` | — | — | `B1 + B4` | `B2 + B3 + B4` |
| `(1, 1, 0)` | — | — | `B2 + B4` | `B1 + B3 + B4` |
| `(0, 0, 1)` | — | — | `B3 + B4` | `B1 + B2 + B4` |
| **Total Distinct** | **`1`** | **`4`** | **`7`** | **`8`** |

For `n = 2`: `B4` only flips bulb `1` `(1, 0)` = `B3`, so at most $2^2 = 4$ states exist; `presses = 1` gets `B1=(1,1), B2=(0,1), B3=(1,0)` $\implies$ `3`, and `presses >= 2` adds `(0,0)` via `B1 + B1` $\implies$ `4`.  
For `n = 1`: `B2` does nothing (`(0)`), while `B1, B3, B4` flip bulb `1` (`(1)`), so `presses = 0` $\implies$ `1` and `presses >= 1` $\implies$ `2`.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — BFS Over All `n` Bulbs for `presses` Levels ($\mathcal{O}(4^p \cdot n)$ — TLE)
- **Concept:** Maintain a hash set of full bulb states (length `n`), branching on all 4 buttons at each of the `presses` levels. Fails immediately when `n` or `presses` grows.
- **Pseudocode:**
```text
function flipLights_Naive(n, presses):
    seen = { "111...1" (n ones) }
    repeat presses times:
        nextSeen = empty set
        for state in seen:
            for btn in [1, 2, 3, 4]:
                nextSeen.add(applyButton(state, btn))
        seen = nextSeen
    return size(seen)
```

---

### Method 2: Better — 4-Bit Parity Enumeration (Zero Casework Needed in Interviews!) ($\mathcal{O}(1)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** Notice `min(n, 6)` bulbs capture the entire state, and only button press counts $x_1, x_2, x_3, x_4 \in \{0, 1\} \pmod 2$ matter! Loop through all $2^4 = 16$ bitmasks `(x1, x2, x3, x4)`:
  A mask is valid iff `s = x1 + x2 + x3 + x4 <= presses` and `(presses - s)` is even (so extra presses can pair up as $B_1 + B_1$)!
- **Pseudocode:**
```text
function flipLights_Mask16(n, presses):
    m = min(n, 6)
    seen = empty set
    for x1 in 0..1, x2 in 0..1, x3 in 0..1, x4 in 0..1:
        sum = x1 + x2 + x3 + x4
        if sum <= presses and (presses - sum) % 2 == 0:
            stateMask = 0
            for b from 1 to m:
                flip = x1 ^ (b%2==0 ? x2 : x3) ^ (b%3==1 ? x4 : 0)
                stateMask |= (flip << (b - 1))
            seen.add(stateMask)
    return size(seen)
```
*(Super reliable backup if you ever forget the exact constants `4, 7, 8` during a live interview!)*

---

### Method 3: Pro — Closed-Form Decision Tree ($\mathcal{O}(1)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Directly map `(n, presses)` to `{1, 2, 3, 4, 7, 8}` in 5 constant-time comparisons.
- **Pseudocode:**
```text
function flipLights_Pro(n, presses):
    if presses == 0: return 1
    if n == 1:       return 2
    if n == 2:       return (presses == 1) ? 3 : 4
    if presses == 1: return 4
    if presses == 2: return 7
    return 8
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public int flipLights(int n, int presses) {
        if (presses == 0) return 1;
        if (n == 1) return 2;
        if (n == 2) return presses == 1 ? 3 : 4;
        if (presses == 1) return 4;
        if (presses == 2) return 7;
        return 8;
    }
}
```

---

### Python 3

```python
class Solution:
    def flipLights(self, n: int, presses: int) -> int:
        if presses == 0:
            return 1
        if n == 1:
            return 2
        if n == 2:
            return 3 if presses == 1 else 4
        if presses == 1:
            return 4
        if presses == 2:
            return 7
        return 8
```

---

### C

```c
int flipLights(int n, int presses) {
    if (presses == 0) return 1;
    if (n == 1) return 2;
    if (n == 2) return (presses == 1) ? 3 : 4;
    if (presses == 1) return 4;
    if (presses == 2) return 7;
    return 8;
}
```

---

### C++

```cpp
class Solution {
public:
    int flipLights(int n, int presses) {
        if (presses == 0) return 1;
        if (n == 1) return 2;
        if (n == 2) return presses == 1 ? 3 : 4;
        if (presses == 1) return 4;
        if (presses == 2) return 7;
        return 8;
    }
};
```

---

### C#

```csharp
public class Solution {
    public int FlipLights(int n, int presses) {
        if (presses == 0) return 1;
        if (n == 1) return 2;
        if (n == 2) return presses == 1 ? 3 : 4;
        if (presses == 1) return 4;
        if (presses == 2) return 7;
        return 8;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number} n
 * @param {number} presses
 * @return {number}
 */
var flipLights = function(n, presses) {
    if (presses === 0) return 1;
    if (n === 1) return 2;
    if (n === 2) return presses === 1 ? 3 : 4;
    if (presses === 1) return 4;
    if (presses === 2) return 7;
    return 8;
};
```

---

### TypeScript

```typescript
function flipLights(n: number, presses: number): number {
    if (presses === 0) return 1;
    if (n === 1) return 2;
    if (n === 2) return presses === 1 ? 3 : 4;
    if (presses === 1) return 4;
    if (presses === 2) return 7;
    return 8;
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Space Complexity | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Full BFS Simulation** | $\mathcal{O}(4^{\text{presses}} \cdot n)$ | $\mathcal{O}(\text{states} \cdot n)$ | Small sanity checks only |
| **16-Mask Parity Enumeration** | $\mathcal{O}(1)$ *(16 constant steps)* | $\mathcal{O}(1)$ | Zero-memorization interview backup |
| **Closed-Form $\mathbb{F}_2^3$ Tree (Pro)** | **$\mathcal{O}(1)$** | **$\mathcal{O}(1)$** | **Optimal production / POTD** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`presses = 0`** | Returning `2` when `n = 1` before checking `presses == 0`. | Checks `if (presses == 0) return 1` **very first**! |
| **`n >= 3, presses = 2` returning `8`** | Assuming 2 presses already unlock all 8 states of 3 independent bits. | Recognizes that `(1, 0, 0)` (`B4` alone) cannot be formed as any pair `B_i ^ B_j`, leaving **`7`** states until `presses >= 3`. |
| **`n = 2, presses >= 2`** | Returning `3` regardless of `presses`. | `n == 2` transitions from `3` (`presses == 1`) to `4` (`presses >= 2`, recovering `[on, on]` via `B1 + B1`). |

---

## 11. Key Takeaways

1. **Periodicity (`lcm(2, 3) = 6`) + Linear Dependence collapses infinite space:** Even for $n = 1000$, all bulbs follow `(f1, f2, f3)` because $f_4 = f_1 \oplus f_2 \oplus f_3$, $f_5 = f_3$, and $f_6 = f_2$.
2. **Every operation is an XOR vector over $\mathbb{F}_2$:** Pressing a button twice cancels out, and `B1 ^ B2 ^ B3 = 0` bridges odd and even press counts once `presses >= 3`.
3. **Keep the 16-mask parity enumeration in your toolkit:** Whenever an interview problem has $\le 4$ commuting XOR/toggle buttons, enumerating all $2^4 = 16$ press-parity combinations avoids any chance of misremembering edge constants!
