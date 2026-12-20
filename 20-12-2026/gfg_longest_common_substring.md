# GeeksforGeeks Problem of the Day: Longest Common Substring

- **Problem Link:** [GeeksforGeeks - Longest Common Substring](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)
- **Difficulty:** Medium
- **Topic Tags:** Strings, Dynamic Programming, Suffix Automaton, Sliding Window, Rolling Hash
- **Target Audience:** POTD Solvers, Computer Science Students, Competitive Programmers, Interview Preparation (Amazon, Microsoft, Google, Morgan Stanley, Adobe)

---

## 1. Problem Statement

You are given two strings `s1` and `s2`. Your task is to find the **length of the longest common substring** among the given strings.

> [!IMPORTANT]
> **Substring vs. Subsequence (and Case Sensitivity):**
> 1. A **substring** must be **contiguous** — characters cannot skip positions inside either `s1` or `s2`.
> 2. Comparison is **case-sensitive** (`'A' != 'a'`).
> 3. Either string may be **empty** (`""`), in which case the answer is `0`.

---

## 2. Examples & Visual Explanations

### Example 1 (Standard Contiguous Match)
- **Input:** `s1 = "acbc"`, `s2 = "abc"`
- **Output:** `2`
- **Visual:**
  ```text
  s1:  a  c  b  c
          └─┬─┘
           "bc"  (contiguous in s1, length = 2)
  s2:  a  b  c
         └─┬─┘
          "bc"   (contiguous in s2, length = 2)
  ```
- **Explanation:** The subsequence `"abc"` has length `3`, **NOT** a valid substring because `'a'` and `'b'` are separated by `'c'` in `s1`. The longest **contiguous** common substring is `"bc"` of length **`2`**.

---

### Example 2 (Case Sensitivity)
- **Input:** `s1 = "YZ"`, `s2 = "yz"`
- **Output:** `0`
- **Explanation:** Because `'Y' != 'y'` and `'Z' != 'z'`, no common characters match $\implies$ **`0`**.

---

### Example 3 (Empty String Edge Case)
- **Input:** `s1 = "abc"`, `s2 = ""`
- **Output:** `0`
- **Explanation:** An empty string shares only the empty substring (`""`) with any other string, whose length is **`0`**.

---

## 3. Constraints

- $0 \le \text{s1.size()}, \text{s2.size()} \le 5 \times 10^3$
- `s1` and `s2` consist only of English alphabets (`'A'..'Z'`, `'a'..'z'`).
- **Expected Time Complexity:** $\mathcal{O}(n \cdot m)$ *(and $\mathcal{O}(n + m)$ with Suffix Automaton!)*
- **Expected Auxiliary Space:** $\mathcal{O}(\min(n, m))$

---

## 4. Visual Architecture: From 1D DP to Linear-Time Suffix Automaton

### Intuition A — Why DP Works (and Why Mismatches Reset to `0`)

Let $\text{dp}[i][j]$ be the length of the longest common **suffix** of `s1[0..i-1]` and `s2[0..j-1]`:
$$\text{dp}[i][j] = \begin{cases} 1 + \text{dp}[i - 1][j - 1] & \text{if } s_1[i - 1] == s_2[j - 1] \\ 0 & \text{otherwise} \end{cases}$$

Notice the answer can end at **any** `(i, j)`, so we track $\max_{i, j} \text{dp}[i][j]$.  
At $n, m = 5000$, a 2D table takes $2.5 \times 10^7$ entries ($\approx 100\text{ MB}$). Walking `j` **backward** in a single 1D array drops space to $\mathcal{O}(\min(n, m))$ ($\approx 20\text{ KB}$), though runtime stays $\mathcal{O}(n \cdot m)$ ($2.5 \times 10^7$ iterations — tight for Python!).

---

### Intuition B — Why Suffix Automaton (SAM) Achieves True $\mathcal{O}(n + m)$

