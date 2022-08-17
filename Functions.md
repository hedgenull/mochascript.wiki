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

### A note on closures:
Closures do not work yet in MochaScript. I'm trying to implement them.
This code will not work:
```py
>>> create_add_func = fn (x) -> (fn (y) -> (x + y))
<function object>
>>> add_three = create_add_func(3)
<function object>
>>> add_three(2) # Errors
[ERROR] Undefined variable 'x'
```
The reason has something to do with how arguments are passed into the function. I'm not quite sure what's wrong, but I'll look into it.