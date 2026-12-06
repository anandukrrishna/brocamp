---
title: Data Structures & Collections
tags:
  - python
  - data-structures
  - study-notes
---

# Python – Data Structures & Collections

> **Big idea:** Collections store multiple values. Choose one based on how you need to access, change, and organize the data.

## Collection Types at a Glance

| Collection | Example | Ordered? | Mutable? | Duplicates? | Access |
|---|---|---:|---:|---:|---|
| **List** | `[10, 20, 20]` | Yes | Yes | Yes | Index |
| **Tuple** | `(10, 20, 20)` | Yes | No | Yes | Index |
| **Dictionary** | `{"id": 10}` | Yes* | Yes | Keys: No | Key |
| **Set** | `{10, 20}` | No guaranteed order | Yes | No | Membership |

\* Dictionaries preserve insertion order in Python 3.7+.

### Which one should I use?

| Need | Choose |
|---|---|
| A changeable sequence of items | `list` |
| A fixed sequence of items | `tuple` |
| A value looked up using a meaningful key | `dict` |
| Unique values or set comparisons | `set` |

### Important terms

- **Ordered:** Keeps a defined order.
- **Mutable:** Can be changed after creation.
- **Immutable:** Cannot be changed after creation.
- **Indexing:** Accessing an item by its position.
- **Hashable:** Can be used as a dictionary key or set element.

---

## Lists

A **list** is an ordered, mutable collection that allows duplicates and mixed data types.

```python
students = ["Anu", "Rahul", "Anu"]
mixed = [10, "Python", 3.5, True]
empty = []
nested = [[1, 2], [3, 4]]
```

### Access and update

```python
students = ["Anu", "Rahul", "Arun"]

students[0] = "Anandu"  # Update
print(students[0])      # Anandu
print(students[-1])     # Arun
```

- Positive indexes start at `0`.
- Negative indexes start at `-1` for the last item.
- An invalid index raises `IndexError`.

### Add items

| Method | What it does |
|---|---|
| `append(x)` | Adds `x` as one item at the end |
| `insert(i, x)` | Adds `x` at position `i` |
| `extend(items)` | Adds each item from another iterable |

```python
numbers = [10, 20]

numbers.append([30, 40])  # [10, 20, [30, 40]]
numbers = [10, 20]
numbers.extend([30, 40])  # [10, 20, 30, 40]
numbers.insert(1, 15)     # [10, 15, 20, 30, 40]
```

**Remember:** `append()` adds one object; `extend()` adds the object's elements.

### Remove items

| Method / statement | What it does | If item is missing |
|---|---|---|
| `remove(value)` | Removes first matching value | `ValueError` |
| `pop()` | Removes and returns last item | `IndexError` if empty |
| `pop(index)` | Removes and returns item at index | `IndexError` if invalid |
| `del items[index]` | Deletes item or slice | `IndexError` for invalid index |
| `clear()` | Removes everything | — |

```python
numbers = [10, 20, 30, 40]

numbers.remove(20)  # [10, 30, 40]
last = numbers.pop()  # last = 40
del numbers[0]      # [30]
numbers.clear()     # []
```

### Useful list methods

| Method | Purpose |
|---|---|
| `index(x)` | First position of `x`; raises `ValueError` if missing |
| `count(x)` | Number of occurrences |
| `sort()` | Sorts the same list; returns `None` |
| `reverse()` | Reverses the same list |
| `copy()` | Creates a shallow copy |

```python
numbers = [30, 10, 20, 10]

numbers.count(10)  # 2
numbers.index(20)  # 2
numbers.sort()     # numbers becomes [10, 10, 20, 30]
numbers.reverse()  # numbers becomes [30, 20, 10, 10]
```

### Iterating through a list

```python
for student in students:
    print(student)

for index, student in enumerate(students):
    print(index, student)
```

`enumerate()` gives both the index and the item.

### List copying: reference vs copy

```python
a = [10, 20]
b = a
b.append(30)

print(a)  # [10, 20, 30]
print(b)  # [10, 20, 30]
```

`b = a` does **not** create a new list. Both names refer to the same object.

```python
a = [10, 20]
b = a.copy()
b.append(30)

print(a)  # [10, 20]
print(b)  # [10, 20, 30]
```

`copy()` creates a **shallow copy**: a new outer list, but nested mutable objects are still shared.

**Common uses:** student lists, shopping carts, work orders, and API result collections.

---

## Tuples

A **tuple** is an ordered, immutable collection that allows duplicates.

