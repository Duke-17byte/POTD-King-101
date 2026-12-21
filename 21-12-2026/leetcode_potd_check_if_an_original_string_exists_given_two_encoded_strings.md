# Check if an Original String Exists Given Two Encoded Strings (LeetCode 2060)

> **Date:** 21-12-2026  
> **Difficulty:** Hard  
> **Platform:** LeetCode (POTD)  
> **Link:** [Check if an Original String Exists Given Two Encoded Strings](https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings/description/?envType=daily-question&envId=2026-12-21)  
> **Topics:** `String` · `Dynamic Programming` · `Memoization (DFS)` · `Parsing`  
> **Optimal Complexity:** $\mathcal{O}(N_1 \cdot N_2 \cdot D)$ Time & Space *($D \le 1999$, typically $\ll 50\,000$ reachable states)*

---

## 1. Problem Statement

An original string of lowercase English letters can be **encoded** via three steps:
1. Split it into non-empty contiguous substrings.
2. Optionally replace any subset of those substrings with their decimal lengths (as numeric strings).
3. Concatenate all pieces back together.

Given two encoded strings `s1` and `s2`, return `true` if there exists **at least one** original string that can encode into **both** `s1` and `s2`, and `false` otherwise.

> [!IMPORTANT]
> **Adjacent Digits Can Split Arbitrarily!**  
> A numeric run like `"123"` can represent:
> - Length **`123`** (all 3 digits as one number),
> - Lengths **`1` + `23`** or **`12` + `3`**, or
> - Lengths **`1` + `2` + `3`**!  
> Notice digits in `s1` and `s2` are guaranteed to be `'1'..'9'` (no `'0'`), and at most **3 consecutive digits** ever appear together!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Single Multi-Digit Length)
- **Input:** `s1 = "internationalization"`, `s2 = "i18n"`
- **Output:** `true`
- **Visual:**
  ```text
  s1:  i | n t e r n a t i o n a l i z a t i o | n
       ▲ └──────────────── 18 chars ─────────────┘ ▲
  s2:  i |                  18                   | n
  ```

---

### Example 2 (Multi-Way Digit Splitting)
- **Input:** `s1 = "l123e"`, `s2 = "44"`
- **Output:** `true`
- **Visual:**
  ```text
  Original string:  l   e   e   t   c   o   d   e    (length = 8)
  s1 splits as:    "l" | 1 |  2  |    3    | "e"     (1 + 1 + 2 + 3 + 1 = 8)
  s2 splits as:    └──── 4 ────┘ └───── 4 ─────┘     (4 + 4 = 8)
  ```
- **Explanation:** Reading `"123"` in `s1` as `1 + 2 + 3 = 6` wildcards and `"44"` in `s2` as `4 + 4 = 8` wildcards aligns `"l??????e"` with `"????????"` via `"leetcode"`!

---

### Example 3 (Literal Character Conflict)
- **Input:** `s1 = "a5b"`, `s2 = "c5b"`
- **Output:** `false`
- **Explanation:** Position `0` must simultaneously be `'a'` (from `s1`) and `'c'` (from `s2`) — impossible!

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| String Lengths | $1 \le |s_1|, |s_2| \le 40$ | Very small string indices `(i, j)` (`41 x 41 = 1,681` pairs)! |
| Allowed Characters | `'a'..'z'` and `'1'..'9'` | Zero `'0'` digits $\implies$ every numeric segment represents length $\ge 1$. |
| Max Consecutive Digits | At most `3` digits | Any single parsed length lies in **`[1, 999]`**! |
| Wildcard Length Balance (`diff`) | `-999 <= diff <= 999` | By always advancing the **trailing** pointer, `diff` never leaves `[-999, +999]` (`2000` possible values)! |

---

## 4. Visual Architecture: 3D Memoization With Signed Wildcard Balance `diff`

Define the DP state **`dfs(i, j, diff)`**:
- `i`: current cursor in `s1` (`0 .. n1`)
- `j`: current cursor in `s2` (`0 .. n2`)
- `diff`: **signed wildcard lead** (`s1` decoded length minus `s2` decoded length):
  - **`diff > 0`:** `s1` has emitted `diff` wildcard (`'?'`) characters *ahead* of `s2`.
  - **`diff < 0`:** `s2` has emitted `-diff` wildcard (`'?'`) characters *ahead* of `s1`.
  - **`diff == 0`:** Both prefixes have exact equal decoded length!

