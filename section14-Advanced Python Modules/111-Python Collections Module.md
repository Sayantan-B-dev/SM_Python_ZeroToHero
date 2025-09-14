# 111-Python Collections Module

## **1. `Counter`**

* **Subclass of dictionary** designed to **count hashable objects**.
* **Keys:** elements
* **Values:** counts of elements

### **Basic Example**

```python
from collections import Counter

data = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple']
count = Counter(data)
print(count)  # Counter({'apple': 3, 'banana': 2, 'orange': 1})
```

### **Counting Words from a Line**

```python
line = "Python is great and Python is fun"
words = line.split()  # Split by space
word_count = Counter(words)
print(word_count)
# Counter({'Python': 2, 'is': 2, 'great': 1, 'and': 1, 'fun': 1})
```

### **Common Operations**

```python
c = Counter('aabbbccde')
print(c.most_common(2))  # [('b', 3), ('a', 2)]
print(list(c.elements())) # ['a', 'a', 'b', 'b', 'b', 'c', 'c', 'd', 'e']
```

---

## **2. `defaultdict`**

* A **dictionary subclass** that returns a **default value for missing keys**.
* Avoids **KeyError**.
* You can provide **default type or function** using a lambda.

### **Example with lambda**

```python
from collections import defaultdict

d = defaultdict(lambda: "Not Found")
d['a'] = 10
print(d['a'])  # 10
print(d['b'])  # Not Found
```

### **Example Counting Without `Counter`**

```python
text = "hello world hello python"
word_counts = defaultdict(int)
for word in text.split():
    word_counts[word] += 1
print(word_counts)  # defaultdict(<class 'int'>, {'hello': 2, 'world': 1, 'python': 1})
```

---

## **3. `namedtuple`**

* **Tuple subclass with named fields**.
* Provides **readable attribute access** instead of numeric indices.

### **Example**

```python
from collections import namedtuple

# Define a Point type
Point = namedtuple('Point', ['x', 'y'])
p1 = Point(10, 20)
print(p1.x, p1.y)  # 10 20
```

### **Another Example: Employee Record**

```python
Employee = namedtuple('Employee', ['name', 'id', 'department'])
e = Employee('Alice', 101, 'HR')
print(e.name, e.id, e.department)
```

* Benefits:

  * **Immutable**
  * **Memory efficient**
  * **Readable code**

---

## **4. Quick Summary Table**

| Class       | Purpose                        | Example Use                             |
| ----------- | ------------------------------ | --------------------------------------- |
| Counter     | Count hashable objects         | Counting words, letters                 |
| defaultdict | Dictionary with default values | Counting, avoiding KeyError             |
| namedtuple  | Tuple with named fields        | Structured records like Point, Employee |

---