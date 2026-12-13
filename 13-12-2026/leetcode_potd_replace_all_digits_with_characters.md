# LeetCode Problem of the Day: Replace All Digits with Characters

- **Problem Link:** [LeetCode 1844 - Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/description/?envType=daily-question&envId=2026-12-13)
- **Difficulty:** Easy
- **Topic Tags:** String, ASCII Arithmetic, Simulation, In-Place Mutation
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Meta, Adobe)

---

## 1. Problem Statement

You are given a $0$-indexed string `s` that has **lowercase English letters** at its **even** indices (`0, 2, 4, ...`) and **digits** at its **odd** indices (`1, 3, 5, ...`).

Define an operation `shift(c, x)`, where `c` is a character and `x` is a digit (`0 <= x <= 9`), that returns the $x^{\text{th}}$ character after `c` in alphabetical order:
- For example, `shift('a', 5) = 'f'` and `shift('x', 0) = 'x'`.

For every **odd** index `i`, replace the digit `s[i]` with `shift(s[i - 1], s[i])`.

Return the string `s` after replacing all digits. It is guaranteed that `shift(s[i - 1], s[i]) <= 'z'` for all odd indices `i`.

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `s = "a1c1e1"`
- **Output:** `"abcdef"`
- **Visual Trace:**
```text
Index:     0     1     2     3     4     5
Original: 'a'   '1'   'c'   '1'   'e'   '1'
                 │           │           │
           +1 ───┘     +1 ───┘     +1 ───┘
                 ▼           ▼           ▼
Result:   'a'   'b'   'c'   'd'   'e'   'f'   ==>  "abcdef"
```

### Example 2
- **Input:** `s = "a1b2c3d4e"`
- **Output:** `"abbdcfdhe"`
- **Explanation:**
  - `i = 1`: `shift('a', 1) = 'b'`
  - `i = 3`: `shift('b', 2) = 'd'`
  - `i = 5`: `shift('c', 3) = 'f'`
  - `i = 7`: `shift('d', 4) = 'h'`
  - Index `8` (`'e'`) is even, so it stays `'e'`. Result = **`"abbdcfdhe"`**.

---

## 3. Constraints & Scale Analysis

- $1 \le s.\text{length} \le 100$
- `s` consists only of lowercase English letters and digits.
- `shift(s[i - 1], s[i]) <= 'z'` for all odd indices `i`.

### Scale & Design Implications
1. **Even vs. Odd Indices Never Chain:** Notice `s[i]` is **always** shifted from the *original* letter `s[i - 1]` (an even index, which is never modified!), never from an earlier shifted odd index.
2. **Contiguous ASCII Guarantee:** Lowercase letters `'a'` (`97`) through `'z'` (`122`) and digits `'0'` (`48`) through `'9'` (`57`) occupy contiguous ASCII/UTF-16 code points:
   $$\text{shift}(c, d) = \text{char}\Big(\text{ord}(c) + (\text{ord}(d) - \text{ord}(\text{'0'}))\Big)$$
3. **Avoid String Concatenation (`ans += ch`) & Modulo Checks:** Stepping `i += 2` across odd indices (`1, 3, 5, ...`) eliminates `i % 2 == 1` branching, and mutating a `char[]` / `string` buffer avoids creating $\mathcal{O}(N)$ intermediate immutable strings ($\mathcal{O}(N^2)$ memory traffic).

---

## 4. Visual Architecture & ASCII Arithmetic Model

```text
  ASCII Digit Code       Numeric Offset        Previous Letter Code      Shifted Letter
  ────────────────       ──────────────        ────────────────────      ──────────────
     '3' (51)       ──►   51 - 48 = 3     ──►    'c' (99) + 3 = 102  ──►    'f' (102)
```

Because the problem guarantees `shift(s[i - 1], s[i]) <= 'z'`, no wrap-around modulo `26` is needed—a single addition suffices!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2**: `s = "a1b2c3d4e"` (Length $N = 9$, mutable buffer initialized to `['a','1','b','2','c','3','d','4','e']`).

