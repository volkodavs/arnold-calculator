# arnold-calculator

A calculator written in [ArnoldC](https://github.com/lhartikk/ArnoldC), the programming language made of Arnold Schwarzenegger quotes.

It adds, subtracts, multiplies and divides (with a remainder) in a menu loop.

## Run

Needs Java.

```
curl -L -o ArnoldC.jar https://lhartikk.github.io/ArnoldC.jar
java -jar ArnoldC.jar calculator.arnoldc
java calculator
```

## Limits

- Whole numbers only, 32-bit: larger results wrap around.
- Typing anything that is not a number crashes it.
- Enter one number at a time. Pasting several lines at once loses input.
