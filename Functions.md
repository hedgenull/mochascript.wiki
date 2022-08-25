## Function Overview
MochaScript has basic support for functions. Functions in MochaScript are first-class objects, which means that they can be referenced like any other objects, and called with or without arguments.

### Defining Functions
Functions can be defined like this:
```py
>>> my_function = fn (arg1, arg2) -> ("code here")
<anonymous function object>
>>> sum = fn sum (n1, n2) -> (n1 + n2)
<function sum>
```
The `sum` in the `function sum` defines a name for the function. It's not necessary, as shown by the `my_function` function, but it does give more detail in its string representation and I'd recommend giving functions proper names.

### Calling functions
Functions can be called with the classic parentheses syntax:
```py
>>> square = fn square (x) -> (x * x)
<function square>
>>> square(5)
25
```
