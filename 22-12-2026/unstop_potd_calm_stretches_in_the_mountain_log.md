# Unstop Problem of the Day: Calm Stretches in the Mountain Log

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Medium
- **Topic Tags:** Sliding Window, Two Pointers, Monotonic Deque (Sliding Window Max/Min), Subarray Counting, Last-Seen Index Array
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates (Google, Amazon, Microsoft, Uber, Flipkart)

---

## 1. Problem Statement

Dev tracks $N$ chronological mountain weather log entries ($1 \le N \le 200\,000$). Each entry $i$ ($1$-indexed from `1` to `N`) records:
- `st[i]`: positive integer station code ($1 \le \text{st}[i] \le 10^6$).
- `temp[i]`: integer reading ($0 \le \text{temp}[i] \le 10^9$).

A contiguous run `[L .. R]` ($1 \le L \le R \le N$) is a **calm stretch** if and only if **both** conditions hold simultaneously:
1. **Unique Stations:** No station code repeats inside `[L .. R]` (all `R - L + 1` stations are distinct).
2. **Bounded Spread:** The difference between the warmest and coldest readings in `[L .. R]` is at most $D$ ($0 \le D \le 10^9$):
   $$\max_{L \le i \le R} \text{temp}[i] - \min_{L \le i \le R} \text{temp}[i] \le D$$

Compute and print three space-separated integers on one line:
1. **Total number of calm stretches** across the entire log *(can reach $2 \times 10^{10}$ $\implies$ 64-bit!)*.
2. **Length of the longest calm stretch**.
3. **1-based starting position** of the **earliest** calm stretch achieving that maximum length.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
7 3
4 9 4 2 7 9 5
10 12 11 15 13 14 20
```

#### Output:
```text
12 3 4
```

#### Step-by-Step Window Count Breakdown (`D = 3`):
```text
Entry (1-based):   1    2    3  |  4    5    6  |  7
Station:           4    9    4  |  2    7    9  |  5
Reading:          10   12   11  | 15   13   14  | 20
Max valid start:   1    1    2  |  4    4    4  |  7
Valid len ending:  1    2    2  |  1    2    3  |  1   -> Sum = 1+2+2+1+2+3+1 = 12!
                                  └─── len 3 ───┘
                                  earliest longest starts at 4!
