# GeeksforGeeks Problem of the Day: Largest Permutation with Corner Insertions

- **Problem Link:** [GeeksforGeeks - Largest Permutation with Corner Insertions](https://www.geeksforgeeks.org/problems/lexicographically-largest-permutation/1)
- **Difficulty:** Easy
- **Topic Tags:** Arrays, Greedy Algorithm, Deque (Double-Ended Queue), Two Pointers
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Google, Adobe)

---

## 1. Problem Statement

Given an integer array `arr[]` of length $n$, construct a new array `res[]` (initially empty) by iterating through `arr[]` **from left to right** (`i = 0` to `n - 1`).

At step `i`, you **must** insert `arr[i]` at either:
1. The **front** (beginning) of `res[]`, or
2. The **back** (end) of `res[]`.

Return the **lexicographically largest** array `res[]` that can be obtained.

> [!NOTE]
> **What does "Lexicographically Largest" mean?**  
> Comparing two arrays left-to-right at the very first index `k` where they differ (`res1[k] != res2[k]`), the array with the **larger value** at index `k` wins!  
> Also note that `arr[]` can contain **duplicate values** (`1 <= arr[i] <= 10^9`), so `>=` vs `>` tie-breaking matters!

---

## 2. Examples & Visual Explanations

### Example 1 (General Case)
- **Input:** `arr = [3, 1, 2, 4]`
- **Output:** `[4, 3, 1, 2]`
- **Visual:**
  ```text
  Step 0 (3):  [ 3 ]               (initial element)
  Step 1 (1):  [ 3, 1 ]            (1 < 3  -> append to BACK)
  Step 2 (2):  [ 3, 1, 2 ]         (2 < 3  -> append to BACK)
  Step 3 (4):  [ 4, 3, 1, 2 ]      (4 >= 3 -> prepend to FRONT!)
  ```

---

### Example 2 (Multiple Front Promotions)
- **Input:** `arr = [2, 5, 1, 7, 3]`
- **Output:** `[7, 5, 2, 1, 3]`
- **Explanation:** `2` starts (`[2]`), `5 >= 2` goes front (`[5, 2]`), `1 < 5` goes back (`[5, 2, 1]`), `7 >= 5` goes front (`[7, 5, 2, 1]`), `3 < 7` goes back (`[7, 5, 2, 1, 3]`).

---

### Example 3 (Why `>=` Beats `>` on Equal Front Elements!)
- **Input:** `arr = [3, 1, 3]`
- **Output:** `[3, 3, 1]`
- **Comparison:**
  - Using **`arr[i] >= front`** (push front): `3` $\to$ `[3]`, `1` $\to$ `[3, 1]`, `3` $\to$ **`[3, 3, 1]`**
  - Using **`arr[i] > front`** (push back): `3` $\to$ `[3]`, `1` $\to$ `[3, 1]`, `3` $\to$ `[3, 1, 3]`
  - Comparing index `1`: **`3 > 1`** $\implies$ **`[3, 3, 1]`** strictly wins!

---

## 3. Constraints

- $1 \le \text{arr.size()} \le 10^5$
- $1 \le \text{arr}[i] \le 10^9$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$ via Deque *(or $\mathcal{O}(1)$ via Two-Pass Direct Placement!)*

---

## 4. Visual Architecture: The Greedy Invariant (`arr[i] >= curMax`)

Observe two mathematical invariants at step `i`:
1. **Invariant 1 (`front == curMax`):** Because we only push an element to the front when `arr[i] >= curFront`, the front element is ALWAYS the **running maximum** $\max_{0 \le k < i} \text{arr}[k]$.
2. **Invariant 2 (Future Isolation):** Every future element `arr[j]` ($j > i$) can only sit **before** the current block `[0..i]` or **after** it — no future insertion can change the relative order inside `[0..i]`.

Therefore, maximizing the current block lexicographically at every step `i` is globally optimal:
- If `arr[i] >= curFront`: placing `arr[i]` at the **front** produces `[arr[i], curFront, ...]` $\ge$ `[curFront, ..., arr[i]]`.
- If `arr[i] < curFront`: placing `arr[i]` at the **front** would lower position `0` from `curFront` to `arr[i]`, which is strictly worse than appending to the **back**!

