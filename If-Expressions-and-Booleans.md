### Booleans

Booleans- `true` and `false`- are a simple data type in MochaScript. They are _not_ subclasses of numbers, so math can't be used directly on them. The main use of booleans is in if-expressions, MochaScript's only control flow so far. If-expressions have the structure `([true_expr] if [condition] else [false_expr])`. For example:

```py
>>> a = 2
2
>>> b = (10 if a == 1 else 20)
20
```

This assigns `b` to 20, because the condition `a == 1` evaluates to false. Here's a quick list of logical/comparison operators.

`==`: Equality operator.

`!=`: Negated equality operator (not-equal).

`&&`: And operator.

`||`: Or operator.

`>`: Greater-than operator.

`<`: Less-than operator.

`>=`: Greater-than or equal to operator.

`<=`: Less-than or equal to operator.

There is no `elif` or `else if` keyword/construct in MochaScript, but it can be simulated with multiple if-expressions.

```py
>>> # If-elif-else demo in MochaScript
>>> a = 5
5
>>> b = (2 if a < 5 else (3 if a == 5 else 4))
3
>>> b
3
```