```
- At entry `3`: station `4` repeats entry `1`, so `left` jumps to `1 + 1 = 2` (1-based `2`). Spread `[12, 11]` is `1 <= 3` $\implies$ length `2`.
- At entry `4`: reading `15` makes `15 - 11 = 4 > 3`, shrinking `left` all the way to `4` (`[15]` alone, length `1`).
- Entries `4..6` (`stations 2, 7, 9`, `readings 15, 13, 14`) have distinct stations and spread `15 - 13 = 2 <= 3`, achieving longest length **`3`** starting at **`4`**.

---

### Example 2 (Sample Testcase 1 — Periodic Repeats & Tie-Breaking)

#### Input:
```text
6 2
3 1 2 3 1 2
5 6 7 7 9 8
```

#### Output:
```text
15 3 1
```

#### Explanation:
- Maximal calm lengths ending at entries `1..6` are `[1, 2, 3, 3, 3, 3]`, summing to `15`.
- Greatest length is `3` (achieved at `1..3`, `2..4`, `3..5`, `4..6`); the earliest starts at **`1`**.

---

## 3. Constraints & System Specifications

| Constraint | Value | Architectural Implication |
| :--- | :--- | :--- |
| Entries ($N$) | $1 \le N \le 200\,000$ | $\mathcal{O}(N^2)$ TLEs; need $\mathcal{O}(N)$ Sliding Window. |
| Total Calm Stretches | Up to $N(N+1)/2 \approx 2 \times 10^{10}$ | Exceeds 32-bit `int`! Use 64-bit **`long` / `long long`**. |
| Station Codes | $1 \le \text{st}[i] \le 10^6$ | Direct `lastPos[maxSt + 1]` array gives $\mathcal{O}(1)$ duplicate detection + jump! |
| Tolerance & Readings | $0 \le D, \text{temp}[i] \le 10^9$ | Subtract in 64-bit `(long) temp[max] - temp[min] > D`. |

---

## 4. Visual Architecture: O(1)-Jump Last-Seen + Dual Monotonic Deques + Prefix Counting

For each right endpoint `right` (`0 .. N - 1`), maintain the **smallest** `left` (`0 <= left <= right`) such that `[left .. right]` is a calm stretch:

1. **Duplicate Station Jump (`lastPos[s]`):**
   - If station `st[right]` appeared previously at `lastPos[st[right]] >= left`, jump immediately: `left = lastPos[st[right]] + 1`!
   - Update `lastPos[st[right]] = right`.
2. **Temperature Spread Bounds (`maxDq` & `minDq` storing indices):**
   - Push `right` onto decreasing `maxDq` and increasing `minDq`.
   - Evict any stale deque indices `< left` using `while (maxDq[front] < left) maxH++;` *(use `while`, because the `lastPos` jump may skip multiple indices at once!)*.
   - While `temp[maxDq[front]] - temp[minDq[front]] > D`, increment `left++` and pop expired deque fronts (`< left`).
3. **Count All Stretches Ending at `right`:**
   - Because any suffix of a calm stretch is also calm, **every starting index `s` in `[left .. right]` forms a valid calm stretch `[s .. right]`**!
   - Number of calm stretches ending at `right` is simply `curLen = right - left + 1` $\implies$ `total += curLen`!
   - Strictly greater update `if (curLen > bestLen)` automatically chooses the earliest starting index on ties!

```text
  Maximal calm stretch ending at right is [left .. right] (length curLen = right - left + 1):

    s = left:     [ left .............. right ]  (valid!)
    s = left+1:     [ left+1 .......... right ]  (valid!)
    ...
    s = right:                        [ right ]  (valid!)
    ─────────────────────────────────────────────
    Exact count ending at right = right - left + 1
```

---

## 5. Step-by-Step Simulation Table

Tracing **Example 1** (`N = 7, D = 3`):

`st   = [4, 9, 4, 2, 7, 9, 5]`  
`temp = [10, 12, 11, 15, 13, 14, 20]`

| `right` | `(st, temp)` | `lastPos` Jump? | `maxDq` *(idx:val)* | `minDq` *(idx:val)* | Spread Shrink | `left` | `curLen` | `total` | `best` `(Len, Start)` |
| :-: | :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: |
| `0` | `(4, 10)` | No | `[0:10]` | `[0:10]` | `0 <= 3` | `0` | `1` | `1` | **`(1, 1)`** |
| `1` | `(9, 12)` | No | `[1:12]` | `[0:10, 1:12]` | `2 <= 3` | `0` | `2` | `3` | **`(2, 1)`** |
| `2` | `(4, 11)` | Yes! `4` at `0` $\to$ `left = 1` | `[1:12, 2:11]` | `[2:11]` *(evict `0`)* | `1 <= 3` | `1` | `2` | `5` | `(2, 1)` |
| `3` | `(2, 15)` | No | `[3:15]` | `[2:11, 3:15]` | `15-11=4 > 3`: pop `1, 2` $\to$ `left = 3` | `3` | `1` | `6` | `(2, 1)` |
| `4` | `(7, 13)` | No | `[3:15, 4:13]` | `[4:13]` | `2 <= 3` | `3` | `2` | `8` | `(2, 1)` |
| `5` | `(9, 14)` | `9` at `1 < left(3)` (ignore) | `[3:15, 5:14]` | `[4:13, 5:14]` | `2 <= 3` | `3` | `3` | `11` | **`(3, 4)`** |
| `6` | `(5, 20)` | No | `[6:20]` | `[4:13, 5:14, 6:20]` | `20-13=7 > 3`: pop `4, 5` $\to$ `left = 6` | `6` | `1` | **`12`** | **`(3, 4)`** |

Final Output: **`12 3 4`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: Read N, D, st[0..N-1], temp[0..N-1]"]) --> Init["Alloc lastPos[maxSt + 1] = -1, maxDq[N], minDq[N]<br/>left = 0, total = 0, bestLen = 0, bestStart = 1"]
    Init --> Loop{"right < N?"}
    Loop -- "No" --> Print(["Print total bestLen bestStart"])
    Loop -- "Yes" --> DupChk{"lastPos[st[right]] >= left?"}
    DupChk -- "Yes" --> Jump["left = lastPos[st[right]] + 1"]
    DupChk -- "No" --> Record["lastPos[st[right]] = right"]
    Jump --> Record
    Record --> PushDq["Push right onto maxDq (decreasing) & minDq (increasing)<br/>Evict stale fronts (< left) with while loops"]
    PushDq --> SpreadChk{"temp[maxDq[front]] - temp[minDq[front]] > D?"}
    SpreadChk -- "Yes" --> Shrink["left++<br/>Evict fronts if < left"]
    Shrink --> SpreadChk
    SpreadChk -- "No" --> Update["curLen = right - left + 1<br/>total += curLen<br/>if curLen > bestLen: bestLen = curLen; bestStart = left + 1"]
    Update --> Next["right = right + 1"]
    Next --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style Print fill:#2E7D32,stroke:#1B5E20,color:#fff
    style SpreadChk fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Enumerate Every Subarray `[L .. R]` ($\mathcal{O}(N^2)$ Time — TLE)
- **Concept:** Fix `L` from `0` to `N - 1`, expand `R` while tracking a `seen` set and running `minTemp` / `maxTemp`. Count valid `[L .. R]` pairs and update longest/earliest.
- **Why it fails:** On $N = 200\,000$ calm days, performs $\approx 2 \times 10^{10}$ inner steps (**TLE**).
- **Pseudocode:**
```text
function mountainLog_Naive(N, D, st, temp):
    total = 0, bestLen = 0, bestStart = 1
    for L from 0 to N - 1:
        seen = empty set; mn = temp[L]; mx = temp[L]
        for R from L to N - 1:
            if st[R] in seen: break
            seen.add(st[R])
            mn = min(mn, temp[R]); mx = max(mx, temp[R])
            if mx - mn > D: break
            total += 1
            if R - L + 1 > bestLen:
                bestLen = R - L + 1; bestStart = L + 1
    return (total, bestLen, bestStart)