```python
coordinates = (10, 20)
empty = ()
mixed = (10, "Python", True)
nested = ((1, 2), (3, 4))
```

### The one-item tuple rule

The comma creates a tuple, not the parentheses.

```python
a = (10)
print(type(a))   # int

b = (10,)
print(type(b))   # tuple
```

### Access, slicing and immutability

Tuples support indexing and slicing just like lists.

```python
values = (10, 20, 30, 40)

values[0]     # 10
values[-1]    # 40
values[1:3]   # (20, 30)
```

You cannot replace, add, or remove tuple elements:

```python
# values[0] = 100  # TypeError
```

A tuple can contain a mutable object. That inner object can still change:

```python
data = (10, [20, 30])
data[1].append(40)

print(data)  # (10, [20, 30, 40])
```

The tuple's references are fixed; the inner list is mutable.

### Tuple methods and operations

| Method | Purpose |
|---|---|
| `count(x)` | Counts occurrences |
| `index(x)` | Finds first matching position |

Other useful operations: `len()`, `in`, indexing, slicing, and `sorted()`.

```python
values = (10, 20, 10, 30)

values.count(10)  # 2
values.index(20)  # 1
sorted(values)    # [10, 10, 20, 30] – returns a LIST
```

### Packing and unpacking

- **Packing:** Put multiple values together.
- **Unpacking:** Assign collection values to separate variables.

```python
student = ("Anu", 23, "Python")  # Packing
name, age, course = student     # Unpacking
```

Extended unpacking uses `*` to collect remaining values into a list:

```python
numbers = (10, 20, 30, 40)
first, *middle, last = numbers

# first = 10
# middle = [20, 30]
# last = 40
```

### When to use tuples

Use them for fixed data such as coordinates, RGB colours, fixed configuration values, database records, and returning multiple values from a function.

**Hashability note:** A tuple can be a dictionary key or set element only if all its elements are hashable.

---

## Dictionaries

A **dictionary** is a mutable collection of unique keys mapped to values.

```python
student = {
    "name": "Anu",
    "age": 23,
    "course": "Python"
}

empty = {}
another = dict(name="Rahul", age=25)
```

- Keys must be unique and hashable.
- Values can repeat and can be any type.
- Dictionaries preserve insertion order (Python 3.7+).
- Access is by key, not by position.

### Access values: `[]` vs `get()`

| Expression | If key exists | If key is missing |
|---|---|---|
| `data[key]` | Returns value | Raises `KeyError` |
| `data.get(key)` | Returns value | Returns `None` |
| `data.get(key, default)` | Returns value | Returns given default |

```python
student["name"]              # "Anu"
student.get("city")          # None
student.get("city", "N/A")   # "N/A"
```

### Add and update

```python
student["city"] = "Kochi"       # Add new key
student["age"] = 24             # Update existing key
student.update({"course": "FDE"})
```

Assigning to an existing key updates its value; duplicate keys are not created.

### Remove entries

| Method / statement | What it does |
|---|---|
| `pop(key)` | Removes key and returns its value |
| `popitem()` | Removes and returns the last inserted pair |
| `del data[key]` | Deletes a key |
| `clear()` | Removes all entries |

### Dictionary methods and iteration

| Method | Purpose |
|---|---|
| `keys()` | All keys |
| `values()` | All values |
| `items()` | Key-value pairs |
| `get()` | Safe value lookup |
| `update()` | Add or update entries |
| `copy()` | Shallow copy |

```python
for key in student:
    print(key)                 # Keys by default

for value in student.values():
    print(value)

for key, value in student.items():
    print(key, value)
```

**Important:** `"name" in student` checks keys. To check values, use `"Anu" in student.values()`.

### Nested dictionaries

A dictionary can contain other dictionaries. This is useful for structured records and API responses.

```python
students = {
    "student1": {"name": "Anu", "age": 23},
    "student2": {"name": "Rahul", "age": 25}
}

students["student1"]["name"]  # "Anu"
```

### Hashable keys

| Type | Can be a dictionary key? |
|---|---:|
| `str`, `int`, `float`, `bool` | Yes |
| Tuple | Yes, if all its elements are hashable |
| List | No |
| Dictionary | No |
| Set | No |
| Frozenset | Yes, if its elements are hashable |

Dictionary **values** can be lists or dictionaries; the hashability rule applies to keys.

### Copying and performance

- `b = a`: another reference to the same dictionary.
- `a.copy()`: shallow copy; nested mutable values remain shared.
- Average-case key lookup, insert, update and delete: **O(1)**.
- Searching through dictionary values: **O(n)**.

