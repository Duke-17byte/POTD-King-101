# Minimum Cost to Divide Array Into Subarrays (LeetCode 3500)

> **Date:** 18-12-2026  
> **Difficulty:** Hard  
> **Platform:** LeetCode (POTD)  
> **Link:** [Minimum Cost to Divide Array Into Subarrays](https://leetcode.com/problems/minimum-cost-to-divide-array-into-subarrays/description/?envType=daily-question&envId=2026-12-18)  
> **Topics:** `Array` · `Prefix Sum` · `Dynamic Programming` · `Convex Hull Trick (CHT)` · `Monotonic Deque`  
> **Optimal Complexity:** $\mathcal{O}(N)$ Time · $\mathcal{O}(N)$ Space

---

## 1. Problem Statement

You are given two integer arrays `nums` and `cost` of equal length $N$, and an integer `k`.

You must partition `nums` into one or more **contiguous, non-empty** subarrays. If the $t$-th subarray (using **1-based** order $t = 1, 2, \dots$) spans indices `[l..r]`, its cost is:

$$\text{SubarrayCost}(l, r, t) = \left(\sum_{x=0}^{r} \text{nums}[x] + k \cdot t\right) \times \left(\sum_{x=l}^{r} \text{cost}[x]\right)$$

Notice two key properties:
1. The first factor sums `nums` **from index `0` all the way to `r`** (the global prefix sum up to the subarray's right end!), plus $k \cdot t$.
2. The second factor sums `cost` only **over `[l..r]`**.

Return the **minimum total cost** across all valid partitions.

---

## 2. Examples & Visual Walkthroughs

### Example 1

**Input:** `nums = [3, 1, 4]`, `cost = [4, 6, 6]`, `k = 1`  
**Output:** `110`

```text
Partition:  [ 3, 1 ]  |  [ 4 ]
             t = 1        t = 2

Subarray 1 [0..1]: ( (3 + 1) + 1 * 1 ) * (4 + 6) =  5 * 10 =  50
Subarray 2 [2..2]: ( (3 + 1 + 4) + 1 * 2 ) * 6   = 10 *  6 =  60
                                                    Total  = 110
```

Now look at the **Suffix-Shift Perspective** on the exact same partition (`splits at l = 0 and l = 2`):
- Split at `0` adds $k \cdot (4 + 6 + 6) = 1 \cdot 16 = 16$ across `[0..2]`.
- Split at `2` adds another $k \cdot (6) = 1 \cdot 6 = 6$ across `[2..2]`.
- Remaining `nums`-prefix terms: `(3+1)*(4+6) + (3+1+4)*6 = 40 + 48 = 88`.
- Total = $88 + 16 + 6 = 110$! **Same total — without tracking $t$ at all!**

---

### Example 2

**Input:** `nums = [4, 8, 5, 1, 14, 2, 2, 12, 1]`, `cost = [7, 2, 8, 4, 2, 2, 1, 1, 2]`, `k = 7`  
**Output:** `985`

Optimal division: `[4, 8, 5, 1]`, `[14, 2, 2]`, `[12, 1]`
- Subarray 1 (`[0..3]`): `(18 + 7*1) * (7 + 2 + 8 + 4) = 25 * 21 = 525`
- Subarray 2 (`[4..6]`): `(36 + 7*2) * (2 + 2 + 1) = 50 * 5 = 250`
- Subarray 3 (`[7..8]`): `(49 + 7*3) * (1 + 2) = 70 * 3 = 210`
- Total = `525 + 250 + 210 = 985`.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array Length ($N$) | $1 \le N \le 1000$ | $\mathcal{O}(N^2)$ Suffix DP passes easily, while **Convex Hull Trick (CHT)** reaches true **$\mathcal{O}(N)$ Time** (handles even $N = 10^5$!). |
| Element Values | $1 \le \text{nums}[i], \text{cost}[i], k \le 1000$ | Both prefix sum arrays $P_{\text{nums}}$ and $P_{\text{cost}}$ are **strictly increasing**! That makes CHT slopes & queries strictly monotonic! |
| Answer Magnitude | Up to $\approx 5.3 \times 10^{11}$ (and CHT cross-products $\le 2 \times 10^{18}$) | Use 64-bit `long` / `long long` everywhere; in JavaScript / TypeScript, use `BigInt` for the exact CHT cross-product check (`> 2^53`). |

---

## 4. Visual Architecture & Mathematical Derivation

### Trick 1: Eliminate the Subarray Counter `t` (From $\mathcal{O}(N^3)$ to $\mathcal{O}(N^2)$)

Consider any partition into $m$ subarrays $[l_1..r_1], [l_2..r_2], \dots, [l_m..r_m]$. Look at how many times $k$ multiplies `cost[x]` inside the $t$-th subarray:
- Subarray 1 pays `1 * k * sum(cost[l_1..r_1])`
- Subarray 2 pays `2 * k * sum(cost[l_2..r_2])`
- ...
- Subarray `t` pays `t * k * sum(cost[l_t..r_t])`

Instead of charging `t * k` on `[l_t..r_t]`, **every split starting at $l_t$ charges `+k` across the entire remaining suffix `[l_t .. n - 1]`**:

$$\sum_{t=1}^{m} t \cdot k \sum_{x=l_t}^{r_t} \text{cost}[x] \;=\; \sum_{t=1}^{m} k \sum_{x=l_t}^{n-1} \text{cost}[x] \;=\; \sum_{t=1}^{m} k \cdot \big(P_c[n] - P_c[l_t]\big)$$

Let $P_n[r] = \sum_{x=0}^{r-1} \text{nums}[x]$ and $P_c[r] = \sum_{x=0}^{r-1} \text{cost}[x]$. Defining $\text{dp}[i]$ as the minimum cost to partition the suffix `[i .. n - 1]` (charging the $+k$ suffix contribution for the split starting at `i`) with $\text{dp}[n] = 0$:

$$\text{dp}[i] = \min_{i < r \le n} \Big( P_n[r] \cdot \big(P_c[r] - P_c[i]\big) + k \cdot \big(P_c[n] - P_c[i]\big) + \text{dp}[r] \Big)$$

---

### Trick 2: Convex Hull Trick (From $\mathcal{O}(N^2)$ to $\mathcal{O}(N)$!)

Factor out the terms that depend only on `i`:

$$\text{dp}[i] = k \cdot \big(P_c[n] - P_c[i]\big) + \min_{i < r \le n} \Big( \underbrace{\big(-P_n[r]\big)}_{m_r} \cdot \underbrace{P_c[i]}_{x_i} + \underbrace{\big(P_n[r] \cdot P_c[r] + \text{dp}[r]\big)}_{b_r} \Big)$$

Look at the monotonicity when we iterate **`i` backward from `n - 1` down to `0`**:
1. **Slopes $m_r = -P_n[r]$ strictly INCREASE** as $r$ goes from $n$ down to $1$ (because `nums[x] >= 1` $\implies P_n$ decreases as $r$ decreases $\implies -P_n[r]$ increases!).
2. **Query points $x_i = P_c[i]$ strictly DECREASE** as $i$ goes from $n - 1$ down to $0$ (because `cost[x] >= 1` $\implies P_c[i]$ decreases!).

```text
  Lower Envelope with Increasing Slopes (m1 < m2 < m3) and Decreasing Queries x:

     value ^     L1 (small slope)
           |    /                 L2
           |   /                /
           |  /     X12       /     X23        L3 (steepest slope)
           | /-------*-------/-------*--------/
           +-------------------------------------> x (queries move RIGHT -> LEFT)
                              <--- decreasing x

  - Query rule (Pop Front): While dq[1](x) <= dq[0](x), pop front (L0 never wins again for smaller x).
  - Push rule  (Pop Back):  L2 is covered by L1 & L3 iff X12 <= X23:
                              (b1 - b2)*(m3 - m2) <= (b2 - b3)*(m2 - m1)
```

Each line is pushed onto the deque **once** and popped **at most once**, giving true **$\mathcal{O}(N)$ Time** and **$\mathcal{O}(N)$ Space**!

---

## 5. Flowchart of Optimal $\mathcal{O}(N)$ CHT Algorithm

```mermaid
flowchart TD
    A["Build prefix sums prefN[0..n] and prefC[0..n]"] --> B["Push initial line r = n:<br/>m = -prefN[n], b = prefN[n] * prefC[n] into deque"]
    B --> C["Loop i from n - 1 down to 0"]
    C --> D["Query x = prefC[i]:<br/>While dq.size >= 2 AND eval(dq[1], x) <= eval(dq[0], x): pop front"]
    D --> E["curDp = k * (prefC[n] - x) + eval(dq[0], x)"]
    E --> F{"i == 0?"}
    F -- Yes --> G["Return curDp"]
    F -- No --> H["New line L3: m3 = -prefN[i], b3 = prefN[i] * prefC[i] + curDp"]
    H --> I["While dq.size >= 2 AND intersect(L1, L2) <= intersect(L2, L3): pop back"]
    I --> J["Push (m3, b3) to back of deque"]
    J --> C
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 1**: `nums = [3, 1, 4]`, `cost = [4, 6, 6]`, `k = 1` ($n = 3$):
- `prefN = [0, 3, 4, 8]`
- `prefC = [0, 4, 10, 16]` (`totalC = 16`)
- Init line `r = 3`: `m = -8`, `b = 8 * 16 = 128`. Deque: `[(-8, 128)]`.

| `i` | `x = prefC[i]` | Deque Query (`min(m*x + b)`) | `k*(16 - x)` | `dp[i]` | New Line `(m, b)` for `r = i` | Deque After Step |
| :-: | :-: | :--- | :-: | :-: | :--- | :--- |
| `2` | `10` | `-8*10 + 128 = 48` | `1*(16-10) = 6` | **`54`** | `(-4, 4*10 + 54 = 94)` | `[(-8, 128), (-4, 94)]` |
| `1` | `4` | `dq[0](4) = -32+128 = 96`<br/>`dq[1](4) = -16+94 = 78` (`<= 96`, pop front!) | `1*(16-4) = 12` | **`90`** | `(-3, 3*4 + 90 = 102)` | `[(-4, 94), (-3, 102)]` |
| `0` | `0` | `dq[0](0) = 94` (`< dq[1](0)=102`) | `1*(16-0) = 16` | **`110`** | *(Done!)* | — |

Final output: **`dp[0] = 110`**!

---

## 7. From Naive to Pro: Algorithmic Progression

### Approach 1: Direct 2D Partition DP (Naive — $\mathcal{O}(N^3)$ Time, $\mathcal{O}(N^2)$ Space)
Track both current starting index `l` and 1-based subarray index `order`:
```text
ALGORITHM DirectOrderDP(l, order):
    IF l == n: RETURN 0
    IF memo[l][order] computed: RETURN memo[l][order]
    best = INF
    FOR r FROM l TO n - 1:
        costSub = (prefN[r + 1] + k * order) * (prefC[r + 1] - prefC[l])
        best = min(best, costSub + DirectOrderDP(r + 1, order + 1))
    RETURN memo[l][order] = best
```

---

### Approach 2: Suffix-Contribution 1D DP (Better — $\mathcal{O}(N^2)$ Time, $\mathcal{O}(N)$ Space)
Distribute $k \cdot t$ across remaining suffixes to drop the `order` dimension completely:
```text
ALGORITHM SuffixDP_N2(nums, cost, k):
    Build prefN[0..n], prefC[0..n]
    dp[0..n] = INF; dp[n] = 0
    FOR i FROM n - 1 DOWNTO 0:
        FOR j FROM i TO n - 1:
            total = prefN[j + 1] * (prefC[j + 1] - prefC[i])
                    + k * (prefC[n] - prefC[i]) + dp[j + 1]
            dp[i] = min(dp[i], total)
    RETURN dp[0]
```

---

### Approach 3: Monotonic Deque Convex Hull Trick (Pro — $\mathcal{O}(N)$ Time, $\mathcal{O}(N)$ Space)
Use the strictly increasing slopes $m_r = -P_n[r]$ and strictly decreasing queries $x_i = P_c[i]$ to find the best split `r` in amortized $\mathcal{O}(1)$ time per index `i`:
```text
ALGORITHM MinimumCostPro(nums, cost, k):
    Build prefN[0..n], prefC[0..n]
    Push line (-prefN[n], prefN[n] * prefC[n]) into deque dq
    FOR i FROM n - 1 DOWNTO 0:
        x = prefC[i]
        WHILE dq.size >= 2 AND eval(dq[1], x) <= eval(dq[0], x):
            dq.popFront()
        curDp = k * (prefC[n] - x) + eval(dq[0], x)
        IF i == 0: RETURN curDp
        m3 = -prefN[i], b3 = prefN[i] * prefC[i] + curDp
        WHILE dq.size >= 2 AND (b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1):
            dq.popBack()
        dq.pushBack((m3, b3))
```

---

## 8. Best Optimized Implementations

### Java (Java 21)

```java
class Solution {
    public long minimumCost(int[] nums, int[] cost, int k) {
        int n = nums.length;
        long[] prefN = new long[n + 1];
        long[] prefC = new long[n + 1];
        for (int i = 0; i < n; i++) {
            prefN[i + 1] = prefN[i] + nums[i];
            prefC[i + 1] = prefC[i] + cost[i];
        }

        long totalC = prefC[n];
        // Monotonic deque for lower envelope of lines (m * x + b)
        long[] dqM = new long[n + 1];
        long[] dqB = new long[n + 1];
        int head = 0, tail = 0;

        // Initial line for split r = n with dp[n] = 0
        dqM[tail] = -prefN[n];
        dqB[tail] = prefN[n] * prefC[n];
        tail++;

        for (int i = n - 1; i >= 0; i--) {
            long x = prefC[i];

            // Queries x strictly decrease -> pop obsolete front lines
            while (tail - head >= 2) {
                long v0 = dqM[head] * x + dqB[head];
                long v1 = dqM[head + 1] * x + dqB[head + 1];
                if (v1 <= v0) head++;
                else break;
            }

            long curDp = (long) k * (totalC - x) + dqM[head] * x + dqB[head];
            if (i == 0) {
                return curDp;
            }

            long m3 = -prefN[i];
            long b3 = prefN[i] * prefC[i] + curDp;

            // Slopes m strictly increase -> keep X12 > X23 (pop covered L2)
            while (tail - head >= 2) {
                long m1 = dqM[tail - 2], b1 = dqB[tail - 2];
                long m2 = dqM[tail - 1], b2 = dqB[tail - 1];
                if ((b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1)) {
                    tail--;
                } else {
                    break;
                }
            }

            dqM[tail] = m3;
            dqB[tail] = b3;
            tail++;
        }

        return 0L;
    }
}
```

---

### Python 3

```python
from collections import deque
from typing import List


class Solution:
    def minimumCost(self, nums: List[int], cost: List[int], k: int) -> int:
        n = len(nums)
        pref_n = [0] * (n + 1)
        pref_c = [0] * (n + 1)
        for i in range(n):
            pref_n[i + 1] = pref_n[i] + nums[i]
            pref_c[i + 1] = pref_c[i] + cost[i]

        total_c = pref_c[n]
        # Monotonic deque holding (slope, intercept) on the lower hull
        dq = deque([(-pref_n[n], pref_n[n] * pref_c[n])])

        for i in range(n - 1, -1, -1):
            x = pref_c[i]

            # Queries x decrease strictly -> pop front lines beaten by the next line
            while len(dq) >= 2 and dq[1][0] * x + dq[1][1] <= dq[0][0] * x + dq[0][1]:
                dq.popleft()

            m0, b0 = dq[0]
            cur_dp = k * (total_c - x) + m0 * x + b0
            if i == 0:
                return cur_dp

            m3 = -pref_n[i]
            b3 = pref_n[i] * pref_c[i] + cur_dp

            # Slopes increase strictly -> maintain strictly decreasing intersections X12 > X23
            while len(dq) >= 2:
                m1, b1 = dq[-2]
                m2, b2 = dq[-1]
                if (b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1):
                    dq.pop()
                else:
                    break

            dq.append((m3, b3))

        return 0
```

---

### C

```c
#include <stdlib.h>

long long minimumCost(int* nums, int numsSize, int* cost, int costSize, int k) {
    int n = numsSize;
    long long* prefN = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* prefC = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* dqM = (long long*)malloc((size_t)(n + 1) * sizeof(long long));
    long long* dqB = (long long*)malloc((size_t)(n + 1) * sizeof(long long));

    prefN[0] = 0;
    prefC[0] = 0;
    for (int i = 0; i < n; i++) {
        prefN[i + 1] = prefN[i] + nums[i];
        prefC[i + 1] = prefC[i] + cost[i];
    }

    long long totalC = prefC[n];
    int head = 0, tail = 0;

    // Initial line r = n (dp[n] = 0)
    dqM[tail] = -prefN[n];
    dqB[tail] = prefN[n] * prefC[n];
    tail++;

    long long ans = 0;
    for (int i = n - 1; i >= 0; i--) {
        long long x = prefC[i];

        while (tail - head >= 2) {
            long long v0 = dqM[head] * x + dqB[head];
            long long v1 = dqM[head + 1] * x + dqB[head + 1];
            if (v1 <= v0) head++;
            else break;
        }

        long long curDp = (long long)k * (totalC - x) + dqM[head] * x + dqB[head];
        if (i == 0) {
            ans = curDp;
            break;
        }

        long long m3 = -prefN[i];
        long long b3 = prefN[i] * prefC[i] + curDp;

        while (tail - head >= 2) {
            long long m1 = dqM[tail - 2], b1 = dqB[tail - 2];
            long long m2 = dqM[tail - 1], b2 = dqB[tail - 1];
            if ((b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1)) {
                tail--;
            } else {
                break;
            }
        }

        dqM[tail] = m3;
        dqB[tail] = b3;
        tail++;
    }

    free(prefN);
    free(prefC);
    free(dqM);
    free(dqB);
    return ans;
}
```

---

### C++ (C++17)

```cpp
#include <vector>

class Solution {
public:
    long long minimumCost(std::vector<int>& nums, std::vector<int>& cost, int k) {
        int n = static_cast<int>(nums.size());
        std::vector<long long> prefN(n + 1, 0), prefC(n + 1, 0);
        for (int i = 0; i < n; ++i) {
            prefN[i + 1] = prefN[i] + nums[i];
            prefC[i + 1] = prefC[i] + cost[i];
        }

        long long totalC = prefC[n];
        std::vector<long long> dqM(n + 1), dqB(n + 1);
        int head = 0, tail = 0;

        dqM[tail] = -prefN[n];
        dqB[tail] = prefN[n] * prefC[n];
        ++tail;

        for (int i = n - 1; i >= 0; --i) {
            long long x = prefC[i];

            while (tail - head >= 2) {
                long long v0 = dqM[head] * x + dqB[head];
                long long v1 = dqM[head + 1] * x + dqB[head + 1];
                if (v1 <= v0) ++head;
                else break;
            }

            long long curDp = static_cast<long long>(k) * (totalC - x) + dqM[head] * x + dqB[head];
            if (i == 0) {
                return curDp;
            }

            long long m3 = -prefN[i];
            long long b3 = prefN[i] * prefC[i] + curDp;

            while (tail - head >= 2) {
                long long m1 = dqM[tail - 2], b1 = dqB[tail - 2];
                long long m2 = dqM[tail - 1], b2 = dqB[tail - 1];
                if ((b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1)) {
                    --tail;
                } else {
                    break;
                }
            }

            dqM[tail] = m3;
            dqB[tail] = b3;
            ++tail;
        }

        return 0LL;
    }
};
```

---

### C#

```csharp
public class Solution {
    public long MinimumCost(int[] nums, int[] cost, int k) {
        int n = nums.Length;
        long[] prefN = new long[n + 1];
        long[] prefC = new long[n + 1];
        for (int i = 0; i < n; i++) {
            prefN[i + 1] = prefN[i] + nums[i];
            prefC[i + 1] = prefC[i] + cost[i];
        }

        long totalC = prefC[n];
        long[] dqM = new long[n + 1];
        long[] dqB = new long[n + 1];
        int head = 0, tail = 0;

        dqM[tail] = -prefN[n];
        dqB[tail] = prefN[n] * prefC[n];
        tail++;

        for (int i = n - 1; i >= 0; i--) {
            long x = prefC[i];

            while (tail - head >= 2) {
                long v0 = dqM[head] * x + dqB[head];
                long v1 = dqM[head + 1] * x + dqB[head + 1];
                if (v1 <= v0) head++;
                else break;
            }

            long curDp = (long)k * (totalC - x) + dqM[head] * x + dqB[head];
            if (i == 0) {
                return curDp;
            }

            long m3 = -prefN[i];
            long b3 = prefN[i] * prefC[i] + curDp;

            while (tail - head >= 2) {
                long m1 = dqM[tail - 2], b1 = dqB[tail - 2];
                long m2 = dqM[tail - 1], b2 = dqB[tail - 1];
                if ((b1 - b2) * (m3 - m2) <= (b2 - b3) * (m2 - m1)) {
                    tail--;
                } else {
                    break;
                }
            }

            dqM[tail] = m3;
            dqB[tail] = b3;
            tail++;
        }

        return 0L;
    }
}
```

---

### JavaScript (Node.js)

```javascript
/**
 * @param {number[]} nums
 * @param {number[]} cost
 * @param {number} k
 * @return {number}
 */
var minimumCost = function(nums, cost, k) {
    const n = nums.length;
    const prefN = new Float64Array(n + 1);
    const prefC = new Float64Array(n + 1);
    for (let i = 0; i < n; i++) {
        prefN[i + 1] = prefN[i] + nums[i];
        prefC[i + 1] = prefC[i] + cost[i];
    }

    const totalC = prefC[n];
    const dqM = new Float64Array(n + 1);
    const dqB = new Float64Array(n + 1);
    let head = 0, tail = 0;

    dqM[tail] = -prefN[n];
    dqB[tail] = prefN[n] * prefC[n];
    tail++;

    for (let i = n - 1; i >= 0; i--) {
        const x = prefC[i];

        while (tail - head >= 2) {
            const v0 = dqM[head] * x + dqB[head];
            const v1 = dqM[head + 1] * x + dqB[head + 1];
            if (v1 <= v0) head++;
            else break;
        }

        const curDp = k * (totalC - x) + dqM[head] * x + dqB[head];
        if (i === 0) {
            return curDp;
        }

        const m3 = -prefN[i];
        const b3 = prefN[i] * prefC[i] + curDp;

        // Cross-product can reach ~2e18 (> 2^53), so compare using exact BigInt
        while (tail - head >= 2) {
            const m1 = dqM[tail - 2], b1 = dqB[tail - 2];
            const m2 = dqM[tail - 1], b2 = dqB[tail - 1];
            const lhs = BigInt(b1 - b2) * BigInt(m3 - m2);
            const rhs = BigInt(b2 - b3) * BigInt(m2 - m1);
            if (lhs <= rhs) {
                tail--;
            } else {
                break;
            }
        }

        dqM[tail] = m3;
        dqB[tail] = b3;
        tail++;
    }

    return 0;
};
```

---

### TypeScript

```typescript
function minimumCost(nums: number[], cost: number[], k: number): number {
    const n = nums.length;
    const prefN = new Float64Array(n + 1);
    const prefC = new Float64Array(n + 1);
    for (let i = 0; i < n; i++) {
        prefN[i + 1] = prefN[i] + nums[i];
        prefC[i + 1] = prefC[i] + cost[i];
    }

    const totalC = prefC[n];
    const dqM = new Float64Array(n + 1);
    const dqB = new Float64Array(n + 1);
    let head = 0;
    let tail = 0;

    dqM[tail] = -prefN[n];
    dqB[tail] = prefN[n] * prefC[n];
    tail++;

    for (let i = n - 1; i >= 0; i--) {
        const x = prefC[i];

        while (tail - head >= 2) {
            const v0 = dqM[head] * x + dqB[head];
            const v1 = dqM[head + 1] * x + dqB[head + 1];
            if (v1 <= v0) head++;
            else break;
        }

        const curDp = k * (totalC - x) + dqM[head] * x + dqB[head];
        if (i === 0) {
            return curDp;
        }

        const m3 = -prefN[i];
        const b3 = prefN[i] * prefC[i] + curDp;

        // Cross-product can reach ~2e18 (> 2^53), so compare using exact BigInt
        while (tail - head >= 2) {
            const m1 = dqM[tail - 2], b1 = dqB[tail - 2];
            const m2 = dqM[tail - 1], b2 = dqB[tail - 1];
            const lhs = BigInt(b1 - b2) * BigInt(m3 - m2);
            const rhs = BigInt(b2 - b3) * BigInt(m2 - m1);
            if (lhs <= rhs) {
                tail--;
            } else {
                break;
            }
        }

        dqM[tail] = m3;
        dqB[tail] = b3;
        tail++;
    }

    return 0;
}
```

---

## 9. Complexity Breakdown

| Approach | Time Complexity | Space Complexity | Handles $N = 10^5$? |
| :--- | :--- | :--- | :---: |
| **Direct 2D DP `(l, order)`** | $\mathcal{O}(N^3)$ | $\mathcal{O}(N^2)$ | No |
| **Suffix-Contribution 1D DP** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N)$ | No *(passes $N \le 1000$)* |
| **Monotonic Deque CHT (Pro)** | **$\mathcal{O}(N)$** | **$\mathcal{O}(N)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Detail | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **32-bit overflow** | Answers up to $5.3 \times 10^{11}$ exceed `int`. | Returns `long` / `long long` (`int` in Python, `number` in JS/TS). |
| **JS `Number` precision in CHT** | Cross-products $(b_1 - b_2)(m_3 - m_2)$ can hit $2 \times 10^{18} > 2^{53}-1$. | JS and TS use `BigInt(...)` for the cross-multiplication check while keeping `curDp` exact ($\le 10^{12} \ll 2^{53}$). |
| **Single-element array ($N = 1$)** | `nums = [5], cost = [3], k = 10` | `i = 0` runs immediately against initial line `r = 1`, returning `(5 + 10) * 3 = 45`. |
| **Confusion over `t * k` multiplier** | Beginners keep `order` `t` in the DP state ($\mathcal{O}(N^3)$). |Suffix-cost distribution removes `t` completely without changing any partition cost. |

---

## 11. Testing Matrix

| Case # | `nums` | `cost` | `k` | Expected Output |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `[3, 1, 4]` | `[4, 6, 6]` | `1` | `110` |
| 2 | `[4, 8, 5, 1, 14, 2, 2, 12, 1]` | `[7, 2, 8, 4, 2, 2, 1, 1, 2]` | `7` | `985` |
| 3 | `[5]` | `[3]` | `10` | `45` |
| 4 | `1000` copies of `1000` | `1000` copies of `1000` | `1000` | `530320000000` |

---

## 12. Key Takeaways

1. **Distribute linear index penalties (`k * t`) across suffixes:** Converting a subarray-count multiplier `t` into `+k` per split on the entire remaining suffix `[i .. n - 1]` collapses a 2D DP straight down to 1D!
2. **Spot Convex Hull Trick structure early:** Whenever a DP transition takes $\min_r (A_r \cdot B_i + C_r)$ and $A_r$ & $B_i$ are monotonic, a 15-line monotonic deque drops runtime from $\mathcal{O}(N^2)$ to **$\mathcal{O}(N)$**.
3. **Guard cross-multiplication bit widths:** Even when `dp[i]` fits in IEEE-754 `double` ($< 9 \times 10^{15}$), CHT cross-products can exceed $2^{53}$, so `BigInt` in JS/TS preserves exactness.
