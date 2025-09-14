# 059-Function Practice - Solutions Level Two

## 1. Travelling Salesman Problem (TSP) with Bitmask DP

**Problem:** Find the shortest Hamiltonian cycle visiting all cities once.

```python
def tsp_dp(dist):
    n = len(dist)
    dp = [[float("inf")] * (1<<n) for _ in range(n)]
    dp[0][1] = 0  

    for mask in range(1<<n):
        for u in range(n):
            if not (mask & (1<<u)): 
                continue
            for v in range(n):
                if mask & (1<<v): 
                    continue
                dp[v][mask | (1<<v)] = min(
                    dp[v][mask | (1<<v)],
                    dp[u][mask] + dist[u][v]
                )

    return min(dp[i][(1<<n)-1] + dist[i][0] for i in range(n))

dist = [[0,29,20,21],[29,0,15,17],[20,15,0,28],[21,17,28,0]]
print(tsp_dp(dist))  # 73
```

---

## 2. Regular Expression Matching (Recursion + Memoization)

**Problem:** Implement regex matching with `.` and `*`.

```python
def regex_match(s, p, memo=None):
    if memo is None: memo = {}
    if (s,p) in memo: return memo[(s,p)]
    if not p: return not s
    first_match = bool(s) and p[0] in {s[0], '.'}
    if len(p) >= 2 and p[1] == '*':
        memo[(s,p)] = (regex_match(s, p[2:], memo) or
                       (first_match and regex_match(s[1:], p, memo)))
    else:
        memo[(s,p)] = first_match and regex_match(s[1:], p[1:], memo)
    return memo[(s,p)]

print(regex_match("aab", "c*a*b"))  # True
print(regex_match("mississippi", "mis*is*p*."))  # False
```

---

## 3. Max Flow (Ford-Fulkerson Algorithm)

**Problem:** Network flow optimization using DFS.

```python
def ford_fulkerson(graph, s, t):
    n = len(graph)
    parent = [-1]*n

    def dfs(u, visited):
        visited[u] = True
        for v, cap in enumerate(graph[u]):
            if not visited[v] and cap > 0:
                parent[v] = u
                if v == t or dfs(v, visited):
                    return True
        return False

    max_flow = 0
    while dfs(s, [False]*n):
        path_flow = float("inf")
        v = t
        while v != s:
            u = parent[v]
            path_flow = min(path_flow, graph[u][v])
            v = u
        v = t
        while v != s:
            u = parent[v]
            graph[u][v] -= path_flow
            graph[v][u] += path_flow
            v = u
        max_flow += path_flow
    return max_flow

g = [[0,16,13,0,0,0],[0,0,10,12,0,0],[0,4,0,0,14,0],[0,0,9,0,0,20],[0,0,0,7,0,4],[0,0,0,0,0,0]]
print(ford_fulkerson(g,0,5))  # 23
```

---

## 4. Alien Dictionary (Topological Sort)

**Problem:** Given a sorted dictionary of alien language, derive letter order.

```python
from collections import defaultdict, deque

def alien_order(words):
    graph = defaultdict(set)
    indegree = {c:0 for w in words for c in w}
    for w1, w2 in zip(words, words[1:]):
        for c1, c2 in zip(w1, w2):
            if c1 != c2:
                if c2 not in graph[c1]:
                    graph[c1].add(c2)
                    indegree[c2] += 1
                break
    queue = deque([c for c in indegree if indegree[c]==0])
    res = []
    while queue:
        c = queue.popleft()
        res.append(c)
        for nei in graph[c]:
            indegree[nei] -= 1
            if indegree[nei]==0:
                queue.append(nei)
    return "".join(res) if len(res)==len(indegree) else ""

print(alien_order(["wrt","wrf","er","ett","rftt"]))  # "wertf"
```

---

## 5. Serialize & Deserialize Binary Tree

**Problem:** Encode and decode a binary tree.

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val;self.left=left;self.right=right

def serialize(root):
    if not root: return "None,"
    return str(root.val)+","+serialize(root.left)+serialize(root.right)

def deserialize(data):
    vals = iter(data.split(","))
    def build():
        v = next(vals)
        if v=="None": return None
        node = Node(int(v))
        node.left = build()
        node.right = build()
        return node
    return build()

