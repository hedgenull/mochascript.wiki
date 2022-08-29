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

### Removing values
Values can be removed from arrays with the subtraction operator.

```py
>>> [1, "a", 2, "b"] - 2
[1, "a", "b"]
>>> [1, 2, 3, 4] - 5
[1, 2, 3, 4]
```
As you can see, trying to remove values not in the array does nothing.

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
### The `in` operator
You can check if something is in an array with the `in` operator.
```py
>>> 2 in [1, 2, 3]
true
>>> 4 in ["a", "b", "c"]
false
```

## Ranges: A quick way to create sequences
Ranges are quick and readable array constructors, defined using the `... to ...` syntax. For example:

```py
>>> 1 to 5
[1, 2, 3, 4, 5]
```