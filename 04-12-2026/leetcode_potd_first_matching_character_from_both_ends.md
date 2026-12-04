# LeetCode POTD: First Matching Character From Both Ends

- **Problem Link:** [LeetCode 3884 - First Matching Character From Both Ends](https://leetcode.com/problems/first-matching-character-from-both-ends/description/?envType=daily-question&envId=2026-12-04)
- **Difficulty:** Easy
- **Topic Tags:** String, Two Pointers, Symmetry, Simulation
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Meta, Adobe)

---

## 1. Problem Statement

You are given a 0-indexed string `s` of length $n$ consisting solely of lowercase English letters.

Find and return the **smallest index $i$** ($0 \le i < n$) such that:
$$s[i] == s[n - i - 1]$$
If no such index exists, return `-1`.

### Mathematical Formulation
Notice that $i$ and $n - i - 1$ are symmetric mirror positions from the left and right ends of the string:
- Left offset from start: $i$
- Right offset from end: $(n - 1) - i = n - i - 1$

We seek:
$$i^* = \min \{ i \in [0, n - 1] \mid s[i] == s[n - 1 - i] \}$$

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `s = "abcacbd"` ($n = 7$)
- **Output:** `1`
- **Explanation:**
  - $i = 0$: `s[0]` (`'a'`) vs `s[6]` (`'d'`) $\implies$ Mismatch!
  - $i = 1$: `s[1]` (`'b'`) vs `s[5]` (`'b'`) $\implies$ **Match!**
  - Return smallest matching index: **`1`**.

```
Index:      0     1     2     3     4     5     6
String:     a     b     c     a     c     b     d
            ▲     ▲                       ▲     ▲
i = 0:      └─────┼───────────────────────┼─────┘   ('a' != 'd')
i = 1:            └───────────────────────┘         ('b' == 'b') -> MATCH! Return 1
```

---

### Example 2 (Odd-Length Center Self-Match)
- **Input:** `s = "abc"` ($n = 3$)
- **Output:** `1`
- **Explanation:**
  - $i = 0$: `s[0]` (`'a'`) vs `s[2]` (`'c'`) $\implies$ Mismatch.
  - $i = 1$: `s[1]` (`'b'`) vs `s[3 - 1 - 1]` = `s[1]` (`'b'`) $\implies$ **Match!** (A character always matches itself!)
  - Return **`1`**.

---

### Example 3 (No Match Possible)
- **Input:** `s = "abcdab"` ($n = 6$)
- **Output:** `-1`
- **Explanation:**
  - $i = 0$: `s[0]` (`'a'`) vs `s[5]` (`'b'`) $\implies$ Mismatch.
  - $i = 1$: `s[1]` (`'b'`) vs `s[4]` (`'a'`) $\implies$ Mismatch.
  - $i = 2$: `s[2]` (`'c'`) vs `s[3]` (`'d'`) $\implies$ Mismatch.
  - Symmetric pairs $(3, 2), (4, 1), (5, 0)$ mirror the first half and also mismatch.
  - Return **`-1`**.

---

## 3. Constraints & Scale Analysis

- $1 \le n == s.\text{length} \le 100$
- `s` consists only of lowercase English letters (`'a'` to `'z'`).

### Scale & Complexity Note
With $n \le 100$, even an $\mathcal{O}(n)$ pass runs in microseconds. However, checking only the **first half** (`0 .. floor((n - 1) / 2)`, i.e. $i < \lceil n / 2 \rceil$) halves the number of comparisons to at most $\lceil n / 2 \rceil$ while maintaining $\mathcal{O}(1)$ auxiliary space.

---

## 4. Key Insights: Symmetry & Half-Range Bound

### Insight 1: Mirror Symmetry ($i \leftrightarrow n - 1 - i$)
Comparing `(i, n - 1 - i)` is symmetric:
- If `s[i] == s[n - 1 - i]`, then at mirror index $j = n - 1 - i$, `s[j] == s[n - 1 - j]` also holds!
- Because we want the **smallest** index $i$, the first match can **never** occur strictly past the midpoint ($i > \lfloor n / 2 \rfloor$), because its mirror pair $n - 1 - i < i$ would already have matched earlier!

