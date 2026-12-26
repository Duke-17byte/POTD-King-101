# Toggle Light Bulbs (LeetCode 3842)

> **Date:** 26-12-2026  
> **Difficulty:** Easy  
> **Platform:** LeetCode (POTD)  
> **Link:** [Toggle Light Bulbs](https://leetcode.com/problems/toggle-light-bulbs/description/?envType=daily-question&envId=2026-12-26)  
> **Topics:** `Array` · `Hash Table` · `Sorting` · `Counting` · `Parity / XOR`  
> **Optimal Complexity:** $\mathcal{O}(n + U)$ Time ($\mathcal{O}(n)$ for $U = 100$) · $\mathcal{O}(1)$ Auxiliary Space

---

## 1. Problem Statement

You have `100` light bulbs numbered `1` to `100`, all initially **off**. Given an integer list `bulbs` where each entry `b` lies in `[1 .. 100]`, process elements left to right:
- If bulb `b` is currently **off**, turn it **on**.
- If bulb `b` is currently **on**, turn it **off**.

Return a list of the light bulb numbers that remain **on** at the end, **sorted in ascending order** (or `[]` if none are on).

---

## 2. Examples & Visual Walkthroughs

### Example 1 (`bulbs = [10, 30, 20, 10]`)
- **Input:** `bulbs = [10, 30, 20, 10]`
- **Output:** `[20, 30]`
- **Step-by-Step Toggle Timeline:**
  ```text
  Start        : All OFF {}
  bulbs[0] = 10: { 10 }          (10: OFF -> ON)
  bulbs[1] = 30: { 10, 30 }      (30: OFF -> ON)
  bulbs[2] = 20: { 10, 20, 30 }  (20: OFF -> ON)
  bulbs[3] = 10: { 20, 30 }      (10: ON  -> OFF)
  ─────────────────────────────────────────────────
  Sorted ON    : [20, 30]
  ```

---

### Example 2 (`bulbs = [100, 100]`)
- **Input:** `bulbs = [100, 100]`
- **Output:** `[]`
- **Explanation:** Bulb `100` turns **on**, then immediately turns **off** again $\implies$ empty list `[]`.

---

## 3. Constraints & Scale Analysis

| Constraint | Value | What It Tells Us |
| :--- | :--- | :--- |
| Array length ($n$) | $1 \le \text{bulbs.length} \le 100$ | Tiny $n$, yet $\mathcal{O}(n + U)$ beats sorting-based solutions both asymptotically and practically. |
| Bulb IDs ($U$) | $1 \le \text{bulbs}[i] \le 100$ | Universe size $U = 100$ is tiny and fixed $\implies$ scanning `1..100` yields **sorted output with zero sorting overhead**! |

---

## 4. Visual Architecture: Bucket Parity (`st[1..100]`) Beats Sorting!

Notice two fundamental observations:
1. **Order Independence (Parity Only!):** Since every toggle flips state (`0 -> 1 -> 0`), a bulb ends **ON** if and only if its label appears an **odd** number of times (`count[b] % 2 == 1`), i.e., **`st[b] ^= 1`**!
2. **Bucket Sort for Free:** Because every bulb ID lies in `[1 .. 100]`, scanning `b = 1` up to `100` visits active bulbs in **strictly ascending order automatically**!

```text
  Input bulbs: [ 10,  30,  20,  10 ]
                  │    │    │    │
                  ▼    ▼    ▼    ▼
  st[1..100]: ... 0 .. 1 .. 1 .. 0 ...   (st[10] = 1^1 = 0, st[20] = 1, st[30] = 1)
                  │    │    │
                  ▼    ▼    ▼
  Scan 1 -> 100: skips 10 (0), picks 20 (1), picks 30 (1)  ===>  [20, 30]
```

*(Interview Follow-Up Note: What if bulb IDs could go up to $10^9$? Then `st[101]` wouldn't fit in RAM, so you would switch to **Method 2: Sort + Odd-Run Scan** or a **Hash Map** in $\mathcal{O}(n \log n)$ Time and $\mathcal{O}(1)$ / $\mathcal{O}(n)$ Space!)*

---

## 5. Flowchart of Optimal $\mathcal{O}(n + U)$ Algorithm

```mermaid
flowchart TD
    Start(["Start: toggleLightBulbs(bulbs)"]) --> Init["Allocate boolean/int array st[0..100] = 0"]
    Init --> Tog{"For each b in bulbs"}
    Tog -- "Next b" --> Xor["st[b] ^= 1"]
    Xor --> Tog
    Tog -- "Done" --> Collect["Create empty result list ans<br/>For i = 1 to 100:<br/>If st[i] == 1 -> append i to ans"]
    Collect --> Ret(["Return ans"])

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
```

---

## 6. Step-by-Step Simulation Table

Tracing **Example 1**: `bulbs = [10, 30, 20, 10]`:

| Step | `b` | `st[10]` | `st[20]` | `st[30]` | Remaining `st[*]` | Active Bulbs Summary |
| :---: | :-: | :-: | :-: | :-: | :-: | :--- |
| Init | — | `0` | `0` | `0` | `0` | `{}` |
| `0` | `10` | **`1`** | `0` | `0` | `0` | `{10}` |
| `1` | `30` | `1` | `0` | **`1`** | `0` | `{10, 30}` |
| `2` | `20` | `1` | **`1`** | `1` | `0` | `{10, 20, 30}` |
| `3` | `10` | **`0`** | `1` | `1` | `0` | `{20, 30}` |

Final scan `i = 1 .. 100` collects `[20, 30]`.

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Active Set + Final Sort ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space)
- **Concept:** Insert `b` into a `HashSet` if missing, or remove it if present. Convert the set to an array/list and sort ascending.
- **Pseudocode:**
```text
function toggleLightBulbs_Set(bulbs):
    on = empty set
    for b in bulbs:
        if b in on: on.remove(b)
        else:       on.add(b)
    return sort(list(on))
```

---

### Method 2: Interview Generalization ($1 \le \text{bulbs}[i] \le 10^9$) — Sort & Count Odd Runs ($\mathcal{O}(n \log n)$ Time, $\mathcal{O}(1)$ Extra Space)
- **Concept:** Sort `bulbs` in-place, then group equal consecutive values; append a value iff its group length is **odd**!
- **Pseudocode:**
```text
function toggleLightBulbs_SortRuns(bulbs):
    sort(bulbs)
    ans = []
    i = 0
    while i < len(bulbs):
        j = i
        while j < len(bulbs) and bulbs[j] == bulbs[i]:
            j += 1
        if (j - i) % 2 == 1:
            ans.append(bulbs[i])
        i = j
    return ans
```

---

### Method 3: Pro — Bounded Parity Array `st[1..100]` ($\mathcal{O}(n + U)$ Time, $\mathcal{O}(U)$ Space)
- **The Key Optimization:** Since bulb IDs lie in `1..100`, flip `st[b] ^= 1` in $\mathcal{O}(1)$ per item and scan `1..100` once — zero sorting, zero hash tables!
- **Pseudocode:**
```text
function toggleLightBulbs_Pro(bulbs):
    st = int[101] initialized 0
    for b in bulbs:
        st[b] ^= 1
    ans = []
    for i from 1 to 100:
        if st[i] == 1:
            ans.append(i)
    return ans
```

---

## 8. Multi-Language Implementations

### Java

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {
        int[] st = new int[101];
        for (int b : bulbs) {
            st[b] ^= 1;
        }

        List<Integer> ans = new ArrayList<>();
        for (int i = 1; i <= 100; i++) {
            if (st[i] == 1) {
                ans.add(i);
            }
        }
        return ans;
    }
}
```

---

### Python 3

```python
class Solution:
    def toggleLightBulbs(self, bulbs: list[int]) -> list[int]:
        st = [0] * 101
        for b in bulbs:
            st[b] ^= 1
        return [i for i in range(1, 101) if st[i] == 1]
