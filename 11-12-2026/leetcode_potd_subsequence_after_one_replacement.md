# LeetCode Problem of the Day: Subsequence After One Replacement

- **Problem Link:** [LeetCode 3983 - Subsequence After One Replacement](https://leetcode.com/problems/subsequence-after-one-replacement/description/?envType=daily-question&envId=2026-12-11)
- **Difficulty:** Medium
- **Topic Tags:** String, Two Pointers, Dynamic Programming, Greedy, Finite State Machine
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Meta, Adobe)

---

## 1. Problem Statement

You are given two lowercase English strings `s` and `t` of lengths $n$ and $m$ ($1 \le n, m \le 10^5$).

You may choose **at most one index** in `s` and replace that character with **any** lowercase English letter (`'a'` to `'z'`).

Return `true` if `s` can become a **subsequence** of `t` after at most one replacement, or `false` otherwise.

*(A subsequence is formed by deleting zero or more characters from `t` without changing the relative order of the remaining characters.)*

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `s = "cat"`, `t = "chat"`
- **Output:** `true`
- **Visual Trace:**
```text
t:     c   h   a   t
       │   │       │
s:     c   a*      t     (Replace s[1] = 'a' -> 'h' to match t[1]!)
```
- **Explanation:** Replacing `s[1]` (`'a' -> 'h'`) turns `s` into `"cht"`, which appears as subsequence `t[0], t[1], t[3]` in `"chat"`. Output = **`true`**.

---

### Example 2
- **Input:** `s = "plane"`, `t = "apple"`
- **Output:** `false`
- **Explanation:** `s` and `t` both have length $5$, so `s` would need to match `t` index-by-index (`'p'!='a'`, `'a'!='p'`, `'n'!='l'`). One replacement can only fix a single mismatch, whereas multiple mismatches exist $\implies$ **`false`**.

---

## 3. Constraints & Scale Analysis

- $1 \le s.\text{length}, t.\text{length} \le 10^5$
- `s` and `t` consist solely of lowercase English letters (`'a'`–`'z'`).

### Scale Implications
1. **Why Brute Force Fails:** Trying all $26 \times n$ single-character edits on `s` and checking `isSubsequence(s', t)` takes $\mathcal{O}(26 \cdot n \cdot m)$ (or $\mathcal{O}(n \cdot m)$ even with wildcard matching), which hits $10^{10}$ operations (**TLE**).
2. **Prefix + Suffix DP ($\mathcal{O}(m + n)$ Time, $\mathcal{O}(n)$ Space):** Precompute longest prefix `pref[i]` and suffix `suff[i]` matched in `t`, then test splitting around one wildcard replacement index `k`.
3. **Two-State Greedy DP ($\mathcal{O}(m)$ Time, $\mathcal{O}(1)$ Space) — Optimal:** Track just **two integers** `(a, b)` in a single left-to-right pass over `t` with **zero extra arrays** and immediate early exit!

---

## 4. Key Insights: Two-State Greedy DP (`0` vs. `<= 1` Replacement)

As we scan `ch = t[i]` left-to-right across `t`, maintain:
- **`a`**: maximum prefix length of `s` matched using `t[0..i]` with **0 replacements**.
- **`b`**: maximum prefix length of `s` matched using `t[0..i]` with **at most 1 replacement**.

### State Transitions on Each Character `ch = t[i]`
Always compute `nextB` **before** updating `a`, because spending our single replacement *now* transitions from **`old a`**:
1. **Transition for `b` (`nextB`):**
   - **Carry forward / exact match using past replacement:** if `b < n && ch == s[b]`, advance to `b + 1`; otherwise stay at `b`.
   - **Spend replacement right now at `t[i]`:** replace `s[a]` with `ch` (`if a < n`), advancing from `old a` directly to `a + 1`!
   - Take the maximum:
     $$\text{nextB} = \max\Big(b + [b < n \land \text{ch} == s[b]], \;\; [a < n] \cdot (a + 1)\Big)$$
2. **Transition for `a`:**
   - If `a < n && ch == s[a]`, increment `a += 1`.
