## Evaluation protocol

All models were evaluated with participant-independent five-fold cross-validation (StratifiedGroupKFold by participant; 1568 recordings, 196 participants, eight recordings per participant). Because the dataset fixes one stimulus video for the truthful condition and another for the deceptive condition, condition and stimulus are fully aliased; we therefore interpret all results as discrimination between truthful-condition and deceptive-condition recordings rather than as deception detection per se. The question order also differed between sessions (the incident-retelling and perpetrator-count questions were asked first and last in opposite order), so question identity was reconstructed from protocol order rather than clip index.

To separate behavioural signal from protocol artefacts, the evaluation included five controls:

1. **Duration baseline.** A logistic model on recording duration served as a mandatory baseline, because deceptive answers were shorter than truthful answers for every question (Table 1).
2. **Duration-proxy audit.** Features with |ρ| ≥ 0.6 against duration were removed (e.g., the rPPG spectral length `nfft`, ρ = 1.00; the rPPG pulse-band power fraction, ρ = -0.82). Linguistic counts were replaced by duration-normalised rates (words per second, characters per word).
3. **Incremental value.** Each stream was added to the duration-only model, and the change in AUC was estimated with a participant-clustered paired bootstrap (1,000 resamples).
4. **Within-pair discrimination.** Each participant answered each question once per condition, giving 784 truthful–deceptive pairs matched on participant and question. Pairwise accuracy is the probability that the deceptive recording of a pair receives the higher score. It was computed for all pairs and for pairs whose durations differed by at most 1 s (n = 157) or 2 s (n = 287).
5. **Leave-one-question-out.** In a strict variant, the held-out question and the held-out participant fold were both excluded from training.

ALIGN meta-features (P_external, R_ALIGN, I_ALIGN) were computed from out-of-fold stream probabilities, and meta-classifiers were cross-fitted on the same folds. Hyperparameters were fixed a priori. A nested sensitivity analysis (inner participant-grouped four-fold search over logistic-regression and gradient-boosting grids) is reported in the Supplement.