**Common uses:** user profiles, API JSON data, work order records, and looking up records by unique ID.

---

## Sets and Frozensets

A **set** is a mutable collection of unique, hashable elements. It has no guaranteed order and does not support indexing or slicing.

```python
numbers = {10, 20, 30, 10}
print(numbers)  # {10, 20, 30} – duplicates disappear

empty_set = set()
empty_dict = {}  # {} is an empty dictionary, NOT a set
```

You can also create a set from another collection:

```python
unique_names = set(["Anu", "Rahul", "Anu"])
```

### Add and remove

| Method | Purpose | If value is missing |
|---|---|---|
| `add(x)` | Adds one element | No error if already present |
| `update(items)` | Adds multiple elements | — |
| `remove(x)` | Removes an element | Raises `KeyError` |
| `discard(x)` | Removes an element | Does nothing |
| `pop()` | Removes and returns an arbitrary element | `KeyError` if empty |
| `clear()` | Removes all elements | — |

**Key difference:** `remove()` errors when missing; `discard()` does not.

### Set operations

Let `A = {10, 20, 30}` and `B = {30, 40, 50}`.

| Operation | Symbol | Meaning | Result |
|---|---|---|---|
| Union | `A \| B` | All unique values from both | `{10, 20, 30, 40, 50}` |
| Intersection | `A & B` | Values in both | `{30}` |
| Difference | `A - B` | Values in A but not B | `{10, 20}` |
| Symmetric difference | `A ^ B` | Values in either, but not both | `{10, 20, 40, 50}` |

### Compare sets

| Method | Meaning |
|---|---|
| `A.issubset(B)` | Every item in A is also in B |
| `A.issuperset(B)` | A contains every item in B |
| `A.isdisjoint(B)` | A and B have no common items |

### Iteration and conversion

```python
for number in numbers:
    print(number)

sorted(numbers)  # Returns an ordered list
```

- Set order is not guaranteed.
- Use `sorted()` when ordered output is needed.
- Convert a list to a set to remove duplicates.
- Set membership is O(1) on average.

### Frozenset

A **frozenset** is an immutable set.

```python
fixed = frozenset([10, 20, 30])
# fixed.add(40)  # AttributeError
```

It stores unique elements but cannot be changed. A frozenset can be a dictionary key or set element if its elements are hashable.

**Common uses:** removing duplicates, finding common IDs, membership checks, and comparing permissions or categories.

---

## Collection Differences – Quick Comparison

| Feature | List | Tuple | Dictionary | Set |
|---|---|---|---|---|
| Stores | Items | Items | Key-value pairs | Unique items |
| Syntax | `[]` | `()` | `{key: value}` | `{value}` |
| Order | Yes | Yes | Insertion order | Not guaranteed |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | Keys: No; values: Yes | No |
| Access | Index | Index | Key | Membership |
| Index/slice | Yes | Yes | No positional indexing/slicing | No |
| Main strength | Flexible sequence | Fixed sequence | Key-based lookup | Uniqueness and set maths |

### Mutable vs immutable

| Mutable | Immutable |
|---|---|
| List | Tuple |
| Dictionary | String |
| Set | Frozenset |

A variable can always be reassigned. Immutability means the existing object itself cannot be changed.

### Basic time complexity

`n` = number of items. These are typical/average estimates, not guarantees.

| Operation | List | Tuple | Dictionary | Set |
|---|---:|---:|---:|---:|
| Access by index | O(1) | O(1) | — | — |
| Search / membership | O(n) | O(n) | O(1) avg. for keys | O(1) avg. |
| Append / add | O(1) amortized | — | O(1) avg. insert | O(1) avg. |
| Delete | O(n) depending on position | — | O(1) avg. by key | O(1) avg. |

Dictionary and set lookup use hash tables. Their worst case can be O(n). Searching dictionary **values** is O(n).

---

## Indexing and Slicing

### Indexing

**Indexing** accesses one item by position. Python uses zero-based indexing.

```python
numbers = [10, 20, 30, 40, 50]

numbers[0]   # 10 – first
numbers[2]   # 30 – third
numbers[-1]  # 50 – last
numbers[-2]  # 40 – second last
```

| Index | Meaning |
|---|---|
| `0` | First |
| `1` | Second |
| `-1` | Last |
| `-2` | Second last |

| Type | Access |
|---|---|
| List / tuple / string | Position |
| Dictionary | Key |
| Set | No indexing |

