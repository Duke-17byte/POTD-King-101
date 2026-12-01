# LeetCode POTD: Ugly Number III

- **Problem Link:** [LeetCode 1201 - Ugly Number III](https://leetcode.com/problems/ugly-number-iii/description/?envType=daily-question&envId=2026-12-01)
- **Difficulty:** Medium
- **Topic Tags:** Math, Binary Search on Answer, Number Theory (GCD / LCM), Inclusion-Exclusion Principle
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Meta, Bloomberg)

---

## 1. Problem Statement

An **ugly number** (for this problem variant) is a **positive integer** that is divisible by **`a`**, **`b`**, **or** **`c`**.

Given four integers `n`, `a`, `b`, and `c`, return the **$n$-th ugly number** in ascending order.

> **Important Distinction vs. Ugly Number I & II:**
> - In *Ugly Number I & II*, a number's *only* prime factors could be $2, 3, 5$ (so $14$ is NOT ugly).
> - In *Ugly Number III*, an integer $x$ is valid as long as **at least one** of $a \mid x$, $b \mid x$, or $c \mid x$ holds (so for $a = 2, b = 3, c = 5$, the number $14$ **is** included because $2 \mid 14$).

### Mathematical Formulation
Define the set of valid ugly numbers up to $x$:
$$S(x) = \{ k \in \mathbb{Z}^+ \mid k \le x \text{ and } (a \mid k \lor b \mid k \lor c \mid k) \}$$
Let $f(x) = |S(x)|$ denote the count of ugly numbers in $[1, x]$. Since $f(x)$ is **monotonically non-decreasing**, the $n$-th ugly number is the **smallest positive integer $x$** such that:
$$f(x) \ge n$$

---

## 2. Examples & Visual Walkthroughs

### Example 1
- **Input:** `n = 3, a = 2, b = 3, c = 5`
- **Output:** `4`
- **Explanation:**
  - Multiples of 2: $2, 4, 6, 8, 10, \dots$
  - Multiples of 3: $3, 6, 9, 12, \dots$
  - Multiples of 5: $5, 10, 15, \dots$
  - Merged sorted sequence of ugly numbers: $[2, 3, \mathbf{4}, 5, 6, 8, 9, 10, \dots]$.
  - The $3$-rd ugly number is **$4$**.

---

### Example 2
- **Input:** `n = 4, a = 2, b = 3, c = 4`
- **Output:** `6`
- **Explanation:**
  - Note that every multiple of $4$ is already a multiple of $2$.
  - Merged sequence: $[2, 3, 4, \mathbf{6}, 8, 9, 10, 12, \dots]$.
  - The $4$-th ugly number is **$6$**.

---

### Example 3
- **Input:** `n = 5, a = 2, b = 11, c = 13`
- **Output:** `10`
- **Explanation:**
  - Sequence: $[2, 4, 6, 8, \mathbf{10}, 11, 12, 13, \dots]$.
  - The $5$-th ugly number is **$10$**.

---

### Example 4 (Large Scale / Overflow Test)
- **Input:** `n = 1000000000, a = 2, b = 217983653, c = 336916467`
- **Output:** `1999999984`
- **Explanation:**
  - Notice `n = 10^9` and `b, c` are large primes around $2 \times 10^8$ to $3 \times 10^8$.
  - Naive linear counting or min-heap generation up to $10^9$ would completely time out or run out of memory.
  - $\text{lcm}(a, b, c) = 2 \times 217983653 \times 336916467 \approx 1.4688 \times 10^{17}$, which far exceeds 32-bit `int` capacity ($2.14 \times 10^9$).

---

## 3. Constraints & Scale Analysis

- $1 \le n, a, b, c \le 10^9$
- $1 \le a \times b \times c \le 10^{18}$
- The answer is guaranteed to lie in $[1, 2 \times 10^9]$.

