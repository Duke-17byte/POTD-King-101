# GeeksforGeeks Problem of the Day: Initial Arrangement of Cards

- **Problem Link:** [GeeksforGeeks - Card Rotation (Initial Arrangement of Cards)](https://www.geeksforgeeks.org/problems/card-rotation5834/1)
- **Difficulty:** Medium
- **Topic Tags:** Fenwick Tree (Binary Indexed Tree), Binary Lifting, Queue Simulation, Josephus Pattern, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Adobe, Flipkart)

---

## 1. Problem Statement

Given an integer $n$ ($1 \le n \le 10^5$), construct an initial deck arrangement of the numbers `1` through `n` (placed top-to-bottom / front-to-back) such that executing the following procedure for every `k` from `1` to `n` removes the cards in exact sequence `1, 2, 3, ..., n`:
1. Repeat `k` times: take the card at the **front** of the deck and move it to the **back**.
2. Remove and discard the card now at the **front** — it **must** equal `k`.

Return the initial permutation of size $n$.

---

## 2. Examples & Visual Explanations

### Example 1 (`n = 4`)
- **Input:** `n = 4`
- **Output:** `[2, 1, 4, 3]`
- **Forward Verification:**
  ```text
  Start:            [ 2, 1, 4, 3 ]
  k = 1 (move 1):   [ 1, 4, 3, 2 ]  -> pop front '1' -> remaining: [ 4, 3, 2 ]
  k = 2 (move 2):   [ 2, 4, 3 ]     -> pop front '2' -> remaining: [ 4, 3 ]
  k = 3 (move 3):   [ 3, 4 ]        -> pop front '3' -> remaining: [ 4 ]
  k = 4 (move 4):   [ 4 ]           -> pop front '4' -> remaining: []
  Removed order:    1, 2, 3, 4  (Valid!)
  ```

---

### Example 2 (`n = 3`)
- **Input:** `n = 3`
- **Output:** `[3, 1, 2]`
- **Forward Verification:**
  ```text
  Start:            [ 3, 1, 2 ]
  k = 1 (move 1):   [ 1, 2, 3 ] -> pop '1' -> [ 2, 3 ]
  k = 2 (move 2):   [ 2, 3 ]    -> pop '2' -> [ 3 ]
  k = 3 (move 3):   [ 3 ]       -> pop '3' -> []
  ```

---

## 3. Constraints & Scale Analysis

- $1 \le n \le 10^5$
- **Expected Time Complexity:** $\mathcal{O}(n \log n)$
- **Expected Auxiliary Space:** $\mathcal{O}(n)$

> [!WARNING]
> **Why Simulating a Queue Causes Time Limit Exceeded (TLE)!**  
> Rotating a queue `k` times for each $k = 1 \dots n$ costs $1 + 2 + \dots + n \approx 5 \times 10^9$ queue operations at $n = 10^5$! Even using modulo `k % rem` still averages $\sim \frac{n^2}{4} \approx 2.5 \times 10^9$ operations, which **times out** at $n = 10^5$. We need **$\mathcal{O}(n \log n)$** via order-statistic lookup!

---

## 4. Visual Architecture: Empty-Slot Order Statistics + BIT Binary Lifting

Instead of physically moving cards around a queue, keep an array `ans[0 .. n - 1]` of initially **empty** slots (each marked `1` in a Fenwick Tree `bit[1 .. n]`).

### Key Observation (Josephus-Style Rank Tracking)
Suppose `rem = n - k + 1` empty slots remain (`0`-based ranks `0 .. rem - 1`), and `rank` is the `0`-based rank of the current deck front among those remaining empty slots (initially `rank = 0` at `k = 1`):
1. Rotating the deck `k` times skips **`k`** remaining empty slots circularly:
   $$\text{rank} = (\text{rank} + k) \bmod \text{rem}$$
