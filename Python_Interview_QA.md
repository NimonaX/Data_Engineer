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

---

## Q2. Interpreted, dynamically typed – what do these mean?

- **Interpreted:** code is run line by line by the Python interpreter (it's first compiled to bytecode, `.pyc`, then executed by the Python Virtual Machine). No separate compile step for you.
- **Dynamically typed:** you don't declare types; the type is decided at runtime and a variable can point to different types.

```python
x = 10        # int
x = "ten"     # now str – allowed
```

- **Strongly typed:** Python won't silently mix types – `"10" + 5` raises `TypeError`.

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

---

## Q5. What is PEP 8?

Python's **official style guide** – 4-space indentation, `snake_case` for variables and functions, `PascalCase` for classes, `UPPER_CASE` for constants, max line length ~79–99. Tools like `black`, `flake8` and `ruff` enforce it.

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

---

## Q2. List vs Tuple – why use a tuple?

- Tuples are **immutable** → safe from accidental changes.
- Tuples are **hashable** (if their items are) → can be dict keys / set items.
- Slightly **faster and smaller** in memory.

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

---

## Q3. Lambda functions

A small **anonymous one-line function**.

```python
square = lambda x: x * x

students = [("Rahul", 85), ("Amit", 92)]
sorted(students, key=lambda s: s[1], reverse=True)   # sort by marks
```

Use for short throwaway functions (sorting keys, `map`, `filter`). Anything longer → a normal `def`.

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

---

## Q7. Type hints

```python
def total_amount(amounts: list[float], tax: float = 0.18) -> float:
    return sum(amounts) * (1 + tax)
```

Hints **don't change how code runs** – they help readability, IDEs and tools like `mypy` catch bugs early.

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

---

## Q3. `return` vs `yield`

| `return`                        | `yield`                                     |
| ------------------------------- | ------------------------------------------- |
| Ends the function               | Pauses the function, resumes on next call   |
| Sends back one value            | Produces a series of values                 |
| Builds the full result in memory | Produces values lazily (memory-efficient)  |

---

## Q4. Generator expression vs list comprehension

```python
total = sum(x * x for x in range(10_000_000))   # generator – tiny memory
squares = [x * x for x in range(10_000_000)]    # list – holds 10M items in memory
```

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

---

## Q7. Multiple inheritance and MRO

A class can inherit from several parents. Python decides which parent's method to use with the **MRO (Method Resolution Order)** – left to right, see it with `ClassName.__mro__`. `super()` follows the MRO.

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

---

## Q3. Best practices

- Catch **specific** exceptions, not a bare `except:`.
- Never silently swallow errors (`except: pass`).
- Log with `logging.exception(...)` to keep the traceback.
- Re-`raise` after logging so the scheduler marks the job as failed.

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

---

## Q2. How does Python manage memory?

- All objects live in a **private heap** managed by Python.
- **Reference counting** – each object tracks how many names point to it; at 0 it's freed immediately.
- **Garbage collector** – periodically cleans up **reference cycles** (A → B → A) that reference counting can't free.

---

## Q3. What is the GIL?

The **Global Interpreter Lock** lets only **one thread run Python bytecode at a time** in a process (in standard CPython).

- **CPU-bound work** (heavy calculations) → threads don't run in parallel → use **multiprocessing**.
- **I/O-bound work** (API calls, DB queries, file reads) → threads still help, because the GIL is released while waiting.

> Python 3.13+ has an optional experimental "free-threaded" build without the GIL, but the standard build still has it.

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

---

# 12. Modules, Packages and Environments

## Q1. Module vs Package vs Library

- **Module** – one `.py` file.
- **Package** – a folder of modules (traditionally with `__init__.py`).
- **Library** – a collection of packages you install (e.g. `pandas`).

---

## Q2. What does `if __name__ == "__main__":` do?

Code under it runs **only when the file is executed directly**, not when it's imported by another file.

```python
def main():
    run_pipeline()

if __name__ == "__main__":
    main()
```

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

---

## Q6. Dates and times

```python
from datetime import datetime, timedelta, timezone

now = datetime.now(timezone.utc)                    # always store UTC
yesterday = now - timedelta(days=1)
text = now.strftime("%Y-%m-%d %H:%M:%S")            # datetime -> string
parsed = datetime.strptime("2026-12-06", "%Y-%m-%d")  # string -> datetime
```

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

## Q4. Find duplicates in a list

```python
from collections import Counter

nums = [1, 2, 3, 2, 4, 1]
[x for x, c in Counter(nums).items() if c > 1]    # [1, 2]
```

## Q5. Remove duplicates but keep order

```python
nums = [3, 1, 3, 2, 1]
list(dict.fromkeys(nums))     # [3, 1, 2]
# list(set(nums)) removes duplicates but loses the order
```

## Q6. Second largest number

```python
def second_largest(nums):
    unique = sorted(set(nums))
    return unique[-2] if len(unique) >= 2 else None

second_largest([10, 20, 20, 5])   # 10
```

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

## Q8. Check anagrams

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a.lower()) == Counter(b.lower())

is_anagram("listen", "silent")   # True
```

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

## Q10. Fibonacci with a generator

```python
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

list(fibonacci(7))   # [0, 1, 1, 2, 3, 5, 8]
```

## Q11. Find the missing number in 1..n

```python
def missing_number(nums, n):
    return n * (n + 1) // 2 - sum(nums)

missing_number([1, 2, 4, 5], 5)   # 3
```

## Q12. Split a list into chunks (batching)

```python
def chunks(items, size):
    for i in range(0, len(items), size):
        yield items[i:i + size]

list(chunks([1, 2, 3, 4, 5], 2))   # [[1, 2], [3, 4], [5]]
```

## Q13. Merge two dicts – sum values for common keys

```python
from collections import Counter

a = {"pune": 10, "mumbai": 5}
b = {"pune": 3, "delhi": 7}
dict(Counter(a) + Counter(b))    # {'pune': 13, 'mumbai': 5, 'delhi': 7}
```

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