3. **Early Exit:** If `b >= n`, all $n$ characters of `s` are already matched $\implies$ `return true` immediately!

### Simulation on Example 1 (`s = "cat"`, `t = "chat"`)
| Step `i` | `ch = t[i]` | Previous `(a, b)` | Exact Match on `b` (`s[b]`)? | Spend Replacement (`a + 1`) | New `(a, b)` |
| :---: | :---: | :---: | :--- | :---: | :---: |
| **`0`** | `'c'` | `(0, 0)` | `'c' == s[0]` $\to 1$ | `0 + 1 = 1` | **`(1, 1)`** |
| **`1`** | `'h'` | `(1, 1)` | `'h' != s[1] ('a')` $\to 1$ | **`1 + 1 = 2`** (replace `'a'` $\to$ `'h'`) | **`(1, 2)`** |
| **`2`** | `'a'` | `(1, 2)` | `'a' != s[2] ('t')` $\to 2$ | `1 + 1 = 2` | **`(2, 2)`** (`a` advances to `2`) |
| **`3`** | `'t'` | `(2, 2)` | **`'t' == s[2]` $\to 3$** | `2 + 1 = 3` | **`(2, 3)` $\implies$ `b >= 3` $\implies$ `true`!** |

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: canMakeSubsequence(s, t)"] --> B{"len(s) > len(t)?"}
    B -->|Yes| C["Return false"]
    B -->|No| D["Init a = 0 (0 replacements), b = 0 (<= 1 replacement)"]
    D --> E["Loop each char ch in t"]
    E --> F["nextB = (b < n && ch == s[b]) ? b + 1 : b"]
    F --> G["if (a < n) nextB = max(nextB, a + 1)"]
    G --> H["if (a < n && ch == s[a]) a++"]
    H --> I["b = nextB"]
    I --> J{"b >= n?"}
    J -->|Yes: Early Exit| K["Return true"]
    J -->|No| L{"More chars in t?"}
    L -->|Yes| E
    L -->|No| C
```

---

## 6. Naive to Pro Method Comparison

| Metric | Naive All-Edits Brute Force | Wildcard Split Check | Prefix + Suffix Two-Pointer Split | Two-State Greedy DP `(a, b)` (Pro) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Idea** | Try every index $i$ and char $'a'..'z'$, run `isSubseq` | Test dropping/wild-carding each `s[i]` against `t` | Precompute `pref[i]` & `suff[i]` positions in `t` | Maintain `(a, b)` in one pass over `t` |
| **Time Complexity** | $\mathcal{O}(26 \cdot n \cdot m)$ | $\mathcal{O}(n \cdot m)$ | $\mathcal{O}(n + m)$ | **$\mathcal{O}(m)$** (early exit on `b >= n`!) |
| **Space Complexity** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ | $\mathcal{O}(n)$ (`pref[]`, `suff[]`) | **$\mathcal{O}(1)$** (just 2 integers!) |
| **Verdict ($n, m = 10^5$)** | TLE | TLE | Accepted | **Optimal ($\mathcal{O}(m)$ Time, $\mathcal{O}(1)$ Space)** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Brute Force ($\mathcal{O}(26 \cdot n \cdot m)$ - TLE)
```text
function canMakeSubsequenceNaive(s, t):
    if isSubsequence(s, t): return true
    for idx from 0 to len(s) - 1:
        for ch from 'a' to 'z':
            candidate = s[0..idx-1] + ch + s[idx+1..]
            if isSubsequence(candidate, t): return true
    return false
```

### Method 2: Prefix & Suffix Position Split ($\mathcal{O}(n + m)$ Time, $\mathcal{O}(n)$ Space)
```text
function canMakeSubsequenceSplit(s, t):
    n = len(s), m = len(t)
    pref[i] = earliest index in t matching s[0..i-1] (INF if impossible)
    suff[i] = latest index in t matching s[i..n-1] (-1 if impossible)
    // Valid replacement at s[k] if pref[k] + 1 < suff[k + 1] (room for 1 char between!)
