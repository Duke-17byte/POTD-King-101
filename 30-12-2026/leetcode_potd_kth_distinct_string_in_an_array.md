# Kth Distinct String in an Array (LeetCode 2053)

> **Date:** 30-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Kth Distinct String in an Array](https://leetcode.com/problems/kth-distinct-string-in-an-array/description/?envType=daily-question&envId=2026-12-30)  
> **Topics:** `Array` · `Hash Table` · `String` · `Counting`  
> **Optimal Complexity:** $\mathcal{O}(N \cdot L)$ Time · $\mathcal{O}(N \cdot L)$ Space *(where $L \le 5$ is max string length)*

---

## 1. Problem Statement

A **distinct string** is a string that appears **exactly once** in an array.

Given an array of strings `arr` and an integer `k`, return the **`k`-th distinct string** in `arr` according to the **original left-to-right order**. If there are fewer than `k` distinct strings, return an empty string `""`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`arr = ["d", "b", "c", "b", "c", "a"], k = 2`)
- **Input:** `arr = ["d", "b", "c", "b", "c", "a"]`, `k = 2`
- **Output:** `"a"`
- **Visual Walkthrough:**
  ```text
  Pass 1 (Count):     "d" -> 1,   "b" -> 2,   "c" -> 2,   "a" -> 1

  Pass 2 (Scan left-to-right):
    idx 0: "d" (freq = 1)  -> 1st distinct! (remaining k: 2 -> 1)
    idx 1: "b" (freq = 2)  -> duplicate, skip
    idx 2: "c" (freq = 2)  -> duplicate, skip
    idx 3: "b" (freq = 2)  -> duplicate, skip
    idx 4: "c" (freq = 2)  -> duplicate, skip
    idx 5: "a" (freq = 1)  -> 2nd distinct! (remaining k: 1 -> 0) -> Return "a"!
  ```

---

### Example 2 (`arr = ["aaa", "aa", "a"], k = 1`)
- **Input:** `arr = ["aaa", "aa", "a"]`, `k = 1`
- **Output:** `"aaa"`
- **Explanation:** Every string appears once (`freq = 1`). The `1`-st distinct string in order is `"aaa"`.

---

### Example 3 (`arr = ["a", "b", "a"], k = 3`)
- **Input:** `arr = ["a", "b", "a"]`, `k = 3`
- **Output:** `""`
- **Explanation:** Frequencies are `"a": 2`, `"b": 1`. Only `1` distinct string (`"b"`) exists, which is fewer than `k = 3`, so return `""`.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array length ($N$) | $1 \le k \le N \le 1000$ | Even $\mathcal{O}(N^2)$ passes on $N \le 1000$, but Hash Map $\mathcal{O}(N \cdot L)$ easily scales to $N = 10^5+$. |
| String length ($L$) | $1 \le \text{arr}[i].\text{length} \le 5$ | Hashing each string takes $\mathcal{O}(L) = \mathcal{O}(1)$ time; in C, every string encodes losslessly into a 24-bit Base-27 integer! |
| Character set | Lowercase `'a'..'z'` | No uppercase or special symbols. |

---

## 4. Visual Architecture: Two-Pass Hash Map Preserving Order

Why can't we just iterate over the Hash Map keys directly in Pass 2?
- In languages like C++ (`unordered_map`) or C (open-addressing table), iteration order over buckets is **NOT** guaranteed to match the array's insertion order!
- Even when insertion order *is* preserved (like Python `dict` or JS `Map`), walking the **original `arr` left-to-right** in Pass 2 is completely language-independent, guarantees exact positional order, and stops early as soon as `k` hits `0`!

```text
  Pass 1:  arr ──► HashMap<String, Count>       (Builds global occurrence counts)

  Pass 2:  arr[0], arr[1], ..., arr[n-1]
             └── if freq[arr[i]] == 1:
                   k--
                   if k == 0 -> return arr[i]   (Order preserved automatically!)
           if loop ends -> return ""
```

---

## 5. Flowchart of Optimal $\mathcal{O}(N \cdot L)$ Solution

