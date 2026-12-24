# 🕶️ THE CALCULATOR-NATOR

![Cartoon Arnold acts out the ArnoldC operators: GET UP is plus, GET DOWN is minus, YOU'RE FIRED is times, HE HAD TO SPLIT is divide. Then he waves: Hasta la vista, baby.](calculator-nator.gif)

> *"Hasta la vista, baby."*
> — this calculator, every time you press 0

Your phone has a calculator. Your laptop has a calculator. Your microwave could probably manage it.

**None of them were written entirely in Arnold Schwarzenegger quotes.**

This one is, in [ArnoldC](https://github.com/lhartikk/ArnoldC), a real programming language that somebody really made. It compiles. It runs. Nobody asked for it.

## What division looks like

```
GET TO THE CHOPPER quotient
HERE IS MY INVITATION a
HE HAD TO SPLIT b
ENOUGH TALK
```

Yes, that is `quotient = a / b`. No, we will not be refactoring.

## Features

- ➕ **GET UP** (addition)
- ➖ **GET DOWN** (subtraction)
- ✖️ **YOU'RE FIRED** (multiplication, somehow)
- ➗ **HE HAD TO SPLIT** (division, with a remainder: **I LET HIM GO**)
- 💥 Dividing by zero gets you `You divided by zero. Big mistake.`

## GET TO THE CHOPPER (installation)

You need Java. You do not need this calculator.

```
curl -L -o ArnoldC.jar https://lhartikk.github.io/ArnoldC.jar
java -jar ArnoldC.jar calculator.arnoldc
java calculator
```

If the second command prints nothing, it worked. The compiler is the strong, silent type.

## IT'S SHOWTIME

```
=== THE CALCULATOR-NATOR ===

1 add | 2 subtract | 3 multiply | 4 divide | 0 quit
Choose:
1
First number:
1
Second number:
1
Result:
2
```

Decades of action cinema, and we can now confirm that 1 + 1 = 2.

## Known weaknesses

- **No decimals.** The Calculator-nator does not do half measures. `17 / 5` is `3`, remainder `2`.
- **It cannot count past 2,147,483,647.** `100000 * 100000` is `1410065408`. Do not argue with it.
- **Type a letter and it dies.** It will not be back. You have to restart it.
- **One number at a time.** Paste several lines at once and it loses some of them.

## FAQ

**Should I use this for my taxes?**
No.

**Is it production ready?**
It is ready. Production is not.

**Why?**
`NO PROBLEMO` is how you write `true`. What more reason do you need?

## License

[MIT](LICENSE). Take it, change it, sell it. If it breaks, `TALK TO THE HAND`.

---

`YOU HAVE BEEN TERMINATED`
