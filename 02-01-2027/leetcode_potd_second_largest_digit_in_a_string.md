# Second Largest Digit in a String (LeetCode 1796)

> **Date:** 02-01-2027  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Second Largest Digit in a String](https://leetcode.com/problems/second-largest-digit-in-a-string/description/?envType=daily-question&envId=2027-01-02)  
> **Topics:** `String` · `Hash Table` · `Single Pass` · `Bitmask`  
> **Optimal Complexity:** $\mathcal{O}(n)$ Time · $\mathcal{O}(1)$ Space

---

## 1. Problem Statement

Given an alphanumeric string `s` ($1 \le s.\text{length} \le 500$, consisting only of lowercase English letters `'a'..'z'` and digits `'0'..'9'`), return the **second largest distinct numerical digit** that appears in `s`, or `-1` if fewer than `2` distinct digits exist.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`s = "dfa12321afd"`)
- **Input:** `s = "dfa12321afd"`
- **Output:** `2`
- **Visual Walkthrough (`first`, `second` updates):**
  ```text
  char:    d   f   a   1       2       3       2     1     a   f   d
  digit:   -   -   -   1       2       3       2     1     -   -   -
  first:  -1  -1  -1   1       2       3       3     3     3   3   3
  second: -1  -1  -1  -1       1       2       2     2     2   2   2
  ```
- **Explanation:** Distinct digits present are `{1, 2, 3}`, so the second largest is **`2`**.

---

### Example 2 (`s = "abc1111"`)
- **Input:** `s = "abc1111"`
- **Output:** `-1`
- **Explanation:** Only one unique digit (`1`) appears in `s`. Repeated `'1'`s satisfy `d == first`, so `second` stays `-1`.

---

### Example 3 (`s = "a9b3c9d7"`)
- **Input:** `s = "a9b3c9d7"`
- **Output:** `7`
- **Explanation:** Unique digits are `{3, 7, 9}`. First `'9'` sets `first = 9`; `'3'` sets `second = 3`; second `'9'` is ignored (`9 == first`); `'7'` upgrades `second = 7` (`3 < 7 < 9`).

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| String length ($n$) | $1 \le n \le 500$ | Tiny input; single linear pass ($\mathcal{O}(n)$) runs in nanoseconds. |
| Character alphabet | `'a'..'z'` and `'0'..'9'` | Only `10` possible distinct digits (`0..9`), so tracking top-2 or a 10-bit mask uses $\mathcal{O}(1)$ extra space. |
| Duplicate digits | Ignored when finding 2nd largest | Require strict inequality `d < first` before updating `second`. |

---

## 4. Visual Architecture: Top-2 State Transitions (`first`, `second`)

Maintain `first = -1` (largest digit seen so far) and `second = -1` (second largest *strictly smaller* digit seen so far).

For every digit `d = ch - '0'` encountered in `s`:
```text
                         digit d arrives
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
          d > first       d == first       d < first
              │                │                │
       second = first       (ignore)     is d > second?
       first = d                          ├── YES -> second = d
                                          └── NO  -> (ignore)
```

Notice two subtle points:
1. When `d > first`, assign **`second = first` BEFORE `first = d`** so the previous maximum drops cleanly into second place!
2. When `d == first`, do **NOT** update `second` — duplicates of the maximum do not count as a second largest distinct digit.

---

## 5. Flowchart of Optimal $\mathcal{O}(n)$ Solution

