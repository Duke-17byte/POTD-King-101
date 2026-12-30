# GeeksforGeeks Problem of the Day: Bridge and Torch

- **Problem Link:** [GeeksforGeeks - Bridge and Torch Problem](https://www.geeksforgeeks.org/problems/bridge-and-torch-problem/1)
- **Difficulty:** Medium
- **Topic Tags:** Greedy, Sorting, Math, Puzzle, Dynamic Programming
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Goldman Sachs)

---

## 1. Problem Statement

You are given an integer array `times[]` of length $n$, where `times[i]` represents the number of minutes person `i` takes to cross a rickety bridge at night. Everyone starts on the **left bank** with **one torch**, and all $n$ people must reach the **right bank** under these exact rules:
1. At most **2 people** can cross the bridge at the same time.
2. Every crossing (forward or return) requires someone to **carry the torch** (the torch cannot be thrown).
3. When two people cross together, their crossing takes `max(times[i], times[j])` minutes (the pace of the **slower** person).

Return the **minimum total time** required for everyone to cross to the right bank.

---

## 2. Examples & Visual Explanations

### Example 1 (`times = [1, 2, 5, 10]`)
- **Input:** `times = [1, 2, 5, 10]`
- **Output:** `17`
- **Visual Crossing Timeline (Strategy B — Pair Slowest Together):**
  ```text
  Left Bank         Bridge (Torch)        Right Bank        Time
  ───────────────────────────────────────────────────────────────
  [1, 2, 5, 10] ──► (1 & 2) cross ──────► [1, 2]             +2
  [5, 10]       ◄── (1) returns ───────── [2]                +1
  [1, 5, 10]    ──► (5 & 10) cross ─────► [2, 5, 10]        +10
  [1]           ◄── (2) returns ───────── [5, 10]            +2
  [1, 2]        ──► (1 & 2) cross ──────► [1, 2, 5, 10]      +2
  ───────────────────────────────────────────────────────────────
  Total Time = 2 + 1 + 10 + 2 + 2 = 17  (beats naive 10+1+5+1+2 = 19!)
  ```

---

### Example 2 (`times = [1, 10, 11, 12]`)
- **Input:** `times = [1, 10, 11, 12]`
- **Output:** `35`
- **Why Strategy B Fails Here (`2 * t[1] = 20 > t[0] + t[m-2] = 1 + 11 = 12`):**
  ```text
  Strategy A (Fastest '1' escorts each slow person individually):
    1 & 12 cross (+12), 1 returns (+1), 1 & 11 cross (+11), 1 returns (+1), 1 & 10 cross (+10)
    Total = 12 + 1 + 11 + 1 + 10 = 35!

  Strategy B (Two fastest shuttling):
    1 & 10 cross (+10), 1 returns (+1), 11 & 12 cross (+12), 10 returns (+10), 1 & 10 cross (+10)
    Total = 10 + 1 + 12 + 10 + 10 = 43  (much worse!)
  ```
- **Takeaway:** You **must** compare both strategies at each step—neither strategy dominates every input!

---

### Example 3 (`times = [1, 2, 5, 8]`)
- **Input:** `times = [1, 2, 5, 8]`
- **Output:** `15`
- **Explanation:** `1 & 2` (`+2`) $\to$ `1` returns (`+1`) $\to$ `5 & 8` (`+8`) $\to$ `2` returns (`+2`) $\to$ `1 & 2` (`+2`) $\implies 15$.

---

## 3. Constraints & Scale Analysis

- $1 \le \text{times.size()} \le 10^5$
- $1 \le \text{times}[i] \le 10^4$
- **Expected Time Complexity:** $\mathcal{O}(n \log n)$ (dominated by sorting)
- **Expected Auxiliary Space:** $\mathcal{O}(1)$ (iterative reduction, no recursion stack)

> [!TIP]
> **Notice Why Iterative Beats Recursion Here:**  
> When $n = 10^5$, a recursive `solve(m - 2)` makes $50{,}000$ recursive calls—enough to cause a **StackOverflowError** in Java/C# or hit Python's default recursion limit (`1000`). A simple `while (m > 3)` loop runs in $\mathcal{O}(1)$ auxiliary space with zero stack risk.

---

## 4. Visual Architecture: The Two-Strategy Reduction

Sort `times` in ascending order so $t_0 \le t_1 \le \dots \le t_{n-1}$.  
Assume `m` people ($t_0 \dots t_{m-1}$) currently stand on the left bank with the torch.

### Base Cases (`m <= 3`)
- **`m == 1`:** Only `t[0]` crosses $\implies$ cost = **`t[0]`**.
- **`m == 2`:** `t[0]` and `t[1]` cross together $\implies$ cost = **`t[1]`**.
- **`m == 3`:** `t[0]` escorts `t[2]` (`+t[2]`), returns (`+t[0]`), then crosses with `t[1]` (`+t[1]`) $\implies$ cost = **`t[0] + t[1] + t[2]`**.

