# Variables

A variable is a **name (identifier) that points to a value in memory** — think of it as a *label on a box*.
`=` is the **assignment operator**.

![A variable is a label on a box](../images/variable-label.svg)

```python
age = 22
print(age)     # → 22

age = 23       # the label moves to the new value; the old value is replaced
print(age)     # → 23
```

> Python reads code **line by line**, so a new value overrides the older one.

## Naming rules

- Letters, numbers and underscore `_` only
- **Cannot start with a number**
- **Case-sensitive** (`Age` and `age` are different)
- Cannot be a reserved keyword (`if`, `for`, `class`, ...)
- Use `snake_case` (lowercase words joined by underscores)

```python
# Valid names
name = "Alex"
student_age = 22
_age = 10

# Case-sensitive: two different variables
Age, age = 1, 2
print(Age, age)          # → 1 2
```

Invalid names:

```python
2age = 22            # ❌ SyntaxError (starts with a number)
student-age = 22     # ❌ SyntaxError (hyphen is not allowed)
```

<details>
<summary>Want to prove it in code without crashing? (optional)</summary>

`compile()` turns a string of code into a code object and checks whether the syntax is valid.
`"<x>"` is just a filename label for error messages, and `"exec"` means "treat the string as a block of statements".

```python
for bad in ["2age = 22", "student-age = 22"]:
    try:
        compile(bad, "<x>", "exec")
    except SyntaxError:
        print("SyntaxError:", bad)
# → SyntaxError: 2age = 22
# → SyntaxError: student-age = 22
```

As a beginner you can skip this block.
</details>

---

⬅️ Previous: [print()](02-print-and-escape-sequences.md) · [Index](../README.md) · ➡️ Next: [input()](04-input.md)