### Complexity Budget
| Method | Time Complexity | $n = 10^9$ Behavior |
| :--- | :--- | :--- |
| **Linear Scan ($1 \dots \text{ans}$)** | $\mathcal{O}(\text{ans}) \le 2 \times 10^9$ | **TLE** ($\approx 5\text{–}15\text{ s}$) |
| **3-Pointer Merge / Min-Heap** | $\mathcal{O}(n \log 3)$ or $\mathcal{O}(n)$ | **TLE** ($10^9$ iterations) |
| **Binary Search + Inclusion-Exclusion** | $\mathcal{O}(\log(\text{MAX\_ANS})) \approx 31$ steps | **AC in $< 1\text{ ms}$** |

---

## 4. Key Insights & Mathematical Proof

### Step 1: Counting Ugly Numbers $\le x$ via Inclusion-Exclusion Principle
How many integers in $[1, x]$ are divisible by $a$? Exactly $\lfloor x / a \rfloor$.

When counting integers divisible by $a$, $b$, or $c$, simply adding $\lfloor x/a \rfloor + \lfloor x/b \rfloor + \lfloor x/c \rfloor$ **double-counts** numbers divisible by pairs like $(a, b)$, and **triple-counts** numbers divisible by all three $(a, b, c)$.

By the **Inclusion-Exclusion Principle**:
$$f(x) = \left\lfloor \frac{x}{a} \right\rfloor + \left\lfloor \frac{x}{b} \right\rfloor + \left\lfloor \frac{x}{c} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(a, b)} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(b, c)} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(a, c)} \right\rfloor + \left\lfloor \frac{x}{\text{lcm}(a, b, c)} \right\rfloor$$

```
             INCLUSION-EXCLUSION VENN DIAGRAM
             
                    ┌───────────────┐
                    │   Div by a    │
                    │    + x/a      │
                 ┌──┼───────┬───────┼──┐
                 │  │ -x/ab │ -x/ac │  │
       Div by b  │  │   ┌───┴───┐   │  │  Div by c
        + x/b    │  └───┤+x/abc ├───┘  │   + x/c
                 │      └───┬───┘      │
                 │       -x/bc         │
                 └─────────────────────┘
```

### Step 2: Computing LCM Safely Without Overflow
Recall the fundamental identity:
$$\text{lcm}(x, y) = \frac{x}{\gcd(x, y)} \times y$$
Always **divide before multiplying** (`(x / gcd(x, y)) * y`) to minimize intermediate magnitudes.

Furthermore, since our search space is bounded by `MAX_ANS = 2_000_000_000`, if any LCM exceeds `MAX_ANS`, then $\lfloor x / \text{lcm} \rfloor = 0$ for every $x \le \text{MAX\_ANS}$.
- Thus, we can safely check:
  $$\text{if } (x / \gcd(x, y)) > \lfloor \text{MAX\_ANS} / y \rfloor \implies \text{return } \text{MAX\_ANS} + 1$$
- This completely prevents 64-bit signed integer overflow even if `a * b * c` were as large as $10^{27}$!

### Step 3: Binary Search on the Monotonic Count $f(x)$
Notice that for $x_1 < x_2$, we always have $f(x_1) \le f(x_2)$.
We want the **lower bound** (smallest integer $x \in [1, 2 \times 10^9]$) satisfying $f(x) \ge n$:
- Let $\text{mid} = \lfloor (\text{low} + \text{high}) / 2 \rfloor$.
- If $f(\text{mid}) \ge n$: $\text{mid}$ might be the answer (or a larger multiple after the $n$-th ugly number, e.g., $f(4) = 3$ and $f(5) = 4$, wait — for $n=3$, $f(4)=3 \ge 3$, whereas a non-ugly $x=7$ could still have $f(7) = 5$; setting `high = mid` ensures we converge cleanly to the **smallest** $x$ with $f(x) \ge n$, which is guaranteed to be divisible by $a, b,$ or $c$!).
- If $f(\text{mid}) < n$: set `low = mid + 1`.

