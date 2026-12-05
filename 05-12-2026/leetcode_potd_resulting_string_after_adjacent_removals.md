# LeetCode POTD: Resulting String After Adjacent Removals

- **Problem Link:** [LeetCode 3561 - Resulting String After Adjacent Removals](https://leetcode.com/problems/resulting-string-after-adjacent-removals/description/?envType=daily-question&envId=2026-12-05)
- **Difficulty:** Medium
- **Topic Tags:** String, Stack, Simulation, Circular Alphabet
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Meta, Adobe)

---

## 1. Problem Statement

You are given a string `s` consisting solely of lowercase English letters (`'a'` to `'z'`).

You must repeatedly perform the following operation while `s` contains at least one valid pair:
1. Locate the **leftmost** pair of adjacent characters in `s` that are **consecutive in the circular alphabet** (in either ascending or descending order).
2. Remove both characters from `s` and shift the remaining characters left to close the gap.

Return the resulting string after no more operations can be performed.

### Circular Alphabet Condition
Two lowercase English letters $c_1$ and $c_2$ are consecutive in the circular alphabet if:
- They differ by 1 in ASCII position (`'a'` & `'b'`, `'b'` & `'a'`, ..., `'y'` & `'z'`), **OR**
- They wrap around (`'a'` & `'z'` or `'z'` & `'a'`).

Mathematically:
$$|c_1 - c_2| == 1 \quad \lor \quad |c_1 - c_2| == 25$$

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `s = "abc"`
- **Output:** `"c"`
- **Explanation:**
  - The leftmost consecutive pair is `"ab"` at indices `(0, 1)`.
  - Remove `"ab"` $\implies$ `"c"`.
  - No adjacent pair remains $\implies$ **`"c"`**.

---

### Example 2 (Cascading Removals)
- **Input:** `s = "adcb"`
- **Output:** `""`
- **Explanation:**
  - Initially, `"ad"` ($|0-3|=3$) is not consecutive; `"dc"` ($|3-2|=1$) is the leftmost consecutive pair!
  - Remove `"dc"` $\implies$ `"ab"`.
  - Now `"ab"` is adjacent and consecutive $\implies$ remove `"ab"` $\implies$ **`""`**.

```
Stack Trace on s = "adcb":
1. Read 'a' -> stack: ['a']
2. Read 'd' -> |'a'-'d'| = 3 -> push 'd' -> stack: ['a', 'd']
3. Read 'c' -> |'d'-'c'| = 1 -> POP 'd'!  -> stack: ['a']
4. Read 'b' -> |'a'-'b'| = 1 -> POP 'a'!  -> stack: []
Final Result: ""
```

---

### Example 3 (Circular Wrap-Around `'z'` $\leftrightarrow$ `'a'`)
- **Input:** `s = "zadb"`
- **Output:** `"db"`
- **Explanation:**
  - Leftmost pair `"za"` has $|'z' - 'a'| = 25 \implies$ consecutive!
  - Remove `"za"` $\implies$ `"db"`.
  - Check `"db"`: $|'d' - 'b'| = 2 \neq 1, 25 \implies$ **`"db"`**.

---

## 3. Constraints & Scale Analysis

- $1 \le s.\text{length} \le 10^5$
- `s` consists only of lowercase English letters (`'a'` to `'z'`).

### Scale Implications
- Repeatedly scanning from index `0` to splice out the leftmost pair takes $\mathcal{O}(n^2)$ operations in worst cases like `"fedcbaabcdef"` ($\sim 2.5 \times 10^9$ character shifts for $n = 10^5 \implies$ **TLE**).
- Using a **Stack** processes every character in a single pass, resolving cascading merges in **$\mathcal{O}(n)$ time**!

---

## 4. Key Insights: Why a Single-Pass Stack Simulates Leftmost Removal

### Invariant Proof by Induction
Suppose we process characters $s[0], s[1], \dots, s[n - 1]$ left-to-right, maintaining a stack `st` of surviving characters from the processed prefix:
1. **Invariant:** At every step before reading `s[i]`, `st` contains **zero** consecutive adjacent pairs inside `st[0 .. top - 1]`.
2. **Transition on `s[i]`:** When appending `s[i]` to the right end of `st`:
   - Because `st` itself has no consecutive pairs, the **only possible** consecutive pair in `st + s[i]` (and therefore automatically the **leftmost** one!) is `(st[top - 1], s[i])`.
   - If `isConsecutive(st[top - 1], s[i])`: pop `st[top - 1]` and discard `s[i]`. The surviving prefix `st[0 .. top - 2]` still obeys the invariant!
   - Otherwise: push `s[i]` onto `st`. `st[0 .. top]` still obeys the invariant!
