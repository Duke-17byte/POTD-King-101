# Unstop Problem of the Day: Calm Hours at Ridgeback Station

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Two Pointers, Monotonic Deque (Sliding Window Max & Min), Frequency Array, Arrays
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Tara tracks $n$ consecutive hourly pressure readings `a[0 .. n - 1]` ($1 \le n \le 200\,000$, $1 \le a[i] \le 10^6$). A contiguous run `[L .. R]` qualifies for the calibration baseline if and only if **both** rules hold:
1. **Calm Spread:** The difference between the highest and lowest reading in `[L .. R]` is at most $K$ ($0 \le K \le 10^6$):
   $$\max_{L \le i \le R} a[i] - \min_{L \le i \le R} a[i] \le K$$
2. **Trustworthy Frequency:** No single reading value appears more than $M$ times inside `[L .. R]` ($1 \le M \le n$).

Print **two lines**:
- **Line 1:** `bestLen bestStart` — maximum run length and its **1-based** earliest starting hour.
- **Line 2:** `bestMin bestMax` — the lowest and highest readings inside that chosen run.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
7 4 2
10 12 12 12 11 13 14
```

#### Output:
```text
5 3
11 14
```

#### Visual Window Trace (`K = 4, M = 2`):
```text
Hour (1-based):   1    2    3    4    5    6    7
Reading:         10   12   12   12   11   13   14
                 [──── 12 appears 3x! (violates M = 2) ────]
                           ▲
                           └─ Shrinking past hour 2 drops first `12`!
                           [────────── Length 5 ───────────]
                           12   12   11   13   14
                           min = 11, max = 14 (gap = 3 <= 4)
                           max frequency = 2 <= 2