```mermaid
flowchart TD
    Start(["Start: kthDistinct(arr, k)"]) --> Init["Initialize empty HashMap freq"]
    Init --> P1{"Pass 1: For each s in arr"}
    P1 -- "Next s" --> Inc["freq[s] = freq.getOrDefault(s, 0) + 1"] --> P1
    P1 -- "Done" --> P2{"Pass 2: For each s in arr"}
    P2 -- "Next s" --> IsOne{"freq[s] == 1?"}
    IsOne -- "No" --> P2
    IsOne -- "Yes" --> Dec["k = k - 1"]
    Dec --> Hit{"k == 0?"}
    Hit -- "Yes" --> Found(["Return s"])
    Hit -- "No" --> P2
    P2 -- "Done" --> Empty(["Return ''"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Inc fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Found fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Empty fill:#C62828,stroke:#8E0000,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`arr = ["x", "y", "x", "z", "w", "z"]`**, **`k = 2`**:

| Phase | Step | String `s` | Action / Check | `freq` / `k` State | Result |
| :---: | :-: | :-: | :--- | :--- | :---: |
| Pass 1 | 1–6 | all | Count occurrences | `{"x": 2, "y": 1, "z": 2, "w": 1}` | — |
| Pass 2 | 1 | `"x"` | `freq["x"] == 2 != 1` (skip) | `k = 2` | — |
| Pass 2 | 2 | `"y"` | `freq["y"] == 1` $\implies$ `k--` | `k = 1` | — |
| Pass 2 | 3 | `"x"` | `freq["x"] == 2 != 1` (skip) | `k = 1` | — |
| Pass 2 | 4 | `"z"` | `freq["z"] == 2 != 1` (skip) | `k = 1` | — |
| Pass 2 | 5 | `"w"` | `freq["w"] == 1` $\implies$ `k--` | `k = 0` | **`"w"`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Nested Brute-Force Comparison ($\mathcal{O}(N^2 \cdot L)$ Time, $\mathcal{O}(1)$ Space)
- **Concept:** For every index `i`, scan the entire array `j = 0 .. n - 1` counting occurrences of `arr[i]`. Every time `count == 1`, decrement `k` and return `arr[i]` when `k == 0`.
- **Why it is suboptimal:** Quadratic $\mathcal{O}(N^2 \cdot L)$ runtime degrades quickly on larger inputs.
- **Pseudocode:**
```text
function kthDistinct_Naive(arr, k):
    n = len(arr)
    for i from 0 to n - 1:
        count = 0
        for j from 0 to n - 1:
            if arr[j] == arr[i]:
                count += 1
        if count == 1:
            k -= 1
            if k == 0:
                return arr[i]
    return ""
```

---

### Method 2: Better — Index-Tagged Sorting ($\mathcal{O}(N \log N \cdot L)$ Time, $\mathcal{O}(N \cdot L)$ Space)
- **Improvement:** Avoid quadratic comparisons without hashing by pairing each string with its original index `(arr[i], i)`, sorting lexicographically to keep only strings whose neighbors differ, and sorting the surviving distinct pairs back by original index `i`.
- **Trade-off:** $\mathcal{O}(N \log N \cdot L)$ is slower and more complex than a simple two-pass Hash Map.
- **Pseudocode:**
```text
function kthDistinct_Sort(arr, k):
    pairs = [(arr[i], i) for i in 0 .. n - 1]
    sort pairs by string
    distinct = []
    for idx from 0 to n - 1:
        prevDiff = (idx == 0) or (pairs[idx].str != pairs[idx - 1].str)
        nextDiff = (idx == n - 1) or (pairs[idx].str != pairs[idx + 1].str)
        if prevDiff and nextDiff:
            distinct.append(pairs[idx])
    sort distinct by original index
    if k <= len(distinct): return distinct[k - 1].str
    return ""
```

---

### Method 3: Pro — Two-Pass Hash Map Frequency Counter ($\mathcal{O}(N \cdot L)$ Time, $\mathcal{O}(N \cdot L)$ Space)
- **The Key Optimization:** Count every string's frequency in Pass 1 (`O(1)` average hash lookup per string), then scan `arr` in original order in Pass 2 to return the `k`-th string with frequency `1`.
- **Pseudocode:**
```text
function kthDistinct_Pro(arr, k):
    freq = empty HashMap
    for s in arr:
        freq[s] = freq.get(s, 0) + 1

    for s in arr:
        if freq[s] == 1:
            k -= 1
            if k == 0:
                return s

    return ""
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.HashMap;

