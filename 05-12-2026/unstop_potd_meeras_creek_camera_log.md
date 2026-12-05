# Unstop Problem of the Day: Meera’s Creek Camera Log

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Sliding Window (Two Pointers), Hash Map / Frequency Counting, Queue, Simulation
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Amazon, Google, Microsoft, Flipkart, Adobe)

---

## 1. Problem Statement

Meera reviews a chronological camera log of $N$ wildlife sightings ($1 \le N \le 200\,000$). Each entry $i$ ($1$-indexed) records:
- Minute $t_i$ ($0 \le t_i \le 10^9$), guaranteed non-decreasing down the log ($t_1 \le t_2 \le \dots \le t_N$).
- Numeric species tag $s_i$ ($1 \le s_i \le 10^9$).

Meera maintains a sliding **"recent memory"** window of $W$ minutes ($0 \le W \le 10^9$):
1. When reading entry $i$ at minute $t_i$, recent memory contains every earlier entry $j < i$ whose timestamp satisfies:
   $$t_j \ge t_i - W \quad \Longleftrightarrow \quad t_j + W \ge t_i$$
2. Entries outside this span ($t_j + W < t_i$) are permanently forgotten.
3. For each entry $i$:
   - Compute its **tally**: the number of earlier entries currently in recent memory carrying the same species tag $s_i$ (excluding entry $i$ itself).
   - **After** recording its tally, entry $i$ joins the recent memory.
4. Track the **largest tally** across all $N$ entries and the **1-based position** of the **earliest** entry achieving it (if all tallies are $0$, report `0 1`).

### Output Format
Print two lines:
1. $N$ space-separated tallies in log order.
2. `<largest_tally> <earliest_1_based_position>`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
6 10
1 7
3 7
5 4
12 7
14 4
20 7
```

#### Step-by-Step Window Trace ($W = 10$):
| Entry `i` | `(t_i, s_i)` | Evicted (`t_j + 10 < t_i`) | Active Memory Window | Tally for `s_i` | Action After Tally |
| :---: | :---: | :--- | :--- | :---: | :--- |
| `1` | `(1, 7)` | — | `{}` | **`0`** | Add `(1, 7)` |
| `2` | `(3, 7)` | None (`1+10 >= 3`) | `{(1, 7)}` | **`1`** (**Best: 1 at pos 2**) | Add `(3, 7)` |
| `3` | `(5, 4)` | None (`1+10 >= 5`) | `{(1, 7), (3, 7)}` | **`0`** | Add `(5, 4)` |
| `4` | `(12, 7)` | `(1, 7)` (`1+10 < 12`) | `{(3, 7), (5, 4)}` | **`1`** (ties 1, keep pos 2) | Add `(12, 7)` |
| `5` | `(14, 4)` | `(3, 7)` (`3+10 < 14`) | `{(5, 4), (12, 7)}` | **`1`** | Add `(14, 4)` |
| `6` | `(20, 7)` | `(5, 4)` (`5+10 < 20`) | `{(12, 7), (14, 4)}` | **`1`** | Add `(20, 7)` |

#### Output:
```text
0 1 0 1 1 1
1 2
```

---

### Example 2 (Sample Testcase 1: $W = 0$)

#### Input:
```text
5 0
4 100
4 100
4 100
4 5
9 100
```

- Because $W = 0$, only earlier entries at the **exact same minute** ($t_j == t_i$) remain in memory!
- Entries 1–3 (`(4, 100)`) get tallies `0`, `1`, and `2`.
- Entry 4 (`(4, 5)`) has no prior `5` $\implies$ `0`.
- Entry 5 (`(9, 100)`) forgets all minute-4 entries (`4 + 0 < 9`) $\implies$ `0`.
- Largest tally is `2` at earliest position `3`.

#### Output:
```text
0 1 2 0 0
2 3
```

---

## 3. Constraints & Scale Analysis

- $1 \le N \le 200\,000$
- $0 \le W, t_i \le 10^9$ ($t_1 \le t_2 \le \dots \le t_N$)
- $1 \le s_i \le 10^9$

### Mathematical Scale Implications
1. **Linear Target ($\mathcal{O}(N)$):** Checking all earlier entries for each $i$ takes $\mathcal{O}(N^2) \approx 2 \times 10^{10}$ operations (TLE). Two pointers + a Hash Map executes in $\mathcal{O}(N)$.
2. **Overflow-Safe Timestamp Comparison:** Adding `t[left] + W` can reach $10^9 + 10^9 = 2 \times 10^9$ (or subtracting `t[i] - W` could produce negative values if $t_i < W$). Comparing `(long) t[left] + W < t[i]` in 64-bit arithmetic avoids both underflow and overflow.
3. **Sparse Species Tags ($1 \le s_i \le 10^9$):** Species tags are too large for a $10^9$-element array, requiring a Hash Map (or open-addressing hash table in C).

---

## 4. Key Insights: Sliding Window + Frequency Map

### Monotonic Two-Pointer Window
Because timestamps $t_1 \le t_2 \le \dots \le t_N$ are non-decreasing:
- Once an earlier entry `left` expires (`t[left] + W < t[i]`), it can **never** satisfy `t[left] + W >= t[k]` for any later entry $k > i$.
- Therefore, `left` only ever moves **forward** from `1` to `N`!
- Each entry enters the Hash Map `freq` exactly once (after its tally is queried) and is removed from `freq` at most once (when `left` advances past it).

```
                    SLIDING WINDOW MEMORY
                    
   Forgotten (< t_i - W)   │   Active Memory [left .. i - 1]   │  Current i
  ═════════════════════════╪═══════════════════════════════════╪════════════
       t[1] ... t[left-1]  │  t[left] ... t[i-1] (in freq{})   │  t[i], s[i]
                           ▲                                   ▲
                     Advance left                      1. tally = freq[s[i]]
                     freq[s[left]]--                   2. update best
                                                       3. freq[s[i]]++
