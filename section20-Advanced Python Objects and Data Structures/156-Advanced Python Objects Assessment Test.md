# 156-Advanced Python Objects Assessment Test

# 📝 Advanced DS Tricky Problems with Python

---

## 1️⃣ **Arrays / Lists**

### Patterns

* Sliding window
* Two pointers (start-end, slow-fast)
* Prefix sum / cumulative sum
* In-place modifications

### Python Examples

**Maximum sum subarray of size k**

```python
def max_sum_subarray(arr, k):
    max_sum = 0
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i-k]
        max_sum = max(max_sum, window_sum)
    return max_sum

print(max_sum_subarray([1,2,3,4,5], 2))  # 9
```

**Two pointers – Two Sum (sorted)**

```python
def two_sum_sorted(arr, target):
    i, j = 0, len(arr)-1
    while i < j:
        s = arr[i] + arr[j]
        if s == target:
            return (i,j)
        elif s < target:
            i += 1
        else:
            j -= 1
    return None

print(two_sum_sorted([1,2,3,4,6], 6))  # (1,2)
```

---

## 2️⃣ **Strings**

### Patterns

* Sliding window
* Hash map / frequency count
* Two pointers for palindromes

**Longest substring without repeating characters**

```python
def longest_unique_substring(s):
    char_index = {}
    start = max_len = 0
    for i, c in enumerate(s):
        if c in char_index and char_index[c] >= start:
            start = char_index[c]+1
        char_index[c] = i
        max_len = max(max_len, i-start+1)
    return max_len

print(longest_unique_substring("abcabcbb"))  # 3
```

---

## 3️⃣ **Stacks**

### Patterns

* Next greater / smaller element
* Parentheses validation
* Histogram / monotonic stack

**Next greater element**

```python
def next_greater(arr):
    res = [-1]*len(arr)
    stack = []
    for i, val in enumerate(arr):
        while stack and arr[stack[-1]] < val:
            res[stack.pop()] = val
        stack.append(i)
    return res

print(next_greater([4,5,2,10]))  # [5,10,10,-1]
```

---

## 4️⃣ **Queues / Deques**

### Patterns

* Sliding window max/min
* BFS level-order traversal
* Circular queue

**Sliding window maximum**

```python
from collections import deque
def sliding_window_max(nums, k):
    dq = deque()
    res = []
    for i, n in enumerate(nums):
        while dq and nums[dq[-1]] < n:
            dq.pop()
        dq.append(i)
        if dq[0] == i-k:
            dq.popleft()
        if i >= k-1:
            res.append(nums[dq[0]])
    return res

print(sliding_window_max([1,3,-1,-3,5,3,6,7], 3))  # [3,3,5,5,6,7]
```

---

## 5️⃣ **Sets**

### Patterns

* Deduplication
* Intersection / union / difference
* Consecutive sequences

**Longest consecutive sequence**

```python
def longest_consecutive(nums):
    num_set = set(nums)
    max_len = 0
    for num in num_set:
        if num-1 not in num_set:
            length = 1
            while num+length in num_set:
                length += 1
            max_len = max(max_len, length)
    return max_len

print(longest_consecutive([100,4,200,1,3,2]))  # 4
```

---

## 6️⃣ **Dictionaries / Hash Maps**

### Patterns

* Frequency count
* Index mapping
* Sliding window + hashmap

**Group anagrams**

```python
from collections import defaultdict
def group_anagrams(words):
    d = defaultdict(list)
    for word in words:
        key = tuple(sorted(word))
        d[key].append(word)
    return list(d.values())

print(group_anagrams(["eat","tea","tan","ate","nat","bat"]))
# [['eat','tea','ate'], ['tan','nat'], ['bat']]
```

---

## 7️⃣ **Heaps / Priority Queues**

### Patterns

* Top K elements
* Median from data stream

**Top K frequent elements**

```python
from collections import Counter
import heapq
def top_k_frequent(nums, k):
    count = Counter(nums)
    return heapq.nlargest(k, count.keys(), key=count.get)

print(top_k_frequent([1,1,1,2,2,3], 2))  # [1,2]
```

---

## 8️⃣ **Linked Lists**

### Patterns

* Fast & slow pointers
* Reverse / merge lists
* Cycle detection

**Detect cycle (Floyd’s Tortoise and Hare)**

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

---

## 9️⃣ **Trees**

### Patterns

* DFS / BFS
* Recursive tree problems
* Diameter / LCA / balanced checks

**Diameter of a binary tree**

```python
class TreeNode:
    def __init__(self,val):
        self.val = val
        self.left = self.right = None

def diameter(root):
    ans = 0
    def dfs(node):
        nonlocal ans
        if not node:
            return 0
        left = dfs(node.left)
        right = dfs(node.right)
        ans = max(ans, left+right)
        return 1+max(left,right)
    dfs(root)
    return ans
```

---

## 10️⃣ **Graphs**

### Patterns

* BFS / DFS
* Cycle detection
* Connected components

**Number of connected components**

```python
def count_components(n, edges):
    parent = list(range(n))
    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]
    for u,v in edges:
        parent[find(u)] = find(v)
    return len({find(x) for x in range(n)})

print(count_components(5, [[0,1],[1,2],[3,4]]))  # 2
```

---

# ✅ Key Takeaways

* **Patterns > DS knowledge**: sliding window, two pointers, hash map, monotonic stacks.
* **Combine DS for efficiency**: heap + hashmap, set + array, stack + string.
* **Always optimize time & space**: O(n²) → O(n) where possible.

---