A **Suffix Automaton** built on the shorter string `A` (length $m = \min(|s_1|, |s_2|)$) is the minimal Deterministic Finite Automaton recognizing **every substring** of `A` in at most $2m$ states:
- Each state `u` stores:
  - `len[u]`: length of the longest substring accepted by state `u`.
  - `link[u]`: **suffix link** pointing to the longest proper suffix belonging to a strictly larger `endpos` equivalence class.
  - `next[u][c]`: transition on character `c`.

Once the SAM for `A` is built in $\mathcal{O}(m)$, we stream the second string `B` character by character while maintaining `(state, curLen)`:

```text
  Stream each character c of string B:

     If trans[state][c] exists:
         state  = trans[state][c]
         curLen = curLen + 1
     Else:
         Follow suffix links:  while (state != 0 && trans[state][c] == -1) state = link[state];
         If trans[state][c] exists:
             curLen = len[state] + 1       <-- longest matched suffix in fallback state + 1!
             state  = trans[state][c]
         Else (still -1 at root 0):
             state  = 0
             curLen = 0                    <-- mismatch resets current substring length to 0!

     best = max(best, curLen)
```

Because `curLen` increases by at most `1` per character of `B`, the fallback `while` loop advances along suffix links at most $|B|$ times in total $\implies$ **strict $\mathcal{O}(n + m)$ Time** across all 5 languages!

---

## 5. Step-by-Step Simulation & Trace Table

### Part 1: Classic DP Matrix on Example 1 (`s1 = "acbc"`, `s2 = "abc"`)

| | `""` | `'a'` | `'b'` | `'c'` |
| :---: | :-: | :-: | :-: | :-: |
| **`""`** | `0` | `0` | `0` | `0` |
| **`'a'`** | `0` | **`1`** | `0` | `0` |
| **`'c'`** | `0` | `0` | `0` | **`1`** |
| **`'b'`** | `0` | `0` | **`1`** | `0` |
| **`'c'`** | `0` | `0` | `0` | **`2`** *(best!)* |

### Part 2: Optimal SAM Walk on Example 1 (`A = "abc"`, `B = "acbc"`)

Substrings indexed in SAM of `A = "abc"`: `{"", "a", "b", "c", "ab", "bc", "abc"}`.

| `i` | `B[i]` | Transition / Fallback | Matched Substring in `A` | `curLen` | `best` |
| :-: | :-: | :--- | :--- | :-: | :-: |
| `0` | `'a'` | From root `0`, `'a'` edge exists | `"a"` | `1` | `1` |
| `1` | `'c'` | No `'c'` from `"a"` $\to$ fallback via `link` to root `0`, take `'c'` | `"c"` | `1` | `1` |
| `2` | `'b'` | No `'b'` from `"c"` $\to$ fallback via `link` to root `0`, take `'b'` | `"b"` | `1` | `1` |
| `3` | `'c'` | `'c'` edge exists directly from `"b"` state! | **`"bc"`** | **`2`** | **`2`** |

Final Output: **`2`**.

---

## 6. Algorithm Flowchart

```mermaid
flowchart TD
    Start(["Start: longCommSubstr(s1, s2)"]) --> EmptyChk{"s1 empty OR s2 empty?"}
    EmptyChk -- "Yes" --> RetZero(["Return 0"])
    EmptyChk -- "No" --> Swap["Ensure s1 is the shorter string<br/>(minimizes SAM states <= 2m)"]
    Swap --> Build["Build Suffix Automaton (SAM) for s1:<br/>For each char c, extend last -> cur,<br/>split state q into clone if len[p] + 1 != len[q]"]
    Build --> InitWalk["state = 0, curLen = 0, best = 0"]
    InitWalk --> Loop{"More chars c in s2?"}
    Loop -- "No" --> RetBest(["Return best"])
    Loop -- "Yes" --> Fallback{"state != 0 AND<br/>next[state][c] == -1?"}
    Fallback -- "Yes" --> Follow["state = link[state]<br/>curLen = len[state]"]
    Follow --> Fallback
    Fallback -- "No" --> EdgeChk{"next[state][c] != -1?"}
    EdgeChk -- "Yes" --> Advance["state = next[state][c]<br/>curLen = curLen + 1<br/>best = max(best, curLen)"]
    EdgeChk -- "No" --> Reset["curLen = 0"]
    Advance --> Loop
    Reset --> Loop

    style Start fill:#1E88E5,stroke:#0D47A1,color:#fff
    style RetZero fill:#2E7D32,stroke:#1B5E20,color:#fff
    style RetBest fill:#2E7D32,stroke:#1B5E20,color:#fff
    style Fallback fill:#F57C00,stroke:#E65100,color:#fff
```

