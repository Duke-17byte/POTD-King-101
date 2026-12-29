# GeeksforGeeks Problem of the Day: Minimum Subsets with Distinct

- **Problem Link:** [GeeksforGeeks - Minimum Subsets with Distinct Elements](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)
- **Difficulty:** Easy
- **Topic Tags:** Hashing, Frequency Counting, Pigeonhole Principle, Sorting, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation

---

## 1. Problem Statement

Given an integer array `arr[]` of size $n$ ($1 \le n \le 10^5$, $1 \le \text{arr}[i] \le 10^9$), partition all elements of `arr[]` into the **minimum possible number of subsets** such that **every subset contains only distinct elements** (no duplicate values inside the same subset).

Return that minimum number of subsets.

---

## 2. Examples & Visual Explanations

### Example 1 (`arr = [1, 2, 3, 4]`)
- **Input:** `arr = [1, 2, 3, 4]`
- **Output:** `1`
- **Visual Bucket Assignment:**
  ```text
  Frequencies:  1 -> 1x,  2 -> 1x,  3 -> 1x,  4 -> 1x   (maxFreq = 1)

  Bucket #1:   [ 1, 2, 3, 4 ]   -> All elements placed in 1 distinct subset!
  ```
- **Explanation:** Since every element occurs only once, no two copies compete for the same subset. `1` subset suffices.

---

### Example 2 (`arr = [1, 2, 3, 3]`)
- **Input:** `arr = [1, 2, 3, 3]`
- **Output:** `2`
- **Visual Bucket Assignment:**
  ```text
  Frequencies:  1 -> 1x,  2 -> 1x,  3 -> 2x   (maxFreq = 2)

  Bucket #1:   [ 1, 2, 3 ]
  Bucket #2:   [ 3 ]            -> Second copy of '3' forces a 2nd subset!
  ```
- **Explanation:** Value `3` appears twice, and both copies cannot sit in the same subset. Therefore at least `2` subsets are needed, and `2` subsets easily hold the rest.

---

### Example 3 (`arr = [4, 2, 4, 4, 2, 7]`)
- **Input:** `arr = [4, 2, 4, 4, 2, 7]`
- **Output:** `3`
- **Visual Bucket Assignment:**
  ```text
  Frequencies:  4 -> 3x,  2 -> 2x,  7 -> 1x   (maxFreq = 3)

  Bucket #1:   [ 4, 2, 7 ]
  Bucket #2:   [ 4, 2 ]
  Bucket #3:   [ 4 ]
  ```
- **Explanation:** Three copies of `4` force at least `3` subsets, and distributing each value's copies across distinct buckets completes the partition in exactly `3` subsets.

---

## 3. Constraints & Scale Analysis

- $1 \le \text{arr.size()} \le 10^5$
- $1 \le \text{arr}[i] \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

> [!NOTE]
> **Why Not Use a Flat Frequency Array `freq[maxVal + 1]`?**  
> Although $n \le 10^5$, element values can be as large as $\text{arr}[i] = 10^9$. Allocating an array of size $10^9$ would consume $\sim 4\text{ GB}$ of RAM and cause **Memory Limit Exceeded (MLE)**. Using a **Hash Map** keeps space bounded strictly by $\mathcal{O}(n)$.

---

## 4. Visual Architecture: The Pigeonhole Proof (`Answer = maxFreq`)

Why is the minimum number of distinct-element subsets **always equal** to the maximum frequency $M = \max_x \text{freq}(x)$?

We prove **both bounds**:

1. **Lower Bound ($\text{Subsets} \ge M$) — Pigeonhole Principle:**
   Pick any value $v$ that appears $M$ times in `arr[]`. By rule, at most **one** copy of $v$ can enter any single subset. With $M$ identical copies ("pigeons") and no two allowed in the same subset ("pigeonholes"), we need **at least $M$ subsets**.

2. **Upper Bound ($\text{Subsets} \le M$) — Constructive Placement:**
   Create $M$ empty buckets: `B[0], B[1], ..., B[M - 1]`.  
   For every distinct element $x$ occurring $c_x$ times ($1 \le c_x \le M$), place its $c_x$ copies into `B[0], B[1], ..., B[c_x - 1]`.
   - Every copy of $x$ lands in a **different** bucket index `0 .. c_x - 1`.
   - Since $c_x \le M$, we never run out of buckets.
   - No bucket ever contains duplicate values!

```text
  Value Frequencies         Bucket Distribution (M = 3)
  ─────────────────         ───────────────────────────
   4  (3 copies)   ─────►   B[0]: { 4 }    B[1]: { 4 }    B[2]: { 4 }
   2  (2 copies)   ─────►   B[0]: { 4, 2 } B[1]: { 4, 2 } B[2]: { 4 }
   7  (1 copy)     ─────►   B[0]: {4,2,7}  B[1]: { 4, 2 } B[2]: { 4 }
```