Invalid list/tuple indexes raise `IndexError`; missing dictionary keys raise `KeyError`.

### Slicing

**Slicing** extracts part of a sequence.

```python
sequence[start:stop:step]
```

| Part | Meaning |
|---|---|
| `start` | Starting index, included |
| `stop` | Ending index, excluded |
| `step` | How many positions to move; default `1` |

```python
numbers = [10, 20, 30, 40, 50]

numbers[1:4]   # [20, 30, 40]
numbers[:3]    # [10, 20, 30]
numbers[2:]    # [30, 40, 50]
numbers[::2]   # [10, 30, 50]
numbers[::-1]  # [50, 40, 30, 20, 10]
```

- Missing start means beginning; missing stop means end.
- Negative step moves backwards.
- List, tuple and string support slicing; dictionary and set do not.
- Slicing a list creates a **shallow copy**.

### List slice assignment

Slice assignment can replace, insert, or delete list elements.

```python
numbers = [10, 20, 30, 40]
numbers[1:3] = [200, 300]  # Replace
# [10, 200, 300, 40]

numbers[1:1] = [15, 17]   # Insert
# [10, 15, 17, 200, 300, 40]

del numbers[1:3]           # Delete a slice
```

For extended slices such as `numbers[::2] = [...]`, replacement length must match the selected positions or Python raises `ValueError`. Strings and tuples are immutable, so their elements cannot be changed through slice assignment.

---

## Iteration

**Iteration** means processing items one by one.

### `for` vs `while`

| `for` loop | `while` loop |
|---|---|
| Goes through items in an iterable | Repeats while a condition is true |
| Common for collections and sequences | Useful when repetition depends on a condition |

```python
for name in ["Anu", "Rahul"]:
    print(name)

count = 1
while count <= 3:
    print(count)
    count += 1
```

A `while` loop can run forever if its condition never becomes `False`.

### Loop control

| Keyword | Meaning |
|---|---|
| `break` | Exits the loop immediately |
| `continue` | Skips the current iteration |
| `pass` | Does nothing; placeholder |

### Iterating through collections

```python
for item in my_list:
    print(item)

for key in my_dict:
    print(key)                 # Dictionary keys

for value in my_dict.values():
    print(value)

for key, value in my_dict.items():
    print(key, value)

for item in my_set:
    print(item)                # Order not guaranteed
```

### `enumerate()` vs `zip()`

| `enumerate()` | `zip()` |
|---|---|
| Adds an index to items | Combines corresponding items |
| Usually takes one iterable | Takes multiple iterables |
| Gives `(index, item)` | Gives a tuple of paired items |

```python
names = ["Anu", "Rahul"]
marks = [85, 90]

for index, name in enumerate(names):
    print(index, name)

for name, mark in zip(names, marks):
    print(name, mark)
```

- `enumerate(items)` starts counting at `0`.
- `enumerate(items, start=1)` starts its counter at `1`; it does not change list indexes.
- `zip()` stops at the shortest iterable by default.
- `zip(a, b, strict=True)` (Python 3.10+) raises `ValueError` if lengths differ.

### Iterable vs iterator

| Iterable | Iterator |
|---|---|
| Can provide items one by one | Produces the next item when requested |
| Examples: list, tuple, string, dict, set | Created using `iter()` |

```python
numbers = [10, 20, 30]
iterator = iter(numbers)

next(iterator)  # 10
next(iterator)  # 20
next(iterator)  # 30
```

- `iter()` gets an iterator.
- `next()` gets the next value.
- When exhausted, `next()` raises `StopIteration`.
- `enumerate()` and `zip()` return iterators.
- Iterators are consumed as values are requested.

### Do not change a collection while iterating over it

Removing list elements during iteration can shift items and cause some to be skipped. Changing a dictionary's size during iteration can raise `RuntimeError`. Avoid changing a set while iterating over it too.

**Safer approach:** build a new collection, or iterate over a copy. For dictionaries, collect keys to delete first, then delete them in a separate loop.

---

## Common Collection Operations

### Built-in functions

| Function | Purpose | Returns |
|---|---|---|
| `len(x)` | Number of items | Integer |
| `min(x)` | Smallest item | Item |
| `max(x)` | Largest item | Item |
| `sum(x)` | Total of numeric items | Number |
| `sorted(x)` | Sorted items | New list |
| `reversed(x)` | Existing order backwards | Iterator |
| `any(x)` | At least one item is truthy | Boolean |
| `all(x)` | Every item is truthy | Boolean |