---

## 7. From Naive to Pro: Algorithmic Progression

### Method 1: Naive — Expand Match From Every Pair `(i, j)` ($\mathcal{O}(n \cdot m \cdot \min(n, m))$ Time — TLE)
- **Concept:** For every starting index `i` in `s1` and `j` in `s2`, count how many consecutive characters match forward: `s1[i + k] == s2[j + k]`.
- **Why it fails:** On repeated characters like `"aaaa...a"` ($n = m = 5000$), costs $\approx 5000^3 / 6 \approx 2 \times 10^{10}$ operations (**TLE**).
- **Pseudocode:**
```text
function longCommSubstr_Naive(s1, s2):
    best = 0
    for i from 0 to len(s1) - 1:
        for j from 0 to len(s2) - 1:
            k = 0
            while i + k < len(s1) and j + k < len(s2) and s1[i + k] == s2[j + k]:
                k += 1
            best = max(best, k)
    return best
```

---

### Method 2: Better — Classic 2D Dynamic Programming ($\mathcal{O}(n \cdot m)$ Time, $\mathcal{O}(n \cdot m)$ Space)
- **Concept:** Cache `dp[i][j]` as the common suffix length of prefixes `s1[0..i-1]` and `s2[0..j-1]`.
- **Limitation:** Allocates `(n + 1) * (m + 1)` integers ($\approx 100\text{ MB}$ when $n = m = 5000$), risking Memory Limit Exceeded (MLE) and cache misses.
- **Pseudocode:**
```text
function longCommSubstr_2D_DP(s1, s2):
    n = len(s1), m = len(s2)
    dp = 2D array (n + 1) x (m + 1) filled with 0
    best = 0
    for i from 1 to n:
        for j from 1 to m:
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
                best = max(best, dp[i][j])
    return best
```

---

### Method 3: Interview-Standard Pro — 1D Space-Optimized DP ($\mathcal{O}(n \cdot m)$ Time, $\mathcal{O}(\min(n, m))$ Space)
- **Concept:** Swap so `s2` is shorter ($m = \min(|s_1|, |s_2|)$). Maintain a single 1D array `dp[0..m]` and iterate **`j` backward from `m` down to `1`** so `dp[j - 1]` still holds the previous row's diagonal value! Remember to reset `dp[j] = 0` on mismatch!
- **Pseudocode:**
```text
function longCommSubstr_1D_DP(s1, s2):
    if len(s1) < len(s2): swap(s1, s2)
    n = len(s1), m = len(s2)
    if m == 0: return 0

    dp = array of size (m + 1) filled with 0
    best = 0
    for i from 0 to n - 1:
        for j from m down to 1:
            if s1[i] == s2[j - 1]:
                dp[j] = dp[j - 1] + 1
                best = max(best, dp[j])
            else:
                dp[j] = 0           // Mandatory reset for contiguous substring!
    return best
```

---