### Pro Bonus: $\mathcal{O}(1)$ Auxiliary Space via Two-Pass Split Placement!

Notice every element with `arr[i] >= curMax` sits at the **front** in **reverse arrival order**, while every element `< curMax` sits at the **back** in **normal arrival order**:

```text
  Suppose Pass 1 counts how many elements go to the front (frontCnt):

  res[ 0 ... frontCnt - 1  |  frontCnt ... n - 1 ]
       ◄─── fIdx grows ──     ── bIdx grows ───►
       (front elements in     (back elements in
        reverse order!)        normal order!)
```

This avoids both $\mathcal{O}(n^2)$ `Array.unshift`/`insert(0)` shifts AND any extra `Deque` buffer!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2** (`arr = [2, 5, 1, 7, 3]`):

- **Pass 1 (Count `frontCnt`):** `2` (`cnt=1, max=2`), `5 >= 2` (`cnt=2, max=5`), `1 < 5`, `7 >= 5` (`cnt=3, max=7`), `3 < 7` $\implies$ `frontCnt = 3`.
- **Pass 2 (`fIdx = 2`, `bIdx = 3`):**

| `i` | `arr[i]` | `arr[i] >= curMax`? | Placement | `curMax` After | `res[0..4]` State |
| :-: | :-: | :---: | :--- | :-: | :--- |
| `0` | `2` | Initial | `res[2] = 2`, `fIdx = 1` | `2` | `[ _,  _,  2,  _,  _ ]` |
| `1` | `5` | Yes (`5 >= 2`) | `res[1] = 5`, `fIdx = 0` | `5` | `[ _,  5,  2,  _,  _ ]` |
| `2` | `1` | No (`1 < 5`) | `res[3] = 1`, `bIdx = 4` | `5` | `[ _,  5,  2,  1,  _ ]` |
| `3` | `7` | Yes (`7 >= 5`) | `res[0] = 7`, `fIdx = -1` | `7` | `[ 7,  5,  2,  1,  _ ]` |
| `4` | `3` | No (`3 < 7`) | `res[4] = 3`, `bIdx = 5` | `7` | **`[ 7,  5,  2,  1,  3 ]`** |

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: largestPermutation(arr)"]) --> Init["frontCnt = 1, curMax = arr[0]<br/>Pass 1: count elements with arr[i] >= curMax"]
    Init --> Alloc["Allocate res[0..n-1]<br/>fIdx = frontCnt - 1, bIdx = frontCnt<br/>res[fIdx--] = arr[0], curMax = arr[0], i = 1"]
    Alloc --> Loop{"i < n?"}
    Loop -- "No" --> Ret(["Return res"])
    Loop -- "Yes" --> Cmp{"arr[i] >= curMax?"}
    Cmp -- "Yes (Front)" --> PutF["curMax = arr[i]<br/>res[fIdx--] = arr[i]"]
    Cmp -- "No (Back)" --> PutB["res[bIdx++] = arr[i]"]
    PutF --> Next["i = i + 1"]
    PutB --> Next
    Next --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Cmp fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Try All $2^{n-1}$ Front/Back Choices ($\mathcal{O}(n \cdot 2^n)$ Time — TLE)
- **Concept:** Recursively branch at every index `i = 1..n-1` into `[arr[i]] + cur` and `cur + [arr[i]]`, taking the lexicographical maximum at `i == n`.
- **Why it fails:** Exponential $2^{n-1}$ blowup (**TLE** beyond $n = 20$).
- **Pseudocode:**
```text
function largestPermutation_Naive(arr):
    function dfs(i, cur):
        if i == len(arr): return cur
        opt1 = dfs(i + 1, [arr[i]] + cur)
        opt2 = dfs(i + 1, cur + [arr[i]])
        return maxLex(opt1, opt2)
    return dfs(1, [arr[0]])
```

---

