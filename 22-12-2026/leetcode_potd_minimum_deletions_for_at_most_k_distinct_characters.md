# Minimum Deletions for At Most K Distinct Characters (LeetCode 3545)

> **Date:** 22-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Minimum Deletions for At Most K Distinct Characters](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/description/?envType=daily-question&envId=2026-12-22)  
> **Topics:** `Hash Table` · `String` · `Greedy` · `Sorting` · `Counting`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(1)$ Space *($\Sigma = 26$ fixed lowercase alphabet)*

---

## 1. Problem Statement

You are given a string `s` consisting of lowercase English letters and an integer `k`.

You may delete any subset of characters from `s` (possibly zero) so that the resulting string contains **at most `k` distinct characters**.

Return the **minimum number of deletions** required.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (All Frequencies Tied)
- **Input:** `s = "abc"`, `k = 2`
- **Output:** `1`
- **Visual:**
  ```text
  Frequencies:  'a': 1,  'b': 1,  'c': 1   (3 distinct > k = 2)
  Need to eliminate 3 - 2 = 1 distinct character.
  Delete all 'a' (1 deletion) -> "bc" (2 distinct <= 2).
  ```

---

### Example 2 (Already Within Limit)
- **Input:** `s = "aabb"`, `k = 2`
- **Output:** `0`
- **Visual:**
  ```text
  Frequencies:  'a': 2,  'b': 2   (2 distinct <= k = 2)
  0 deletions needed!
  ```

---

### Example 3 (Greedy Keeps Highest Frequencies)
- **Input:** `s = "yyyzz"`, `k = 1`
- **Output:** `2`
- **Visual:**
  ```text
  Frequencies:  'z': 2,  'y': 3   (2 distinct > k = 1)
  Sorted:       [ 2 ('z')  |  3 ('y') ]
                 ── drop ──   ─ keep ─
  Delete the smallest-frequency bucket ('z', cost 2) -> "yyy" (1 distinct).
  ```

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| String Length ($N$) | $1 \le |s| \le 16$ | Brute force ($2^N$) passes here, yet Greedy + `freq[26]` scales effortlessly to $N = 10^6$! |
| Distinct Limit ($k$) | $1 \le k \le 16$ | Note: in general interviews where $k$ can reach $\ge 26$, guard `26 - k` with `max(0, 26 - k)`! |
| Character Set | Lowercase English `'a'..'z'` | Fixed alphabet size $\Sigma = 26$ $\implies$ `freq[26]` uses constant $\mathcal{O}(1)$ space. |

---

## 4. Visual Architecture: Greedy Elimination by Frequency

Think **all-or-nothing per character**:
- Deleting *part* of a character's occurrences (e.g., 1 out of 2 `'z'`s) reduces its frequency from `2 -> 1`, which **still leaves `'z'` as a distinct character**! So partial deletions never help reduce the distinct count.
- Therefore, for any character we decide to remove, we must delete **all** `freq[ch]` copies of it.
- To preserve **at most `k`** distinct characters at minimum deletion cost, we should **keep the `k` most frequent letters** and **delete all copies of the remaining `26 - k` letters**!

```text
  26-element frequency array sorted ascending:

    [ 0, 0, ..., 0,  f_small_1, f_small_2, ...,  |  top k largest frequencies ]
     └─────────── sum these (26 - k) entries ───┘   └──── KEEP (at most k) ────┘
                    = minimum deletions!
```

*(Absent characters have frequency `0`, so summing them adds `0` automatically — no need to count `distinct` separately!)*

---