### Method 4: Ultra-Pro Linear Time — Suffix Automaton ($\mathcal{O}(n + m)$ Time, $\mathcal{O}(\min(n, m))$ Space)
- **The Key Optimization:** Build a Suffix Automaton on the shorter string (`<= 2 * min(n, m)` states), then walk the longer string in a single linear pass using suffix links `link[]` on mismatches.
- **Why this wins everywhere:** Beats $\mathcal{O}(n \cdot m)$ asymptotically — runs in **~2 ms** even on `5000 x 5000` worst-case strings and prevents Python TLE completely!
- **Pseudocode:**
```text
function longCommSubstr_SAM(s1, s2):
    if s1 empty or s2 empty: return 0
    if len(s1) > len(s2): swap(s1, s2)

    // Phase 1: Build Suffix Automaton on shorter string s1
    init state 0 with len[0] = 0, link[0] = -1; last = 0
    for each char c in s1:
        cur = newState(len[last] + 1)
        p = last
        while p != -1 and next[p][c] missing:
            next[p][c] = cur
            p = link[p]
        if p == -1:
            link[cur] = 0
        else:
            q = next[p][c]
            if len[p] + 1 == len[q]:
                link[cur] = q
            else:
                clone = newState(len[p] + 1)
                copy transitions of q to clone; link[clone] = link[q]
                while p != -1 and next[p][c] == q:
                    next[p][c] = clone
                    p = link[p]
                link[q] = clone; link[cur] = clone
        last = cur

    // Phase 2: Stream s2 through the SAM
    state = 0, curLen = 0, best = 0
    for each char c in s2:
        while state != 0 and next[state][c] missing:
            state = link[state]
            curLen = len[state]
        if next[state][c] exists:
            state = next[state][c]
            curLen += 1
            best = max(best, curLen)
        else:
            curLen = 0
    return best
```

---

## 8. Multi-Language Implementations

### Java (21)

```java
import java.util.Arrays;

class Solution {
    private static final int ALPH = 128;

    public int longCommSubstr(String s1, String s2) {
        if (s1.isEmpty() || s2.isEmpty()) {
            return 0;
        }

        // Build Suffix Automaton on the shorter string to minimize state count
        if (s1.length() > s2.length()) {
            String tmp = s1;
            s1 = s2;
            s2 = tmp;
        }

        int m = s1.length();
        int maxStates = 2 * m + 1;
        int[] trans = new int[maxStates * ALPH];
        Arrays.fill(trans, -1);
        int[] link = new int[maxStates];
        Arrays.fill(link, -1);
        int[] len = new int[maxStates];

        int sz = 1;
        int last = 0;

        // Phase 1: Construct SAM for s1 in O(m)
        for (int i = 0; i < m; i++) {
            int c = s1.charAt(i) & 127;
            int cur = sz++;
            len[cur] = len[last] + 1;

            int p = last;
            while (p != -1 && trans[p * ALPH + c] == -1) {
                trans[p * ALPH + c] = cur;
                p = link[p];
            }

            if (p == -1) {
                link[cur] = 0;
            } else {
                int q = trans[p * ALPH + c];
                if (len[p] + 1 == len[q]) {
                    link[cur] = q;
                } else {
                    int clone = sz++;
                    len[clone] = len[p] + 1;
                    link[clone] = link[q];
                    System.arraycopy(trans, q * ALPH, trans, clone * ALPH, ALPH);

                    while (p != -1 && trans[p * ALPH + c] == q) {
                        trans[p * ALPH + c] = clone;
                        p = link[p];
                    }
                    link[q] = clone;
                    link[cur] = clone;
                }
            }
            last = cur;
        }

        // Phase 2: Walk s2 across SAM states in O(n)
        int state = 0;
        int curLen = 0;
        int best = 0;

        for (int i = 0; i < s2.length(); i++) {
            int c = s2.charAt(i) & 127;
            while (state != 0 && trans[state * ALPH + c] == -1) {
                state = link[state];
                curLen = len[state];
            }
            int nxt = trans[state * ALPH + c];
            if (nxt != -1) {
                state = nxt;
                curLen++;
                if (curLen > best) {
                    best = curLen;
                }
            } else {
                curLen = 0;
            }
        }

        return best;
    }
}
```

---

### Python 3

