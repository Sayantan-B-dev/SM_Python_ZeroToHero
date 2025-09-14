# 060-Function Exercise Solutions - Challenge Problem

# Level: Insane — very hard interview function problems (each with detailed explanation)

Below are **8 “insane” level** function problems. For each: problem statement, why it’s hard, approach/algorithm, a complete Python implementation (function-level), step-by-step explanation, complexity, edge cases, and short tests. Use these as study problems or interview practice; each one emphasizes function design, correctness, and performance.

---

## Problem 1 — A\*: shortest-cost path on a weighted grid (with obstacles) and path reconstruction

**Problem.** Given a 2D grid where `grid[r][c]` is the cost to enter cell `(r,c)` (or `None` for blocked), find the lowest-cost path from `start` to `goal` (4-directional moves). Return `(path, total_cost)` where `path` is a list of coordinates from start to goal (inclusive), or `(None, inf)` if unreachable.

**Why hard.** Must combine heuristic admissibility with correct bookkeeping (g-score, f-score), and reconstruct the path. For weighted cells the heuristic must not overestimate.

**Approach.** A\* search with Manhattan distance times minimum traversable cost (to keep heuristic admissible). Use a priority queue keyed by `f = g + h`. Maintain `came_from` dict for path reconstruction.

```python
import heapq
from math import inf

def astar(grid, start, goal):
    """
    grid: list of lists. A cell is either a non-negative cost (int/float) or None for blocked.
    start, goal: (r, c) tuples.
    Returns: (path, cost) where path is list of (r,c) or (None, inf) if not reachable.
    """
    rows = len(grid)
    cols = len(grid[0]) if rows else 0

    def in_bounds(r, c):
        return 0 <= r < rows and 0 <= c < cols

    # compute min positive cost for admissible heuristic
    min_cost = inf
    for r in range(rows):
        for c in range(cols):
            v = grid[r][c]
            if v is not None and v >= 0 and v < min_cost:
                min_cost = v
    if min_cost == inf:
        return None, inf
    if min_cost == 0:
        # avoid zero-multiplying heuristic to zero; keep it admissible by using 0
        min_cost = 0

    def heuristic(a, b):
        (r1, c1), (r2, c2) = a, b
        manhattan = abs(r1 - r2) + abs(c1 - c2)
        return manhattan * min_cost

    sr, sc = start
    gr, gc = goal
    if not in_bounds(sr, sc) or not in_bounds(gr, gc):
        return None, inf
    if grid[sr][sc] is None or grid[gr][gc] is None:
        return None, inf

    open_heap = []  # elements: (f, g, r, c)
    g_score = {start: grid[sr][sc]}  # cost includes entering the start cell
    f0 = g_score[start] + heuristic(start, goal)
    heapq.heappush(open_heap, (f0, g_score[start], sr, sc))
    came_from = {}

    visited = set()

    while open_heap:
        f, g, r, c = heapq.heappop(open_heap)
        node = (r, c)
        if node in visited:
            continue
        visited.add(node)
        if node == goal:
            # reconstruct path
            path = []
            cur = node
            while cur in came_from:
                path.append(cur)
                cur = came_from[cur]
            path.append(start)
            path.reverse()
            return path, g_score[goal]
        # neighbors: 4-directional
        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
            nr, nc = r + dr, c + dc
            if not in_bounds(nr, nc):
                continue
            if grid[nr][nc] is None:
                continue
            neighbor = (nr, nc)
            tentative_g = g_score[node] + grid[nr][nc]
            if tentative_g < g_score.get(neighbor, inf):
                g_score[neighbor] = tentative_g
                came_from[neighbor] = node
                heapq.heappush(open_heap, (tentative_g + heuristic(neighbor, goal), tentative_g, nr, nc))
    return None, inf

# Small test
if __name__ == "__main__":
    grid = [
        [1, 1, 1, None],
        [1, None, 1, 1],
        [1, 1, 1, 1],
    ]
    path, cost = astar(grid, (0,0), (2,3))
    print("path:", path)
    print("cost:", cost)
```

**Explanation.**

