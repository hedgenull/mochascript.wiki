`say`, `ask`, and `exit` are three keywords in MochaScript. They're all very basic, so I'm going over them in one article.

### `say`
The `say` keyword simply outputs a given value, and then returns that same value. It's not very useful in the REPL, because returned values will already be printed out. For example:
```py
>>> x = 4
4
>>> say x
4 # <--- outputs 4, and then...
4 # <--- returns 4.
>>> y = say "Hello!"
Hello! # Again, it prints out the value,
"Hello!" # And then returns it.
```

### `ask`
The `ask` keyword is MochaScript's input keyword. reads a string from standard input. It's used like this:
```py
>>> name = ask "What's your name? "
What's your name? bob # <--- here, the 'bob' is what we input
"bob"                   # <--- ask returns the string 'bob'
>>> name
"bob"
```

### `exit`
`exit` does exactly what it sounds like: it exits the program, optionally with a message to print.
```py
>>> exit "Bye!"
Bye!
```
Or, with no message:
```py
>>> exit

```