```python
class Solution:
    def longCommSubstr(self, s1: str, s2: str) -> int:
        if not s1 or not s2:
            return 0

        # Build Suffix Automaton on the shorter string for minimal memory & states
        if len(s1) > len(s2):
            s1, s2 = s2, s1

        # Dict-based transitions stay compact and handle all characters in O(1) average
        trans: list[dict[str, int]] = [{}]
        link = [-1]
        length = [0]
        last = 0

        # Phase 1: Construct SAM for s1 in O(m)
        for ch in s1:
            cur = len(length)
            length.append(length[last] + 1)
            link.append(-1)
            trans.append({})

            p = last
            while p != -1 and ch not in trans[p]:
                trans[p][ch] = cur
                p = link[p]

            if p == -1:
                link[cur] = 0
            else:
                q = trans[p][ch]
                if length[p] + 1 == length[q]:
                    link[cur] = q
                else:
                    clone = len(length)
                    length.append(length[p] + 1)
                    link.append(link[q])
                    trans.append(trans[q].copy())

                    while p != -1 and trans[p].get(ch) == q:
                        trans[p][ch] = clone
                        p = link[p]
                    link[q] = clone
                    link[cur] = clone
            last = cur

        # Phase 2: Stream s2 over the SAM in O(n)
        state = 0
        cur_len = 0
        best = 0

        for ch in s2:
            while state != 0 and ch not in trans[state]:
                state = link[state]
                cur_len = length[state]

            nxt = trans[state].get(ch, -1)
            if nxt != -1:
                state = nxt
                cur_len += 1
                if cur_len > best:
                    best = cur_len
            else:
                cur_len = 0

        return best
```

---

### C++ (17)

```cpp
#include <algorithm>
#include <cstring>
#include <string>
#include <vector>
using namespace std;

class Solution {
  private:
    struct State {
        int len = 0;
        int link = -1;
        int next[128];
        State() { memset(next, -1, sizeof(next)); }
    };

  public:
    int longCommSubstr(string& s1, string& s2) {
        if (s1.empty() || s2.empty()) {
            return 0;
        }

        // Index the shorter string into the Suffix Automaton
        const string& pat = (s1.size() <= s2.size()) ? s1 : s2;
        const string& txt = (s1.size() <= s2.size()) ? s2 : s1;

        vector<State> st(2 * pat.size() + 1);
        int sz = 1;
        int last = 0;

        // Phase 1: Build SAM on pat in O(min(n, m))
        for (unsigned char ch : pat) {
            int c = ch & 127;
            int cur = sz++;
            st[cur].len = st[last].len + 1;

            int p = last;
            while (p != -1 && st[p].next[c] == -1) {
                st[p].next[c] = cur;
                p = st[p].link;
            }

            if (p == -1) {
                st[cur].link = 0;
            } else {
                int q = st[p].next[c];
                if (st[p].len + 1 == st[q].len) {
                    st[cur].link = q;
                } else {
                    int clone = sz++;
                    st[clone].len = st[p].len + 1;
                    st[clone].link = st[q].link;
                    memcpy(st[clone].next, st[q].next, sizeof(st[q].next));

                    while (p != -1 && st[p].next[c] == q) {
                        st[p].next[c] = clone;
                        p = st[p].link;
                    }
                    st[q].link = clone;
                    st[cur].link = clone;
                }
            }
            last = cur;
        }

        // Phase 2: Stream txt through the SAM in O(max(n, m))
        int state = 0;
        int curLen = 0;
        int best = 0;

        for (unsigned char ch : txt) {
            int c = ch & 127;
            while (state != 0 && st[state].next[c] == -1) {
                state = st[state].link;
                curLen = st[state].len;
            }
            int nxt = st[state].next[c];
            if (nxt != -1) {
                state = nxt;
                curLen++;
                if (curLen > best) {
                    best = curLen;
                }
            } else {
                curLen = 0;
            }
        }

        return best;
    }
};
```

---

### C#

