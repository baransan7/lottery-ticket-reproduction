| Result | Paper | Ours (mean ± std) |
|---|---|---|
| Original network: early-stopping iteration | about 2.4K (read from Figure 5) | 2900 ± 71 (5 seeds) |
| Original network: test accuracy at early stopping | about 65.6% (read from Figure 5) | 69.33 ± 0.52% (5 seeds) |
| Original network: validation accuracy at early stopping | 67.6% (Appendix H.2: validation set, 3 trials) | 69.10 ± 0.20% (5 seeds) |
| Original network: test accuracy at iteration 20K | about 64.8% (read from Figure 5) | 68.98 ± 0.80% (5 seeds) |
| Winning ticket at P_m = 8.8%: early-stopping iteration of the original network divided by the ticket's | 3.5x (Section 3, 5 trials; Appendix H.2 reports 4.8x with the same settings, 3 trials) | 1.99 ± 0.09x (5 seeds) |
| Winning tickets: largest speed-up of early stopping (mean over seeds) | 3.5x at P_m = 8.8% (Section 3) | 2.16x at P_m = 17.0% |
| Winning ticket at P_m = 4.6%: test accuracy at early stopping minus the original network | +3.4 pp (Section 3) | -0.11 ± 0.32 pp (5 seeds) |
| Winning tickets: largest gain in test accuracy at early stopping (mean over seeds) | +3.4 pp at P_m = 4.6% (Section 3) | +1.32 pp at P_m = 13.7% |
| P_m from which the winning tickets' test accuracy at early stopping stays below the original network's | below 2% (Section 3: above it for P_m > 2%; in Figure 5 still about +0.5 pp at 0.83%) | 4.6% |
| Random reinit: largest gain in test accuracy at early stopping over the original network (mean over seeds) | about +2.5 pp, at P_m around 26.5-13.7% (read from Figure 5) | +0.35 pp at P_m = 80.1% |
| Random reinit: P_m from which test accuracy at early stopping stays below the original network's | about 3% (read from Figure 5) | 41.2% |
| At P_m = 4.6%: test accuracy at early stopping, winning ticket minus random reinit | about +2.7 pp (read from Figure 5) | +6.29 ± 0.51 pp (5 seeds) |
| At P_m = 8.8%: early-stopping iteration of random reinit divided by the winning ticket's | about 8x (read from Figure 5) | 10.17 ± 0.80x (5 seeds) |
| Winning tickets: largest gain in test accuracy at iteration 20K over the original network (mean over seeds) | about +4.4 pp, at P_m 8.8-7.1% (read from Figure 5) | +2.24 pp at P_m = 17.0% |
| Train accuracy at iteration 20K, winning tickets with P_m >= 2% (lowest mean) | about 100% (Section 3, Appendix D) | 99.49% |
