## For-loops in MochaScript

MochaScript supports for-loops, like many other languages. For-loops can iterate through a list of items and operate on them. Here's the for-loop syntax: `(actions for item in array)`.

### Iterating through an array
```py
>>> my_array = [1, 2, 3, 4, 5]
[1, 2, 3, 4, 5]
>>> ((say x) for x in my_array)
1
2
3
4
5
5
>>>
```
The extra `5` at the end is the return value of the for-loop.


