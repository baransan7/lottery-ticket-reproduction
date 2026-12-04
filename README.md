# Reproducing the Lottery Ticket Hypothesis

This repository contains our reproduction of Frankle & Carbin, **"The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks"** (ICLR 2019). We test two of the paper's experiments: **LeNet-300-100 on MNIST** and **Conv-2 on CIFAR-10**.

The paper's claim: train a network, remove its smallest weights and reset the remaining weights to their original initial values. This smaller network (a *winning ticket*) trains at least as fast as the full network and reaches at least the same test accuracy. The same small network with new random initial weights does not.

We used [open_lth](https://github.com/facebookresearch/open_lth), the framework written by the paper's first author, with the paper's hyperparameters and 5 seeds per network. Everything ran on a free Google Colab T4 GPU (430 trainings, about 35 GPU hours).

**Authors:** Aziz Kaan Kunter, Yiğit Yıldırım, Baran Şan

## Main results

The claim holds in both experiments, but some effects are smaller than in the paper. P_m is the percentage of weights that remain.

| | Paper | Ours (5 seeds, mean ± std) |
|---|---|---|
| LeNet: ticket reaches early stopping earlier than the full network (P_m = 21.1%) | 38% | 58.7 ± 7.0% |
| LeNet: ticket minus full network, test accuracy (P_m = 13.5%) | > +0.3 pp | +0.52 ± 0.18 pp |
| LeNet: smallest winning ticket | 3.6% | 2.3% |
| Conv-2: full network / ticket early-stop iteration (P_m = 8.8%) | 3.5× | 1.99 ± 0.09× |
| Conv-2: largest ticket gain over the full network | +3.4 pp (4.6%) | +1.32 ± 0.47 pp (13.7%) |
| Conv-2: ticket minus random reinitialization (P_m = 4.6%) | about +2.6 pp | +6.29 ± 0.51 pp |

Early stopping is the iteration with the lowest validation loss. pp means percentage points. In 206 of 210 paired runs the ticket reached early stopping earlier than its random reinitialization, and in 196 it was more accurate.

![LeNet-300-100 results](results/lenet/figures/figure_4a_paper_axes.png)
*LeNet-300-100 on MNIST, our version of the paper's Figure 4a. Blue: winning tickets. Orange: random reinitialization of the same networks. Mean over 5 seeds, the band shows ± one standard deviation.*

![Conv-2 results](results/conv2/figures/figure_5_conv2.png)
*Conv-2 on CIFAR-10, our version of the paper's Figure 5. Solid lines: winning tickets. Dashed lines: random reinitialization. Mean over 5 seeds.*

## What is in this repository

```
LTH_LeNet.ipynb            LeNet-300-100 on MNIST: trains, saves the logs, draws the figures
LTH_Conv_2.ipynb           Conv-2 on CIFAR-10: same structure as the LeNet notebook
LTH_Report_Numbers.ipynb   prints the result numbers of our report from the saved logs
results/
  lenet/
    lth_results_<run>_seed<N>_full.zip     logs of one seed (seeds 1 to 5)
    figures/                               figures and tables made from all 5 seeds
  conv2/
    conv2_results_<run>_seed<N>_full.zip   logs of one seed (seeds 1 to 5)
    figures/                               figures and tables made from all 5 seeds
```

### Training notebooks

`LTH_LeNet.ipynb` and `LTH_Conv_2.ipynb` work the same way:

1. Clone open_lth at a fixed commit (`2ce732f`) and apply small compatibility fixes.
2. Add the parts of the paper's setup that open_lth does not have: a fixed 5,000-image validation set, Gaussian Glorot initialization, the paper's pruning rates per layer and evaluation every 100 iterations. The Conv-2 notebook also adds the Conv-2 network and the CIFAR-10 split.
3. For each seed, train the winning tickets (train, prune, reset to the initial weights, repeat) and the paper's control: the same sparse networks with new random initial weights.
4. Save the logs of each seed in a zip, then draw the figures and a table that compares our numbers with the paper.

Our changes to open_lth are written inside the notebook cells and marked with `# REPRO:`. open_lth itself is not copied into this repository.

The saved outputs in the notebooks are kept on purpose. In `LTH_LeNet.ipynb` they come from the final figures run over all 5 seeds. In `LTH_Conv_2.ipynb` they come from the full run of seed 3.

### Result zips

Each zip holds the logs of one seed. These are the files the notebooks read to draw the figures:

- `runs/<arm>/seed<N>/level<NN>/metrics.csv`: loss and accuracy on the validation, test and training data every 100 iterations.
- `runs/<arm>/seed<N>/level<NN>/summary.json`: early-stopping iteration, accuracies at early stopping and at the end, training time and settings.
- `weights/seed<N>/`: the initial weights (for LeNet also the masks and the trained full network). Some figures and checks need them.

`arm` is `ticket` (winning ticket) or `reinit` (random reinitialization). The LeNet zips of seeds 4 and 5 also contain two optional experiments (random sparsity and one-shot pruning) that we did not use in the report.

If you only want to look at the numbers, open `figures/all_runs.csv` (one row per training) or `figures/results_per_level.csv` (mean and std per pruning level).

## How to run

| Notebook | Colab |
|---|---|
| LTH_LeNet.ipynb | [Open in Colab](https://colab.research.google.com/github/baransan7/lottery-ticket-reproduction/blob/main/LTH_LeNet.ipynb) |
| LTH_Conv_2.ipynb | [Open in Colab](https://colab.research.google.com/github/baransan7/lottery-ticket-reproduction/blob/main/LTH_Conv_2.ipynb) |
| LTH_Report_Numbers.ipynb | [Open in Colab](https://colab.research.google.com/github/baransan7/lottery-ticket-reproduction/blob/main/LTH_Report_Numbers.ipynb) |

1. *Runtime → Change runtime type → T4 GPU*.
2. Edit only the **Settings** cell (Section 1). Each field is explained above it.
3. *Runtime → Run all*.

`MODE` in the Settings cell decides what the notebook does:

| MODE | What it does | Time on a T4 (LeNet / Conv-2) |
|---|---|---|
| `quick` | very short trainings, only checks that everything works | a few minutes |
| `smoke` | pruning levels 0 to 2 with the paper's settings | about 8 min / about 40 min |
| `full` | the real experiment for the seeds in `SEEDS` | about 70 min / about 6 h per seed |
| `figures` | no training, draws the figures from result zips | a few minutes, no GPU needed |

Things to know before you start:

- **`LTH_Conv_2.ipynb` is saved with `MODE = "full"` and `SEEDS = "3"`**, because its outputs come from that run. If you press *Run all* without changing it, a 6 hour run starts. Set `MODE = "quick"` first.
- The Conv-2 notebook downloads CIFAR-10 once per session, which takes about 20 to 25 minutes. Run `quick`, `smoke` and `full` in the same session if you can.
- Results are not saved to Google Drive. After each seed, the notebook makes a zip with its logs and downloads it. If the session stops, only the running seed is lost: set `SEEDS` to that seed and run again. Do not run the same seed twice.
- In `LTH_LeNet.ipynb`, `RUN_RANDOM_SPARSITY` and `RUN_ONESHOT` are the optional experiments. They add about 35 minutes per seed and are not needed for the report.

### Redraw the figures without training

1. Open `LTH_LeNet.ipynb` or `LTH_Conv_2.ipynb` in Colab and set `MODE = "figures"` (the LeNet notebook is already saved this way). No GPU is needed.
2. Put the five zips of that network directly into `/content`. You can upload them with the Files panel, or add a new cell at the top and run:
   ```
   !git clone --depth 1 https://github.com/baransan7/lottery-ticket-reproduction repo
   !cp repo/results/lenet/*.zip /content/
   ```
   For Conv-2, use `results/conv2` instead. The notebook only looks for zips directly in `/content`, not in subfolders.
3. *Runtime → Run all*. The figures and tables are saved in `lth_figures_full.zip` or `conv2_figures_full.zip`. They are the same as the files in `results/lenet/figures` and `results/conv2/figures`.

### Print the report numbers

Open `LTH_Report_Numbers.ipynb` and use *Runtime → Run all*. Nothing needs to be edited and no GPU is needed. On Colab it clones this repository to get the result zips, then prints the numbers in the order of our report. It takes about a minute.

Note: in the LeNet figures `figure_4a_all_methods` and `figure_4c_oneshot`, the random sparsity and one-shot lines come from seeds 4 and 5 only, although the caption says 5 seeds. These two figures are not used in the report.

## Credits

- Jonathan Frankle and Michael Carbin. *The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks.* ICLR 2019. [arXiv:1803.03635](https://arxiv.org/abs/1803.03635)
- [facebookresearch/open_lth](https://github.com/facebookresearch/open_lth) (MIT License). The notebooks download it at commit `2ce732f`.