`min()` and `max()` need comparable items and raise `ValueError` on empty input unless a default is supplied. `sum()` is for compatible numeric values.

### `sorted()` vs `sort()`

| `sorted(iterable)` | `list.sort()` |
|---|---|
| Built-in function | List method |
| Works with any sortable iterable | Works only on lists |
| Returns a new list | Returns `None` |
| Original stays unchanged | Original list changes |

```python
numbers = [30, 10, 20]

result = sorted(numbers)
# result = [10, 20, 30]
# numbers is still [30, 10, 20]

numbers.sort()
# numbers is now [10, 20, 30]
```

Use `reverse=True` for descending order.

### `reversed()` vs descending sort

| `reversed(x)` | `sorted(x, reverse=True)` |
|---|---|
| Reverses the current order | Sorts from largest to smallest |
| Does not compare/sort values | Compares and sorts values |
| Returns an iterator | Returns a list |

### `any()` vs `all()`

- `any(items)` → `True` if at least one item is truthy.
- `all(items)` → `True` only if every item is truthy.
- They test truthiness, not only literal `True`/`False`.

| Expression | Result |
|---|---:|
| `any([False, True])` | `True` |
| `all([True, True])` | `True` |
| `any([])` | `False` |
| `all([])` | `True` |

### Membership: `in` and `not in`

```python
20 in [10, 20, 30]       # True
50 not in [10, 20, 30]   # True
```

For dictionaries, `in` checks keys by default:

```python
student = {"name": "Anu", "marks": 90}

"name" in student             # True
"Anu" in student              # False
"Anu" in student.values()     # True
("name", "Anu") in student.items()  # True
```

### Return type reminder

| Function | Return |
|---|---|
| `len()` | Integer |
| `min()` / `max()` | An item |
| `sum()` | Number |
| `sorted()` | List |
| `reversed()` | Iterator |
| `enumerate()` | Iterator |
| `zip()` | Iterator |
| `any()` / `all()` | Boolean |

Use `list(iterator)` to turn an iterator into a list. Iterators can be exhausted after use.

---

## References, Copies and Unpacking

### Reference vs shallow copy vs deep copy

| Operation | What happens? |
|---|---|
| `b = a` | Both names refer to the same object |
| `a.copy()` | New outer collection; nested objects are shared |
| `a[:]` | Shallow copy of a list |
| `copy.deepcopy(a)` | Copies nested objects too |

```python
a = [[10, 20], [30, 40]]

b = a.copy()  # Shallow copy
c = copy.deepcopy(a)  # Deep copy (after import copy)
```

With a shallow copy, changing a nested list can affect both copies. A deep copy creates independent nested objects too. Deep copying can use more memory and time, so use it only when needed.

```python
import copy

a = [[10, 20], [30, 40]]
b = copy.deepcopy(a)
b[0].append(99)

print(a)  # [[10, 20], [30, 40]]
print(b)  # [[10, 20, 99], [30, 40]]
```

### Packing and unpacking

```python
student = ("Anu", 23, "Python")  # Packing
name, age, course = student     # Unpacking
```

Normally, the number of variables must match the number of values.

Extended unpacking uses `*` to collect remaining values into a list:

```python
numbers = [10, 20, 30, 40, 50]
first, *middle, last = numbers

# first = 10
# middle = [20, 30, 40]
# last = 50
```

### Dictionary unpacking with `**`

```python
a = {"name": "Anu"}
b = {"age": 23}

combined = {**a, **b}
# {"name": "Anu", "age": 23}
```

If keys repeat, the later dictionary's value overwrites the earlier value.

---

## Comprehensions

A **comprehension** is a compact way to create a new collection by transforming or filtering an iterable.

### Normal loop vs comprehension

```python
numbers = [1, 2, 3, 4]

squares = []
for number in numbers:
    squares.append(number * number)

# Same result, shorter:
squares = [number * number for number in numbers]
```

Use comprehensions for simple, readable collection creation. Use a normal loop when the logic has many steps or becomes difficult to understand.

### Three comprehension types

| Type | Pattern | Creates |
|---|---|---|
| List | `[expression for item in items]` | List |
| Dictionary | `{key: value for item in items}` | Dictionary |
| Set | `{expression for item in items}` | Set |

### List comprehension

```python
numbers = [1, 2, 3, 4, 5, 6]

squares = [n * n for n in numbers]
evens = [n for n in numbers if n % 2 == 0]
labels = ["Even" if n % 2 == 0 else "Odd" for n in numbers]
```