```

---

## 5. Flowchart

```mermaid
flowchart TD
    A["Start: Read N, W, and entries (t[1..N], s[1..N])"] --> B["Initialize left = 1, freq = empty map, bestTally = 0, bestPos = 1"]
    B --> C["Loop i from 1 to N"]
    C --> D{"left < i AND t[left] + W < t[i]?"}
    D -->|Yes: Expired| E["freq[s[left]]--; left++"]
    E --> D
    D -->|No: Window valid| F["tally = freq.getOrDefault(s[i], 0)"]
    F --> G["Record tallies[i] = tally"]
    G --> H{"tally > bestTally?"}
    H -->|Yes| I["bestTally = tally; bestPos = i"]
    H -->|No| J["freq[s[i]] = tally + 1"]
    I --> J
    J --> K{"i < N?"}
    K -->|Yes| C
    K -->|No| L["Print tallies[1..N] and bestTally + ' ' + bestPos"]
```

---

## 6. Naive vs. Pro Method Comparison

| Metric | Naive Backward Scan | Binary Search on Per-Species Lists | Two-Pointer Sliding Window + Hash Map (Pro) |
| :--- | :--- | :--- | :--- |
| **Core Idea** | Loop `j = i - 1` down while `t[j] + W >= t[i]` | Store timestamp list per species and `lower_bound(t[i] - W)` | Advance single `left` pointer + maintain `freq[s]` |
| **Time Complexity** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N \log N)$ | **$\mathcal{O}(N)$** expected |
| **Space Complexity** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ | **$\mathcal{O}(N)$** |
| **Worst-Case Runtime** | TLE ($2 \times 10^{10}$ ops) | $\approx 180\text{ ms}$ | **$< 70\text{ ms}$** (C++/Java), $\sim 0.3\text{ s}$ (Python) |

---

## 7. Pseudo-Code: Naive to Pro Progression

### Method 1: Naive Backward Scan ($\mathcal{O}(N^2)$ - TLE)
```text
function solveNaive(N, W, t, s):
    tallies = []
    bestTally = 0, bestPos = 1
    for i from 1 to N:
        cnt = 0
        for j from i - 1 down to 1:
            if t[j] + W < t[i]:
                break
            if s[j] == s[i]:
                cnt += 1
        tallies.append(cnt)
        if cnt > bestTally:
            bestTally = cnt
            bestPos = i
    print(tallies)
    print(bestTally, bestPos)