### Method 2: Better (Pitfall Warning!) — Greedy Prepend on `ArrayList` / `Vector` (`insert(0, x)`) ($\mathcal{O}(n^2)$ Time — TLE)
- **Concept:** Apply the greedy `arr[i] >= front` rule, but prepend using dynamic array front-insertion (`res.add(0, x)` / `res.insert(0, x)` / `res.unshift(x)`).
- **Why it fails:** On strictly increasing input `[1, 2, ..., 100000]`, every insertion shifts all previous elements right $\implies n(n - 1)/2 \approx 5 \times 10^9$ shifts (**TLE**)!
- **Pseudocode:**
```text
function largestPermutation_ArrayShift(arr):
    res = [arr[0]]
    for i from 1 to len(arr) - 1:
        if arr[i] >= res[0]: res.insertAt(0, arr[i])   // O(n) shift!
        else: res.append(arr[i])
    return res
```

---

### Method 3: Pro — Deque (`ArrayDeque` / `collections.deque`) ($\mathcal{O}(n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Use a true double-ended queue so both front and back insertions run in $\mathcal{O}(1)$.
- **Pseudocode:**
```text
function largestPermutation_Deque(arr):
    dq = deque([arr[0]])
    for i from 1 to len(arr) - 1:
        if arr[i] >= dq.front(): dq.pushFront(arr[i])
        else: dq.pushBack(arr[i])
    return list(dq)
```

---

### Method 4: Ultra-Pro — Two-Pass Direct Placement ($\mathcal{O}(n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **The Key Optimization:** Count `frontCnt` in Pass 1 (`arr[i] >= curMax`), then place every element directly into its exact final slot inside the output array in Pass 2 — zero `Deque` allocation and zero front shifts!
- **Pseudocode:**
```text
function largestPermutation_Pro(arr):
    n = length(arr)
    frontCnt = 1, curMax = arr[0]
    for i from 1 to n - 1:
        if arr[i] >= curMax:
            curMax = arr[i]
            frontCnt += 1

    res = array of size n
    fIdx = frontCnt - 1, bIdx = frontCnt
    res[fIdx--] = arr[0]; curMax = arr[0]
    for i from 1 to n - 1:
        if arr[i] >= curMax:
            curMax = arr[i]
            res[fIdx--] = arr[i]
        else:
            res[bIdx++] = arr[i]
    return res
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayDeque;
import java.util.ArrayList;

class Solution {
    public ArrayList<Integer> largestPermutation(int[] arr) {
        int n = arr.length;
        if (n == 0) {
            return new ArrayList<>();
        }

        // ArrayDeque supports O(1) insertion at both ends
        ArrayDeque<Integer> dq = new ArrayDeque<>(n);
        dq.addFirst(arr[0]);

        for (int i = 1; i < n; i++) {
            // >= ensures duplicate maxima sit at the front rather than behind smaller elements
            if (arr[i] >= dq.peekFirst()) {
                dq.addFirst(arr[i]);
            } else {
                dq.addLast(arr[i]);
            }
        }

        return new ArrayList<>(dq);
    }
}
```

---

### Python 3