Since $\text{Answer} \ge M$ and $\text{Answer} \le M$, we conclude **$\text{Answer} = M$**!

---

## 5. Flowchart of Optimal $\mathcal{O}(n)$ Solution

```mermaid
flowchart TD
    Start(["Start: minSubsets(arr)"]) --> Init["Initialize empty HashMap freq and maxFreq = 0"]
    Init --> Loop{"For each num in arr"}
    Loop -- "Next element" --> Update["freq[num] = freq.getOrDefault(num, 0) + 1"]
    Update --> MaxCheck{"freq[num] > maxFreq?"}
    MaxCheck -- "Yes" --> SetMax["maxFreq = freq[num]"] --> Loop
    MaxCheck -- "No" --> Loop
    Loop -- "All elements processed" --> Ret(["Return maxFreq"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Update fill:#6A1B9A,stroke:#4A148C,color:#fff
    style SetMax fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Let's trace **`arr = [5, 2, 5, 8, 2, 5]`** ($n = 6$):

| Step | Current `num` | Updated `freq` Map | `freq[num]` | `maxFreq` | Meaning (Distinct Buckets Needed So Far) |
| :-: | :-: | :--- | :-: | :-: | :--- |
| Init | — | `{}` | — | `0` | No elements read yet |
| 1 | `5` | `{5: 1}` | `1` | `1` | Bucket 1 gets `5` |
| 2 | `2` | `{5: 1, 2: 1}` | `1` | `1` | Bucket 1 gets `2` |
| 3 | `5` | `{5: 2, 2: 1}` | `2` | `2` | Duplicate `5` needs Bucket 2 |
| 4 | `8` | `{5: 2, 2: 1, 8: 1}` | `1` | `2` | Bucket 1 gets `8` |
| 5 | `2` | `{5: 2, 2: 2, 8: 1}` | `2` | `2` | Duplicate `2` goes to existing Bucket 2 |
| 6 | `5` | `{5: 3, 2: 2, 8: 1}` | `3` | **`3`** | Third `5` forces Bucket 3 |

Final Output: **`3`** (`{5, 2, 8}`, `{5, 2}`, `{5}`).

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Literal Greedy Subset Formation ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Repeatedly construct subsets one by one. In each round, scan all elements of `arr`; if an element has not yet been assigned and its value is not yet present in the current subset's `HashSet`, add it and mark it used.
- **Why it is slow:** When all elements are equal (`[7, 7, ..., 7]`), we run $n$ rounds each scanning $n$ items $\implies \mathcal{O}(n^2)$ (**TLE** for $n = 10^5$).
- **Pseudocode:**
```text
function minSubsets_Naive(arr):
    n = len(arr)
    used = [false] * n
    remaining = n
    subsets = 0

    while remaining > 0:
        seen = empty Set
        for i from 0 to n - 1:
            if not used[i] and arr[i] not in seen:
                seen.add(arr[i])
                used[i] = true
                remaining -= 1
        subsets += 1

    return subsets
```

---

### Method 2: Better — Sort & Scan Consecutive Runs ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **Improvement:** Apply the Pigeonhole Theorem (`answer = maxFreq`). Sorting `arr` places identical values adjacent to one another, so a single linear scan finds the longest equal run without allocating a hash table.
- **Trade-off:** Saves $\mathcal{O}(n)$ extra memory (when in-place sort is allowed), at the cost of $\mathcal{O}(n \log n)$ sorting time and mutating the input array.
- **Pseudocode:**
```text
function minSubsets_Sorting(arr):
    n = len(arr)
    if n == 0: return 0

    sort(arr)                    // Group identical values together
    maxFreq = 1
    currFreq = 1

    for i from 1 to n - 1:
        if arr[i] == arr[i - 1]:
            currFreq += 1
        else:
            currFreq = 1
        maxFreq = max(maxFreq, currFreq)

    return maxFreq
```

---

### Method 3: Pro — Single-Pass Hash Map Frequency Counter ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Count occurrences of every element in $\mathcal{O}(1)$ expected time per lookup using a Hash Map, tracking `maxFreq` in the very same loop without sorting or modifying `arr`.
- **Pseudocode:**
```text
function minSubsets_Pro(arr):
    freq = empty HashMap
    maxFreq = 0

    for num in arr:
        freq[num] = freq.get(num, 0) + 1
        if freq[num] > maxFreq:
            maxFreq = freq[num]

    return maxFreq
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.HashMap;

class Solution {
    public int minSubsets(int[] arr) {
        // Step 1: Initialize a HashMap to count occurrences of each distinct value
        // (Values can reach 10^9, so a flat array is not feasible)
        HashMap<Integer, Integer> freq = new HashMap<>();

        // Step 2: Track the highest frequency seen so far; by the Pigeonhole Principle,
        // this equals the minimum number of distinct-element subsets needed
        int maxFreq = 0;

        // Step 3: Single pass through the array to update counts and maxFreq together
        for (int num : arr) {
            int count = freq.getOrDefault(num, 0) + 1;
            freq.put(num, count);

            // Step 4: Update maximum frequency whenever the current value breaks the record
            if (count > maxFreq) {
                maxFreq = count;
            }
        }

        // Step 5: Return the maximum frequency as the minimum subset count
        return maxFreq;
    }
}
```

---

### Python 3

```python
from collections import Counter