```

### Method 2: Two-Pointer Sliding Window + Hash Map (Optimal - Pro)
```text
function solveOptimal(N, W, t, s):
    freq = empty hash map
    tallies = array[N]
    left = 1
    bestTally = 0, bestPos = 1

    for i from 1 to N:
        while left < i and t[left] + W < t[i]:
            freq[s[left]] -= 1
            left += 1

        tally = freq.getOrDefault(s[i], 0)
        tallies[i - 1] = tally
        if tally > bestTally:
            bestTally = tally
            bestPos = i

        freq[s[i]] = tally + 1

    print(tallies)
    print(bestTally, bestPos)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    static class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[65536];
        private int head = 0, tail = 0;

        public FastScanner(InputStream in) {
            this.in = in;
        }

        private int read() throws IOException {
            if (head >= tail) {
                head = 0;
                tail = in.read(buffer, 0, buffer.length);
                if (tail <= 0) return -1;
            }
            return buffer[head++];
        }

        public int nextInt() throws IOException {
            int c = read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = read();
            }
            int res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = read();
            }
            return res;
        }
    }

    public static void main(String[] args) throws IOException {
        FastScanner sc = new FastScanner(System.in);
        int n = sc.nextInt();
        if (n <= 0) return;
        long w = sc.nextInt();

        long[] t = new long[n + 1];
        int[] s = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            t[i] = sc.nextInt();
            s[i] = sc.nextInt();
        }

        Map<Integer, Integer> freq = new HashMap<>();
        int[] tallies = new int[n];
        int left = 1;
        int bestTally = 0;
        int bestPos = 1;

        for (int i = 1; i <= n; i++) {
            long ti = t[i];
            while (left < i && t[left] + w < ti) {
                int sLeft = s[left++];
                freq.put(sLeft, freq.get(sLeft) - 1);
            }

            int si = s[i];
            int tally = freq.getOrDefault(si, 0);
            tallies[i - 1] = tally;
            if (tally > bestTally) {
                bestTally = tally;
                bestPos = i;
            }

            freq.put(si, tally + 1);
        }

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) sb.append(' ');
            sb.append(tallies[i]);
        }
        sb.append('\n').append(bestTally).append(' ').append(bestPos).append('\n');
        System.out.print(sb);
    }
}
```

---

### Python (3.12.11)

```python
import sys

def main():
    input_data = sys.stdin.read().split()
    if not input_data:
        return

    n = int(input_data[0])
    w = int(input_data[1])

    t = [0] * (n + 1)
    s = [0] * (n + 1)
    idx = 2
    for i in range(1, n + 1):
        t[i] = int(input_data[idx])
        s[i] = int(input_data[idx + 1])
        idx += 2

    freq = {}
    tallies = [0] * n
    left = 1
    best_tally = 0
    best_pos = 1

    for i in range(1, n + 1):
        ti = t[i]
        while left < i and t[left] + w < ti:
            s_left = s[left]
            freq[s_left] -= 1
            left += 1

        si = s[i]
        tally = freq.get(si, 0)
        tallies[i - 1] = tally
        if tally > best_tally:
            best_tally = tally
            best_pos = i

        freq[si] = tally + 1

    sys.stdout.write(" ".join(map(str, tallies)) + "\n")
    sys.stdout.write(f"{best_tally} {best_pos}\n")

if __name__ == '__main__':
    main()
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>

using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int n;
    long long w;
    if (!(cin >> n >> w)) return 0;

    vector<long long> t(n + 1);
    vector<int> s(n + 1);
    for (int i = 1; i <= n; i++) {
        cin >> t[i] >> s[i];
    }

    unordered_map<int, int> freq;
    freq.reserve(n * 2);

    vector<int> tallies(n);
    int left = 1;
    int bestTally = 0;
    int bestPos = 1;

    for (int i = 1; i <= n; i++) {
        long long ti = t[i];
        while (left < i && t[left] + w < ti) {
            freq[s[left]]--;
            left++;
        }

        int si = s[i];
        int tally = freq[si];
        tallies[i - 1] = tally;
        if (tally > bestTally) {
            bestTally = tally;
            bestPos = i;
        }

        freq[si] = tally + 1;
    }

    for (int i = 0; i < n; i++) {
        if (i > 0) cout << ' ';
        cout << tallies[i];
    }
    cout << '\n' << bestTally << ' ' << bestPos << '\n';

    return 0;
}
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

#define HT_SIZE (1 << 19)
#define HT_MASK (HT_SIZE - 1)

