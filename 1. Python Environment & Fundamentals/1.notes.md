---
title: Python Environment & Fundamentals
tags:
  - python
  - fundamentals
  - study-notes
---

# Python Environment & Fundamentals

---

## 1. Python Environment, `venv` & `pip`

### Core Concepts

| Term | Meaning |
| :--- | :--- |
| **Python** | High-level programming language used to write computer instructions. |
| **Python Interpreter** | Program that reads and executes Python code (CPython is standard). |
| **Python 3.12+** | Target version for modern Python features, improved error messages, and flexible f-strings. |
| **Virtual Environment (`venv`)** | Isolated directory keeping a project's packages separate from other projects. |
| **`pip`** | Python's package installer used to install, upgrade, and remove libraries. |
| **PyPI** | Python Package Index — online repository where third-party packages are hosted. |
| **Package / Dependency** | Reusable code module; a dependency is any package your project needs to run. |
| **`requirements.txt`** | File listing project packages and exact versions to recreate environments. |
| **VS Code Interpreter** | The Python executable/environment VS Code uses to run `.py` scripts. |
| **Jupyter Kernel** | The background Python process executing cells inside `.ipynb` notebooks. |
| **`.gitignore`** | Tells Git which files/folders not to track (e.g., `.venv/`, `__pycache__/`). |

### Environment & `pip` Commands (Windows PowerShell / CMD)

| Task | Command | Notes |
| :--- | :--- | :--- |
| **Check version** | `python --version` | Verifies active Python version. |
| **Create `venv`** | `python -m venv .venv` | Creates `.venv` folder in current project. |
| **Activate (PowerShell)** | `.\.venv\Scripts\Activate.ps1` | Activates environment for current terminal session. |
| **Activate (CMD)** | `.venv\Scripts\activate.bat` | Activates environment in Windows CMD. |
| **Deactivate** | `deactivate` | Exits active virtual environment. |
| **Upgrade `pip`** | `python -m pip install --upgrade pip` | Updates `pip` safely using active interpreter. |
| **Install package** | `python -m pip install requests` | Installs package into active environment. |
| **Uninstall package** | `python -m pip uninstall requests` | Removes package from active environment. |
| **List packages** | `python -m pip list` | Displays all installed packages and versions. |
| **Save dependencies** | `python -m pip freeze > requirements.txt` | Exports installed packages (including sub-dependencies). |
| **Install from file** | `python -m pip install -r requirements.txt` | Reinstalls all listed project dependencies. |

### Key Gotchas
- Always use `python -m pip` instead of bare `pip` to guarantee packages install into the active Python interpreter.
- Never push `.venv/` or `__pycache__/` to GitHub—add them to `.gitignore`.
- A `venv` isolates **packages**, not the Python version itself (it links to the base Python interpreter used to create it).
- VS Code's Python Interpreter and Jupyter's Kernel are configured separately.

