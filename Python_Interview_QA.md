# Python – Data Engineer Interview Q&A

Simple, interview-ready answers covering core Python, OOP, memory, concurrency, Python for data pipelines, and the coding questions interviewers ask most.

> Pandas has its own file: [Pandas_Interview_QA.md](Pandas_Interview_QA.md). PySpark: [PySpark_Interview_QA.md](PySpark_Interview_QA.md).

## Table of Contents

1. [Python Basics](#1-python-basics)
2. [Data Structures](#2-data-structures)
3. [Strings](#3-strings)
4. [Functions](#4-functions)
5. [Iterators and Generators](#5-iterators-and-generators)
6. [Decorators and Context Managers](#6-decorators-and-context-managers)
7. [OOP – Object-Oriented Programming](#7-oop--object-oriented-programming)
8. [Exception Handling](#8-exception-handling)
9. [File Handling – CSV and JSON](#9-file-handling--csv-and-json)
10. [Memory, Copying and the GIL](#10-memory-copying-and-the-gil)
11. [Threading vs Multiprocessing vs Asyncio](#11-threading-vs-multiprocessing-vs-asyncio)
12. [Modules, Packages and Environments](#12-modules-packages-and-environments)
13. [Python for Data Engineering](#13-python-for-data-engineering)
14. [Coding Questions](#14-coding-questions)
15. [Tricky Output Questions](#15-tricky-output-questions)
16. [Quick Revision – Cheat Sheet](#16-quick-revision--cheat-sheet)
17. [Mock Test (Self-Check)](#17-mock-test-self-check)

---

# 1. Python Basics

## Q1. What is Python? Why is it popular for data engineering?

Python is a **high-level, interpreted, dynamically typed** general-purpose language.

**Why data engineers use it:**
- Simple, readable syntax – fast to write and maintain.
- Huge library ecosystem – Pandas, PySpark, boto3, requests, SQLAlchemy, Airflow.
- Works with every cloud (AWS Glue, Lambda, Databricks) and every database.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python is a high-level, interpreted and dynamically typed general-purpose language with a very simple and readable syntax.

It is popular in data engineering because it is fast to write and easy to maintain, and it has a huge library ecosystem, like Pandas for data processing, PySpark for big data, boto3 for AWS, requests for APIs, SQLAlchemy for databases and Airflow for orchestration.

As a Data Engineer, I use Python to write ETL pipelines, call APIs, move files in S3, connect to databases and run jobs on AWS Glue, Lambda or Databricks. So Python works like the glue between almost every system in a data platform.

</details>

---

## Q2. Interpreted, dynamically typed – what do these mean?

- **Interpreted:** code is run line by line by the Python interpreter (it's first compiled to bytecode, `.pyc`, then executed by the Python Virtual Machine). No separate compile step for you.
- **Dynamically typed:** you don't declare types; the type is decided at runtime and a variable can point to different types.

```python
x = 10        # int
x = "ten"     # now str – allowed
```

- **Strongly typed:** Python won't silently mix types – `"10" + 5` raises `TypeError`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, interpreted means I don't compile the code myself. Python first converts it to bytecode, the `.pyc` files, and then the Python Virtual Machine executes it.

Dynamically typed means I don't declare variable types. The type is decided at runtime, so the same variable can hold an integer now and a string later.

But Python is also strongly typed, which means it won't silently mix types. For example, adding the string "10" to the number 5 raises a `TypeError`.

In pipelines this flexibility makes coding fast, but I still validate data types and add type hints so wrong types are caught early.

</details>

---

## Q3. Built-in data types

| Category | Types                           | Example                     |
| -------- | ------------------------------- | --------------------------- |
| Numbers  | `int`, `float`, `complex`       | `10`, `3.14`, `2+3j`        |
| Text     | `str`                           | `"hello"`                   |
| Sequence | `list`, `tuple`, `range`        | `[1, 2]`, `(1, 2)`          |
| Mapping  | `dict`                          | `{"id": 1}`                 |
| Set      | `set`, `frozenset`              | `{1, 2}`                    |
| Boolean  | `bool`                          | `True`, `False`             |
| None     | `NoneType`                      | `None`                      |
| Binary   | `bytes`, `bytearray`            | `b"abc"`                    |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python has a set of built-in data types: numbers like `int`, `float` and `complex`, text as `str`, sequences like `list`, `tuple` and `range`, mapping as `dict`, sets as `set` and `frozenset`, plus `bool`, `None` and binary types like `bytes`.

As a Data Engineer, I use them all the time. A record from an API is usually a dict, rows read from a file are a list, a fixed config value can be a tuple, and a set is useful to track IDs I have already processed.

Choosing the right type keeps the code both simpler and faster.

</details>

---

## Q4. Mutable vs Immutable

| Mutable (can change in place) | Immutable (cannot change)                |
| ----------------------------- | ---------------------------------------- |
| `list`, `dict`, `set`, `bytearray` | `int`, `float`, `str`, `tuple`, `bool`, `frozenset` |

```python
s = "data"
s[0] = "D"        # TypeError – strings are immutable
s = "Data"        # this creates a NEW string object

nums = [1, 2]
nums.append(3)    # same list changed in place
```

**Why it matters:** only immutable (hashable) objects can be **dict keys** or **set items**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a mutable object can be changed in place after it is created, while an immutable object cannot be changed at all.

Lists, dicts and sets are mutable. Int, float, string, tuple, bool and frozenset are immutable. If I "change" a string, Python actually creates a new string object.

This matters because only immutable, hashable objects can be used as dictionary keys or set items. So when I need a composite key like student ID and course ID, I use a tuple, not a list.

It also matters when passing data into functions, because a mutable object changed inside a function is changed for the caller too.

</details>

---

## Q5. What is PEP 8?

Python's **official style guide** – 4-space indentation, `snake_case` for variables and functions, `PascalCase` for classes, `UPPER_CASE` for constants, max line length ~79–99. Tools like `black`, `flake8` and `ruff` enforce it.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, PEP 8 is Python's official style guide. It defines how Python code should be formatted so that everyone's code looks consistent.

For example, it says to use four spaces for indentation, snake_case for variables and functions, PascalCase for classes, UPPER_CASE for constants, and to keep lines to a reasonable length.

In a team, I don't check this manually. I would use tools like `black`, `flake8` or `ruff` to format and lint the code automatically, so code reviews can focus on logic rather than style.

</details>

---

## Q6. `is` vs `==`

- `==` compares **values** (are they equal?).
- `is` compares **identity** (are they the same object in memory?).

```python
a = [1, 2]
b = [1, 2]
a == b   # True  – same values
a is b   # False – two different list objects
```

Use `is` only for `None`: `if x is None:`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `==` checks whether two objects have the same value, while `is` checks whether they are the same object in memory.

For example, two separate lists with the same items are equal with `==`, but `is` returns False because they are two different objects.

So I use `==` whenever I compare values, like a record count or a status, and I use `is` only for `None` checks, like `if value is None`. Using `is` on numbers or strings can give surprising results, because of things like small integer caching.

</details>

---

## Q7. How does Python pass arguments – by value or by reference?

Neither exactly – **"pass by object reference"**. The function gets a reference to the same object:

- If the object is **mutable** and you change it inside, the caller sees the change.
- If you **reassign** the name inside, the caller is not affected.

```python
def add_item(items):
    items.append(99)     # caller's list changes

def reassign(items):
    items = [0]          # only the local name changes

nums = [1]
add_item(nums)   # nums -> [1, 99]
reassign(nums)   # nums still [1, 99]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python is neither pure pass by value nor pass by reference. It is "pass by object reference", which means the function receives a reference to the same object the caller has.

So if the object is mutable, like a list or a dict, and I modify it inside the function, the caller sees that change. But if I reassign the parameter to a new object inside the function, only the local name changes and the caller is not affected.

In pipelines I keep this in mind when I pass a record or a config dict to a helper function. If I don't want to change the original, I make a copy or return a new object instead.

</details>

---

# 2. Data Structures

## Q1. List vs Tuple vs Set vs Dict

| Feature      | List          | Tuple         | Set                | Dict                     |
| ------------ | ------------- | ------------- | ------------------ | ------------------------ |
| Syntax       | `[1, 2]`      | `(1, 2)`      | `{1, 2}`           | `{"a": 1}`               |
| Ordered      | Yes           | Yes           | No                 | Yes (insertion order, 3.7+) |
| Mutable      | Yes           | No            | Yes                | Yes                      |
| Duplicates   | Allowed       | Allowed       | Not allowed        | Keys unique              |
| Lookup speed | O(n)          | O(n)          | O(1)               | O(1) by key              |
| Use for      | Ordered collection you change | Fixed records, dict keys | Unique values, membership tests | Key → value lookup |

**Data engineering examples:**
- **List** – rows read from a file.
- **Tuple** – a fixed `(db_host, port)` config, or a composite dict key `(student_id, course_id)`.
- **Set** – already-processed IDs, to skip duplicates fast.
- **Dict** – a record (`{"id": 1, "name": "Rahul"}`), or a lookup map `{country_code: country_name}`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a list is an ordered collection I can change, a tuple is an ordered but fixed collection, a set holds only unique values, and a dict stores key-value pairs.

Lists and tuples allow duplicates and searching them is O(n). Sets and dicts use hashing, so lookup is O(1), and since Python 3.7 dicts also keep insertion order.

As a Data Engineer, I use a list for rows read from a file, a tuple for fixed values like a host and port or a composite key, a set to track already-processed IDs and skip duplicates quickly, and a dict for a single record or a lookup map like country code to country name.

So I choose based on whether I need order, changes, uniqueness or fast lookup.

</details>

---

## Q2. List vs Tuple – why use a tuple?

- Tuples are **immutable** → safe from accidental changes.
- Tuples are **hashable** (if their items are) → can be dict keys / set items.
- Slightly **faster and smaller** in memory.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a list is mutable and a tuple is immutable.

I use a tuple when the data should not change, because immutability protects it from accidental changes. Tuples are also hashable when their items are hashable, so I can use them as dictionary keys or set items, which a list cannot do. They are also slightly faster and smaller in memory.

So a fixed config like a host and port, or a composite key like student ID and course ID, goes in a tuple, while a collection I keep adding rows to goes in a list.

</details>

---

## Q3. Common list operations

| Operation        | What it does                          |
| ---------------- | ------------------------------------- |
| `append(x)`      | Add one item at the end               |
| `extend(iter)`   | Add all items from another iterable   |
| `insert(i, x)`   | Insert at position `i`                |
| `remove(x)`      | Remove first matching **value**       |
| `pop(i)`         | Remove and return item at **index** (last by default) |
| `del lst[i]`     | Delete by index / slice               |
| `sort()`         | Sort **in place**, returns `None`     |
| `sorted(lst)`    | Returns a **new** sorted list         |

```python
a = [1, 2]
a.append([3, 4])   # [1, 2, [3, 4]]
b = [1, 2]
b.extend([3, 4])   # [1, 2, 3, 4]
```

---

## Q4. Common dict operations

```python
user = {"id": 1, "name": "Rahul"}

user["city"] = "Pune"            # add / update
user.get("email")                # None instead of KeyError
user.get("email", "unknown")     # default value
user.pop("city")                 # remove and return
user.keys(), user.values(), user.items()

for key, value in user.items():
    print(key, value)

merged = {**user, "active": True}   # merge (also: user | other in 3.9+)
```

**`defaultdict` and `Counter`** (from `collections`) are very useful:

```python
from collections import defaultdict, Counter

by_city = defaultdict(list)
for name, city in [("Rahul", "Pune"), ("Amit", "Pune")]:
    by_city[city].append(name)      # no KeyError for new keys

Counter(["a", "b", "a"])            # Counter({'a': 2, 'b': 1})
```

---

## Q5. Set operations

```python
crm = {101, 102, 103}
lms = {102, 103, 104}

crm & lms    # intersection  -> {102, 103}  (in both)
crm | lms    # union         -> {101, 102, 103, 104}
crm - lms    # difference    -> {101}       (in CRM, missing in LMS)
crm ^ lms    # symmetric diff-> {101, 104}  (in only one)
```

**Data engineering use:** quick reconciliation of IDs between two systems.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python sets support the standard math operations: intersection gives the items in both sets, union gives all items, difference gives the items in one set but not the other, and symmetric difference gives the items that are in only one of them.

Because sets use hashing, these operations are very fast even on large collections of IDs.

As a Data Engineer, I use them for quick reconciliation between two systems. For example, with student IDs from CRM and from LMS, the difference tells me which IDs are missing in LMS, and the intersection tells me which ones match. It's a simple first check before a detailed data comparison.

</details>

---

## Q6. Comprehensions

A short way to build a list / dict / set from a loop.

```python
nums = [1, 2, 3, 4, 5]

squares = [n * n for n in nums]                  # list
evens   = [n for n in nums if n % 2 == 0]        # with filter
labels  = ["even" if n % 2 == 0 else "odd" for n in nums]   # if-else
lookup  = {n: n * n for n in nums}               # dict
unique  = {n % 3 for n in nums}                  # set
gen     = (n * n for n in nums)                  # generator – lazy, not a tuple!
```

> **Simple line:** "Comprehensions are shorter and usually faster than a `for` loop with `append`."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a comprehension is a short, one-line way to build a list, dict or set from a loop, optionally with a filter or an if-else.

It replaces the pattern of creating an empty list and calling `append` inside a `for` loop, and it is usually shorter, more readable and a bit faster. One point I always mention is that round brackets don't create a tuple, they create a generator expression, which is lazy and memory-efficient.

In my pipelines I use comprehensions for small transformations, like cleaning column names, filtering valid records, or building a lookup dictionary from a list of rows. If the logic gets complex, I go back to a normal loop for readability.

</details>

---

# 3. Strings

## Q1. Slicing

```python
s = "DataEngineer"
s[0]       # 'D'
s[-1]      # 'r'
s[0:4]     # 'Data'      (end not included)
s[4:]      # 'Engineer'
s[::-1]    # 'reenignEataD'  (reverse)
s[::2]     # every 2nd character
```

---

## Q2. Common string methods

| Method                 | Example                                   | Result            |
| ---------------------- | ----------------------------------------- | ----------------- |
| `lower()`, `upper()`   | `"Pune".lower()`                          | `'pune'`          |
| `strip()`              | `"  a@b.com ".strip()`                    | `'a@b.com'`       |
| `split()`              | `"a,b,c".split(",")`                      | `['a','b','c']`   |
| `join()`               | `",".join(["a","b"])`                     | `'a,b'`           |
| `replace()`            | `"9876-543".replace("-", "")`             | `'9876543'`       |
| `startswith()` / `endswith()` | `"file.csv".endswith(".csv")`      | `True`            |
| `find()`               | `"hello".find("l")`                       | `2` (`-1` if not found) |
| `isdigit()`            | `"123".isdigit()`                         | `True`            |
| `title()`              | `"rahul sharma".title()`                  | `'Rahul Sharma'`  |

---

## Q3. f-strings

```python
name, amount = "Rahul", 15000.5
print(f"{name} paid ₹{amount:,.2f}")   # Rahul paid ₹15,000.50
print(f"{amount=}")                    # amount=15000.5  (debug, 3.8+)
```

> Strings are immutable – building a big string in a loop with `+=` is slow. Collect pieces in a list and use `"".join(parts)`.

---

# 4. Functions

## Q1. `*args` and `**kwargs`

- `*args` – any number of **positional** arguments, received as a **tuple**.
- `**kwargs` – any number of **keyword** arguments, received as a **dict**.

```python
def log_event(event, *args, **kwargs):
    print(event, args, kwargs)

log_event("load", 100, 200, table="students", status="ok")
# load (100, 200) {'table': 'students', 'status': 'ok'}
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `*args` lets a function accept any number of positional arguments, which arrive as a tuple, and `**kwargs` lets it accept any number of keyword arguments, which arrive as a dictionary.

This makes functions flexible when I don't know in advance how many arguments will be passed.

As a Data Engineer, I use them in things like a logging helper that accepts extra details, and especially in decorators, where the wrapper takes `*args` and `**kwargs` and passes them straight to the original function. That way the decorator works with any function signature.

</details>

---

## Q2. The mutable default argument trap

```python
def add(item, items=[]):      # BAD – the list is created once and reused
    items.append(item)
    return items

add(1)   # [1]
add(2)   # [1, 2]  ← surprise!
```

**Fix:** use `None` as the default.

```python
def add(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

**Why:** default values are evaluated **once, when the function is defined**, not on every call.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the mutable default argument trap happens when a function uses a mutable object, like an empty list, as a default value.

Default values are evaluated only once, when the function is defined, not every time it is called. So the same list is shared across calls, and data from one call leaks into the next one.

The fix is to use `None` as the default, and inside the function check if it is `None` and then create a new list.

In pipelines this bug is dangerous because records from one batch could silently show up in another, so I always use `None` for mutable defaults.

</details>

---

## Q3. Lambda functions

A small **anonymous one-line function**.

```python
square = lambda x: x * x

students = [("Rahul", 85), ("Amit", 92)]
sorted(students, key=lambda s: s[1], reverse=True)   # sort by marks
```

Use for short throwaway functions (sorting keys, `map`, `filter`). Anything longer → a normal `def`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a lambda is a small anonymous function written in one line. It can take arguments but has only one expression, and its result is returned automatically.

I use lambdas for short throwaway logic where a full function would be overkill, mainly as a sorting key or with `map` and `filter`. For example, sorting a list of student records by marks using a lambda as the key.

If the logic needs more than one expression, or I want to reuse and test it, I write a normal function with `def`, because that is more readable.

</details>

---

## Q4. `map`, `filter`, `reduce`

```python
from functools import reduce

nums = [1, 2, 3, 4]
list(map(lambda x: x * 2, nums))          # [2, 4, 6, 8]
list(filter(lambda x: x % 2 == 0, nums))  # [2, 4]
reduce(lambda a, b: a + b, nums)          # 10
```

In practice, comprehensions and `sum()` are usually more readable.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `map` applies a function to every item in an iterable, `filter` keeps only the items for which a function returns True, and `reduce`, from `functools`, combines all the items into a single value, like a running total.

In practice, I usually prefer list comprehensions and built-ins like `sum`, because they are more readable for most people on the team.

But it's good to know these functions, because the same map, filter and reduce idea shows up in distributed tools like PySpark.

</details>

---

## Q5. Scope – the LEGB rule

Python looks up a name in this order: **L**ocal → **E**nclosing (outer function) → **G**lobal (module) → **B**uilt-in.

```python
count = 0

def increment():
    global count        # needed to change a global
    count += 1

def outer():
    total = 0
    def inner():
        nonlocal total  # needed to change the enclosing function's variable
        total += 1
    inner()
    return total
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, LEGB is the order in which Python looks up a variable name: first Local, inside the current function, then Enclosing, which is the outer function, then Global, at the module level, and finally Built-in names like `len` or `print`.

Reading a variable from an outer scope works automatically, but to change it I need a keyword. I use `global` to modify a module-level variable and `nonlocal` to modify a variable of the enclosing function.

In practice I avoid changing globals in pipeline code, because it makes the code hard to test. I prefer passing values as arguments and returning results.

</details>

---

## Q6. What is a closure?

An inner function that **remembers variables from its outer function**, even after the outer function has finished.

```python
def make_multiplier(n):
    def multiply(x):
        return x * n      # remembers n
    return multiply

double = make_multiplier(2)
double(5)   # 10
```

Decorators are built on closures.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a closure is an inner function that remembers the variables from its outer function, even after the outer function has finished running.

For example, I can write a function that takes a number and returns an inner multiply function. The returned function still remembers that number, so from the same code I can create a "double" or a "triple" function.

Closures are the foundation of decorators, because the wrapper remembers the original function it wraps. As a Data Engineer, I use this idea for configurable helpers, like a retry decorator that remembers how many times to retry.

</details>

---

## Q7. Type hints

```python
def total_amount(amounts: list[float], tax: float = 0.18) -> float:
    return sum(amounts) * (1 + tax)
```

Hints **don't change how code runs** – they help readability, IDEs and tools like `mypy` catch bugs early.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, type hints are annotations that tell the reader what type each argument and the return value should be, for example a list of floats in and a float out.

The important point is that they don't change how the code runs. Python does not enforce them at runtime. Their value is readability and catching bugs early, because IDEs use them and tools like `mypy` can find type mistakes before the code runs.

In pipelines, I add type hints to shared functions, like transformation and validation helpers, so other engineers immediately know what each function expects and returns.

</details>

---

# 5. Iterators and Generators

## Q1. Iterable vs Iterator

- **Iterable** – anything you can loop over (`list`, `str`, `dict`, file). Has `__iter__()`.
- **Iterator** – the object that gives the **next item** each time `next()` is called. Has `__next__()` and raises `StopIteration` at the end.

```python
it = iter([1, 2])
next(it)   # 1
next(it)   # 2
next(it)   # StopIteration
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an iterable is anything I can loop over, like a list, string, dict or file, and it has an `__iter__` method. An iterator is the object that actually gives me the next item each time I call `next`, and it raises `StopIteration` when there are no more items.

When I write a `for` loop, Python calls `iter` on the iterable to get an iterator, and then keeps calling `next` until it gets `StopIteration`.

This matters in data engineering because looping over a file this way gives me one line at a time, instead of loading the whole file into memory.

</details>

---

## Q2. What is a generator? Why use it?

A function that uses **`yield`** to return values **one at a time, lazily**, pausing between values. It doesn't build the whole result in memory.

```python
def read_in_batches(path, batch_size=1000):
    batch = []
    with open(path) as f:
        for line in f:
            batch.append(line.strip())
            if len(batch) == batch_size:
                yield batch
                batch = []
    if batch:
        yield batch           # last partial batch

for batch in read_in_batches("big_file.csv"):
    load_to_db(batch)
```

**Why for data engineering:** process a 50 GB file with constant memory – only one batch is in memory at a time.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a generator is a function that uses `yield` instead of `return`, so it produces values one at a time, lazily, and pauses between them instead of building the whole result in memory.

Each time the caller asks for the next value, the function resumes from where it stopped, runs until the next `yield`, and pauses again.

As a Data Engineer, I use generators to process large files in batches. For example, a generator reads a big CSV line by line, yields a batch of a thousand rows, and the loop loads that batch into the database. Only one batch is in memory at a time, so even a 50 GB file can be processed with constant memory.

</details>

---

## Q3. `return` vs `yield`

| `return`                        | `yield`                                     |
| ------------------------------- | ------------------------------------------- |
| Ends the function               | Pauses the function, resumes on next call   |
| Sends back one value            | Produces a series of values                 |
| Builds the full result in memory | Produces values lazily (memory-efficient)  |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `return` ends the function and sends back one value, while `yield` pauses the function, sends back a value, and resumes from the same point the next time.

With `return`, the full result has to be built in memory before it is sent back. With `yield`, values are produced one by one, lazily, so memory usage stays small.

So I use `return` for normal functions that give back a single result, like a count or a cleaned record, and `yield` when I need to stream a series of values, like reading a large file or going through an API page by page.

</details>

---

## Q4. Generator expression vs list comprehension

```python
total = sum(x * x for x in range(10_000_000))   # generator – tiny memory
squares = [x * x for x in range(10_000_000)]    # list – holds 10M items in memory
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a list comprehension uses square brackets and builds the whole list in memory immediately, while a generator expression uses round brackets and produces values lazily, one at a time.

For example, summing the squares of ten million numbers with a generator expression uses very little memory, but a list comprehension would hold all ten million values at once.

So I use a list comprehension when I need the full result, for example to index into it or loop over it more than once. I use a generator expression when I only pass through the data once, like feeding it into `sum` or `max`.

</details>

---

# 6. Decorators and Context Managers

## Q1. What is a decorator?

A function that **wraps another function to add behaviour** (logging, timing, retries) **without changing its code**.

**Example – retry decorator (very relevant for APIs and DB calls):**

```python
import functools
import time

def retry(times=3, delay=2):
    def decorator(func):
        @functools.wraps(func)            # keeps the original function's name / docstring
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == times:
                        raise
                    print(f"Attempt {attempt} failed: {e}. Retrying...")
                    time.sleep(delay * attempt)
        return wrapper
    return decorator

@retry(times=3, delay=2)
def fetch_students():
    ...
```

**Example – timing decorator:**

```python
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.2f}s")
        return result
    return wrapper
```

> `@timer` above a function is the same as writing `func = timer(func)`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a decorator is a function that wraps another function to add behaviour, like logging, timing or retries, without changing the original function's code.

It works using closures. The decorator takes a function, defines a wrapper that runs extra logic around the call, and returns that wrapper. Writing `@timer` above a function is the same as writing `func = timer(func)`. I also use `functools.wraps` so the original name and docstring are kept.

As a Data Engineer, a retry decorator is very useful. I put it on API or database calls, so if a call fails because of a temporary issue, it retries a few times with a delay before finally raising the error.

</details>

---

## Q2. What is a context manager? (`with` statement)

It **sets something up and always cleans it up**, even if an error happens – closing files, DB connections, releasing locks.

```python
with open("data.csv") as f:     # file is closed automatically, even on error
    data = f.read()
```

**Your own context manager:**

```python
from contextlib import contextmanager

@contextmanager
def db_connection(conn_string):
    conn = connect(conn_string)
    try:
        yield conn
    finally:
        conn.close()            # always runs

with db_connection("postgresql://...") as conn:
    conn.execute("SELECT 1")
```

Class-based version: implement `__enter__` and `__exit__`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a context manager sets something up and guarantees that it is cleaned up afterwards, even if an error happens. I use it with the `with` statement.

The most common example is `with open(...)`. The file is closed automatically when the block ends, even if an exception occurs inside it.

I can also write my own, either as a class with `__enter__` and `__exit__`, or more simply with the `contextmanager` decorator, using `try` and `finally` around a `yield`.

In my pipelines I use this for database connections, so the connection is always closed and never left hanging, even when a query fails.

</details>

---

# 7. OOP – Object-Oriented Programming

## Q1. Class, object, `__init__` and `self`

- **Class** – a blueprint.
- **Object** – an instance created from the class.
- **`__init__`** – the constructor-like method that sets up a new object.
- **`self`** – refers to the current object.

```python
class Pipeline:
    def __init__(self, name, source):
        self.name = name
        self.source = source

    def run(self):
        print(f"Running {self.name} from {self.source}")

p = Pipeline("student_etl", "mysql")
p.run()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a class is a blueprint and an object is an instance created from that blueprint.

The `__init__` method runs when a new object is created and sets up its initial data. `self` refers to the current object, so through `self` each object keeps its own values and can call its own methods.

As a Data Engineer, I could create a `Pipeline` class with a name and a source, and a `run` method. Then each pipeline, like a student ETL from MySQL, is a separate object with its own settings, while all of them share the same code.

</details>

---

## Q2. The four pillars of OOP

| Pillar            | Simple meaning                                      | Data engineering example                              |
| ----------------- | --------------------------------------------------- | ----------------------------------------------------- |
| **Encapsulation** | Keep data and methods together; hide internals      | `DBClient` hides connection details behind `query()`  |
| **Abstraction**   | Show *what* it does, hide *how*                     | Callers just call `extract()`                         |
| **Inheritance**   | A child class reuses a parent class                 | `CSVExtractor` and `APIExtractor` inherit `BaseExtractor` |
| **Polymorphism**  | Same method name, different behaviour               | Each extractor has its own `extract()`                |

```python
from abc import ABC, abstractmethod

class BaseExtractor(ABC):
    @abstractmethod
    def extract(self):
        ...

class CSVExtractor(BaseExtractor):
    def extract(self):
        return "rows from CSV"

class APIExtractor(BaseExtractor):
    def extract(self):
        return "rows from API"

for extractor in [CSVExtractor(), APIExtractor()]:
    print(extractor.extract())     # polymorphism – same call, different behaviour
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the four pillars of OOP are encapsulation, abstraction, inheritance and polymorphism.

Encapsulation means keeping data and methods together and hiding internal details, like a `DBClient` that hides connection details behind a `query` method. Abstraction means showing what something does and hiding how, so the caller just calls `extract`. Inheritance means a child class reuses a parent class, and polymorphism means the same method name behaves differently in different classes.

In pipelines, I can define a `BaseExtractor` with an abstract `extract` method, and then a CSV extractor and an API extractor that each implement it. The pipeline calls `extract` on each one without caring about the source, which makes adding new sources easy.

</details>

---

## Q3. Instance method vs `@classmethod` vs `@staticmethod`

| Type             | First argument | Can access                  | Typical use                            |
| ---------------- | -------------- | --------------------------- | -------------------------------------- |
| Instance method  | `self`         | Object and class data       | Normal behaviour of an object          |
| `@classmethod`   | `cls`          | Class data, not one object  | Alternative constructors (`from_config`) |
| `@staticmethod`  | none           | Neither                     | Helper function that belongs in the class |

```python
class Pipeline:
    def __init__(self, name):
        self.name = name

    @classmethod
    def from_config(cls, config: dict):
        return cls(config["name"])

    @staticmethod
    def is_valid_table(name: str) -> bool:
        return name.isidentifier()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the difference is what the method receives first. An instance method gets `self`, the object. A class method gets `cls`, the class. A static method gets nothing automatically.

I use instance methods for normal behaviour that needs the object's data. I use a class method mainly as an alternative constructor, for example `from_config`, which builds a pipeline object from a config dictionary. And I use a static method for a helper that belongs in the class logically but doesn't need object or class data, like checking whether a table name is valid.

This keeps related logic together inside the class.

</details>

---

## Q4. Encapsulation in Python – private variables

Python has no true private; it uses **naming conventions**:

- `_name` – "internal, please don't use from outside".
- `__name` – name mangling (`_ClassName__name`), harder to access accidentally.

`@property` lets you add validation while still using attribute syntax:

```python
class Account:
    def __init__(self, balance):
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python has no truly private variables. It relies on naming conventions.

A single underscore, like `_balance`, means this is internal and should not be used from outside. A double underscore triggers name mangling, where Python renames the attribute to include the class name, so it is harder to access by accident.

To control access properly, I use `@property`. It keeps normal attribute-style access but lets me add validation in a setter, for example raising an error if someone sets a negative balance.

In pipeline classes this helps protect important values from being changed incorrectly.

</details>

---

## Q5. Dunder (magic) methods

Special methods with double underscores that let your class work with Python's built-in syntax.

| Method       | Used by                     |
| ------------ | --------------------------- |
| `__init__`   | Creating an object          |
| `__str__`    | `print(obj)` – user-friendly text |
| `__repr__`   | Developer view in console / logs  |
| `__len__`    | `len(obj)`                  |
| `__eq__`     | `obj1 == obj2`              |
| `__iter__`   | `for x in obj`              |
| `__enter__` / `__exit__` | `with obj:`     |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, dunder or magic methods are special methods with double underscores on both sides, and they let my own classes work with Python's built-in syntax.

For example, `__init__` runs when the object is created, `__str__` controls what `print` shows, `__repr__` gives a developer-friendly view in logs and the console, `__len__` makes `len` work, `__eq__` defines what `==` means, `__iter__` lets me loop over the object, and `__enter__` and `__exit__` make it usable in a `with` statement.

As a Data Engineer, I find `__repr__` useful so objects print clearly in logs, and `__enter__` and `__exit__` useful for building my own connection handlers.

</details>

---

## Q6. What is a dataclass?

A decorator that **auto-generates `__init__`, `__repr__` and `__eq__`** for classes that mainly hold data.

```python
from dataclasses import dataclass

@dataclass
class Student:
    student_id: int
    name: str
    city: str = "Unknown"

s = Student(101, "Rahul")
print(s)   # Student(student_id=101, name='Rahul', city='Unknown')
```

Great for config objects and records in pipelines.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a dataclass is a class marked with the `@dataclass` decorator, and Python automatically generates its `__init__`, `__repr__` and `__eq__` methods. It's meant for classes that mainly hold data.

I just declare the fields with type hints and optional default values, and Python writes the boilerplate for me. Printing the object also gives clear, readable output.

In pipelines, dataclasses are great for config objects and records, for example a `Student` record or a job config with source, target and batch size. It keeps the code short, typed and easier to read than passing plain dictionaries around.

</details>

---

## Q7. Multiple inheritance and MRO

A class can inherit from several parents. Python decides which parent's method to use with the **MRO (Method Resolution Order)** – left to right, see it with `ClassName.__mro__`. `super()` follows the MRO.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, multiple inheritance means a class can inherit from more than one parent class.

When two parents have a method with the same name, Python needs a rule to decide which one to use. That rule is the MRO, the Method Resolution Order. It searches the parents left to right, in the order they are listed, and I can see the exact order with `ClassName.__mro__`. `super()` also follows this order.

In practice I use multiple inheritance carefully, because deep or tangled hierarchies make code hard to follow.

</details>

---

# 8. Exception Handling

## Q1. `try / except / else / finally`

```python
try:
    df = read_source()             # code that might fail
except FileNotFoundError:
    log.error("Source file missing")
    raise
except ValueError as e:
    log.error(f"Bad data: {e}")
else:
    load(df)                       # runs only if NO exception
finally:
    close_connections()            # ALWAYS runs
```

| Block     | When it runs                        |
| --------- | ----------------------------------- |
| `try`     | Always – the risky code             |
| `except`  | Only if a matching error occurs     |
| `else`    | Only if no error occurred           |
| `finally` | Always – for cleanup                |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `try`, `except`, `else` and `finally` together give full control over error handling.

The `try` block holds the risky code. `except` runs only if a matching error occurs, and I can have separate `except` blocks for different errors. `else` runs only if no error happened, and `finally` always runs, whether there was an error or not.

In a pipeline, I put the source read in `try`, handle errors like a missing file or bad data in `except` and log them, do the load in `else` so it only happens when the read succeeded, and close connections in `finally` so resources are always released.

</details>

---

## Q2. Custom exceptions

```python
class DataValidationError(Exception):
    """Raised when incoming data fails validation rules."""

def validate(row):
    if row.get("student_id") is None:
        raise DataValidationError(f"Missing student_id: {row}")
```

**Why:** callers can catch your specific error and handle it differently from system errors.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a custom exception is my own error class, created by inheriting from `Exception`, with a meaningful name for a specific problem.

The benefit is that callers can catch my specific error and handle it differently from system errors like a network failure.

As a Data Engineer, I would create something like a `DataValidationError` and raise it when a record fails a rule, for example a missing student ID. Then the pipeline can catch that error and deal with the bad record, for example log it or set it aside, while real system errors still stop the job.

</details>

---

## Q3. Best practices

- Catch **specific** exceptions, not a bare `except:`.
- Never silently swallow errors (`except: pass`).
- Log with `logging.exception(...)` to keep the traceback.
- Re-`raise` after logging so the scheduler marks the job as failed.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, good exception handling means errors are caught specifically, never hidden, and always visible.

I always catch specific exceptions instead of a bare `except`, because a bare except can hide real bugs. I never silently swallow errors with `except: pass`. When I log an error, I use `logging.exception` so the full traceback is kept.

Most importantly in data pipelines, after logging I re-raise the error. That way the scheduler marks the job as failed, instead of the job showing success while the data is actually wrong or incomplete.

</details>

---

# 9. File Handling – CSV and JSON

## Q1. File modes

| Mode  | Meaning                               |
| ----- | ------------------------------------- |
| `"r"` | Read (default)                        |
| `"w"` | Write – **overwrites** the file       |
| `"a"` | Append to the end                     |
| `"x"` | Create – fails if the file exists     |
| `"b"` | Binary (`"rb"`, `"wb"`)               |

---

## Q2. Read a large file without loading it all

```python
with open("big.log") as f:
    for line in f:              # reads one line at a time
        if "ERROR" in line:
            print(line.strip())
```

`f.read()` loads the whole file; `f.readlines()` loads all lines as a list – avoid both for huge files.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the right way to read a large file is to loop over the file object directly, because Python then reads it one line at a time instead of loading everything into memory.

I avoid `f.read()`, which loads the whole file as one string, and `f.readlines()`, which loads all lines into a list. For a multi-gigabyte file, both can run out of memory.

For example, when scanning a big log file for errors, I loop line by line inside a `with` block. If I need to load the data into a database, I combine this with a generator that yields batches, so memory stays constant.

</details>

---

## Q3. CSV and JSON

```python
import csv
import json

# CSV -> list of dicts
with open("students.csv", newline="") as f:
    rows = list(csv.DictReader(f))

# Write CSV
with open("out.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["id", "name"])
    writer.writeheader()
    writer.writerows([{"id": 1, "name": "Rahul"}])

# JSON
with open("config.json") as f:
    config = json.load(f)            # file -> dict
data = json.loads('{"id": 1}')       # string -> dict
text = json.dumps(config, indent=2)  # dict -> string
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python has built-in `csv` and `json` modules for these formats.

For CSV, I use `csv.DictReader`, which gives each row as a dictionary with the column names as keys, and `csv.DictWriter` to write rows with a header. I open the file with `newline=""` to avoid extra blank lines.

For JSON, `json.load` reads a file into a dict, `json.loads` reads a string into a dict, and `json.dumps` turns a dict back into a string.

In pipelines, these are handy for config files and small or medium files. For large data or heavy transformations, I would move to Pandas or PySpark.

</details>

---

# 10. Memory, Copying and the GIL

## Q1. Shallow copy vs Deep copy

```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)       # new outer list, SAME inner lists
deep = copy.deepcopy(original)      # everything copied

original[0].append(99)
shallow[0]   # [1, 2, 99]  ← affected
deep[0]      # [1, 2]      ← independent
```

- **Assignment** (`b = a`) – no copy at all, same object.
- **Shallow copy** – copies the container, shares the nested objects.
- **Deep copy** – copies everything recursively.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a shallow copy creates a new outer container but still shares the nested objects inside it, while a deep copy copies everything recursively, so the copy is fully independent. And plain assignment, `b = a`, makes no copy at all; both names point to the same object.

For example, with a list of lists, if I shallow copy it and then change an inner list in the original, the copy changes too. With `copy.deepcopy`, it doesn't.

As a Data Engineer, I use a deep copy when I need to modify a nested config or a nested JSON record without affecting the original.

</details>

---

## Q2. How does Python manage memory?

- All objects live in a **private heap** managed by Python.
- **Reference counting** – each object tracks how many names point to it; at 0 it's freed immediately.
- **Garbage collector** – periodically cleans up **reference cycles** (A → B → A) that reference counting can't free.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Python manages memory automatically. All objects live in a private heap that Python manages itself.

The main mechanism is reference counting. Every object keeps a count of how many references point to it, and when that count drops to zero, the memory is freed immediately.

But reference counting can't handle reference cycles, where object A points to B and B points back to A. For that, Python has a garbage collector that runs periodically and cleans up those cycles.

In pipelines, this is why I don't hold large data in memory longer than needed, and process data in batches instead of one big list.

</details>

---

## Q3. What is the GIL?

The **Global Interpreter Lock** lets only **one thread run Python bytecode at a time** in a process (in standard CPython).

- **CPU-bound work** (heavy calculations) → threads don't run in parallel → use **multiprocessing**.
- **I/O-bound work** (API calls, DB queries, file reads) → threads still help, because the GIL is released while waiting.

> Python 3.13+ has an optional experimental "free-threaded" build without the GIL, but the standard build still has it.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the GIL, or Global Interpreter Lock, is a lock in standard CPython that allows only one thread to run Python bytecode at a time within a process.

So for CPU-bound work, like heavy calculations, threads don't give real parallelism, and I use multiprocessing instead. For I/O-bound work, like API calls, database queries or file reads, threads still help, because the GIL is released while a thread is waiting.

Python 3.13 has an optional experimental free-threaded build without the GIL, but the standard build still has it. Since a lot of pipeline work is waiting on APIs and databases, threads are often enough.

</details>

---

# 11. Threading vs Multiprocessing vs Asyncio

| Approach            | Best for                      | How it works                          | Example                              |
| ------------------- | ----------------------------- | ------------------------------------- | ------------------------------------ |
| **Threading**       | I/O-bound tasks               | Many threads, one process (shares the GIL) | Download 100 files from S3      |
| **Multiprocessing** | CPU-bound tasks               | Separate processes, each with its own GIL | Parse / transform large files    |
| **Asyncio**         | Very many I/O tasks           | One thread, event loop, `async/await` | Call 1,000 API endpoints             |

**Easiest way – `concurrent.futures`:**

```python
from concurrent.futures import ThreadPoolExecutor

def fetch(url):
    return requests.get(url, timeout=30).json()

with ThreadPoolExecutor(max_workers=10) as pool:
    results = list(pool.map(fetch, urls))       # 10 API calls at a time
```

Swap `ThreadPoolExecutor` for `ProcessPoolExecutor` for CPU-heavy work.

> **Simple line:** "Waiting on network or disk → threads or asyncio. Heavy calculation → multiprocessing. Really big data → PySpark."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the choice depends on whether the work is I/O-bound or CPU-bound. Threading and asyncio are for tasks that wait on network or disk, and multiprocessing is for heavy calculations.

Threading runs many threads in one process sharing the GIL, which is fine because the GIL is released while waiting, so it suits jobs like downloading many files from S3. Asyncio uses a single thread with an event loop and `async` and `await`, and scales to a very large number of I/O tasks, like calling a thousand API endpoints. Multiprocessing runs separate processes, each with its own GIL, so it gives true parallelism for CPU-heavy parsing or transformations.

The easiest way in practice is `concurrent.futures`: `ThreadPoolExecutor` for, say, ten API calls at a time, and `ProcessPoolExecutor` for CPU-heavy work. And if the data is really big, I move to PySpark.

</details>

---

# 12. Modules, Packages and Environments

## Q1. Module vs Package vs Library

- **Module** – one `.py` file.
- **Package** – a folder of modules (traditionally with `__init__.py`).
- **Library** – a collection of packages you install (e.g. `pandas`).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a module is a single `.py` file, a package is a folder of modules, traditionally with an `__init__.py` file, and a library is a collection of packages that I install, like `pandas`.

In a data engineering project, organising code this way keeps it reusable. For example, I would keep extract, transform and load logic in separate modules inside a package and import them into the main pipeline script, while external libraries are installed with pip and listed in a requirements file.

</details>

---

## Q2. What does `if __name__ == "__main__":` do?

Code under it runs **only when the file is executed directly**, not when it's imported by another file.

```python
def main():
    run_pipeline()

if __name__ == "__main__":
    main()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, every Python file has a built-in variable called `__name__`. When I run the file directly, it is set to `"__main__"`, but when the file is imported by another file, it is set to the module's name.

So the code under `if __name__ == "__main__"` runs only when the file is executed directly, not when it is imported.

In my pipelines, I put the logic in functions and call `main()` under this check. That way I can run the script as a job, but I can also import its functions into tests or other modules without accidentally triggering the whole pipeline.

</details>

---

## Q3. Virtual environments and dependencies

A **virtual environment** gives each project its own isolated set of packages, so versions don't clash.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pandas requests
pip freeze > requirements.txt      # pin exact versions
pip install -r requirements.txt    # recreate on another machine
```

Newer tools: `poetry`, `uv`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a virtual environment gives each project its own isolated set of Python packages, so different projects can use different versions without clashing.

I create one with `python -m venv`, activate it, and install what the project needs with pip. Then I use `pip freeze` to write a `requirements.txt` with exact versions, so anyone else, or a server, can recreate the same environment with `pip install -r`.

This is important in data engineering because a pipeline that works on my machine must behave the same wherever it is deployed. Newer tools like `poetry` and `uv` make this even easier.

</details>

---

# 13. Python for Data Engineering

## Q1. Call a REST API safely

```python
import requests

response = requests.get(
    "https://api.example.com/students",
    params={"page": 1},
    headers={"Authorization": f"Bearer {token}"},
    timeout=30,                         # never call without a timeout
)
response.raise_for_status()             # raise on 4xx / 5xx
data = response.json()
```

Pagination and retries: see [ETL file → API pagination and rate limits](Data_Engineering_ETL_Pipelines_Interview_QA.md#q3-handle-api-pagination).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, calling an API safely means the call can never hang forever and errors are never silently ignored.

I use the `requests` library and always pass a `timeout`, because without it a stuck call can block the whole pipeline. I pass query values through `params` and the auth token in the headers, and then call `raise_for_status`, so any 4xx or 5xx response raises an error instead of being treated as valid data. Only then do I parse the JSON.

On top of this, in real pipelines I handle pagination to fetch all pages, and add retries for temporary failures and rate limits.

</details>

---

## Q2. Read and write files in S3 with boto3

```python
import boto3

s3 = boto3.client("s3")

# Upload / download
s3.upload_file("local.csv", "my-bucket", "raw/students/students.csv")
s3.download_file("my-bucket", "raw/students/students.csv", "local.csv")

# Read directly into memory
obj = s3.get_object(Bucket="my-bucket", Key="raw/students/students.csv")
text = obj["Body"].read().decode("utf-8")

# List files (use a paginator – list_objects_v2 returns max 1,000 keys per call)
paginator = s3.get_paginator("list_objects_v2")
for page in paginator.paginate(Bucket="my-bucket", Prefix="raw/students/"):
    for item in page.get("Contents", []):
        print(item["Key"])
```

Credentials come from the **IAM role** (Glue, Lambda, EC2) – never hard-coded.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, boto3 is the AWS SDK for Python, and I use its S3 client to move files between my code and S3.

I use `upload_file` and `download_file` for whole files, and `get_object` when I want to read the content directly into memory. For listing files, I use a paginator, because `list_objects_v2` returns at most a thousand keys per call, and without pagination I would silently miss files.

For security, I never hard-code credentials. In AWS Glue, Lambda or EC2, the code picks up permissions from the IAM role, which is safer and easier to manage.

</details>

---

## Q3. Connect to a database

```python
from sqlalchemy import create_engine, text
import pandas as pd

engine = create_engine("postgresql+psycopg2://user:password@host:5432/dbname")

with engine.connect() as conn:
    result = conn.execute(
        text("SELECT * FROM students WHERE city = :city"),
        {"city": "Pune"},                       # parameterised – prevents SQL injection
    )
    rows = result.fetchall()

df = pd.read_sql("SELECT * FROM students", engine)
```

> **Never** build SQL with f-strings from user input – use parameters.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a common way to connect to a database in Python is SQLAlchemy. I create an engine from a connection string, then open a connection inside a `with` block so it is closed automatically.

The most important point is to always use parameterised queries. I pass values like the city as parameters instead of building the SQL with f-strings, which prevents SQL injection.

If I need the result as a DataFrame for transformations, I use `pd.read_sql` with the same engine. And in real pipelines, the password for the connection string comes from a secrets manager, not from the code.

</details>

---

## Q4. Logging instead of print

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s - %(message)s",
)
log = logging.getLogger("student_etl")

log.info("Extracted %d rows", 1000)
log.warning("5 rows had missing email")
log.error("Load failed")
```

Levels: `DEBUG < INFO < WARNING < ERROR < CRITICAL`. Logs go to CloudWatch in Glue / Lambda.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, logging is the proper way to record what a pipeline is doing, instead of using `print`.

With the `logging` module I configure the format once, with timestamp, level and logger name, and then use levels: DEBUG, INFO, WARNING, ERROR and CRITICAL. This lets me control how much detail is shown and filter logs by severity.

As a Data Engineer, I log key events like how many rows were extracted, warnings like rows with a missing email, and errors when a load fails. In AWS Glue or Lambda these logs go to CloudWatch, so when a job fails I can trace exactly what happened.

</details>

---

## Q5. Secrets and configuration

```python
import os
import json
import boto3

db_host = os.environ["DB_HOST"]                   # from environment variables

secret = boto3.client("secretsmanager").get_secret_value(SecretId="prod/db")
creds = json.loads(secret["SecretString"])        # from AWS Secrets Manager
```

Never commit passwords or keys to Git.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, secrets like passwords and API keys must never be hard-coded or committed to Git.

For normal configuration, like the database host, I read values from environment variables using `os.environ`. For real secrets, like database credentials, I fetch them at runtime from AWS Secrets Manager using boto3 and parse the JSON secret string.

This keeps the same code working across environments with just different configuration, and credentials can be changed without touching the code.

</details>

---

## Q6. Dates and times

```python
from datetime import datetime, timedelta, timezone

now = datetime.now(timezone.utc)                    # always store UTC
yesterday = now - timedelta(days=1)
text = now.strftime("%Y-%m-%d %H:%M:%S")            # datetime -> string
parsed = datetime.strptime("2026-12-06", "%Y-%m-%d")  # string -> datetime
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the `datetime` module handles dates and times in Python, and the golden rule is to always store timestamps in UTC.

I use `datetime.now` with the UTC timezone for the current time, `timedelta` for date maths like getting yesterday, `strftime` to turn a datetime into a formatted string, and `strptime` to parse a string into a datetime.

As a Data Engineer, this comes up all the time, for example working out yesterday's date for an incremental load. Storing in UTC avoids confusion when source systems are in different time zones.

</details>

---

# 14. Coding Questions

## Q1. Reverse a string

```python
s = "python"
s[::-1]                     # 'nohtyp'
"".join(reversed(s))        # 'nohtyp'
```

## Q2. Check palindrome

```python
def is_palindrome(s):
    clean = "".join(ch.lower() for ch in s if ch.isalnum())
    return clean == clean[::-1]

is_palindrome("Madam")   # True
```

## Q3. Count frequency of words / characters

```python
from collections import Counter

text = "data engineer data pipeline data"
counts = Counter(text.split())
counts.most_common(2)     # [('data', 3), ('engineer', 1)]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest way is to split the text into words and pass them to `Counter` from `collections`, which counts every item in one pass. Then `most_common` gives me the top words directly. Without `Counter`, I would loop and update a dictionary.

The time complexity is O(n), because each word is processed once, and the extra space is for the unique words.

</details>

## Q4. Find duplicates in a list

```python
from collections import Counter

nums = [1, 2, 3, 2, 4, 1]
[x for x, c in Counter(nums).items() if c > 1]    # [1, 2]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest approach is to count every item with `Counter`, and then keep the items whose count is greater than one, using a list comprehension.

This is O(n) time, because counting is one pass and the filter is one pass over the unique items. A nested loop comparing every pair would be O(n²), so the hashing approach is much better for large lists.

</details>

## Q5. Remove duplicates but keep order

```python
nums = [3, 1, 3, 2, 1]
list(dict.fromkeys(nums))     # [3, 1, 2]
# list(set(nums)) removes duplicates but loses the order
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the cleanest way is `dict.fromkeys` on the list and then converting it back to a list. Dict keys are unique and dicts keep insertion order, so the first occurrence of each value stays in place.

This is O(n) time. I would also point out that `set` removes duplicates too, but it loses the order, which matters when the order of records is meaningful.

</details>

## Q6. Second largest number

```python
def second_largest(nums):
    unique = sorted(set(nums))
    return unique[-2] if len(unique) >= 2 else None

second_largest([10, 20, 20, 5])   # 10
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest approach is to convert the list to a set to remove duplicates, sort it, and take the second-last value. If there are fewer than two unique values, I return `None`.

Because of the sort, this is O(n log n). If the interviewer wants better, I can do a single pass that tracks the largest and second-largest values, which is O(n) time and O(1) space.

</details>

## Q7. Flatten a nested list

```python
def flatten(items):
    result = []
    for item in items:
        if isinstance(item, list):
            result.extend(flatten(item))     # recursion for deeper levels
        else:
            result.append(item)
    return result

flatten([1, [2, [3, 4]], 5])   # [1, 2, 3, 4, 5]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest approach is recursion. I loop over the items; if an item is itself a list, I call the same function on it and extend the result, otherwise I append the item.

This handles any depth of nesting, and the work is roughly linear in the total number of elements. For extremely deep nesting, I would mention Python's recursion limit and switch to a loop with an explicit stack.

</details>

## Q8. Check anagrams

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a.lower()) == Counter(b.lower())

is_anagram("listen", "silent")   # True
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, two words are anagrams if they have exactly the same characters with the same counts. So I lowercase both strings, build a `Counter` for each, and compare the two counters.

This is O(n) time. Another option is to compare the sorted strings, which is simple but O(n log n). If needed, I would also remove spaces before comparing.

</details>

## Q9. Two Sum – indices of two numbers that add up to a target

```python
def two_sum(nums, target):
    seen = {}                          # value -> index
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i

two_sum([2, 7, 11, 15], 9)   # [0, 1]
```

**Explain it:** one pass with a dict → O(n) instead of checking every pair O(n²).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the efficient approach uses a dictionary that maps each value I have seen to its index. As I loop through the list, for each number I check whether `target - n` is already in the dictionary. If it is, I return both indices; otherwise I store the current number and its index.

This is a single pass, so O(n) time and O(n) space, instead of O(n²) for checking every pair.

</details>

## Q10. Fibonacci with a generator

```python
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

list(fibonacci(7))   # [0, 1, 1, 2, 3, 5, 8]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a generator is a natural fit here. I keep two variables starting at 0 and 1, and in a loop I yield the current value and then move both forward, so the next value is the sum of the previous two.

It is O(n) time and O(1) memory, because values are produced one at a time instead of storing the whole sequence. The caller can wrap it in `list` if it needs all the values.

</details>

## Q11. Find the missing number in 1..n

```python
def missing_number(nums, n):
    return n * (n + 1) // 2 - sum(nums)

missing_number([1, 2, 4, 5], 5)   # 3
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest approach uses the formula for the sum of 1 to n, which is n times n plus one, divided by two. I subtract the actual sum of the list from this expected sum, and the difference is the missing number.

This is O(n) time and O(1) extra space, which is better than sorting or building a set. It works when exactly one number is missing.

</details>

## Q12. Split a list into chunks (batching)

```python
def chunks(items, size):
    for i in range(0, len(items), size):
        yield items[i:i + size]

list(chunks([1, 2, 3, 4, 5], 2))   # [[1, 2], [3, 4], [5]]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the clean way is a generator. I loop with `range` using a step equal to the chunk size, and yield the slice from `i` to `i + size` each time. The last chunk is simply smaller if the items don't divide evenly.

It is O(n) overall, and since it yields one chunk at a time, it's the same pattern used for batching rows into bulk database inserts or API calls.

</details>

## Q13. Merge two dicts – sum values for common keys

```python
from collections import Counter

a = {"pune": 10, "mumbai": 5}
b = {"pune": 3, "delhi": 7}
dict(Counter(a) + Counter(b))    # {'pune': 13, 'mumbai': 5, 'delhi': 7}
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the shortest way is to convert both dictionaries to `Counter` objects and add them. Counter addition sums the values for common keys and keeps keys that exist in only one dict, and then I convert the result back to a normal dict.

This is O(n + m) time. One thing to mention is that Counter addition drops keys whose total is zero or negative, so in that case I would loop and add values with `get` and a default of zero.

</details>

## Q14. Group records by a key

```python
from collections import defaultdict

rows = [
    {"city": "Pune", "name": "Rahul"},
    {"city": "Mumbai", "name": "Amit"},
    {"city": "Pune", "name": "Priya"},
]

by_city = defaultdict(list)
for row in rows:
    by_city[row["city"]].append(row["name"])
# {'Pune': ['Rahul', 'Priya'], 'Mumbai': ['Amit']}
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the cleanest approach is a `defaultdict` of lists. I loop over the records once and append each name to the list for its city. Because of `defaultdict`, I don't need to check whether the key already exists.

This is O(n) time and O(n) space. It's the plain-Python version of a SQL GROUP BY, and for large data I would do the same with a Pandas or Spark group by.

</details>

## Q15. Keep the latest record per ID (deduplication)

```python
rows = [
    {"id": 1, "city": "Mumbai", "updated_at": "2025-01-01"},
    {"id": 1, "city": "Pune",   "updated_at": "2025-06-01"},
    {"id": 2, "city": "Delhi",  "updated_at": "2025-03-01"},
]

latest = {}
for row in rows:
    current = latest.get(row["id"])
    if current is None or row["updated_at"] > current["updated_at"]:
        latest[row["id"]] = row

list(latest.values())   # id 1 -> Pune, id 2 -> Delhi
```

(ISO date strings compare correctly as text; otherwise convert to `datetime` first.)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I keep a dictionary keyed by ID that holds the latest record seen so far. For each row, if the ID is new, or the row's `updated_at` is newer than the stored one, I replace it. At the end, the dictionary values are the deduplicated records.

This is a single pass, so O(n) time. ISO date strings compare correctly as text; otherwise I convert to datetime first. It's the Python version of a ROW_NUMBER deduplication in SQL.

</details>

## Q16. Count vowels

```python
sum(1 for ch in "Data Engineer".lower() if ch in "aeiou")   # 6
```

---

# 15. Tricky Output Questions

**1. Mutable default argument**

```python
def f(x, items=[]):
    items.append(x)
    return items
print(f(1), f(2))
```

<details><summary>Answer</summary>

`[1, 2] [1, 2]` – the same default list is reused, and both calls return that one list. Fix: `items=None`.

</details>

**2. List multiplication with nested lists**

```python
grid = [[0] * 3] * 3
grid[0][0] = 1
print(grid)
```

<details><summary>Answer</summary>

`[[1, 0, 0], [1, 0, 0], [1, 0, 0]]` – all three rows are the **same** inner list. Fix: `[[0] * 3 for _ in range(3)]`.

</details>

**3. Late binding in closures**

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])
```

<details><summary>Answer</summary>

`[2, 2, 2]` – each lambda looks up `i` when called, after the loop ended. Fix: `lambda i=i: i`.

</details>

**4. `is` with small integers**

```python
a = 256; b = 256
print(a is b)
x = 1000; y = int("1000")
print(x is y)
```

<details><summary>Answer</summary>

`True`, then `False`. CPython caches small integers (-5 to 256), so they are the same object; larger numbers created at runtime are different objects. **Always use `==` to compare values.**

</details>

**5. Modifying a list while looping**

```python
nums = [1, 2, 2, 3]
for n in nums:
    if n == 2:
        nums.remove(n)
print(nums)
```

<details><summary>Answer</summary>

`[1, 2, 3]` – removing shifts items, so the loop skips the second `2`. Fix: `nums = [n for n in nums if n != 2]`.

</details>

**6. `sort()` returns None**

```python
nums = [3, 1, 2]
result = nums.sort()
print(result)
```

<details><summary>Answer</summary>

`None` – `sort()` sorts in place. Use `sorted(nums)` to get a new list.

</details>

---

# 16. Quick Revision – Cheat Sheet

| Question                          | One-line answer                                                        |
| --------------------------------- | ---------------------------------------------------------------------- |
| List vs Tuple                     | List is mutable; tuple is immutable, hashable, slightly faster         |
| Mutable vs Immutable              | list/dict/set change in place; int/str/tuple can't                     |
| `is` vs `==`                      | Same object vs same value                                              |
| `*args` / `**kwargs`              | Extra positional args (tuple) / keyword args (dict)                    |
| Mutable default argument          | Default is created once – use `None`                                   |
| Generator                         | Function with `yield` – produces values lazily, saves memory           |
| Decorator                         | Wraps a function to add behaviour (retry, log, timing)                 |
| Context manager                   | `with` – guaranteed setup and cleanup                                  |
| Shallow vs Deep copy              | Shares nested objects vs copies everything                             |
| GIL                               | One thread runs Python bytecode at a time                              |
| Threading vs Multiprocessing      | I/O-bound vs CPU-bound                                                 |
| `@classmethod` vs `@staticmethod` | Gets the class (`cls`) vs gets nothing                                 |
| `__name__ == "__main__"`          | Run only when executed directly, not on import                         |
| `append` vs `extend`              | Add one item vs add all items of an iterable                           |
| `sort()` vs `sorted()`            | In place (returns None) vs returns new list                            |
| Memory management                 | Private heap + reference counting + garbage collector for cycles       |
| Remove duplicates keeping order   | `list(dict.fromkeys(items))`                                           |
| Read huge file                    | Loop over the file object line by line, or a generator in batches      |

---

# 17. Mock Test (Self-Check)

**1. Which of these can be used as a dictionary key?**
a) `[1, 2]`  b) `{1, 2}`  c) `(1, 2)`  d) `{"a": 1}`

<details><summary>Answer</summary>

**c) `(1, 2)`** – a tuple is immutable and hashable. Lists, sets and dicts are mutable.

</details>

**2. You need to call 500 slow APIs in a Python ETL job. What's the best simple choice?**
a) Multiprocessing  b) A ThreadPoolExecutor  c) A bigger CPU  d) Recursion

<details><summary>Answer</summary>

**b) ThreadPoolExecutor** – API calls are I/O-bound; threads run while others wait on the network.

</details>

**3. What is the main benefit of a generator when reading a 20 GB file?**
a) Faster CPU  b) It only keeps one item / batch in memory at a time  c) Automatic retries  d) It sorts the data

<details><summary>Answer</summary>

**b) It keeps only one item / batch in memory at a time.**

</details>

**4. Which block always runs, whether or not an exception occurred?**
a) `try`  b) `except`  c) `else`  d) `finally`

<details><summary>Answer</summary>

**d) `finally`.**

</details>

**5. What does `copy.copy()` do with a list of lists?**
a) Copies everything  b) Copies the outer list, shares inner lists  c) Nothing  d) Converts to a tuple

<details><summary>Answer</summary>

**b) Copies the outer list but shares the inner lists** – use `copy.deepcopy()` for a full copy.

</details>
