```py
say "Welcome to the MochaScript Documentation!";
```

## Getting Started

MochaScript is a simple, dynamically typed, very basic language that doesn't really serve any special purpose. I made it for fun and profit. However, despite its lack of new features, you should still learn it.

### Note about semicolons
In MochaScript, semicolons are required as line endings, but in the interactive MochaScript shell, they are automatically added if you forgot them. So all of the examples below will still work, if you run them in the interactive MochaScript shell (represented by the `>>>`).


## 4: The `say` keyword

The `say` keyword is the print function of MochaScript: it prints the value given and then returns it. `say` can accept any data type, as it calls the value's `repr()` method. In an interactive shell, the `say` keyword isn't so useful, since return values are already printed. This means that using `say` in a shell will print your value twice.

```py
>>> say 4
4
4
```

## 5: Booleans and if-expressions

Booleans- `true` and `false`- are a simple data type in MochaScript. They are _not_ related to numbers, so math can't be used directly on booleans. The main use of booleans is in if-expressions, MochaScript's only control flow so far. If-expressions have the structure `([true_expr] if [condition] else [false_expr])`. For example:

```py
>>> a = 2
10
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
>>> # If-else if-else demo in MochaScript
>>> a = 5
>>> b = (2 if a < 5 else (3 if a == 5 else 4))
```

## A quick note on `null`

The `null` value in MochaScript is equivalent to `None` in Python, `void` in C/C++, and `nil` in Ruby. It's a falsy value and doesn't have much use, but it exists nonetheless.

## The `exit` keyword

The `exit` keyword simply aborts the program with the given message- it prints and then exits.

```py
>>> exit "Bye bye"
Bye bye
```