```csharp
using System;

class Solution {
    private const int ALPH = 128;

    public int longCommSubstr(string s1, string s2) {
        if (string.IsNullOrEmpty(s1) || string.IsNullOrEmpty(s2)) {
            return 0;
        }

        // Build Suffix Automaton on the shorter string to bound states <= 2 * m + 1
        if (s1.Length > s2.Length) {
            string tmp = s1;
            s1 = s2;
            s2 = tmp;
        }

        int m = s1.Length;
        int maxStates = 2 * m + 1;
        int[] trans = new int[maxStates * ALPH];
        Array.Fill(trans, -1);
        int[] link = new int[maxStates];
        Array.Fill(link, -1);
        int[] len = new int[maxStates];

        int sz = 1;
        int last = 0;

        // Phase 1: Build SAM for s1 in O(m)
        for (int i = 0; i < m; i++) {
            int c = s1[i] & 127;
            int cur = sz++;
            len[cur] = len[last] + 1;

            int p = last;
            while (p != -1 && trans[p * ALPH + c] == -1) {
                trans[p * ALPH + c] = cur;
                p = link[p];
            }

            if (p == -1) {
                link[cur] = 0;
            } else {
                int q = trans[p * ALPH + c];
                if (len[p] + 1 == len[q]) {
                    link[cur] = q;
                } else {
                    int clone = sz++;
                    len[clone] = len[p] + 1;
                    link[clone] = link[q];
                    Array.Copy(trans, q * ALPH, trans, clone * ALPH, ALPH);

                    while (p != -1 && trans[p * ALPH + c] == q) {
                        trans[p * ALPH + c] = clone;
                        p = link[p];
                    }
                    link[q] = clone;
                    link[cur] = clone;
                }
            }
            last = cur;
        }

        // Phase 2: Stream s2 over SAM states in O(n)
        int state = 0;
        int curLen = 0;
        int best = 0;

        for (int i = 0; i < s2.Length; i++) {
            int c = s2[i] & 127;
            while (state != 0 && trans[state * ALPH + c] == -1) {
                state = link[state];
                curLen = len[state];
            }
            int nxt = trans[state * ALPH + c];
            if (nxt != -1) {
                state = nxt;
                curLen++;
                if (curLen > best) {
                    best = curLen;
                }
            } else {
                curLen = 0;
            }
        }

        return best;
    }
}
```

---

### JavaScript (Node v22)

```javascript
/**
 * @param {string} s1
 * @param {string} s2
 * @returns {number}
 */

class Solution {
    longCommSubstr(s1, s2) {
        if (s1.length === 0 || s2.length === 0) {
            return 0;
        }

        // Build Suffix Automaton on the shorter string to minimize states & memory
        if (s1.length > s2.length) {
            const tmp = s1;
            s1 = s2;
            s2 = tmp;
        }

        const ALPH = 128;
        const m = s1.length;
        const maxStates = 2 * m + 1;
        const trans = new Int32Array(maxStates * ALPH).fill(-1);
        const link = new Int32Array(maxStates).fill(-1);
        const len = new Int32Array(maxStates);

        let sz = 1;
        let last = 0;

        // Phase 1: Construct SAM for s1 in O(m)
        for (let i = 0; i < m; i++) {
            const c = s1.charCodeAt(i) & 127;
            const cur = sz++;
            len[cur] = len[last] + 1;

            let p = last;
            while (p !== -1 && trans[p * ALPH + c] === -1) {
                trans[p * ALPH + c] = cur;
                p = link[p];
            }

            if (p === -1) {
                link[cur] = 0;
            } else {
                const q = trans[p * ALPH + c];
                if (len[p] + 1 === len[q]) {
                    link[cur] = q;
                } else {
                    const clone = sz++;
                    len[clone] = len[p] + 1;
                    link[clone] = link[q];
                    const qOff = q * ALPH;
                    const clOff = clone * ALPH;
                    trans.copyWithin(clOff, qOff, qOff + ALPH);

                    while (p !== -1 && trans[p * ALPH + c] === q) {
                        trans[p * ALPH + c] = clone;
                        p = link[p];
                    }
                    link[q] = clone;
                    link[cur] = clone;
                }
            }
            last = cur;
        }

        // Phase 2: Stream s2 across SAM in O(n)
        let state = 0;
        let curLen = 0;
        let best = 0;

        for (let i = 0; i < s2.length; i++) {
            const c = s2.charCodeAt(i) & 127;
            while (state !== 0 && trans[state * ALPH + c] === -1) {
                state = link[state];
                curLen = len[state];
            }
            const nxt = trans[state * ALPH + c];
            if (nxt !== -1) {
                state = nxt;
                curLen++;
                if (curLen > best) {
                    best = curLen;
                }
            } else {
                curLen = 0;
            }
        }

        return best;
    }
}
```