**Why is the smallest $x$ with $f(x) \ge n$ guaranteed to be an ugly number?**
Suppose $x^*$ is the smallest positive integer with $f(x^*) \ge n$. Then $f(x^* - 1) < n$, which implies $f(x^*) > f(x^* - 1)$. The count $f$ increases at $x^*$ **if and only if** $x^* \in S(x^*)$—that is, $x^*$ itself is an ugly number! $\blacksquare$

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: n, a, b, c"] --> B["Precompute ab = lcm(a,b), bc = lcm(b,c), ac = lcm(a,c), abc = lcm(ab,c)"]
    B --> C["Set low = 1, high = 2,000,000,000"]
    C --> D{"low < high?"}
    D -->|No| E["Return low"]
    D -->|Yes| F["mid = low + (high - low) / 2"]
    F --> G["count = mid/a + mid/b + mid/c - mid/ab - mid/bc - mid/ac + mid/abc"]
    G --> H{"count >= n?"}
    H -->|Yes| I["high = mid"]
    H -->|No| J["low = mid + 1"]
    I --> D
    J --> D
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Linear Iteration | 3-Pointer Stream Merge | Binary Search + Inclusion-Exclusion (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Check every integer $x = 1, 2, \dots$ until $n$ ugly numbers found | Generate multiples of $a, b, c$ using 3 pointers | Binary search $[1, 2 \times 10^9]$ using $\mathcal{O}(1)$ PIE counting |
| **Time Complexity** | $\mathcal{O}(\text{ans})$ ($\le 2 \times 10^9$) | $\mathcal{O}(n)$ ($\le 10^9$) | $\mathcal{O}(\log(\text{MAX\_ANS}) + \log(\max(a, b, c)))$ |
| **Space Complexity** | $\mathcal{O}(1)$ | $\mathcal{O}(1)$ | $\mathcal{O}(1)$ |
| **Operations Count** | Up to $2 \times 10^9$ | Up to $10^9$ | $\sim 31$ binary search iterations |
| **Worst-Case Runtime** | **TLE** ($> 5\text{ s}$) | **TLE** ($> 3\text{ s}$) | **$< 1\text{ ms}$** |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Brute Force ($\mathcal{O}(\text{ans})$ - TLE)
```text
function nthUglyNumberNaive(n, a, b, c):
    count = 0
    num = 0
    while count < n:
        num += 1
        if num % a == 0 or num % b == 0 or num % c == 0:
            count += 1
    return num
```

### Method 2: 3-Pointer Merge ($\mathcal{O}(n)$ - TLE for $n = 10^9$)
```text
function nthUglyNumberMerge(n, a, b, c):
    multA = a, multB = b, multC = c
    ans = 0
    for i from 1 to n:
        ans = min(multA, multB, multC)
        if ans == multA: multA += a
        if ans == multB: multB += b
        if ans == multC: multC += c
    return ans
```

### Method 3: Binary Search + Inclusion-Exclusion (Optimal - Pro)
```text
MAX_ANS = 2000000000

function gcd(x, y):
    while y != 0:
        x, y = y, x % y
    return x

function safeLcm(x, y):
    q = x / gcd(x, y)
    if q > MAX_ANS / y:
        return MAX_ANS + 1
    return q * y

function nthUglyNumber(n, a, b, c):
    ab = safeLcm(a, b)
    bc = safeLcm(b, c)
    ac = safeLcm(a, c)
    abc = safeLcm(ab, c)

    low = 1
    high = MAX_ANS
    while low < high:
        mid = low + (high - low) // 2
        count = mid // a + mid // b + mid // c
                - mid // ab - mid // bc - mid // ac
                + mid // abc
        if count >= n:
            high = mid
        else:
            low = mid + 1
    return low
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
class Solution {
    private static final long MAX_ANS = 2_000_000_000L;

    private long gcd(long x, long y) {
        while (y != 0) {
            long temp = x % y;
            x = y;
            y = temp;
        }
        return x;
    }

    /**
     * Computes LCM safely, capping above MAX_ANS to avoid 64-bit signed overflow.
     */
    private long safeLcm(long x, long y) {
        long q = x / gcd(x, y);
        if (q > MAX_ANS / y) {
            return MAX_ANS + 1;
        }
        return q * y;
    }

    /**
     * Finds the n-th positive integer divisible by a, b, or c.
     */
    public int nthUglyNumber(int n, int a, int b, int c) {
        long la = a, lb = b, lc = c;
        long ab = safeLcm(la, lb);
        long bc = safeLcm(lb, lc);
        long ac = safeLcm(la, lc);
        long abc = safeLcm(ab, lc);

        long low = 1;
        long high = MAX_ANS;

        while (low < high) {
            long mid = low + ((high - low) >>> 1);
            long count = (mid / la) + (mid / lb) + (mid / lc)
                       - (mid / ab) - (mid / bc) - (mid / ac)
                       + (mid / abc);

            if (count >= n) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return (int) low;
    }
}
```

---

### Python3

```python
import math

class Solution:
    def nthUglyNumber(self, n: int, a: int, b: int, c: int) -> int:
        """
        Finds the n-th ugly number using Binary Search and Inclusion-Exclusion.
        Python's arbitrary-precision integers natively eliminate overflow.
        """
        ab = math.lcm(a, b)
        bc = math.lcm(b, c)
        ac = math.lcm(a, c)
        abc = math.lcm(ab, c)

        low, high = 1, 2_000_000_000

        while low < high:
            mid = (low + high) >> 1
            count = (
                mid // a + mid // b + mid // c
                - mid // ab - mid // bc - mid // ac
                + mid // abc
            )

            if count >= n:
                high = mid
            else:
                low = mid + 1

        return low
```

---

### C++ (17)

```cpp
#include <numeric>

class Solution {
private:
    static constexpr long long MAX_ANS = 2000000000LL;

    long long safeLcm(long long x, long long y) {
        long long q = x / std::gcd(x, y);
        if (q > MAX_ANS / y) {
            return MAX_ANS + 1;
        }
        return q * y;
    }

public:
    /**
     * @brief Returns the n-th integer divisible by a, b, or c.
     */
    int nthUglyNumber(int n, int a, int b, int c) {
        long long la = a, lb = b, lc = c;
        long long ab = safeLcm(la, lb);
        long long bc = safeLcm(lb, lc);
        long long ac = safeLcm(la, lc);
        long long abc = safeLcm(ab, lc);

        long long low = 1;
        long long high = MAX_ANS;

        while (low < high) {
            long long mid = low + ((high - low) >> 1);
            long long count = (mid / la) + (mid / lb) + (mid / lc)
                            - (mid / ab) - (mid / bc) - (mid / ac)
                            + (mid / abc);

            if (count >= n) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return static_cast<int>(low);
    }
};
```

---

### C

```c
#define MAX_ANS 2000000000LL

static long long gcd(long long x, long long y) {
    while (y != 0) {
        long long temp = x % y;
        x = y;
        y = temp;
    }
    return x;
}

static long long safeLcm(long long x, long long y) {
    long long q = x / gcd(x, y);
    if (q > MAX_ANS / y) {
        return MAX_ANS + 1;
    }
    return q * y;
}

int nthUglyNumber(int n, int a, int b, int c) {
    long long la = a, lb = b, lc = c;
    long long ab = safeLcm(la, lb);
    long long bc = safeLcm(lb, lc);
    long long ac = safeLcm(la, lc);
    long long abc = safeLcm(ab, lc);

    long long low = 1;
    long long high = MAX_ANS;

    while (low < high) {
        long long mid = low + ((high - low) >> 1);
        long long count = (mid / la) + (mid / lb) + (mid / lc)
                        - (mid / ab) - (mid / bc) - (mid / ac)
                        + (mid / abc);

        if (count >= n) {
            high = mid;
        } else {
            low = mid + 1;
        }
    }

    return (int)low;
}
```

---

### C#

```csharp
public class Solution {
    private const long MAX_ANS = 2000000000L;

    private long Gcd(long x, long y) {
        while (y != 0) {
            long temp = x % y;
            x = y;
            y = temp;
        }
        return x;
    }

    private long SafeLcm(long x, long y) {
        long q = x / Gcd(x, y);
        if (q > MAX_ANS / y) {
            return MAX_ANS + 1;
        }
        return q * y;
    }

    public int NthUglyNumber(int n, int a, int b, int c) {
        long la = a, lb = b, lc = c;
        long ab = SafeLcm(la, lb);
        long bc = SafeLcm(lb, lc);
        long ac = SafeLcm(la, lc);
        long abc = SafeLcm(ab, lc);

        long low = 1;
        long high = MAX_ANS;

        while (low < high) {
            long mid = low + ((high - low) >> 1);
            long count = (mid / la) + (mid / lb) + (mid / lc)
                       - (mid / ab) - (mid / bc) - (mid / ac)
                       + (mid / abc);

            if (count >= n) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return (int)low;
    }
}
```

---

### Javascript (Node v22)

```javascript
/**
 * @param {number} n
 * @param {number} a
 * @param {number} b
 * @param {number} c
 * @return {number}
 */
var nthUglyNumber = function(n, a, b, c) {
    const MAX_ANS = 2000000000n;

    const gcd = (x, y) => {
        while (y !== 0n) {
            const temp = x % y;
            x = y;
            y = temp;
        }
        return x;
    };

    const safeLcm = (x, y) => {
        const q = x / gcd(x, y);
        if (q > MAX_ANS / y) {
            return MAX_ANS + 1n;
        }
        return q * y;
    };

    const bigN = BigInt(n);
    const bigA = BigInt(a);
    const bigB = BigInt(b);
    const bigC = BigInt(c);

    const ab = safeLcm(bigA, bigB);
    const bc = safeLcm(bigB, bigC);
    const ac = safeLcm(bigA, bigC);
    const abc = safeLcm(ab, bigC);

    let low = 1n;
    let high = MAX_ANS;

    while (low < high) {
        const mid = (low + high) >> 1n;
        const count = (mid / bigA) + (mid / bigB) + (mid / bigC)
                    - (mid / ab) - (mid / bc) - (mid / ac)
                    + (mid / abc);

        if (count >= bigN) {
            high = mid;
        } else {
            low = mid + 1n;
        }
    }

    return Number(low);
};
```

---

### Typescript

```typescript
function nthUglyNumber(n: number, a: number, b: number, c: number): number {
    const MAX_ANS = 2000000000n;

    const gcd = (x: bigint, y: bigint): bigint => {
        while (y !== 0n) {
            const temp = x % y;
            x = y;
            y = temp;
        }
        return x;
    };

    const safeLcm = (x: bigint, y: bigint): bigint => {
        const q = x / gcd(x, y);
        if (q > MAX_ANS / y) {
            return MAX_ANS + 1n;
        }
        return q * y;
    };

    const bigN = BigInt(n);
    const bigA = BigInt(a);
    const bigB = BigInt(b);
    const bigC = BigInt(c);

    const ab = safeLcm(bigA, bigB);
    const bc = safeLcm(bigB, bigC);
    const ac = safeLcm(bigA, bigC);
    const abc = safeLcm(ab, bigC);

    let low = 1n;
    let high = MAX_ANS;

    while (low < high) {
        const mid = (low + high) >> 1n;
        const count = (mid / bigA) + (mid / bigB) + (mid / bigC)
                    - (mid / ab) - (mid / bc) - (mid / ac)
                    + (mid / abc);

        if (count >= bigN) {
            high = mid;
        } else {
            low = mid + 1n;
        }
    }

    return Number(low);
}
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Precomputing 4 LCM Values:** Each Euclidean `gcd` takes $\mathcal{O}(\log(\max(a, b, c)))$ steps ($\le 30$ modulo operations).
- **Binary Search Loop:** The search interval $[1, 2 \times 10^9]$ shrinks by half each iteration, taking $\lceil \log_2(2 \times 10^9) \rceil = 31$ iterations. Each iteration executes 7 constant-time integer divisions.
- **Total Time Complexity:** $\mathcal{O}(\log(\text{MAX\_ANS}) + \log(\max(a, b, c)))$, executing in **$\approx 31$ iterations ($< 1\text{ ms}$)**.

### Space Complexity
- Only scalar primitive variables (`low`, `high`, `mid`, `ab`, `bc`, `ac`, `abc`) are stored.
- **Total Auxiliary Space:** $\mathcal{O}(1)$ constant space.

---

## 10. Edge Cases & Defensive Engineering

1. **Duplicate / Multiple Inputs (`a = 2, b = 3, c = 4`):**
   - Here $\text{lcm}(2, 4) = 4$ and $\text{lcm}(2, 3, 4) = 12$. Inclusion-Exclusion handles overlapping or redundant divisors seamlessly without special-case filtering.
2. **All Divisors Equal (`a = b = c = 1`):**
   - $f(x) = x + x + x - x - x - x + x = x$. Binary search cleanly returns `n`.
3. **64-bit / 32-bit Overflow Protection (`lcm(a, b, c)`):**
   - Even if $a, b, c \le 10^9$ exceeded the $10^{18}$ product bound, `safeLcm` checks `q > MAX_ANS / y` before multiplying and caps at `MAX_ANS + 1`, avoiding overflow completely.
   - In JavaScript/TypeScript, `BigInt` avoids IEEE-754 53-bit precision loss when computing LCMs around $10^{17}$ (note that standard JS `Number.MAX_SAFE_INTEGER` is $9 \times 10^{15}$, which `ab * c` easily exceeds!).
4. **Non-Ugly Candidate Equal to Count $n$:**
   - Binary search strictly takes `high = mid` when `count >= n` (lower-bound search), guaranteeing convergence to the smallest $x$ whose count reaches $n$, which is mathematically proven to be a true multiple.

---

## 11. Testing & Validation Matrix

| Test Case | `n` | `a` | `b` | `c` | Expected | Key Verification Angle |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Ex 1** | `3` | `2` | `3` | `5` | `4` | Basic distinct primes |
| **Ex 2** | `4` | `2` | `3` | `4` | `6` | Redundant divisor ($2 \mid 4$) |
| **Ex 3** | `5` | `2` | `11` | `13` | `10` | Sparse primes |
| **Ex 4** | `1000000000` | `2` | `217983653` | `336916467` | `1999999984` | Extreme scale + large LCM precision (`BigInt` / `long`) |
| **Edge 1** | `5` | `1` | `1` | `1` | `5` | Identical divisors ($a = b = c = 1$) |
| **Edge 2** | `1` | `1000000000` | `1000000000` | `1000000000` | `1000000000` | Minimum $n = 1$ with max divisor |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **"Find the $n$-th element satisfying property $P$":** Immediately test whether `count(<= x)` is monotonic in $x$. If yes, switch from generation ($\mathcal{O}(n)$) to **Binary Search on Answer** ($\mathcal{O}(\log(\text{MAX}))$).
- **Union of Multiples $\implies$ Inclusion-Exclusion:** Add single divisors, subtract pairwise LCMs, add the triple LCM.
- **Guard JavaScript against `> 2^53` Precision Bugs:** In JS/TS, products like $10^{17}$ lose integer precision in standard `number`. Always use `BigInt` (`0n`) for GCD/LCM and binary search midpoints!