**Condition position matters:**

| Pattern | Meaning |
|---|---|
| `[x for x in items if condition]` | Filter: keep matching items |
| `[A if condition else B for x in items]` | Choose output value for every item |

### Nested list comprehension

Useful for nested iterables, such as flattening a matrix:

```python
matrix = [[1, 2], [3, 4], [5, 6]]

flat = [value for row in matrix for value in row]
# [1, 2, 3, 4, 5, 6]
```

Read the `for` clauses from left to right. Avoid deeply nested comprehensions if they reduce readability.

### Dictionary comprehension

```python
numbers = [1, 2, 3, 4]

squares = {n: n * n for n in numbers}
# {1: 1, 2: 4, 3: 9, 4: 16}

even_squares = {n: n * n for n in numbers if n % 2 == 0}
# {2: 4, 4: 16}
```

Useful for creating lookup dictionaries, such as ID-to-title mappings.

### Set comprehension

```python
numbers = [1, 2, 2, 3, 4]

squares = {n * n for n in numbers}
# {1, 4, 9}

evens = {n for n in numbers if n % 2 == 0}
# {2, 4}
```

Duplicates are automatically removed.

### Comprehension behaviour

| Result type | Duplicate behaviour |
|---|---|
| List | Keeps duplicates |
| Dictionary | Duplicate keys overwrite earlier values |
| Set | Removes duplicates |

- `{}` creates an empty dictionary; use `set()` for an empty set.
- Dictionary keys and set elements must be hashable.
- Comprehensions create a new collection; they do not automatically change the original.
- `(n * 2 for n in numbers)` is a **generator expression**, not a tuple. It produces values one by one instead of storing a complete list.

### Work order example

```python
orders = [
    {"id": 101, "title": "Fix Login", "status": "Open"},
    {"id": 102, "title": "Update API", "status": "Closed"},
    {"id": 103, "title": "Fix Database", "status": "Open"}
]

ids = [order["id"] for order in orders]

open_orders = [
    order for order in orders
    if order["status"] == "Open"
]

id_to_title = {
    order["id"]: order["title"]
    for order in orders
}

statuses = {order["status"] for order in orders}
```

---

## Sorting, Filtering, Searching, Counting and Grouping

These operations help process real application data.

| Operation | Meaning | Example |
|---|---|---|
| Sorting | Arrange items | Orders by ID |
| Filtering | Keep matching items | Only open orders |
| Searching | Find an item | Order with ID 101 |
| Frequency counting | Count occurrences | Orders per priority |
| Grouping | Store items by category | Orders grouped by status |

### Sorting

Sorting arranges data in ascending or descending order.

```python
numbers = [30, 10, 40, 20]

sorted(numbers)                  # [10, 20, 30, 40]
sorted(numbers, reverse=True)    # [40, 30, 20, 10]
```

Use `key=` to tell Python which value to compare:

```python
orders = [
    {"id": 103, "title": "Fix Login"},
    {"id": 101, "title": "Update API"},
    {"id": 105, "title": "Fix Database"}
]

by_id = sorted(orders, key=lambda order: order["id"])
by_title = sorted(orders, key=lambda order: order["title"])
```

- `lambda` creates a small anonymous function.
- `order` represents each dictionary.
- `order["id"]` is the comparison value.
- `reverse=True` sorts descending.

Sort by multiple fields using a tuple:

```python
sorted(orders, key=lambda order: (order["priority"], order["id"]))
```

Python's sorting is **stable**: items with equal sort keys keep their original relative order. For business priorities such as High, Medium and Low, use a ranking dictionary if alphabetical order is not the desired order.

**Complexity:** Typically O(n log n); can approach O(n) for already/nearly sorted data. Python uses Timsort.

### Filtering

Filtering selects only items that satisfy a condition. It creates a result collection and does not automatically change the original.

```python
numbers = [1, 2, 3, 4, 5, 6]

evens = [n for n in numbers if n % 2 == 0]
# [2, 4, 6]

selected = [n for n in numbers if n > 2 and n < 6]
# [3, 4, 5]
```

Logical operators:

- `and`: both conditions must be true.
- `or`: at least one condition must be true.
- `not`: reverses a condition.

### List comprehension vs `filter()`

```python
numbers = [10, 15, 20, 25, 30]

result = filter(lambda n: n > 20, numbers)
list(result)  # [25, 30]
```

| List comprehension | `filter()` |
|---|---|
| Uses `[]` | Uses `filter(function, iterable)` |
| Creates a list | Returns an iterator |
| Easy to combine filtering and transformation | Useful when a filtering function already exists |

