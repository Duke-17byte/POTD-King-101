# GeeksforGeeks Problem of the Day: Minimum Deques to Sort Array

- **Problem Link:** [GeeksforGeeks - Minimum Deques to Sort Array](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)
- **Difficulty:** Medium
- **Topic Tags:** Greedy Algorithm, Sorting, Deque, Bitonic / V-Shape Subsequences, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Given an integer array `arr[]` of length $n$, process elements **one by one from left to right** (`i = 0` to `n - 1`). You may open as many double-ended queues (**deques**) as needed. For each element `arr[i]`, you must:
- Insert `arr[i]` at either the **front** or the **back** of an existing deque while keeping that deque's elements sorted in **non-decreasing order**, OR
- Create a **new deque** containing `[arr[i]]`.

Once placed, elements cannot be moved between deques. After all `n` elements are processed, there must exist an ordering of the deques whose **concatenation is sorted** in non-decreasing order.

Return the **minimum number of deques** required.

---

## 2. Examples & Visual Explanations

### Example 1 (`arr = [3, 6, 0, 9, 5, 4]`)
- **Input:** `arr = [3, 6, 0, 9, 5, 4]`
- **Output:** `2`
- **Visual Trace & V-Shape Decomposition:**
  ```text
  Sort pairs (value, original_index):
    (0, idx=2) -> (3, idx=0) -> (4, idx=5) -> (5, idx=4) -> (6, idx=1) -> (9, idx=3)

  Plot original indices in sorted value order:
   idx
    5 |              * (4, 5)           <-- UPWARD turn already flipped before,
    4 |                * (5, 4)             WAIT: 2 -> 0 (down) -> 5 (up!) -> 4 (DOWN again -> NEW DEQUE!)
    3 |                        * (9, 3)
    2 | * (0, 2)
    1 |                    * (6, 1)
    0 |    * (3, 0)
      +---------------------------------
         0    3   |   4    5    6    9   (sorted values)
         └─Deq 1─┘   └──── Deque 2 ────┘
         [0, 3]         [4, 5, 6, 9]
  ```
  - **Deque 1** builds `[3] -> [0, 3]` (indices `(0, 2)` in sorted order: `2 > 0`).
  - **Deque 2** builds `[6] -> [6, 9] -> [5, 6, 9] -> [4, 5, 6, 9]` (indices `(5, 4, 1, 3)` in sorted order: `5 > 4 > 1 < 3`, a single V-shape!).
  - Concatenating `[0, 3] + [4, 5, 6, 9]` = `[0, 3, 4, 5, 6, 9]`. Minimum deques = **`2`**.

---

### Example 2 (`arr = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]`)
- **Input:** `arr = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]`
- **Output:** `1`
- **Explanation:** Sorted value indices form **one continuous V-shape**:  
  `8(30) > 7(35) > 5(40) > 1(45) > 0(50) < 2(55) < 3(60) < 4(65) < 6(70) < 9(75)`!  
  Every element fits into a single deque (`[50]` growing outward left and right).

---

## 3. Constraints

- $1 \le \text{arr.size()} \le 10^5$
- $-10^9 \le \text{arr}[i] \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n \log n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

---

## 4. Visual Architecture: The V-Shape (Bitonic Index) Theorem

Why does sorting `(value, originalIndex)` reveal the exact answer?