class Solution {
    public String kthDistinct(String[] arr, int k) {
        // Step 1: Count occurrences of every string in O(N * L) average time
        HashMap<String, Integer> freq = new HashMap<>(arr.length * 2);
        for (String s : arr) {
            freq.put(s, freq.getOrDefault(s, 0) + 1);
        }

        // Step 2: Walk original array left-to-right to preserve arrival order
        for (String s : arr) {
            // Only strings appearing once qualify as distinct
            if (freq.get(s) == 1) {
                k--;
                // Step 3: Return immediately once the k-th distinct string is found
                if (k == 0) {
                    return s;
                }
            }
        }

        // Step 4: Fewer than k distinct strings exist
        return "";
    }
}
```

---

### Python 3

```python
from collections import Counter


class Solution:
    def kthDistinct(self, arr: list[str], k: int) -> str:
        # Step 1: Build a frequency map for all strings in a single linear pass
        freq = Counter(arr)

        # Step 2: Scan arr in original order and count distinct strings (freq == 1)
        for s in arr:
            if freq[s] == 1:
                k -= 1
                # Step 3: Return the k-th distinct string as soon as k reaches 0
                if k == 0:
                    return s

        # Step 4: Return empty string if fewer than k distinct strings exist
        return ""
```

---

### C

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

// Encode a lowercase string of length 1..5 uniquely into a positive Base-27 integer
// Mapping 'a'..'z' -> 1..26 ensures every valid string has key >= 1 (0 marks empty slot)
static inline uint32_t encodeBase27(const char* s) {
    uint32_t key = 0;
    for (int i = 0; s[i] != '\0'; i++) {
        key = key * 27u + (uint32_t)(s[i] - 'a' + 1);
    }
    return key;
}

static inline uint32_t hashInt(uint32_t x) {
    x ^= x >> 16;
    x *= 0x85ebca6bu;
    x ^= x >> 13;
    return x;
}

char* kthDistinct(char** arr, int arrSize, int k) {
    // Step 1: Open-addressing hash table of size 4096 (> 4 * max arrSize 1000)
    // Stack-allocated with zero dynamic hash allocations
    enum { CAP = 4096, MASK = CAP - 1 };
    uint32_t keys[CAP] = {0};
    int counts[CAP] = {0};

    // Step 2: Pass 1 - encode each string and increment its frequency in the table
    for (int i = 0; i < arrSize; i++) {
        uint32_t key = encodeBase27(arr[i]);
        uint32_t idx = hashInt(key) & MASK;
        while (keys[idx] != 0 && keys[idx] != key) {
            idx = (idx + 1u) & MASK;
        }
        keys[idx] = key;
        counts[idx]++;
    }

    // Step 3: Pass 2 - traverse original array in order to find the k-th distinct string
    for (int i = 0; i < arrSize; i++) {
        uint32_t key = encodeBase27(arr[i]);
        uint32_t idx = hashInt(key) & MASK;
        while (keys[idx] != key) {
            idx = (idx + 1u) & MASK;
        }
        if (counts[idx] == 1) {
            k--;
            if (k == 0) {
                // Return heap-allocated copy so judge cleanup (free) is always safe
                size_t len = strlen(arr[i]);
                char* res = (char*)malloc(len + 1);
                memcpy(res, arr[i], len + 1);
                return res;
            }
        }
    }

    // Step 4: Fewer than k distinct strings -> return heap-allocated empty string ""
    char* empty = (char*)malloc(1);
    empty[0] = '\0';
    return empty;
}
```

---

### C++

