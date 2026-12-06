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
