# Basic Functionalities
In this first chapter of the guide, we'll se how to use **CCCombo** with its basic functionalities. You'll learn how to declare parameters, what types of expressions are allowed and you'll see some examples of operators and applications.

## Parameters declarations
A basic **CCCombo** input file (usually indicated by the `.ccc` extension), is a series of **parameters declarations**, i.e. statements with:
- an **identifier** on the left,
- and a well-formed and correctly-typed **expression** on the right, with a similar syntax to *Python*.

A valid **identifier** is a letter character followed by an optional sequence of letters, digits and underscores; this is similar to the *C* or *Java* languages.

An identifier uniquely indicate a **parameter** that you want to consider in your project. You can think of a parameter as a variable, or a *value with a name*, like in its common sense. For now, we'll use the term "variable" and "parameters" indiscriminately, specifying the differences when needed. We'll see how a parameter "really" behaves later on in this guide.

Here's an example of a simple **CCCombo** input file:
#### Input
```python
a = 0
b = 1
```

When this file is passed into **CCCombo**, the list of declarations is *compiled* into another list of parameters:

#### Output
```
a = 0
b = 1
```

For the moment there is no difference, but don't worry, things will change soon.

### Expressions
As we said, the *rhs* of a parameter declaration is an expression.\
When you declare the value of a parameter with an expression, the compilation process will compute its final result:
#### Input
```python
a = 2 + 5 * (8 / 4)
```
#### Output
```
a = 12
```

As you can see, **CCCombo** took the first declaration and *simplified* it in a new one where the *rhs* is an **atomic value**.

### Valid types
**CCCombo** is not stricly typed, so you don't have to specify the expression type in the parameter declaration. At the moment, the tool supports three different types of expressions:
- **Numerical expressions**, where the type is an integer or a floating point number;
- **Boolean expressions**, where the type is a boolean value (`True`or `False`);
- **Text expressions**, where the type is a string.

#### Input
```python
num = 12 - 7
boo = True || False
str = "Ciao, mondo!"
```
#### Output
```
num = 5
boo = True
str = "Ciao, mondo!"
```

### Using parameters for computation
A parameter can appear in other declarations. With this trick, you can reuse previously computed values, like in this example:
#### Input
```python
a = 6
b = a + 1
c = a * b
```
#### Output
```
a = 6
b = 7
c = 42
```

You can also change the order of declarations, maybe following a "top-down" scheme; this will *not* affect the computation. On the contrary, the output file will follow exactly the declarations order:
#### Input
```python
c = a * b
d = 33
a = -6
b = a + 1
```
#### Output
```
c = 30
d = 33
a = -6
b = -5
```

### Errors to avoid
**CCCombo** it's **not** a programming language of to the *imperative paradigm* family, and even if the two syntaxes are similar, *a declaration statement is not an assignement*.

Thus, you cannot re-declare a parameter thinking to change its value with a re-assignement. For example, this input will give an error:
#### Input
```python
c = 1
a = c  # = 1
c = 2  # Error! Used the same identifier twice
b = c  # = 1
```

On the other hand, **CCCombo** it's neither an "equations solver" (yet). It's important to *avoid loops when declaring parameters**: recursive expressions are not allowed (yet).\
For example, this:
#### Input
```python
# Recursive definition
a = 1 - a

# Mutual recursive definition
b = 3 * c
c = b - 4
```
will give an error, even if it's mathematically consistent.

Hopefully in the future, **CCCombo** will be able to solve simple recursive equations like the ones before:
#### Dreamed output
```
a = 0.5
b = 6
c = 2
```

### Operators
**CCCombo** provides a lot of operators for (almost) any need. Here are some examples of the common ones.

#### Input
```python
a = - 6 + 4 * (1 / 0.5)    # = 2.0
b = 11 % 3                 # = 2
c = (a > 0) || (b >= 0)    # = True 
d = c -> (b < 0)           # = False
e = d ? "Foo" : "Bar"      # = "Bar"
f = e ~ "k"                # = "Bark"   
```
#### Output
```python
a = 2.0
b = 2
c = True 
d = False
e = "Bar"
f = "Bark"   
```