class Solution:
    def minSubsets(self, arr: list[int]) -> int:
        # Step 1: Handle an empty array defensively
        if not arr:
            return 0

        # Step 2: Count the frequency of every element in a single O(n) pass
        freq = Counter(arr)

        # Step 3: The most frequent element forces max(freq.values()) separate subsets
        # because duplicate values cannot share the same subset
        return max(freq.values())
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <unordered_map>
#include <vector>
using namespace std;

class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        // Step 1: Create an unordered_map to count occurrences in O(1) average time
        unordered_map<int, int> freq;
        // Reserve capacity upfront to avoid expensive hash-table rehashes
        freq.reserve(arr.size());

        // Step 2: Store the maximum frequency seen across all elements
        int maxFreq = 0;

        // Step 3: Increment frequency for each element and update maxFreq on the fly
        for (int num : arr) {
            int count = ++freq[num];
            if (count > maxFreq) {
                maxFreq = count;
            }
        }

        // Step 4: Return the maximum frequency (minimum subsets with distinct elements)
        return maxFreq;
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

class Solution {
    public int minSubsets(int[] arr) {
        // Step 1: Use a Dictionary to track how many times each integer appears
        Dictionary<int, int> freq = new Dictionary<int, int>(arr.Length);

        // Step 2: Maintain the maximum frequency encountered so far
        int maxFreq = 0;

        // Step 3: Iterate through every element and increment its frequency count
        foreach (int num in arr) {
            int count;
            if (freq.TryGetValue(num, out count)) {
                count++;
            } else {
                count = 1;
            }
            freq[num] = count;

            // Step 4: Keep track of the largest frequency (number of required subsets)
            if (count > maxFreq) {
                maxFreq = count;
            }
        }

        // Step 5: Return the minimum number of subsets
        return maxFreq;
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number[]} arr
     * @returns {number}
     */
    minSubsets(arr) {
        // Step 1: Use a Map (safer and faster than plain objects for arbitrary integers up to 10^9)
        const freq = new Map();

        // Step 2: Track the maximum frequency across all array elements
        let maxFreq = 0;

        // Step 3: Single linear pass to count occurrences and update maxFreq
        for (let i = 0; i < arr.length; i++) {
            const num = arr[i];
            const count = (freq.get(num) || 0) + 1;
            freq.set(num, count);

            // Step 4: Update maximum frequency whenever a new peak is reached
            if (count > maxFreq) {
                maxFreq = count;
            }
        }

        // Step 5: Minimum subsets needed equals the highest element frequency
        return maxFreq;
    }
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Auxiliary Space | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Naive Subset Loop** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | TLE on $n = 10^5$ all-equal elements. |
| **Method 2: Sort & Linear Scan** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(1)$ | Great when extra memory is restricted and input mutation is allowed. |
| **Method 3: Hash Map (Optimal)** | **$\mathcal{O}(n)$** | **$\mathcal{O}(n)$** | Meets GFG optimal constraints without mutating input. |

---

## 10. Edge Cases & Common Pitfalls

1. **Large Element Values ($\text{arr}[i] \le 10^9$):**
   - **Pitfall:** Attempting `new int[maxVal + 1]` causes **MLE**.
   - **Fix:** Always use a Hash Map (`HashMap` / `Counter` / `unordered_map` / `Dictionary` / `Map`).
2. **All Elements Equal (`[9, 9, 9, 9]`):**
   - **Expected Output:** `4` ($n$ subsets of size `1`). Handles cleanly since `maxFreq = n`.
3. **All Elements Distinct (`[1, 2, 3, 4]`):**
   - **Expected Output:** `1`. Never misread as `n` (number of elements)!
4. **C++ `unordered_map` Anti-Hash Worst Case:**
   - **Tip:** Calling `freq.reserve(arr.size())` prevents repeated bucket resizing and keeps hashing fast.
5. **Single-Element Array (`[42]`):**
   - **Expected Output:** `1`. Both the Hash Map and Sorting approaches return `1`.

---

## 11. Key Takeaways & Interview Tips

- Whenever a partitioning problem asks for the **minimum number of distinct-element groups**, first check the **maximum frequency** of any element—it is almost always the tight lower bound!
- In interviews, mention **both** the **$\mathcal{O}(n)$ time / $\mathcal{O}(n)$ space Hash Map** solution and the **$\mathcal{O}(n \log n)$ time / $\mathcal{O}(1)$ space Sorting** trade-off, then explain why `maxFreq` is both *necessary* (Pigeonhole Principle) and *sufficient* (round-robin bucket construction).