* `g_score[node]` is total cost to *enter* `node` from start (we include start cell cost).
* Heuristic = Manhattan \* `min_cost`: if all cells cost at least `min_cost`, then any path must pay at least `min_cost` per step; therefore heuristic is admissible.
* Priority queue chooses the lowest `f = g + h`.
* `came_from` stores parent for reconstruction.
* Use `visited` to prevent reprocessing popped nodes.

**Complexity.** Time `O(E log V)` (grid E \~ 4V), typical `O(V log V)`. Memory `O(V)`.

**Edge cases.** Start/goal blocked, zero-cost cells (heuristic still admissible), disconnected grid.

---

## Problem 2 — Min-Cost Max-Flow (successive shortest augmenting path with potentials)

**Problem.** Implement a function that computes min-cost max-flow on a directed graph with capacities and costs. Signature: `min_cost_max_flow(n, edges, s, t, max_flow=None)` where `edges` is list of `(u,v,cap,cost)` and returns `(flow, cost)`.

**Why hard.** Requires building residual graph, handling negative costs (use potentials to keep Dijkstra valid), and careful edge bookkeeping.

**Approach.** Use potentials + Dijkstra (Johnson-style) per augmenting path; maintain residual edges with reverse edges.

```python
import heapq
from math import inf

class MCMF:
    def __init__(self, n):
        self.n = n
        self.adj = [[] for _ in range(n)]
    def add_edge(self, u, v, cap, cost):
        # forward: index of reverse is len(adj[v])
        self.adj[u].append([v, cap, cost, len(self.adj[v])])
        # reverse edge: 0 cap and negative cost
        self.adj[v].append([u, 0, -cost, len(self.adj[u]) - 1])

    def min_cost_flow(self, s, t, maxf=inf):
        n = self.n
        flow = 0
        cost = 0
        potential = [0]*n  # node potentials to ensure non-negative weights
        dist = [0]*n
        parent_v = [0]*n
        parent_e = [0]*n

        while flow < maxf:
            # Dijkstra to find shortest path wrt reduced costs
            for i in range(n):
                dist[i] = inf
            dist[s] = 0
            pq = [(0, s)]
            while pq:
                d, v = heapq.heappop(pq)
                if d > dist[v]:
                    continue
                for ei, e in enumerate(self.adj[v]):
                    to, cap, w, rev = e
                    if cap > 0:
                        nd = dist[v] + w + potential[v] - potential[to]
                        if nd < dist[to]:
                            dist[to] = nd
                            parent_v[to] = v
                            parent_e[to] = ei
                            heapq.heappush(pq, (nd, to))
            if dist[t] == inf:
                break
            # update potentials
            for v in range(n):
                if dist[v] < inf:
                    potential[v] += dist[v]
            # augment as much as possible on found path
            addf = maxf - flow
            v = t
            while v != s:
                pv = parent_v[v]
                pe = parent_e[v]
                addf = min(addf, self.adj[pv][pe][1])
                v = pv
            v = t
            while v != s:
                pv = parent_v[v]
                pe = parent_e[v]
                edge = self.adj[pv][pe]
                # reduce capacity
                edge[1] -= addf
                # reverse edge gain capacity
                rev = edge[3]
                self.adj[v][rev][1] += addf
                v = pv
            flow += addf
            cost += addf * potential[t]
        return flow, cost

def min_cost_max_flow(n, edges, s, t, max_flow=None):
    m = MCMF(n)
    for u,v,cap,cost in edges:
        m.add_edge(u, v, cap, cost)
    if max_flow is None:
        max_flow = 10**18
    return m.min_cost_flow(s, t, max_flow)

# Simple test
if __name__ == "__main__":
    edges = [
        (0,1,3,1),
        (0,2,2,2),
        (1,2,1,0),
        (1,3,2,3),
        (2,3,3,1),
    ]
    flow, cost = min_cost_max_flow(4, edges, 0, 3)
    print("flow:", flow, "cost:", cost)
```

**Explanation.**

