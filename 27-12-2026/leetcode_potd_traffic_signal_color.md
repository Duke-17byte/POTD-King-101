# Traffic Signal Color (LeetCode 3894)

> **Date:** 27-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Traffic Signal Color](https://leetcode.com/problems/traffic-signal-color/description/?envType=daily-question&envId=2026-12-27)  
> **Topics:** `Simulation` · `Conditionals` · `Interval Mapping`  
> **Optimal Complexity:** $\mathcal{O}(1)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

Given an integer `timer` representing the remaining seconds on a traffic signal (`0 <= timer <= 1000`), return the signal state string based on these exact rules:
- If `timer == 0`: return `"Green"`
- If `timer == 30`: return `"Orange"`
- If $30 < \text{timer} \le 90$: return `"Red"`
- Otherwise: return `"Invalid"`

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`timer = 60`)
- **Input:** `timer = 60`
- **Output:** `"Red"`
- **Explanation:** `60` falls strictly inside `(30, 90]`, so the signal is `"Red"`.

---

### Example 2 (`timer = 0`)
- **Input:** `timer = 0`
- **Output:** `"Green"`
- **Explanation:** Exact match for `timer == 0`.

---

### Example 3 (`timer = 15`)
- **Input:** `timer = 15`
- **Output:** `"Invalid"`
- **Explanation:** `15` lies in the unmapped gap `(0, 30)`, returning `"Invalid"`.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Remaining seconds (`timer`) | $0 \le \text{timer} \le 1000$ | No large loops or integer overflow risks; constant-time branch logic handles any `32`-bit `int`. |
| Return values | Exact case-sensitive strings | Must match `"Green"`, `"Orange"`, `"Red"`, `"Invalid"` character-for-character. |

---

## 4. Visual Architecture: Number-Line Mapping of `timer`

Look closely at the half-open vs closed boundaries along `[0 .. 1000]`:

```text
  timer:    0      1 ... 29      30      31 ... 90      91 ... 1000
          [●]    (─────────)    [●]    (─────────●]    (──────────)
         Green     Invalid     Orange      Red           Invalid
```

Notice the critical boundary at **`timer = 30`**:
- `30` itself maps to **`"Orange"`** (point value).
- `31 .. 90` maps to **`"Red"`** (strictly `> 30` and `<= 90`).
- `[1 .. 29]` and `[91 .. 1000]` map to **`"Invalid"`**.

---

## 5. Flowchart of Optimal $\mathcal{O}(1)$ Guard Logic

```mermaid
flowchart TD
    Start(["Start: trafficSignal(timer)"]) --> G{"timer == 0?"}
    G -- "Yes" --> RG(["Return 'Green'"])
    G -- "No" --> O{"timer == 30?"}
    O -- "Yes" --> RO(["Return 'Orange'"])
    O -- "No" --> R{"30 < timer <= 90?"}
    R -- "Yes" --> RR(["Return 'Red'"])
    R -- "No" --> RI(["Return 'Invalid'"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RG fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RO fill:#EF6C00,stroke:#E65100,color:#fff
    style RR fill:#C62828,stroke:#8E0000,color:#fff
    style RI fill:#546E7A,stroke:#263238,color:#fff
```

---

## 6. Boundary Simulation Table

| `timer` | `timer == 0` | `timer == 30` | `30 < timer <= 90` | Returned Output |
| :-: | :-: | :-: | :-: | :--- |
| `0` | **True** | — | — | **`"Green"`** |
| `1` | False | False | False | **`"Invalid"`** |
| `29` | False | False | False | **`"Invalid"`** |
| `30` | False | **True** | — | **`"Orange"`** |
| `31` | False | False | **True** | **`"Red"`** |
| `60` | False | False | **True** | **`"Red"`** |
| `90` | False | False | **True** | **`"Red"`** |
| `91` | False | False | False | **`"Invalid"`** |
| `1000` | False | False | False | **`"Invalid"`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Precomputed Lookup Table of Size `1001` ($\mathcal{O}(U)$ Space)
- **Concept:** Allocate an array `table[0..1000]` filled with `"Invalid"`, set `table[0] = "Green"`, `table[30] = "Orange"`, and fill `31..90` with `"Red"`.
- **Why it is suboptimal:** Wastes $\mathcal{O}(U)$ memory and breaks if `timer` bounds grow to $10^9$.
- **Pseudocode:**
```text
function trafficSignal_Table(timer):
    table = ["Invalid"] * 1001
    table[0] = "Green"
    table[30] = "Orange"
    for t from 31 to 90:
        table[t] = "Red"
    return table[timer]
```

