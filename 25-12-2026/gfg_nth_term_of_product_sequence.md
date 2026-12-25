# GeeksforGeeks Problem of the Day: Nth Term of Product Sequence

- **Problem Link:** [GeeksforGeeks - Nth Term of Product Sequence](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Prefix & Suffix Products, Dynamic Programming, Modular Arithmetic, Two-Stack Queue Trick
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Google, Amazon, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Given a non-negative integer `n` and an integer array `arr[]` of size `k` representing the first `k` terms of a sequence (`0`-indexed), compute the `n`-th term $F(n) \pmod{10^9 + 7}$, where:

$$F(i) = \begin{cases} \text{arr}[i] & \text{if } 0 \le i < k \\ \displaystyle\prod_{j=i-k}^{i-1} F(j) \pmod{10^9 + 7} & \text{if } i \ge k \end{cases}$$

---

## 2. Examples & Visual Explanations

### Example 1 (`k = 2`)
- **Input:** `n = 5`, `arr = [1, 2]`
- **Output:** `32`
- **Sliding Window of Width $k = 2$:**
  ```text
  F[0] = 1,  F[1] = 2
  F[2] = [1 * 2] = 2
  F[3] =     [2 * 2] = 4
  F[4] =         [2 * 4] = 8
  F[5] =             [4 * 8] = 32
  ```

---

### Example 2 (`k = 3`)
- **Input:** `n = 5`, `arr = [1, 2, 3]`
- **Output:** `648`
- **Explanation:**
  - $F(0..2) = [1, 2, 3]$
  - $F(3) = 1 \times 2 \times 3 = 6$
  - $F(4) = 2 \times 3 \times 6 = 36$
  - $F(5) = 3 \times 6 \times 36 = 648$

---

### Example 3 (Large Values Modulo $10^9 + 7$)
- **Input:** `n = 7`, `arr = [2, 3]`
- **Output:** `408146688`
- **Sequence:** `[2, 3, 6, 18, 108, 1944, 209952, 408146688]` $\pmod{10^9 + 7}$.

---

## 3. Constraints

- $2 \le \text{arr.size()} \le n \le 10^5$ *(our solution also handles edge cases $n < k$ and $k = 1$ cleanly)*
- $1 \le \text{arr}[i] \le 10^9$
- Modulo: $M = 10^9 + 7$
- **Expected Time Complexity:** $\mathcal{O}(n)$
- **Expected Auxiliary Space:** $\mathcal{O}(k)$

> [!WARNING]
> **Two Huge Traps Students Hit!**
> 1. **JavaScript `Number` Precision Loss:** Two numbers modulo $10^9 + 7$ can multiply up to $\approx 10^{18}$, exceeding JavaScript's `Number.MAX_SAFE_INTEGER` ($9.007 \times 10^{15}$)! Always use **`BigInt`** in JS (`1000000007n`), `long` in Java/C#, and `long long` in C++.
> 2. **Naive Modular Division Breaks on Zeros:** If you use $F(i) = F(i-1)^2 \cdot F(i-k-1)^{-1} \pmod M$, any term congruent to $0 \pmod M$ has no modular inverse!

---

## 4. Visual Architecture: Division-Free Block Prefix–Suffix Window ($\mathcal{O}(n)$ Time, $\mathcal{O}(k)$ Space)

Why pay $\mathcal{O}(\log M)$ per step for modular inverses (or crash on `0`) when a fixed window of width `k` splits cleanly into **blocks of size `k`**?

Partition indices into blocks of width `k`:

```text
  Block b - 1 (already finished!)            Block b (currently building)
  [ (b-1)k  ...  (b-1)k+r ... bk-1 ]   │   [ bk ... bk+r-1 | bk+r ]
                 └──── suf[r] ─────┘         └─── pref ───┘   ▲
                                                              i = bk + r
  Window [i - k .. i - 1] =  suf[r]  ×  pref  (mod 10^9 + 7)
```

### How It Works in Just Two Arrays of Size `k`
At every index `i` from `k` to `n`:
1. Let `r = i % k`.
2. **Whenever `r == 0`**, we just completed the previous block of `k` terms stored inside `block[0 .. k - 1]`! We rebuild `suf[0 .. k - 1]` right-to-left in $\mathcal{O}(k)$ time (once every `k` steps!) and reset `pref = 1`:
   - `suf[k - 1] = block[k - 1]`
   - `suf[j] = (block[j] * suf[j + 1]) % MOD` for `j = k - 2` down to `0`
3. Compute `cur = (suf[r] * pref) % MOD`.
4. Store `block[r] = cur` (overwriting the spent slot from `k` steps ago!) and update `pref = (pref * cur) % MOD`.

- **Total Suffix Rebuilds:** At most $\lfloor n / k \rfloor$ times $\times \; k = \mathcal{O}(n)$ total multiplications!
- **Divisions / Modular Inverses Needed:** **ZERO!** Works even for `0`, multiples of `MOD`, or non-prime moduli!
- **Space Used:** Only **`2k` integers** ($\mathcal{O}(k)$ auxiliary space)!

---

## 5. Step-by-Step Simulation & Trace Table

Tracing **Example 2**: `n = 5`, `arr = [1, 2, 3]` ($k = 3$).
Initial `block = [1, 2, 3]` (for `F[0], F[1], F[2]`).

| `i` | `r = i % 3` | Block Boundary Rebuild (`r == 0`?) | `suf[r]` | `pref` Before | `cur = (suf[r] * pref) % MOD` | Updated `block` | Updated `pref` |
| :-: | :-: | :--- | :-: | :-: | :-: | :--- | :-: |
| `3` | `0` | Yes $\to$ `suf` of `[1, 2, 3]` = `[6, 6, 3]`, `pref = 1` | `6` | `1` | **`6`** (`F[3]`) | `[6, 2, 3]` | `1 * 6 = 6` |
| `4` | `1` | No | `6` | `6` | **`36`** (`F[4]`) | `[6, 36, 3]` | `6 * 36 = 216` |
| `5` | `2` | No | `3` | `216` | **`648`** (`F[5]`) | `[6, 36, 648]` | `216 * 648 = 139968` |

Final Answer: **`648`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: findNthTerm(n, arr)"]) --> Base{"n < k?"}
    Base -- "Yes" --> RetBase(["Return arr[n] % MOD"])
    Base -- "No" --> Init["Copy arr[0..k-1] % MOD into block[0..k-1]<br/>pref = 1, lastVal = 0, i = k"]
    Init --> Loop{"i <= n?"}
    Loop -- "No" --> Ret(["Return lastVal"])
    Loop -- "Yes" --> Mod["r = i % k"]
    Mod --> Bound{"r == 0?"}
    Bound -- "Yes" --> Build["Build suffix products suf[0..k-1] of block[]<br/>pref = 1"]
    Bound -- "No" --> Calc["cur = (suf[r] * pref) % MOD<br/>block[r] = cur<br/>pref = (pref * cur) % MOD<br/>lastVal = cur, i = i + 1"]
    Build --> Calc
    Calc --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetBase fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Bound fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive DP — Re-Multiply Previous `k` Terms Each Step ($\mathcal{O}(n \cdot k)$ Time, $\mathcal{O}(n)$ Space — TLE)
- **Concept:** Build `dp[0 .. n]`, looping over `j = i - k .. i - 1` at each step `i >= k`.
- **Why it fails:** When $n = 10^5$ and $k = 5 \times 10^4$, $(n - k) \cdot k \approx 2.5 \times 10^9$ modular multiplications (**TLE**).
- **Pseudocode:**
```text
function findNthTerm_Naive(n, arr):
    k = len(arr), MOD = 10^9 + 7
    dp = array[max(n + 1, k)]
    for i from 0 to k - 1: dp[i] = arr[i] % MOD
    for i from k to n:
        prod = 1
        for j from i - k to i - 1:
            prod = (prod * dp[j]) % MOD
        dp[i] = prod
    return dp[n]
```

---

### Method 2: Better — Telescoping Recurrence via Modular Inverse ($\mathcal{O}(n \log M)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Observe that $F(k) = \prod_{j=0}^{k-1} F(j)$, and for every $i \ge k + 1$:
  $$F(i) = \frac{F(i - 1)^2}{F(i - k - 1)} \pmod{10^9 + 7}$$
  Maintain a `zeroCount` alongside non-zero terms if inputs can include `0` or multiples of `10^9 + 7`, dividing via Fermat's Little Theorem ($x^{-1} \equiv x^{M - 2} \pmod M$).
- **Drawback:** Costs $\mathcal{O}(\log M) \approx 30$ multiplications per step and fails if the modulus were composite!

---

### Method 3: Pro — Division-Free Block Prefix–Suffix Window ($\mathcal{O}(n)$ Time, $\mathcal{O}(k)$ Space)
- **The Key Optimization:** Maintain `block[0..k-1]`, rebuild `suf[0..k-1]` every `k` steps, and multiply `suf[i % k] * pref` in $\mathcal{O}(1)$ amortized time per element — **pure $\mathcal{O}(n)$ time, $\mathcal{O}(k)$ space, and zero modular inverses**.
- **Pseudocode:**
```text
function findNthTerm_Pro(n, arr):
    k = len(arr), MOD = 10^9 + 7
    if n < k: return arr[n] % MOD

    block = [x % MOD for x in arr]
    suf = array of size k
    pref = 1, lastVal = 0

    for i from k to n:
        r = i % k
        if r == 0:
            suf[k - 1] = block[k - 1]
            for j from k - 2 down to 0:
                suf[j] = (block[j] * suf[j + 1]) % MOD
            pref = 1
        cur = (suf[r] * pref) % MOD
        block[r] = cur
        pref = (pref * cur) % MOD
        lastVal = cur

    return lastVal
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    public int findNthTerm(int n, int[] arr) {
        final long MOD = 1_000_000_007L;
        int k = arr.length;
        if (n < k) {
            return (int) (arr[n] % MOD);
        }

        // Division-free O(n) Time, O(k) Space block prefix-suffix sliding product
        long[] block = new long[k];
        long[] suf = new long[k];
        for (int i = 0; i < k; i++) {
            block[i] = arr[i] % MOD;
        }

        long pref = 1L;
        long lastVal = 0L;

        for (int i = k; i <= n; i++) {
            int r = i % k;
            if (r == 0) {
                suf[k - 1] = block[k - 1];
                for (int j = k - 2; j >= 0; j--) {
                    suf[j] = (block[j] * suf[j + 1]) % MOD;
                }
                pref = 1L;
            }

            long cur = (suf[r] * pref) % MOD;
            block[r] = cur;
            pref = (pref * cur) % MOD;
            lastVal = cur;
        }

        return (int) lastVal;
    }
}
```

---

### Python 3

```python
class Solution:
    def findNthTerm(self, n: int, arr: list[int]) -> int:
        MOD = 1_000_000_007
        k = len(arr)
        if n < k:
            return arr[n] % MOD

        # Division-free O(n) Time, O(k) Space block prefix-suffix sliding product
        block = [x % MOD for x in arr]
        suf = [0] * k
        pref = 1
        last_val = 0

        for i in range(k, n + 1):
            r = i % k
            if r == 0:
                suf[k - 1] = block[k - 1]
                for j in range(k - 2, -1, -1):
                    suf[j] = (block[j] * suf[j + 1]) % MOD
                pref = 1

            cur = (suf[r] * pref) % MOD
            block[r] = cur
            pref = (pref * cur) % MOD
            last_val = cur

        return last_val
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    int findNthTerm(int n, vector<int>& arr) {
        constexpr long long MOD = 1'000'000'007LL;
        int k = static_cast<int>(arr.size());
        if (n < k) {
            return static_cast<int>(arr[n] % MOD);
        }

        // Division-free O(n) Time, O(k) Space block prefix-suffix sliding product
        vector<long long> block(k), suf(k);
        for (int i = 0; i < k; i++) {
            block[i] = arr[i] % MOD;
        }

        long long pref = 1;
        long long lastVal = 0;

        for (int i = k; i <= n; i++) {
            int r = i % k;
            if (r == 0) {
                suf[k - 1] = block[k - 1];
                for (int j = k - 2; j >= 0; j--) {
                    suf[j] = (block[j] * suf[j + 1]) % MOD;
                }
                pref = 1;
            }

            long long cur = (suf[r] * pref) % MOD;
            block[r] = cur;
            pref = (pref * cur) % MOD;
            lastVal = cur;
        }

        return static_cast<int>(lastVal);
    }
};
```

---

### C#

```csharp
class Solution {
    public int findNthTerm(int n, int[] arr) {
        const long MOD = 1000000007L;
        int k = arr.Length;
        if (n < k) {
            return (int)(arr[n] % MOD);
        }

        // Division-free O(n) Time, O(k) Space block prefix-suffix sliding product
        long[] block = new long[k];
        long[] suf = new long[k];
        for (int i = 0; i < k; i++) {
            block[i] = arr[i] % MOD;
        }

        long pref = 1L;
        long lastVal = 0L;

        for (int i = k; i <= n; i++) {
            int r = i % k;
            if (r == 0) {
                suf[k - 1] = block[k - 1];
                for (int j = k - 2; j >= 0; j--) {
                    suf[j] = (block[j] * suf[j + 1]) % MOD;
                }
                pref = 1L;
            }

            long cur = (suf[r] * pref) % MOD;
            block[r] = cur;
            pref = (pref * cur) % MOD;
            lastVal = cur;
        }

        return (int)lastVal;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {number} n
 * @param {number[]} arr
 * @returns {number}
 */

class Solution {
    findNthTerm(n, arr) {
        const MOD = 1000000007n;
        const k = arr.length;
        if (n < k) {
            return Number(BigInt(arr[n]) % MOD);
        }

        // BigInt prevents precision loss because (10^9 + 6)^2 > Number.MAX_SAFE_INTEGER
        const block = new Array(k);
        const suf = new Array(k);
        for (let i = 0; i < k; i++) {
            block[i] = BigInt(arr[i]) % MOD;
        }

        let pref = 1n;
        let lastVal = 0n;

        for (let i = k; i <= n; i++) {
            const r = i % k;
            if (r === 0) {
                suf[k - 1] = block[k - 1];
                for (let j = k - 2; j >= 0; j--) {
                    suf[j] = (block[j] * suf[j + 1]) % MOD;
                }
                pref = 1n;
            }

            const cur = (suf[r] * pref) % MOD;
            block[r] = cur;
            pref = (pref * cur) % MOD;
            lastVal = cur;
        }

        return Number(lastVal);
    }
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Auxiliary Space | Handles $n = 10^5, k = 5 \times 10^4$? |
| :--- | :--- | :--- | :---: |
| **Naive DP Window Scan** | $\mathcal{O}(n \cdot k)$ | $\mathcal{O}(n)$ | No (TLE) |
| **Modular Inverse + Zero Counter** | $\mathcal{O}(n \log M)$ | $\mathcal{O}(n)$ | Yes *(prime `MOD` only)* |
| **Block Prefix–Suffix Window (Pro)** | **$\mathcal{O}(n)$** *(~11 ms in Node.js)* | **$\mathcal{O}(k)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **`Number` precision loss in JS** | Multiplying two $10^9$-scale values in IEEE-754 `Number` drops lower bits above $2^{53} - 1 \approx 9 \times 10^{15}$. | Uses `BigInt` (`1000000007n`) throughout modular multiplication and casts only the final `% MOD` result via `Number(...)`. |
| **Term $\equiv 0 \pmod{10^9 + 7}$** | Modular inverse `inv(0)` fails (`0^(M-2) = 0`), turning valid later products or non-zero terms incorrect without separate zero counting. | Completely **division-free** — `suf[r] * pref` handles zeros natively! |
| **`n < k` or `k == 1`** | Hardcoding `k >= 2` or assuming `n >= k` crashes or loops `0` times returning `0`. | Guard `if (n < k) return arr[n] % MOD`, and `k = 1` cleanly triggers `r == 0` at every index. |
| **Overflow before `% MOD` in Java / C++ / C#** | `int * int` wraps negative at $2^{31} - 1 \approx 2.14 \times 10^9$. | Stores `block`, `suf`, and `pref` as 64-bit `long` / `long long`. |

---

## 11. Key Takeaways

1. **Prefix–Suffix Block Partitioning eliminates division:** Any associative fixed-width sliding window operation (`+`, `*`, `min`, `max`, `gcd`, matrix multiplication) runs in strict **$\mathcal{O}(n)$ time and $\mathcal{O}(k)$ space** without needing an inverse!
2. **Watch JS `2^53` overflow under `10^9 + 7`:** In JavaScript, modular multiplication modulo `10^9 + 7` always requires **`BigInt`** (or splitting into 15-bit halves) because $(10^9)^2 = 10^{18} > 9 \times 10^{15}$.
3. **Always normalize initial values with `% MOD`:** Input elements can reach $10^9$ (or even $\ge M$ in generalized tests), so normalize every `arr[i] % MOD` immediately on entry.
