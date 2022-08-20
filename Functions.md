## Function Overview
MochaScript has basic support for functions. Functions in MochaScript are first-class objects, which means that they can be referenced like any other objects, and called with or without arguments.

### Defining Functions
Functions can be defined like this:
```py
>>> my_function = fn (arg1, arg2) -> ("code here")
<function object>
```

### Calling functions
Functions can be called with the classic parentheses syntax:
```py
>>> square = fn (x) -> (x * x)
<function object>
>>> square(5)
25
```
