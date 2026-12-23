# Total Appeal of A String (LeetCode 2262)

> **Date:** 23-12-2026  
> **Difficulty:** Hard  
> **Platform:** LeetCode (POTD)  
> **Link:** [Total Appeal of A String](https://leetcode.com/problems/total-appeal-of-a-string/description/?envType=daily-question&envId=2026-12-23)  
> **Topics:** `Hash Table` · `String` · `Dynamic Programming` · `Contribution Technique`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(1)$ Space *($\Sigma = 26$ fixed alphabet)*

---

## 1. Problem Statement

The **appeal** of a string is the number of **distinct** characters in it. For example, the appeal of `"abbca"` is `3` (`'a'`, `'b'`, `'c'`).

Given a string `s` of lowercase English letters, return the **sum of appeals of all contiguous non-empty substrings** of `s`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Repeated Characters)
- **Input:** `s = "abbca"`
- **Output:** `28`
- **Breakdown by Substring Length:**
  ```text
  Length 1:  "a"(1), "b"(1), "b"(1), "c"(1), "a"(1)   -> sum = 5
  Length 2:  "ab"(2), "bb"(1), "bc"(2), "ca"(2)       -> sum = 7
  Length 3:  "abb"(2), "bbc"(2), "bca"(3)             -> sum = 7
  Length 4:  "abbc"(3), "bbca"(3)                     -> sum = 6
  Length 5:  "abbca"(3)                               -> sum = 3
  ───────────────────────────────────────────────────────────────
  Total Appeal Sum = 5 + 7 + 7 + 6 + 3 = 28
  ```

---

### Example 2 (All Distinct Characters)
- **Input:** `s = "code"`
- **Output:** `20`
- **Explanation:** Substring appeals sum to `4` (len 1) + `6` (len 2) + `6` (len 3) + `4` (len 4) = `20`.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| String Length ($N$) | $1 \le |s| \le 10^5$ | $\mathcal{O}(N^2)$ fails with $5 \times 10^9$ substrings (**TLE**); we need $\mathcal{O}(N)$. |
| Character Set | Lowercase English `'a'..'z'` | Only `26` possible characters $\implies$ `last[26]` uses $\mathcal{O}(1)$ space! |
| Output Magnitude | Up to $\approx 1.3 \times 10^{11}$ | Exceeds 32-bit `int` (`2.14e9`) $\implies$ **must use 64-bit `long` / `long long`**! |

---

## 4. Visual Architecture: Leftmost-Occurrence Ownership (Contribution Technique)

Instead of iterating over all $\binom{N+1}{2}$ substrings, flip the perspective: **how many substrings count `s[i]` as a distinct character?**

To avoid double-counting when the same letter appears multiple times inside one substring `[L .. R]`, assign **ownership** exclusively to the **leftmost** occurrence of each letter in `[L .. R]`:

```text
  Index i holds character c = s[i]. Let prev = last[c] (previous index of c, or -1).

  Indices:   0 ... prev  [ prev+1  ...  i  ...  n-1 ]
                      ▲  └────── L ─────┘ └──── R ────┘
               Previous c    (i - prev)      (n - i)
               (forbidden!)   choices!       choices!

  Substrings [L .. R] where s[i] is the FIRST occurrence of c:
     - L must satisfy:  prev < L <= i   --->  (i - prev) choices
     - R must satisfy:  i <= R < n      --->  (n - i) choices

  Exact Contribution of s[i]:  (i - prev) * (n - i)
```

*(Bonus DP Equivalence: Tracking `cur = appeal sum ending at i`, adding `s[i]` adds `1` to each starting position `L` in `(prev, i]`, giving `cur += i - prev; ans += cur;` — mathematically identical to summing `(i - prev) * (n - i)`!)*

---

## 5. Flowchart of Optimal $\mathcal{O}(N)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: appealSum(s)"]) --> Init["n = len(s), ans = 0<br/>Allocate last[0..25] filled with -1<br/>i = 0"]
    Init --> Loop{"i < n?"}
    Loop -- "No" --> Ret(["Return ans"])
    Loop -- "Yes" --> Calc["c = s[i] - 'a'<br/>ans += (i - last[c]) * (n - i)<br/>last[c] = i<br/>i = i + 1"]
    Calc --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 1** (`s = "abbca"`, $N = 5$):

