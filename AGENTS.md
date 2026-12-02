# AGENTS.md

## Project

A character-level name generator built step by step in a Jupyter notebook. Currently one bigram model: count character pairs from `names.txt` into a 27x27 tensor (`.` is the start/end token), normalise rows into probabilities, sample with `torch.multinomial`, and evaluate the fit with the log likelihood. It is a learning notebook; explanations in markdown cells matter as much as the code.

## Setup

No requirements file. Notebook metadata records Python 3.11.

```bash
pip install torch matplotlib jupyter
```

## Commands

No scripts, tests, linter or build. The only check is running the notebook top to bottom with a fresh kernel ("Restart & Run All"), started from the repo root: the notebook opens `names.txt` by relative path.

## Layout

- `Makemore Bigram.ipynb`: the bigram model, plots and sampling.
- `names.txt`: training data, one lowercase name per line (32,032 lines).
- `.gitignore`: ignores `.ipynb_checkpoints/` and `.DS_store`.

## Conventions

- Python 3.11, `torch` and `matplotlib` only.
- Explanations are short bullet lists in markdown cells before the code they describe; British spelling ("optimise", "normalise").
- Seeds are fixed with `torch.Generator().manual_seed(...)` so sampling is reproducible.
- The notebook is committed with outputs.

## Rules / don't

- Do not edit `names.txt`.
- Do not change seeds or anything that changes the sampled names or the loss unless the task says so.
- Keep outputs in the notebook and make sure they come from a clean top-to-bottom run.
- Do not add dependencies beyond `torch` and `matplotlib`.
- There is no README or LICENSE file; do not create one unless asked.

## Before you finish

Restart the kernel and run all cells from the repo root. Confirm no cell errors and that sampled names and loss values match the previous outputs, or explain why they changed.
