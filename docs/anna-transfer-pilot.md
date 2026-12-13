# ANNA ink transfer: negative-control receipt and gated next experiment

2026-11-29. Source: [ANNA](https://github.com/the-puzzler/ANNA); [Frontier Lab pilot branch](https://github.com/Svyable/frontier-lab/tree/research/anna-transfer-pilot-2026-11-29/experiments/anna-transfer-pilot). Status: synthetic only, NO PROMOTION, real checkpoint/data unavailable in this execution. No modifications to existing ink models or passport metrics.

Eight paired seeds, equal updates (200), two-layer MLP, baseline vs nearest-neighbor regularizer vs random-neighbor control. Synthetic labels from sinusoidal coordinates; 4 training domains and 4 disjoint holdout domains; label-correlated nuisance reverses at test time. This is not CT data. Mean domain F1: baseline 0.06810, ANNA 0.06958, random 0.06042. Paired bootstrap interval for ANNA minus baseline [-0.00382, 0.00625]. Recall 0.13551 vs 0.13736; effective rank 1.4775 vs 1.4678; training wall time ~0.127s vs 0.377s per run on CPU. No reliable gain; shortcut persists. Do not infer CT or ink improvement.

## Real experiment contract (proposed, not executed)

- Freeze scroll-disjoint train/calibration/test manifests before training; bind physical regions, label provenance, checkpoint, source and config hashes. No overlapping CT or crops across groups. Respect existing model-eval and shortcut-audit contracts.
- Compare same trainable model initialized identically, baseline WD vs ANNA vs random neighbors, at least eight paired seeds. Fit lambda/k only on training/calibration domains, then freeze. Report equal-updates AND equal wall-clock outcomes. Record effective regularizer gradients using objective-audit, representation rank and per-domain failures.
- Use untouched scroll holdout F1, PR-AUC, faint-ink recall at frozen operating threshold, false-positive rate on trusted negatives, and provenance nuisance probe. Bootstrap at physical scroll level (not pixels); if too few independent scrolls report insufficient evidence.
- Promotion requires material improvement (predeclare >=0.02 absolute F1, paired interval lower bound >0), no degradation in faint ink recall or trusted-negative false positive rate beyond 0.01, no collapsed embeddings, and no provenance leak. Keep baseline if any gate is unmet. Never claim readability or Grand Prize readiness.
- Raw data/checkpoints remain outside git. Do not initiate paid training without approved budget. This is an AI-authored experiment receipt and protocol, not real imaging evidence.