```text
  Always advance the side that is BEHIND (prevents |diff| from ever exceeding 999!):

    Case 1: i == n1 AND j == n2
        Valid iff diff == 0!

    Case 2: diff == 0 AND both s1[i], s2[j] are letters
        Letters must match literally: s1[i] == s2[j] -> dfs(i + 1, j + 1, 0)

    Case 3: diff <= 0 AND i < n1   (s1 needs to catch up, OR balanced with a digit on s1)
        - If s1[i] is digit: try every contiguous number val from s1[i..k] (1..3 digits)
              -> dfs(k + 1, j, diff + val)        [since diff <= 0, diff + val <= +999!]
        - Else if diff < 0 (s1[i] is letter matching a wildcard from s2):
              -> dfs(i + 1, j, diff + 1)

    Case 4: diff >= 0 AND j < n2   (s2 needs to catch up, OR balanced with a digit on s2)
        - If s2[j] is digit: try every contiguous number val from s2[j..k] (1..3 digits)
              -> dfs(i, k + 1, diff - val)        [since diff >= 0, diff - val >= -999!]
        - Else if diff > 0 (s2[j] is letter matching a wildcard from s1):
              -> dfs(i, j + 1, diff - 1)
```

> [!TIP]
> **Why `diff` is strictly bounded to `[-999, +999]`:**  
> We NEVER add to `diff` when `diff > 0`, and NEVER subtract from `diff` when `diff < 0`. Because every numeric run has at most `3` digits (`val <= 999`), **`-999 <= diff <= 999`** holds as a strict invariant!

---

## 5. Flowchart of Optimal Memoized DP

```mermaid
flowchart TD
    Start(["dfs(i, j, diff)"]) --> EndChk{"i == n1 AND j == n2?"}
    EndChk -- "Yes" --> RetZero(["Return diff == 0"])
    EndChk -- "No" --> VisChk{"visited[i][j][diff + 1000]?"}
    VisChk -- "Yes" --> RetFalse(["Return false"])
    VisChk -- "No" --> Mark["Mark visited[i][j][diff + 1000] = true"]
    Mark --> BothLet{"diff == 0 AND i < n1 AND j < n2<br/>AND both are letters?"}
    BothLet -- "Yes" --> EqChk{"s1[i] == s2[j]?"}
    EqChk -- "Yes" --> StepBoth["Return dfs(i + 1, j + 1, 0)"]
    EqChk -- "No" --> RetFalse

    BothLet -- "No" --> Adv1{"diff <= 0 AND i < n1?"}
    Adv1 -- "Yes & digit" --> TryDig1["Try prefix vals 1..3 digits:<br/>if dfs(k + 1, j, diff + val) -> true"]
    Adv1 -- "Yes & letter & diff < 0" --> Step1["Return dfs(i + 1, j, diff + 1)"]
    Adv1 -- "No / fell through" --> Adv2{"diff >= 0 AND j < n2?"}

    Adv2 -- "Yes & digit" --> TryDig2["Try prefix vals 1..3 digits:<br/>if dfs(i, k + 1, diff - val) -> true"]
    Adv2 -- "Yes & letter & diff > 0" --> Step2["Return dfs(i, j + 1, diff - 1)"]
    Adv2 -- "No" --> RetFalse

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetZero fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetFalse fill:#D32F2F,stroke:#B71C1C,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 2** (`s1 = "l123e"`, `s2 = "44"`):

| Call `(i, j, diff)` | Active Side & Token | Next State Chosen | Remaining Target State |
| :--- | :--- | :--- | :--- |
| `dfs(0, 0, 0)` | `diff=0`, `s1[0]='l'`, `s2[0]='4'` (digit) | Advance `s2` digit `4` $\to$ `diff = -4` | `(0, 1, -4)` |
| `dfs(0, 1, -4)` | `diff=-4 < 0`, `s1[0]='l'` (letter) | Consume 1 wildcard $\to$ `diff = -3` | `(1, 1, -3)` |
| `dfs(1, 1, -3)` | `diff=-3 < 0`, `s1[1]='1'` (split `'1'` alone) | Add `1` $\to$ `diff = -2` | `(2, 1, -2)` |
| `dfs(2, 1, -2)` | `diff=-2 < 0`, `s1[2]='2'` (split `'2'` alone) | Add `2` $\to$ `diff = 0` | `(3, 1, 0)` |
| `dfs(3, 1, 0)` | `diff=0`, `s1[3]='3'` (digit) | Add `3` $\to$ `diff = +3` | `(4, 1, +3)` |
| `dfs(4, 1, +3)` | `diff=+3 > 0`, `s2[1]='4'` (digit) | Subtract `4` $\to$ `diff = -1` | `(4, 2, -1)` |
| `dfs(4, 2, -1)` | `diff=-1 < 0`, `s1[4]='e'` (letter) | Consume 1 wildcard $\to$ `diff = 0` | `(5, 2, 0)` |
| **`dfs(5, 2, 0)`** | `i == 5 == n1`, `j == 2 == n2`, `diff == 0` | Base case hit! | **`true`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Materialize All Wildcard Expansions ($\mathcal{O}(2^N)$ Strings — TLE & MLE)
- **Concept:** Expand every digit run of `s1` and `s2` into explicit `'?'` wildcard strings (e.g., `"123"` $\to$ `'?' * 123`, `'?' * 15`, `'?' * 24`, `'?' * 6`) and compare every pair of expanded strings character-by-character.
- **Why it fails:** Up to $40 / 3 \approx 13$ three-digit blocks generate $4^{13} \approx 6.7 \times 10^7$ strings of length up to $13\,000$ (**TLE & MLE**).
- **Pseudocode:**
```text
function possiblyEquals_Naive(s1, s2):
    w1 = allWildcardExpansions(s1)
    w2 = allWildcardExpansions(s2)
    for a in w1:
        for b in w2:
            if len(a) == len(b) and all (a[k] == b[k] or a[k] == '?' or b[k] == '?'):
                return true
    return false
