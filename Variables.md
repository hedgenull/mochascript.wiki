
### Variables

MochaScript's variables are no different than Python's, and they are defined in just the same way. No `var` keywords, no type-casting, no declaration _then_ definition- variables in MochaScript can be used as simply as this:

```py
>>> x = 3
3
>>> x
3
```

An interesting side effect of everything in MochaScript being an expression is that variable assignments _have a return value_. This is possibly the biggest difference from languages like Python. So it's possible to define a variable in an equation:

```py
>>>  y = 4 - (x = 2 + 3)
-1
>>> x
5
```

Assignments return the value of the variable just assigned. Multiple assignments are possible at once, then, like `x = y = z = 10`, which assigns 10 to `x`, `y`, and `z`. More complex assignments are permitted- `x = 1 + (y = 3)` assigns `y` to 3 and `x` to `1 + y`.