```python
from collections import deque


class Solution:
    def largestPermutation(self, arr: list[int]) -> list[int]:
        if not arr:
            return []

        dq = deque([arr[0]])
        for i in range(1, len(arr)):
            # Non-strict >= pushes ties to the front to maximize lexicographical prefix
            if arr[i] >= dq[0]:
                dq.appendleft(arr[i])
            else:
                dq.append(arr[i])

        return list(dq)
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    vector<int> largestPermutation(vector<int> &arr) {
        int n = static_cast<int>(arr.size());
        if (n == 0) {
            return {};
        }

        // Pass 1: count how many elements get promoted to the front
        int frontCnt = 1;
        int curMax = arr[0];
        for (int i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                frontCnt++;
            }
        }

        // Pass 2: write directly into output vector (O(1) auxiliary space!)
        vector<int> res(n);
        int fIdx = frontCnt - 1;
        int bIdx = frontCnt;

        res[fIdx--] = arr[0];
        curMax = arr[0];
        for (int i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                res[fIdx--] = arr[i];
            } else {
                res[bIdx++] = arr[i];
            }
        }

        return res;
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

class Solution {
    public List<int> largestPermutation(int[] arr) {
        int n = arr.Length;
        if (n == 0) {
            return new List<int>();
        }

        // Pass 1: count elements placed at the front
        int frontCnt = 1;
        int curMax = arr[0];
        for (int i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                frontCnt++;
            }
        }

        // Pass 2: direct index placement avoids LinkedList node allocations
        int[] buf = new int[n];
        int fIdx = frontCnt - 1;
        int bIdx = frontCnt;

        buf[fIdx--] = arr[0];
        curMax = arr[0];
        for (int i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                buf[fIdx--] = arr[i];
            } else {
                buf[bIdx++] = arr[i];
            }
        }

        return new List<int>(buf);
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number[]} arr
 * @returns {number[]}
 */

class Solution {
    largestPermutation(arr) {
        const n = arr.length;
        if (n <= 1) {
            return [...arr];
        }

        // Pass 1: count elements promoted to the front (>= running max)
        let frontCnt = 1;
        let curMax = arr[0];
        for (let i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                frontCnt++;
            }
        }

        // Pass 2: fill output array directly (avoids O(n^2) Array.unshift shifts)
        const res = new Array(n);
        let fIdx = frontCnt - 1;
        let bIdx = frontCnt;

        res[fIdx--] = arr[0];
        curMax = arr[0];
        for (let i = 1; i < n; i++) {
            if (arr[i] >= curMax) {
                curMax = arr[i];
                res[fIdx--] = arr[i];
            } else {
                res[bIdx++] = arr[i];
            }
        }

        return res;
    }
}
```

---

## 9. Complexity Breakdown

| Method | Time Complexity | Auxiliary Space *(excl. output)* | Passes $n = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Naive $2^{n-1}$ Branching** | $\mathcal{O}(n \cdot 2^n)$ | $\mathcal{O}(n)$ | No (TLE) |
| **Array Front-Shift (`insert(0)`)** | $\mathcal{O}(n^2)$ | $\mathcal{O}(1)$ | No (TLE on sorted input) |
| **Deque (`ArrayDeque` / `deque`)** | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | Yes |
| **Two-Pass Direct Placement (Pro)** | **$\mathcal{O}(n)$** | **$\mathcal{O}(1)$** *(C++ / JS)* | **Yes (~2.6 ms in Node.js)** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Strict `>` vs Non-Strict `>=` on duplicates (`[3, 1, 3]`)** | Using `arr[i] > curFront` appends the second `3` to the back (`[3, 1, 3] < [3, 3, 1]`). | Always checks **`>=`** so equal maxima move to the front! |
| **Using `unshift()` / `insert(0)`** | Hidden $\mathcal{O}(n)$ shift per element turns $\mathcal{O}(n)$ logic into $\mathcal{O}(n^2)$ TLE on ascending arrays. | Uses `ArrayDeque` / `collections.deque` or Two-Pass direct placement (`res[fIdx--]`). |
| **Strictly decreasing array (`[4, 3, 2, 1]`)** | `frontCnt = 1`, `fIdx = 0`, `bIdx = 1` — must keep `arr[0]` at index `0` and all others at `1..n-1`. | Sets `res[0] = 4`, `bIdx` fills `[3, 2, 1]` $\implies$ `[4, 3, 2, 1]`. |
| **Single element (`[10]`)** | Off-by-one loop bounds or empty output. | Safely returns `[10]`. |

---

## 11. Key Takeaways

1. **Future insertions never rearrange the current middle:** Because elements only attach to the outer corners, maximizing `[0..i]` greedily at step `i` is always globally optimal.
2. **Non-strict `>=` breaks duplicate ties optimally:** Putting `arr[i] == curFront` at the front pulls identical large values ahead of smaller interior elements.
3. **Avoid $\mathcal{O}(n)$ `insert(0)` traps:** Use `collections.deque` / `ArrayDeque` or Two-Pass Direct Placement for guaranteed $\mathcal{O}(n)$ performance!