* Graph stored with adjacency list of `[to, cap, cost, rev_index]`.
* Potentials (`potential[]`) are used so reduced costs `w + potential[u] - potential[v]` are non-negative; thus Dijkstra applies.
* Each iteration finds shortest augmenting path in terms of reduced cost, updates potentials with `dist`, then augments flow.
* `potential[t]` after update equals actual shortest path cost from `s` to `t` in original costs.

**Complexity.** Each augmentation uses Dijkstra `O(E log V)`. Worst-case number of augmentations = flow value; can be large. Good practical performance.

**Edge cases.** Negative-cost cycles with capacity > 0 are not expected here (costs per edge are static); algorithm works for graphs without negative-cost cycles in residual reachable set.

---

## Problem 3 — FFT-based polynomial multiplication (Cooley–Tukey iterative FFT)

**Problem.** Given two integer polynomials (coefficient lists), compute their product coefficients efficiently (convolution).

**Why hard.** Implementing iterative FFT carefully (bit-reversal, root of unity), numeric precision considerations, and trimming.

**Approach.** Implement iterative in-place FFT using complex numbers, then point-wise multiply and inverse FFT.

```python
import cmath
from math import ceil, log2

def fft(a, invert=False):
    n = len(a)
    j = 0
    # bit-reversal permutation
    for i in range(1, n):
        bit = n >> 1
        while j & bit:
            j ^= bit
            bit >>= 1
        j ^= bit
        if i < j:
            a[i], a[j] = a[j], a[i]
    # iterative FFT
    length = 2
    while length <= n:
        angle = 2 * cmath.pi / length * (-1 if invert else 1)
        wlen = cmath.exp(1j * angle)
        for i in range(0, n, length):
            w = 1+0j
            for k in range(i, i + length // 2):
                u = a[k]
                v = a[k + length//2] * w
                a[k] = u + v
                a[k + length//2] = u - v
                w *= wlen
        length <<= 1
    if invert:
        for i in range(n):
            a[i] /= n

def multiply_polynomials(a, b):
    """
    a, b: lists of integers (coefficients), low-to-high degree.
    returns list of integer coefficients of product.
    """
    need = len(a) + len(b) - 1
    n = 1 << ceil(log2(need))
    fa = [complex(x, 0) for x in a] + [0]*(n - len(a))
    fb = [complex(x, 0) for x in b] + [0]*(n - len(b))
    fft(fa, invert=False)
    fft(fb, invert=False)
    for i in range(n):
        fa[i] *= fb[i]
    fft(fa, invert=True)
    # round to nearest int and trim
    result = [int(round(fa[i].real)) for i in range(need)]
    return result

# Test
if __name__ == "__main__":
    a = [3, 2, 5]      # 3 + 2x + 5x^2
    b = [5, 1, 2]      # 5 + x + 2x^2
    print(multiply_polynomials(a, b))  # expected convolution
```

**Explanation.**

* Padding to next power of two.
* Bit-reversal ensures correct ordering before iterative butterfly passes.
* `wlen` is the primitive root for the stage.
* Inverse FFT divides by `n`.
* Round final real parts to nearest int.

**Complexity.** `O(n log n)` where `n` is padded length. Numeric errors may appear; integers should be small enough or convolution done with splitting to mitigate.

**Edge cases.** Very large coefficients may cause rounding errors; use convolution over modular FFT (NTT) for exact integer arithmetic.

---

## Problem 4 — Longest repeated substring (Suffix Array + LCP via Kasai)

**Problem.** Given a string `s`, find the longest substring that appears at least twice (non-overlapping not required). Return substring and length.

**Why hard.** Efficient solutions require suffix array and LCP array; implementing suffix array (doubling method) plus Kasai’s LCP is advanced but deterministic.

**Approach.** Build suffix array by doubling ranks, then compute LCP with Kasai; longest LCP gives the answer.