### References
- [Python Downloads](https://www.python.org/downloads/) | [venv Docs](https://docs.python.org/3/library/venv.html) | [pip Docs](https://pip.pypa.io/en/stable/) | [PyPI](https://pypi.org/)
- [VS Code Python Tutorial](https://code.visualstudio.com/docs/python/python-tutorial) | [VS Code Jupyter Docs](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)

---

## 2. Variables, Data Types, Type Conversion, Operators & Truthiness

### Variables & Assignment
A variable is a label/reference pointing to an object in memory.

```python
name = "Anandu"                       # Standard assignment
name, age, state = "Anandu", 23, "Kerala"  # Multiple assignment
a = b = c = 10                        # Chained assignment
```

- **Naming rules:** Letters, digits, and `_` only; cannot start with a digit; avoid Python keywords (`if`, `for`, `class`).
- **Convention:** Use `snake_case` for variables and functions; `UPPER_SNAKE_CASE` for constants.
- **Dynamic typing:** Variables can be reassigned to values of any data type.

### Built-in Data Types

| Type | Example | Mutable? | Ordered? | Key Properties |
| :--- | :--- | :---: | :---: | :--- |
| **`int`** | `10`, `-5` | No | — | Unlimited precision whole numbers. |
| **`float`** | `5.8`, `1e-3` | No | — | Floating-point decimals. |
| **`complex`** | `6 + 9j`, `complex(5, 6)` | No | — | Real + imaginary numbers (`j` suffix). |
| **`str`** | `"Hello"` | No | Yes | Immutable sequence of Unicode characters. |
| **`bool`** | `True`, `False` | No | — | Subclass of `int` (`True == 1`, `False == 0`). |
| **`list`** | `[10, 20, 30]` | **Yes** | Yes | Dynamic array; allows duplicates. |
| **`tuple`** | `(10, 20, 30)` | No | Yes | Immutable sequence; faster than lists; single-item needs trailing comma `(10,)`. |
| **`dict`** | `{"name": "Anandu"}` | **Yes** | Yes* | Key-value pairs; keys must be unique and hashable (*insertion-ordered since Python 3.7). |
| **`set`** | `{10, 20, 30}` | **Yes** | No | Unique, hashable elements only; `{}` creates an empty `dict`, use `set()` for empty set. |
| **`NoneType`** | `None` | No | — | Singleton representing the absence of a value. |

**Type & Memory Inspection:**
```python
type(6 + 9j)           # <class 'complex'>
isinstance(23, int)    # True (preferred over type() for inheritance support)
id(x)                  # Returns unique memory identity of object
```

> **Mutability Gotcha:** A `tuple` is immutable, so you cannot reassign its slots—but if it holds a mutable object like a `list` (`t = ([1, 2], 3)`), the list inside can still be modified (`t[0].append(4)`).

### Type Conversion (Casting)

- **Implicit:** Python automatically promotes types during safe operations (`10 + 2.5` → `12.5` `float`).
- **Explicit:** Manual conversion using built-in constructors:

| Function | Example | Result / Behavior |
| :--- | :--- | :--- |
| `int(x)` | `int("10")`, `int(9.8)` | `10`, `9` (**truncates** toward zero, does not round) |
| `float(x)` | `float("5.5")` | `5.5` |
| `str(x)` | `str(10)` | `"10"` |
| `bool(x)` | `bool(0)`, `bool("False")` | `False`, `True` |
| `list(x)` / `tuple(x)` | `list((1, 2))` | `[1, 2]` |
| `set(x)` | `set([1, 1, 2])` | `{1, 2}` (deduplicates items) |
| `dict(x)` | `dict([("a", 1)])` | `{"a": 1}` |

**Casting Gotchas:**
- `input()` **always** returns a `str`—cast it before math operations.
- `int("9.8")` raises `ValueError` (convert to `float` first: `int(float("9.8"))`).
- `int(None)` raises `TypeError`.

### Operators Summary

| Category | Operators | Key Notes & Examples |
| :--- | :--- | :--- |
| **Arithmetic** | `+`, `-`, `*`, `/`, `//`, `%`, `**` | `/` always returns `float` (`10 / 2` → `5.0`). `//` is floor division (`-7 // 2` → `-4`). `%` is remainder. `**` is exponent. |
| **Comparison** | `==`, `!=`, `>`, `<`, `>=`, `<=` | Compares values; supports chaining (`18 <= age <= 60`). |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=` | `:=` (Walrus operator) assigns and returns a value inside expressions. |
| **Logical** | `and`, `or`, `not` | **Short-circuits** and returns the deciding **operand**, not strictly `bool` (`"" or "Guest"` → `"Guest"`). |
| **Membership** | `in`, `not in` | Checks existence in sequences/sets; in `dict`, checks **keys** by default (`O(1)` in sets/dicts, `O(n)` in lists). |
| **Identity** | `is`, `is not` | Checks if two variables point to the **exact same object in memory** (`id(a) == id(b)`). |
| **Bitwise** | `&`, `\|`, `^`, `~`, `<<`, `>>` | Operates on binary bits of integers. |
| **Unary** | `+x`, `-x`, `not x`, `~x` | Operates on a single operand. |
| **Ternary** | `A if condition else B` | Inline conditional expression (`"Adult" if age >= 18 else "Minor"`). |

### Truthiness

Python evaluates every object in a boolean context using `__bool__()` first, then `__len__() == 0`, otherwise `True` by default.

| Falsy Values (Behave as `False`) | Truthy Values (Behave as `True`) |
| :--- | :--- |
| `False`, `None` | `True` |
| `0`, `0.0`, `0j` | Any non-zero number (`-1`, `0.1`) |
| `""` (empty string) | Any non-empty string (`"False"`, `"0"`, `" "`) |
| `[]`, `()`, `{}`, `set()` (empty collections) | Any non-empty collection (`[0]`, `(None,)`) |

```python
work_orders = []
if not work_orders:              # Pythonic emptiness check
    print("No work orders found")

if value is None:                # Always use 'is None', never '== None'
    pass
```

### References
- [Built-in Types](https://docs.python.org/3/library/stdtypes.html) | [Expressions & Operators](https://docs.python.org/3/reference/expressions.html) | [Built-in Functions](https://docs.python.org/3/library/functions.html)

---

## 3. Conditionals, Loops & Control Flow

### Conditional Statements
Blocks are defined by **4-space indentation**. Branches evaluate top-to-bottom; once one matches, all remaining `elif`/`else` blocks are skipped.

```python
if marks >= 90:
    grade = "A"
elif marks >= 70:
    grade = "B"
else:
    grade = "F"
```
- **Nested `if`:** An `if` inside another `if`. Combine with `and` when flat logic is clearer.

### Loops & `range()`

| Loop Type | Use Case | Behavior |
| :--- | :--- | :--- |
| **`for` loop** | Iterating over known iterables (`list`, `str`, `dict`, `range`) | Automatically fetches next item until exhausted. |
| **`while` loop** | Repeating until a condition becomes `False` | Checks condition *before* each iteration; requires manual state update to avoid infinite loops (`Ctrl + C` stops terminal). |
| **Nested loop** | Grids, matrices, grouped data | Inner loop runs completely for every single outer iteration (`O(m × n)`). |

**`range(start=0, stop, step=1)`:**
- Generates numbers lazily (`stop` is always **excluded**).
- Examples: `range(5)` → `0..4` | `range(1, 6)` → `1..5` | `range(5, 0, -1)` → `5..1`.

**Helpful Loop Built-ins:**
```python
for idx, name in enumerate(["Anandu", "Faris"], start=1):  # Index + value
    print(idx, name)

for a, b in zip([1, 2], ["x", "y"]):                       # Pair multiple iterables
    print(a, b)
```

### Loop Control Statements

| Statement | Effect |
| :--- | :--- |
| **`break`** | Immediately exits the **nearest enclosing loop** completely. |
| **`continue`** | Skips the rest of the **current iteration** and jumps to the next iteration. |
| **`pass`** | Null operation (does nothing); used as a syntax placeholder for empty blocks. |
| **`loop ... else`** | Optional `else` block after `for`/`while` runs **only if the loop finished normally without hitting `break`**. |

### References
- [if Statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements) | [for Statements](https://docs.python.org/3/tutorial/controlflow.html#for-statements) | [while Statements](https://docs.python.org/3/reference/compound_stmts.html#while) | [break & continue](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops)

---

## 4. Strings & String Manipulation

### Fundamentals, Escapes & Unicode
- **Quotes:** `'...'`, `"..."`, and triple quotes `"""..."""` (multiline strings & docstrings).
- **Raw strings (`r"..."`):** Treats backslashes literally (`r"C:\Users\Anandu"`). Cannot end with an odd number of `\`.
- **Unicode:** Full UTF-8 support (`"Hello 😊 കേരളം"`). Note: `len()` counts Unicode **code points**, not visual grapheme clusters (combined emojis can have length > 1).

| Escape | Meaning | Escape | Meaning |
| :--- | :--- | :--- | :--- |
| `\n` | Newline | `\'` / `\"` | Single / Double quote |
| `\t` | Tab | `\r` | Carriage return |
| `\\` | Literal backslash | `\b` | Backspace |

### Indexing, Slicing & Immutability

```python
word = "PYTHON"
# Index:  0  1  2  3  4  5
# Neg:   -6 -5 -4 -3 -2 -1

word[0]      # 'P' (first char)
word[-1]     # 'N' (last char; out-of-range index raises IndexError)
word[0:3]    # 'PYT' (start included, stop excluded)
word[::2]    # 'PTO' (every 2nd char)
word[::-1]   # 'NOHTYP' (reversed copy; out-of-bounds slices clip safely)
```

- **Immutability:** `word[0] = "J"` raises `TypeError`. You must build a new string or reassign the variable. Because strings are immutable, they are hashable and valid as `dict` keys and `set` elements.

### Essential String Methods
*(All methods return a **new** string; original string never mutates.)*

| Category | Methods & Examples | Notes |
| :--- | :--- | :--- |
| **Case** | `.upper()`, `.lower()`, `.capitalize()`, `.title()`, `.swapcase()`, `.casefold()` | Use `.casefold()` for aggressive Unicode case-insensitive matching. |
| **Trimming** | `.strip()`, `.lstrip()`, `.rstrip()` | Removes whitespace (or any **set of characters** passed, e.g., `.strip("w.")`). |
| **Prefix/Suffix** | `.removeprefix("pre_")`, `.removesuffix(".py")` | Safely removes exact substrings (Python 3.9+), unlike `.strip()`. |
| **Replace** | `.replace(old, new, count=-1)` | Replaces occurrences of `old` with `new`. |
| **Split & Join** | `.split(sep, maxsplit)`, `" ".join(iterable)` | `.split()` with no args collapses all whitespace; `.join()` requires all elements to be `str`. |
| **Searching** | `.find()`, `.index()`, `.count()`, `.startswith()`, `.endswith()` | `.find()` returns `-1` if missing; `.index()` raises `ValueError`. `startswith`/`endswith` accept a `tuple` of options. |
| **Operators** | `+` (concat), `*` (repeat), `in` / `not in` (substring check) | Avoid `+` inside big loops—append to a list and `"".join()` instead (`O(n)` vs `O(n²)`). |

### Character Checking Methods
*(Return `False` on empty strings `""`.)*

| Method | Returns `True` When String Contains Only... | Example |
| :--- | :--- | :--- |
| `.isalpha()` | Letters (`a-z`, Unicode letters) | `"Hello".isalpha()` → `True` |
| `.isalnum()` | Letters and/or numbers | `"User123".isalnum()` → `True` |
| `.isspace()` | Whitespace (`" "`, `\t`, `\n`) | `"   ".isspace()` → `True` |
| `.isdecimal()` | Standard base-10 digits (`0-9`) — *strictest* | `"123".isdecimal()` → `True` |
| `.isdigit()` | Decimals + superscripts/circled digits (`²`) | `"2²".isdigit()` → `True` |
| `.isnumeric()` | Digits + fractions (`½`) + Roman numerals (`Ⅳ`) — *broadest* | `"½".isnumeric()` → `True` |

> **Validation Gotcha:** `.isdigit()` fails on negative numbers (`"-5"`) and decimals (`"12.5"`). Use `try...except ValueError` with `int()` or `float()` to validate real numbers.

### String Formatting (F-Strings)
F-strings (`f"..."`) are fastest and cleanest. Since Python 3.12+, quotes, backslashes, and nested expressions can be reused freely inside `{...}`.

```python
name, price, score = "Anandu", 1250.567, 0.956

f"Name: {name}"            # Name: Anandu
f"{name=}"                 # name='Anandu' (self-documenting debug syntax)
f"Price: {price:,.2f}"     # Price: 1,250.57 (thousands separator + 2 decimals)
f"Score: {score:.1%}"      # Score: 95.6% (percentage)
f"|{name:<8}|{name:^8}|{name:>8}|"  # Left, center, right alignment (width 8)
```

*(Older styles: `"{} {}".format(a, b)` and `"%s %d" % (a, b)` still appear in legacy code.)*

> **Security Note:** String methods like `.strip()` or `.replace()` do **not** prevent SQL injection or XSS. Always use parameterized SQL queries and proper HTML escaping.

### Common String Problem-Solving Patterns

| Pattern | Approach | Time / Space |
| :--- | :--- | :--- |
| **Reverse String** | `s[::-1]` | `O(n)` time / `O(n)` space |
| **Palindrome Check** | **Two pointers** (`left = 0`, `right = len(s) - 1` moving inward) | `O(n)` time / `O(1)` space (better than `s == s[::-1]`) |
| **Vowel Count** | `sum(1 for ch in s.lower() if ch in "aeiou")` | `O(n)` time / `O(1)` space |
| **Character Frequency** | `freq[ch] = freq.get(ch, 0) + 1` (or `collections.Counter(s)`) | `O(n)` time / `O(k)` space |
| **Check Anagrams** | `Counter(a) == Counter(b)` (`O(n)`) or `sorted(a) == sorted(b)` (`O(n log n)`) | Normalize `.strip().lower()` first |
| **First Non-Repeating** | Build frequency `dict`, then iterate `s` again for first char with `freq[ch] == 1` | `O(n)` time / `O(k)` space |
| **Strip All Whitespace** | `"".join(s.split())` (removes spaces, `\t`, `\n`) vs `s.replace(" ", "")` (spaces only) | `O(n)` time |