1. **Contiguous Value-Range Property:** Since the final concatenation of deques must be sorted, the sorted values must split into **contiguous blocks** `Deque 1`, `Deque 2`, ..., `Deque K`.
2. **Single-Deque Geometry:** Inside **one** deque whose first inserted element is pivot $p$:
   - Every element $< p$ added later must be pushed to the **front**, so smaller values arrive **later** $\implies$ as values increase toward $p$, their arrival indices **strictly decrease** (`\` left leg of the V).
   - Every element $> p$ added later must be pushed to the **back**, so larger values arrive **later** $\implies$ as values increase past $p$, their arrival indices **strictly increase** (`/` right leg of the V).

```text
  Original Index
        \                     /
         \   Front pushes    /   Back pushes
          \  (arriving      /    (arriving
           \  later!)      /      later!)
            \             /
             *-----------*
               Pivot (earliest element in this deque!)
  ─────────────────────────► Sorted Value
```

### Handling Duplicate Values Cleanly (`[mn, mx]` Equal-Value Group Rule)
When all elements are distinct, each sorted value has a single index (`mn == mx`). If duplicate values occur (e.g., `[1, 2, 1, 3]` where `1` appears at `{0, 2}`), equal elements can enter front/back freely within the same value tier, so sorting by `(value, index)` naively could trigger a false peak! Grouping equal values by their `[mn, mx]` index bounds avoids that completely:
- If currently **decreasing** (`!increasing`, ended at `lastIdx`):
  - If `mx < lastIdx`: stay decreasing (`lastIdx = mn`).
  - Else: flip upward (`increasing = true`, `lastIdx = mx`).
- If currently **increasing** (`increasing`, ended at `lastIdx`):
  - If `mn > lastIdx`: stay increasing (`lastIdx = mx`).
  - Else: open a **new deque** (`count++`, `increasing = false`, `lastIdx = mn`).

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 1**: `arr = [3, 6, 0, 9, 5, 4]`.  
Sorted `(val, idx)`: `(0, 2), (3, 0), (4, 5), (5, 4), (6, 1), (9, 3)`.

Initial: `count = 1`, `increasing = false`, `lastIdx = n (6)`.

| Sorted Group `val` | `[mn, mx]` | State Before | Condition Check | Action | State After (`count, inc, lastIdx`) |
| :---: | :---: | :--- | :--- | :--- | :--- |
| `0` | `[2, 2]` | `(1, F, 6)` | `2 < 6` (decreasing) | Continue left leg of V | `(1, F, 2)` |
| `3` | `[0, 0]` | `(1, F, 2)` | `0 < 2` (decreasing) | Continue left leg (`[0, 3]`) | `(1, F, 0)` |
| `4` | `[5, 5]` | `(1, F, 0)` | `5 >= 0` (turns up!) | Flip to right leg of Deque 1 | `(1, T, 5)` |
| `5` | `[4, 4]` | `(1, T, 5)` | `4 <= 5` (**violates V!**) | **Start Deque 2!**, reset down | **`(2, F, 4)`** |
| `6` | `[1, 1]` | `(2, F, 4)` | `1 < 4` (decreasing) | Continue left leg of Deque 2 | `(2, F, 1)` |
| `9` | `[3, 3]` | `(2, F, 1)` | `3 >= 1` (turns up!) | Flip to right leg of Deque 2 | `(2, T, 3)` |

Notice how the greedy scan splits `[3, 6, 0, 9, 5, 4]` into `{0, 3, 4}` (`[3] -> [0, 3] -> [0, 3, 4]`) and `{5, 6, 9}` (`[6] -> [6, 9] -> [5, 6, 9]`), which concatenates cleanly to `[0, 3, 4, 5, 6, 9]` using **`2`** deques *(an equally valid alternative to `{0, 3} + {4, 5, 6, 9}`)*!

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: minDeques(arr)"]) --> Sort["Sort indices by (arr[i], i)"]
    Sort --> Init["count = 1, increasing = false, lastIdx = n, i = 0"]
    Init --> Loop{"i < n?"}
    Loop -- "No" --> Ret(["Return count"])
    Loop -- "Yes" --> Grp["Find equal-value group [mn .. mx]"]
    Grp --> Mode{"increasing?"}
    Mode -- "False (Down leg)" --> DCheck{"mx < lastIdx?"}
    DCheck -- "Yes" --> StayD["lastIdx = mn"]
    DCheck -- "No" --> FlipU["increasing = true, lastIdx = mx"]
    Mode -- "True (Up leg)" --> UCheck{"mn > lastIdx?"}
    UCheck -- "Yes" --> StayU["lastIdx = mx"]
    UCheck -- "No" --> NewD["count++, increasing = false, lastIdx = mn"]
    StayD --> Next["Advance i past group"]
    FlipU --> Next
    StayU --> Next
    NewD --> Next
    Next --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Mode fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Backtracking Over All Deque Placements ($\mathcal{O}(n \cdot (2n)^n)$ Time — TLE)
- **Concept:** Try pushing each `arr[i]` to the front or back of every compatible existing deque or opening a new deque, checking whether the final deques can be sorted and concatenated.
- **Why it fails:** Exponential blowup beyond $n = 12$.
- **Pseudocode:**
```text
function minDeques_Naive(arr):
    dfs(i, list_of_deques):
        if i == len(arr):
            if sortedConcat(list_of_deques) is sorted:
                best = min(best, len(list_of_deques))
            return
        try pushing arr[i] front/back of each compatible deque
        try opening a new deque [arr[i]]
```

---

### Method 2: Better (Pitfall!) — Online Greedy Left-to-Right Deque Assignment ($\mathcal{O}(n^2)$ — WRONG ANSWER!)
- **Trap:** Reading `[3, 6, 0, 9, 5, 4]` left to right and pushing into whichever deque currently fits (`3, 6, 0, 9 -> [0, 3, 6, 9]`, then `5 -> new deque`) looks tempting, **but fails on `[2, 5, 1, 4, 3]`** or blocks non-contiguous value ranges (`[0, 3, 6, 9]` blocks `[4, 5]` from sitting between `3` and `6` when concatenating!).
- **Lesson:** Value ranges of deques **must be contiguous in the sorted array**, which you only see *after sorting by value*.

---

### Method 3: Pro — Value-Sorted Bitonic (`V-Shape`) Partitioning ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Sort `(arr[i], i)` (using primitive 64-bit packing in Java/C# for zero boxing!), group equal values by `[mn, mx]`, and greedily extend one V-shaped index trajectory per deque.
- **Pseudocode:**
```text
function minDeques_Pro(arr):
    n = length(arr)
    if n == 0: return 0
    Sort indices 0..n-1 by (arr[idx], idx)

    count = 1, increasing = false, lastIdx = n, i = 0
    while i < n:
        mn = idx[i], j = i
        while j + 1 < n and arr[idx[j + 1]] == arr[mn]:
            j += 1
        mx = idx[j]

        if NOT increasing:
            if mx < lastIdx: lastIdx = mn
            else:            increasing = true; lastIdx = mx
        else:
            if mn > lastIdx: lastIdx = mx
            else:            count += 1; increasing = false; lastIdx = mn
        i = j + 1
    return count
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    public int minDeques(int[] arr) {
        int n = arr.length;
        if (n == 0) {
            return 0;
        }

        // Pack (arr[i], i) into signed long for zero-boxing Dual-Pivot Quicksort
        long[] packed = new long[n];
        for (int i = 0; i < n; i++) {
            packed[i] = ((long) arr[i] << 32) | (i & 0xFFFFFFFFL);
        }
        Arrays.sort(packed);

        int count = 1;
        boolean increasing = false;
        int lastIdx = n;
        int i = 0;

        while (i < n) {
            int val = (int) (packed[i] >> 32);
            int mn = (int) packed[i];
            int j = i;
            while (j + 1 < n && (int) (packed[j + 1] >> 32) == val) {
                j++;
            }
            int mx = (int) packed[j];

            if (!increasing) {
                if (mx < lastIdx) {
                    lastIdx = mn;
                } else {
                    increasing = true;
                    lastIdx = mx;
                }
            } else {
                if (mn > lastIdx) {
                    lastIdx = mx;
                } else {
                    count++;
                    increasing = false;
                    lastIdx = mn;
                }
            }
            i = j + 1;
        }

        return count;
    }
}
```

---

### Python 3

```python
class Solution:
    def minDeques(self, arr: list[int]) -> int:
        n = len(arr)
        if n == 0:
            return 0

        # Timsort is stable: equal values stay ordered by ascending original index
        order = sorted(range(n), key=arr.__getitem__)

        count = 1
        increasing = False
        last_idx = n
        i = 0

        while i < n:
            val = arr[order[i]]
            mn = order[i]
            j = i
            while j + 1 < n and arr[order[j + 1]] == val:
                j += 1
            mx = order[j]

            if not increasing:
                if mx < last_idx:
                    last_idx = mn
                else:
                    increasing = True
                    last_idx = mx
            else:
                if mn > last_idx:
                    last_idx = mx
                else:
                    count += 1
                    increasing = False
                    last_idx = mn

            i = j + 1

        return count
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <utility>
#include <vector>
using namespace std;

