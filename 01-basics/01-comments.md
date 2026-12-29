# Comments & Docstrings

Comments are notes for **humans**. Python skips them when running the program.

**Why use them:** code becomes readable and professional — for others and for future you.

## Types of comments

| Kind | Syntax | Use for |
|---|---|---|
| Single-line | `# text` | short explanations |
| Inline | `code  # text` | explain one line |
| Multi-line | `'''text'''` or `"""text"""` | longer notes (see note below) |
| Docstring | `"""text"""` as first line inside a function/class/module | official documentation |

```python
# Single-line comment
print("Hello")  # inline comment

'''
Multi-line comment
(spread over several lines)
'''
```

> **Note:** Python has no real multi-line comment. A triple-quoted text that is not assigned to anything is simply evaluated and ignored, so it *behaves* like a comment. Many people prefer a `#` on every line (in most editors: `Ctrl + /`).

## Docstrings

A **docstring** documents what a function, class, or module does, making code easier to understand, use, and maintain.
Unlike a `#` comment, Python **stores** the docstring, so `help()` can display it.

```python
def greet():
    """Print a greeting."""
    print("Hello")

help(greet)
```

Output:

```text
Help on function greet in module __main__:

greet()
    Print a greeting.
```

---

⬅️ [Index](../README.md) · ➡️ Next: [print() & escape sequences](02-print-and-escape-sequences.md)