```

### Method 3: Single-Pass Two-State DP `(a, b)` (Optimal - Pro)
```text
function canMakeSubsequence(s, t):
    n = len(s), m = len(t)
    if n > m: return false

    a = 0   // max prefix matched with 0 replacements
    b = 0   // max prefix matched with <= 1 replacement

    for ch in t:
        nextB = b + 1 if (b < n and ch == s[b]) else b
        if a < n:
            nextB = max(nextB, a + 1)
        if a < n and ch == s[a]:
            a += 1
        b = nextB
        if b >= n:
            return true

    return false
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    /**
     * Checks if s can become a subsequence of t after at most one character replacement
     * in O(m) time and O(1) extra space using a two-state greedy DP.
     */
    public boolean canMakeSubsequence(String s, String t) {
        int n = s.length();
        int m = t.length();
        if (n > m) return false;

        int a = 0; // Longest prefix of s matched using 0 replacements
        int b = 0; // Longest prefix of s matched using <= 1 replacement

        for (int i = 0; i < m; i++) {
            char ch = t.charAt(i);

            // Transition b BEFORE mutating a, since spending replacement now starts from old `a`
            int nextB = (b < n && ch == s.charAt(b)) ? b + 1 : b;
            if (a < n && a + 1 > nextB) {
                nextB = a + 1;
            }

            if (a < n && ch == s.charAt(a)) {
                a++;
            }

            b = nextB;
            if (b >= n) return true; // Early exit once full string s is matched
        }

        return false;
    }
}
```

---

### Python3

```python
class Solution:
    def canMakeSubsequence(self, s: str, t: str) -> bool:
        """
        Single-pass O(m) time, O(1) space two-state greedy DP.
        a = max matched prefix with 0 edits; b = max matched prefix with <= 1 edit.
        """
        n, m = len(s), len(t)
        if n > m:
            return False

        a = 0
        b = 0

        for ch in t:
            # Either advance `b` via exact match, or spend our 1 edit at `old a`
            next_b = b + 1 if (b < n and ch == s[b]) else b
            if a < n and a + 1 > next_b:
                next_b = a + 1

            if a < n and ch == s[a]:
                a += 1

            b = next_b
            if b >= n:
                return True

        return False
```

---

### C

```c
#include <stdbool.h>
#include <string.h>

/**
 * O(m) time, O(1) space two-state subsequence matcher allowing <= 1 replacement in s.
 */
bool canMakeSubsequence(char* s, char* t) {
    int n = (int)strlen(s);
    int m = (int)strlen(t);
    if (n > m) return false;

    int a = 0; /* Longest prefix matched with 0 replacements */
    int b = 0; /* Longest prefix matched with <= 1 replacement */

    for (int i = 0; i < m; i++) {
        char ch = t[i];

        int nextB = (b < n && ch == s[b]) ? b + 1 : b;
        if (a < n && a + 1 > nextB) {
            nextB = a + 1;
        }

        if (a < n && ch == s[a]) {
            a++;
        }

        b = nextB;
        if (b >= n) return true;
    }

    return false;
}
```

---

### C++

```cpp
#include <algorithm>
#include <string>
using namespace std;