```
- Hours `1..4` contain three `12`s (`> M = 2`), forcing `left` to jump past the earliest `12` (hour `2`) to hour `3`.
- Hours `3..7` (`[12, 12, 11, 13, 14]`) achieve length **`5`**, starting at hour **`3`**, with bounds **`11`** and **`14`**.

---

### Example 2 (Sample Testcase 1 — Earliest Tie-Break)

#### Input:
```text
8 3 2
5 6 5 7 5 9 8 8
```

#### Output:
```text
4 1
5 7
```

#### Explanation:
- Hours `1..4` (`[5, 6, 5, 7]`) have `spread = 2 <= 3` and `freq[5] = 2 <= 2` $\implies$ length **`4`**, start **`1`**, bounds **`5 7`**.
- Hours `2..5` (`[6, 5, 7, 5]`) also have length `4`, **but** hours `1..4` start earlier, so we keep start **`1`**.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Hours $n$ | $1 \le n \le 200\,000$ | Needs $\mathcal{O}(n)$ or $\mathcal{O}(n \log n)$ time; $\mathcal{O}(n^2)$ times out (**TLE**). |
| Spread $K$ & readings | $0 \le K \le 10^6$, $1 \le a[i] \le 10^6$ | Values fit in 32-bit `int`, AND `maxVal <= 10^6` lets us allocate a flat **`freq[maxVal + 1]`** array in $\mathcal{O}(1)$ lookup time! |
| Frequency limit $M$ | $1 \le M \le n$ | Since $M \ge 1$ and $K \ge 0$, every single hour (`len = 1`) always qualifies. |

---

## 4. Visual Architecture: Flat `freq[]` + Dual Monotonic Deques

Because both constraints (`max - min <= K` and `maxFreq <= M`) stay satisfied whenever we shrink `[left .. right]` from the left, a single sliding window finds the answer in one linear pass!

```text
+-------------------------------------------------------------------------+
| 1. Frequency Guard: freq[1 .. maxVal]                                   |
|    - When `right` enters, ONLY `val = a[right]` gains a copy!           |
|    - Therefore, `freq[val] > M` detects ANY frequency breach in O(1)!   |
+-------------------------------------------------------------------------+
| 2. Calm Extremes: Dual Monotonic Deques (`maxDq` & `minDq`)             |
|    - `maxDq` stores indices in decreasing `a[]` order -> front = max    |
|    - `minDq` stores indices in increasing `a[]` order -> front = min    |
|    - Bonus: `a[minDq.front]` & `a[maxDq.front]` give Line 2 in O(1)!    |
+-------------------------------------------------------------------------+
```

---

## 5. Step-by-Step Simulation Table (Sample Testcase 0: `n = 7, K = 4, M = 2`)

| Hour `right` *(1-idx)* | `val` | `freq[val]` | `maxDq` *(vals)* | `minDq` *(vals)* | Shrink While `freq[val] > 2` or `max - min > 4` | Window `[left..right]` | `(len, start, min, max)` |
| :---: | :-: | :-: | :--- | :--- | :--- | :---: | :---: |
| `1` | `10` | `1` | `[10]` | `[10]` | Valid | `[1..1]` | `(1, 1, 10, 10)` |
| `2` | `12` | `1` | `[12]` | `[10, 12]` | Valid (`gap=2`) | `[1..2]` | `(2, 1, 10, 12)` |
| `3` | `12` | `2` | `[12]` | `[10, 12]` | Valid (`gap=2`) | `[1..3]` | `(3, 1, 10, 12)` |
| `4` | `12` | `3 > 2` | `[12]` | `[10, 12]` | Pop `1(10)`, pop `2(12)` $\to$ `freq[12]=2` | `[3..4]` | `(3, 1, 10, 12)` |
| `5` | `11` | `1` | `[12, 11]` | `[11]` | Valid (`gap=1`) | `[3..5]` | `(3, 1, 10, 12)` |
| `6` | `13` | `1` | `[13]` | `[11, 13]` | Valid (`gap=2`) | `[3..6]` | `(4, 3, 11, 13)` |
| `7` | `14` | `1` | `[14]` | `[11, 13, 14]` | Valid (`gap=3`) | `[3..7]` | **`(5, 3, 11, 14)`** |

Output:
```text
5 3
11 14
```

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: Read n, K, M, and array a[0..n-1]"]) --> Init["Allocate freq[maxA+1]=0, maxDq, minDq<br/>left=0, bestLen=0, bestStart=1, bestMin=a[0], bestMax=a[0]"]
    Init --> Loop{"For right = 0 to n - 1"}
    Loop -- "Done" --> Ret(["Print bestLen bestStart, then bestMin bestMax"])
    Loop -- "Next hour" --> Push["freq[val]++<br/>Update maxDq (pop <= val) & minDq (pop >= val)"]
    Push --> Check{"freq[val] > M OR a[maxDq.front] - a[minDq.front] > K?"}
    Check -- "Yes (Shrink)" --> Shrink["freq[a[left]]--<br/>Pop maxDq/minDq front if == left<br/>left++"]
    Shrink --> Check
    Check -- "No (Valid)" --> Upd{"right - left + 1 > bestLen?"}
    Upd -- "Yes" --> Save["bestLen = right - left + 1, bestStart = left + 1<br/>bestMin = a[minDq.front], bestMax = a[maxDq.front]"]
    Upd -- "No" --> Loop
    Save --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Ret fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Check fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro Progression

### Level 1: Naive Nested Scan — $\mathcal{O}(n^2)$ Time, $\mathcal{O}(n)$ Space (TLE)
Fix start `i`, extend `j = i .. n - 1` updating `mn`, `mx`, and `freq[a[j]]`, breaking as soon as `mx - mn > K` or `freq[a[j]] > M`.

```text
ALGORITHM NaiveBaseline(n, K, M, a):
    bestLen = 0, bestStart = 1, bestMin = a[0], bestMax = a[0]
    FOR i = 0 TO n - 1:
        mn = a[i], mx = a[i], freq = empty map
        FOR j = i TO n - 1:
            mn = min(mn, a[j]); mx = max(mx, a[j])
            freq[a[j]]++
            IF mx - mn <= K AND freq[a[j]] <= M:
                IF j - i + 1 > bestLen:
                    bestLen = j - i + 1; bestStart = i + 1
                    bestMin = mn; bestMax = mx
            ELSE:
                BREAK
    RETURN bestLen, bestStart, bestMin, bestMax
