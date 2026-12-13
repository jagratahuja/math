# Card Math Game

A terminal exercise in fraction arithmetic. Draw two randomly generated fractions and an operator, then type the result.

## How it works

[The game script](game) uses Python's standard library. Each fraction uses a numerator and denominator from 1 through 10. The script selects addition, subtraction, multiplication or division and uses `fractions.Fraction` for exact arithmetic and answer comparison. A correct answer earns five points.

## Run locally

From the repository root, run the extensionless Python script with Python 3. There are no packages to install.

```bash
python game
```

Enter an integer or a fraction such as `-3/4`. Enter `exit` at the prompt to quit.

## Status and limitations

This is an early, single-file exercise. After one validly formatted answer, the current loop prints `Time's up!` and ends. The timer starts after input is submitted, so the advertised 30-second deadline is not enforced. Correcting the loop and separating input from scoring would make a useful next revision.

## Author

Jagrat Ahuja.