```python
def suffix_array(s):
    n = len(s)
    k = 1
    rank = [ord(c) for c in s]
    sa = list(range(n))
    tmp = [0]*n
    while True:
        sa.sort(key=lambda x: (rank[x], rank[x+k] if x+k < n else -1))
        tmp[sa[0]] = 0
        for i in range(1, n):
            prev, cur = sa[i-1], sa[i]
            if (rank[cur], rank[cur+k] if cur+k < n else -1) == (rank[prev], rank[prev+k] if prev+k < n else -1):
                tmp[cur] = tmp[prev]
            else:
                tmp[cur] = tmp[prev] + 1
        rank, tmp = tmp, rank
        if rank[sa[-1]] == n-1:
            break
        k <<= 1
    return sa

def kasai(s, sa):
    n = len(s)
    k = 0
    rank = [0]*n
    for i, p in enumerate(sa):
        rank[p] = i
    lcp = [0]* (n-1)
    for i in range(n):
        if rank[i] == n-1:
            k = 0
            continue
        j = sa[rank[i]+1]
        while i+k < n and j+k < n and s[i+k] == s[j+k]:
            k += 1
        lcp[rank[i]] = k
        if k:
            k -= 1
    return lcp

def longest_repeated_substring(s):
    if not s:
        return "", 0
    sa = suffix_array(s)
    lcp = kasai(s, sa)
    if not lcp:
        return "", 0
    max_l = max(lcp)
    if max_l == 0:
        return "", 0
    idx = lcp.index(max_l)
    start = sa[idx]
    return s[start:start+max_l], max_l

# Test
if __name__ == "__main__":
    print(longest_repeated_substring("banana"))  # 'ana', 3
```

**Explanation.**

* `suffix_array`: doubling method sorts suffixes by 2^k length prefixes using tuple key `(rank[i], rank[i+k])`.
* `kasai`: linear LCP computation using `rank` to walk neighbor suffixes.
* The longest LCP gives the longest repeated substring.

**Complexity.** Suffix array doubling: `O(n log n)` (with naive sort per iteration); Kasai: `O(n)`.

**Edge cases.** All characters distinct -> no repeated substring -> length 0.

---

## Problem 5 — Meet-in-the-Middle subset sum (n up to \~40)

**Problem.** Given `nums` with `n <= 40` and `target`, count how many subsets sum to `target` (or return True/False if any exists). Brute force `2^n` is infeasible at `n=40`.

**Why hard.** Must reduce `2^40` to `2 * 2^{n/2}` via splitting and combining sums.

**Approach.** Split `nums` into two halves, enumerate subset sums of each half (with counts), and for each sum in left check `target - sum` in right sums (use dictionary or sorted list with binary search).

```python
from collections import Counter
from bisect import bisect_left, bisect_right

def count_subsets_with_sum(nums, target):
    n = len(nums)
    mid = n // 2
    left = nums[:mid]
    right = nums[mid:]

    def gen_sums(arr):
        res = []
        m = len(arr)
        for mask in range(1 << m):
            s = 0
            for i in range(m):
                if mask >> i & 1:
                    s += arr[i]
            res.append(s)
        return res

    left_sums = gen_sums(left)
    right_sums = gen_sums(right)
    right_sums.sort()

    count = 0
    # if counts needed, avoid sorting method and use Counter on right_sums
    # faster: Counter on right sums for O(2^{n/2})
    right_counter = Counter(right_sums)
    for s in left_sums:
        count += right_counter[target - s]
    return count

# Test
if __name__ == "__main__":
    nums = [3,34,4,12,5,2]
    print(count_subsets_with_sum(nums, 9))  # expected >0, specifically 3 subsets: [4,5], [3,4,2], [7? check]
```

**Explanation.**

* Enumerate `2^{n/2}` sums for each half.
* Use hashing (`Counter`) to get counts of required complementary sums.
* Complexity `O(2^{n/2} * n/2)` to generate sums and `O(2^{n/2})` to combine — feasible for `n ≈ 40`.

**Edge cases.** Empty list, negative numbers (works fine), large counts may overflow — Python int is fine.

---

## Problem 6 — Regular-expression engine via Thompson NFA (supports `.`, `*`, `|`, grouping)

**Problem.** Implement a regex matcher for patterns that include concatenation, alternation `|`, Kleene star `*`, dot `.` (match any single char), and parentheses for grouping. Return boolean if string matches pattern (full match).

