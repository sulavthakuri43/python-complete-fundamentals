# `input()`

Pauses the program and gets text from the user.

> ⚠️ `input()` **always returns a string** — convert it when you need a number.

```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))   # convert, because input() returns str
print(f"{name} will be {age + 1} next year")
```

```mermaid
flowchart LR
    U["User types 25"] --> I["input()"]
    I --> S["'25'  (str)"]
    S --> C["int('25')"]
    C --> N["25  (int)"]
```

Simulating what `input()` returns (useful for testing without typing):

```python
user_text = "25"            # pretend this came from input()
age = int(user_text)
print(age + 1)              # → 26
print(type(user_text))      # → <class 'str'>
print(type(age))            # → <class 'int'>
```

## Hard-coded vs dynamic values

| Hard-coded (static) | Dynamic (user input) |
|---|---|
| value is fixed before execution | value is entered at runtime and can differ on each run |

**Gotcha:** `int(input())` crashes with `ValueError` if the user types text like `abc` — see Error Handling (Part 7).

---

⬅️ Previous: [Variables](03-variables.md) · [Index](../README.md) · ➡️ Next: [Datatypes](05-datatypes.md)