List comprehensions are often the clearest choice for simple Python filtering.

### Searching

Searching finds whether an item exists or locates the required item.

| Method | Use |
|---|---|
| `value in collection` | Check membership |
| `list.index(value)` | Get first matching position |
| Loop / linear search | Find an item using a condition |
| Binary search / `bisect` | Search sorted data efficiently |

**Membership with `in`:**

```python
20 in [10, 20, 30]  # True
```

For dictionaries, `in` checks keys by default. Use `.values()` for values and `.items()` for key-value pairs.

**`index()`:**

```python
numbers = [10, 20, 30, 40]
numbers.index(30)  # 2
```

It returns the first matching position and raises `ValueError` if the value is missing.

**Linear search:** Checks items one by one. Works with sorted or unsorted data.

```python
numbers = [10, 20, 30, 40, 50]
target = 30
found = False

for number in numbers:
    if number == target:
        found = True
        break
```

- Best case: O(1).
- Worst case: O(n).

You can use the same idea to find a dictionary inside a list by checking `order["id"]`.

**Binary search:** Repeatedly divides a **sorted** collection in half.

Example: Search for `70` in `[10, 20, 30, 40, 50, 60, 70, 80, 90]`. Check the middle (`50`), discard the lower half, then search the remaining half.

- Requires sorted data.
- Time complexity: O(log n).
- Python's `bisect` module provides binary-search-based operations on sorted lists.

| Linear search | Binary search |
|---|---|
| Checks one by one | Cuts search area in half |
| Works on unsorted data | Requires sorted data |
| O(n) worst case | O(log n) |
| Simple | Faster for large sorted data |

### Frequency counting

Frequency counting means finding how many times each value appears.

```python
priorities = ["High", "Low", "High", "Medium", "High", "Low"]
```

**Manual counting with a dictionary:**

```python
counts = {}

for priority in priorities:
    counts[priority] = counts.get(priority, 0) + 1
```

Understand this line:

`counts[priority] = counts.get(priority, 0) + 1`

1. Get the existing count.
2. If the key is new, use `0`.
3. Add one.
4. Save the updated count.

**Using `Counter`:**

```python
from collections import Counter

counts = Counter(priorities)
# Counter({'High': 3, 'Low': 2, 'Medium': 1})

counts["High"]          # 3
counts.most_common(2)   # [('High', 3), ('Low', 2)]
counts.total()          # 6
dict(counts)            # Normal dictionary
```

`Counter` is a dictionary-like collection designed for counting.

| Normal dictionary | `Counter` |
|---|---|
| General-purpose key-value storage | Specialised for frequency counting |
| Usually count manually with `get()` | Counts items automatically |
| More control for custom logic | Convenient for repeated values |

Count characters or words too:

```python
Counter("banana")
# Counter({'a': 3, 'n': 2, 'b': 1})

sentence = "python is easy and python is useful"
Counter(sentence.split())
```

Counting all items takes O(n) average time.

### Grouping

**Grouping** collects the actual items into categories.

This is different from frequency counting:

| Frequency counting | Grouping |
|---|---|
| Stores the number of items | Stores the actual items |
| `High: 2` | `High: [order1, order3]` |

Manual grouping:

```python
orders = [
    {"id": 101, "priority": "High"},
    {"id": 102, "priority": "Low"},
    {"id": 103, "priority": "High"}
]

grouped = {}

for order in orders:
    priority = order["priority"]

    if priority not in grouped:
        grouped[priority] = []

    grouped[priority].append(order)
```

**Using `defaultdict(list)`:**

```python
from collections import defaultdict

grouped = defaultdict(list)

for order in orders:
    grouped[order["priority"]].append(order)
```

`defaultdict(list)` automatically creates an empty list when a new key is accessed. Then `append()` adds the item.

### Complexity quick table

`n` = number of items. Typical estimates:

| Operation | Time |
|---|---:|
| Sorting | O(n log n) |
| Filtering | O(n) |
| Linear search | O(n) worst case |
| Binary search | O(log n) |
| Frequency counting | O(n) average |
| Dictionary key lookup | O(1) average |
| Set membership | O(1) average |

---

## Combined Example – Work Order Tracker

This example brings together the collection types and operations.

