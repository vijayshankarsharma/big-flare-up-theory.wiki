# Running the Code

## Requirements
- Python 3.9 or later
- No external dependencies beyond the standard library are required to run the 
  core derivation chain. `pytest` is optional (a fallback runner is included).

## Quick start

Clone the repository:
    git clone https://github.com/vijayshankarsharma/big-flare-up-theory.git
    cd big-flare-up-theory

Run the full derivation chain and print every result:
    python -m bfut.runner_v1

This prints a table of every derived quantity, its formula, its computed value, 
the published/measured comparison value where one exists, and the relative 
difference between them.

## Running the tests

With pytest installed:
    pytest -q

Without pytest:
    python run_tests.py

Both run the same 19 test functions and 92 assertions and report pass/fail for each.

## Reproducing the SPARC and KiDS-1000 validation

The SPARC rotation-curve data (175 galaxies) and the KiDS-1000 weak-lensing mass 
bins are bundled under `data/sparc/` and `data/kids/`. Running the main report 
(`python -m bfut.runner_v1`) automatically loads this data and recomputes the 
shape-agreement, flat-classification, and lensing-residual statistics from 
scratch, nothing is pre-computed or hard-coded.

## Reading the output

Each row of the report follows this pattern:

    <label> | <formula> | <status> | <computed value> | <published value> | <relative error> | <source paper>

`status` is PASS if the code executed without error; it does not mean the 
comparison to the published value falls within any particular tolerance, the 
relative error column is there for that judgment.

## Desktop GUI

`bfut/app.py` provides an optional Tkinter-based viewer for browsing the 
derivation modules, the SPARC/KiDS-1000 screens, and the test runner, for 
users who prefer a windowed interface over the command line.