2. Let `target = rank + 1` (`1`-based order statistic among remaining `1`s).
3. Find the **`target`-th `1`** in `bit[1 .. n]` using **Fenwick Binary Lifting** in $\mathcal{O}(\log n)$:
   - Binary lifting finds the largest index `idx` (`0 .. n`) whose prefix sum is strictly `< target`.
   - Then 0-based index `idx` IS the `target`-th empty slot!
4. Set `ans[idx] = k` and decrement `bit[idx + 1]` by `1`!
5. Because slot `rank` was just filled/removed, all slots after it shift left by `1`, meaning `rank` already points to the next front slot modulo `rem - 1`!

```text
  Tracing n = 4 (empty slots = [0, 1, 2, 3], initially bit = [_, 1, 2, 1, 4]):

  k = 1, rem = 4: rank = (0 + 1) % 4 = 1  -> 2nd empty slot = index 1 -> ans[1] = 1, empty=[0, 2, 3]
  k = 2, rem = 3: rank = (1 + 2) % 3 = 0  -> 1st empty slot = index 0 -> ans[0] = 2, empty=[2, 3]
  k = 3, rem = 2: rank = (0 + 3) % 2 = 1  -> 2nd empty slot = index 3 -> ans[3] = 3, empty=[2]
  k = 4, rem = 1: rank = (1 + 4) % 1 = 0  -> 1st empty slot = index 2 -> ans[2] = 4, empty=[]

  Result: ans = [2, 1, 4, 3]!
```

---

## 5. Flowchart of Optimal $\mathcal{O}(n \log n)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: rotation(n)"]) --> Init["Init bit[i] = i & -i for i=1..n; compute maxPow2 <= n; rank = 0"]
    Init --> Loop{"For k = 1 to n"}
    Loop -- "Done" --> Ret(["Return ans[0 .. n - 1]"])
    Loop -- "Next k" --> Rem["rem = n - k + 1; rank = (rank + k) % rem; target = rank + 1"]
    Rem --> Lift["Fenwick Binary Lifting: find largest idx with prefixSum(idx) < target"]
    Lift --> Place["ans[idx] = k; addBit(idx + 1, -1)"] --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Lift fill:#6A1B9A,stroke:#4A148C,color:#fff
    style Place fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Ret fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace (`n = 5`)

| Step `k` | `rem` | `rank = (rank + k) % rem` | `target = rank + 1` | Remaining Empty Slots | Chosen `idx` | `ans[0..4]` |
| :-: | :-: | :-: | :-: | :--- | :-: | :--- |
| Init | — | `0` | — | `[0, 1, 2, 3, 4]` | — | `[_, _, _, _, _]` |
| `1` | `5` | `(0 + 1) % 5 = 1` | `2` | `[0, 1, 2, 3, 4]` | `1` | `[_, 1, _, _, _]` |
| `2` | `4` | `(1 + 2) % 4 = 3` | `4` | `[0, 2, 3, 4]` | `4` | `[_, 1, _, _, 2]` |
| `3` | `3` | `(3 + 3) % 3 = 0` | `1` | `[0, 2, 3]` | `0` | `[3, 1, _, _, 2]` |
| `4` | `2` | `(0 + 4) % 2 = 0` | `1` | `[2, 3]` | `2` | `[3, 1, 4, _, 2]` |
| `5` | `1` | `(0 + 5) % 1 = 0` | `1` | `[3]` | `3` | **`[3, 1, 4, 5, 2]`** |

