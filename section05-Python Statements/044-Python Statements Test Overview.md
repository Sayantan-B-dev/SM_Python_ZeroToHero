# 044-Python Statements Test Overview

### 1. Words starting with `'s'`

```python
st = 'Print only the words that start with s in this sentence'

for word in st.split():
    if word.lower().startswith('s'):
        print(word)
```

---

### 2. Even numbers from 0 to 10

```python
for i in range(0, 11, 2):
    print(i)
```

---

### 3. Numbers divisible by 3 (1–50) using List Comprehension

```python
div_by_3 = [n for n in range(1, 51) if n % 3 == 0]
print(div_by_3)
```

---

### 4. Print `"even!"` for words with even length

```python
st = 'Print every word in this sentence that has an even number of letters'

for word in st.split():
    if len(word) % 2 == 0:
        print(f"{word} --> even!")
```

---

### 5. FizzBuzz (1–100)

```python
for i in range(1, 101):
    if i % 15 == 0:
        print("FizzBuzz")
    elif i % 3 == 0:
        print("Fizz")
    elif i % 5 == 0:
        print("Buzz")
    else:
        print(i)
```

---

### 6. First letters of every word (List Comprehension)

```python
st = 'Create a list of the first letters of every word in this string'

first_letters = [word[0] for word in st.split()]
print(first_letters)
```

---