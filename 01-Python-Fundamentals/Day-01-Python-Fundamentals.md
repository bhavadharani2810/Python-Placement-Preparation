# Python Placement Preparation
## Day 01 – Python Fundamentals

**Goal:** Build strong Python fundamentals for coding interviews and software engineering placements.

---

## 1. Python Lists

A list is used to store multiple values in a single variable.

### Syntax

```python
arr = [10, 20, 30, 40]
```

### Accessing Elements

```python
arr = [10, 20, 30, 40]

print(arr[0])  # 10
print(arr[2])  # 30
```

### Important List Operations

| Operation | Description |
|---|---|
| `append()` | Adds an element |
| `remove()` | Removes an element |
| `len()` | Returns the length |
| `arr[0]` | Accesses an element |

Example:

```python
arr = [10, 20, 30]

arr.append(40)
arr.remove(20)

print(arr)
print(len(arr))
```

Output:
```text
[10, 30, 40]
3
```

---

## 2. List Traversal

Traversal means visiting every element in a list.

### Method 1: Using Index

```python
arr = [10, 20, 30, 40]

for i in range(len(arr)):
    print(arr[i])
```

### Method 2: Direct Traversal

```python
arr = [10, 20, 30, 40]

for num in arr:
    print(num)
```

Both methods are useful in coding problems.

---

## 3. Finding the Largest Element

**Problem:** Find the largest number in an array.

Input:
```python
arr = [4, 8, 2, 15, 6]
```

Code:

```python
arr = [4, 8, 2, 15, 6]

largest = arr[0]

for num in arr:
    if num > largest:
        largest = num

print(largest)
```

Output:
```text
15
```

### Logic

1. Assume the first element is the largest.
2. Visit every element.
3. Compare the current element with the largest.
4. If the current element is bigger, update largest.
5. Print the final answer.

---

## 4. Python Strings

A string is a collection of characters.

Example:

```python
s = "google"
```

### String Indexing

| Character | g | o | o | g | l | e |
|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 |

Example:

```python
s = "google"

print(s[0])   # g
print(s[2])   # o
print(s[-1])  # e
```

### Important String Operations

```python
s = "programming"

print(s.upper())
print(s.lower())
print(s[0:4])
print(s[::-1])
print(len(s))
```

Output:
```text
PROGRAMMING
programming
prog
gnimmargorp
11
```

| Operation | Description |
|---|---|
| `upper()` | Converts to uppercase |
| `lower()` | Converts to lowercase |
| `len()` | Returns string length |
| `s[0]` | Accesses a character |
| `s[0:4]` | Extracts a substring |
| `s[::-1]` | Reverses a string |

---

## 5. Character Frequency Counting

Frequency means how many times a character appears in a string.

Example:

```python
s = "bhava"

ac = 0
bc = 0
hc = 0
vc = 0

for ch in s:
    if ch == "a":
        ac = ac + 1
    elif ch == "b":
        bc = bc + 1
    elif ch == "h":
        hc = hc + 1
    elif ch == "v":
        vc = vc + 1

print(ac)
print(bc)
print(vc)
print(hc)
```

Output:
```text
2
1
1
1
```

### Logic

- Initialize counters to zero.
- Visit every character.
- Check which character it is.
- Increase the corresponding counter.
- Print the frequencies.

---

## 6. Introduction to Dictionaries

A dictionary stores data in key-value pairs.

### Syntax

```python
student = {
    "name": "Bhava",
    "age": 20
}
```

Accessing values:

```python
print(student["name"])
print(student["age"])
```

Output:
```text
Bhava
20
```

### Important Dictionary Operations

| Operation | Description |
|---|---|
| `dict[key]` | Accesses a value |
| `key in dict` | Checks whether a key exists |
| `dict[key] = value` | Adds or updates a value |
| `keys()` | Returns dictionary keys |
| `values()` | Returns dictionary values |

---

## 7. Character Frequency Using Dictionary

A dictionary makes frequency counting easier because we don't need separate variables for every character.

Example:

```python
s = "bhava"

freq = {}

for ch in s:
    if ch in freq:
        freq[ch] = freq[ch] + 1
    else:
        freq[ch] = 1

print(freq)
```

Output:
```text
{'b': 1, 'h': 1, 'a': 2, 'v': 1}
```

### Understanding the Logic

- `freq = {}` creates an empty dictionary.
- `for ch in s` visits every character.
- `if ch in freq` checks whether the character already exists.
- If it exists, increase its count by one.
- Otherwise, create the character with count 1.

---

## 8. Important Concepts Learned

| Concept | Purpose |
|---|---|
| Lists | Store multiple values |
| Loops | Repeat operations |
| Strings | Store characters |
| Indexing | Access individual elements |
| Conditions | Make decisions |
| Dictionaries | Store key-value pairs |
| Frequency Counting | Count occurrences |

---

## Day 01 – Revision Checklist

- [x] Python Lists
- [x] List Traversal
- [x] Finding the Largest Element
- [x] String Indexing
- [x] String Operations
- [x] Character Frequency
- [x] Dictionary Introduction
- [x] Frequency Counting Using Dictionary

---

## Day 02 – Upcoming Topics

1. Dictionaries in depth
2. HashMap concepts
3. Frequency-counting problems
4. Two Sum problem
5. Two beginner coding challenges

**Today's takeaway:**

Lists store multiple values, strings store characters, and dictionaries store key-value pairs.

Consistency and problem-solving are the keys to becoming a strong programmer.