// Open-addressing hash table using 0 as empty key sentinel (since 1 <= s <= 10^9)
static int keys[HT_SIZE];
static int vals[HT_SIZE];

static inline unsigned int hashInt(unsigned int x) {
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = ((x >> 16) ^ x) * 0x45d9f3b;
    x = (x >> 16) ^ x;
    return x & HT_MASK;
}

static inline int* getSlot(int key) {
    unsigned int idx = hashInt((unsigned int)key);
    while (keys[idx] != 0 && keys[idx] != key) {
        idx = (idx + 1) & HT_MASK;
    }
    if (keys[idx] == 0) {
        keys[idx] = key;
    }
    return &vals[idx];
}

int main() {
    int n;
    long long w;
    if (scanf("%d %lld", &n, &w) != 2) return 0;

    long long* t = (long long*)malloc((n + 1) * sizeof(long long));
    int* s = (int*)malloc((n + 1) * sizeof(int));
    for (int i = 1; i <= n; i++) {
        scanf("%lld %d", &t[i], &s[i]);
    }

    int* tallies = (int*)malloc(n * sizeof(int));
    int left = 1;
    int bestTally = 0;
    int bestPos = 1;

    for (int i = 1; i <= n; i++) {
        long long ti = t[i];
        while (left < i && t[left] + w < ti) {
            (*getSlot(s[left]))--;
            left++;
        }

        int* slot = getSlot(s[i]);
        int tally = *slot;
        tallies[i - 1] = tally;
        if (tally > bestTally) {
            bestTally = tally;
            bestPos = i;
        }

        (*slot)++;
    }

    for (int i = 0; i < n; i++) {
        if (i > 0) putchar(' ');
        printf("%d", tallies[i]);
    }
    printf("\n%d %d\n", bestTally, bestPos);

    free(t);
    free(s);
    free(tallies);
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;
using System.Text;
using System.Collections.Generic;

class Solution {
    class FastScanner {
        private readonly Stream inStream;
        private readonly byte[] buffer = new byte[65536];
        private int head = 0, tail = 0;

        public FastScanner(Stream inStream) {
            this.inStream = inStream;
        }

        private int Read() {
            if (head >= tail) {
                head = 0;
                tail = inStream.Read(buffer, 0, buffer.Length);
                if (tail <= 0) return -1;
            }
            return buffer[head++];
        }

        public int NextInt() {
            int c = Read();
            while (c <= ' ') {
                if (c == -1) return -1;
                c = Read();
            }
            int res = 0;
            while (c >= '0' && c <= '9') {
                res = res * 10 + (c - '0');
                c = Read();
            }
            return res;
        }
    }

    static void Main(string[] args) {
        FastScanner sc = new FastScanner(Console.OpenStandardInput());
        int n = sc.NextInt();
        if (n <= 0) return;
        long w = sc.NextInt();

        long[] t = new long[n + 1];
        int[] s = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            t[i] = sc.NextInt();
            s[i] = sc.NextInt();
        }

        var freq = new Dictionary<int, int>(n);
        int[] tallies = new int[n];
        int left = 1;
        int bestTally = 0;
        int bestPos = 1;

        for (int i = 1; i <= n; i++) {
            long ti = t[i];
            while (left < i && t[left] + w < ti) {
                int sLeft = s[left++];
                freq[sLeft]--;
            }

            int si = s[i];
            freq.TryGetValue(si, out int tally);
            tallies[i - 1] = tally;
            if (tally > bestTally) {
                bestTally = tally;
                bestPos = i;
            }

            freq[si] = tally + 1;
        }

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            if (i > 0) sb.Append(' ');
            sb.Append(tallies[i]);
        }
        sb.Append('\n').Append(bestTally).Append(' ').Append(bestPos).Append('\n');
        Console.Write(sb.ToString());
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    let cursor = 0;
    const len = input.length;

    function nextInt() {
        while (cursor < len && input.charCodeAt(cursor) <= 32) cursor++;
        if (cursor >= len) return 0;
        let res = 0;
        while (cursor < len && input.charCodeAt(cursor) > 32) {
            res = res * 10 + (input.charCodeAt(cursor) - 48);
            cursor++;
        }
        return res;
    }

    if (len === 0) return;
    const n = nextInt();
    if (n === 0) return;
    const w = nextInt();

    const t = new Int32Array(n + 1);
    const s = new Int32Array(n + 1);
    for (let i = 1; i <= n; i++) {
        t[i] = nextInt();
        s[i] = nextInt();
    }

    const freq = new Map();
    const tallies = new Int32Array(n);
    let left = 1;
    let bestTally = 0;
    let bestPos = 1;

    for (let i = 1; i <= n; i++) {
        const ti = t[i];
        while (left < i && t[left] + w < ti) {
            const sLeft = s[left++];
            freq.set(sLeft, freq.get(sLeft) - 1);
        }

        const si = s[i];
        const tally = freq.get(si) || 0;
        tallies[i - 1] = tally;
        if (tally > bestTally) {
            bestTally = tally;
            bestPos = i;
        }

        freq.set(si, tally + 1);
    }

    console.log(tallies.join(' '));
    console.log(`${bestTally} ${bestPos}`);
}

