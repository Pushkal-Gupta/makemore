# Contributing to makemore

makemore is a character-level name generator built up from scratch in a notebook. Right now it holds one notebook, `Makemore Bigram.ipynb`, which builds a bigram model with PyTorch on `names.txt` (32,032 names) and samples new names from it.

## What contributions are welcome

- Fixes to mistakes in the code or the explanations in the notebook.
- Clearer markdown cells, typo fixes, and broken links.
- Reports that the notebook no longer runs on a current Python or PyTorch version.

Open an issue first for:

- New models or new notebooks (MLP, RNN and so on).
- Changes to `names.txt`.
- Changes that alter the sampled names or the reported loss.

## Setup

There is no requirements file. The notebook was last run on Python 3.11 and imports only `torch` and `matplotlib`:

```bash
pip install torch matplotlib jupyter
```

## Checking a change

There are no automated tests. Open the notebook from the repository root (it reads `names.txt` with a relative path) and re-run it top to bottom with a fresh kernel ("Restart & Run All"). Every cell should run without errors.

Sampling uses fixed seeds (`torch.Generator().manual_seed(...)`), so the sampled names and the loss should come out the same as before unless your change is meant to alter them. If they differ, say so in the pull request.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the pull request small and focused on one thing.
3. In the description, say what changed and how you checked it. Link the issue if there is one.

Repository rules:

- Keep the notebook committed with its outputs, and re-run it so the outputs match the code.
- Keep the existing seeds unless the issue agreed to change them.
- Do not commit `.ipynb_checkpoints/` or `.DS_Store`.

## Reporting bugs

Open an issue with your OS, Python version and PyTorch version, the cell that fails, and the full traceback or the output you did not expect.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).
