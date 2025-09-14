# 058-Function Practice - Solutions Level One

## 1. Nth Ugly Number (DP + Functions)

**Problem:** Ugly numbers are numbers whose only prime factors are 2, 3, or 5. Find the nth ugly number.

```python
def nth_ugly_number(n):
    ugly = [1]
    i2 = i3 = i5 = 0
    while len(ugly) < n:
        next_val = min(ugly[i2]*2, ugly[i3]*3, ugly[i5]*5)
        ugly.append(next_val)
        if next_val == ugly[i2]*2: i2 += 1
        if next_val == ugly[i3]*3: i3 += 1
        if next_val == ugly[i5]*5: i5 += 1
    return ugly[-1]

print(nth_ugly_number(10))  # 12
```

---

## 2. Word Break Problem (Backtracking + Memoization)

**Problem:** Given a dictionary, check if a string can be segmented into words.

```python
def word_break(s, word_dict, memo=None):
    if memo is None: memo = {}
    if s in memo: return memo[s]
    if s in word_dict:
        memo[s] = True
        return True
    for i in range(1, len(s)):
        prefix, suffix = s[:i], s[i:]
        if prefix in word_dict and word_break(suffix, word_dict, memo):
            memo[s] = True
            return True
    memo[s] = False
    return False

print(word_break("leetcode", {"leet", "code"}))  # True
print(word_break("applepenapple", {"apple", "pen"}))  # True
```

---

## 3. N-Queens Problem (Backtracking)

**Problem:** Place N queens on an N×N chessboard so that no two queens attack each other.

```python
def solve_n_queens(n):
    solutions = []
    
    def backtrack(board, row):
        if row == n:
            solutions.append(["".join(r) for r in board])
            return
        for col in range(n):
            if all(board[r][col] != 'Q' and
                   board[row][c] != 'Q' and
                   board[r][c] != 'Q'
                   for r in range(row) for c in range(n)
                   if abs(row-r) == abs(col-c) or c==col):
                board[row][col] = 'Q'
                backtrack(board, row+1)
                board[row][col] = '.'
    
    board = [['.']*n for _ in range(n)]
    backtrack(board, 0)
    return solutions

print(len(solve_n_queens(4)))  # 2 solutions
```

---

## 4. Generate All Subsets (Power Set)

**Problem:** Return all possible subsets of a list.

```python
def subsets(nums):
    result = [[]]
    for num in nums:
        result += [curr+[num] for curr in result]
    return result

print(subsets([1,2,3]))
# [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
```

---

## 5. LRU Cache (Decorator + Function Design)

**Problem:** Implement a function-level cache that evicts the least recently used.

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.cache = OrderedDict()
        self.capacity = capacity

    def get(self, key):
        if key not in self.cache: return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key, value):
        if key in self.cache: self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)

cache = LRUCache(2)
cache.put(1,1); cache.put(2,2)
print(cache.get(1)) # 1
cache.put(3,3)      # evicts key 2
print(cache.get(2)) # -1
```

---

## 6. Longest Increasing Subsequence (DP)

**Problem:** Find length of longest strictly increasing subsequence.

```python
def lis(nums):
    dp = [1]*len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j]+1)
    return max(dp)

print(lis([10,9,2,5,3,7,101,18]))  # 4
```

---

## 7. Sudoku Solver (Backtracking)

**Problem:** Fill a 9×9 Sudoku puzzle.

```python
def solve_sudoku(board):
    def is_valid(r, c, n):
        for i in range(9):
            if board[r][i] == n or board[i][c] == n:
                return False
        br, bc = (r//3)*3, (c//3)*3
        for i in range(3):
            for j in range(3):
                if board[br+i][bc+j] == n:
                    return False
        return True
    
    def backtrack():
        for r in range(9):
            for c in range(9):
                if board[r][c] == '.':
                    for n in "123456789":
                        if is_valid(r,c,n):
                            board[r][c] = n
                            if backtrack(): return True
                            board[r][c] = '.'
                    return False
        return True
    
    backtrack()
    return board
```

---

## 8. Word Ladder Problem (BFS + Function Logic)

**Problem:** Shortest transformation from `beginWord` to `endWord` by changing one letter at a time.

```python
from collections import deque

def ladder_length(beginWord, endWord, wordList):
    word_set = set(wordList)
    if endWord not in word_set: return 0
    queue = deque([(beginWord, 1)])
    
    while queue:
        word, steps = queue.popleft()
        if word == endWord:
            return steps
        for i in range(len(word)):
            for ch in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + ch + word[i+1:]
                if new_word in word_set:
                    word_set.remove(new_word)
                    queue.append((new_word, steps+1))
    return 0

print(ladder_length("hit","cog",["hot","dot","dog","lot","log","cog"]))  # 5
```

---

## 9. Knapsack Problem (DP)

**Problem:** 0/1 knapsack using recursion + memoization.

```python
def knapsack(weights, values, capacity, n):
    if n == 0 or capacity == 0:
        return 0
    if weights[n-1] > capacity:
        return knapsack(weights, values, capacity, n-1)
    return max(values[n-1] + knapsack(weights, values, capacity-weights[n-1], n-1),
               knapsack(weights, values, capacity, n-1))

print(knapsack([10,20,30],[60,100,120],50,3))  # 220
```

---

## 10. Generate All Valid Parentheses (Backtracking)

**Problem:** For n=3, generate all valid parenthesis combinations.

```python
def generate_parentheses(n):
    result = []
    def backtrack(s="", left=0, right=0):
        if len(s) == 2*n:
            result.append(s)
            return
        if left < n:
            backtrack(s+"(", left+1, right)
        if right < left:
            backtrack(s+")", left, right+1)
    backtrack()
    return result

print(generate_parentheses(3))
# ['((()))', '(()())', '(())()', '()(())', '()()()']
```

---

## Summary (58th Concept)

Level 3 interview problems involve:

* **Dynamic Programming** (Ugly numbers, LIS, knapsack).
* **Backtracking** (N-Queens, Sudoku, parentheses generation).
* **Graph & BFS** (Word Ladder).
* **Recursion with memoization** (Word Break).
* **System design flavored logic** (LRU Cache).

These require **strong function design, recursion control, and data structure knowledge**.

---