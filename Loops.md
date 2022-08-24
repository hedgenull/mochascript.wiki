## For-loops in MochaScript

MochaScript supports for-loops, like many other languages. For-loops can iterate through a list of items and operate on them. There are two different for-loop syntaxes. The first is more traditional:

```py
list = [1, 2, 3, 4, 5];

for number in list (
    say number;
);
```

The semicolon on the `say number;` line is unnecessary when that's the only thing in the loop, but for multi-line blocks you'll need them.

The second loop syntax is more concise and looks similar to Python's comprehensions (a feature that I intend to add to MochaScript):

```py
list = [1, 2, 3, 4, 5];

(say number; for number in list);
```

Again, the semicolon on the `say number;` is not needed with single expressions, but you can have it if you want. Multi-line expressions are supported with both variants.