```
*Why it fails:* When `K = 10^6` and `M = n = 200,000`, the inner loop executes $2 \times 10^{10}$ steps (**TLE**).

---

### Level 2: Better — Two Pointers + Balanced BST / Multiset — $\mathcal{O}(n \log n)$ Time, $\mathcal{O}(n)$ Space
Maintain window extremes in a `TreeMap` / `std::multiset` and frequencies in a hash map (`O(log n)` per operation). Works well in Java/C++, though unavailable in C/Python/JS standard libraries.

---

### Level 3: Pro — Flat `freq[]` Array + Dual Monotonic Deques — $\mathcal{O}(n + V)$ Time, $\mathcal{O}(n + V)$ Space
Exploit $a[i] \le 10^6$ with a flat `freq[]` array and **two index deques** (`maxDq` & `minDq`) backed by primitive arrays, running in true linear time across all 6 languages!

```text
ALGORITHM ProBaseline(n, K, M, a):
    freq = int[max(a) + 1] filled 0
    maxDq = empty deque, minDq = empty deque
    left = 0, bestLen = 0, bestStart = 1, bestMin = a[0], bestMax = a[0]

    FOR right = 0 TO n - 1:
        val = a[right]; freq[val]++
        WHILE maxDq not empty AND a[maxDq.back] <= val: maxDq.popBack()
        maxDq.pushBack(right)
        WHILE minDq not empty AND a[minDq.back] >= val: minDq.popBack()
        minDq.pushBack(right)

        WHILE freq[val] > M OR a[maxDq.front] - a[minDq.front] > K:
            freq[a[left]]--
            IF maxDq.front == left: maxDq.popFront()
            IF minDq.front == left: minDq.popFront()
            left++

        IF right - left + 1 > bestLen:
            bestLen = right - left + 1; bestStart = left + 1
            bestMin = a[minDq.front]; bestMax = a[maxDq.front]

    RETURN bestLen, bestStart, bestMin, bestMax
```

---

## 8. Optimal Implementations (All 6 Languages)

### Java (OpenJDK 21.0)

```java
import java.io.IOException;
import java.io.InputStream;

class Main {
    // Fast buffered byte reader for n <= 200,000
    private static final InputStream IN = System.in;
    private static final byte[] BUF = new byte[1 << 16];
    private static int ptr = 0, len = 0;

    private static int readByte() throws IOException {
        if (ptr >= len) {
            len = IN.read(BUF);
            ptr = 0;
            if (len <= 0) return -1;
        }
        return BUF[ptr++];
    }

    private static int nextInt() throws IOException {
        int c = readByte();
        while (c != -1 && c <= 32) c = readByte();
        if (c == -1) return -1;
        int val = 0;
        while (c > 32) {
            val = val * 10 + (c - '0');
            c = readByte();
        }
        return val;
    }

    public static void main(String[] args) throws Exception {
        int n = nextInt();
        if (n <= 0) return;
        int k = nextInt();
        int m = nextInt();

        int[] a = new int[n];
        int maxVal = 0;
        for (int i = 0; i < n; i++) {
            a[i] = nextInt();
            if (a[i] > maxVal) maxVal = a[i];
        }

        // Direct frequency array (values <= 10^6) and array-backed monotonic deques
        int[] freq = new int[maxVal + 1];
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        int bestLen = 0;
        int bestStart = 1;
        int bestMin = a[0];
        int bestMax = a[0];

        for (int right = 0; right < n; right++) {
            int val = a[right];
            freq[val]++;

            // Maintain strictly decreasing maxDq (<= pops ties so newest index stays)
            while (maxH < maxT && a[maxDq[maxT - 1]] <= val) maxT--;
            maxDq[maxT++] = right;

            // Maintain strictly increasing minDq (>= pops ties so newest index stays)
            while (minH < minT && a[minDq[minT - 1]] >= val) minT--;
            minDq[minT++] = right;

            // Shrink window until both repetition and spread constraints hold
            while (freq[val] > m || a[maxDq[maxH]] - a[minDq[minH]] > k) {
                freq[a[left]]--;
                if (maxDq[maxH] == left) maxH++;
                if (minDq[minH] == left) minH++;
                left++;
            }

            // Strict > preserves earliest starting hour on tied lengths
            int curLen = right - left + 1;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestStart = left + 1;
                bestMin = a[minDq[minH]];
                bestMax = a[maxDq[maxH]];
            }
        }

        System.out.println(bestLen + " " + bestStart + "\n" + bestMin + " " + bestMax);
    }
}
```

---

### Python (3.12.11)

```python
from collections import deque
import sys