```python
from collections import Counter, defaultdict

orders = [
    {"id": 103, "title": "Fix Login", "status": "Open", "priority": "High"},
    {"id": 101, "title": "Update API", "status": "Closed", "priority": "Low"},
    {"id": 105, "title": "Fix Database", "status": "Open", "priority": "High"},
    {"id": 102, "title": "Update UI", "status": "Pending", "priority": "Medium"}
]

# List: all work order records
# Tuple: fixed status options
statuses = ("Open", "In Progress", "Closed", "Pending")

# Set: unique work order IDs
order_ids = {order["id"] for order in orders}

# Dictionary: fast lookup by ID
orders_by_id = {order["id"]: order for order in orders}

# Sort by ID
sorted_orders = sorted(orders, key=lambda order: order["id"])

# Filter open orders
open_orders = [
    order for order in orders
    if order["status"] == "Open"
]

# Search for one order
found_order = orders_by_id.get(105)

# Count priorities
priority_counts = Counter(order["priority"] for order in orders)

# Group orders by status
orders_by_status = defaultdict(list)
for order in orders:
    orders_by_status[order["status"]].append(order)
```

| Collection / operation | Why it is used |
|---|---|
| List | Holds multiple work order records |
| Tuple | Holds fixed status options |
| Set | Keeps unique IDs |
| Dictionary | Looks up an order by ID |
| Sorting | Displays records in a chosen order |
| Filtering | Shows only matching records |
| Searching | Finds a particular order |
| `Counter` | Counts orders per priority |
| `defaultdict(list)` | Groups actual orders by status |

---

## Common Mistakes – Final Check

- `[]` creates a list; `()` creates an empty tuple; `{}` creates an empty dictionary; `set()` creates an empty set.
- `(10)` is an integer; `(10,)` is a tuple.
- Lists and tuples support indexing and slicing; dictionaries use keys; sets support neither.
- Dictionary keys and set elements must be hashable.
- Dictionary values can repeat and can be mutable.
- Sets remove duplicates and have no guaranteed order.
- `append()` adds one object; `extend()` adds each element.
- `sort()` changes the original list and returns `None`; `sorted()` returns a new list.
- `remove()` on a list raises `ValueError` if missing. `pop()` removes and returns an item.
- For sets, `remove()` raises `KeyError` if missing; `discard()` does not.
- `b = a` creates another reference, not a copy.
- `.copy()` is shallow; `copy.deepcopy()` copies nested objects too.
- Dictionary `in` checks keys by default.
- Slicing includes the start and excludes the stop.
- `enumerate()` gives index and item; `zip()` combines corresponding items.
- `zip()` stops at the shortest iterable unless `strict=True`.
- `break` exits; `continue` skips; `pass` does nothing.
- Avoid changing a collection while iterating over it.
- `reversed()` reverses current order; it does not sort.
- `any([])` is `False`; `all([])` is `True`.
- A comprehension creates a new collection. A generator expression produces values one by one.
- List comprehension keeps duplicates; set comprehension removes them; duplicate dictionary keys overwrite earlier values.
- Binary search requires sorted data.
- `Counter` counts occurrences; grouping stores the actual items.
- `defaultdict(list)` creates a list automatically for a missing key.

## Quick Revision – One-Line Memory Table

| Topic | Remember |
|---|---|
| List | Ordered, mutable, duplicates |
| Tuple | Ordered, immutable, duplicates |
| Dictionary | Key-value pairs, unique keys |
| Set | Unique, unordered, hashable elements |
| Frozenset | Immutable set |
| Indexing | Access one item by position/key |
| Slicing | Extract part of a sequence |
| Iteration | Process items one by one |
| `enumerate()` | Index + item |
| `zip()` | Pair items from iterables |
| Iterable | Can provide items |
| Iterator | Produces next item |
| Shallow copy | New outer object; nested objects shared |
| Deep copy | Copies nested objects too |
| Comprehension | Compact collection creation |
| Sorting | Arrange items |
| Filtering | Keep matching items |
| Searching | Find an item |
| Frequency | Count occurrences |
| Grouping | Store items by category |
| `Counter` | Easy frequency counting |
| `defaultdict(list)` | Easy grouping |

## Official References

- [Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Python Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Python Sorting Techniques](https://docs.python.org/3/howto/sorting.html)
- [Python `collections` Module](https://docs.python.org/3/library/collections.html)
- [Python `bisect` Module](https://docs.python.org/3/library/bisect.html)
- [Python `copy` Module](https://docs.python.org/3/library/copy.html)
- [Python Control Flow](https://docs.python.org/3/tutorial/controlflow.html)
- [Python Time Complexity Reference](https://wiki.python.org/moin/TimeComplexity)