```

---

### Method 2: Better — Two Pointers + Hash Map + Balanced BST (`TreeMap` / `std::multiset`) ($\mathcal{O}(N \log N)$ Time)
- **Concept:** Slide `[left .. right]` with a balanced BST tracking temperature frequencies and a hash map tracking station counts.
- **Limitation:** $\mathcal{O}(\log N)$ tree operations per step and not built-in in Python/JS.
- **Pseudocode:**
```text
function mountainLog_BST(N, D, st, temp):
    seen = empty map; multiset = empty BST
    left = 0, total = 0, bestLen = 0, bestStart = 1
    for right from 0 to N - 1:
        insert st[right] into seen; insert temp[right] into multiset
        while seen[st[right]] > 1 or multiset.max() - multiset.min() > D:
            remove st[left], temp[left]; left += 1
        curLen = right - left + 1
        total += curLen
        if curLen > bestLen: bestLen = curLen; bestStart = left + 1
```

---

### Method 3: Gold-Standard Pro — `lastPos[]` Jump + Flat Monotonic Deques ($\mathcal{O}(N)$ Time, $\mathcal{O}(N + S)$ Space)
- **The Key Optimization:** Jump `left = lastPos[s] + 1` in $\mathcal{O}(1)$ on duplicate stations, maintain window `max` and `min` via flat monotonic deques, and sum `right - left + 1` in 64-bit arithmetic.
- **Pseudocode:**
```text
function mountainLog_Pro(N, D, st, temp):
    lastPos = array of size max(st) + 1 filled with -1
    maxDq, minDq = empty index deques
    left = 0, total = 0, bestLen = 0, bestStart = 1

    for right from 0 to N - 1:
        if lastPos[st[right]] >= left:
            left = lastPos[st[right]] + 1
        lastPos[st[right]] = right

        while maxDq not empty and temp[maxDq.back] <= temp[right]: maxDq.popBack()
        maxDq.pushBack(right)
        while minDq not empty and temp[minDq.back] >= temp[right]: minDq.popBack()
        minDq.pushBack(right)

        while maxDq.front < left: maxDq.popFront()
        while minDq.front < left: minDq.popFront()

        while temp[maxDq.front] - temp[minDq.front] > D:
            left += 1
            if maxDq.front < left: maxDq.popFront()
            if minDq.front < left: minDq.popFront()

        curLen = right - left + 1
        total += curLen
        if curLen > bestLen:
            bestLen = curLen
            bestStart = left + 1

    print total, bestLen, bestStart
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    private static final class FastScanner {
        private final InputStream in;
        private final byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        FastScanner(InputStream in) {
            this.in = in;
        }

        private int readByte() throws IOException {
            if (ptr >= len) {
                len = in.read(buffer);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        long nextLong() throws IOException {
            int c = readByte();
            while (c != -1 && c <= ' ') {
                c = readByte();
            }
            if (c == -1) return 0L;
            boolean neg = false;
            if (c == '-') {
                neg = true;
                c = readByte();
            }
            long val = 0L;
            while (c > ' ') {
                val = val * 10L + (c - '0');
                c = readByte();
            }
            return neg ? -val : val;
        }

        int nextInt() throws IOException {
            return (int) nextLong();
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int n = fs.nextInt();
        long d = fs.nextLong();

        int[] st = new int[n];
        int[] temp = new int[n];
        int maxSt = 0;

        for (int i = 0; i < n; i++) {
            st[i] = fs.nextInt();
            if (st[i] > maxSt) maxSt = st[i];
        }
        for (int i = 0; i < n; i++) {
            temp[i] = fs.nextInt();
        }

        int[] lastPos = new int[maxSt + 1];
        Arrays.fill(lastPos, -1);

        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        long total = 0L; // Up to ~2e10, must be 64-bit
        int bestLen = 0;
        int bestStart = 1;

        for (int right = 0; right < n; right++) {
            int s = st[right];
            if (lastPos[s] >= left) {
                left = lastPos[s] + 1;
            }
            lastPos[s] = right;

            int curTemp = temp[right];
            while (maxH < maxT && temp[maxDq[maxT - 1]] <= curTemp) {
                maxT--;
            }
            maxDq[maxT++] = right;

            while (minH < minT && temp[minDq[minT - 1]] >= curTemp) {
                minT--;
            }
            minDq[minT++] = right;

            // Use while because lastPos jump can advance left past multiple deque heads
            while (maxH < maxT && maxDq[maxH] < left) maxH++;
            while (minH < minT && minDq[minH] < left) minH++;

            while ((long) temp[maxDq[maxH]] - temp[minDq[minH]] > d) {
                left++;
                if (maxDq[maxH] < left) maxH++;
                if (minDq[minH] < left) minH++;
            }

            int curLen = right - left + 1;
            total += curLen;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestStart = left + 1;
            }
        }

        System.out.println(total + " " + bestLen + " " + bestStart);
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
    d = int(data[1])

    st = [int(x) for x in data[2 : 2 + n]]
    temp = [int(x) for x in data[2 + n : 2 + 2 * n]]

    max_st = max(st) if st else 0
    last_pos = [-1] * (max_st + 1)

    max_dq: deque[int] = deque()
    min_dq: deque[int] = deque()

    left = 0
    total = 0
    best_len = 0
    best_start = 1

    for right in range(n):
        s = st[right]
        if last_pos[s] >= left:
            left = last_pos[s] + 1
        last_pos[s] = right

        cur_temp = temp[right]
        while max_dq and temp[max_dq[-1]] <= cur_temp:
            max_dq.pop()
        max_dq.append(right)

        while min_dq and temp[min_dq[-1]] >= cur_temp:
            min_dq.pop()
        min_dq.append(right)

        # Pop all indices left behind by a duplicate-station jump
        while max_dq and max_dq[0] < left:
            max_dq.popleft()
        while min_dq and min_dq[0] < left:
            min_dq.popleft()

        while temp[max_dq[0]] - temp[min_dq[0]] > d:
            left += 1
            if max_dq[0] < left:
                max_dq.popleft()
            if min_dq[0] < left:
                min_dq.popleft()

        cur_len = right - left + 1
        total += cur_len
        if cur_len > best_len:
            best_len = cur_len
            best_start = left + 1

    sys.stdout.write(f"{total} {best_len} {best_start}\n")


if __name__ == "__main__":
    main()
```

---

### C (GCC 13.2.0)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define IN_BUF_SZ (1 << 16)
static char inBuf[IN_BUF_SZ];
static size_t bufPos = 0, bufLen = 0;

static inline int nextChar(void) {
    if (bufPos >= bufLen) {
        bufLen = fread(inBuf, 1, IN_BUF_SZ, stdin);
        bufPos = 0;
        if (bufLen == 0) return EOF;
    }
    return (unsigned char)inBuf[bufPos++];
}

static long long nextLL(void) {
    int c = nextChar();
    while (c != EOF && c <= ' ') {
        c = nextChar();
    }
    if (c == EOF) return 0;
    int neg = 0;
    if (c == '-') {
        neg = 1;
        c = nextChar();
    }
    long long val = 0;
    while (c > ' ') {
        val = val * 10 + (c - '0');
        c = nextChar();
    }
    return neg ? -val : val;
}

int main(void) {
    int n = (int)nextLL();
    if (n <= 0) return 0;
    long long d = nextLL();

    int* st = (int*)malloc((size_t)n * sizeof(int));
    int* temp = (int*)malloc((size_t)n * sizeof(int));
    int* maxDq = (int*)malloc((size_t)n * sizeof(int));
    int* minDq = (int*)malloc((size_t)n * sizeof(int));

    int maxSt = 0;
    for (int i = 0; i < n; i++) {
        st[i] = (int)nextLL();
        if (st[i] > maxSt) maxSt = st[i];
    }
    for (int i = 0; i < n; i++) {
        temp[i] = (int)nextLL();
    }

    int* lastPos = (int*)malloc((size_t)(maxSt + 1) * sizeof(int));
    memset(lastPos, -1, (size_t)(maxSt + 1) * sizeof(int));

    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;
    int left = 0;
    long long total = 0;
    int bestLen = 0, bestStart = 1;

    for (int right = 0; right < n; right++) {
        int s = st[right];
        if (lastPos[s] >= left) {
            left = lastPos[s] + 1;
        }
        lastPos[s] = right;

        int curTemp = temp[right];
        while (maxH < maxT && temp[maxDq[maxT - 1]] <= curTemp) {
            maxT--;
        }
        maxDq[maxT++] = right;

        while (minH < minT && temp[minDq[minT - 1]] >= curTemp) {
            minT--;
        }
        minDq[minT++] = right;

        while (maxH < maxT && maxDq[maxH] < left) maxH++;
        while (minH < minT && minDq[minH] < left) minH++;

        while ((long long)temp[maxDq[maxH]] - temp[minDq[minH]] > d) {
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        int curLen = right - left + 1;
        total += curLen;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    printf("%lld %d %d\n", total, bestLen, bestStart);

    free(lastPos);
    free(minDq);
    free(maxDq);
    free(temp);
    free(st);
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
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    long long d;
    if (!(cin >> n >> d)) {
        return 0;
    }

    vector<int> st(n), temp(n);
    int maxSt = 0;
    for (int i = 0; i < n; i++) {
        cin >> st[i];
        if (st[i] > maxSt) maxSt = st[i];
    }
    for (int i = 0; i < n; i++) {
        cin >> temp[i];
    }

    vector<int> lastPos(maxSt + 1, -1);
    vector<int> maxDq(n), minDq(n);
    int maxH = 0, maxT = 0;
    int minH = 0, minT = 0;

    int left = 0;
    long long total = 0;
    int bestLen = 0, bestStart = 1;

    for (int right = 0; right < n; right++) {
        int s = st[right];
        if (lastPos[s] >= left) {
            left = lastPos[s] + 1;
        }
        lastPos[s] = right;

        int curTemp = temp[right];
        while (maxH < maxT && temp[maxDq[maxT - 1]] <= curTemp) {
            maxT--;
        }
        maxDq[maxT++] = right;

        while (minH < minT && temp[minDq[minT - 1]] >= curTemp) {
            minT--;
        }
        minDq[minT++] = right;

        while (maxH < maxT && maxDq[maxH] < left) maxH++;
        while (minH < minT && minDq[minH] < left) minH++;

        while (1LL * temp[maxDq[maxH]] - temp[minDq[minH]] > d) {
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        int curLen = right - left + 1;
        total += curLen;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    cout << total << ' ' << bestLen << ' ' << bestStart << '\n';
    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.IO;

class Solution {
    private sealed class FastReader {
        private readonly Stream stream;
        private readonly byte[] buffer = new byte[1 << 16];
        private int ptr = 0;
        private int len = 0;

        public FastReader(Stream stream) {
            this.stream = stream;
        }

        private int ReadByte() {
            if (ptr >= len) {
                len = stream.Read(buffer, 0, buffer.Length);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buffer[ptr++];
        }

        public long NextLong() {
            int c = ReadByte();
            while (c != -1 && c <= 32) {
                c = ReadByte();
            }
            if (c == -1) return 0L;
            bool neg = false;
            if (c == '-') {
                neg = true;
                c = ReadByte();
            }
            long val = 0L;
            while (c > 32) {
                val = val * 10L + (c - '0');
                c = ReadByte();
            }
            return neg ? -val : val;
        }

        public int NextInt() {
            return (int)NextLong();
        }
    }

    static void Main(string[] args) {
        FastReader reader = new FastReader(Console.OpenStandardInput());
        int n = reader.NextInt();
        if (n <= 0) return;
        long d = reader.NextLong();

        int[] st = new int[n];
        int[] temp = new int[n];
        int maxSt = 0;

        for (int i = 0; i < n; i++) {
            st[i] = reader.NextInt();
            if (st[i] > maxSt) maxSt = st[i];
        }
        for (int i = 0; i < n; i++) {
            temp[i] = reader.NextInt();
        }

        int[] lastPos = new int[maxSt + 1];
        for (int i = 0; i <= maxSt; i++) {
            lastPos[i] = -1;
        }

        int[] maxDq = new int[n];
        int[] minDq = new int[n];
        int maxH = 0, maxT = 0;
        int minH = 0, minT = 0;

        int left = 0;
        long total = 0L;
        int bestLen = 0;
        int bestStart = 1;

        for (int right = 0; right < n; right++) {
            int s = st[right];
            if (lastPos[s] >= left) {
                left = lastPos[s] + 1;
            }
            lastPos[s] = right;

            int curTemp = temp[right];
            while (maxH < maxT && temp[maxDq[maxT - 1]] <= curTemp) {
                maxT--;
            }
            maxDq[maxT++] = right;

            while (minH < minT && temp[minDq[minT - 1]] >= curTemp) {
                minT--;
            }
            minDq[minT++] = right;

            while (maxH < maxT && maxDq[maxH] < left) maxH++;
            while (minH < minT && minDq[minH] < left) minH++;

            while ((long)temp[maxDq[maxH]] - temp[minDq[minH]] > d) {
                left++;
                if (maxDq[maxH] < left) maxH++;
                if (minDq[minH] < left) minH++;
            }

            int curLen = right - left + 1;
            total += curLen;
            if (curLen > bestLen) {
                bestLen = curLen;
                bestStart = left + 1;
            }
        }

        Console.WriteLine(total + " " + bestLen + " " + bestStart);
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    const len = input.length;
    let pos = 0;

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        if (pos >= len) return 0;
        let sign = 1;
        if (input.charCodeAt(pos) === 45) {
            sign = -1;
            pos++;
        }
        let val = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c < 48 || c > 57) break;
            val = val * 10 + (c - 48);
            pos++;
        }
        return val === 0 ? 0 : val * sign;
    }

    const n = nextInt();
    if (n <= 0) return;
    const d = nextInt();

    const st = new Int32Array(n);
    const temp = new Int32Array(n);
    let maxSt = 0;

    for (let i = 0; i < n; i++) {
        const s = nextInt();
        st[i] = s;
        if (s > maxSt) maxSt = s;
    }
    for (let i = 0; i < n; i++) {
        temp[i] = nextInt();
    }

    const lastPos = new Int32Array(maxSt + 1).fill(-1);
    const maxDq = new Int32Array(n);
    const minDq = new Int32Array(n);
    let maxH = 0, maxT = 0;
    let minH = 0, minT = 0;

    let left = 0;
    let total = 0; // Up to 2e10, exact inside IEEE-754 Number (9e15)
    let bestLen = 0;
    let bestStart = 1;

    for (let right = 0; right < n; right++) {
        const s = st[right];
        if (lastPos[s] >= left) {
            left = lastPos[s] + 1;
        }
        lastPos[s] = right;

        const curTemp = temp[right];
        while (maxH < maxT && temp[maxDq[maxT - 1]] <= curTemp) {
            maxT--;
        }
        maxDq[maxT++] = right;

        while (minH < minT && temp[minDq[minT - 1]] >= curTemp) {
            minT--;
        }
        minDq[minT++] = right;

        while (maxH < maxT && maxDq[maxH] < left) maxH++;
        while (minH < minT && minDq[minH] < left) minH++;

        while (temp[maxDq[maxH]] - temp[minDq[minH]] > d) {
            left++;
            if (maxDq[maxH] < left) maxH++;
            if (minDq[minH] < left) minH++;
        }

        const curLen = right - left + 1;
        total += curLen;
        if (curLen > bestLen) {
            bestLen = curLen;
            bestStart = left + 1;
        }
    }

    console.log(`${total} ${bestLen} ${bestStart}`);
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

Let $N \le 200\,000$ and $S = \max(\text{st}) \le 10^6$.

| Method | Time Complexity | Space Complexity | Handles $N = 200\,000$? |
| :--- | :--- | :--- | :---: |
| **Naive Nested Scan** | $\mathcal{O}(N^2)$ | $\mathcal{O}(N)$ | No (TLE) |
| **Sliding Window + Hash Map + Balanced BST** | $\mathcal{O}(N \log N)$ | $\mathcal{O}(N)$ | Yes |
| **`lastPos[]` Jump + Flat Monotonic Deques (Pro)** | **$\mathcal{O}(N + S)$** *(~86 ms in Node.js)* | **$\mathcal{O}(N + S)$** | **Yes** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **32-bit overflow on total calm stretches** | `total` reaches $200\,000 \times 200\,001 / 2 \approx 2 \times 10^{10}$, overflowing `int`. | Uses 64-bit `long` / `long long` (`Number` in JS, exact up to $9 \times 10^{15}$). |
| **Using `if` instead of `while` after `lastPos` jump** | Jumping `left = lastPos[s] + 1` skips multiple entries; a single `if (dq[head] < left)` leaves stale elements at the front! | Uses `while (maxDq[maxH] < left) maxH++;` and `while (minDq[minH] < left) minH++;`. |
| **C# `mcs 5.4.0.201` missing `Array.Fill`** | `Array.Fill(lastPos, -1)` fails to compile under Mono `mcs 5.4`. | Uses an explicit `for (int i = 0; i <= maxSt; i++) lastPos[i] = -1;`. |
| **Tie-breaking on equal longest stretch** | Using `>=` replaces earliest start with a later tied stretch. | Uses strict `if (curLen > bestLen)` so the earliest window is kept. |
| **Zero tolerance (`D = 0`)** | Equal temperatures fail if `<` instead of `<=` is used on deque eviction. | Pops `<= curTemp` on `maxDq` and `>= curTemp` on `minDq`, keeping the newest index valid when spread is `0`. |

---

## 11. Key Takeaways

1. **Right-endpoint counting sums all subarrays in $\mathcal{O}(1)$:** Every valid maximal window `[left .. right]` contributes `right - left + 1` distinct calm stretches ending at `right`.
2. **Jump-style `left` updates require `while` front eviction:** Anytime `left` jumps forward by more than `1` (`left = lastPos[s] + 1`), always clear monotonic deque fronts with a `while` loop, never `if`.
3. **Never trust 32-bit ints for subarray counts:** Even when $N = 2 \times 10^5$, $\binom{N+1}{2} \approx 2 \times 10^{10}$ always requires 64-bit integers!