3. **Result:** Every character is pushed at most once and popped at most once, guaranteeing $\mathcal{O}(n)$ worst-case performance.

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: resultingString(s)"] --> B["Initialize char buffer stack[n], top = 0"]
    B --> C["Loop i from 0 to n - 1"]
    C --> D["ch = s[i]"]
    D --> E{"top > 0?"}
    E -->|No| F["stack[top++] = ch"]
    E -->|Yes| G["diff = abs(stack[top - 1] - ch)"]
    G --> H{"diff == 1 OR diff == 25?"}
    H -->|Yes: Consecutive!| I["top-- (pop pair!)"]
    H -->|No| F
    F --> J{"More characters i < n?"}
    I --> J
    J -->|Yes| C
    J -->|No| K["Return string built from stack[0 .. top - 1]"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Repeated Leftmost Scan & Splice | Single-Pass Stack Simulation (Pro) |
| :--- | :--- | :--- |
| **Core Idea** | Loop from `0` to find first consecutive pair, splice, repeat | Push/pop on character stack in one left-to-right sweep |
| **Cascading Pairs** | Re-scans from index `0` after every splice | Resolved immediately in $\mathcal{O}(1)$ via stack top |
| **Time Complexity** | $\mathcal{O}(n^2)$ (TLE on $n = 10^5$) | **$\mathcal{O}(n)$** ($< 5\text{ ms}$) |
| **Space Complexity** | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ (or $\mathcal{O}(1)$ extra in-place in C++) |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Repeated Leftmost Removal ($\mathcal{O}(n^2)$ - TLE)
```text
function resultingStringNaive(s):
    arr = chars(s)
    while true:
        removed = false
        for i from 0 to len(arr) - 2:
            diff = abs(arr[i] - arr[i + 1])
            if diff == 1 or diff == 25:
                remove arr[i] and arr[i + 1]
                removed = true
                break
        if not removed:
            break
    return string(arr)
```

### Method 2: Single-Pass Stack (Optimal - Pro)
```text
function resultingString(s):
    stack = empty char array of size len(s)
    top = 0

    for ch in s:
        if top > 0:
            diff = abs(stack[top - 1] - ch)
            if diff == 1 or diff == 25:
                top -= 1 // Pop consecutive match
                continue
        stack[top++] = ch

    return string(stack[0 .. top - 1])
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    /**
     * Simulates leftmost adjacent circular-consecutive removals using a primitive char stack.
     */
    public String resultingString(String s) {
        int n = s.length();
        char[] stack = new char[n];
        int top = 0;

        for (int i = 0; i < n; i++) {
            char ch = s.charAt(i);
            if (top > 0) {
                int diff = Math.abs(stack[top - 1] - ch);
                if (diff == 1 || diff == 25) {
                    top--;
                    continue;
                }
            }
            stack[top++] = ch;
        }

        return new String(stack, 0, top);
    }
}
```

---

### Python3

```python
class Solution:
    def resultingString(self, s: str) -> str:
        """
        Removes leftmost circular-consecutive adjacent character pairs in O(n) time.
        """
        stack = []

        for ch in s:
            if stack:
                diff = abs(ord(stack[-1]) - ord(ch))
                if diff == 1 or diff == 25:
                    stack.pop()
                    continue
            stack.append(ch)

        return "".join(stack)
```

---

### C++ (17)

```cpp
#include <string>
#include <cstdlib>

using namespace std;

class Solution {
public:
    /**
     * @brief In-place stack simulation returning surviving characters in O(n) time, O(1) extra space.
     */
    string resultingString(string s) {
        int top = 0;
        const int n = static_cast<int>(s.size());

        for (int i = 0; i < n; ++i) {
            char ch = s[i];
            if (top > 0) {
                int diff = abs(s[top - 1] - ch);
                if (diff == 1 || diff == 25) {
                    top--;
                    continue;
                }
            }
            s[top++] = ch;
        }

        s.resize(top);
        return s;
    }
};
```

---

### C

```c
#include <stdlib.h>
#include <string.h>

char* resultingString(char* s) {
    int n = (int)strlen(s);
    char* stack = (char*)malloc((n + 1) * sizeof(char));
    int top = 0;

    for (int i = 0; i < n; i++) {
        char ch = s[i];
        if (top > 0) {
            int diff = stack[top - 1] - ch;
            if (diff < 0) diff = -diff;
            if (diff == 1 || diff == 25) {
                top--;
                continue;
            }
        }
        stack[top++] = ch;
    }

    stack[top] = '\0';
    return stack;
}
```

---

### C#

```csharp
using System;

public class Solution {
    public string ResultingString(string s) {
        int n = s.Length;
        char[] stack = new char[n];
        int top = 0;

        for (int i = 0; i < n; i++) {
            char ch = s[i];
            if (top > 0) {
                int diff = Math.Abs(stack[top - 1] - ch);
                if (diff == 1 || diff == 25) {
                    top--;
                    continue;
                }
            }
            stack[top++] = ch;
        }

        return new string(stack, 0, top);
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {string} s
 * @return {string}
 */
var resultingString = function(s) {
    const n = s.length;
    const stack = new Uint8Array(n);
    let top = 0;

    for (let i = 0; i < n; i++) {
        const ch = s.charCodeAt(i);
        if (top > 0) {
            const diff = Math.abs(stack[top - 1] - ch);
            if (diff === 1 || diff === 25) {
                top--;
                continue;
            }
        }
        stack[top++] = ch;
    }

    let res = "";
    for (let i = 0; i < top; i++) {
        res += String.fromCharCode(stack[i]);
    }
    return res;
};
```

---

### Typescript

```typescript
function resultingString(s: string): string {
    const n = s.length;
    const stack = new Uint8Array(n);
    let top = 0;

    for (let i = 0; i < n; i++) {
        const ch = s.charCodeAt(i);
        if (top > 0) {
            const diff = Math.abs(stack[top - 1] - ch);
            if (diff === 1 || diff === 25) {
                top--;
                continue;
            }
        }
        stack[top++] = ch;
    }

    let res = "";
    for (let i = 0; i < top; i++) {
        res += String.fromCharCode(stack[i]);
    }
    return res;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- Every character in `s` is inspected once, pushed onto the stack at most once, and popped at most once.
- **Total Time Complexity:** $\mathcal{O}(n)$ where $n = s.\text{length} \le 10^5$.

### Space Complexity
- Stack buffer stores at most $n$ characters ($\mathcal{O}(n)$ space; $\mathcal{O}(1)$ extra auxiliary space in C++ when mutating the parameter string `s` in-place).

---

## 10. Edge Cases & Defensive Engineering

1. **Circular Wrap-Around (`'a'` and `'z'`):**
   - `'z' - 'a' = 122 - 97 = 25`. Checking `diff == 1 || diff == 25` cleanly catches both `'az'` and `'za'`.
2. **Identical Characters (`"aa"`, `"zz"`):**
   - `diff == 0`, which is neither `1` nor `25`. Identical characters do **not** cancel out!
3. **Entire String Eliminated (`"adcb"` $\to$ `""`):**
   - Stack empties cleanly (`top = 0`), returning empty string `""` without out-of-bounds access.
4. **Single Character (`"a"`):**
   - `top` never enters comparison branch; returns `"a"`.

---

## 11. Testing & Validation Matrix

| Test Case | `s` | Expected | Key Verification Angle |
| :---: | :--- | :---: | :--- |
| **Ex 1** | `"abc"` | `"c"` | Leftmost pair `"ab"` removed before `"bc"` |
| **Ex 2** | `"adcb"` | `""` | Cascading stack pop empties string completely |
| **Ex 3** | `"zadb"` | `"db"` | Circular wrap-around `'z'` & `'a'` (`diff == 25`) |
| **Identical** | `"aabb"` | `"aabb"` | Duplicate adjacent letters do NOT cancel (`diff == 0`) |
| **Single** | `"z"` | `"z"` | Minimum length $n = 1$ |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Adjacent Cancellation $\implies$ Stack:** Whenever an operation removes adjacent matching/complementary pairs and shifts neighbors together, a single-pass stack resolves all cascading removals in $\mathcal{O}(n)$.
- **Circular Distance Check:** On a 26-letter alphabet, circular adjacency reduces cleanly to `abs(c1 - c2) == 1 || abs(c1 - c2) == 25`.
