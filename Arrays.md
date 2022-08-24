## Array overview

MochaScript's arrays are similar to lists in Python or arrays in Ruby. They are defined using the same `[..., ..., ...]` syntax and can contain any number of elements, and any types.

### Indexing arrays
Individual elements of arrays are 0-indexed and accessed with the division operator. For example:

```py
>>> my_array = [1, 2, 3, 4, 5]
[1, 2, 3, 4, 5]
>>> my_array / 0
1
>>> my_array / 3
4
>>> my_array / -1
5
```

### Appending values
Values can be appended to arrays with the addition operator.

```py
>>> [1, 2, 3] + 4
[1, 2, 3, 4]
```

### Multiplying arrays
Arrays can be multiplied with numbers like so:

```py
>>> [1, 2, 3] * 3
[1, 2, 3, 1, 2, 3, 1, 2, 3]
```
### Reversing arrays
Negating arrays using the unary minus operator (`-`) reverses their elements.

```py
>>> -["a", "b", 3]
[3, "b", "a"]
```

### Ranges: A quick way to create sequences
Ranges are quick and readable array constructors, defined using the `expr to expr` syntax. For example:

```py
>>> 1 to 5
[1, 2, 3, 4, 5]
```