```

---

### Method 2: Better — Backtracking DFS With Signed `diff` Without Memoization ($\mathcal{O}(4^{N/3})$ Time — TLE)
- **Concept:** Replace explicit `'?'` strings with the integer offset `diff`, advancing whichever side is behind.
- **Why it still TLEs:** Multiple digit-splitting combinations arrive at the exact same `(i, j, diff)` state (for example, `"123456"` can reach total length `27` in multiple ways), causing exponential redundant exploration.
- **Pseudocode:**
```text
function possiblyEquals_Backtrack(s1, s2):
    function dfs(i, j, diff):
        // Same transitions as optimal DP, without visited memoization
        ...
    return dfs(0, 0, 0)
```

---

### Method 3: Gold-Standard Pro — 3D Memoized DFS on `(i, j, diff)` With Bounded `[-999, 999]` State Space
- **The Key Optimization:** Memoize dead states `(i, j, diff + 1000)` in a flat boolean array (or packed integer set in Python) so each reachable `(i, j, diff)` state is explored **at most once**. Returning `true` short-circuits immediately.
- **Pseudocode:**
```text
function possiblyEquals_Pro(s1, s2):
    visited = boolean table of size (n1 + 1) x (n2 + 1) x 2000

    function dfs(i, j, diff):
        if i == n1 and j == n2: return diff == 0
        if visited[i][j][diff + 1000]: return false
        visited[i][j][diff + 1000] = true

        if diff == 0 and i < n1 and j < n2 and isLetter(s1[i]) and isLetter(s2[j]):
            return s1[i] == s2[j] and dfs(i + 1, j + 1, 0)

        if diff <= 0 and i < n1:
            if isDigit(s1[i]):
                val = 0
                for k from i to n1 - 1 while isDigit(s1[k]):
                    val = val * 10 + digit(s1[k])
                    if dfs(k + 1, j, diff + val): return true
                return false
            else if diff < 0:
                return dfs(i + 1, j, diff + 1)

        if diff >= 0 and j < n2:
            if isDigit(s2[j]):
                val = 0
                for k from j to n2 - 1 while isDigit(s2[k]):
                    val = val * 10 + digit(s2[k])
                    if dfs(i, k + 1, diff - val): return true
                return false
            else if diff > 0:
                return dfs(i, j + 1, diff - 1)

        return false

    return dfs(0, 0, 0)
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    private static final int WIDTH = 2000;
    private static final int OFFSET = 1000;

    public boolean possiblyEquals(String s1, String s2) {
        int n1 = s1.length();
        int n2 = s2.length();
        int strideI = (n2 + 1) * WIDTH;
        boolean[] visited = new boolean[(n1 + 1) * strideI];
        return dfs(s1, s2, n1, n2, strideI, visited, 0, 0, 0);
    }

    private boolean dfs(String s1, String s2, int n1, int n2,
                        int strideI, boolean[] visited, int i, int j, int diff) {
        if (i == n1 && j == n2) {
            return diff == 0;
        }
        int state = i * strideI + j * WIDTH + (diff + OFFSET);
        if (visited[state]) {
            return false;
        }
        visited[state] = true;

        // Direct character match when both lengths are aligned at letters
        if (diff == 0 && i < n1 && j < n2
                && !Character.isDigit(s1.charAt(i))
                && !Character.isDigit(s2.charAt(j))) {
            return s1.charAt(i) == s2.charAt(j)
                    && dfs(s1, s2, n1, n2, strideI, visited, i + 1, j + 1, 0);
        }

        // Advance trailing s1 (or expand s1 digit run at diff == 0)
        if (diff <= 0 && i < n1) {
            if (Character.isDigit(s1.charAt(i))) {
                int val = 0;
                for (int k = i; k < n1 && Character.isDigit(s1.charAt(k)); k++) {
                    val = val * 10 + (s1.charAt(k) - '0');
                    if (dfs(s1, s2, n1, n2, strideI, visited, k + 1, j, diff + val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff < 0) {
                return dfs(s1, s2, n1, n2, strideI, visited, i + 1, j, diff + 1);
            }
        }

        // Advance trailing s2 (or expand s2 digit run when s1 started with a letter at diff == 0)
        if (diff >= 0 && j < n2) {
            if (Character.isDigit(s2.charAt(j))) {
                int val = 0;
                for (int k = j; k < n2 && Character.isDigit(s2.charAt(k)); k++) {
                    val = val * 10 + (s2.charAt(k) - '0');
                    if (dfs(s1, s2, n1, n2, strideI, visited, i, k + 1, diff - val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff > 0) {
                return dfs(s1, s2, n1, n2, strideI, visited, i, j + 1, diff - 1);
            }
        }

        return false;
    }
}
```

---

### Python 3

```python
class Solution:
    def possiblyEquals(self, s1: str, s2: str) -> bool:
        n1, n2 = len(s1), len(s2)
        # Pack (i <= 40, j <= 40, diff + 1000 < 2000) into one integer key
        seen: set[int] = set()

        def dfs(i: int, j: int, diff: int) -> bool:
            if i == n1 and j == n2:
                return diff == 0

            key = (i << 18) | (j << 12) | (diff + 1000)
            if key in seen:
                return False
            seen.add(key)

            # Both aligned on letters -> must match directly
            if diff == 0 and i < n1 and j < n2 and s1[i].isalpha() and s2[j].isalpha():
                return s1[i] == s2[j] and dfs(i + 1, j + 1, 0)

            # Advance s1 whenever s1 trails or is balanced (diff <= 0)
            if diff <= 0 and i < n1:
                if s1[i].isdigit():
                    val = 0
                    k = i
                    while k < n1 and s1[k].isdigit():
                        val = val * 10 + int(s1[k])
                        if dfs(k + 1, j, diff + val):
                            return True
                        k += 1
                    return False
                if diff < 0:
                    return dfs(i + 1, j, diff + 1)

            # Advance s2 whenever s2 trails or starts with a digit at diff == 0
            if diff >= 0 and j < n2:
                if s2[j].isdigit():
                    val = 0
                    k = j
                    while k < n2 and s2[k].isdigit():
                        val = val * 10 + int(s2[k])
                        if dfs(i, k + 1, diff - val):
                            return True
                        k += 1
                    return False
                if diff > 0:
                    return dfs(i, j + 1, diff - 1)

            return False

        return dfs(0, 0, 0)
```

---

### C

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

#define WIDTH 2000
#define OFFSET 1000

typedef struct {
    const char* s1;
    const char* s2;
    int n1;
    int n2;
    int strideI;
    uint8_t* visited;
} DpCtx;

static inline bool isDig(char c) {
    return c >= '0' && c <= '9';
}

static bool dfs(DpCtx* ctx, int i, int j, int diff) {
    if (i == ctx->n1 && j == ctx->n2) {
        return diff == 0;
    }
    int state = i * ctx->strideI + j * WIDTH + (diff + OFFSET);
    if (ctx->visited[state]) {
        return false;
    }
    ctx->visited[state] = 1;

    if (diff == 0 && i < ctx->n1 && j < ctx->n2 && !isDig(ctx->s1[i]) && !isDig(ctx->s2[j])) {
        return ctx->s1[i] == ctx->s2[j] && dfs(ctx, i + 1, j + 1, 0);
    }

    if (diff <= 0 && i < ctx->n1) {
        if (isDig(ctx->s1[i])) {
            int val = 0;
            for (int k = i; k < ctx->n1 && isDig(ctx->s1[k]); k++) {
                val = val * 10 + (ctx->s1[k] - '0');
                if (dfs(ctx, k + 1, j, diff + val)) {
                    return true;
                }
            }
            return false;
        } else if (diff < 0) {
            return dfs(ctx, i + 1, j, diff + 1);
        }
    }

    if (diff >= 0 && j < ctx->n2) {
        if (isDig(ctx->s2[j])) {
            int val = 0;
            for (int k = j; k < ctx->n2 && isDig(ctx->s2[k]); k++) {
                val = val * 10 + (ctx->s2[k] - '0');
                if (dfs(ctx, i, k + 1, diff - val)) {
                    return true;
                }
            }
            return false;
        } else if (diff > 0) {
            return dfs(ctx, i, j + 1, diff - 1);
        }
    }

    return false;
}

bool possiblyEquals(char* s1, char* s2) {
    int n1 = (int)strlen(s1);
    int n2 = (int)strlen(s2);
    int strideI = (n2 + 1) * WIDTH;
    uint8_t* visited = (uint8_t*)calloc((size_t)(n1 + 1) * strideI, sizeof(uint8_t));

    DpCtx ctx = {s1, s2, n1, n2, strideI, visited};
    bool ans = dfs(&ctx, 0, 0, 0);
    free(visited);
    return ans;
}
```

---

### C++

```cpp
#include <cctype>
#include <cstdint>
#include <string>
#include <vector>
using namespace std;

class Solution {
  private:
    static constexpr int WIDTH = 2000;
    static constexpr int OFFSET = 1000;

    bool dfs(const string& s1, const string& s2, int n1, int n2,
             int strideI, vector<uint8_t>& visited, int i, int j, int diff) {
        if (i == n1 && j == n2) {
            return diff == 0;
        }
        int state = i * strideI + j * WIDTH + (diff + OFFSET);
        if (visited[state]) {
            return false;
        }
        visited[state] = 1;

        if (diff == 0 && i < n1 && j < n2 && !isdigit(s1[i]) && !isdigit(s2[j])) {
            return s1[i] == s2[j] && dfs(s1, s2, n1, n2, strideI, visited, i + 1, j + 1, 0);
        }

        if (diff <= 0 && i < n1) {
            if (isdigit(s1[i])) {
                int val = 0;
                for (int k = i; k < n1 && isdigit(s1[k]); k++) {
                    val = val * 10 + (s1[k] - '0');
                    if (dfs(s1, s2, n1, n2, strideI, visited, k + 1, j, diff + val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff < 0) {
                return dfs(s1, s2, n1, n2, strideI, visited, i + 1, j, diff + 1);
            }
        }

        if (diff >= 0 && j < n2) {
            if (isdigit(s2[j])) {
                int val = 0;
                for (int k = j; k < n2 && isdigit(s2[k]); k++) {
                    val = val * 10 + (s2[k] - '0');
                    if (dfs(s1, s2, n1, n2, strideI, visited, i, k + 1, diff - val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff > 0) {
                return dfs(s1, s2, n1, n2, strideI, visited, i, j + 1, diff - 1);
            }
        }

        return false;
    }

  public:
    bool possiblyEquals(string s1, string s2) {
        int n1 = static_cast<int>(s1.size());
        int n2 = static_cast<int>(s2.size());
        int strideI = (n2 + 1) * WIDTH;
        vector<uint8_t> visited((n1 + 1) * strideI, 0);
        return dfs(s1, s2, n1, n2, strideI, visited, 0, 0, 0);
    }
};
```

---

### C#

```csharp
public class Solution {
    private const int WIDTH = 2000;
    private const int OFFSET = 1000;

    public bool PossiblyEquals(string s1, string s2) {
        int n1 = s1.Length;
        int n2 = s2.Length;
        int strideI = (n2 + 1) * WIDTH;
        bool[] visited = new bool[(n1 + 1) * strideI];
        return Dfs(s1, s2, n1, n2, strideI, visited, 0, 0, 0);
    }

    private bool Dfs(string s1, string s2, int n1, int n2,
                     int strideI, bool[] visited, int i, int j, int diff) {
        if (i == n1 && j == n2) {
            return diff == 0;
        }
        int state = i * strideI + j * WIDTH + (diff + OFFSET);
        if (visited[state]) {
            return false;
        }
        visited[state] = true;

        if (diff == 0 && i < n1 && j < n2 && !char.IsDigit(s1[i]) && !char.IsDigit(s2[j])) {
            return s1[i] == s2[j] && Dfs(s1, s2, n1, n2, strideI, visited, i + 1, j + 1, 0);
        }

        if (diff <= 0 && i < n1) {
            if (char.IsDigit(s1[i])) {
                int val = 0;
                for (int k = i; k < n1 && char.IsDigit(s1[k]); k++) {
                    val = val * 10 + (s1[k] - '0');
                    if (Dfs(s1, s2, n1, n2, strideI, visited, k + 1, j, diff + val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff < 0) {
                return Dfs(s1, s2, n1, n2, strideI, visited, i + 1, j, diff + 1);
            }
        }

        if (diff >= 0 && j < n2) {
            if (char.IsDigit(s2[j])) {
                int val = 0;
                for (int k = j; k < n2 && char.IsDigit(s2[k]); k++) {
                    val = val * 10 + (s2[k] - '0');
                    if (Dfs(s1, s2, n1, n2, strideI, visited, i, k + 1, diff - val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff > 0) {
                return Dfs(s1, s2, n1, n2, strideI, visited, i, j + 1, diff - 1);
            }
        }

        return false;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string} s1
 * @param {string} s2
 * @return {boolean}
 */
var possiblyEquals = function(s1, s2) {
    const n1 = s1.length;
    const n2 = s2.length;
    const WIDTH = 2000;
    const OFFSET = 1000;
    const strideI = (n2 + 1) * WIDTH;
    const visited = new Uint8Array((n1 + 1) * strideI);

    const isDigit = (code) => code >= 48 && code <= 57;

    function dfs(i, j, diff) {
        if (i === n1 && j === n2) {
            return diff === 0;
        }
        const state = i * strideI + j * WIDTH + (diff + OFFSET);
        if (visited[state]) {
            return false;
        }
        visited[state] = 1;

        if (diff === 0 && i < n1 && j < n2 && !isDigit(s1.charCodeAt(i)) && !isDigit(s2.charCodeAt(j))) {
            return s1.charCodeAt(i) === s2.charCodeAt(j) && dfs(i + 1, j + 1, 0);
        }

        if (diff <= 0 && i < n1) {
            if (isDigit(s1.charCodeAt(i))) {
                let val = 0;
                for (let k = i; k < n1 && isDigit(s1.charCodeAt(k)); k++) {
                    val = val * 10 + (s1.charCodeAt(k) - 48);
                    if (dfs(k + 1, j, diff + val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff < 0) {
                return dfs(i + 1, j, diff + 1);
            }
        }

        if (diff >= 0 && j < n2) {
            if (isDigit(s2.charCodeAt(j))) {
                let val = 0;
                for (let k = j; k < n2 && isDigit(s2.charCodeAt(k)); k++) {
                    val = val * 10 + (s2.charCodeAt(k) - 48);
                    if (dfs(i, k + 1, diff - val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff > 0) {
                return dfs(i, j + 1, diff - 1);
            }
        }

        return false;
    }

    return dfs(0, 0, 0);
};
```

---

### TypeScript

```typescript
function possiblyEquals(s1: string, s2: string): boolean {
    const n1 = s1.length;
    const n2 = s2.length;
    const WIDTH = 2000;
    const OFFSET = 1000;
    const strideI = (n2 + 1) * WIDTH;
    const visited = new Uint8Array((n1 + 1) * strideI);

    const isDigit = (code: number): boolean => code >= 48 && code <= 57;

    function dfs(i: number, j: number, diff: number): boolean {
        if (i === n1 && j === n2) {
            return diff === 0;
        }
        const state = i * strideI + j * WIDTH + (diff + OFFSET);
        if (visited[state]) {
            return false;
        }
        visited[state] = 1;

        if (diff === 0 && i < n1 && j < n2 && !isDigit(s1.charCodeAt(i)) && !isDigit(s2.charCodeAt(j))) {
            return s1.charCodeAt(i) === s2.charCodeAt(j) && dfs(i + 1, j + 1, 0);
        }

        if (diff <= 0 && i < n1) {
            if (isDigit(s1.charCodeAt(i))) {
                let val = 0;
                for (let k = i; k < n1 && isDigit(s1.charCodeAt(k)); k++) {
                    val = val * 10 + (s1.charCodeAt(k) - 48);
                    if (dfs(k + 1, j, diff + val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff < 0) {
                return dfs(i + 1, j, diff + 1);
            }
        }

        if (diff >= 0 && j < n2) {
            if (isDigit(s2.charCodeAt(j))) {
                let val = 0;
                for (let k = j; k < n2 && isDigit(s2.charCodeAt(k)); k++) {
                    val = val * 10 + (s2.charCodeAt(k) - 48);
                    if (dfs(i, k + 1, diff - val)) {
                        return true;
                    }
                }
                return false;
            } else if (diff > 0) {
                return dfs(i, j + 1, diff - 1);
            }
        }

        return false;
    }

    return dfs(0, 0, 0);
}
```

---

## 9. Complexity Breakdown

Let $N_1 = |s_1| \le 40$, $N_2 = |s_2| \le 40$, and $D = 1999$ ($[-999, 999]$).

| Approach | Time Complexity | Space Complexity | Passes Constraints? |
| :--- | :--- | :--- | :---: |
| **Naive Full Expansion** | $\mathcal{O}(4^{N/3} \cdot 1000)$ | Exponential | No (TLE & MLE) |
| **Unmemoized `diff` Backtracking** | $\mathcal{O}(4^{N/3})$ | $\mathcal{O}(N_1 + N_2)$ | No (TLE) |
| **3D Memoized DP `(i, j, diff)` (Pro)** | **$\mathcal{O}(N_1 \cdot N_2 \cdot D)$** *(worst case)* | **$\mathcal{O}(N_1 \cdot N_2 \cdot D)$** *(~3.3 MB flat, sparse in Python)* | **Yes (~5 ms at len 40)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Trap / Bug | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **One string exhausted with `diff != 0`** | Returning `false` as soon as `i == n1` even while `diff > 0` (`s2` still needs to consume remaining wildcards). | Only checks base case when **both** `i == n1 && j == n2`; lets `j < n2` continue while `diff > 0`. |
| **Wildcard runs meeting wildcard runs (`"112s"` vs `"g841"`)** | Expanding digits only when `diff == 0` misses digit+letter or digit+digit overlap. | `diff <= 0` expands `s1` digits and `diff >= 0` expands `s2` digits independently! |
| **Out-of-bounds negative `diff` index** | Indexing `visited[i][j][diff]` directly crashes when `diff < 0`. | Shifts every `diff` by **`+1000`** (`OFFSET = 1000`), keeping `[1 .. 1999]` strictly non-negative. |
| **Two-sided expansion loop at `diff == 0`** | Expanding `s1` digit AND `s2` digit recursively in arbitrary order adds extra branching. | If `diff <= 0` expands a digit at `s1[i]` and returns `false` across all splits, `return false` immediately skips redundant symmetric branching! |

---

## 11. Testing Matrix

| Case # | `s1` | `s2` | Expected Output | What It Tests |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `"internationalization"` | `"i18n"` | `true` | Standard multi-digit match |
| 2 | `"l123e"` | `"44"` | `true` | Splitting consecutive digits across both strings |
| 3 | `"a5b"` | `"c5b"` | `false` | First-character mismatch |
| 4 | `"112s"` | `"g841"` | `true` | Overlapping numeric blocks (`11+2+1 = 1+8+4+1 = 14`) |
| 5 | `"ab"` | `"a2"` | `false` | Length mismatch (`2 != 3`) |
| 6 | `"999"` | `"999"` | `true` | Maximum 3-digit numeric jump (`diff = ±999`) |

---

## 12. Key Takeaways

1. **Track *balance* (`diff`), not expanded characters:** Replacing exponential `'?'` strings with a single signed length offset turns an unsolvable string-matching search into a bounded 3D DP!
2. **Always advance the trailing side (`diff <= 0` $\to$ `s1`, `diff >= 0` $\to$ `s2`):** This single greedy invariant guarantees `|diff| <= 999` forever, capping DP table width to `2000` regardless of string length.
3. **Memoize dead states cleanly:** Since any valid match immediately bubbles `true` back to `(0, 0, 0)`, a single boolean `visited` flag prevents revisiting dead subproblems with minimum memory!
