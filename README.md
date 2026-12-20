# From Scratch

One topic a day, built from scratch so I actually understand it instead of just calling a library.
Each day gets its own folder with one notebook that goes step by step: by hand first, then code, then checking it against numpy / PyTorch.

## Log

| Day | Date | Topic | Main thing I learned |
|---|---|---|---|
| 01 | 16 Dec 2026 | [Backpropagation](day01-backprop/backprop.ipynb) | gradients have to be added up (`+=`) when a value is used more than once, which is also why you zero them every step |
| 02 | 17 Dec 2026 | [makemore part 1: bigram names](day02-makemore/makemore_bigram.ipynb) | counting bigrams and training a one-layer net give the exact same model, and smoothing the counts is the same idea as regularizing the weights |
| 03 | 18 Dec 2026 | [makemore part 2: MLP](day03-mlp/mlp.ipynb) | letter embeddings let similar contexts share what they learn (the vowels clustered on their own), and the dev set caught overfitting that train loss hid |
| 04 | 18 Dec 2026 | [Optimizers: SGD to AdamW](day04-optimizers/optimizers.ipynb) | each optimizer fixes a problem in the one before it, but fixing my starting weights helped much more than changing the optimizer |
| 05 | 20 Dec 2026 | [makemore part 3: starting weights and batch norm](day05-batchnorm/batchnorm.ipynb) | day 3's random start was confidently wrong and had most neurons stuck at ±1; fixing 3 numbers took dev from 2.22 to 2.13, which beat batch norm on this small network |

## Running it

```bash
cd "From Scratch"
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open a notebook in VS Code (or `jupyter notebook`) and pick the **Python (From Scratch)** kernel.
Everything is small and runs in a few seconds.
