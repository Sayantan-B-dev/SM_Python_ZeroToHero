# 157-Advanced Python Objects Test - Solutions

# 📝 Advanced Data Structure Problems for Interviews (Python)

---

## 1️⃣ **Arrays / Lists**

### Patterns

* Sliding window
* Two pointers (start-end, slow-fast)
* Prefix sums / cumulative sums
* In-place modification

### Example Problems

1. **Maximum sum subarray of size k**

```python
def max_sum_subarray(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i-k]
        max_sum = max(max_sum, window_sum)
    return max_sum
```

2. **Two Sum (sorted array, two pointers)**

```python
def two_sum_sorted(arr, target):
    i, j = 0, len(arr)-1
    while i < j:
        s = arr[i] + arr[j]
        if s == target: return (i,j)
        elif s < target: i += 1
        else: j -= 1
    return None
```

3. **Rotate array by k positions (in-place)**

```python
def rotate(arr, k):
    k %= len(arr)
    arr[:] = arr[-k:] + arr[:-k]
```

---

## 2️⃣ **Strings**

### Patterns

* Sliding window for substring
* Hashing / frequency counting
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
```

---

## 3️⃣ **Stacks**

### Patterns

* Parentheses matching
* Next greater / smaller element
* Monotonic stack for histogram

**Next Greater Element**

```python
def next_greater(arr):
    res = [-1]*len(arr)
    stack = []
    for i, val in enumerate(arr):
        while stack and arr[stack[-1]] < val:
            res[stack.pop()] = val
        stack.append(i)
    return res
```

---

## 4️⃣ **Queues / Deques**

### Patterns

* Sliding window maximum/minimum
* BFS (level-order traversal)
* Circular queue

**Sliding Window Maximum**

```python
from collections import deque
def sliding_window_max(nums, k):
    dq, res = deque(), []
    for i, n in enumerate(nums):
        while dq and nums[dq[-1]] < n: dq.pop()
        dq.append(i)
        if dq[0] == i-k: dq.popleft()
        if i >= k-1: res.append(nums[dq[0]])
    return res
```

---

## 5️⃣ **Sets**

### Patterns

* Deduplication
* Intersection / union / difference
* Longest consecutive sequence

**Longest Consecutive Sequence**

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
```

---

## 6️⃣ **Dictionaries / Hash Maps**

### Patterns

* Frequency counting
* Index mapping
* Sliding window + hashmap
* Grouping elements

**Group Anagrams**

```python
from collections import defaultdict
def group_anagrams(words):
    d = defaultdict(list)
    for word in words:
        d[tuple(sorted(word))].append(word)
    return list(d.values())
```

---

## 7️⃣ **Heaps / Priority Queues**

### Patterns

* Top K elements
* Median from data stream

**Top K Frequent Elements**

```python
from collections import Counter
import heapq
def top_k_frequent(nums, k):
    count = Counter(nums)
    return heapq.nlargest(k, count.keys(), key=count.get)
```

---

## 8️⃣ **Linked Lists**

### Patterns

* Fast & slow pointers
* Reverse / merge lists
* Cycle detection

**Detect Cycle (Floyd’s Tortoise & Hare)**

```python
class Node:
    def __init__(self, val): self.val = val; self.next = None

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast: return True
    return False
```

---

## 9️⃣ **Trees**

### Patterns

* DFS / BFS
* Recursive tree problems
* Diameter / LCA / balanced tree check

**Diameter of Binary Tree**

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = self.right = None

def diameter(root):
    ans = 0
    def dfs(node):
        nonlocal ans
        if not node: return 0
        left = dfs(node.left)
        right = dfs(node.right)
        ans = max(ans, left+right)
        return 1+max(left,right)
    dfs(root)
    return ans
```

---

## 🔟 **Graphs**

### Patterns

* BFS / DFS
* Cycle detection
* Connected components
* Shortest path

**Count Connected Components**

```python
def count_components(n, edges):
    parent = list(range(n))
    def find(x):
        if parent[x] != x: parent[x] = find(parent[x])
        return parent[x]
    for u,v in edges: parent[find(u)] = find(v)
    return len({find(x) for x in range(n)})
```

---

# ✅ Key Takeaways

1. **Patterns > DS knowledge**: sliding window, two pointers, hash map, monotonic stacks.
2. **Combine DS**: heap+hashmap, set+array, stack+string.
3. **Optimize**: Always consider O(n²) → O(n) improvements.
4. **Practice**: Arrays, strings, stacks, heaps, trees, graphs, linked lists.

---