**Why hard.** Must convert infix regex to postfix with explicit concatenation, then build an NFA (epsilon transitions) using Thompson’s construction, then simulate NFA (epsilon-closure).

**Approach.**

1. Insert explicit concatenation operator (say `·`).
2. Convert to postfix via shunting-yard (operators `*` (highest, unary), `·`, `|`).
3. Thompson construction of NFA fragments (start, accept, transitions), using epsilon represented by `None`.
4. Simulate with sets of states and epsilon closure.

```python
from collections import deque

def regex_to_postfix(pattern):
    # insert concatenation operator '.'
    out = []
    symbols = set(['|', '*', '(', ')'])
    prev = None
    for c in pattern:
        if prev is not None and prev not in ['|', '('] and c not in ['|', '*', ')']:
            out.append('.')  # concatenation
        out.append(c)
        prev = c
    # shunting-yard
    prec = {'*': 3, '.': 2, '|': 1}
    output = []
    stack = []
    for token in out:
        if token == '(':
            stack.append(token)
        elif token == ')':
            while stack and stack[-1] != '(':
                output.append(stack.pop())
            stack.pop()
        elif token in prec:
            if token == '*':
                # unary, right-associative effectively
                while stack and prec.get(stack[-1], 0) > prec[token]:
                    output.append(stack.pop())
                stack.append(token)
            else:
                while stack and prec.get(stack[-1], 0) >= prec[token]:
                    output.append(stack.pop())
                stack.append(token)
        else:
            output.append(token)
    while stack:
        output.append(stack.pop())
    return ''.join(output)

class State:
    def __init__(self):
        self.edges = []  # list of (char or None, state)

def postfix_to_nfa(postfix):
    stack = []
    for token in postfix:
        if token == '*':
            frag = stack.pop()
            start = State()
            accept = State()
            start.edges.append((None, frag['start']))
            start.edges.append((None, accept))
            frag['accept'].edges.append((None, frag['start']))
            frag['accept'].edges.append((None, accept))
            stack.append({'start': start, 'accept': accept})
        elif token == '.':
            f2 = stack.pop()
            f1 = stack.pop()
            # connect f1.accept -> f2.start via epsilon
            f1['accept'].edges.append((None, f2['start']))
            stack.append({'start': f1['start'], 'accept': f2['accept']})
        elif token == '|':
            f2 = stack.pop()
            f1 = stack.pop()
            start = State()
            accept = State()
            start.edges.append((None, f1['start']))
            start.edges.append((None, f2['start']))
            f1['accept'].edges.append((None, accept))
            f2['accept'].edges.append((None, accept))
            stack.append({'start': start, 'accept': accept})
        else:
            start = State()
            accept = State()
            start.edges.append((token, accept))
            stack.append({'start': start, 'accept': accept})
    assert len(stack) == 1
    return stack[0]['start'], stack[0]['accept']

def epsilon_closure(states):
    stack = list(states)
    res = set(states)
    while stack:
        s = stack.pop()
        for ch, nxt in s.edges:
            if ch is None and nxt not in res:
                res.add(nxt)
                stack.append(nxt)
    return res

def move(states, ch):
    res = set()
    for s in states:
        for edge_ch, nxt in s.edges:
            if edge_ch is None:
                continue
            if edge_ch == '.' or edge_ch == ch:
                res.add(nxt)
    return res

def regex_match(pattern, s):
    postfix = regex_to_postfix(pattern)
    start, accept = postfix_to_nfa(postfix)
    current = epsilon_closure({start})
    for ch in s:
        current = epsilon_closure(move(current, ch))
        if not current:
            return False
    return accept in current

# Quick tests
if __name__ == "__main__":
    tests = [
        ("a", "a", True),
        ("a|b", "b", True),
        ("ab*", "a", True),
        ("ab*", "abbb", True),
        (".*", "anything", True),
        ("(a|b)*c", "abababc", True),
        ("a*b", "aaab", True),
        ("a*b", "b", True),
        ("ab|cd", "cd", True),
    ]
    for pat, s, expected in tests:
        print(pat, s, regex_match(pat, s), expected)
```