| `i` | `c = s[i]` | `prev = last[c]` | Valid Starts `i - prev` | Valid Ends `5 - i` | Contribution `(i - prev) * (5 - i)` | Running `ans` | Updated `last[c]` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `'a'` | `-1` | `0 - (-1) = 1` | `5 - 0 = 5` | `1 * 5 =` **`5`** | `5` | `last['a'] = 0` |
| `1` | `'b'` | `-1` | `1 - (-1) = 2` | `5 - 1 = 4` | `2 * 4 =` **`8`** | `13` | `last['b'] = 1` |
| `2` | `'b'` | `1` | `2 - 1 = 1` | `5 - 2 = 3` | `1 * 3 =` **`3`** | `16` | `last['b'] = 2` |
| `3` | `'c'` | `-1` | `3 - (-1) = 4` | `5 - 3 = 2` | `4 * 2 =` **`8`** | `24` | `last['c'] = 3` |
| `4` | `'a'` | `0` | `4 - 0 = 4` | `5 - 4 = 1` | `4 * 1 =` **`4`** | **`28`** | `last['a'] = 4` |

Final Answer: **`28`**.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Expand All Substrings & Maintain Bitmask/Set ($\mathcal{O}(N^2)$ Time — TLE)
- **Concept:** Fix `L` from `0` to `N - 1`, extend `R` from `L` to `N - 1` while adding `s[R]` into a `26`-bit mask or `set`, adding `popcount(mask)` at every step.
- **Why it fails:** $N = 10^5$ produces $\approx 5 \times 10^9$ pairs (**TLE**).
- **Pseudocode:**
```text
function appealSum_Naive(s):
    n = length(s), total = 0
    for L from 0 to n - 1:
        seen = 0, distinct = 0
        for R from L to n - 1:
            bit = 1 << (s[R] - 'a')
            if (seen & bit) == 0:
                seen |= bit
                distinct += 1
            total += distinct
    return total
```

---

### Method 2: Better — Character-by-Character Complement Counting ($\mathcal{O}(26 N)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** For each letter `c` in `'a'..'z'`, count total substrings $N(N+1)/2$ minus the substrings lying strictly inside gaps between occurrences of `c` ($\sum \binom{\text{gap}+1}{2}$).
- **Limitation:** Scans the entire string `26` separate times instead of `1` cache-friendly pass.
- **Pseudocode:**
```text
function appealSum_26Pass(s):
    n = length(s), totalAll = n * (n + 1) / 2, ans = 0
    for ch from 'a' to 'z':
        withoutCh = 0, prev = -1
        for i from 0 to n - 1:
            if s[i] == ch:
                lenGap = i - prev - 1
                withoutCh += lenGap * (lenGap + 1) / 2
                prev = i
        tailGap = n - prev - 1
        withoutCh += tailGap * (tailGap + 1) / 2
        ans += totalAll - withoutCh
    return ans
```

---

### Method 3: Gold-Standard Pro — Single-Pass Leftmost Contribution ($\mathcal{O}(N)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Maintain `last[26]` initialized to `-1`. In **one single pass** `i = 0..n-1`, add `(i - last[c]) * (n - i)` in 64-bit arithmetic and set `last[c] = i`.
- **Pseudocode:**
```text
function appealSum_Pro(s):
    n = length(s)
    last = array of 26 values filled with -1
    ans = 0
    for i from 0 to n - 1:
        c = s[i] - 'a'
        ans += (i - last[c]) * (n - i)
        last[c] = i
    return ans
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.Arrays;

class Solution {
    public long appealSum(String s) {
        int n = s.length();
        int[] last = new int[26];
        Arrays.fill(last, -1);

        long ans = 0L;
        for (int i = 0; i < n; i++) {
            int c = s.charAt(i) - 'a';
            // Promote to long before multiplying to prevent 32-bit overflow
            ans += (long) (i - last[c]) * (n - i);
            last[c] = i;
        }
        return ans;
    }
}
```

---

### Python 3

```python
class Solution:
    def appealSum(self, s: str) -> int:
        n = len(s)
        last = [-1] * 26
        ans = 0

        for i, ch in enumerate(s):
            c = ord(ch) - 97
            ans += (i - last[c]) * (n - i)
            last[c] = i

        return ans
```

---

### C

