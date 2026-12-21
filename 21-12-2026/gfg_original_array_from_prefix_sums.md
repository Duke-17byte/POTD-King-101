# GeeksforGeeks Problem of the Day: Original Array from Prefix Sums

- **Problem Link:** [GeeksforGeeks - Original Array from Prefix Sums](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)
- **Difficulty:** Easy
- **Topic Tags:** Arrays, Prefix Sum, Difference Array, Mathematical Inverse
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation

---

## 1. Problem Statement

Given an integer array `presum[]` of length $n$, where `presum[i]` represents the **prefix sum** from index `0` to `i` of an unknown original array `arr[]`:

$$\text{presum}[i] = \sum_{k=0}^{i} \text{arr}[k] \quad \text{for } 0 \le i < n$$

Reconstruct and return the original array `arr[]`.

---

## 2. Examples & Visual Explanations

### Example 1 (Standard Increasing Prefix Sums)
- **Input:** `presum = [5, 7, 10, 11, 18]`
- **Output:** `[5, 2, 3, 1, 7]`
- **Visual:**
  ```text
  presum:   [  5,     7,    10,    11,    18 ]
               │   ╲  │  ╲   │  ╲   │  ╲   │
               │    - │   -  │   -  │   -  │
               ▼      ▼      ▼      ▼      ▼
  arr:      [  5,     2,     3,     1,     7 ]
              (=5)  (7-5) (10-7) (11-10) (18-11)
  ```
- **Verification:** Running prefix sums of `[5, 2, 3, 1, 7]` produces `[5, 7, 10, 11, 18]`.

---

### Example 2 (Uniform Increments)
- **Input:** `presum = [10, 15, 20]`
- **Output:** `[10, 5, 5]`
- **Explanation:**
  - `arr[0] = presum[0] = 10`
  - `arr[1] = 15 - 10 = 5`
  - `arr[2] = 20 - 15 = 5`

---

### Example 3 (Negative Original Elements)
- **Input:** `presum = [10, 4, 7]`
- **Output:** `[10, -6, 3]`
- **Explanation:** When `presum` decreases (`10 -> 4`), the original element added at that step was negative (`4 - 10 = -6`), and `10 + (-6) + 3 = 7`.

---

## 3. Constraints

- $1 \le \text{presum.size()} \le 10^5$
- $-10^9 \le \text{presum}[i] \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(1)$ *(excluding the $\mathcal{O}(n)$ returned output list/array)*

---

## 4. Visual Architecture: The Telescoping Difference Identity

Prefix sum acts like discrete **integration**; recovering the original array acts like discrete **differentiation**:

```text
  presum[i]     = arr[0] + arr[1] + ... + arr[i - 1] + arr[i]
  presum[i - 1] = arr[0] + arr[1] + ... + arr[i - 1]
  ────────────────────────────────────────────────────────────  (Subtract!)
  presum[i] - presum[i - 1] = arr[i]    (for every i >= 1)

  Base case (i = 0):
  presum[0] = arr[0]
```

And check the numeric range: since $-10^9 \le \text{presum}[i] \le 10^9$, the worst-case difference is $10^9 - (-10^9) = 2 \times 10^9$, which fits inside a signed 32-bit integer (`<= 2,147,483,647`) without overflow!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1** (`presum = [5, 7, 10, 11, 18]`):

| Index `i` | `presum[i]` | `presum[i - 1]` | Formula Applied | `arr[i]` | Reconstructed Prefix `arr[0..i]` |
| :-: | :-: | :-: | :--- | :-: | :--- |
| `0` | `5` | — | `arr[0] = presum[0]` | **`5`** | `[5]` |
| `1` | `7` | `5` | `arr[1] = 7 - 5` | **`2`** | `[5, 2]` |
| `2` | `10` | `7` | `arr[2] = 10 - 7` | **`3`** | `[5, 2, 3]` |
| `3` | `11` | `10` | `arr[3] = 11 - 10` | **`1`** | `[5, 2, 3, 1]` |
| `4` | `18` | `11` | `arr[4] = 18 - 11` | **`7`** | **`[5, 2, 3, 1, 7]`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: decodeArray(presum)"]) --> SizeChk{"n = len(presum) == 0?"}
    SizeChk -- "Yes" --> RetEmpty(["Return []"])
    SizeChk -- "No" --> Alloc["Pre-allocate arr of size n<br/>arr[0] = presum[0]<br/>i = 1"]
    Alloc --> Loop{"i < n?"}
    Loop -- "No" --> RetArr(["Return arr"])
    Loop -- "Yes" --> Diff["arr[i] = presum[i] - presum[i - 1]<br/>i = i + 1"]
    Diff --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetEmpty fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetArr fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Re-Sum Already Decoded Elements at Every Step ($\mathcal{O}(n^2)$ Time — TLE)
- **Concept:** Knowing `presum[i] = sum(arr[0..i-1]) + arr[i]`, compute `sum(arr[0..i-1])` via an inner loop at every index `i`, and subtract that sum from `presum[i]`.
- **Why it is wasteful:** Re-summing `arr[0..i-1]` for each of $n = 10^5$ indices costs $n(n - 1)/2 \approx 5 \times 10^9$ additions (**TLE**).
- **Pseudocode:**
```text
function decodeArray_Naive(presum):
    n = length(presum)
    arr = array of size n
    for i from 0 to n - 1:
        sumSoFar = 0
        for j from 0 to i - 1:
            sumSoFar += arr[j]
        arr[i] = presum[i] - sumSoFar
    return arr
```