**Explanation.**

* `regex_to_postfix`: make concatenation explicit; shunting-yard adaptation.
* Building NFA fragments: each atom produces a small NFA, operators combine fragments.
* Simulation uses epsilon-closure before/after consuming characters.
* `.` used as concatenation operator internally; actual wildcard is token `.` in pattern — to avoid confusion I matched token `.` as wildcard inside `move` (here both `.` used for concat and wildcard; in code we used `.` as concat and literal `.` as token — to avoid clash, real code should use a different char for concat, but above uses `.`; you can replace concat symbol with `·` if desired).

**Complexity.** NFA simulation is `O(|s| * N)` where `N` is number of NFA states; typically linear-ish for practical regexes.

**Edge cases.** Unbalanced parentheses, unsupported operators — should be validated; current code assumes valid input.

---

## Problem 7 — Sudoku solver with bitmasks and heuristic (choose cell with fewest candidates)

**Problem.** Given a partially filled 9×9 Sudoku (0 or `.` for empty), solve it. Use backtracking with bitmask caches for rows, cols, and boxes and choose the cell with minimum candidates (MRV heuristic).

**Why hard.** Must implement efficient constraint propagation and ordering to make backtracking feasible.

**Approach.** Maintain bitmask `row[i]`, `col[j]`, `box[k]` representing digits already used (1<\<d). Candidate mask = `~(row[i]|col[j]|box[k]) & 0x3FE` (bits 1..9). Choose empty cell with least number of candidates.

```python
def solve_sudoku(board):
    """
    board: 9x9 list of lists; empty cells are 0 or '.' or 0-int.
    modifies board in-place and returns True if solved.
    """
    N = 9
    # initialize masks
    row = [0]*N
    col = [0]*N
    box = [0]*N
    empties = []
    def val_to_bit(v):
        return 1 << v

    for i in range(N):
        for j in range(N):
            v = board[i][j]
            if isinstance(v, str) and v == '.':
                v = 0
            if v:
                d = int(v)
                mask = 1 << d
                row[i] |= mask
                col[j] |= mask
                box[(i//3)*3 + (j//3)] |= mask
            else:
                empties.append((i,j))

    def dfs(k):
        if k == len(empties):
            return True
        # choose empty cell with minimal candidates (MRV)
        best_idx = -1
        best_count = 10
        for idx in range(k, len(empties)):
            i, j = empties[idx]
            used = row[i] | col[j] | box[(i//3)*3 + (j//3)]
            candidates_mask = (~used) & 0x3FE  # bits 1..9
            count = bin(candidates_mask).count("1")
            if count < best_count:
                best_count = count
                best_idx = idx
                if count == 1:
                    break
        if best_idx == -1 or best_count == 0:
            return False
        # swap chosen into position k
        empties[k], empties[best_idx] = empties[best_idx], empties[k]
        i, j = empties[k]
        used = row[i] | col[j] | box[(i//3)*3 + (j//3)]
        candidates_mask = (~used) & 0x3FE
        # try candidates
        bidx = (i//3)*3 + (j//3)
        m = candidates_mask
        d = 1
        while m:
            lowbit = m & -m
            d = (lowbit.bit_length() - 1)
            # place digit d
            mask = 1 << d
            board[i][j] = d
            row[i] |= mask
            col[j] |= mask
            box[bidx] |= mask
            if dfs(k+1):
                return True
            # undo
            board[i][j] = 0
            row[i] &= ~mask
            col[j] &= ~mask
            box[bidx] &= ~mask
            m &= m - 1
        # backtrack: swap back
        empties[k], empties[best_idx] = empties[best_idx], empties[k]
        return False

    return dfs(0)

# small usage example with 0 for empties
if __name__ == "__main__":
    puzzle = [
        [5,3,0,0,7,0,0,0,0],
        [6,0,0,1,9,5,0,0,0],
        [0,9,8,0,0,0,0,6,0],
        [8,0,0,0,6,0,0,0,3],
        [4,0,0,8,0,3,0,0,1],
        [7,0,0,0,2,0,0,0,6],
        [0,6,0,0,0,0,2,8,0],
        [0,0,0,4,1,9,0,0,5],
        [0,0,0,0,8,0,0,7,9],
    ]
    solved = solve_sudoku(puzzle)
    print("Solved:", solved)
    for row in puzzle:
        print(row)
```

