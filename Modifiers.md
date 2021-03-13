A **Modifier** is a symbol or word which *modifies* the default behaviour of a parameter. It's always placed *before* the parameter identifier in the corresponding declaration.

Modifiers are divided in:
- **Visibility modifiers**, changing the visibility of a parameter in the scope and in the compiled output.
- *[Other modifiers are coming soon]*

## Visibility Modifiers
This type of modifier changes *whether a parameter will appear* in the compiled output.

There are two possibilities:
- ` ` the **default** visibility modifier, not requiring any specific token, that will make the parameter to appear in the compiled output.
- `\` the **hidden** or **escaped** visibility modifier, indicating that the parameter will not be present in the compiled output.

For example:
#### Input
```python
a = 3
\b = 5
```
#### Output
```
a = 3
```

An escaped parameter is often used for auxiliary values, that we don't want to be seen in the final result. The interesting thing is that an escaped parameter can still be used in any other expression:
#### Input
```python
a = 3
\b = 2 + a  # = 5
\c = a * b  # = 15
d = 1 + c   # = 16
```
#### Output
```
a = 3
d = 16
```