```

---

### C

```c
#include <stdlib.h>

/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
int* toggleLightBulbs(int* bulbs, int bulbsSize, int* returnSize) {
    int st[101] = {0};
    for (int i = 0; i < bulbsSize; i++) {
        st[bulbs[i]] ^= 1;
    }

    int count = 0;
    for (int i = 1; i <= 100; i++) {
        count += st[i];
    }

    int* ans = (int*)malloc((count > 0 ? count : 1) * sizeof(int));
    int idx = 0;
    for (int i = 1; i <= 100; i++) {
        if (st[i]) {
            ans[idx++] = i;
        }
    }

    *returnSize = count;
    return ans;
}
```

---

### C++

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        int st[101] = {0};
        for (int b : bulbs) {
            st[b] ^= 1;
        }

        vector<int> ans;
        for (int i = 1; i <= 100; i++) {
            if (st[i] == 1) {
                ans.push_back(i);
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

public class Solution {
    public IList<int> ToggleLightBulbs(IList<int> bulbs) {
        int[] st = new int[101];
        foreach (int b in bulbs) {
            st[b] ^= 1;
        }

        List<int> ans = new List<int>();
        for (int i = 1; i <= 100; i++) {
            if (st[i] == 1) {
                ans.Add(i);
            }
        }
        return ans;
    }
}
```