```mermaid
flowchart TD
    Start(["Start: secondHighest(s)"]) --> Init["first = -1, second = -1"]
    Init --> Loop{"For each char ch in s"}
    Loop -- "Done" --> Ret(["Return second"])
    Loop -- "Next ch" --> IsDig{"'0' <= ch <= '9'?"}
    IsDig -- "No" --> Loop
    IsDig -- "Yes" --> Dig["d = ch - '0'"]
    Dig --> C1{"d > first?"}
    C1 -- "Yes" --> U1["second = first; first = d"] --> Loop
    C1 -- "No" --> C2{"d < first AND d > second?"}
    C2 -- "Yes" --> U2["second = d"] --> Loop
    C2 -- "No" --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style U1 fill:#6A1B9A,stroke:#4A148C,color:#fff
    style U2 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`s = "ck077"`**:

| Step | `ch` | Digit `d` | Condition Matched | `first` | `second` |
| :-: | :-: | :-: | :--- | :-: | :-: |
| Init | — | — | — | `-1` | `-1` |
| 1 | `'c'` | — | Not a digit | `-1` | `-1` |
| 2 | `'k'` | — | Not a digit | `-1` | `-1` |
| 3 | `'0'` | `0` | `0 > -1` (`d > first`) | `0` | `-1` |
| 4 | `'7'` | `7` | `7 > 0` (`d > first`) | `7` | `0` |
| 5 | `'7'` | `7` | `7 == 7` (ignored!) | `7` | **`0`** |

Result: **`0`**! (And notice why initializing to `-1` distinguishes digit `0` cleanly from "missing".)

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Collect Digits in a Set & Sort ($\mathcal{O}(n + D \log D)$ Time, $\mathcal{O}(D)$ Space)
- **Concept:** Insert every numeric digit into a `Set`, convert to a list, sort descending, and return index `1` if length $\ge 2$ else `-1`.
- **Why it is suboptimal:** Allocates heap objects (`HashSet`, `List`) and runs sorting overhead when only two scalar variables are needed.
- **Pseudocode:**
```text
function secondHighest_Naive(s):
    digits = empty Set
    for ch in s:
        if '0' <= ch <= '9':
            digits.add(ch - '0')
    if len(digits) < 2: return -1
    sortedDigits = sortDescending(list(digits))
    return sortedDigits[1]
```

---

### Method 2: Better — 10-Bit Presence Mask ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Space)
- **Improvement:** Set bit `d` in a single integer `mask |= (1 << d)` while scanning `s`, then loop `d = 9` down to `0` and return the second set bit.
- **Trade-off:** $\mathcal{O}(n)$ time and $\mathcal{O}(1)$ space without sorting, though requires a second small loop over `9..0`.
- **Pseudocode:**
```text
function secondHighest_Mask(s):
    mask = 0
    for ch in s:
        if '0' <= ch <= '9':
            mask |= (1 << (ch - '0'))
    found = 0
    for d from 9 down to 0:
        if (mask >> d) & 1:
            found += 1
            if found == 2: return d
    return -1
```

---

### Method 3: Pro — Single-Pass `first` & `second` Tracking ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Maintain `first` and `second` directly inside one linear scan with zero bitmasks or extra collections, returning `second` immediately after the loop!
- **Pseudocode:**
```text
function secondHighest_Pro(s):
    first = -1
    second = -1
    for ch in s:
        if '0' <= ch <= '9':
            d = ch - '0'
            if d > first:
                second = first
                first = d
            else if d < first and d > second:
                second = d
    return second
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public int secondHighest(String s) {
        // Step 1: Track largest (first) and second largest distinct digit (second)
        int first = -1;
        int second = -1;

        // Step 2: Single pass over every character in s
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (ch >= '0' && ch <= '9') {
                int d = ch - '0';

                // Step 3a: New maximum found -> demote previous first into second
                if (d > first) {
                    second = first;
                    first = d;
                // Step 3b: Strictly smaller than first, larger than current second -> update second
                } else if (d < first && d > second) {
                    second = d;
                }
            }
        }

        // Step 4: Returns -1 automatically if fewer than 2 distinct digits appeared
        return second;
    }
}
```

---

### Python 3

```python
class Solution:
    def secondHighest(self, s: str) -> int:
        # Step 1: Initialize largest and second largest distinct digits to -1
        first = -1
        second = -1

        # Step 2: Scan each character in s once
        for ch in s:
            if "0" <= ch <= "9":
                d = ord(ch) - 48  # Fast ASCII conversion to int 0..9

                # Step 3a: Upgrade maximum and shift old maximum to second
                if d > first:
                    second = first
                    first = d
                # Step 3b: Update second only if strictly less than first
                elif second < d < first:
                    second = d

        # Step 4: Return second largest distinct digit (or -1)
        return second
```

---

### C

```c
int secondHighest(char* s) {
    // Step 1: Track top two distinct digits (-1 indicates absent)
    int first = -1;
    int second = -1;

    // Step 2: Traverse null-terminated string s character by character
    for (int i = 0; s[i] != '\0'; i++) {
        char ch = s[i];
        if (ch >= '0' && ch <= '9') {
            int d = ch - '0';

            // Step 3a: New largest digit found -> shift old largest to second
            if (d > first) {
                second = first;
                first = d;
            // Step 3b: Strictly between second and first -> update second
            } else if (d < first && d > second) {
                second = d;
            }
        }
    }

    // Step 4: Return second largest distinct digit (or -1)
    return second;
}
```

---

### C++

```cpp
#include <string>
using namespace std;