### Inductive Step (`m >= 4`): Move the Two Slowest (`t[m-2]`, `t[m-1]`)
To eliminate the two slowest people cleanly (leaving `0 .. m - 3` and the torch back on the left), only two plans can ever be optimal:

```text
  Goal: Move slowest pair (A = t[m-2], B = t[m-1]) permanently to right bank
        while returning torch + remaining (0 .. m-3) to left bank.

  ┌─────────────────────────────┐         ┌──────────────────────────────┐
  │   Strategy A (Solo Ferry)   │         │   Strategy B (Dual Ferry)    │
  ├─────────────────────────────┤         ├──────────────────────────────┤
  │ 1. (0, B) cross   :  +B     │         │ 1. (0, 1) cross   :  +t[1]   │
  │ 2. (0) returns    :  +t[0]  │         │ 2. (0) returns    :  +t[0]   │
  │ 3. (0, A) cross   :  +A     │         │ 3. (A, B) cross   :  +B      │
  │ 4. (0) returns    :  +t[0]  │         │ 4. (1) returns    :  +t[1]   │
  ├─────────────────────────────┤         ├──────────────────────────────┤
  │ Cost = 2*t[0] + A + B       │         │ Cost = t[0] + 2*t[1] + B     │
  └─────────────────────────────┘         └──────────────────────────────┘
```

Comparing them gives the exact crossover condition:
$$\text{Cost}_A < \text{Cost}_B \iff t_0 + t_{m-2} < 2 t_1$$
Taking `min(Cost_A, Cost_B)` and setting `m -= 2` repeats until $m \le 3$.

---

## 5. Flowchart of Optimal $\mathcal{O}(n \log n)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: minTime(times)"]) --> Sort["Sort times[] ascending; m = n, total = 0"]
    Sort --> Loop{"m > 3?"}
    Loop -- "Yes" --> Calc["opt1 = 2 * times[0] + times[m-2] + times[m-1]; opt2 = times[0] + 2 * times[1] + times[m-1]"]
    Calc --> AddMin["total += min(opt1, opt2); m -= 2"] --> Loop
    Loop -- "No" --> B3{"m == 3?"}
    B3 -- "Yes" --> R3["total += times[0] + times[1] + times[2]"] --> Ret(["Return total"])
    B3 -- "No" --> B2{"m == 2?"}
    B2 -- "Yes" --> R2["total += times[1]"] --> Ret
    B2 -- "No (m == 1)" --> R1["total += times[0]"] --> Ret

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style AddMin fill:#6A1B9A,stroke:#4A148C,color:#fff
    style R3 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R2 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style R1 fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Let's trace **`times = [1, 2, 5, 8, 10]`** ($n = 5$):

| Iteration | Remaining `m` | Slowest Pair `(A, B)` | Strategy A (`2*1 + A + B`) | Strategy B (`1 + 2*2 + B`) | Chosen Cost | Running `total` |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | `5` | `(8, 10)` | `2 + 8 + 10 = 20` | `1 + 4 + 10 = 15` | **`15` (B)** | `15` |
| Base | `3` | `[1, 2, 5]` remain | Base `m == 3`: `1 + 2 + 5` | — | **`8`** | **`23`** |

Wait—let's verify the actual 23-minute crossing schedule for `[1, 2, 5, 8, 10]`:
- `1 & 2` cross (`+2`), `1` returns (`+1`), `8 & 10` cross (`+10`), `2` returns (`+2`) $\implies 15$ (people `1, 2, 5` remain!).
- `1 & 5` cross (`+5`), `1` returns (`+1`), `1 & 2` cross (`+2`) $\implies +8 \implies$ **`23`** total!

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — State-Space Bitmask Dijkstra ($\mathcal{O}(n^2 \cdot 2^n)$ Time, $\mathcal{O}(2^n)$ Space)
- **Concept:** Encode the system state as `(leftBankMask, torchSide)`. Use Dijkstra's shortest path algorithm to explore every legal crossing (1 or 2 people left $\to$ right when torch is left; 1 person right $\to$ left when torch is right) until `(0, right)` is reached.
- **Why it is suboptimal:** Only works for tiny $n \le 15$; explodes on $n = 10^5$.
- **Pseudocode:**
```text
function minTime_Naive(times):
    n = len(times)
    start = ((1 << n) - 1, LEFT)
    goal = (0, RIGHT)
    dist[start] = 0
    pq = MinHeap((0, start))

    while pq not empty:
        (cost, (mask, side)) = pq.pop()
        if (mask, side) == goal: return cost
        if side == LEFT:
            for each subset S of 1 or 2 people present in mask:
                relax(mask ^ S, RIGHT, cost + maxTime(S))
        else:
            rightMask = ((1 << n) - 1) ^ mask
            for each person p in rightMask:
                relax(mask | (1 << p), LEFT, cost + times[p])
```