### Insight 2: Odd vs. Even Length Strings
Let `limit = (n + 1) / 2` (equivalently `i <= (n - 1) / 2` or `i <= n / 2`):
- **When $n$ is even** (e.g. $n = 6$): `limit = 3`, checking $i \in \{0, 1, 2\}$ (pairs `(0, 5), (1, 4), (2, 3)`). If none match, returns `-1`.
- **When $n$ is odd** (e.g. $n = 7$): `limit = 4`, checking $i \in \{0, 1, 2, 3\}$. Notice at $i = 3 = \lfloor n / 2 \rfloor$, `s[3] == s[3]` is **always true**! Thus, an odd-length string **never** returns `-1` (at worst it returns `n / 2`).

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: firstMatchingIndex(s)"] --> B["n = len(s); limit = (n + 1) // 2"]
    B --> C["Initialize i = 0"]
    C --> D{"i < limit?"}
    D -->|No| E["Return -1"]
    D -->|Yes| F{"s[i] == s[n - 1 - i]?"}
    F -->|Yes| G["Return i"]
    F -->|No| H["i++"]
    H --> D
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive String Reversal | Full-Length Scan | Half-Length Symmetric Scan (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Build reversed string `rev = reverse(s)` and scan `0 .. n-1` | Compare `s[i] == s[n-1-i]` for `0 .. n-1` | Compare `s[i] == s[n-1-i]` for `0 .. (n-1)/2` |
| **Time Complexity** | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ ($n$ checks) | **$\mathcal{O}(n)$** ($\le \lceil n / 2 \rceil$ checks) |
| **Space Complexity** | $\mathcal{O}(n)$ (allocates `rev`) | $\mathcal{O}(1)$ | **$\mathcal{O}(1)$** (zero allocations) |
| **Worst-Case Work** | Creates full copy + $n$ checks | $2\times$ redundant checks for even $n$ | Strictly minimal checks |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Reversed String Copy ($\mathcal{O}(n)$ Space)
```text
function firstMatchingIndexNaive(s):
    rev = reverse(s)
    for i from 0 to len(s) - 1:
        if s[i] == rev[i]:
            return i
    return -1
```

### Method 2: Half-Length Symmetric Scan (Optimal - Pro)
```text
function firstMatchingIndex(s):
    n = len(s)
    limit = (n + 1) // 2
    for i from 0 to limit - 1:
        if s[i] == s[n - 1 - i]:
            return i
    return -1
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    /**
     * Returns the smallest index i such that s.charAt(i) == s.charAt(n - 1 - i), or -1 if none.
     */
    public int firstMatchingIndex(String s) {
        int n = s.length();
        int limit = (n + 1) / 2;

        for (int i = 0; i < limit; i++) {
            if (s.charAt(i) == s.charAt(n - 1 - i)) {
                return i;
            }
        }

        return -1;
    }
}
```

---

### Python3

```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        """
        Finds the smallest index i where s[i] == s[n - 1 - i].
        """
        n = len(s)
        for i in range((n + 1) // 2):
            if s[i] == s[n - 1 - i]:
                return i
        return -1
```

---

### C++ (17)

```cpp
#include <string>

using namespace std;

class Solution {
public:
    /**
     * @brief Returns the smallest index i satisfying s[i] == s[n - 1 - i], or -1.
     */
    int firstMatchingIndex(string s) {
        const int n = static_cast<int>(s.size());
        const int limit = (n + 1) / 2;

        for (int i = 0; i < limit; ++i) {
            if (s[i] == s[n - 1 - i]) {
                return i;
            }
        }

        return -1;
    }
};
```

---

### C

```c
#include <string.h>

int firstMatchingIndex(char* s) {
    int n = (int)strlen(s);
    int limit = (n + 1) / 2;

    for (int i = 0; i < limit; i++) {
        if (s[i] == s[n - 1 - i]) {
            return i;
        }
    }

    return -1;
}
```

---

### C#

```csharp
public class Solution {
    public int FirstMatchingIndex(string s) {
        int n = s.Length;
        int limit = (n + 1) / 2;

        for (int i = 0; i < limit; i++) {
            if (s[i] == s[n - 1 - i]) {
                return i;
            }
        }

        return -1;
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {string} s
 * @return {number}
 */
var firstMatchingIndex = function(s) {
    const n = s.length;
    const limit = (n + 1) >> 1;

    for (let i = 0; i < limit; i++) {
        if (s.charCodeAt(i) === s.charCodeAt(n - 1 - i)) {
            return i;
        }
    }

    return -1;
};
```

---

### Typescript

```typescript
function firstMatchingIndex(s: string): number {
    const n = s.length;
    const limit = (n + 1) >> 1;

    for (let i = 0; i < limit; i++) {
        if (s.charCodeAt(i) === s.charCodeAt(n - 1 - i)) {
            return i;
        }
    }

    return -1;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- The loop runs at most $\lceil n / 2 \rceil$ iterations, performing $\mathcal{O}(1)$ character comparisons per step.
- **Total Time Complexity:** $\mathcal{O}(n)$.

### Space Complexity
- Uses only scalar index variables (`n`, `limit`, `i`) with no extra arrays or string copies.
- **Total Auxiliary Space:** $\mathcal{O}(1)$.

---

## 10. Edge Cases & Defensive Engineering

1. **Single-Character String (`s = "a"`, $n = 1$):**
   - `limit = (1 + 1) / 2 = 1`. Checks $i = 0$: `s[0] == s[0]` $\implies$ returns `0`.
2. **Odd-Length Without Outer Matches (`s = "abc"`, $n = 3$):**
   - `limit = 2`. At $i = 1$, compares `s[1]` with itself and returns `1`.
3. **Even-Length With All Mismatches (`s = "abcdab"`, $n = 6$):**
   - `limit = 3`. All 3 pairs fail $\implies$ returns `-1`.
4. **Full Palindrome (`s = "abba"`):**
   - Matches immediately at $i = 0$ $\implies$ returns `0`.

---

## 11. Testing & Validation Matrix

| Test Case | `s` | $n$ | Expected | Key Verification Angle |
| :---: | :--- | :---: | :---: | :--- |
| **Ex 1** | `"abcacbd"` | $7$ | `1` | Early match at index `1` |
| **Ex 2** | `"abc"` | $3$ | `1` | Odd-length center self-match (`i == n - 1 - i`) |
| **Ex 3** | `"abcdab"` | $6$ | `-1` | Even-length string with zero symmetric matches |
| **Edge 1** | `"a"` | $1$ | `0` | Minimum length string |
| **Edge 2** | `"aa"` | $2$ | `0` | Two equal characters |
| **Edge 3** | `"ab"` | $2$ | `-1` | Two distinct characters |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Exploit Symmetry to Cut Work in Half:** Any index $i > \lfloor n/2 \rfloor$ is the mirror of an index $n - 1 - i$ already checked earlier.
- **Always Check Odd-Length Center Elements:** Never mistakenly use `i < n / 2`! When $n$ is odd, index `n / 2` satisfies `i == n - 1 - i`, so `s[i] == s[n - 1 - i]` holds trivially and must be included via `(n + 1) / 2` (or `i <= n / 2`).