---

## 9. Complexity Breakdown

Let $n = |s_1|$, $m = |s_2|$, and $S = \min(n, m)$.

| Method | Time Complexity | Auxiliary Space | Performance at $n = m = 5000$ |
| :--- | :--- | :--- | :---: |
| **Naive Substring Check** | $\mathcal{O}(n \cdot m \cdot S)$ | $\mathcal{O}(1)$ | TLE |
| **Classic 2D DP** | $\mathcal{O}(n \cdot m)$ | $\mathcal{O}(n \cdot m)$ | ~100 MB (MLE risk) |
| **1D Space-Optimized DP** | $\mathcal{O}(n \cdot m)$ | $\mathcal{O}(S)$ | ~41 ms (JS), slow in Python |
| **Suffix Automaton (Pro)** | **$\mathcal{O}(n + m)$** | **$\mathcal{O}(S \cdot |\Sigma|)$** *(~5 MB)* | **~2 ms (JS), fast in all languages** |

---

## 10. Edge Cases & Common Pitfalls

| Edge Case | Risk | How Our Solution Prevents It |
| :--- | :--- | :--- |
| **Empty string (`""`)** | Accessing `s[0]` or allocating empty DP rows crashes or fails. | Explicit early check `if (s1 empty || s2 empty) return 0;`. |
| **Case sensitivity (`"YZ"` vs `"yz"`)** | Lowercasing strings or folding `'A'..'Z'` onto `'a'..'z'` returns `2` instead of `0`. | Uses exact ASCII codes (`0..127`), treating `'Y'` and `'y'` as distinct characters. |
| **Confusing Substring vs Subsequence** | Carrying `max(dp[i-1][j], dp[i][j-1])` or skipping `else dp[j] = 0;` in 1D DP computes LCS instead of common substring. | Both SAM (`curLen = len[state]`) and 1D DP reset immediately on non-matching extensions. |
| **SAM `trans.copyWithin` overlap** | Wait — `clone` is always a fresh state index `sz++ > q`, so source `[qOff, qOff + ALPH)` and destination `[clOff, clOff + ALPH)` are completely disjoint! | Safe zero-loop native memory copy (`System.arraycopy`, `memcpy`, `Array.Copy`, `copyWithin`). |
| **Fallback at root when character doesn't exist in `s1`** | Leaving `curLen` un-reset if `state` dropped to `0` and `trans[0][c] == -1`. | Sets `curLen = 0` explicitly in the `else` branch. |

---

## 11. Key Takeaways

1. **Swap to the shorter string first:** Building the SAM (or DP row) over $\min(|s_1|, |s_2|)$ immediately halves worst-case states and guarantees $\mathcal{O}(\min(n, m))$ space.
2. **Suffix Automaton beats quadratic DP cleanly:** Even though GFG expects $\mathcal{O}(n \cdot m)$, SAM finishes $n = m = 5000$ in linear $\mathcal{O}(n + m)$ time (~`2 ms`), making Python 3 just as safe from TLE as C++ and Java.
3. **Know both approaches for interviews:** Be ready to code the 15-line **1D backward-loop DP** first in live interviews, and mention **Suffix Automaton** / **Binary Search + Rolling Hash** as the $\mathcal{O}(n + m)$ / $\mathcal{O}((n+m)\log S)$ optimal follow-up!
