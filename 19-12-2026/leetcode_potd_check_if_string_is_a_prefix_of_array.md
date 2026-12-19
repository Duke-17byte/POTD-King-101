# Check If String Is a Prefix of Array (LeetCode 1961)

> **Date:** 19-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Check If String Is a Prefix of Array](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/description/?envType=daily-question&envId=2026-12-19)  
> **Topics:** `Array` · `String` · `Two Pointers` · `Simulation`  
> **Optimal Complexity:** $\mathcal{O}(|s|)$ Time · $\mathcal{O}(1)$ Auxiliary Space

---

## 1. Problem Statement

Given a string `s` and an array of strings `words`, determine whether `s` is a **prefix string** of `words`.

A string `s` is a **prefix string** of `words` if `s` can be formed by concatenating the **first $k$ strings** in `words` for some positive integer $k$ ($1 \le k \le \text{words.length}$).

Return `true` if `s` is a prefix string of `words`, or `false` otherwise.

> [!IMPORTANT]
> **Whole-Word Boundary Requirement:**  
> `s` must align **exactly** with the end of some `words[k - 1]`.  
> Being a character prefix of `words[0] + words[1] + ...` is **NOT enough** — for example, `s = "a"` with `words = ["aa", "b"]` is **`false`** because `"a"` cuts off in the middle of `"aa"` rather than matching a whole prefix of `words`!

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Valid Exact Word Boundary Match)
- **Input:** `s = "iloveleetcode"`, `words = ["i", "love", "leetcode", "apples"]`
- **Output:** `true`
- **Visual:**
  ```text
  s:      [ i | l o v e | l e e t c o d e ]   (length = 13)
            ▲     ▲             ▲
  words:  ["i", "love",    "leetcode",     "apples"]
           k=1    k=2          k=3       (stopped early!)
  ```
- **Explanation:** Concatenating the first $k = 3$ words `"i" + "love" + "leetcode"` equals `"iloveleetcode"`. We never even need to inspect `"apples"`.

---

### Example 2 (First Word Mismatch)
- **Input:** `s = "iloveleetcode"`, `words = ["apples", "i", "love", "leetcode"]`
- **Output:** `false`
- **Visual:**
  ```text
  s:      [ i l o v e ... ]
            ✕
  words:  ["apples", "i", "love", "leetcode"]
  ```
- **Explanation:** Prefix strings must start at `words[0]`. `'i' != 'a'` on the very first character, so we fail immediately in $\mathcal{O}(1)$!

---

### Example 3 (The Classic Partial-Word Trap)
- **Input:** `s = "a"`, `words = ["aa", "aaaa", "banana"]`
- **Output:** `false`
- **Visual:**
  ```text
  s:      [ a ]                 (length = 1)
  words:  ["a a", "aaaa", ...]  (words[0] has length = 2 > remaining length 1!)
  ```
- **Explanation:** Even though `words[0]` starts with `"a"`, taking `words[0]` gives `"aa"` which overshoots `s`. Since no $k \ge 1$ produces `"a"`, the answer is **`false`**.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array Length (`words.length`) | $1 \le \text{words.length} \le 100$ | Small constraints allow string concatenation, yet **Two Pointers** achieves zero extra heap allocation! |
| Word Length (`words[i].length`) | $1 \le \text{words}[i].\text{length} \le 20$ | Every word is non-empty (`words[i].length >= 1`), so `idx` strictly increases after each word. |
| Target Length (`s.length`) | $1 \le |s| \le 1000$ | At most $|s|$ character comparisons occur before either matching `s` or failing early! |
| Character Set | Lowercase English letters (`'a'..'z'`) | Direct ASCII/character comparison with no case-folding or Unicode surrogate pairs needed. |

---

## 4. Visual Architecture: Zero-Allocation Two-Pointer Streaming

Instead of building a growing temporary string `acc += word` ($\mathcal{O}(|s|)$ extra memory, repeated string reallocations in naive languages), stream a single cursor **`idx`** directly along `s`:

