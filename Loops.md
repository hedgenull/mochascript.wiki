## For-loops

MochaScript supports for-loops, like many other languages. For-loops can iterate through a list of items and operate on them. There are two different for-loop variants. The first is more traditional:

```py
list = [1, 2, 3, 4, 5];

for number in list (
    say number;
);
```

The semicolon on the `say number;` line is unnecessary when that's the only thing in the loop, but for multi-line blocks you'll need them.

The second loop syntax is more concise and looks similar to Python's comprehensions (a feature that I soon intend to add to MochaScript):

```py
list = [1, 2, 3, 4, 5];

(say number; for number in list);
```

Again, the semicolon on the `say number;` is not needed with single expressions, but you can have it if you want. Multi-line expressions are supported with both variants.

## While-loops

The other kind of loop in MochaScript is a while loop. The while loop also has two forms, as shown below:

```py
# First form
while "condition" (
    say "Doing something...";
);

# Second form
(say "Doing something" while "condition")
```
MochaScript's value truthiness follows the same rules as Python's. The empty string, empty array, zero, and `false` are the only values that are not truthy. As another example, here's a simple countdown:

```py
counter = 10;

while counter > 0 (
    say "{}!" % counter;
    counter -= 1;
);

say "Liftoff!";
```
Note that there are currently no `break` or `continue` keywords in MochaScript. Also note the `-=`. `-=` is shorthand for 'var = var - decrement', like in many other languages. This applies to both mathematical operators and logical operators (`&&`, `||`).