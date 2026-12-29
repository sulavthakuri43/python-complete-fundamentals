# `print()` & Escape Sequences

`print()` shows output on the screen.

**Use cases:** show results · communicate with the user · debug · test.

```python
print("Hello, World!")        # → Hello, World!
print("She said \"Hi\"")      # → She said "Hi"
print('It\'s fine')           # → It's fine
print("C:\\Users")            # → C:\Users
print("Line1\nLine2")         # prints on two lines
print("A\tB")                 # → A    B   (tab)
```

## Escape sequences

A backslash `\` + a character gives that character a special meaning (or lets you print a character that would otherwise break the string).

| Escape | Meaning |
|---|---|
| `\"` | double quote |
| `\'` | single quote |
| `\\` | backslash |
| `\n` | new line |
| `\t` | tab |
| `\b` | backspace |

> **Tip — raw strings:** put `r` before the quotes and backslashes are taken literally: `print(r"C:\data\new")` → `C:\data\new`.

## Where do functions come from?

There are **3 sources** of functions:

```mermaid
flowchart TD
    F["Functions"] --> B["Built-in<br/>print, input, len"]
    F --> T["Third-party<br/>pandas, numpy, pyspark<br/>(must install)"]
    F --> U["User-defined<br/>you write them"]
```

---

⬅️ Previous: [Comments](01-comments.md) · [Index](../README.md) · ➡️ Next: [Variables](03-variables.md)