```text
  Pointer idx tracks how many characters of s are already matched:

  s:        [ w0 chars | w1 chars | w2 chars | ... ]
             ▲          ▲          ▲
             idx=0      idx=|w0|   idx=|w0|+|w1|   ...   idx == |s|  --> TRUE!

  At each word w in words:
    1. Length Overshoot Guard:
         If idx + len(w) > len(s)  -->  s would end INSIDE w!  Return FALSE.
    2. Character Verification:
         Compare w[0..len(w)-1] against s[idx..idx+len(w)-1].
         On first mismatch         -->  Return FALSE immediately.
    3. Exact Boundary Check:
         Advance idx += len(w).
         If idx == len(s)          -->  Exact prefix of k words! Return TRUE.

  After loop:
    If idx < len(s) even after using every word --> Return FALSE.
```

### Why This Beats String Concatenation
1. **$\mathcal{O}(1)$ Auxiliary Space:** Never allocates a `StringBuilder`, concatenated copy, or slice!
2. **Instant Fail-Fast:** Stops at the very first mismatched character or length overshoot (`idx + len(w) > len(s)`), instead of building strings until `len(acc) > len(s)`.
3. **Instant Early Exit:** As soon as `idx == len(s)` at the end of a word, returns `true` without scanning remaining elements of `words`.

---

## 5. Flowchart of Optimal $\mathcal{O}(|s|)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: isPrefixString(s, words)"]) --> Init["idx = 0, sLen = len(s), i = 0"]
    Init --> WordLoop{"i < len(words)?"}
    WordLoop -- "No (words exhausted)" --> RetFalse(["Return false"])
    WordLoop -- "Yes" --> LenChk{"idx + len(words[i]) > sLen?"}
    LenChk -- "Yes (overshoots s)" --> RetFalse
    LenChk -- "No" --> MatchChars["Compare words[i][j] with s[idx + j]<br/>for j = 0 .. len(words[i]) - 1"]
    MatchChars --> Mismatch{"Any mismatch?"}
    Mismatch -- "Yes" --> RetFalse
    Mismatch -- "No" --> Adv["idx = idx + len(words[i])"]
    Adv --> DoneChk{"idx == sLen?"}
    DoneChk -- "Yes (exact boundary!)" --> RetTrue(["Return true"])
    DoneChk -- "No" --> NextWord["i = i + 1"]
    NextWord --> WordLoop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetTrue fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetFalse fill:#D32F2F,stroke:#B71C1C,color:#fff
    style LenChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 1**: `s = "iloveleetcode"` (`sLen = 13`), `words = ["i", "love", "leetcode", "apples"]`:

| Step `i` | `word = words[i]` | `idx` Before | `idx + len(word) <= 13`? | Substring Compared in `s` | Match? | `idx` After | Action |
| :-: | :--- | :-: | :---: | :--- | :---: | :-: | :--- |
| `0` | `"i"` (`len=1`) | `0` | `0 + 1 = 1 <= 13` (Yes) | `s[0..0] = "i"` | Yes | `1` | `1 != 13`, continue |
| `1` | `"love"` (`len=4`) | `1` | `1 + 4 = 5 <= 13` (Yes) | `s[1..4] = "love"` | Yes | `5` | `5 != 13`, continue |
| `2` | `"leetcode"` (`len=8`) | `5` | `5 + 8 = 13 <= 13` (Yes) | `s[5..12] = "leetcode"` | Yes | `13` | **`idx == 13` $\implies$ Return `true`!** |
| `3` | `"apples"` | — | — | *(Skipped!)* | — | — | Early exit saved time |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Concatenate All Prefixes $k = 1 \dots m$ ($\mathcal{O}(m \cdot L_{\text{total}})$ Time, $\mathcal{O}(L_{\text{total}})$ Space)
- **Concept:** For every $k$ from $1$ to `words.length`, build a brand-new string by joining `words[0..k-1]` from scratch and compare it against `s`.
- **Why it is wasteful:** Re-concatenates `words[0]` up to $m$ times and keeps building strings even after the prefix is already longer than `s` or mismatched at index `0`.
- **Pseudocode:**
```text
function isPrefixString_Naive(s, words):
    for k from 1 to length(words):
        built = ""
        for j from 0 to k - 1:
            built = built + words[j]
        if built == s:
            return true
    return false
```

---

### Method 2: Better — Running String Buffer With Early Length Break ($\mathcal{O}(|s|)$ Time, $\mathcal{O}(|s|)$ Space)
- **Concept:** Maintain one growing buffer `acc`, appending each `word` in order. Return `true` if `acc == s`, or `false` as soon as `length(acc) > length(s)`.
- **Limitation:** Still allocates $\mathcal{O}(|s|)$ heap memory for `acc` and runs full string equality `acc == s` after every word (or `acc.length == s.length` before comparing).
- **Pseudocode:**
```text
function isPrefixString_Better(s, words):
    acc = empty buffer
    for word in words:
        acc.append(word)
        if length(acc) > length(s):
            return false
        if length(acc) == length(s):
            return acc.toString() == s
    return false
```