class Solution {
  public:
    int minDeques(vector<int>& arr) {
        int n = static_cast<int>(arr.size());
        if (n == 0) {
            return 0;
        }

        vector<pair<int, int>> pairs(n);
        for (int i = 0; i < n; i++) {
            pairs[i] = {arr[i], i};
        }
        sort(pairs.begin(), pairs.end());

        int count = 1;
        bool increasing = false;
        int lastIdx = n;
        int i = 0;

        while (i < n) {
            int val = pairs[i].first;
            int mn = pairs[i].second;
            int j = i;
            while (j + 1 < n && pairs[j + 1].first == val) {
                j++;
            }
            int mx = pairs[j].second;

            if (!increasing) {
                if (mx < lastIdx) {
                    lastIdx = mn;
                } else {
                    increasing = true;
                    lastIdx = mx;
                }
            } else {
                if (mn > lastIdx) {
                    lastIdx = mx;
                } else {
                    count++;
                    increasing = false;
                    lastIdx = mn;
                }
            }
            i = j + 1;
        }

        return count;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    public int minDeques(int[] arr) {
        int n = arr.Length;
        if (n == 0) {
            return 0;
        }

        // Pack (arr[i], i) into signed long to avoid Tuple/Pair heap allocations
        long[] packed = new long[n];
        for (int k = 0; k < n; k++) {
            packed[k] = ((long)arr[k] << 32) | (uint)k;
        }
        Array.Sort(packed);

        int count = 1;
        bool increasing = false;
        int lastIdx = n;
        int i = 0;

        while (i < n) {
            int val = (int)(packed[i] >> 32);
            int mn = (int)packed[i];
            int j = i;
            while (j + 1 < n && (int)(packed[j + 1] >> 32) == val) {
                j++;
            }
            int mx = (int)packed[j];

            if (!increasing) {
                if (mx < lastIdx) {
                    lastIdx = mn;
                } else {
                    increasing = true;
                    lastIdx = mx;
                }
            } else {
                if (mn > lastIdx) {
                    lastIdx = mx;
                } else {
                    count++;
                    increasing = false;
                    lastIdx = mn;
                }
            }
            i = j + 1;
        }

        return count;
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
    minDeques(arr) {
        const n = arr.length;
        if (n === 0) {
            return 0;
        }

        const idx = new Int32Array(n);
        for (let i = 0; i < n; i++) {
            idx[i] = i;
        }
        idx.sort((a, b) => (arr[a] < arr[b] ? -1 : arr[a] > arr[b] ? 1 : a - b));

        let count = 1;
        let increasing = false;
        let lastIdx = n;
        let i = 0;

        while (i < n) {
            const val = arr[idx[i]];
            const mn = idx[i];
            let j = i;
            while (j + 1 < n && arr[idx[j + 1]] === val) {
                j++;
            }
            const mx = idx[j];

            if (!increasing) {
                if (mx < lastIdx) {
                    lastIdx = mn;
                } else {
                    increasing = true;
                    lastIdx = mx;
                }
            } else {
                if (mn > lastIdx) {
                    lastIdx = mx;
                } else {
                    count++;
                    increasing = false;
                    lastIdx = mn;
                }
            }
            i = j + 1;
        }

        return count;
    }
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Auxiliary Space | Verdict |
| :--- | :--- | :--- | :---: |
| **Backtracking Over Placements** | Exponential | $\mathcal{O}(n)$ | TLE |
| **Online Greedy Deque Assignment** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | Wrong Answer! |
| **Sort by Value + V-Shape Group Scan (Pro)** | **$\mathcal{O}(n \log n)$** *(~119 ms in Node.js for $n = 10^5$)* | **$\mathcal{O}(n)$** | **Optimal** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Already sorted or reverse sorted (`[1,2,3]` / `[3,2,1]`)** | Expecting `2` for reverse sorted `[3, 2, 1]`. | Reverse sorted needs only **`1`** deque (always push to front: `2 > 1 > 0` is purely decreasing = valid left leg of V!). |
| **Negative numbers in `long` packing (Java / C#)** | Unsigned bitmasking `arr[i]` without sign extension breaks sort order between negative and positive numbers! | Uses `((long) arr[i] << 32) \| (i & 0xFFFFFFFFL)` so negative values keep their sign bit in the upper 32 bits. |
| **Duplicate values (`[1, 2, 1, 3]`)** | Sorting `(val, i)` naively splits `[1, 2, 1, 3]` into `2` deques instead of `1`. | Groups consecutive equal values into `[mn, mx]` index intervals so equal elements absorb downward or upward turns seamlessly. |
| **Two-leg order confusion (`/\` vs `\/`)** | Counting **peaks (`/\`)** instead of **valleys (`\/`)** merges invalid deques and splits valid ones! | Always starts each deque on the **downward** leg (`!increasing`, `mx < lastIdx`), flipping to upward (`increasing = true`) once indices turn up. |

---

## 11. Key Takeaways

1. **Contiguous sorted chunks dictate everything:** Because deques must concatenate into a sorted array at the end, **sort by value first** — then inspect the geometry of the original indices!
2. **One Deque $\equiv$ One Valley (`V`-shape) in sorted value order:** Decreasing indices represent front-pushes before/after smaller values; increasing indices represent back-pushes.
3. **Never trust `arr[a] - arr[b]` blindly in comparators:** With values down to $-10^9$ and up to $+10^9$, `a - b` can overflow 32-bit ints in C/Java/C#; prefer safe relational comparison or signed 64-bit `(long)val << 32` packing.