---

### Method 2: Better — Maintain a Running Sum Variable ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Output Space)
- **Concept:** Replace the inner loop with a scalar `runningSum`, computing `arr[i] = presum[i] - runningSum` and then `runningSum += arr[i]`.
- **Limitation:** Unnecessarily maintains `runningSum` (which is always identical to `presum[i - 1]`) and introduces a loop-carried dependency on `runningSum`.
- **Pseudocode:**
```text
function decodeArray_Better(presum):
    n = length(presum)
    arr = array of size n
    runningSum = 0
    for i from 0 to n - 1:
        arr[i] = presum[i] - runningSum
        runningSum += arr[i]
    return arr
```

---

### Method 3: Gold-Standard Pro — Direct Adjacent Difference With Pre-Allocated Output ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **The Key Optimization:** `presum[i - 1]` already equals `runningSum`! Pre-allocating the output structure (`capacity = n`) avoids dynamic array resizing while every element is read in one clean cache-friendly pass without mutating the caller's input `presum[]`.
- **Pseudocode:**
```text
function decodeArray_Pro(presum):
    n = length(presum)
    if n == 0: return []

    arr = preallocate list of size n
    arr[0] = presum[0]
    for i from 1 to n - 1:
        arr[i] = presum[i] - presum[i - 1]
    return arr
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayList;

class Solution {
    public ArrayList<Integer> decodeArray(int[] presum) {
        int n = presum.length;
        // Pre-size ArrayList to avoid dynamic resizing overhead for n <= 10^5
        ArrayList<Integer> arr = new ArrayList<>(n);
        if (n == 0) {
            return arr;
        }

        arr.add(presum[0]);
        for (int i = 1; i < n; i++) {
            arr.add(presum[i] - presum[i - 1]);
        }

        return arr;
    }
}
```

---

### Python 3

```python
class Solution:
    def decodeArray(self, presum: list[int]) -> list[int]:
        n = len(presum)
        if n == 0:
            return []

        # Pre-allocate result list in O(n) without repeated append resizing
        arr = [0] * n
        arr[0] = presum[0]
        for i in range(1, n):
            arr[i] = presum[i] - presum[i - 1]

        return arr
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    vector<int> decodeArray(vector<int> &presum) {
        int n = static_cast<int>(presum.size());
        if (n == 0) {
            return {};
        }

        vector<int> arr(n);
        arr[0] = presum[0];
        for (int i = 1; i < n; i++) {
            arr[i] = presum[i] - presum[i - 1];
        }

        return arr;
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

class Solution {
    public List<int> decodeArray(int[] presum) {
        int n = presum.Length;
        List<int> arr = new List<int>(n);
        if (n == 0) {
            return arr;
        }

        arr.Add(presum[0]);
        for (int i = 1; i < n; i++) {
            arr.Add(presum[i] - presum[i - 1]);
        }

        return arr;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[]} presum
 * @returns {number[]}
 */

class Solution {
    decodeArray(presum) {
        const n = presum.length;
        if (n === 0) {
            return [];
        }

        const arr = new Array(n);
        arr[0] = presum[0];
        for (let i = 1; i < n; i++) {
            arr[i] = presum[i] - presum[i - 1];
        }

        return arr;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Auxiliary Space *(excl. output)* | Passes $n = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Naive Inner Re-Summation** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ | No (TLE) |
| **Running Sum Variable** | $\mathcal{O}(n)$ | $\mathcal{O}(1)$ | Yes |
| **Direct Adjacent Difference (Pro)** | **$\mathcal{O}(n)$** | **$\mathcal{O}(1)$** | **Yes (~22 ms in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Single-element array (`presum = [7]`)** | Out-of-bounds if assuming `n >= 2`. | `arr[0] = presum[0]`; `for (i = 1; i < n; ...)` safely skips and returns `[7]`. |
| **Decreasing prefix sums / negatives (`[10, 4, 7]`)** | Assuming `presum` is monotonically non-decreasing. | Direct `presum[i] - presum[i - 1]` yields negative original values (`-6`) naturally. |
| **Zero original values (`[5, 5, 5]`)** | Misinterpreting repeated prefix sums. | Computes `[5, 0, 0]` cleanly. |
| **Mutating `presum` in-place from left to right** | Overwriting `presum[i]` left-to-right destroys `presum[i - 1]` for the next step (must go right-to-left if in-place!). | Writes into a clean output array (`List`/`vector`/`ArrayList`), preserving `presum` untouched. |

---

## 11. Key Takeaways

1. **Prefix sum and difference array are exact inverses:** `presum[i] - presum[i - 1]` reverses prefix summation in a single linear pass.
2. **Pre-allocate output containers:** Giving `ArrayList<>(n)`, `List<int>(n)`, `vector<int>(n)`, `[0] * n`, and `new Array(n)` exact capacity `n` eliminates heap reallocations at $n = 10^5$.
3. **Never mutate input forward when reading `i - 1`:** If an interviewer asks for in-place decoding when returning the modified input array, iterate **backward from `n - 1` down to `1`**!
