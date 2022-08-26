### Booleans
Booleans- `true` and `false`- are a simple data type in MochaScript. They are _not_ subclasses of numbers, so math can't be used directly on them. The main use of booleans is in if-expressions. 

### If-expressions
If-expressions, the ubiquitous control flow construct, have two different forms in MochaScript. The first looks like this:

```py
(say 5; if 3 > 2 else say 10;);
```
In if-expressions, the semicolons are not necessary for single expressions. If-expressions return the value of whichever block- the true- or false-block- gets executed. The other variant functions exactly the same, but looks more traditional:

```py
if 3 > 2 (
    say 5;
) else (
    say 10;
);
```
Note that else-blocks are always necessary. Also note that there is no `elif` or `else if` keyword/construct in MochaScript, but it can be simulated with multiple if-expressions.

### Comparison/logical operators
`==`: Equality operator.

`!=`: Negated equality operator (not-equal).

`&&`: And operator.

`||`: Or operator.

`>`: Greater-than operator.

`<`: Less-than operator.

`>=`: Greater-than or equal to operator.

`<=`: Less-than or equal to operator.