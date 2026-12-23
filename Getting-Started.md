New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. tablewright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/tablewright
/plugin install tablewright
```

Or clone the repository and run the script directly:

```sh
git clone https://github.com/m4bwav/tablewright.git
python tablewright/scripts/tt.py --help
```

## A first check

Check a Pathfinder 2e fight for four level 3 characters against two foes:

```sh
python tablewright/scripts/tt.py encounter --system pf2e --party 4 --level 3 --foe 5 --foe 2
```

It prints:

```text
pf2e party of 4 at level 3: 110 XP, threat moderate
budgets: trivial 40, low 60, moderate 80, severe 120, extreme 160
next band: severe needs 10 XP more
```

Or ask the agent: "is this fight too hard for my level 3 party?". Your characters and notes go in `TABLEWRIGHT_HOME` (default `~/.tablewright`).

## Find a command

There are 177. `tt.py about` lists them by task, and `tt.py about NAME` says what one reads, with its fields and modes (since 0.48.0):

```sh
python tablewright/scripts/tt.py about groupcheck
```

```text
groupcheck: group check tier and where each result starts
- `tt.py groupcheck --party 4 --successes 2` (or `--roll --dc 12 --bonus 2,5 --seed N`): more than half, some or none, and where each result starts the next scene.
```

`tt.py NAME --help` prints the options. The notes of all commands are in [commands.md](https://github.com/m4bwav/tablewright/blob/main/skills/tablewright/references/commands.md), and the [command list](Command-List) has every option.