---

### JavaScript

```javascript
/**
 * @param {number[]} bulbs
 * @return {number[]}
 */
var toggleLightBulbs = function(bulbs) {
    const st = new Uint8Array(101);
    for (let i = 0; i < bulbs.length; i++) {
        st[bulbs[i]] ^= 1;
    }

    const ans = [];
    for (let i = 1; i <= 100; i++) {
        if (st[i] === 1) {
            ans.push(i);
        }
    }
    return ans;
};
```

---

### TypeScript

```typescript
function toggleLightBulbs(bulbs: number[]): number[] {
    const st = new Uint8Array(101);
    for (let i = 0; i < bulbs.length; i++) {
        st[bulbs[i]] ^= 1;
    }

    const ans: number[] = [];
    for (let i = 1; i <= 100; i++) {
        if (st[i] === 1) {
            ans.push(i);
        }
    }
    return ans;
}
```

---

## 9. Complexity Analysis

| Method | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **Hash Set + Sort** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(n)$ | Works for large arbitrary IDs |
| **Sort Input + Odd Runs** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(1)$ extra | Works up to $10^9$ IDs |
| **Bounded XOR Array `st[101]` (Pro)** | **$\mathcal{O}(n + U)$** *($U = 100$)* | **$\mathcal{O}(1)$** | **Fastest, sorted output for free** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Pitfall | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **All bulbs cancel out (`[100, 100]`)** | Calling `malloc(0)` in C can return `NULL` or trigger harness issues on empty output. | Allocates `(count > 0 ? count : 1) * sizeof(int)` and sets `*returnSize = 0`. |
| **Java / C# parameter type mismatch** | Using `int[] bulbs` when LeetCode passes `List<Integer>` / `IList<int>`. | Uses `List<Integer>` (Java) and `IList<int>` (C#) matching LeetCode 3842's exact signature. |
| **Zero-indexed loop (`0..99`) vs `1..100`** | Off-by-one skipping bulb `100` (`for (i = 0; i < 100; i++)`). | Allocates size `101` (`0..100`) and scans `for (i = 1; i <= 100; i++)`. |

---

## 11. Key Takeaways

1. **Self-canceling toggles depend only on count parity:** `XOR` with `1` cleanly tracks odd vs even toggle counts in a single bit.
2. **Use bounded value ranges to eliminate sorting:** Whenever IDs satisfy `1 <= id <= 100`, an index-mapped array produces sorted output in $\mathcal{O}(U)$ automatically!
3. **Know the unbounded follow-up:** If IDs can reach $10^9$, sorting the array and emitting odd-length groups achieves $\mathcal{O}(n \log n)$ without allocating a giant table.
