# gym-log-analyser

Turns the gym log I keep in a spreadsheet into set counts and progress graphs.

**Status:** unfinished. Both versions work, but I never merged them. I still keep the log, so I may come back to it.

## What it does

| | `g.py` (version 1) | `g - new.py` (version 2) |
|---|---|---|
| Answers | How much have I trained each muscle? | Am I getting better at this exercise? |
| Shows | Number of sets for each exercise and muscle group | A graph of my score over time |
| Can pick dates | Yes | No |

This is version 2 with the made-up log:

![Line graph of a bench press score rising over four months](sample/bench%20press.png)

The score starts from the weight lifted. It goes up with more reps, and with how tired I'd be from the sets I'd already done that day.

## How it's built

Python. Version 2 draws its graphs with `matplotlib`. Both read a text file copied straight out of the spreadsheet, where each month is three columns: a blank one, then these two.

| Date or exercise | Type of day or sets |
|---|---|
| 03/01/2022 | push |
| bench press | 5x30 x4 |
| skull crusher | 12x7.5 x2 + 10x7.5 |

`5x30 x4` means four sets of 5 reps at 30 kg. A blank row ends the day.

## How to run it

1. Copy `sample/g.txt` into this folder, or paste your own spreadsheet into a file called `g.txt`.
2. Run one of these:

```
python g.py

pip install matplotlib
python "g - new.py"
```

Version 2 asks for the file name without `.txt`, so type `g`, then an exercise such as `bench press`.

## Notes to self

- Exercises are matched by exact name. `g.py` can't count one that isn't in its lists.
- Exercises done with no weight, such as chin ups, crash the graph, because it expects a weight.
- The menu in version 2 is empty. It goes straight to the graph.
- If I come back to this, start again with one program that does both.
- `g.txt` in the main folder is kept off GitHub, so my real log stays private.
