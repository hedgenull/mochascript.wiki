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



## A quick note on `null`

The `null` value in MochaScript is equivalent to `None` in Python, `void` in C/C++, and `nil` in Ruby. It's a falsy value and doesn't have much use, but it exists nonetheless.

## The `exit` keyword

The `exit` keyword simply aborts the program with the given message- it prints and then exits.

```py
>>> exit "Bye bye"
Bye bye
```