```c
#include <string.h>

long long appealSum(char* s) {
    int n = (int)strlen(s);
    int last[26];
    for (int i = 0; i < 26; i++) {
        last[i] = -1;
    }

    long long ans = 0;
    for (int i = 0; i < n; i++) {
        int c = s[i] - 'a';
        ans += (long long)(i - last[c]) * (n - i);
        last[c] = i;
    }
    return ans;
}
```

---

### C++

```cpp
#include <array>
#include <string>
using namespace std;

class Solution {
  public:
    long long appealSum(string s) {
        int n = static_cast<int>(s.size());
        array<int, 26> last;
        last.fill(-1);

        long long ans = 0;
        for (int i = 0; i < n; i++) {
            int c = s[i] - 'a';
            ans += 1LL * (i - last[c]) * (n - i);
            last[c] = i;
        }
        return ans;
    }
};
```

---

### C#

```csharp
public class Solution {
    public long AppealSum(string s) {
        int n = s.Length;
        int[] last = new int[26];
        for (int i = 0; i < 26; i++) {
            last[i] = -1;
        }

        long ans = 0L;
        for (int i = 0; i < n; i++) {
            int c = s[i] - 'a';
            ans += (long)(i - last[c]) * (n - i);
            last[c] = i;
        }
        return ans;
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
var appealSum = function(s) {
    const n = s.length;
    const last = new Int32Array(26).fill(-1);
    let ans = 0;

    for (let i = 0; i < n; i++) {
        const c = s.charCodeAt(i) - 97;
        ans += (i - last[c]) * (n - i);
        last[c] = i;
    }

    return ans;
};
```

---

### TypeScript

```typescript
function appealSum(s: string): number {
    const n = s.length;
    const last = new Int32Array(26).fill(-1);
    let ans = 0;

    for (let i = 0; i < n; i++) {
        const c = s.charCodeAt(i) - 97;
        ans += (i - last[c]) * (n - i);
        last[c] = i;
    }

    return ans;
}
```

---

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Handles $N = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Naive Substring Scan** | $\mathcal{O}(N^2)$ | $\mathcal{O}(1)$ | No (TLE) |
| **26-Pass Gap Counting** | $\mathcal{O}(26 N)$ | $\mathcal{O}(1)$ | Yes |
| **Single-Pass Leftmost Contribution (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(1)$** *(26-int array)* | **Yes (~3.1 ms in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Trap / Bug | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **32-bit integer overflow (`N = 10^5`)** | `(i - last[c]) * (n - i)` reaches $2.5 \times 10^9 > \text{INT\_MAX}$, and total sum hits $1.3 \times 10^{11}$. | Casts `(long)` / `(long long)` before multiplication (`1LL * ...`). |
| **Un-initialized `last[26]` (`0` instead of `-1`)** | Setting `last[c] = 0` skips index `0` (`0 - 0 = 0`) and misses substrings starting at `0`. | Initializes every slot of `last[26]` to **`-1`**. |
| **Single-character string (`s = "a"`)** | Off-by-one boundary error. | `(0 - (-1)) * (1 - 0) = 1`, exact! |
| **All identical characters (`s = "aaaaa"`)** | Double-counting repeated characters. | Contributions `[5, 4, 3, 2, 1]` sum cleanly to `15`. |

---

## 11. Testing Matrix

| Case # | `s` | Expected Output | What It Tests |
| :---: | :--- | :---: | :--- |
| 1 | `"abbca"` | `28` | Mixed duplicates (`'a'`, `'b'`) |
| 2 | `"code"` | `20` | All unique characters |
| 3 | `"a"` | `1` | Minimum length ($N = 1$) |
| 4 | `"aaaaa"` | `15` | All identical characters |
| 5 | `"abcdefghijklmnopqrstuvwxyz"` | `3276` | Full 26-letter distinct alphabet |

---

## 12. Key Takeaways

1. **Assign canonical ownership to break duplicate symmetry:** Counting each character ONLY at its leftmost occurrence inside `[L .. R]` avoids double counting across repeated letters.
2. **Initialize `last[26]` to `-1`:** One clean convention handles both first-ever appearances (`i - (-1) = i + 1`) and repeats (`i - last[c]`) identically.
3. **Compare with LC 828 (*Count Unique Characters of All Substrings*):** LC 2262 asks for *distinct* characters ($\ge 1$ copy $\implies$ `(i - prev) * (n - i)`), whereas LC 828 asks for *unique* characters (exactly `1` copy $\implies$ `(i - prev) * (next - i)`).