class Solution {
  public:
    /**
     * Two-state DP in O(m) time and O(1) space without auxiliary prefix/suffix arrays.
     */
    bool canMakeSubsequence(string s, string t) {
        int n = static_cast<int>(s.size());
        int m = static_cast<int>(t.size());
        if (n > m) return false;

        int a = 0; // Max matched prefix with 0 edits
        int b = 0; // Max matched prefix with <= 1 edit

        for (char ch : t) {
            int nextB = (b < n && ch == s[b]) ? b + 1 : b;
            if (a < n) {
                nextB = max(nextB, a + 1);
            }
            if (a < n && ch == s[a]) {
                ++a;
            }
            b = nextB;
            if (b >= n) return true;
        }

        return false;
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public bool CanMakeSubsequence(string s, string t) {
        int n = s.Length;
        int m = t.Length;
        if (n > m) return false;

        int a = 0; // Longest prefix of s matched without replacement
        int b = 0; // Longest prefix of s matched with at most 1 replacement

        for (int i = 0; i < m; i++) {
            char ch = t[i];

            // Compute nextB before updating a so replacing at current position uses old `a`
            int nextB = (b < n && ch == s[b]) ? b + 1 : b;
            if (a < n && a + 1 > nextB) {
                nextB = a + 1;
            }

            if (a < n && ch == s[a]) {
                a++;
            }

            b = nextB;
            if (b >= n) return true;
        }

        return false;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
var canMakeSubsequence = function(s, t) {
    const n = s.length;
    const m = t.length;
    if (n > m) return false;

    let a = 0; // Max matched prefix with 0 edits
    let b = 0; // Max matched prefix with <= 1 edit

    for (let i = 0; i < m; i++) {
        const ch = t[i];

        let nextB = (b < n && ch === s[b]) ? b + 1 : b;
        if (a < n && a + 1 > nextB) {
            nextB = a + 1;
        }

        if (a < n && ch === s[a]) {
            a++;
        }

        b = nextB;
        if (b >= n) return true;
    }

    return false;
};
```

---

### TypeScript

```typescript
function canMakeSubsequence(s: string, t: string): boolean {
    const n: number = s.length;
    const m: number = t.length;
    if (n > m) return false;

    let a = 0; // Max prefix matched with 0 replacements
    let b = 0; // Max prefix matched with <= 1 replacement

    for (let i = 0; i < m; i++) {
        const ch = t[i];

        let nextB = (b < n && ch === s[b]) ? b + 1 : b;
        if (a < n && a + 1 > nextB) {
            nextB = a + 1;
        }

        if (a < n && ch === s[a]) {
            a++;
        }

        b = nextB;
        if (b >= n) return true;
    }

    return false;
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Length Guard:** $\mathcal{O}(1)$ (`n > m -> false`).
- **Single Pass Across `t`:** At most $m$ constant-time transitions (with early exit as soon as `b >= n`) $\implies \mathcal{O}(m)$.

### Space Complexity
- **Two State Integers (`a`, `b`):** $\mathcal{O}(1)$ auxiliary space.

---

## 10. Edge Cases & Defensive Engineering

1. **Already a Subsequence (0 Replacements Needed):**
   - Suppose `s = "ace"`, `t = "abcde"`. Both `a` and `b` advance cleanly to `3` (`return true`).
2. **Length `n > m` (`s = "abcd"`, `t = "abc"`):**
   - Replacement never changes length, so `n > m` immediately returns `false`.
3. **Same-Position Replacement Order (`nextB` Before `a++`):**
   - Updating `a` before computing `a + 1` for `nextB` would falsely allow matching **two** characters of `s` from a single character `t[i]`! Always snapshot or compute `nextB` using the **old** value of `a`.

---

## 11. Testing & Validation Matrix

| Test Case | `s`, `t` | Expected Output | Verification Angle |
| :--- | :--- | :---: | :--- |
| **Example 1** | `"cat"`, `"chat"` | `true` | Middle character replaced (`'a' -> 'h'`) |
| **Example 2** | `"plane"`, `"apple"` | `false` | Multiple mismatches when $n == m$ |
| **Zero Replacements** | `"ace"`, `"abcde"` | `true` | `0 <= 1` replacement allowed |
| **Length `n = 1`** | `"z"`, `"a"` | `true` | Replace single char to match |
| **Exhaustive Proof** | All length $1..4$ strings over `{a,b,c}` | 100% parity with brute-force | Every alignment & replacement tested |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Two-State DP Compresses Prefix+Suffix Arrays to $\mathcal{O}(1)$ Space:** Whenever you need *"match subsequence with at most $k$ mismatches/edits"*, store `dp[0..k]` = longest prefix matched with $\le j$ edits and scan `t` once ($\mathcal{O}(k \cdot m)$ time, $\mathcal{O}(k)$ space)!
- **Guard Update Order (`nextB` From `old a`):** Never let a single character `t[i]` advance `a` AND then use the incremented `a` to jump `b` again in the same step!
- **Early Exit (`if (b >= n) return true`):** Stops immediately once `s` is covered without reading the tail of `t`.
