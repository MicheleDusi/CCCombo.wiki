Welcome to the [CCCombo](https://github.com/MicheleDusi/CCCombo) wiki!

Waiting for a better structure for this guide, here are some example of the tool working.\
Please note that _the syntax is not final_ until a fully working implementation will be released.

# Examples
The presented examples are roughly divided by topic and more-roughly sorted by difficulty.\
To learn how to use **CCCombo**, we suggest to follow this guide as a simple tutorial.

*(While the project stays in development, just look at this guide as an idea of what it would be).*

## Basic Functionalities

### Variable declarations
In the input file, the declaration requires a valid C-like identifier, an equal symbol and an expression on the *rhs*.

#### Input
```python
a = 0
b = 1
```
#### Output
```
a = 0
b = 1
```

### Expressions
The *rhs* can have an expression. The compilation process computes its value.

#### Input
```python
a = 2 + 5 * (8 / 4)
```
#### Output
```
a = 12
```

### Valid types
**CCCombo** is not stricly typed, so you don't have to specify the expression type in the variable declaration. At the moment, we support three different types of expressions:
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

### Using variables for computation
A variable can appear in other variables declarations. With this trick, you can reuse previously computed values, like in this example:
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

You can also change the order of variables, maybe following a "top-down" definitions scheme; this will not affect the computation. On the contrary, the output file will follow exactly the declaration order:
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
First, please note that **CCCombo** does not follow the *imperative paradigm* of programming languages. A variable declaration is not exacly an assignment, thus **you can't declare the same variable more than once**.
Likewise, there's no "re-assignment" or "reuse" of the same variable with a different value.\
This input will return an error:
#### Input
```python
c = 1
a = c  # = 1
c = 2  # Error! Used the same identifier twice
b = c  # = 1
```

On the other hand, it's important you **avoid loops when declaring variables**: recursive expressions are not allowed (yet).\
For example, this:
#### Input
```python
# Recursive definition
a = 1 - a

# Mutual recursive definition
b = 3 * c
c = b - 4
```
will return an error, even if it's mathematically consistent.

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

## Variable Modifiers
_[Work in progress]_

## Lists
_[Coming soon]_

## Sessions
_[Work in progress]_

## Constraints
_[Work in progress]_