```cpp
#include <string>
#include <unordered_map>
#include <vector>
using namespace std;

class Solution {
  public:
    string kthDistinct(vector<string>& arr, int k) {
        // Step 1: Count frequency of each string; reserve buckets to avoid rehashing
        unordered_map<string, int> freq;
        freq.reserve(arr.size());

        for (const string& s : arr) {
            freq[s]++;
        }

        // Step 2: Iterate through arr in original order to locate the k-th unique string
        for (const string& s : arr) {
            if (freq[s] == 1) {
                k--;
                // Step 3: Early return when the k-th distinct element is reached
                if (k == 0) {
                    return s;
                }
            }
        }

        // Step 4: Return empty string when fewer than k distinct strings exist
        return "";
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

public class Solution {
    public string KthDistinct(string[] arr, int k) {
        // Step 1: Count frequencies of each string in a Dictionary
        Dictionary<string, int> freq = new Dictionary<string, int>(arr.Length);
        foreach (string s in arr) {
            int count;
            if (freq.TryGetValue(s, out count)) {
                freq[s] = count + 1;
            } else {
                freq[s] = 1;
            }
        }

        // Step 2: Traverse arr left-to-right to find the k-th string with frequency 1
        foreach (string s in arr) {
            if (freq[s] == 1) {
                k--;
                // Step 3: Return immediately once k distinct strings have been seen
                if (k == 0) {
                    return s;
                }
            }
        }

        // Step 4: Fewer than k distinct strings exist
        return "";
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {string[]} arr
 * @param {number} k
 * @return {string}
 */
var kthDistinct = function(arr, k) {
    // Step 1: Use Map (safe against Object.prototype keys like "toString"/"constructor")
    const freq = new Map();

    // Pass 1: Count how many times each string appears in arr
    for (let i = 0; i < arr.length; i++) {
        const s = arr[i];
        freq.set(s, (freq.get(s) || 0) + 1);
    }

    // Step 2: Pass 2 - scan in original order and decrement k on each distinct string
    for (let i = 0; i < arr.length; i++) {
        const s = arr[i];
        if (freq.get(s) === 1) {
            k--;
            // Step 3: Return as soon as we hit the k-th distinct string
            if (k === 0) {
                return s;
            }
        }
    }

    // Step 4: Return empty string if fewer than k distinct strings exist
    return "";
};
```

---

### TypeScript

```typescript
function kthDistinct(arr: string[], k: number): string {
    // Step 1: Count occurrences of every string using a typed Map
    const freq = new Map<string, number>();

    for (let i = 0; i < arr.length; i++) {
        const s: string = arr[i];
        freq.set(s, (freq.get(s) ?? 0) + 1);
    }

    // Step 2: Scan arr in original order and count strings with frequency == 1
    for (let i = 0; i < arr.length; i++) {
        const s: string = arr[i];
        if (freq.get(s) === 1) {
            k--;
            // Step 3: Early exit on the k-th distinct string
            if (k === 0) {
                return s;
            }
        }
    }

    // Step 4: Fewer than k distinct strings found
    return "";
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Nested Loop** | $\mathcal{O}(N^2 \cdot L)$ | $\mathcal{O}(1)$ | Checks every pair of strings repeatedly. |
| **Method 2: Index-Tagged Sort** | $\mathcal{O}(N \log N \cdot L)$ | $\mathcal{O}(N \cdot L)$ | Requires two sorts to filter duplicates and restore order. |
| **Method 3: Hash Map (Optimal)** | **$\mathcal{O}(N \cdot L)$** | **$\mathcal{O}(N \cdot L)$** | Optimal linear time in total character count ($L \le 5$). |

---

## 10. Edge Cases & Common Pitfalls

1. **Returning `k`-th Key from an Unordered Map Instead of Re-Scanning `arr`:**
   - **Pitfall:** Iterating over `unordered_map` or a hash table does **not** visit distinct strings in their original array order!
   - **Fix:** Always run Pass 2 over the original array `arr`.
2. **Returning `k`-th *Unique* Value Ignoring Duplicates:**
   - **Pitfall:** Using a `Set` (`["a", "b", "a"]` $\to$ `{"a", "b"}`) treats `"a"` as distinct when it appeared twice!
   - **Fix:** Only strings with **`freq[s] == 1`** are distinct.
3. **JavaScript Plain Object `{}` Prototype Collisions:**
   - **Pitfall:** Using `const freq = {}` fails if a string matches `"constructor"` or `"toString"`.
   - **Fix:** Always use `new Map()`.
4. **C String Memory Ownership (`malloc` vs String Literal `""`):**
   - **Pitfall:** Returning literal `""` in C crashes with a heap/free error if the LeetCode driver calls `free()` on the returned pointer.
   - **Fix:** Allocate the returned string (including empty `""`) with `malloc`.

---

## 11. Key Takeaways & Interview Tips

- **Two-Pass Hash Map** is the universal clean pattern whenever you need **first/k-th unique element preserving arrival order** (similar to *First Unique Character in a String*).
- In C interviews, mentioning how fixed-length lowercase strings ($L \le 5$) pack losslessly into a Base-27 integer ($27^5 < 2^{24}$) highlights low-level data representation mastery.