---

### Method 2: Better — Sort + Top-Down Recursive Reduction ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **Improvement:** Sort `times` ascending and compute the minimum cost recursively by choosing `min(Strategy A, Strategy B)` for `m > 3`.
- **Trade-off:** Clean recurrence, **but** consumes $\mathcal{O}(n)$ stack frames ($50{,}000$ deep for $n = 10^5$).
- **Pseudocode:**
```text
function solve(times, m):
    if m == 1: return times[0]
    if m == 2: return times[1]
    if m == 3: return times[0] + times[1] + times[2]
    opt1 = 2 * times[0] + times[m - 2] + times[m - 1]
    opt2 = times[0] + 2 * times[1] + times[m - 1]
    return min(opt1, opt2) + solve(times, m - 2)
```

---

### Method 3: Pro — Sort + Iterative Greedy Loop ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(1)$ Auxiliary Space)
- **The Key Optimization:** Replace recursion with an iterative `while (m > 3)` loop that reduces `m` by `2` in place, achieving $\mathcal{O}(n \log n)$ time and $\mathcal{O}(1)$ extra space safely up to $n = 10^5$.
- **Pseudocode:**
```text
function minTime_Pro(times):
    sort(times)
    total = 0
    m = len(times)

    while m > 3:
        opt1 = 2 * times[0] + times[m - 2] + times[m - 1]
        opt2 = times[0] + 2 * times[1] + times[m - 1]
        total += min(opt1, opt2)
        m -= 2

    if m == 3: total += times[0] + times[1] + times[2]
    else if m == 2: total += times[1]
    else if m == 1: total += times[0]

    return total
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    public int minTime(int[] times) {
        // Step 1: Sort individual crossing times in ascending order
        // so times[0] is fastest, times[1] is second-fastest, and times[m-1] is slowest
        Arrays.sort(times);

        int n = times.length;
        int totalTime = 0;
        int m = n; // Number of people still waiting on the left bank

        // Step 2: Greedily move the two slowest remaining people (m-2 and m-1) each round
        while (m > 3) {
            // Strategy A: Fastest person (times[0]) shuttles m-1 and m-2 individually
            int opt1 = 2 * times[0] + times[m - 2] + times[m - 1];

            // Strategy B: Fastest two (times[0], times[1]) coordinate so m-2 and m-1 cross together
            int opt2 = times[0] + 2 * times[1] + times[m - 1];

            // Pick the cheaper shuttle scheme and reduce remaining people by 2
            totalTime += Math.min(opt1, opt2);
            m -= 2;
        }

        // Step 3: Handle remaining base case (1, 2, or 3 people left on the left bank)
        if (m == 3) {
            totalTime += times[0] + times[1] + times[2];
        } else if (m == 2) {
            totalTime += times[1];
        } else if (m == 1) {
            totalTime += times[0];
        }

        // Step 4: Return minimum total crossing time
        return totalTime;
    }
}
```

---

### Python 3