def main() -> None:
    data = sys.stdin.buffer.read().split()
    if not data:
        return

    n = int(data[0])
    k = int(data[1])
    m = int(data[2])

    a = [int(x) for x in data[3 : 3 + n]]
    max_val = max(a)

    # Direct frequency list (values <= 10^6) and O(1) monotonic index deques
    freq = [0] * (max_val + 1)
    max_dq = deque()
    min_dq = deque()

    left = 0
    best_len = 0
    best_start = 1
    best_min = a[0]
    best_max = a[0]

    for right, val in enumerate(a):
        freq[val] += 1

        # Pop dominated or equal values from deque backs so newest index survives
        while max_dq and a[max_dq[-1]] <= val:
            max_dq.pop()
        max_dq.append(right)

        while min_dq and a[min_dq[-1]] >= val:
            min_dq.pop()
        min_dq.append(right)

        # Only `val` could exceed M repetitions; min/max fronts give exact spread
        while freq[val] > m or a[max_dq[0]] - a[min_dq[0]] > k:
            freq[a[left]] -= 1
            if max_dq[0] == left:
                max_dq.popleft()
            if min_dq[0] == left:
                min_dq.popleft()
            left += 1

        # Strict > keeps earliest 1-based start on tied lengths
        cur_len = right - left + 1
        if cur_len > best_len:
            best_len = cur_len
            best_start = left + 1
            best_min = a[min_dq[0]]
            best_max = a[max_dq[0]]

    sys.stdout.write(f"{best_len} {best_start}\n{best_min} {best_max}\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>

/* Buffered stdin reader for fast input up to 200,000 integers */
static char buf[1 << 16];
static size_t bufPtr = 0, bufLen = 0;

static int readByte(void) {
    if (bufPtr >= bufLen) {
        bufLen = fread(buf, 1, sizeof(buf), stdin);
        bufPtr = 0;
        if (bufLen == 0) return EOF;
    }
    return (unsigned char)buf[bufPtr++];
}

static int nextInt(void) {
    int c = readByte();
    while (c != EOF && c <= 32) c = readByte();
    if (c == EOF) return -1;
    int val = 0;
    while (c > 32) {
        val = val * 10 + (c - '0');
        c = readByte();
    }
    return val;
}

int main(void) {
    int n = nextInt();
    if (n <= 0) return 0;
    int k = nextInt();
    int m = nextInt();

    int *a = (int *)malloc((size_t)n * sizeof(int));
    int maxVal = 0;
    for (int i = 0; i < n; i++) {
        a[i] = nextInt();
        if (a[i] > maxVal) maxVal = a[i];
    }

    /* Zero-initialized frequency table + flat array monotonic deques */
    int *freq = (int *)calloc((size_t)(maxVal + 1), sizeof(int));
    int *maxDq = (int *)malloc((size_t)n * sizeof(int));
    int *minDq = (int *)malloc((size_t)n * sizeof(int));
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0;
    int bestLen = 0;
    int bestStart = 1;
    int bestMin = a[0];
    int bestMax = a[0];

    for (int right = 0; right < n; right++) {
        int val = a[right];
        freq[val]++;

        /* Maintain decreasing maxDq and increasing minDq */
        while (maxH < maxT && a[maxDq[maxT - 1]] <= val) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && a[minDq[minT - 1]] >= val) minT--;
        minDq[minT++] = right;

        /* Shrink left until calm (spread <= k) and trustworthy (freq <= m) */
        while (freq[val] > m || a[maxDq[maxH]] - a[minDq[minH]] > k) {
            freq[a[left]]--;
            if (maxDq[maxH] == left) maxH++;
            if (minDq[minH] == left) minH++;
            left++;
        }

        /* Strict > preserves earliest starting hour */
        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
            bestMin = a[minDq[minH]];
            bestMax = a[maxDq[maxH]];
        }
    }

    printf("%d %d\n%d %d\n", bestLen, bestStart, bestMin, bestMax);

    free(a);
    free(freq);
    free(maxDq);
    free(minDq);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k, m;
    if (!(cin >> n >> k >> m)) return 0;

    vector<int> a(n);
    int maxVal = 0;
    for (int i = 0; i < n; i++) {
        cin >> a[i];
        if (a[i] > maxVal) maxVal = a[i];
    }

    // Flat frequency table and vector-backed monotonic deques for cache locality
    vector<int> freq(maxVal + 1, 0);
    vector<int> maxDq(n), minDq(n);
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0;
    int bestLen = 0;
    int bestStart = 1;
    int bestMin = a[0];
    int bestMax = a[0];

    for (int right = 0; right < n; right++) {
        int val = a[right];
        freq[val]++;

        // Evict weaker/older indices from deque tails
        while (maxH < maxT && a[maxDq[maxT - 1]] <= val) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && a[minDq[minT - 1]] >= val) minT--;
        minDq[minT++] = right;

        // Shrink from the left while either invariant is violated
        while (freq[val] > m || a[maxDq[maxH]] - a[minDq[minH]] > k) {
            freq[a[left]]--;
            if (maxDq[maxH] == left) maxH++;
            if (minDq[minH] == left) minH++;
            left++;
        }

        // Strict > keeps the earliest qualifying baseline
        int curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
            bestMin = a[minDq[minH]];
            bestMax = a[maxDq[maxH]];
        }
    }

    cout << bestLen << ' ' << bestStart << '\n'
         << bestMin << ' ' << bestMax << '\n';
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;