root = Node(1, Node(2), Node(3, Node(4), Node(5)))
s = serialize(root)
tree = deserialize(s)
print(s)  # "1,2,None,None,3,4,None,None,5,None,None,"
```

---

## 6. Median of Two Sorted Arrays (Binary Search)

**Problem:** Find median of two sorted arrays in O(log(min(n,m))).

```python
def median_sorted_arrays(nums1, nums2):
    A,B = nums1, nums2
    if len(A)>len(B): A,B = B,A
    m,n=len(A),len(B)
    half=(m+n)//2
    l,r=0,m
    while l<=r:
        i=(l+r)//2
        j=half-i
        Aleft=A[i-1] if i>0 else float("-inf")
        Aright=A[i] if i<m else float("inf")
        Bleft=B[j-1] if j>0 else float("-inf")
        Bright=B[j] if j<n else float("inf")
        if Aleft<=Bright and Bleft<=Aright:
            if (m+n)%2: return min(Aright,Bright)
            return (max(Aleft,Bleft)+min(Aright,Bright))/2
        elif Aleft>Bright: r=i-1
        else: l=i+1

print(median_sorted_arrays([1,3],[2]))     # 2
print(median_sorted_arrays([1,2],[3,4]))  # 2.5
```

---

## 7. Palindrome Partitioning (Backtracking + Memoization)

**Problem:** Partition string into all palindromic substrings.

```python
def partition(s):
    res, part = [], []
    def is_pal(sub): return sub==sub[::-1]
    def backtrack(i):
        if i==len(s): res.append(part[:]); return
        for j in range(i+1,len(s)+1):
            if is_pal(s[i:j]):
                part.append(s[i:j])
                backtrack(j)
                part.pop()
    backtrack(0)
    return res

print(partition("aab"))  
# [["a","a","b"],["aa","b"]]
```

---

## 8. Maximum Path Sum in Binary Tree

**Problem:** Find the maximum path sum between any two nodes.

```python
class TreeNode:
    def __init__(self, val=0,left=None,right=None):
        self.val=val;self.left=left;self.right=right

def max_path_sum(root):
    res=[float("-inf")]
    def dfs(node):
        if not node: return 0
        left=max(dfs(node.left),0)
        right=max(dfs(node.right),0)
        res[0]=max(res[0], node.val+left+right)
        return node.val+max(left,right)
    dfs(root)
    return res[0]

root = TreeNode(-10,TreeNode(9),TreeNode(20,TreeNode(15),TreeNode(7)))
print(max_path_sum(root))  # 42
```

---

## 9. Subset Sum with Memoization

**Problem:** Decide if subset with sum exists.

```python
def subset_sum(nums, target, i=0, memo=None):
    if memo is None: memo={}
    if target==0: return True
    if i>=len(nums) or target<0: return False
    if (i,target) in memo: return memo[(i,target)]
    take=subset_sum(nums,target-nums[i],i+1,memo)
    skip=subset_sum(nums,target,i+1,memo)
    memo[(i,target)]=take or skip
    return memo[(i,target)]

print(subset_sum([3,34,4,12,5,2],9))  # True
```

---

## 10. Concurrency Problem – Producer Consumer (Functions + Queue)

**Problem:** Handle producer-consumer with threading.

```python
import threading, queue, time, random

q=queue.Queue()

def producer():
    for i in range(5):
        item=random.randint(1,100)
        q.put(item)
        print(f"Produced {item}")
        time.sleep(1)

def consumer():
    for i in range(5):
        item=q.get()
        print(f"Consumed {item}")
        q.task_done()

t1=threading.Thread(target=producer)
t2=threading.Thread(target=consumer)
t1.start(); t2.start()
t1.join(); t2.join()
```

---

# Summary (59th Concept)

Challenging interview problems test **deep algorithmic understanding and function design**:

* **Graph & DP**: TSP, Max Flow, Alien Dictionary.
* **String Processing**: Regex engine, Palindrome partitioning.
* **Tree Problems**: Serialization, Max Path Sum.
* **Advanced Algorithms**: Median of two arrays (binary search), subset sum, palindrome partitioning.
* **System Design Level**: LRU cache (previous level), Producer-Consumer concurrency.

These represent **real-world challenges** where functions are not just helpers but **the backbone of complex systems**.

---