---

### Method 2: Ordered Early-Return Guard Clauses ($\mathcal{O}(1)$ Time, $\mathcal{O}(1)$ Space — Pro)
- **The Key Optimization:** Evaluate exact point checks (`0`, `30`) first, then the half-open interval `(30, 90]`, falling back cleanly to `"Invalid"`. Works for any integer range with zero extra memory.
- **Pseudocode:**
```text
function trafficSignal_Pro(timer):
    if timer == 0:
        return "Green"
    if timer == 30:
        return "Orange"
    if 30 < timer and timer <= 90:
        return "Red"
    return "Invalid"
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public String trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        if (timer == 30) {
            return "Orange";
        }
        if (timer > 30 && timer <= 90) {
            return "Red";
        }
        return "Invalid";
    }
}
```

---

### Python 3

```python
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        if timer == 30:
            return "Orange"
        if 30 < timer <= 90:
            return "Red"
        return "Invalid"
```

---

### C

```c
char* trafficSignal(int timer) {
    if (timer == 0) {
        return "Green";
    }
    if (timer == 30) {
        return "Orange";
    }
    if (timer > 30 && timer <= 90) {
        return "Red";
    }
    return "Invalid";
}
```

---

### C++

```cpp
#include <string>
using namespace std;

class Solution {
public:
    string trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        if (timer == 30) {
            return "Orange";
        }
        if (timer > 30 && timer <= 90) {
            return "Red";
        }
        return "Invalid";
    }
};
```

---

### C#

```csharp
public class Solution {
    public string TrafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        if (timer == 30) {
            return "Orange";
        }
        if (timer > 30 && timer <= 90) {
            return "Red";
        }
        return "Invalid";
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number} timer
 * @return {string}
 */
var trafficSignal = function(timer) {
    if (timer === 0) {
        return "Green";
    }
    if (timer === 30) {
        return "Orange";
    }
    if (timer > 30 && timer <= 90) {
        return "Red";
    }
    return "Invalid";
};
```

---

### TypeScript

```typescript
function trafficSignal(timer: number): string {
    if (timer === 0) {
        return "Green";
    }
    if (timer === 30) {
        return "Orange";
    }
    if (timer > 30 && timer <= 90) {
        return "Red";
    }
    return "Invalid";
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Precomputed 1001-Array** | $\mathcal{O}(U)$ build, $\mathcal{O}(1)$ query | $\mathcal{O}(U)$ | Fails if `timer` bound scales |
| **Guard Clauses (Pro)** | **$\mathcal{O}(1)$** | **$\mathcal{O}(1)$** | **Zero allocation, scales to any integer** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Boundary `timer = 30`** | Writing `timer >= 30 && timer <= 90` first accidentally returns `"Red"` instead of `"Orange"`. | Uses `timer == 30` first and strict `timer > 30 && timer <= 90` for `"Red"`. |
| **Boundary `timer = 90` vs `91`** | Writing `< 90` instead of `<= 90` misclassifies `90` as `"Invalid"`. | Checks inclusive upper bound `timer <= 90`. |
| **Chained `30 < timer <= 90` outside Python** | In C/C++/Java/C#/JS, `(30 < timer) <= 90` compares a boolean/0-1 value against `90` (always true!). | Uses explicit `timer > 30 && timer <= 90` in all C-family languages. |

---

## 11. Key Takeaways

1. **Always check strict vs inclusive endpoints:** `30` is `"Orange"`, `(30, 90]` is `"Red"`, and `0` is `"Green"`.
2. **Never write chained inequalities `a < x <= b` in C/Java/JS:** Only Python supports mathematical chained comparisons natively; C-family languages evaluate `(a < x)` to `0/1` or `boolean`.
3. **Prefer early-return guard clauses over lookup tables:** Guard clauses require $\mathcal{O}(1)$ memory regardless of integer range and make every condition immediately readable.