| Step (Odd `i`) | `buf[i - 1]` (ASCII) | Digit `buf[i]` | Offset `buf[i] - '0'` | New Char `(char)(buf[i-1] + offset)` | Buffer State |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`i = 1`** | `'a'` (`97`) | `'1'` | `1` | `'b'` (`98`) | `"ab b2c3d4e"` |
| **`i = 3`** | `'b'` (`98`) | `'2'` | `2` | `'d'` (`100`) | `"abbd c3d4e"` |
| **`i = 5`** | `'c'` (`99`) | `'3'` | `3` | `'f'` (`102`) | `"abbdcf d4e"` |
| **`i = 7`** | `'d'` (`100`) | `'4'` | `4` | `'h'` (`104`) | **`"abbdcfdhe"`** |
| **Stop (`i = 9 >= 9`)** | — | — | — | Loop ends! | **`"abbdcfdhe"`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: replaceDigits(s)"]) --> Init["Convert s to mutable char buffer buf<br/>(or mutate s in-place in C/C++)<br/>Set i = 1"]
    Init --> Loop{"i < len(buf) ?"}
    Loop -- "Yes" --> Shift["offset = buf[i] - '0'<br/>buf[i] = char(buf[i - 1] + offset)"]
    Shift --> Step["i = i + 2"]
    Step --> Loop
    Loop -- "No" --> Ret["Return string(buf)"]
    Ret --> End(["End"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#ffffff
    style End fill:#1E88E5,stroke:#0D47A1,color:#ffffff
    style Loop fill:#F57C00,stroke:#E65100,color:#ffffff
    style Shift fill:#43A047,stroke:#1B5E20,color:#ffffff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#ffffff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive Alphabet Lookup + Immutable String Concatenation
- **Concept:** Store `"abcdefghijklmnopqrstuvwxyz"`, scan `i = 0 .. N - 1`, check `i % 2 == 1`, search for `s[i - 1]` in the alphabet string, add `int(s[i])`, and append with `res += newChar`.
- **Why it is suboptimal:** Linear alphabet search costs $\mathcal{O}(26)$ per digit and repeated `res += ...` in Java/C#/JS/Python creates $\mathcal{O}(N)$ intermediate string copies ($\mathcal{O}(N^2)$ character copies).
- **Pseudocode:**
```text
function replaceDigits_Naive(s):
    alpha = "abcdefghijklmnopqrstuvwxyz"
    res = ""
    for i from 0 to len(s) - 1:
        if i % 2 == 0:
            res = res + s[i]
        else:
            pos = alpha.indexOf(s[i - 1])
            offset = parseInt(s[i])
            res = res + alpha[pos + offset]
    return res
```

---

### Method 2: Better — StringBuilder / List Join with `shift()`
- **Concept:** Walk `i = 0 .. N - 1` appending either `s[i]` (even) or `char(ord(s[i - 1]) + ord(s[i]) - ord('0'))` (odd) into a pre-sized builder/list, then join once.
- **Trade-off:** Clean $\mathcal{O}(N)$ time and $\mathcal{O}(N)$ space, though it still checks `i % 2` on every character and copies even-indexed characters manually.
- **Pseudocode:**
```text
function replaceDigits_Builder(s):
    buf = empty StringBuilder(len(s))
    for i from 0 to len(s) - 1:
        if i % 2 == 0:
            buf.append(s[i])
        else:
            buf.append(char(ord(s[i - 1]) + ord(s[i]) - ord('0')))
    return buf.toString()
```

---

### Method 3: Gold-Standard Pro (Stride-2 Odd-Index ASCII Shift)
- **The Core Strategy:**
  - Copy `s` once into a mutable `char[]` / byte buffer (or modify `s` directly in-place in C and C++).
  - Step `i` directly across odd indices: `for (i = 1; i < n; i += 2)`.
  - Compute `buf[i] = buf[i - 1] + (buf[i] - '0')`.
- **Why it is the Gold Standard:**
  - **Minimal Operations:** Visits only $\lfloor N / 2 \rfloor$ indices with zero modulo checks (`i % 2`) and zero alphabet lookups.
  - **Optimal Space:** $\mathcal{O}(1)$ auxiliary space in C/C++ (true in-place mutation), and single-allocation $\mathcal{O}(N)$ in immutable-string languages (Java, Python, C#, JS/TS).

- **Pseudocode:**
```text
function replaceDigits_Pro(s):
    buf = mutable char array of s
    for i from 1 to len(buf) - 1 step 2:
        buf[i] = char(ord(buf[i - 1]) + (ord(buf[i]) - ord('0')))
    return string(buf)
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public String replaceDigits(String s) {
        char[] chars = s.toCharArray();

        // Step directly over odd indices (1, 3, 5, ...) and shift from the preceding letter
        for (int i = 1; i < chars.length; i += 2) {
            chars[i] = (char) (chars[i - 1] + (chars[i] - '0'));
        }

        return new String(chars);
    }
}
```

---

### Python 3

```python
class Solution:
    def replaceDigits(self, s: str) -> str:
        chars = list(s)

        # Shift every odd-indexed digit relative to the letter immediately before it
        for i in range(1, len(chars), 2):
            chars[i] = chr(ord(chars[i - 1]) + int(chars[i]))

        return "".join(chars)
```

---

### C

```c
char* replaceDigits(char* s) {
    // Check s[i - 1] != '\0' first so even-length strings never read s[n + 1] past '\0'
    for (int i = 1; s[i - 1] != '\0' && s[i] != '\0'; i += 2) {
        s[i] = (char)(s[i - 1] + (s[i] - '0'));
    }
    return s;
}
```

---

### C++

```cpp
#include <string>

using namespace std;

class Solution {
  public:
    string replaceDigits(string s) {
        int n = static_cast<int>(s.size());

        // Mutate the value-passed string in-place at odd indices
        for (int i = 1; i < n; i += 2) {
            s[i] = static_cast<char>(s[i - 1] + (s[i] - '0'));
        }

        return s;
    }
};
```

---

### C#

```csharp
public class Solution {
    public string ReplaceDigits(string s) {
        char[] chars = s.ToCharArray();

        // Stride by 2 over odd indices and apply ASCII offset relative to chars[i - 1]
        for (int i = 1; i < chars.Length; i += 2) {
            chars[i] = (char)(chars[i - 1] + (chars[i] - '0'));
        }

        return new string(chars);
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string} s
 * @return {string}
 */
var replaceDigits = function(s) {
    const chars = s.split('');

    // Step across odd indices and replace each digit using UTF-16 code arithmetic
    for (let i = 1; i < chars.length; i += 2) {
        const shiftedCode = chars[i - 1].charCodeAt(0) + (chars[i].charCodeAt(0) - 48);
        chars[i] = String.fromCharCode(shiftedCode);
    }

    return chars.join('');
};
```

---

### TypeScript

```typescript
function replaceDigits(s: string): string {
    const chars: string[] = s.split('');

    // Step across odd indices and replace each digit using UTF-16 code arithmetic
    for (let i = 1; i < chars.length; i += 2) {
        const shiftedCode = chars[i - 1].charCodeAt(0) + (chars[i].charCodeAt(0) - 48);
        chars[i] = String.fromCharCode(shiftedCode);
    }

    return chars.join('');
}
```

---

## 9. Complexity Breakdown

- **Time Complexity:** $\mathcal{O}(N)$
  - The loop visits $\lfloor N / 2 \rfloor$ odd indices, doing $\mathcal{O}(1)$ arithmetic per step; buffer construction/conversion is $\mathcal{O}(N)$.
- **Auxiliary Space Complexity:**
  - **C / C++:** $\mathcal{O}(1)$ extra space (true in-place mutation of `s`).
  - **Java / Python / C# / JS / TS:** $\mathcal{O}(N)$ for the single mutable character buffer (required because strings are immutable in these languages).

---

## 10. Edge Cases & Defensive Engineering

1. **Single-Character String ($N = 1$, e.g., `s = "a"`):**
   - `i = 1` fails `i < 1`, loop executes `0` times, and returns `"a"`.
2. **Zero Shift (`s = "a0z0"`):**
   - `'a' + ('0' - '0') = 'a'`, `'z' + 0 = 'z'` $\implies$ `"aazz"`.
3. **Max Single-Digit Shift to `'z'` (`s = "q9"`):**
   - `'q'` (`113`) `+ 9` = `122` (`'z'`) $\implies$ `"qz"`.
4. **C Null-Terminator Safety on Even Lengths (`s[i - 1] != '\0' && s[i] != '\0'`):**
   - For an even-length string of length $N$ (e.g., `"a1c1e1"`, $N = 6$), `'\0'` sits at even index $N = 6$. Checking only `s[i] != '\0'` with `i += 2` would jump from $i = 5$ to $i = 7$ and read `s[7]` (1 byte past `'\0'`, triggering an AddressSanitizer `heap-buffer-overflow`). Short-circuiting with `s[i - 1] != '\0'` stops safely at `s[6] == '\0'`.

---

## 11. Testing & Validation Matrix

| Test Case | Input `s` | Expected Output | Verification Angle |
| :--- | :--- | :--- | :--- |
| **Example 1** | `"a1c1e1"` | `"abcdef"` | Even length, uniform `+1` shifts |
| **Example 2** | `"a1b2c3d4e"` | `"abbdcfdhe"` | Odd length, trailing untouched letter |
| **Single Char** | `"z"` | `"z"` | Minimum length $N = 1$, loop skipped |
| **Zero Shifts** | `"a0b0c0"` | `"aabbcc"` | Digit `'0'` identity shift |
| **Max Shift `'z'`** | `"q9r8"` | `"qzrz"` | Boundary shift reaching `'z'` (`122`) |
| **Stress Test** | $300$ random valid strings ($N=1..100$) | 100% parity with Naive Alphabet Lookup | Odd/even lengths & all digits `'0'..'9'` |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Exploit Parity Structure with Stride-2 Loops:** Whenever updates occur solely at odd indices, iterate `i = 1; i < n; i += 2` instead of checking `i % 2 == 1` inside a stride-1 loop.
- **Prefer Direct ASCII Offsets:** `c + (d - '0')` avoids lookup tables and string parsing allocations.
- **Avoid Quadratic String Concatenation:** Always mutate a `char[]` / `list` / `StringBuilder` rather than building strings via `+=` in a loop.
