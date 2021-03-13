
*[Work in progress]*

## Session basics

#### Input
```python
a = { 
    x = 1
    y = 2
}
b = a.x
```
#### Output
```
a = {
    x = 1
    y = 2
}
b = 1
```

#### Input
```python
a = { 
    x = 1
    y = 2
}
b = {
    z = a.x
    w = a.y
}
```
#### Output
```
a = {
    x = 1
    y = 2
}
b = {
    z = 1
    w = 2
}
```

### Crossed declaration
A session has not to be "fully computed" to be used in other declarations: each sub-parameter of a session can be used as soon as it has a fixed value.

#### Input
```python
a = { 
    x = 1    # Atomic declaration
    y = b.w  # Dependant declaration
}
b = {
    z = a.x  # Dependant declaration
    w = 2    # Atomic declaration
}
```
#### Output
```
a = {
    x = 1
    y = 2
}
b = {
    z = 1
    w = 2
}
```

We can also "jumps" between sub-parameters of different sessions, as long as the parent session is visible:
#### Input
```python
a = { 
    x = c + 3
    y = b.z * 2
}
b = {
    z = a.x + 1
    w = a.y - 5
}
c = 0
```
#### Output
```
a = {
    x = 3
    y = 8
}
b = {
    z = 4
    w = 3
}
c = 0
```

## Scoping
A session defines a **scope** for the inner parameters. When a parameter is declared, its identifier must be *unique* within its scope.
An identifier hides every homonyms identifiers in parent scopes.

#### Input
```python
a = { 
    x = 4
}
b = {
    x = 5    # Valid identifier
    y = x    # Considers the x in the same scope
    z = a.x  # Considers the x in "a" scope, which is still visible because it's not in the parent scope
    # On the contrary, the outer "x" is hidden and unreachable
}
x = 6        # Valid identifier, but unreachable in both "a" and "b" scopes
```
#### Output
```
a = {
    x = 4
}
b = {
    x = 5
    y = 5
    z = 4
}
x = 6
```

### Scoping and Visibility Modifiers
There are no interferences between scoping and visibility modifiers: the **escaped** modifier still hides parameters from the output, while scoping defines the visibility rules for accessing parameters during compilation.

#### Input
```python
\a = { 
    x = 4
}
b = {
    \x = 5
    y = x
    z = a.x
}
\x = 6 
```
#### Output
```
b = {
    y = 5
    z = 4
}
```

### Scoping and Lists
#### Input
```python
a = { 
    b = [1, 3, 9, 27]
}
c = a.b
```
#### Output
```
{
   a = {
       b = 1
   }
   c = 1
},
{
    a = {
        b = 3
    }
    c = 3
},
{
    a = {
        b = 9
    }
    c = 9
},
{
    a = {
        b = 27
    }
    c = 27
}

```

## Structure of a source **CCCombo** file
You're now ready to understand *why* `.ccc` files and output files have that structure.\
As you probabily noticed, **CCCombo** compiles source `.ccc` input files into output files with the same syntax. That is exactly the default behavior of the program: *compiling source code into source code with atomic values*.

You can see every input file as a big general session declaration:
#### Input
```python
a = [-2, -5]
b = True
c = "w"
```
This is *equivalent* to:
```python
_ = {
    a = [-2, -5]
    b = True
    c = "w"
}
```

The `_` (underscore) notation is a *reserved identifiers* for the **root** pseudo-parameter, a parameter (implicitly) declared as **a session containing all the other parameters**.

You could re-write every example with the explicit declaration of the root; it would work, even if it's not suggested since it makes the notation heavier. In the same way, you could access every identifier `x` with the prefix `_.x`, expliciting the root parent.

Now, let's think about the output of the previous example:
#### Output
```
{
    a = -2
    b = True
    c = "w"
},
{
    a = -5
    b = True
    c = "w"
}
```
That is basically another **CCCombo** source file, where the root is declared as a *list of sessions*:
```
_ = [
    {
        a = -2
        b = True
        c = "w"
    },
    {
        a = -5
        b = True
        c = "w"
    }
]
```
In practice, every pair of brackets produced in output when a list appears in the input, is a simplified notation for declaring the **root** `_` as a list of sessions with atomic values.

Observe also that the root is the only "parameter" that could have a *non-atomic* value at the end of the compilation process.