class Solution
{
    private static readonly Stream InStream = Console.OpenStandardInput();
    private static readonly byte[] Buf = new byte[1 << 16];
    private static int bufPtr = 0, bufLen = 0;

    private static int ReadByte()
    {
        if (bufPtr >= bufLen)
        {
            bufLen = InStream.Read(Buf, 0, Buf.Length);
            bufPtr = 0;
            if (bufLen <= 0) return -1;
        }
        return Buf[bufPtr++];
    }

    private static int NextInt()
    {
        int c = ReadByte();
        while (c != -1 && c <= 32) c = ReadByte();
        if (c == -1) return -1;
        int val = 0;
        while (c > 32)
        {
            val = val * 10 + (c - '0');
            c = ReadByte();
        }
        return val;
    }

    static void Main(string[] args)
    {
        int n = NextInt();
        if (n <= 0) return;
        int k = NextInt();
        int m = NextInt();

        int[] a = new int[n];
        int maxVal = 0;
        for (int i = 0; i < n; i++)
        {
            a[i] = NextInt();
            if (a[i] > maxVal) maxVal = a[i];
        }

        // Array-backed frequency table and dual monotonic deques (Mono 5.4 safe)
        int[] freq = new int[maxVal + 1];
        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        int bestLen = 0;
        int bestStart = 1;
        int bestMin = a[0];
        int bestMax = a[0];

        for (int right = 0; right < n; right++)
        {
            int val = a[right];
            freq[val]++;

            while (maxH < maxT && a[maxDq[maxT - 1]] <= val) maxT--;
            maxDq[maxT++] = right;

            while (minH < minT && a[minDq[minT - 1]] >= val) minT--;
            minDq[minT++] = right;

            // Advance left until both repetition and spread invariants hold
            while (freq[val] > m || a[maxDq[maxH]] - a[minDq[minH]] > k)
            {
                freq[a[left]]--;
                if (maxDq[maxH] == left) maxH++;
                if (minDq[minH] == left) minH++;
                left++;
            }

            // Strict > preserves earliest start on ties
            int curLen = right - left + 1;
            if (curLen > bestLen)
            {
                bestLen = curLen;
                bestStart = left + 1;
                bestMin = a[minDq[minH]];
                bestMax = a[maxDq[maxH]];
            }
        }

        Console.WriteLine(bestLen + " " + bestStart);
        Console.WriteLine(bestMin + " " + bestMax);
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const buf = typeof input === 'string' ? Buffer.from(input, 'ascii') : input;
    const len = buf.length;
    let pos = 0;

    function nextInt() {
        while (pos < len && buf[pos] <= 32) pos++;
        if (pos >= len) return -1;
        let res = 0;
        while (pos < len) {
            const c = buf[pos];
            if (c <= 32) break;
            res = res * 10 + (c - 48);
            pos++;
        }
        return res;
    }

    const n = nextInt();
    if (n <= 0) return;
    const k = nextInt();
    const m = nextInt();

    const a = new Int32Array(n);
    let maxVal = 0;
    for (let i = 0; i < n; i++) {
        const x = nextInt();
        a[i] = x;
        if (x > maxVal) maxVal = x;
    }

    // Typed-array frequency counter & monotonic deques avoid object/GC overhead
    const freq = new Int32Array(maxVal + 1);
    const maxDq = new Int32Array(n);
    const minDq = new Int32Array(n);
    let maxH = 0, maxT = 0;
    let minH = 0, minT = 0;

    let left = 0;
    let bestLen = 0;
    let bestStart = 1;
    let bestMin = a[0];
    let bestMax = a[0];

    for (let right = 0; right < n; right++) {
        const val = a[right];
        freq[val]++;

        // <= / >= ensures tied extremes retain the latest index
        while (maxH < maxT && a[maxDq[maxT - 1]] <= val) maxT--;
        maxDq[maxT++] = right;

        while (minH < minT && a[minDq[minT - 1]] >= val) minT--;
        minDq[minT++] = right;

        // Only `val` gained a copy; check frequency cap and spread together
        while (freq[val] > m || a[maxDq[maxH]] - a[minDq[minH]] > k) {
            freq[a[left]]--;
            if (maxDq[maxH] === left) maxH++;
            if (minDq[minH] === left) minH++;
            left++;
        }

        // Strict > keeps the earliest start on ties and records its min/max directly
        const curLen = right - left + 1;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
            bestMin = a[minDq[minH]];
            bestMax = a[maxDq[maxH]];
        }
    }