```python
class Solution:
    def minTime(self, times: list[int]) -> int:
        # Step 1: Sort crossing times ascending so fastest people are at indices 0 and 1
        times.sort()

        total_time = 0
        m = len(times)  # Remaining people on the starting side

        # Step 2: Iteratively settle the slowest pair (m - 2, m - 1) while >= 4 remain
        while m > 3:
            # Strategy A: times[0] escorts times[m-1], returns, escorts times[m-2], returns
            opt1 = 2 * times[0] + times[m - 2] + times[m - 1]

            # Strategy B: times[0] & times[1] cross, times[0] returns, slowest pair crosses, times[1] returns
            opt2 = times[0] + 2 * times[1] + times[m - 1]

            total_time += opt1 if opt1 < opt2 else opt2
            m -= 2

        # Step 3: Add exact cost for the remaining <= 3 people
        if m == 3:
            total_time += times[0] + times[1] + times[2]
        elif m == 2:
            total_time += times[1]
        elif m == 1:
            total_time += times[0]

        # Step 4: Return the minimum total minutes
        return total_time
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
  public:
    int minTime(vector<int>& times) {
        // Step 1: Sort crossing times ascending to identify fastest pair and slowest pair
        sort(times.begin(), times.end());

        int m = static_cast<int>(times.size());
        int totalTime = 0;

        // Step 2: Repeatedly move the slowest two people (m-2, m-1) using the optimal shuttle plan
        while (m > 3) {
            // Strategy A: Fastest person escorts both slowest one at a time
            int opt1 = 2 * times[0] + times[m - 2] + times[m - 1];

            // Strategy B: Two fastest shuttle the torch while slowest two cross together
            int opt2 = times[0] + 2 * times[1] + times[m - 1];

            totalTime += min(opt1, opt2);
            m -= 2;
        }

        // Step 3: Resolve remaining base case for 1, 2, or 3 people
        if (m == 3) {
            totalTime += times[0] + times[1] + times[2];
        } else if (m == 2) {
            totalTime += times[1];
        } else if (m == 1) {
            totalTime += times[0];
        }

        // Step 4: Return minimum total crossing time
        return totalTime;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    public int minTime(int[] times) {
        // Step 1: Sort crossing times ascending so slowest people stand at the right end
        Array.Sort(times);

        int m = times.Length;
        int totalTime = 0;

        // Step 2: Iteratively pair off the two slowest remaining people until <= 3 remain
        while (m > 3) {
            // Strategy A: times[0] alone escorts times[m-1] and times[m-2]
            int opt1 = 2 * times[0] + times[m - 2] + times[m - 1];

            // Strategy B: times[0] and times[1] cooperate so slowest pair crosses together
            int opt2 = times[0] + 2 * times[1] + times[m - 1];

            totalTime += Math.Min(opt1, opt2);
            m -= 2;
        }

        // Step 3: Base cases for m = 1, 2, or 3 people
        if (m == 3) {
            totalTime += times[0] + times[1] + times[2];
        } else if (m == 2) {
            totalTime += times[1];
        } else if (m == 1) {
            totalTime += times[0];
        }

        // Step 4: Return minimum time for all people to cross
        return totalTime;
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number[]} times
     * @returns {number}
     */
    minTime(times) {
        // Step 1: Sort numerically in ascending order (numeric comparator avoids lexicographic sorting!)
        times.sort((a, b) => a - b);

        let m = times.length;
        let totalTime = 0;

        // Step 2: Move the two slowest remaining people (m-2, m-1) each step while m > 3
        while (m > 3) {
            // Strategy A: Fastest person escorts both slow individuals one by one
            const opt1 = 2 * times[0] + times[m - 2] + times[m - 1];

            // Strategy B: Two fastest shuttle the torch so slowest pair crosses together
            const opt2 = times[0] + 2 * times[1] + times[m - 1];

            totalTime += Math.min(opt1, opt2);
            m -= 2;
        }

        // Step 3: Add base-case crossing time for the final 1, 2, or 3 people
        if (m === 3) {
            totalTime += times[0] + times[1] + times[2];
        } else if (m === 2) {
            totalTime += times[1];
        } else if (m === 1) {
            totalTime += times[0];
        }

        // Step 4: Return minimum total crossing time
        return totalTime;
    }
}
```

---

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}(n \log n)$ | Sorting `times[]` takes $\mathcal{O}(n \log n)$; the greedy reduction loop runs $\lfloor (n - 2)/2 \rfloor$ $\mathcal{O}(1)$ iterations. |
| **Space Complexity** | $\mathcal{O}(1)$ auxiliary | In-place iterative scan uses constant extra memory beyond the sorting stack ($\mathcal{O}(\log n)$). |

---

## 10. Edge Cases & Common Pitfalls

1. **JavaScript `Array.prototype.sort()` Without a Comparator:**
   - **Pitfall:** Calling `times.sort()` sorts numbers lexicographically (`[10, 2]` stays `[10, 2]`!).
   - **Fix:** Always pass `(a, b) => a - b`.
2. **Assuming Strategy B Is Always Optimal:**
   - **Counterexample:** `[1, 10, 11, 12]` gives `35` under Strategy A vs `43` under Strategy B.
   - **Fix:** Always take `min(opt1, opt2)`.
3. **Handling Small Base Cases (`n = 1, 2, 3`):**
   - **Pitfall:** Entering the `while (m > 3)` body or forgetting `m == 1`.
   - **Fix:** Explicitly handle `m == 3`, `m == 2`, and `m == 1` after the loop.
4. **Duplicate Crossing Times:**
   - **Check:** `[4, 4, 4, 4]` evaluates `opt1 = 16`, `opt2 = 16`, remaining `m = 2` (`+4`) $\implies 20$, matching exact state-space Dijkstra.

---

## 11. Key Takeaways & Interview Tips

- **Why Can't Only Strategy A or Only Strategy B Work?** Compare the difference: $t_0 + t_{m-2} < 2 t_1$. When the second-fastest person ($t_1$) is much slower than the fastest ($t_0$) relative to the slower end, using $t_1$ as a return shuttle costs too much (`2 * t[1]`).
- Mentioning **why recursion risks stack overflow at $n = 10^5$** and immediately writing the clean **`while (m > 3)` iterative loop** demonstrates production-ready thinking in interviews.