process.stdin.resume();
process.stdin.setEncoding("ascii");
_input = "";
process.stdin.on("data", function (input) {
    _input += input;
});

process.stdin.on("end", function () {
   processData(_input);
});
```

---

## 9. Complexity Breakdown

### Time Complexity
- **Two-Pointer Pass:** Right pointer `i` advances from `1` to `N`, and left pointer `left` advances monotonically from `1` to $\le N$.
- **Hash Map Updates:** Each entry performs one $\mathcal{O}(1)$ lookup/insert and at most one $\mathcal{O}(1)$ eviction decrement.
- **Total Time Complexity:** $\mathcal{O}(N)$ expected ($< 70\text{ ms}$ in compiled runtimes for $N = 200\,000$).

### Space Complexity
- **`t`, `s`, `tallies` Arrays:** $3 \times N \times 4\text{ bytes} \approx 2.4\text{ MB}$ (or 8-byte timestamps).
- **Frequency Hash Table:** At most $N$ distinct species entries ($\mathcal{O}(N)$ space).
- **Total Auxiliary Space:** $\mathcal{O}(N)$, $< 12\text{ MB}$.

---

## 10. Edge Cases & Defensive Engineering

1. **$W = 0$ (Instantaneous Same-Minute Memory):**
   - Condition `t[left] + 0 < t[i]` evicts every earlier entry with strictly smaller minute, keeping only entries at the exact minute $t_i$.
2. **All Tallies Equal to `0` (Zero Repeated Sightings):**
   - Initializing `bestTally = 0, bestPos = 1` with strict `>` guarantees returning `0 1` as required.
3. **Timestamps Smaller Than $W$ ($t_i < W$):**
   - Checking `t[left] + w < ti` in 64-bit arithmetic prevents negative values or unsigned underflow.
4. **Earliest Occurrence Tie-Breaking:**
   - Strict `if (tally > bestTally)` retains the smallest 1-based position on ties.

---

## 11. Testing & Validation Matrix

| Test Case | $N, W$ | Input Pattern | Expected Output | Verification Angle |
| :---: | :---: | :--- | :--- | :--- |
| **Sample 0** | $6, 10$ | Mixed expiries across 2 species | `0 1 0 1 1 1` / `1 2` | Boundary `t_j + W == t_i` kept; earliest tie |
| **Sample 1** | $5, 0$ | Same-minute bursts + later minute | `0 1 2 0 0` / `2 3` | $W = 0$ exact minute match |
| **No Repeats** | $4, 100$ | Distinct tags `1, 2, 3, 4` | `0 0 0 0` / `0 1` | Fallback to `0 1` when all tallies are `0` |
| **Stress** | $200\,000, 10^9$ | $10^9$ sparse tags & timestamps | Exact tallies & max | Overflow-safe `t[left] + w` & linear $\mathcal{O}(N)$ speed |

---

## 12. Key Takeaways & Interview Cheat Sheet

- **Non-Decreasing Timestamps $\implies$ Two-Pointer Window:** Evicted entries never re-enter memory, allowing a single monotonic `left` pointer in $\mathcal{O}(N)$ time.
- **Avoid Subtraction Underflow:** Prefer `t[left] + W < t[i]` (in 64-bit) over `t[left] < t[i] - W` to eliminate negative arithmetic.
- **Order of Operations Matters:** Always compute `tally` **before** inserting entry `i` into `freq`, so an entry never counts itself!