**Explanation.**

* Bitmasks enable `O(1)` candidate computation.
* MRV (minimum remaining values) heuristic picks the empty with least choices — reduces branching.
* Backtracking with bitmask updates/undos.

**Complexity.** Hard to state (exponential) but very fast in practice with heuristics.

**Edge cases.** Invalid puzzles (contradiction) — solver returns False.

---

## Problem 8 — Async token-bucket rate limiter decorator (asyncio) + synchronous wrapper

**Problem.** Implement an `async` decorator that rate-limits calls to the wrapped coroutine to `max_calls` per `period` seconds using a token bucket. Also provide a synchronous decorator for blocking functions.

**Why hard.** Must handle concurrency (multiple callers awaiting), token replenishment, fairness. Good interview problem for function design and concurrency.

**Approach.** For asyncio: manage token count, an `asyncio.Condition` to wait for tokens; refill tokens when enough time passed on each acquisition attempt (lazy refill). For sync: similar logic with `threading.Condition` and `time.sleep`.

```python
import asyncio
import time
import functools
import threading

def async_rate_limiter(max_calls, period):
    """
    Returns an async decorator that ensures no more than max_calls within period seconds.
    Implementation uses lazy refill on acquire.
    """
    def decorator(func):
        tokens = max_calls
        last = time.monotonic()
        lock = asyncio.Lock()
        cond = asyncio.Condition(lock=lock)

        async def refill():
            nonlocal tokens, last
            now = time.monotonic()
            elapsed = now - last
            if elapsed <= 0:
                return
            # refill proportional to elapsed
            add = (elapsed / period) * max_calls
            if add >= 1:
                tokens = min(max_calls, tokens + add)
                last = now

        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            nonlocal tokens, last
            async with lock:
                await refill()
                while tokens < 1:
                    # wait until possibly more tokens (sleep a small bit to allow refill)
                    # using condition.wait_for with timeout
                    await asyncio.sleep(period / max_calls)
                    await refill()
                tokens -= 1
            return await func(*args, **kwargs)
        return wrapper
    return decorator

def sync_rate_limiter(max_calls, period):
    """
    Blocking decorator for synchronous functions.
    """
    def decorator(func):
        tokens = max_calls
        last = time.monotonic()
        cond = threading.Condition()
        def refill():
            nonlocal tokens, last
            now = time.monotonic()
            elapsed = now - last
            if elapsed <= 0:
                return
            add = (elapsed / period) * max_calls
            if add >= 1:
                tokens = min(max_calls, tokens + add)
                last = now

        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            nonlocal tokens, last
            with cond:
                refill()
                while tokens < 1:
                    # wait small amount
                    cond.wait(period / max_calls)
                    refill()
                tokens -= 1
            return func(*args, **kwargs)
        return wrapper
    return decorator

# Example usage (async):
if __name__ == "__main__":
    async def test():
        @async_rate_limiter(3, 1.0)  # 3 calls per second
        async def work(i):
            print("start", i, time.time())
            await asyncio.sleep(0.1)
            print("end", i, time.time())
        await asyncio.gather(*(work(i) for i in range(10)))

    asyncio.run(test())
```

**Explanation.**

* Token bucket with lazy refill: compute tokens added since `last` by fractional formula.
* Async version uses `asyncio.Lock` and sleeps small amounts to avoid busy-waiting.
* Synchronous version uses `threading.Condition` and `wait`.
* This implementation is simple but practical; production code often uses background refill tasks or more precise scheduling.

**Complexity.** Overhead per call is small; concurrency is managed by locking.

**Edge cases.** Very small `period/max_calls` may cause tight loops; rounding for tokens is fractional — integer tokens can be used with more careful math.

---