Forward check on `[3, 1, 4, 5, 2]`:
- Move 1 $\to$ pop `1` (`[4, 5, 2, 3]`) $\to$ move 2 $\to$ pop `2` (`[3, 4, 5]`) $\to$ move 3 $\to$ pop `3` (`[4, 5]`) $\to$ move 4 $\to$ pop `4` (`[5]`) $\to$ move 5 $\to$ pop `5`!

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Full Unreduced Queue Simulation ($\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Put indices `0 .. n - 1` into a queue. For each `k = 1 .. n`, pop and push `k` times without modulo reduction, then pop the front index `pos` and set `ans[pos] = k`.
- **Why it fails:** Performs $\frac{n(n + 1)}{2} \approx 5 \times 10^9$ queue operations for $n = 10^5$ (**TLE**).
- **Pseudocode:**
```text
function rotation_Naive(n):
    q = Queue([0, 1, ..., n - 1])
    ans = [0] * n
    for k from 1 to n:
        for step from 1 to k:
            q.push(q.pop())
        pos = q.pop()
        ans[pos] = k
    return ans
```

---

### Method 2: Better — Modulo-Reduced Queue Simulation ($\mathcal{O}(n^2)$ Worst Case, $\mathcal{O}(n)$ Space)
- **Improvement:** Reduce the rotation count to `k % q.size()` each step.
- **Why it still TLEs:** On average `k % (n - k + 1)` is still $\Theta(n - k)$, so total operations remain $\Theta(n^2) \approx 2 \times 10^9$ at $n = 10^5$.
- **Pseudocode:**
```text
function rotation_Better(n):
    q = Queue([0, 1, ..., n - 1])
    ans = [0] * n
    for k from 1 to n:
        rot = k % q.size()
        for step from 1 to rot:
            q.push(q.pop())
        ans[q.pop()] = k
    return ans
```

---

### Method 3: Pro — Fenwick Tree Binary Lifting ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **The Key Optimization:** Maintain empty slot counts in a Fenwick Tree (`bit[i] = i & -i` initially in $\mathcal{O}(n)$). Compute `rank = (rank + k) % rem`, jump directly to the `(rank + 1)`-th empty slot via **BIT Binary Lifting** in $\le 17$ iterations ($\mathcal{O}(\log n)$), write `k`, and mark the slot occupied (`add(idx + 1, -1)`).
- **Pseudocode:**
```text
function rotation_Pro(n):
    bit = [0] * (n + 1)
    for i from 1 to n: bit[i] = i & -i
    maxPow2 = highestPowerOf2(n)
    ans = [0] * n
    rank = 0

    for k from 1 to n:
        rem = n - k + 1
        rank = (rank + k) % rem
        target = rank + 1

        idx = 0
        accum = 0
        step = maxPow2
        while step > 0:
            nxt = idx + step
            if nxt <= n and accum + bit[nxt] < target:
                idx = nxt
                accum += bit[nxt]
            step >>= 1

        ans[idx] = k
        // Mark 1-based slot (idx + 1) as occupied
        i = idx + 1
        while i <= n:
            bit[i] -= 1
            i += i & -i

    return ans
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.ArrayList;

class Solution {
    public ArrayList<Integer> rotation(int n) {
        // Step 1: Initialize Fenwick Tree in O(n) where every slot 1..n starts empty (value 1)
        // Node bit[i] covers 'i & -i' elements, so its initial sum equals (i & -i)
        int[] bit = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            bit[i] = i & -i;
        }

        // Step 2: Precompute largest power of 2 <= n for Fenwick binary lifting
        int maxPow2 = 1;
        while ((maxPow2 << 1) <= n) {
            maxPow2 <<= 1;
        }

        int[] placed = new int[n];
        int rank = 0; // 0-based position of current deck front among remaining empty slots

        // Step 3: Place card values k = 1..n into their target positions in O(n log n) total
        for (int k = 1; k <= n; k++) {
            int rem = n - k + 1;           // Number of empty slots left
            rank = (rank + k) % rem;       // Advance k rotations circularly
            int target = rank + 1;         // Convert to 1-based order statistic

            // Step 4: Binary lift on BIT to find largest idx with prefixSum(idx) < target
            int idx = 0;
            int accum = 0;
            for (int step = maxPow2; step > 0; step >>= 1) {
                int nxt = idx + step;
                if (nxt <= n && accum + bit[nxt] < target) {
                    idx = nxt;
                    accum += bit[nxt];
                }
            }

            // idx (0-based) is the target-th empty slot -> assign card k
            placed[idx] = k;

            // Step 5: Mark 1-based slot (idx + 1) as occupied (-1 in Fenwick Tree)
            for (int i = idx + 1; i <= n; i += i & -i) {
                bit[i] -= 1;
            }
        }

        // Step 6: Convert primitive array to ArrayList<Integer> as required by signature
        ArrayList<Integer> ans = new ArrayList<>(n);
        for (int x : placed) {
            ans.add(x);
        }
        return ans;
    }
}
```

---

### Python 3

```python
class Solution:
    def rotation(self, n: int) -> list[int]:
        # Step 1: Build Fenwick Tree in O(n) where every slot 1..n starts empty (1)
        bit = [i & -i for i in range(n + 1)]

        # Step 2: Highest power of 2 <= n for binary lifting
        max_pow2 = 1 << (n.bit_length() - 1)

        ans = [0] * n
        rank = 0  # 0-based circular cursor among remaining empty slots

        # Step 3: Place each card k = 1..n at its simulated removal index
        for k in range(1, n + 1):
            rem = n - k + 1
            rank = (rank + k) % rem
            target = rank + 1  # 1-based order statistic

            # Step 4: Binary lift to find the target-th available empty slot
            idx = 0
            accum = 0
            step = max_pow2
            while step > 0:
                nxt = idx + step
                if nxt <= n and accum + bit[nxt] < target:
                    idx = nxt
                    accum += bit[nxt]
                step >>= 1

            # Store card k at 0-based position idx
            ans[idx] = k

            # Step 5: Decrement 1-based slot (idx + 1) in Fenwick Tree
            i = idx + 1
            while i <= n:
                bit[i] -= 1
                i += i & -i

        return ans
```

---

### C++ (17)

```cpp
#include <vector>
using namespace std;

class Solution {
  public:
    vector<int> rotation(int n) {
        // Step 1: Initialize Fenwick Tree in O(n) with every slot 1..n empty (count = 1)
        vector<int> bit(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            bit[i] = i & -i;
        }

        // Step 2: Compute highest power of 2 <= n for BIT binary lifting
        int maxPow2 = 1;
        while ((maxPow2 << 1) <= n) {
            maxPow2 <<= 1;
        }

        vector<int> ans(n, 0);
        int rank = 0; // 0-based position among remaining empty slots

        // Step 3: Simulate placement of cards 1..n in O(n log n)
        for (int k = 1; k <= n; k++) {
            int rem = n - k + 1;
            rank = (rank + k) % rem;
            int target = rank + 1;

            // Step 4: Locate the target-th empty slot via binary lifting
            int idx = 0;
            int accum = 0;
            for (int step = maxPow2; step > 0; step >>= 1) {
                int nxt = idx + step;
                if (nxt <= n && accum + bit[nxt] < target) {
                    idx = nxt;
                    accum += bit[nxt];
                }
            }

            // Place card k into 0-based index idx
            ans[idx] = k;

            // Step 5: Mark 1-based slot (idx + 1) as filled
            for (int i = idx + 1; i <= n; i += i & -i) {
                bit[i] -= 1;
            }
        }

        return ans;
    }
};
```

---

### C#

```csharp
using System.Collections.Generic;

class Solution {
    public List<int> rotation(int n) {
        // Step 1: Initialize Fenwick Tree of size n + 1 where every slot starts empty (1)
        int[] bit = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            bit[i] = i & -i;
        }

        // Step 2: Highest power of 2 <= n for BIT binary lifting
        int maxPow2 = 1;
        while ((maxPow2 << 1) <= n) {
            maxPow2 <<= 1;
        }

        int[] placed = new int[n];
        int rank = 0;

        // Step 3: Place card k (1..n) into its exact initial position
        for (int k = 1; k <= n; k++) {
            int rem = n - k + 1;
            rank = (rank + k) % rem;
            int target = rank + 1;

            // Step 4: Find the target-th empty slot using O(log n) binary lifting
            int idx = 0;
            int accum = 0;
            for (int step = maxPow2; step > 0; step >>= 1) {
                int nxt = idx + step;
                if (nxt <= n && accum + bit[nxt] < target) {
                    idx = nxt;
                    accum += bit[nxt];
                }
            }

            placed[idx] = k;

            // Step 5: Mark slot (idx + 1) as occupied in Fenwick Tree
            for (int i = idx + 1; i <= n; i += i & -i) {
                bit[i] -= 1;
            }
        }

        // Step 6: Convert to List<int>
        return new List<int>(placed);
    }
}
```

---

### JavaScript (Node v22)

```javascript
class Solution {
    /**
     * @param {number} n
     * @returns {number[]}
     */
    rotation(n) {
        // Step 1: Initialize Fenwick Tree in O(n) where each slot 1..n holds count 1 (empty)
        const bit = new Int32Array(n + 1);
        for (let i = 1; i <= n; i++) {
            bit[i] = i & -i;
        }

        // Step 2: Precompute largest power of 2 <= n for binary lifting
        let maxPow2 = 1;
        while ((maxPow2 << 1) <= n) {
            maxPow2 <<= 1;
        }

        const ans = new Array(n);
        let rank = 0; // 0-based position among remaining empty slots

        // Step 3: Determine initial slot for each card k = 1..n
        for (let k = 1; k <= n; k++) {
            const rem = n - k + 1;
            rank = (rank + k) % rem;
            const target = rank + 1; // 1-based order statistic

            // Step 4: Binary lift on Fenwick Tree to find the target-th remaining empty slot
            let idx = 0;
            let accum = 0;
            for (let step = maxPow2; step > 0; step >>= 1) {
                const nxt = idx + step;
                if (nxt <= n && accum + bit[nxt] < target) {
                    idx = nxt;
                    accum += bit[nxt];
                }
            }

            ans[idx] = k;

            // Step 5: Update Fenwick Tree to mark 1-based slot (idx + 1) as occupied
            for (let i = idx + 1; i <= n; i += i & -i) {
                bit[i] -= 1;
            }
        }

        return ans;
    }
}
```

---

## 9. Complexity Analysis

| Approach | Time Complexity | Space Complexity | Notes |
| :--- | :---: | :---: | :--- |
| **Method 1: Naive Queue** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | $\sim 5 \times 10^9$ steps at $n = 10^5$ (**TLE**). |
| **Method 2: Modulo Queue** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | Still $\sim 2.5 \times 10^9$ steps at $n = 10^5$ (**TLE**). |
| **Method 3: BIT Binary Lifting (Optimal)** | **$\mathcal{O}(n \log n)$** | **$\mathcal{O}(n)$** | Only ~17 operations per card ($\sim 1.7 \times 10^6$ total at $n = 10^5$). |

---

## 10. Edge Cases & Common Pitfalls

1. **Off-by-One Between `0`-Based `rank` and `1`-Based `target`:**
   - **Pitfall:** Passing `rank` directly into BIT binary lifting skips slot `0` when `rank == 0`.
   - **Fix:** Always query `target = rank + 1` (`1`-based order statistic), and write to `ans[idx]` (`0`-based)!
2. **Updating `bit[idx]` Instead of `bit[idx + 1]`:**
   - **Pitfall:** BIT is `1`-indexed (`1..n`), while `ans` is `0`-indexed (`0..n-1`); `add(0, -1)` infinite-loops on `i += i & -i` (`0 + 0 == 0`)!
   - **Fix:** Always update `bit` starting at **`idx + 1`**!
3. **Single Card (`n = 1`):**
   - **Trace:** `rem = 1`, `rank = (0 + 1) % 1 = 0`, `target = 1`, `idx = 0`, `ans = [1]`. Exact!

---

## 11. Key Takeaways & Interview Tips

- **Recognize Dynamic Circular Skip Patterns as Order-Statistic Problems:** Whenever you repeatedly jump `step % rem` around shrinking remaining slots (Josephus variations), a **Fenwick Tree with Binary Lifting** cuts $\mathcal{O}(n^2)$ simulation down to **$\mathcal{O}(n \log n)$** with ~15 lines of code!
- **`bit[i] = i & -i` Trick:** Initializing a Fenwick Tree of all `1`s in $\mathcal{O}(n)$ without $n$ calls to `update` is a clean interview bonus.
