**Lists** are responsible of the third name of the **CCCombo** tool: "Combinator". With lists, a parameter can be declared with different possible values, and the compiled output produced by **CCCombo** will consider every (consistent) possibilities for those values.

*[Work in progress]*

#### Input
```python
a = [1, 2, 3]
```
#### Output
```
{
    a = 1
},
{
    a = 2
},
{
    a = 3
}
```

#### Input
```python
a = [3, 4]
b = 2 + a
```
#### Output
```
{
    a = 3
    b = 5
},
{
    a = 4
    b = 6
}
```

#### Input
```python
s = ["yup", "nop"]
s2 = s ~ s
```
#### Output
```
{
    s = "yup"
    s2 = "yupyup"
},
{
    s = "nop"
    s2 = "nopnop"
}
```

#### Input
```python
a = [1, -1]
b = [7.2, 4.8]
```
#### Output
```
{
    a = 1
    b = 7.2
},
{
    a = 1
    b = 4.8
},
{
    a = -1
    b = 7.2
},
{
    a = -1
    b = 4.8
}
```