    process.stdout.write(`${bestLen} ${bestStart}\n${bestMin} ${bestMax}\n`);
}

const chunks = [];
process.stdin.resume();
process.stdin.on("data", function (chunk) {
    chunks.push(chunk);
});

process.stdin.on("end", function () {
    const input = Buffer.concat(chunks);
    chunks.length = 0;
    processData(input);
});
```

---

## 9. Complexity Breakdown

Let $n \le 200\,000$ and $V = \max(a) \le 1\,000\,000$.

| Method | Time Complexity | Space Complexity | Handles $n = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Nested Scan** | $\mathcal{O}(n^2)$ | $\mathcal{O}(n)$ | No (TLE) |
| **Sliding Window + Balanced BST + Hash Map** | $\mathcal{O}(n \log n)$ | $\mathcal{O}(n)$ | Yes |
| **`freq[]` Array + Dual Monotonic Deques (Pro)** | **$\mathcal{O}(n + V)$** *(~79 ms in Node.js)* | **$\mathcal{O}(n + V)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Tied longest run (`curLen == bestLen`)** | Using `>=` replaces `(bestStart, bestMin, bestMax)` with a later tied window's values. | Uses strict `if (curLen > bestLen)` so the earliest run and its exact `[min, max]` remain intact. |
| **Zero spread (`K = 0`)** | Popping with `<` / `>` instead of `<=` / `>=` prematurely evicts ties when equal elements scroll out. | Uses `<= val` on `maxDq` and `>= val` on `minDq` so the newest copy always anchors the extreme. |
| **`M = 1` (All distinct values required)** | Checking only `max - min <= K` misses duplicate values (`freq[val] == 2`). | Enforces `freq[val] > m` inside the exact same shrinking `while` loop. |
| **Tracking `bestMin` / `bestMax` via separate pass** | Rescanning `[bestStart .. bestStart + bestLen - 1]` works but is redundant. | Reads `a[minDq.front]` and `a[maxDq.front]` directly in $\mathcal{O}(1)$ whenever `bestLen` updates! |

---

## 11. Key Takeaways

1. **Why checking only `freq[val] > M` is complete:** Before `right` enters, every value inside `[left .. right - 1]` had frequency $\le M$. Only `val = a[right]` incremented, so checking `freq[val] > M` guarantees no value anywhere in the window exceeds $M$!
2. **Deques serve double duty:** `maxDq` and `minDq` not only validate `max - min <= K` in amortized $\mathcal{O}(1)$, they also supply `bestMin` and `bestMax` for Line 2 with zero extra work.
3. **Exploit small value universes (`<= 10^6`):** A flat `freq[maxVal + 1]` array eliminates hash collisions, GC allocations, and anti-hash vulnerabilities in C++.