class Solution {
  public:
    int secondHighest(string s) {
        // Step 1: Initialize largest and second largest distinct digits
        int first = -1;
        int second = -1;

        // Step 2: Single pass over all characters in s
        for (char ch : s) {
            if (ch >= '0' && ch <= '9') {
                int d = ch - '0';

                // Step 3a: New maximum promotes previous first to second
                if (d > first) {
                    second = first;
                    first = d;
                // Step 3b: Update second only when strictly smaller than first
                } else if (d < first && d > second) {
                    second = d;
                }
            }
        }

        // Step 4: Return second (remains -1 if < 2 distinct digits exist)
        return second;
    }
};
```

---

### C#

```csharp
public class Solution {
    public int SecondHighest(string s) {
        // Step 1: Maintain largest and second largest distinct digits
        int first = -1;
        int second = -1;

        // Step 2: Single linear pass through string s
        foreach (char ch in s) {
            if (ch >= '0' && ch <= '9') {
                int d = ch - '0';

                // Step 3a: New peak shifts old peak down to second
                if (d > first) {
                    second = first;
                    first = d;
                // Step 3b: Ignore duplicates of first; update second if d > second
                } else if (d < first && d > second) {
                    second = d;
                }
            }
        }

        // Step 4: Return second largest distinct digit or -1
        return second;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string} s
 * @return {number}
 */
var secondHighest = function(s) {
    // Step 1: Track largest and second largest distinct digits
    let first = -1;
    let second = -1;

    // Step 2: Inspect each character code once
    for (let i = 0; i < s.length; i++) {
        const code = s.charCodeAt(i);
        // ASCII codes for '0'..'9' are 48..57
        if (code >= 48 && code <= 57) {
            const d = code - 48;

            // Step 3a: New maximum found -> demote old first into second
            if (d > first) {
                second = first;
                first = d;
            // Step 3b: Strictly less than first and greater than second
            } else if (d < first && d > second) {
                second = d;
            }
        }
    }

    // Step 4: Return second largest digit (or -1 if not found)
    return second;
};
```

---

### TypeScript

```typescript
function secondHighest(s: string): number {
    // Step 1: Track largest and second largest distinct digits
    let first: number = -1;
    let second: number = -1;

    // Step 2: Scan characters in one O(n) pass
    for (let i = 0; i < s.length; i++) {
        const code: number = s.charCodeAt(i);
        if (code >= 48 && code <= 57) {
            const d: number = code - 48;

            // Step 3a: New largest digit shifts old first to second
            if (d > first) {
                second = first;
                first = d;
            // Step 3b: Update second only when strictly smaller than first
            } else if (d < first && d > second) {
                second = d;
            }
        }
    }

    // Step 4: Return result (-1 if fewer than 2 distinct digits exist)
    return second;
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Set + Sort** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ (`<= 10` items) | Extra heap allocations (`Set` + sorted list). |
| **Method 2: 10-Bit Mask** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ | Needs an extra `9..0` check loop. |
| **Method 3: Top-2 Single Pass (Optimal)** | **$\mathcal{O}(n)$** | **$\mathcal{O}(1)$** | Minimal instructions, 2 integer registers, zero extra memory. |

---

## 10. Edge Cases & Common Pitfalls

1. **Allowing Duplicates of `first` into `second`:**
   - **Pitfall:** Writing `else if (d > second)` instead of `else if (d < first && d > second)` causes `"abc1111"` or `"a9b9"` to return `1` or `9` instead of `-1`!
   - **Fix:** Always enforce **`d < first`**.
2. **Updating `first` Before Copying It to `second`:**
   - **Pitfall:** Writing `first = d; second = first;` sets `second = d` too!
   - **Fix:** Always assign `second = first` **first**, then `first = d`.
3. **Strings With Zero Digits or Digit `'0'` (`"abcdef"`, `"ck077"`):**
   - **Check:** Initializing both variables to `-1` handles `"abcdef"` (`-1`) and `"ck077"` (`0` is strictly `> -1`, returning `0`) seamlessly.

---

## 11. Key Takeaways & Interview Tips

- **Two-Variable Top-K Streaming Pattern:** Keeping `first` and `second` in one pass with strict distinctness (`d > first`, `d < first && d > second`) generalizes cleanly to *Third Maximum Number (LeetCode 414)* without sorting or extra space!