---

### Method 3: Gold-Standard Pro — Two-Pointer In-Place Streaming ($\mathcal{O}(|s|)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Maintain only a single integer pointer `idx` into `s`. Check `idx + len(word) <= len(s)`, match characters directly in-place, advance `idx`, and return `true` the instant `idx == len(s)`.
- **Pseudocode:**
```text
function isPrefixString_Pro(s, words):
    idx = 0
    sLen = length(s)

    for word in words:
        wLen = length(word)
        if idx + wLen > sLen:
            return false            // Consuming word would overshoot s

        for j from 0 to wLen - 1:
            if s[idx + j] != word[j]:
                return false        // Character mismatch

        idx = idx + wLen
        if idx == sLen:
            return true             // Matched s exactly at a word boundary

    return false
```

---

## 8. Multi-Language Implementations

### Java

```java
class Solution {
    public boolean isPrefixString(String s, String[] words) {
        int idx = 0;
        int sLen = s.length();

        for (String word : words) {
            int wLen = word.length();
            // Whole word must fit within the remaining unmatched suffix of s
            if (idx + wLen > sLen) {
                return false;
            }

            // Match characters directly without allocating a StringBuilder
            for (int j = 0; j < wLen; j++) {
                if (s.charAt(idx + j) != word.charAt(j)) {
                    return false;
                }
            }

            idx += wLen;
            if (idx == sLen) {
                return true;
            }
        }

        return false;
    }
}
```

---

### Python 3

```python
from typing import List


class Solution:
    def isPrefixString(self, s: str, words: List[str]) -> bool:
        idx = 0
        s_len = len(s)

        for word in words:
            w_len = len(word)
            # Reject if this word extends past the end of s (no partial-word prefixes)
            if idx + w_len > s_len or not s.startswith(word, idx):
                return False

            idx += w_len
            if idx == s_len:
                return True

        return False
```

---

### C

```c
#include <stdbool.h>

bool isPrefixString(char* s, char** words, int wordsSize) {
    int idx = 0;

    for (int i = 0; i < wordsSize; i++) {
        char* w = words[i];
        // Walk w until '\0'; if s ends early ('\0'), s[idx] != *w fails automatically
        while (*w != '\0') {
            if (s[idx] != *w) {
                return false;
            }
            idx++;
            w++;
        }

        // Exact match if s also reached '\0' right at the end of words[i]
        if (s[idx] == '\0') {
            return true;
        }
    }

    return false;
}
```

---

### C++

```cpp
#include <string>
#include <vector>
using namespace std;

class Solution {
  public:
    bool isPrefixString(string s, vector<string>& words) {
        size_t idx = 0;
        const size_t sLen = s.size();

        for (const string& word : words) {
            const size_t wLen = word.size();
            // Entire word must fit cleanly inside remaining characters of s
            if (idx + wLen > sLen) {
                return false;
            }

            for (size_t j = 0; j < wLen; j++) {
                if (s[idx + j] != word[j]) {
                    return false;
                }
            }

            idx += wLen;
            if (idx == sLen) {
                return true;
            }
        }

        return false;
    }
};
```

---

### C#

```csharp
public class Solution {
    public bool IsPrefixString(string s, string[] words) {
        int idx = 0;
        int sLen = s.Length;

        foreach (string word in words) {
            int wLen = word.Length;
            // Word cannot extend beyond the end of s
            if (idx + wLen > sLen) {
                return false;
            }

            for (int j = 0; j < wLen; j++) {
                if (s[idx + j] != word[j]) {
                    return false;
                }
            }

            idx += wLen;
            if (idx == sLen) {
                return true;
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
 * @param {string} s
 * @param {string[]} words
 * @return {boolean}
 */
var isPrefixString = function(s, words) {
    let idx = 0;
    const sLen = s.length;

    for (let i = 0; i < words.length; i++) {
        const word = words[i];
        const wLen = word.length;

        // Whole word must fit without overshooting s
        if (idx + wLen > sLen) {
            return false;
        }

        for (let j = 0; j < wLen; j++) {
            if (s[idx + j] !== word[j]) {
                return false;
            }
        }

        idx += wLen;
        if (idx === sLen) {
            return true;
        }
    }

    return false;
};
```

