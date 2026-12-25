# Tally

A polished, single-file calculator that runs directly in the browser — no build step, dependencies, or network access required.

## Features

- **Standard & scientific modes** — trig (`sin`, `cos`, `tan`), `ln`, `log`, `√`, powers, factorial, `1/x`, `π`, `e`, parentheses, and a DEG/RAD switch.
- **Live preview** — the result updates as you type; `=` or Enter commits it to the tape.
- **Smart math** — operator precedence, floating-point cleanup (`0.1 + 0.2 = 0.3`), contextual percentages (`200 + 10% = 220`, `200 × 10% = 20`), and clear error messages.
- **History tape** — keeps your last 30 calculations; click any entry to reuse it.
- **Keyboard support** — digits, `.`, `+ - * / ^`, `x` for multiply, `( )`, `%`, `!`, Enter/`=` to evaluate, Backspace to delete, Esc/Delete to clear.
- **Light & dark themes** — follows your system preference on first visit and remembers your choice.
- **Accessible & responsive** — works from 320px phones up to desktop, with visible focus rings and reduced-motion support.

## Run it

Double-click `index.html`, or from a terminal:

```powershell
start index.html
```

Everything (HTML, CSS, and JavaScript) lives in that one file. History, angle mode, and theme are stored in `localStorage`.
