---
tags:
  - Python
  - cheat-sheet
  - basics
---
# 🐍 Python Cheat Sheet

## 📌 1. Basics

```python
# Print
print("Hello, World!")

# Variables
x = 10          # int
y = 3.14        # float
name = "Ali"    # string
is_active = True  # bool

# Multiple assignment
a, b, c = 1, 2, 3

# Type check
print(type(x))  # <class 'int'>
```

---

## 📌 2. Data Types

```python
# Numbers
int, float, complex

# Strings
s = "Python"
print(s[0])     # P
print(s[-1])    # n
print(s[0:3])   # Pyt
print(s.upper())  # PYTHON
print(s.replace("Py", "My"))

# Lists (mutable)
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")
fruits.remove("banana")
print(fruits[1])   # banana

# Tuples (immutable)
coords = (10, 20)

# Sets (unique, unordered)
nums = {1, 2, 3, 2}
print(nums)  # {1, 2, 3}

# Dictionaries
person = {"name": "Ali", "age": 25}
print(person["name"])
person["city"] = "Algiers"
```

---

## 📌 3. Operators

```python
# Arithmetic: + - * / // % **
# Comparison: == != > < >= <=
# Logical: and, or, not
# Membership: in, not in
# Identity: is, is not
```

---

## 📌 4. Control Flow

```python
# If/elif/else
if x > 5:
    print("Big")
elif x == 5:
    print("Equal")
else:
    print("Small")

# For loop
for i in range(5):  # 0,1,2,3,4
    print(i)

# While loop
n = 3
while n > 0:
    print(n)
    n -= 1

# List comprehension
squares = [i**2 for i in range(5)]  # [0,1,4,9,16]
```

---

## 📌 5. Functions

```python
def greet(name="World"):
    return f"Hello, {name}!"

print(greet("Ali"))  # Hello, Ali
print(greet())       # Hello, World

# Lambda
add = lambda a, b: a + b
print(add(2, 3))
```

---

## 📌 6. Exceptions

```python
try:
    x = 1 / 0
except ZeroDivisionError as e:
    print("Error:", e)
finally:
    print("Done")
```

---

## 📌 7. File Handling

```python
# Write
with open("file.txt", "w") as f:
    f.write("Hello\n")

# Read
with open("file.txt", "r") as f:
    data = f.read()
    print(data)
```

---

## 📌 8. Modules & Packages

```python
import math
print(math.sqrt(16))

from datetime import datetime
print(datetime.now())

# Install package (CLI)
# pip install requests
```

---

## 📌 9. Classes & OOP

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def greet(self):
        return f"Hi, I'm {self.name}!"

p = Person("Ali", 25)
print(p.greet())
```

---

## 📌 10. Iterators & Generators

```python
# Iterator
nums = [1, 2, 3]
it = iter(nums)
print(next(it))

# Generator
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)
```

---

## 📌 11. Useful Built-ins

```python
len([1,2,3])          # 3
max([1,2,3])          # 3
min([1,2,3])          # 1
sum([1,2,3])          # 6
sorted([3,1,2])       # [1,2,3]
list(range(5))        # [0,1,2,3,4]
zip([1,2], ['a','b']) # [(1,'a'),(2,'b')]
```

---

## 📌 12. Virtual Environments

```bash
# Create
python -m venv env
# Activate (Linux/Mac)
source env/bin/activate
# Deactivate
deactivate
```

---

## 📌 13. Popular Libraries

- **NumPy** → arrays, math
    
- **Pandas** → dataframes
    
- **Matplotlib** → plots
    
- **Requests** → HTTP API calls
    
- **SQLAlchemy** → database ORM
    
- **Django / Flask / FastAPI** → web frameworks
    

---

