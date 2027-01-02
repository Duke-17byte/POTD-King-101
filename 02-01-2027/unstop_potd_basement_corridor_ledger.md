# Unstop Problem of the Day: Basement Corridor Ledger

- **Platform:** [Unstop](https://unstop.com/)
- **Difficulty:** Easy
- **Topic Tags:** Stack (LIFO), Hash Map, Frequency Counter, Simulation
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Technical Interview Candidates

---

## 1. Problem Statement

A hospital supply corridor is closed at the back end and open at the front entrance. Supply trolleys park one behind another, so **only the trolley nearest the entrance** (the most recently parked trolley) can leave — a **LIFO Stack**.

Process $E$ events ($1 \le E \le 200\,000$), each carrying batch codes $1 \le \text{code} \le 10^9$:
- **`P code` (Parking):** A trolley with `code` rolls in and parks nearest the entrance. Produces **no output**.
- **`R` (Departure):** The trolley nearest the entrance leaves.
  - If the corridor is empty, output `EMPTY`.
  - Otherwise, output `(removed code) (number of distinct batch codes remaining in the corridor)`.

---

## 2. Examples & Visual Walkthroughs

### Example 1 (Sample Testcase 0)

#### Input:
```text
7
P 12
P 7
P 12
R
R
P 5
R
```

#### Output:
```text
12 2
7 1
5 1
```

#### Corridor Stack & Frequency Simulation:
```text
Event    Corridor (Back -> Entrance)   Freq Map        Distinct   Output
──────────────────────────────────────────────────────────────────────────
P 12     [12]                          {12: 1}            1        —
P 7      [12, 7]                       {12: 1, 7: 1}      2        —
P 12     [12, 7, 12]                   {12: 2, 7: 1}      2        —
R        [12, 7]       (popped 12)     {12: 1, 7: 1}      2       12 2
R        [12]          (popped 7)      {12: 1}            1        7 1
P 5      [12, 5]                       {12: 1, 5: 1}      2        —
R        [12]          (popped 5)      {12: 1}            1        5 1
```

---

### Example 2 (Sample Testcase 1 — Empty Departures)

#### Input:
```text
5
R
P 100
R
R
P 3
```

#### Output:
```text
EMPTY
100 0
EMPTY
```

#### Explanation:
- First `R` sees an empty stack $\implies$ `EMPTY`.
- `P 100` pushes `100` (`distinct = 1`). Second `R` pops `100` (`freq[100]` hits `0`, `distinct = 0`) $\implies$ `100 0`.
- Third `R` sees an empty stack $\implies$ `EMPTY`.
- Final `P 3` prints nothing.

---

## 3. Constraints & System Specifications

| Parameter | Constraint | Implication |
| :--- | :--- | :--- |
| Number of events $E$ | $1 \le E \le 200\,000$ | Rebuilding a `Set` over the stack on every `R` ($\mathcal{O}(E^2)$) **TLEs**. Need $\mathcal{O}(1)$ per event. |
| Batch codes | $1 \le \text{code} \le 10^9$ | Sparse large integers $\implies$ track active counts in a **Hash Map** (never an array of size $10^9$). |

---

## 4. Visual Architecture: LIFO Stack + Incremental Distinct Counter

Maintain three pieces of state:
1. **`stack`:** Records the order of parked trolleys (supports $\mathcal{O}(1)$ push/pop).
2. **`freq` (Hash Map `code -> count`):** Tracks how many trolleys currently inside the corridor carry `code`.
3. **`distinct` (scalar integer):** Maintained incrementally in **$\mathcal{O}(1)$** instead of querying map size or re-counting:
   - On **`P code`**: `freq[code]++`. If `freq[code]` transitioned **`0 -> 1`**, increment `distinct++`.
   - On **`R`**:
     - If `stack` is empty $\implies$ print `"EMPTY"`.
     - Else pop `top = stack.pop()`, decrement `freq[top]--`. If `freq[top]` hits **`0`**, decrement `distinct--`. Print `top distinct`.

```text
  P code:  stack.push(code) ──► freq[code]++ ──► (was 0? distinct++)

  R:       stack empty?
             ├── YES ──► output "EMPTY"
             └── NO  ──► top = stack.pop() ──► freq[top]-- ──► (now 0? distinct--) ──► output "top distinct"
```

---

## 5. Flowchart of Optimal $\mathcal{O}(E)$ Solution

```mermaid
flowchart TD
    Start(["Start: Read E; stack = [], freq = {}, distinct = 0"]) --> Loop{"For e = 1 to E"}
    Loop -- "Done" --> End(["Flush buffered output"])
    Loop -- "P code" --> Push["stack.push(code); freq[code]++"]
    Push --> IncD{"freq[code] == 1?"}
    IncD -- "Yes" --> DUp["distinct++"] --> Loop
    IncD -- "No" --> Loop

    Loop -- "R" --> Empty{"stack empty?"}
    Empty -- "Yes" --> OutE["Append 'EMPTY'"] --> Loop
    Empty -- "No" --> Pop["top = stack.pop(); freq[top]--"]
    Pop --> DecD{"freq[top] == 0?"}
    DecD -- "Yes" --> DDown["distinct--"] --> OutV["Append 'top distinct'"] --> Loop
    DecD -- "No" --> OutV

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style OutE fill:#C62828,stroke:#8E0000,color:#fff
    style OutV fill:#2E7D32,stroke:#1B5E20,color:#fff
    style End fill:#00838F,stroke:#004D40,color:#fff
```

---

## 6. Step-by-Step Simulation Trace

Tracing **`P 9`, `P 4`, `P 9`, `R`, `R`, `R`, `R`**:

| Event | `stack` After | `freq` After | `distinct` | Output |
| :--- | :--- | :--- | :-: | :--- |
| `P 9` | `[9]` | `{9: 1}` | `1` | — |
| `P 4` | `[9, 4]` | `{9: 1, 4: 1}` | `2` | — |
| `P 9` | `[9, 4, 9]` | `{9: 2, 4: 1}` | `2` | — |
| `R` | `[9, 4]` (`9` left) | `{9: 1, 4: 1}` | `2` | **`9 2`** |
| `R` | `[9]` (`4` left) | `{9: 1, 4: 0}` | `1` | **`4 1`** |
| `R` | `[]` (`9` left) | `{9: 0, 4: 0}` | `0` | **`9 0`** |
| `R` | `[]` (empty) | `{9: 0, 4: 0}` | `0` | **`EMPTY`** |

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Recompute Distinct Set Over Stack Per Departure ($\mathcal{O}(E^2)$ Time, $\mathcal{O}(E)$ Space)
- **Concept:** On `P code`, append `code` to a list. On `R`, pop the last element and insert all remaining elements in the list into a temporary `Set` to count distinct codes.
- **Why it fails:** $100{,}000$ pushes followed by $100{,}000$ pops costs $\sim 5 \times 10^9$ set insertions (**TLE**).
- **Pseudocode:**
```text
function solve_Naive(events):
    stack = []
    for ev in events:
        if ev is P(code):
            stack.append(code)
        else:
            if stack is empty: print("EMPTY")
            else:
                top = stack.pop()
                print(top, len(set(stack)))
```

---

### Method 2: Better — Balanced BST / Ordered Map (`TreeMap`) ($\mathcal{O}(E \log E)$ Time, $\mathcal{O}(E)$ Space)
- **Improvement:** Maintain frequencies in a `TreeMap` / `std::map` and erase keys when counts reach zero, reporting `map.size()` in $\mathcal{O}(\log E)$ per event.
- **Why Pro beats it:** Hashing gives **$\mathcal{O}(1)$ average** per operation instead of $\mathcal{O}(\log E)$.

---

### Method 3: Pro — Stack + Hash Map + Incremental `distinct` ($\mathcal{O}(E)$ Time, $\mathcal{O}(E)$ Space)
- **The Key Optimization:** Maintain `distinct` as an integer counter updated strictly on `0 -> 1` and `1 -> 0` transitions of `freq[code]` (so `freq.erase()` is optional and `distinct` is always available in $\mathcal{O}(1)$!).
- **Pseudocode:**
```text
function solve_Pro(events):
    stack = []
    freq = empty HashMap
    distinct = 0

    for ev in events:
        if ev is P(code):
            stack.push(code)
            freq[code] += 1
            if freq[code] == 1:
                distinct += 1
        else:
            if stack is empty:
                print("EMPTY")
            else:
                top = stack.pop()
                freq[top] -= 1
                if freq[top] == 0:
                    distinct -= 1
                print(top, distinct)
```

---

## 8. Multi-Language Implementations

### Java (OpenJDK 21.0)

```java
import java.io.*;
import java.util.*;

class Main {
    // Fast byte-buffered input scanner for mixed numeric and single-letter tokens
    static final class FastScanner {
        private final InputStream in;
        private final byte[] buf = new byte[1 << 16];
        private int ptr = 0, len = 0;

        FastScanner(InputStream in) {
            this.in = in;
        }

        private int readByte() throws IOException {
            if (ptr >= len) {
                len = in.read(buf);
                ptr = 0;
                if (len <= 0) return -1;
            }
            return buf[ptr++];
        }

        int nextInt() throws IOException {
            int c;
            do {
                c = readByte();
                if (c == -1) return -1;
            } while (c <= ' ');

            int res = 0;
            while (c > ' ') {
                res = res * 10 + (c - '0');
                c = readByte();
            }
            return res;
        }

        char nextOp() throws IOException {
            int c;
            do {
                c = readByte();
            } while (c <= ' ');
            return (char) c;
        }
    }

    public static void main(String[] args) throws Exception {
        FastScanner fs = new FastScanner(System.in);
        int E = fs.nextInt();

        // Step 1: Pre-allocate primitive array stack and frequency map
        int[] stack = new int[E];
        int topPtr = 0;

        HashMap<Integer, Integer> freq = new HashMap<>(E * 2 + 16);
        int distinct = 0;
        StringBuilder sb = new StringBuilder();

        // Step 2: Stream E parking ('P') and departure ('R') events
        for (int e = 0; e < E; e++) {
            char op = fs.nextOp();

            if (op == 'P') {
                int code = fs.nextInt();
                stack[topPtr++] = code;

                // Increment batch frequency; if transitioning 0 -> 1, increment distinct count
                int newCnt = freq.getOrDefault(code, 0) + 1;
                freq.put(code, newCnt);
                if (newCnt == 1) {
                    distinct++;
                }
            } else {
                // Departure event ('R')
                if (topPtr == 0) {
                    sb.append("EMPTY\n");
                } else {
                    int topCode = stack[--topPtr];
                    int newCnt = freq.get(topCode) - 1;
                    freq.put(topCode, newCnt);
                    if (newCnt == 0) {
                        distinct--;
                    }
                    sb.append(topCode).append(' ').append(distinct).append('\n');
                }
            }
        }

        // Step 3: Flush output only if at least one departure occurred
        if (sb.length() > 0) {
            System.out.print(sb.toString());
        }
    }
}
```

---

### Python (3.12.11)

```python
import sys


def solve() -> None:
    # Step 1: Read all raw byte tokens quickly from standard input
    tokens = sys.stdin.buffer.read().split()
    if not tokens:
        return

    E = int(tokens[0])
    ptr = 1

    stack: list[int] = []
    freq: dict[int, int] = {}
    distinct = 0
    out: list[str] = []

    # Step 2: Process E events in chronological order
    for _ in range(E):
        op = tokens[ptr]
        ptr += 1

        if op == b"P":
            code = int(tokens[ptr])
            ptr += 1
            stack.append(code)

            # Update count; increment distinct when a new code enters the corridor
            new_cnt = freq.get(code, 0) + 1
            freq[code] = new_cnt
            if new_cnt == 1:
                distinct += 1
        else:
            # Departure event ('R')
            if not stack:
                out.append("EMPTY")
            else:
                top_code = stack.pop()
                new_cnt = freq[top_code] - 1
                freq[top_code] = new_cnt
                if new_cnt == 0:
                    distinct -= 1
                out.append(f"{top_code} {distinct}")

    # Step 3: Print departure outputs if any exist
    if out:
        sys.stdout.write("\n".join(out) + "\n")


if __name__ == "__main__":
    solve()
```

---

### C (GCC 13.2.0)

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

// Fast buffered input scanner
static unsigned char inBuf[1 << 16];
static size_t inPtr = 0, inLen = 0;

static inline int nextByte(void) {
    if (inPtr >= inLen) {
        inLen = fread(inBuf, 1, sizeof(inBuf), stdin);
        inPtr = 0;
        if (inLen == 0) return -1;
    }
    return inBuf[inPtr++];
}

static int nextInt(void) {
    int c;
    do {
        c = nextByte();
        if (c == -1) return -1;
    } while (c <= ' ');

    int res = 0;
    while (c > ' ') {
        res = res * 10 + (c - '0');
        c = nextByte();
    }
    return res;
}

static char nextOp(void) {
    int c;
    do {
        c = nextByte();
    } while (c <= ' ');
    return (char)c;
}

// MurmurHash3 32-bit finalizer prevents open-addressing clustering on batch codes
static inline uint32_t hashInt(uint32_t x) {
    x ^= x >> 16;
    x *= 0x85ebca6bu;
    x ^= x >> 13;
    x *= 0xc2b2ae35u;
    x ^= x >> 16;
    return x;
}

// Capacity 2^19 = 524,288 (> 2.6 * max E = 200,000); 0 marks empty since code >= 1
#define HASH_CAP (1u << 19)
#define HASH_MASK (HASH_CAP - 1u)

int main(void) {
    int E = nextInt();

    // Step 1: Allocate stack and open-addressing frequency table
    int* stack = (int*)malloc((size_t)E * sizeof(int));
    int topPtr = 0;

    int* hKey = (int*)calloc(HASH_CAP, sizeof(int));
    int* hCnt = (int*)calloc(HASH_CAP, sizeof(int));
    int distinct = 0;

    // Step 2: Process E events
    for (int e = 0; e < E; e++) {
        char op = nextOp();

        if (op == 'P') {
            int code = nextInt();
            stack[topPtr++] = code;

            uint32_t idx = hashInt((uint32_t)code) & HASH_MASK;
            while (hKey[idx] != 0 && hKey[idx] != code) {
                idx = (idx + 1u) & HASH_MASK;
            }
            hKey[idx] = code;
            if (++hCnt[idx] == 1) {
                distinct++;
            }
        } else {
            if (topPtr == 0) {
                puts("EMPTY");
            } else {
                int topCode = stack[--topPtr];
                uint32_t idx = hashInt((uint32_t)topCode) & HASH_MASK;
                while (hKey[idx] != topCode) {
                    idx = (idx + 1u) & HASH_MASK;
                }
                if (--hCnt[idx] == 0) {
                    distinct--;
                }
                printf("%d %d\n", topCode, distinct);
            }
        }
    }

    // Step 3: Free heap buffers
    free(stack);
    free(hKey);
    free(hCnt);
    return 0;
}
```

---

### C++ (GCC 13.2.0)

```cpp
#include <cstdint>
#include <iostream>
#include <unordered_map>
#include <vector>
using namespace std;

// SplitMix64 hash prevents hash-collision slowdowns on integer batch codes
struct SafeHash {
    size_t operator()(uint64_t x) const noexcept {
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return static_cast<size_t>(x ^ (x >> 31));
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int E;
    if (!(cin >> E)) return 0;

    vector<int> stk;
    stk.reserve(E);

    unordered_map<int, int, SafeHash> freq;
    freq.reserve(static_cast<size_t>(E) + 16);
    int distinct = 0;

    // Step 1: Process E chronological corridor events
    for (int e = 0; e < E; e++) {
        char op;
        cin >> op;

        if (op == 'P') {
            int code;
            cin >> code;
            stk.push_back(code);
            if (++freq[code] == 1) {
                distinct++;
            }
        } else {
            if (stk.empty()) {
                cout << "EMPTY\n";
            } else {
                int topCode = stk.back();
                stk.pop_back();
                if (--freq[topCode] == 0) {
                    distinct--;
                }
                cout << topCode << ' ' << distinct << '\n';
            }
        }
    }

    return 0;
}
```

---

### C# (mcs 5.4.0.201)

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;

class Solution {
    // Fast byte-buffered reader compatible with Mono C# (mcs 5.4)
    private static readonly Stream InStream = Console.OpenStandardInput();
    private static readonly byte[] Buf = new byte[1 << 16];
    private static int Ptr = 0, Len = 0;

    private static int ReadByte() {
        if (Ptr >= Len) {
            Len = InStream.Read(Buf, 0, Buf.Length);
            Ptr = 0;
            if (Len <= 0) return -1;
        }
        return Buf[Ptr++];
    }

    private static int NextInt() {
        int c;
        do {
            c = ReadByte();
            if (c == -1) return -1;
        } while (c <= ' ');

        int res = 0;
        while (c > ' ') {
            res = res * 10 + (c - '0');
            c = ReadByte();
        }
        return res;
    }

    private static char NextOp() {
        int c;
        do {
            c = ReadByte();
        } while (c <= ' ');
        return (char)c;
    }

    static void Main(String[] args) {
        int E = NextInt();

        // Step 1: Primitive array stack + frequency dictionary
        int[] stack = new int[E];
        int topPtr = 0;

        Dictionary<int, int> freq = new Dictionary<int, int>(E + 16);
        int distinct = 0;
        StringBuilder sb = new StringBuilder();

        // Step 2: Process E events
        for (int e = 0; e < E; e++) {
            char op = NextOp();

            if (op == 'P') {
                int code = NextInt();
                stack[topPtr++] = code;

                int cnt;
                freq.TryGetValue(code, out cnt);
                cnt++;
                freq[code] = cnt;
                if (cnt == 1) {
                    distinct++;
                }
            } else {
                if (topPtr == 0) {
                    sb.Append("EMPTY\n");
                } else {
                    int topCode = stack[--topPtr];
                    int cnt = freq[topCode] - 1;
                    freq[topCode] = cnt;
                    if (cnt == 0) {
                        distinct--;
                    }
                    sb.Append(topCode).Append(' ').Append(distinct).Append('\n');
                }
            }
        }

        // Step 3: Emit output lines if any departure events occurred
        if (sb.Length > 0) {
            Console.Write(sb.ToString());
        }
    }
}
```

---

### JavaScript (Node.js 24.4.1)

```javascript
function processData(input) {
    // Step 1: Zero-allocation scanner for commands ('P'/'R') and batch integers
    const len = input.length;
    let pos = 0;

    function nextInt() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        if (pos >= len) return -1;
        let res = 0;
        while (pos < len) {
            const c = input.charCodeAt(pos);
            if (c <= 32) break;
            res = res * 10 + (c - 48);
            pos++;
        }
        return res;
    }

    function nextOp() {
        while (pos < len && input.charCodeAt(pos) <= 32) pos++;
        return pos < len ? input[pos++] : "";
    }

    const E = nextInt();
    if (E === -1) return;

    // Step 2: Typed stack + Map frequency counter + O(1) distinct tracker
    const stack = new Int32Array(E);
    let topPtr = 0;

    const freq = new Map();
    let distinct = 0;
    const out = [];

    // Step 3: Stream all E events
    for (let e = 0; e < E; e++) {
        const op = nextOp();

        if (op === "P") {
            const code = nextInt();
            stack[topPtr++] = code;

            const newCnt = (freq.get(code) || 0) + 1;
            freq.set(code, newCnt);
            if (newCnt === 1) {
                distinct++;
            }
        } else {
            if (topPtr === 0) {
                out.push("EMPTY");
            } else {
                const topCode = stack[--topPtr];
                const newCnt = freq.get(topCode) - 1;
                freq.set(topCode, newCnt);
                if (newCnt === 0) {
                    distinct--;
                }
                out.push(topCode + " " + distinct);
            }
        }
    }

    // Step 4: Write output only if departure lines were produced
    if (out.length > 0) {
        process.stdout.write(out.join("\n") + "\n");
    }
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

## 9. Complexity Analysis

| Metric | Complexity | Explanation |
| :--- | :---: | :--- |
| **Time Complexity** | $\mathcal{O}(E)$ | Every `P` and `R` event runs in $\mathcal{O}(1)$ average time via stack push/pop and hash map count updates. |
| **Space Complexity** | $\mathcal{O}(E)$ | `stack` and `freq` each hold at most $E \le 200\,000$ entries. |

---

## 10. Edge Cases & Common Pitfalls

1. **Printing Remaining `1`s Only Once Instead of Maintaining Frequency:**
   - **Pitfall:** Using a `HashSet` instead of a frequency map breaks as soon as two trolleys share batch code `12` — removing one `12` wrongly removes `12` from the distinct set!
   - **Fix:** Track exact counts (`freq[code]`), updating `distinct` only on `0 -> 1` and `1 -> 0` transitions.
2. **Leaving Keys with Count `0` Inside `freq` Without Using `distinct`:**
   - **Pitfall:** Printing `freq.size()` when keys reach count `0` leaves `0`-count keys counted as present!
   - **Fix:** Maintain a dedicated `distinct` counter (or erase keys on `cnt == 0`).
3. **Empty Corridor Departures & Zero-Departure Logs:**
   - **Check:** Print `"EMPTY"` on empty pops, and print nothing if `out` is empty.

---

## 11. Key Takeaways & Interview Tips

- **Stack + Frequency Map (`0 <-> 1` Distinct Counter):** Pairing a LIFO stack with a `freq` map and incremental `distinct` counter is a clean building block for frequency-stack / sliding-distinct problems in $\mathcal{O}(1)$ amortized time per operation.
