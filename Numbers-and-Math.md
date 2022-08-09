### Disclaimer
In MochaScript, numbers are represented as floats. There is no native integer type. Whole numbers' `repr()` method chops off the '.0' at the end for a nicer string representation.

MochaScript's mathematical expressions look just like any others. Here are the math operators:

- `+`: Addition
- `-`: Subtraction
- `*`: Multiplication
- `/`: Division
- `%`: Modulus

Currently, MochaScript doesn't have an exponentiation operator, but if I add it it will most likely be `**`, similar to Python and other languages. Here are some examples of MochaScript's math:

```py
>>> 1 + 1
2
>>> 4 - 3
1
>>> 9 * 10
90
>>> 5 / 2
2.5
>>> 6 % 3
0
```