---

### TypeScript

```typescript
function isPrefixString(s: string, words: string[]): boolean {
    let idx = 0;
    const sLen = s.length;

    for (let i = 0; i < words.length; i++) {
        const word = words[i];
        const wLen = word.length;

        // Reject if concatenating word would overshoot s
        if (idx + wLen > sLen) {
            return false;
        }

        for (let j = 0; j < wLen; j++) {
            if (s[idx + j] !== word[j]) {
                return false;
            }
        }

        idx += wLen;
        if (idx === sLen) {
            return true;
        }
    }

    return false;
}
```

---

## 9. Complexity Breakdown

Let $N = |s|$ and $M = \text{words.length}$.

| Approach | Time Complexity | Auxiliary Space | Allocates Strings? |
| :--- | :--- | :--- | :---: |
| **Naive Prefix Rebuild (`1..M`)** | $\mathcal{O}\!\left(M \cdot \sum |w_i|\right)$ | $\mathcal{O}\!\left(\sum |w_i|\right)$ | Yes (repeatedly) |
| **Better Running Buffer** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | Yes (`StringBuilder` / buffer) |
| **Two-Pointer Streaming (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(1)$** | **No (zero allocations)** |

*Note on time complexity:* Every iteration of the inner character loop either increments `idx` (at most $N$ times total) or terminates immediately with `return false`. Thus total character comparisons are strictly $\le |s| + 1 = \mathcal{O}(|s|)$ — independent of how many extra unused elements follow in `words`!

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Trap / Bug | How Our Solution Handles It |
| :--- | :--- | :--- |
| **Partial word match (`s = "a"`, `words = ["aa"]`)** | `concat(words).startsWith(s)` falsely returns `true`. | `idx + wLen > sLen` (`0 + 2 > 1`) rejects immediately (`false`). |
| **Target longer than all words (`s = "cccccc"`, `words = ["c", "cc"]`)** | Assuming exhausting `words` means `true` if no mismatch occurred. | Loop ends with `idx = 3 < 6`, falls through to `return false`. |
| **Single-word exact match (`s = "z"`, `words = ["z"]`)** | Off-by-one loop boundary. | `idx` advances to `1 == sLen`, returns `true` cleanly. |
| **Mismatch inside a later word (`s = "abcd"`, `words = ["ab", "ce"]`)** | Only checking `words[0]` or only checking total length. | `"ab"` advances `idx = 2`; `"ce"` fails at `j = 1` (`'d' != 'e'`). |
| **Trailing unused words (`s = "ab"`, `words = ["a", "b", "c"]`)** | Continuing past `idx == sLen` and failing on `"c"`. | Returns `true` immediately when `idx === sLen` after `"b"`. |

---

## 11. Testing Matrix

| Case # | `s` | `words` | Expected Output | What It Tests |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `"iloveleetcode"` | `["i", "love", "leetcode", "apples"]` | `true` | Exact multi-word boundary + early exit |
| 2 | `"iloveleetcode"` | `["apples", "i", "love", "leetcode"]` | `false` | First-word mismatch |
| 3 | `"a"` | `["aa", "aaaa", "banana"]` | `false` | Partial-word overshoot trap |
| 4 | `"cccccc"` | `["c", "cc"]` | `false` | All `words` match prefix but are shorter than `s` |
| 5 | `"z"` | `["z"]` | `true` | Minimum constraints ($|s|=1, m=1$) |
| 6 | `"abcd"` | `["ab", "ce"]` | `false` | Later-word character mismatch |

---

## 12. Key Takeaways

1. **Read boundary definitions carefully:** A "prefix string of `words`" requires matching a **whole number $k$ of words**, never slicing mid-word.
2. **Replace string concatenation with an index cursor whenever possible:** Streaming `idx` across `words` drops auxiliary space from $\mathcal{O}(|s|)$ down to **$\mathcal{O}(1)$** with zero heap allocations.
3. **Fail fast on both overshoot (`idx + wLen > sLen`) and mismatch (`s[idx + j] != word[j]`):** Worst-case runtime is strictly bounded by $\mathcal{O}(|s|)$ regardless of how large `words` is after the prefix!
