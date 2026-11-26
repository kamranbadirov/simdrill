# SimDrill

Timed practice for design and simulation problems: the interview questions where you parse records, keep state, and apply billing or scheduling rules in order.

You write Python in the browser. The page runs your code against test cases with [Pyodide](https://pyodide.org), so there is nothing to install and no server.

## What is in it

30 problems in four levels:

| Level | Parts | Time | Focus |
|-------|-------|------|-------|
| 1 | 1 | 15 min | Parse, aggregate, output. |
| 2 | 2 | 25 min | Merging event streams, applying rules in order. |
| 3 | 3 | 40 min | State machines, queues, graduated tiers. |
| 4 | 4 | 50 min | Full billing systems, the interview target. |

An 8-week plan orders the problems, from "make the scaffold automatic" in week 1 to unseen Level 4 problems and blind re-solves in week 8. The Plan page shows the next session and what you have solved.

## How a session works

1. Open a problem and start the timer. Each problem has a time budget.
2. **Run code** checks your function against the sample cases. **Submit code** checks it against all test cases.
3. Hints are there when you are stuck. The reference solution unlocks after two timed submissions or a full pass.
4. **Blind re-solve** resets the editor to the starter template, hides the hints and the solution, and starts the timer.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

The page needs a network connection the first time: it loads CodeMirror, the fonts and the Python runtime (Pyodide, about 10 MB) from a CDN. The browser caches them afterwards.

## Your data

Progress and drafts are saved in this browser only (`localStorage`). Export before you switch devices.

## Layout

The whole app is one file, `index.html`: the styles, the problems as JSON (`#problems-data`), the Python test harness (`#harness-src`) and the page script.