## 5. Flowchart of Optimal $\mathcal{O}(N)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: minDeletion(s, k)"]) --> KChk{"k >= 26?"}
    KChk -- "Yes" --> RetZero(["Return 0"])
    KChk -- "No" --> Count["Count freq[c - 'a']++ for each char c in s<br/>(fixed array of size 26)"]
    Count --> Sort["Sort freq[0..25] in ascending order"]
    Sort --> Sum["Sum freq[0 .. 26 - k - 1] into deletions"]
    Sum --> Ret(["Return deletions"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetZero fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **`s = "aaabbcdd"`, `k = 2`**:

1. **Frequency Count:** `'a': 3`, `'b': 2`, `'c': 1`, `'d': 2` (all other 22 letters = `0`).
2. **Sorted `freq[0..25]`:**

| Slice of Sorted `freq[0..25]` | Values | Action (`26 - k = 24` smallest vs `2` largest) | Cost Added |
| :--- | :--- | :--- | :-: |
| `freq[0 .. 21]` | Twenty-two `0`s | Deleted (cost `0` each) | `0` |
| `freq[22]` | `1` (`'c'`) | Deleted | `+1` |
| `freq[23]` | `2` (`'b'` or `'d'`) | Deleted | `+2` |
| `freq[24 .. 25]` | `2, 3` (`'d', 'a'`) | **Kept** (2 distinct characters $\le k$) | — |

Total Minimum Deletions = `1 + 2 =` **`3`** (leaving `"aaadd"` or `"aaabb"`).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Enumerate All $2^N$ Subsequences ($\mathcal{O}(N \cdot 2^N)$ Time — Exponential)
- **Concept:** Generate every bitmask `0 .. (1 << N) - 1` of kept indices. If the distinct character count of kept letters is $\le k$, update `minDeletions = min(minDeletions, N - keptCount)`.
- **Why it fails beyond $N = 20$:** Exponential $2^N$ blowup (**TLE**).
- **Pseudocode:**
```text
function minDeletion_Naive(s, k):
    n = length(s)
    best = n
    for mask from 0 to (1 << n) - 1:
        distinct = empty set
        kept = 0
        for i from 0 to n - 1:
            if (mask >> i) & 1:
                distinct.add(s[i])
                kept += 1
        if size(distinct) <= k:
            best = min(best, n - kept)
    return best
```

---

### Method 2: Better — Hash Map + Sort Non-Zero Counts ($\mathcal{O}(N + U \log U)$ Time, $\mathcal{O}(U)$ Space)
- **Concept:** Count frequencies in a hash map (`U` distinct keys), extract its values, sort ascending, and if `U > k`, sum the first `U - k` smallest counts.
- **Limitation:** Hash map boxing/lookup is slower than a flat `int[26]` array for lowercase letters.
- **Pseudocode:**
```text
function minDeletion_Better(s, k):
    counts = values of Counter(s)
    if len(counts) <= k: return 0
    sort(counts)
    return sum(counts[0 .. len(counts) - k - 1])
```

---

### Method 3: Gold-Standard Pro — Fixed `freq[26]` Array + Sort ($\mathcal{O}(N)$ Time, $\mathcal{O}(1)$ Space)
- **The Key Optimization:** Because `s` contains only `'a'..'z'`, use a stack/primitive array `freq[26]`, sort `26` integers ($\mathcal{O}(26 \log 26) = \mathcal{O}(1)$), and sum `freq[0 .. max(0, 26 - k) - 1]`.
- **Pseudocode:**
```text
function minDeletion_Pro(s, k):
    if k >= 26: return 0
    freq = array of 26 zeros
    for ch in s:
        freq[ch - 'a'] += 1
    sort(freq)
    deletions = 0
    for i from 0 to (26 - k) - 1:
        deletions += freq[i]
    return deletions
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.Arrays;

class Solution {
    public int minDeletion(String s, int k) {
        if (k >= 26) {
            return 0;
        }

        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
        }

        Arrays.sort(freq);

        // Sum the (26 - k) smallest frequencies; keep the top k largest
        int deletions = 0;
        for (int i = 0; i < 26 - k; i++) {
            deletions += freq[i];
        }
        return deletions;
    }
}
```

---

### Python 3

```python
class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        if k >= 26:
            return 0

        freq = [0] * 26
        for ch in s:
            freq[ord(ch) - 97] += 1

        freq.sort()
        # Keep the top k largest frequencies; delete the (26 - k) smallest buckets
        return sum(freq[: 26 - k])
```

---

### C

```c
#include <stdlib.h>

static int cmpInt(const void* a, const void* b) {
    return (*(const int*)a) - (*(const int*)b);
}

int minDeletion(char* s, int k) {
    if (k >= 26) {
        return 0;
    }

    int freq[26] = {0};
    for (int i = 0; s[i] != '\0'; i++) {
        freq[s[i] - 'a']++;
    }

    qsort(freq, 26, sizeof(int), cmpInt);

    int deletions = 0;
    for (int i = 0; i < 26 - k; i++) {
        deletions += freq[i];
    }
    return deletions;
}
```

---

### C++

```cpp
#include <algorithm>
#include <array>
#include <numeric>
#include <string>
using namespace std;

class Solution {
  public:
    int minDeletion(string s, int k) {
        if (k >= 26) {
            return 0;
        }

        array<int, 26> freq{};
        for (char ch : s) {
            freq[ch - 'a']++;
        }

        sort(freq.begin(), freq.end());
        // Sum the smallest (26 - k) character counts
        return accumulate(freq.begin(), freq.begin() + (26 - k), 0);
    }
};
```

---

### C#

```csharp
using System;

public class Solution {
    public int MinDeletion(string s, int k) {
        if (k >= 26) {
            return 0;
        }

        int[] freq = new int[26];
        for (int i = 0; i < s.Length; i++) {
            freq[s[i] - 'a']++;
        }

        Array.Sort(freq);

        int deletions = 0;
        for (int i = 0; i < 26 - k; i++) {
            deletions += freq[i];
        }
        return deletions;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string} s
 * @param {number} k
 * @return {number}
 */
var minDeletion = function(s, k) {
    if (k >= 26) {
        return 0;
    }

    const freq = new Int32Array(26);
    for (let i = 0; i < s.length; i++) {
        freq[s.charCodeAt(i) - 97]++;
    }

    // TypedArray.prototype.sort() sorts numerically by default!
    freq.sort();

    let deletions = 0;
    for (let i = 0; i < 26 - k; i++) {
        deletions += freq[i];
    }
    return deletions;
};
```

---

### TypeScript

```typescript
function minDeletion(s: string, k: number): number {
    if (k >= 26) {
        return 0;
    }

    const freq = new Int32Array(26);
    for (let i = 0; i < s.length; i++) {
        freq[s.charCodeAt(i) - 97]++;
    }

    freq.sort();

    let deletions = 0;
    for (let i = 0; i < 26 - k; i++) {
        deletions += freq[i];
    }
    return deletions;
}
```

---

## 9. Complexity Breakdown

Let $N = |s|$ and $\Sigma = 26$.

| Approach | Time Complexity | Auxiliary Space | Scales to $N = 10^6$? |
| :--- | :--- | :--- | :---: |
| **Naive $2^N$ Subsequence Enum** | $\mathcal{O}(N \cdot 2^N)$ | $\mathcal{O}(\Sigma)$ | No |
| **Hash Map + Sort Values** | $\mathcal{O}(N + \Sigma \log \Sigma)$ | $\mathcal{O}(\Sigma)$ | Yes |
| **Fixed `freq[26]` + Sort (Pro)** | **$\mathcal{O}(N)$** *(since $\Sigma = 26$ is constant)* | **$\mathcal{O}(1)$** | **Yes (~0.6 ms at $N = 10^5$)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Trap / Bug | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`k >= 26` in extended constraints** | Python `freq[:26 - k]` produces negative slice when `k > 26`; C++ `cnt.end() - k` goes out of bounds! | Early guard `if (k >= 26) return 0;` completely eliminates invalid negative limits. |
| **JS `Array.sort()` vs `Int32Array.sort()`** | `new Array(26).sort()` sorts `[10, 2]` lexicographically as `[10, 2]`! | Uses `Int32Array(26)`, whose `.sort()` always sorts numerically in ascending order. |
| **Distinct characters already $\le k$** | Overthinking an explicit early return. | Absent letters have count `0`, so summing the first `26 - k` slots already sums only `0`s (`0`)! |
| **Single character string (`s = "a"`, `k = 1`)** | Off-by-one loop bounds. | `freq[25] = 1`, `freq[0..24] = 0` $\implies$ returns `0`. |

---

## 11. Testing Matrix

| Case # | `s` | `k` | Expected Output | What It Tests |
| :---: | :--- | :---: | :---: | :--- |
| 1 | `"abc"` | `2` | `1` | Equal frequencies above `k` |
| 2 | `"aabb"` | `2` | `0` | Distinct count equals `k` |
| 3 | `"yyyzz"` | `1` | `2` | Greedy picks smaller frequency bucket |
| 4 | `"aaabbcdd"` | `2` | `3` | Multiple dropped frequency buckets (`1 + 2`) |
| 5 | `"z"` | `1` | `0` | Minimum length `1` |
| 6 | `"abcdefghijklmnop"` | `1` | `15` | Maximum distinct characters under $N \le 16$ |

---

## 12. Key Takeaways

1. **Delete whole character classes, never partial counts:** Keeping even 1 occurrence still consumes 1 distinct-character slot, so dropping the smallest frequency buckets is always optimal.
2. **Pad with zeros to avoid counting `distinct` separately:** Sorting all 26 slots and summing `0 .. (26 - k - 1)` automatically evaluates to `0` whenever fewer than `k` distinct characters exist.
3. **Know `Int32Array.sort()` vs `Array.sort()` in JS/TS:** Typed arrays sort numerically by default, avoiding the classic JS string-sort bug (`"10" < "2"`).
