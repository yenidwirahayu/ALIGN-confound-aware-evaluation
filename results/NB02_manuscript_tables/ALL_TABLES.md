# ALIGN manuscript tables — NB02_ALIGN_v20_20261214T032126Z

Sources: NB01e = `NB01e_ALIGN_ConfoundControlled_20261214T024933Z`; NB01f = `NB01f_ALIGN_NestedSensitivity_20261214T025053Z`


## T1_duration_by_question

_Recording duration by question content and condition. Question order differed between sessions (positions 1 and 4 swapped); stimulus video is fully aliased with condition._

| question | position_truthful | position_deceptive | n_per_condition | median_dur_truthful_s | median_dur_deceptive_s | auc_shorter_is_deceptive |
|---|---|---|---|---|---|---|
| Retell incident | 1 | 4 | 196 | 25.220 | 20.500 | 0.575 |
| Scene atmosphere | 2 | 2 | 196 | 10.970 | 7.520 | 0.656 |
| Perpetrator characteristics | 3 | 3 | 196 | 13.100 | 9.770 | 0.664 |
| Number of perpetrators | 4 | 1 | 196 | 6.630 | 5.520 | 0.570 |
| All |  |  | 784 | 12.370 | 9.570 | 0.586 |


## T2_rppg_reliability_tiers

_rPPG-derived proxy extraction was attempted for all 1568 recordings; 1512 (96.4%) produced a computable proxy. Tiers are duration-aware and are not physiological validation._

| reliability_tier | Deceptive | Truthful | Total |
|---|---|---|---|
| high | 46 | 72 | 118 |
| moderate | 81 | 111 | 192 |
| limited | 245 | 300 | 545 |
| very_limited | 377 | 280 | 657 |
| failed | 35 | 21 | 56 |


## T2b_rppg_failure_reasons

_Reasons for rPPG proxy extraction failure._

| failure_reason | n |
|---|---|
| INSUFFICIENT_CONSECUTIVE_STRICT_VALID_SUPPORT_FOR_POS_PROXY | 56 |


## T3_duration_proxy_audit

_Duration-proxy audit. Features with absolute Spearman rho >= 0.6 against recording duration were removed from the clean feature sets; text counts were replaced by duration-normalised rates._

| feature | spearman_rho_with_duration | univariate_auc | decision |
|---|---|---|---|
| rppg_nfft | 1.000 | 0.583 | excluded (duration proxy) |
| rppg_final_strict_frames | 1.000 | 0.587 | excluded (duration proxy) |
| rppg_snr_proxy | -0.825 | 0.575 | excluded (duration proxy) |
| rppg_dominant_frequency_confidence | -0.825 | 0.575 | excluded (duration proxy) |
| rppg_signal_range | 0.279 | 0.542 | retained in clean set |
| rppg_signal_std | 0.152 | 0.529 | retained in clean set |
| rppg_signal_energy | 0.152 | 0.529 | retained in clean set |
| mean_hr_proxy | -0.042 | 0.516 | retained in clean set |
| rppg_motion_artifact_index | 0.006 | 0.507 | retained in clean set |
| text_id_word_count_id | 0.886 | 0.629 | excluded (duration proxy) |
| text_en_word_count_en | 0.889 | 0.634 | excluded (duration proxy) |
| text_en_complexity_en | 0.830 | 0.625 | excluded (duration proxy) |
| text_en_lexical_diversity_en | -0.710 | 0.620 | excluded (duration proxy) |


## T4_stream_auc_and_incremental

_Participant-independent out-of-fold ROC-AUC per stream (95% participant-clustered bootstrap CI) and incremental AUC when the stream is added to a duration-only logistic model._

| stream_label | auc | auc_lo | auc_hi | auc_with_duration | delta_auc_over_duration | delta_lo | delta_hi | p_delta |
|---|---|---|---|---|---|---|---|---|
| Duration only (baseline) | 0.586 | 0.568 | 0.602 |  |  |  |  |  |
| rPPG proxy (clean) | 0.527 | 0.498 | 0.555 | 0.588 | 0.002 | -0.003 | 0.008 | 0.430 |
| Linguistic rate (clean) | 0.673 | 0.647 | 0.700 | 0.677 | 0.091 | 0.067 | 0.114 | 0.000 |
| Facial/iris landmarks | 0.513 | 0.485 | 0.547 | 0.581 | -0.005 | -0.014 | 0.004 | 0.270 |
| Upper-body pose | 0.506 | 0.478 | 0.536 | 0.581 | -0.005 | -0.008 | -0.002 | 0.006 |
| Acoustic | 0.602 | 0.576 | 0.629 | 0.609 | 0.024 | 0.003 | 0.045 | 0.028 |
| Linguistic (NB01 stream) | 0.673 | 0.645 | 0.700 | 0.677 | 0.091 | 0.066 | 0.115 | 0.000 |


## T5_fusion_and_align_comparisons

_Fusion comparisons. Delta = AUC(model_a) - AUC(model_b) with participant-clustered paired bootstrap 95% CI._

| source | model_a | model_b | auc | auc_lo | auc_hi | delta | delta_lo | delta_hi | p_two_sided |
|---|---|---|---|---|---|---|---|---|---|
| NB01e cross-fitted (clean streams) | ALIGN (+P_ext,R,I) | Stacking | 0.669 | 0.643 | 0.693 | -0.003 | -0.005 | -0.000 | 0.024 |
| NB01e cross-fitted (clean streams) | ALIGN + dur | Stacking + dur | 0.670 | 0.642 | 0.696 | -0.003 | -0.005 | -0.000 | 0.026 |
| NB01e cross-fitted (clean streams) | Stacking | External only (no physio) | 0.671 | 0.645 | 0.697 | 0.000 | -0.003 | 0.003 | 0.868 |
| NB01e cross-fitted (clean streams) | Stacking + dur | External only + dur | 0.672 | 0.646 | 0.697 | -0.000 | -0.002 | 0.002 | 0.978 |
| NB01e cross-fitted (clean streams) | External only + dur | Duration only | 0.672 | 0.646 | 0.698 | 0.086 | 0.060 | 0.113 | 0.000 |
| NB01e cross-fitted (clean streams) | Stacking + dur | Duration only | 0.672 | 0.647 | 0.697 | 0.086 | 0.062 | 0.112 | 0.000 |
| NB01 nested (v4.5 streams) | Nested_ALIGN_Fusion_HistGB | Nested_Stacking_Without_ALIGN_HistGB | 0.666 |  |  | -0.000 | -0.001 | 0.001 | 0.652 |
| NB01 nested (v4.5 streams) | Nested_ALIGN_Fusion_HistGB | Nested_ALIGN_Without_R_and_I_HistGB | 0.666 |  |  | -0.000 | -0.001 | 0.001 | 0.648 |
| NB01 nested (v4.5 streams) | Nested_ALIGN_Fusion_HistGB | Nested_Early_Multimodal_HistGB | 0.666 |  |  | 0.036 | 0.010 | 0.061 | 0.004 |
| NB01 nested (v4.5 streams) | Nested_ALIGN_WithoutText_NonSem_HistGB | Nested_Early_NonSemantic_HistGB | 0.586 |  |  | 0.008 | -0.017 | 0.031 | 0.556 |
| NB01 nested (v4.5 streams) | Nested_ALIGN_Fusion_HistGB | Nested_Early_NonSemantic_HistGB | 0.666 |  |  | 0.088 | 0.058 | 0.117 | 0.001 |


## T6_pairwise_accuracy

_Within-participant, within-question pairwise accuracy: probability that the deceptive recording receives the higher score than the truthful recording of the same participant answering the same question (0.5 = chance). dd = absolute duration difference within the pair._

| score | all (n=784) | dd<=1s (n=157) | dd<=2s (n=287) |
|---|---|---|---|
| neg_duration | 0.650 [0.61, 0.69] | 0.449 [0.38, 0.52] | 0.517 [0.46, 0.57] |
| P_physio_clean | 0.516 [0.48, 0.55] | 0.449 [0.37, 0.53] | 0.479 [0.42, 0.54] |
| P_text_clean | 0.700 [0.67, 0.73] | 0.675 [0.59, 0.75] | 0.676 [0.62, 0.74] |
| P_audio_nb01 | 0.628 [0.59, 0.67] | 0.611 [0.54, 0.69] | 0.634 [0.58, 0.69] |
| P_visual_nb01 | 0.513 [0.48, 0.56] | 0.541 [0.45, 0.63] | 0.537 [0.47, 0.60] |
| P_external_mean | 0.679 [0.64, 0.71] | 0.643 [0.57, 0.72] | 0.652 [0.59, 0.71] |
| R_ALIGN_clean | 0.510 [0.47, 0.55] | 0.497 [0.41, 0.58] | 0.523 [0.46, 0.58] |
| I_ALIGN_clean | 0.497 [0.46, 0.53] | 0.510 [0.44, 0.59] | 0.526 [0.47, 0.58] |
| Stacking | 0.713 [0.68, 0.75] | 0.656 [0.58, 0.73] | 0.672 [0.61, 0.73] |
| ALIGN (+P_ext,R,I) | 0.695 [0.66, 0.73] | 0.637 [0.56, 0.71] | 0.652 [0.59, 0.71] |
| External only (no physio) | 0.703 [0.67, 0.74] | 0.662 [0.59, 0.73] | 0.666 [0.60, 0.72] |
| nb01_Nested_ALIGN_Fusion_HistGB | 0.695 [0.66, 0.73] | 0.637 [0.56, 0.71] | 0.655 [0.59, 0.71] |
| nb01_Nested_Early_Multimodal_HistGB | 0.673 [0.64, 0.71] | 0.688 [0.61, 0.76] | 0.686 [0.63, 0.75] |


## T6b_pairwise_by_question

_Pairwise accuracy by question content (all pairs)._

| score | Scene atmosphere (n=196) | Perpetrator characteristics (n=196) | Number of perpetrators (n=196) | Retell incident (n=196) |
|---|---|---|---|---|
| neg_duration | 0.691 [0.62, 0.75] | 0.773 [0.71, 0.84] | 0.538 [0.47, 0.61] | 0.597 [0.53, 0.66] |
| P_physio_clean | 0.518 [0.44, 0.59] | 0.569 [0.50, 0.64] | 0.482 [0.41, 0.55] | 0.495 [0.42, 0.56] |
| P_text_clean | 0.679 [0.61, 0.74] | 0.691 [0.62, 0.76] | 0.699 [0.64, 0.76] | 0.730 [0.67, 0.79] |
| P_audio_nb01 | 0.645 [0.58, 0.71] | 0.620 [0.55, 0.69] | 0.694 [0.63, 0.76] | 0.551 [0.48, 0.62] |
| P_visual_nb01 | 0.485 [0.42, 0.56] | 0.556 [0.49, 0.62] | 0.541 [0.47, 0.61] | 0.469 [0.40, 0.54] |
| P_external_mean | 0.658 [0.59, 0.72] | 0.668 [0.60, 0.73] | 0.704 [0.63, 0.77] | 0.684 [0.62, 0.74] |
| R_ALIGN_clean | 0.500 [0.43, 0.57] | 0.541 [0.47, 0.61] | 0.531 [0.46, 0.60] | 0.469 [0.40, 0.55] |
| I_ALIGN_clean | 0.505 [0.44, 0.58] | 0.587 [0.52, 0.66] | 0.505 [0.43, 0.57] | 0.393 [0.33, 0.45] |
| Stacking | 0.699 [0.64, 0.77] | 0.724 [0.66, 0.79] | 0.689 [0.62, 0.76] | 0.740 [0.68, 0.80] |
| ALIGN (+P_ext,R,I) | 0.699 [0.63, 0.77] | 0.679 [0.61, 0.74] | 0.679 [0.62, 0.74] | 0.724 [0.66, 0.79] |
| External only (no physio) | 0.689 [0.63, 0.75] | 0.709 [0.64, 0.77] | 0.684 [0.62, 0.74] | 0.730 [0.66, 0.79] |
| nb01_Nested_ALIGN_Fusion_HistGB | 0.663 [0.60, 0.73] | 0.689 [0.63, 0.75] | 0.709 [0.65, 0.78] | 0.719 [0.66, 0.78] |
| nb01_Nested_Early_Multimodal_HistGB | 0.633 [0.57, 0.70] | 0.622 [0.55, 0.69] | 0.724 [0.66, 0.79] | 0.714 [0.66, 0.78] |


## T7_loqo_question_content

_Strict leave-one-question-out ROC-AUC (held-out question content and held-out participant fold)._

| feature_set | Scene atmosphere | Perpetrator characteristics | Number of perpetrators | Retell incident |
|---|---|---|---|---|
| audio | 0.581 | 0.568 | 0.599 | 0.551 |
| duration_only | 0.660 | 0.665 | 0.572 | 0.572 |
| physio_clean | 0.533 | 0.516 | 0.523 | 0.478 |
| text_clean | 0.521 | 0.575 | 0.566 | 0.525 |


## S1_track1a_best_per_feature_set

_Supplementary: best model per original feature set (NB01 v4.5, Track 1A). dur_prob_spearman_r = correlation between predicted probability and duration._

| modality | model | n_features | oof_roc_auc | auc_ci95_low | auc_ci95_high | oof_balanced_acc | dur_prob_spearman_r |
|---|---|---|---|---|---|---|---|
| X_text | HistGB | 5.000 | 0.673 | 0.645 | 0.700 | 0.619 | -0.269 |
| X_text_counts_original | MLP_Tabular | 8.000 | 0.668 | 0.645 | 0.691 | 0.623 | -0.702 |
| X_audio | LogReg_L2 | 95.000 | 0.632 | 0.606 | 0.658 | 0.596 | -0.341 |
| X_multimodal_all | HistGB | 3112.000 | 0.631 | 0.603 | 0.659 | 0.602 | -0.330 |
| X_without_duration_all | HistGB | 3112.000 | 0.631 | 0.603 | 0.659 | 0.602 | -0.330 |
| X_without_rppg | HistGB | 3106.000 | 0.630 | 0.601 | 0.658 | 0.593 | -0.330 |
| X_without_text_non_semantic | RandomForest | 3107.000 | 0.607 | 0.581 | 0.632 | 0.568 | -0.358 |
| X_duration_only | LogReg_L2 | 2.000 | 0.586 | 0.568 | 0.602 | 0.575 | -1.000 |
| X_physio_with_dur | MLP_Tabular | 12.000 | 0.576 | 0.556 | 0.595 | 0.562 | -0.835 |
| X_physio_with_quality | ExtraTrees | 8.000 | 0.569 | 0.546 | 0.592 | 0.555 | -0.629 |
| X_visual | MLP_Tabular | 2868.000 | 0.547 | 0.513 | 0.580 | 0.535 | -0.034 |
| X_pose_full | HistGB | 198.000 | 0.541 | 0.513 | 0.570 | 0.527 | -0.095 |
| X_physio_quality_weighted | LogReg_L2 | 6.000 | 0.540 | 0.515 | 0.567 | 0.527 | -0.230 |
| X_physio_signal_only | LogReg_L2 | 6.000 | 0.540 | 0.516 | 0.565 | 0.532 | -0.231 |
| X_pose_upper | LogReg_L2 | 138.000 | 0.532 | 0.505 | 0.562 | 0.526 | -0.104 |


## S2_nested_primary_comparison

_Supplementary: nested evaluation (NB01 v4.5)._

| modality | claim_role | oof_roc_auc | auc_ci95_low | auc_ci95_high | oof_balanced_acc | oof_brier | oof_ece_10bin | dur_prob_spearman_r |
|---|---|---|---|---|---|---|---|---|
| Nested_Early_Multimodal_HistGB | nested_early_fusion_baseline | 0.631 | 0.603 | 0.659 | 0.602 | 0.244 | 0.065 | -0.330 |
| Nested_Early_NonSemantic_HistGB | nested_nonsemantic_baseline | 0.579 | 0.550 | 0.609 | 0.552 | 0.257 | 0.095 | -0.360 |
| Nested_Stacking_Without_ALIGN_HistGB | primary_nested_baseline | 0.667 | 0.640 | 0.695 | 0.616 | 0.228 | 0.016 | -0.374 |
| Nested_ALIGN_Without_R_and_I_HistGB | nested_ablation_baseline | 0.667 | 0.640 | 0.695 | 0.617 | 0.228 | 0.015 | -0.374 |
| Nested_ALIGN_Fusion_HistGB | primary_nested_candidate | 0.666 | 0.639 | 0.694 | 0.621 | 0.228 | 0.012 | -0.375 |
| Nested_ALIGN_WithoutText_NonSem_HistGB | nested_nonsemantic_sensitivity | 0.586 | 0.559 | 0.614 | 0.559 | 0.245 | 0.019 | -0.426 |


## S3_sensitivity_fixed_vs_tuned

_Supplementary: fixed vs nested-tuned stream AUC._

| stream | auc_fixed | auc_tuned | tuned_ci | delta_tuned_minus_fixed | delta_ci | p |
|---|---|---|---|---|---|---|
| text_clean | 0.673 | 0.670 | [0.642, 0.697] | -0.003 | [-0.013, 0.007] | 0.586 |
| audio | 0.602 | 0.619 | [0.593, 0.644] | 0.017 | [-0.004, 0.038] | 0.130 |
| physio_clean | 0.527 | 0.538 | [0.511, 0.565] | 0.012 | [-0.020, 0.042] | 0.492 |


## S4_sensitivity_fusion_tuned

_Supplementary: fusion comparisons with nested-tuned streams and meta-model._

| model_a | model_b | auc | auc_lo | auc_hi | delta | delta_lo | delta_hi | p_two_sided |
|---|---|---|---|---|---|---|---|---|
| ALIGN | Stacking | 0.670 | 0.643 | 0.696 | 0.004 | -0.001 | 0.009 | 0.144 |
| ALIGN + dur | Stacking + dur | 0.670 | 0.641 | 0.696 | -0.003 | -0.007 | 0.001 | 0.190 |
| Stacking | External only | 0.666 | 0.640 | 0.693 | 0.000 | -0.004 | 0.005 | 0.846 |
| Stacking | Text clean only | 0.666 | 0.639 | 0.694 | -0.002 | -0.013 | 0.009 | 0.766 |
| Stacking + dur | duration_only | 0.673 | 0.647 | 0.698 | 0.087 | 0.062 | 0.111 | 0.000 |


## S5_chosen_hyperparameters

_Supplementary: hyperparameters selected per outer fold._

| stream | outer_fold | inner_auc | family | max_depth | learning_rate | max_iter | min_samples_leaf | C |
|---|---|---|---|---|---|---|---|---|
| text_clean | 0 | 0.661 | HistGB | 2.000 | 0.100 | 100.000 | 10.000 |  |
| text_clean | 1 | 0.671 | HistGB | 4.000 | 0.030 | 100.000 | 10.000 |  |
| text_clean | 2 | 0.665 | HistGB | 4.000 | 0.030 | 100.000 | 10.000 |  |
| text_clean | 3 | 0.658 | HistGB | 4.000 | 0.030 | 100.000 | 10.000 |  |
| text_clean | 4 | 0.685 | HistGB | 4.000 | 0.030 | 300.000 | 10.000 |  |
| audio | 0 | 0.634 | LogReg |  |  |  |  | 10.000 |
| audio | 1 | 0.666 | LogReg |  |  |  |  | 0.100 |
| audio | 2 | 0.622 | HistGB | 2.000 | 0.030 | 100.000 | 10.000 |  |
| audio | 3 | 0.628 | LogReg |  |  |  |  | 0.010 |
| audio | 4 | 0.649 | LogReg |  |  |  |  | 1.000 |
| physio_clean | 0 | 0.548 | HistGB | 4.000 | 0.030 | 100.000 | 10.000 |  |
| physio_clean | 1 | 0.564 | LogReg |  |  |  |  | 1.000 |
| physio_clean | 2 | 0.558 | LogReg |  |  |  |  | 1.000 |
| physio_clean | 3 | 0.565 | LogReg |  |  |  |  | 10.000 |
| physio_clean | 4 | 0.556 | LogReg |  |  |  |  | 10.000 |
| inc_text_clean | 0 | 0.662 | LogReg |  |  |  |  | 0.100 |
| inc_text_clean | 1 | 0.673 | LogReg |  |  |  |  | 0.100 |
| inc_text_clean | 2 | 0.677 | LogReg |  |  |  |  | 0.100 |
| inc_text_clean | 3 | 0.664 | LogReg |  |  |  |  | 1.000 |
| inc_text_clean | 4 | 0.685 | LogReg |  |  |  |  | 0.100 |
| inc_audio | 0 | 0.612 | LogReg |  |  |  |  | 0.010 |
| inc_audio | 1 | 0.640 | LogReg |  |  |  |  | 0.010 |
| inc_audio | 2 | 0.627 | LogReg |  |  |  |  | 0.010 |
| inc_audio | 3 | 0.619 | LogReg |  |  |  |  | 0.010 |
| inc_audio | 4 | 0.619 | LogReg |  |  |  |  | 0.010 |
| inc_physio_clean | 0 | 0.579 | LogReg |  |  |  |  | 0.100 |
| inc_physio_clean | 1 | 0.589 | LogReg |  |  |  |  | 10.000 |
| inc_physio_clean | 2 | 0.579 | LogReg |  |  |  |  | 10.000 |
| inc_physio_clean | 3 | 0.581 | LogReg |  |  |  |  | 1.000 |
| inc_physio_clean | 4 | 0.581 | LogReg |  |  |  |  | 10.000 |
| meta_Stacking | 0 | 0.658 | LogReg |  |  |  |  | 0.100 |
| meta_Stacking | 1 | 0.683 | LogReg |  |  |  |  | 0.010 |
| meta_Stacking | 2 | 0.680 | LogReg |  |  |  |  | 0.100 |
| meta_Stacking | 3 | 0.668 | LogReg |  |  |  |  | 0.010 |
| meta_Stacking | 4 | 0.688 | LogReg |  |  |  |  | 1.000 |
| meta_ALIGN | 0 | 0.659 | LogReg |  |  |  |  | 0.100 |
| meta_ALIGN | 1 | 0.683 | LogReg |  |  |  |  | 0.010 |
| meta_ALIGN | 2 | 0.684 | LogReg |  |  |  |  | 0.100 |
| meta_ALIGN | 3 | 0.668 | LogReg |  |  |  |  | 0.010 |
| meta_ALIGN | 4 | 0.687 | LogReg |  |  |  |  | 0.010 |
| meta_External only | 0 | 0.661 | LogReg |  |  |  |  | 0.010 |
| meta_External only | 1 | 0.683 | LogReg |  |  |  |  | 0.010 |
| meta_External only | 2 | 0.686 | LogReg |  |  |  |  | 0.010 |
| meta_External only | 3 | 0.669 | LogReg |  |  |  |  | 0.010 |
| meta_External only | 4 | 0.689 | LogReg |  |  |  |  | 10.000 |
| meta_Text clean only | 0 | 0.659 | LogReg |  |  |  |  | 10.000 |
| meta_Text clean only | 1 | 0.670 | LogReg |  |  |  |  | 10.000 |
| meta_Text clean only | 2 | 0.676 | LogReg |  |  |  |  | 10.000 |
| meta_Text clean only | 3 | 0.662 | LogReg |  |  |  |  | 10.000 |
| meta_Text clean only | 4 | 0.684 | LogReg |  |  |  |  | 10.000 |
| meta_Stacking + dur | 0 | 0.660 | LogReg |  |  |  |  | 0.100 |
| meta_Stacking + dur | 1 | 0.683 | LogReg |  |  |  |  | 0.010 |
| meta_Stacking + dur | 2 | 0.682 | LogReg |  |  |  |  | 0.010 |
| meta_Stacking + dur | 3 | 0.669 | LogReg |  |  |  |  | 0.010 |
| meta_Stacking + dur | 4 | 0.688 | LogReg |  |  |  |  | 0.010 |
| meta_ALIGN + dur | 0 | 0.660 | LogReg |  |  |  |  | 0.100 |
| meta_ALIGN + dur | 1 | 0.684 | LogReg |  |  |  |  | 0.010 |
| meta_ALIGN + dur | 2 | 0.685 | LogReg |  |  |  |  | 1.000 |
| meta_ALIGN + dur | 3 | 0.669 | LogReg |  |  |  |  | 0.010 |
| meta_ALIGN + dur | 4 | 0.688 | LogReg |  |  |  |  | 0.010 |


## S6_sensitivity_pairwise_tuned

_Supplementary: pairwise accuracy with tuned models._

| subset | n_pairs | score | pair_acc | ci_lo | ci_hi |
|---|---|---|---|---|---|
| all | 784 | text_clean_tuned | 0.698 | 0.664 | 0.731 |
| all | 784 | audio_tuned | 0.668 | 0.631 | 0.703 |
| all | 784 | physio_clean_tuned | 0.545 | 0.509 | 0.584 |
| all | 784 | R_ALIGN_tuned | 0.480 | 0.443 | 0.515 |
| all | 784 | I_ALIGN_tuned | 0.486 | 0.448 | 0.526 |
| all | 784 | Stacking_tuned | 0.705 | 0.667 | 0.741 |
| all | 784 | ALIGN_tuned | 0.704 | 0.670 | 0.744 |
| dd<=1s | 157 | text_clean_tuned | 0.656 | 0.579 | 0.731 |
| dd<=1s | 157 | audio_tuned | 0.656 | 0.584 | 0.731 |
| dd<=1s | 157 | physio_clean_tuned | 0.475 | 0.397 | 0.554 |
| dd<=1s | 157 | R_ALIGN_tuned | 0.490 | 0.414 | 0.562 |
| dd<=1s | 157 | I_ALIGN_tuned | 0.446 | 0.383 | 0.517 |
| dd<=1s | 157 | Stacking_tuned | 0.637 | 0.562 | 0.714 |
| dd<=1s | 157 | ALIGN_tuned | 0.611 | 0.535 | 0.693 |
| dd<=2s | 287 | text_clean_tuned | 0.672 | 0.624 | 0.723 |
| dd<=2s | 287 | audio_tuned | 0.666 | 0.612 | 0.719 |
| dd<=2s | 287 | physio_clean_tuned | 0.483 | 0.424 | 0.541 |
| dd<=2s | 287 | R_ALIGN_tuned | 0.484 | 0.429 | 0.542 |
| dd<=2s | 287 | I_ALIGN_tuned | 0.460 | 0.401 | 0.516 |
| dd<=2s | 287 | Stacking_tuned | 0.666 | 0.612 | 0.715 |
| dd<=2s | 287 | ALIGN_tuned | 0.648 | 0.590 | 0.702 |


## S7_fairness_disparity

_Supplementary: subgroup performance disparities (model-performance variation, not group traits)._

| experiment | dimension | n_subgroups_evaluated | min_subgroup_n | max_subgroup_n | roc_auc_min | roc_auc_max | roc_auc_disparity_gap | balanced_acc_disparity_gap | equal_opportunity_tpr_gap | predictive_equality_fpr_gap |
|---|---|---|---|---|---|---|---|---|---|---|
| PhysioSignalOnly_HistGB | ethnicity | 6 | 200 | 344 | 0.491 | 0.551 | 0.060 | 0.069 | 0.123 | 0.138 |
| PhysioSignalOnly_HistGB | DISC | 4 | 224 | 544 | 0.483 | 0.577 | 0.094 | 0.045 | 0.091 | 0.085 |
| PhysioSignalOnly_HistGB | gender | 2 | 776 | 792 | 0.518 | 0.534 | 0.016 | 0.035 | 0.018 | 0.053 |
| PhysioSignalOnly_HistGB | education | 2 | 736 | 832 | 0.522 | 0.530 | 0.008 | 0.005 | 0.037 | 0.047 |
| PhysioSignalOnly_HistGB | order_effect | 2 | 360 | 1208 | 0.521 | 0.547 | 0.026 | 0.017 | 0.003 | 0.030 |
| PhysioSignalOnly_HistGB | question_id | 4 | 392 | 392 | 0.499 | 0.587 | 0.088 | 0.069 | 0.158 | 0.128 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.431 | 0.564 | 0.133 | 0.100 | 0.135 | 0.292 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.419 | 0.564 | 0.145 | 0.120 | 0.237 | 0.434 |
| Visual_HistGB | ethnicity | 6 | 200 | 344 | 0.460 | 0.564 | 0.105 | 0.074 | 0.163 | 0.246 |
| Visual_HistGB | DISC | 4 | 224 | 544 | 0.491 | 0.553 | 0.062 | 0.071 | 0.052 | 0.143 |
| Visual_HistGB | gender | 2 | 776 | 792 | 0.463 | 0.559 | 0.095 | 0.069 | 0.089 | 0.049 |
| Visual_HistGB | education | 2 | 736 | 832 | 0.480 | 0.543 | 0.062 | 0.040 | 0.058 | 0.021 |
| Visual_HistGB | order_effect | 2 | 360 | 1208 | 0.501 | 0.555 | 0.054 | 0.026 | 0.014 | 0.038 |
| Visual_HistGB | question_id | 4 | 392 | 392 | 0.480 | 0.553 | 0.074 | 0.076 | 0.143 | 0.092 |
| Visual_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.485 | 0.561 | 0.076 | 0.102 | 0.133 | 0.072 |
| Visual_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.450 | 0.544 | 0.094 | 0.071 | 0.104 | 0.126 |
| Audio_HistGB | ethnicity | 6 | 200 | 344 | 0.581 | 0.632 | 0.051 | 0.065 | 0.173 | 0.169 |
| Audio_HistGB | DISC | 4 | 224 | 544 | 0.559 | 0.621 | 0.062 | 0.064 | 0.053 | 0.115 |
| Audio_HistGB | gender | 2 | 776 | 792 | 0.597 | 0.605 | 0.008 | 0.018 | 0.083 | 0.046 |
| Audio_HistGB | education | 2 | 736 | 832 | 0.581 | 0.621 | 0.040 | 0.024 | 0.032 | 0.080 |
| Audio_HistGB | order_effect | 2 | 360 | 1208 | 0.590 | 0.640 | 0.050 | 0.045 | 0.085 | 0.005 |
| Audio_HistGB | question_id | 4 | 392 | 392 | 0.552 | 0.659 | 0.107 | 0.122 | 0.464 | 0.219 |
| Audio_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.531 | 0.600 | 0.068 | 0.091 | 0.688 | 0.531 |
| Audio_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.522 | 0.601 | 0.078 | 0.089 | 0.663 | 0.542 |
| Text_HistGB | ethnicity | 6 | 200 | 344 | 0.628 | 0.718 | 0.089 | 0.066 | 0.179 | 0.089 |
| Text_HistGB | DISC | 4 | 224 | 544 | 0.645 | 0.688 | 0.043 | 0.029 | 0.138 | 0.082 |
| Text_HistGB | gender | 2 | 776 | 792 | 0.672 | 0.673 | 0.002 | 0.008 | 0.049 | 0.064 |
| Text_HistGB | education | 2 | 736 | 832 | 0.666 | 0.681 | 0.015 | 0.004 | 0.098 | 0.090 |
| Text_HistGB | order_effect | 2 | 360 | 1208 | 0.643 | 0.772 | 0.130 | 0.080 | 0.167 | 0.006 |
| Text_HistGB | question_id | 4 | 392 | 392 | 0.656 | 0.737 | 0.081 | 0.059 | 0.173 | 0.291 |
| Text_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.637 | 0.689 | 0.052 | 0.060 | 0.250 | 0.348 |
| Text_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.581 | 0.689 | 0.108 | 0.072 | 0.300 | 0.444 |
| Early_WithoutDuration_HistGB | ethnicity | 6 | 200 | 344 | 0.598 | 0.670 | 0.072 | 0.091 | 0.114 | 0.189 |
| Early_WithoutDuration_HistGB | DISC | 4 | 224 | 544 | 0.579 | 0.676 | 0.097 | 0.092 | 0.186 | 0.156 |
| Early_WithoutDuration_HistGB | gender | 2 | 776 | 792 | 0.623 | 0.640 | 0.017 | 0.006 | 0.073 | 0.084 |
| Early_WithoutDuration_HistGB | education | 2 | 736 | 832 | 0.608 | 0.652 | 0.045 | 0.021 | 0.118 | 0.159 |
| Early_WithoutDuration_HistGB | order_effect | 2 | 360 | 1208 | 0.605 | 0.715 | 0.110 | 0.077 | 0.118 | 0.036 |
| Early_WithoutDuration_HistGB | question_id | 4 | 392 | 392 | 0.598 | 0.684 | 0.086 | 0.049 | 0.352 | 0.291 |
| Early_WithoutDuration_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.612 | 0.625 | 0.013 | 0.053 | 0.374 | 0.352 |
| Early_WithoutDuration_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.582 | 0.625 | 0.043 | 0.053 | 0.364 | 0.417 |
| Early_NonSemantic_HistGB | ethnicity | 6 | 200 | 344 | 0.563 | 0.594 | 0.031 | 0.025 | 0.152 | 0.191 |
| Early_NonSemantic_HistGB | DISC | 4 | 224 | 544 | 0.527 | 0.605 | 0.077 | 0.078 | 0.053 | 0.176 |
| Early_NonSemantic_HistGB | gender | 2 | 776 | 792 | 0.569 | 0.588 | 0.019 | 0.029 | 0.077 | 0.136 |
| Early_NonSemantic_HistGB | education | 2 | 736 | 832 | 0.566 | 0.593 | 0.027 | 0.014 | 0.114 | 0.142 |
| Early_NonSemantic_HistGB | order_effect | 2 | 360 | 1208 | 0.562 | 0.635 | 0.074 | 0.044 | 0.070 | 0.018 |
| Early_NonSemantic_HistGB | question_id | 4 | 392 | 392 | 0.518 | 0.641 | 0.123 | 0.064 | 0.378 | 0.250 |
| Early_NonSemantic_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.515 | 0.619 | 0.104 | 0.097 | 0.477 | 0.425 |
| Early_NonSemantic_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.515 | 0.587 | 0.072 | 0.070 | 0.524 | 0.548 |
| Early_Multimodal_HistGB | ethnicity | 6 | 200 | 344 | 0.598 | 0.670 | 0.072 | 0.091 | 0.114 | 0.189 |
| Early_Multimodal_HistGB | DISC | 4 | 224 | 544 | 0.579 | 0.676 | 0.097 | 0.092 | 0.186 | 0.156 |
| Early_Multimodal_HistGB | gender | 2 | 776 | 792 | 0.623 | 0.640 | 0.017 | 0.006 | 0.073 | 0.084 |
| Early_Multimodal_HistGB | education | 2 | 736 | 832 | 0.608 | 0.652 | 0.045 | 0.021 | 0.118 | 0.159 |
| Early_Multimodal_HistGB | order_effect | 2 | 360 | 1208 | 0.605 | 0.715 | 0.110 | 0.077 | 0.118 | 0.036 |
| Early_Multimodal_HistGB | question_id | 4 | 392 | 392 | 0.598 | 0.684 | 0.086 | 0.049 | 0.352 | 0.291 |
| Early_Multimodal_HistGB | duration_tier_v34 | 5 | 118 | 545 | 0.612 | 0.625 | 0.013 | 0.053 | 0.374 | 0.352 |
| Early_Multimodal_HistGB | rppg_reliability_tier | 5 | 56 | 657 | 0.582 | 0.625 | 0.043 | 0.053 | 0.364 | 0.417 |
| LateFusion_EqualMean_HistGB | ethnicity | 6 | 200 | 344 | 0.605 | 0.682 | 0.077 | 0.073 | 0.195 | 0.122 |
| LateFusion_EqualMean_HistGB | DISC | 4 | 224 | 544 | 0.629 | 0.660 | 0.032 | 0.018 | 0.111 | 0.076 |
| LateFusion_EqualMean_HistGB | gender | 2 | 776 | 792 | 0.650 | 0.651 | 0.001 | 0.006 | 0.066 | 0.053 |
| LateFusion_EqualMean_HistGB | education | 2 | 736 | 832 | 0.621 | 0.675 | 0.055 | 0.025 | 0.025 | 0.075 |


## S8_subgroup_audit

_Supplementary: subgroup audit._

| experiment | dimension | subgroup | n_participants | small_subgroup_warning | n | n_lie | n_truth | accuracy | balanced_accuracy | roc_auc | f1 | precision | recall_tpr | specificity_tnr | fpr | brier | log_loss | ece_10bin | auc_ci95_low | auc_ci95_high | acc_ci95_low | acc_ci95_high |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PhysioSignalOnly_HistGB | ethnicity | Bataknese | 31 | False | 248 | 124 | 124 | 0.512 | 0.512 | 0.539 | 0.467 | 0.515 | 0.427 | 0.597 | 0.403 | 0.253 | 0.701 | 0.088 | 0.471 | 0.609 | 0.452 | 0.573 |
| PhysioSignalOnly_HistGB | ethnicity | BugisMakassarese | 36 | False | 288 | 144 | 144 | 0.531 | 0.531 | 0.551 | 0.526 | 0.532 | 0.521 | 0.542 | 0.458 | 0.255 | 0.707 | 0.063 | 0.488 | 0.612 | 0.486 | 0.576 |
| PhysioSignalOnly_HistGB | ethnicity | Javanese | 30 | False | 240 | 120 | 120 | 0.492 | 0.492 | 0.491 | 0.508 | 0.492 | 0.525 | 0.458 | 0.542 | 0.265 | 0.726 | 0.112 | 0.409 | 0.576 | 0.421 | 0.562 |
| PhysioSignalOnly_HistGB | ethnicity | Madurese | 43 | False | 344 | 172 | 172 | 0.506 | 0.506 | 0.510 | 0.514 | 0.506 | 0.523 | 0.488 | 0.512 | 0.263 | 0.723 | 0.092 | 0.448 | 0.568 | 0.453 | 0.555 |
| PhysioSignalOnly_HistGB | ethnicity | Minangkabau | 31 | False | 248 | 124 | 124 | 0.560 | 0.560 | 0.544 | 0.551 | 0.563 | 0.540 | 0.581 | 0.419 | 0.259 | 0.715 | 0.094 | 0.460 | 0.623 | 0.492 | 0.629 |
| PhysioSignalOnly_HistGB | ethnicity | Sundanese | 25 | False | 200 | 100 | 100 | 0.525 | 0.525 | 0.518 | 0.537 | 0.524 | 0.550 | 0.500 | 0.500 | 0.261 | 0.716 | 0.097 | 0.456 | 0.583 | 0.475 | 0.575 |
| PhysioSignalOnly_HistGB | DISC | C | 63 | False | 504 | 252 | 252 | 0.542 | 0.542 | 0.541 | 0.533 | 0.543 | 0.524 | 0.560 | 0.440 | 0.258 | 0.711 | 0.071 | 0.485 | 0.593 | 0.496 | 0.587 |
| PhysioSignalOnly_HistGB | DISC | D | 37 | False | 296 | 148 | 148 | 0.497 | 0.497 | 0.483 | 0.470 | 0.496 | 0.446 | 0.547 | 0.453 | 0.271 | 0.738 | 0.108 | 0.422 | 0.541 | 0.446 | 0.547 |
| PhysioSignalOnly_HistGB | DISC | I | 28 | False | 224 | 112 | 112 | 0.540 | 0.540 | 0.577 | 0.534 | 0.541 | 0.527 | 0.554 | 0.446 | 0.246 | 0.685 | 0.052 | 0.509 | 0.644 | 0.478 | 0.603 |
| PhysioSignalOnly_HistGB | DISC | S | 68 | False | 544 | 272 | 272 | 0.506 | 0.506 | 0.522 | 0.520 | 0.505 | 0.537 | 0.474 | 0.526 | 0.261 | 0.718 | 0.100 | 0.476 | 0.563 | 0.467 | 0.542 |
| PhysioSignalOnly_HistGB | gender | Female | 97 | False | 776 | 388 | 388 | 0.503 | 0.503 | 0.518 | 0.504 | 0.503 | 0.505 | 0.500 | 0.500 | 0.261 | 0.717 | 0.096 | 0.480 | 0.556 | 0.469 | 0.534 |
| PhysioSignalOnly_HistGB | gender | Male | 99 | False | 792 | 396 | 396 | 0.538 | 0.538 | 0.534 | 0.531 | 0.539 | 0.523 | 0.553 | 0.447 | 0.259 | 0.713 | 0.064 | 0.494 | 0.572 | 0.504 | 0.572 |
| PhysioSignalOnly_HistGB | education | G | 104 | False | 832 | 416 | 416 | 0.518 | 0.518 | 0.530 | 0.524 | 0.518 | 0.531 | 0.505 | 0.495 | 0.258 | 0.711 | 0.081 | 0.497 | 0.565 | 0.487 | 0.553 |
| PhysioSignalOnly_HistGB | education | NG | 92 | False | 736 | 368 | 368 | 0.523 | 0.523 | 0.522 | 0.509 | 0.524 | 0.495 | 0.552 | 0.448 | 0.261 | 0.719 | 0.079 | 0.480 | 0.565 | 0.495 | 0.556 |
| PhysioSignalOnly_HistGB | order_effect | Side_A | 151 | False | 1208 | 604 | 604 | 0.517 | 0.517 | 0.521 | 0.515 | 0.517 | 0.513 | 0.520 | 0.480 | 0.261 | 0.717 | 0.083 | 0.489 | 0.553 | 0.489 | 0.545 |
| PhysioSignalOnly_HistGB | order_effect | Side_B | 45 | False | 360 | 180 | 180 | 0.533 | 0.533 | 0.547 | 0.525 | 0.534 | 0.517 | 0.550 | 0.450 | 0.255 | 0.707 | 0.064 | 0.491 | 0.601 | 0.486 | 0.581 |
| PhysioSignalOnly_HistGB | question_id | Q_atmosphere | 196 | False | 392 | 196 | 196 | 0.495 | 0.495 | 0.515 | 0.482 | 0.495 | 0.469 | 0.520 | 0.480 | 0.262 | 0.719 | 0.107 | 0.466 | 0.566 | 0.454 | 0.533 |
| PhysioSignalOnly_HistGB | question_id | Q_characteristics | 196 | False | 392 | 196 | 196 | 0.564 | 0.564 | 0.587 | 0.558 | 0.565 | 0.551 | 0.577 | 0.423 | 0.248 | 0.690 | 0.043 | 0.532 | 0.640 | 0.518 | 0.610 |
| PhysioSignalOnly_HistGB | question_id | Q_count | 196 | False | 392 | 196 | 196 | 0.523 | 0.523 | 0.499 | 0.556 | 0.520 | 0.597 | 0.449 | 0.551 | 0.266 | 0.728 | 0.083 | 0.443 | 0.548 | 0.477 | 0.569 |
| PhysioSignalOnly_HistGB | question_id | Q_retell | 196 | False | 392 | 196 | 196 | 0.500 | 0.500 | 0.510 | 0.467 | 0.500 | 0.439 | 0.561 | 0.439 | 0.264 | 0.723 | 0.108 | 0.461 | 0.561 | 0.457 | 0.546 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | 10_to_19.99s | 183 | False | 545 | 245 | 300 | 0.545 | 0.544 | 0.549 | 0.512 | 0.494 | 0.531 | 0.557 | 0.443 | 0.255 | 0.705 | 0.076 | 0.502 | 0.598 | 0.502 | 0.587 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | 20_to_29.99s | 119 | False | 192 | 81 | 111 | 0.500 | 0.489 | 0.477 | 0.415 | 0.410 | 0.420 | 0.559 | 0.441 | 0.265 | 0.724 | 0.109 | 0.398 | 0.559 | 0.430 | 0.571 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | 5_to_9.99s | 179 | False | 492 | 284 | 208 | 0.518 | 0.518 | 0.522 | 0.554 | 0.595 | 0.518 | 0.519 | 0.481 | 0.259 | 0.714 | 0.097 | 0.469 | 0.577 | 0.471 | 0.565 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | ge_30s | 75 | False | 118 | 46 | 72 | 0.559 | 0.541 | 0.564 | 0.447 | 0.438 | 0.457 | 0.625 | 0.375 | 0.252 | 0.702 | 0.100 | 0.471 | 0.653 | 0.490 | 0.637 |
| PhysioSignalOnly_HistGB | duration_tier_v34 | lt_5s | 104 | False | 221 | 128 | 93 | 0.462 | 0.444 | 0.431 | 0.544 | 0.534 | 0.555 | 0.333 | 0.667 | 0.271 | 0.739 | 0.133 | 0.359 | 0.501 | 0.404 | 0.520 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | failed | 40 | False | 56 | 35 | 21 | 0.482 | 0.424 | 0.419 | 0.613 | 0.575 | 0.657 | 0.190 | 0.810 | 0.249 | 0.690 | 0.101 | 0.291 | 0.560 | 0.382 | 0.600 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | high | 75 | False | 118 | 46 | 72 | 0.559 | 0.541 | 0.564 | 0.447 | 0.438 | 0.457 | 0.625 | 0.375 | 0.252 | 0.702 | 0.100 | 0.471 | 0.653 | 0.490 | 0.637 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | limited | 183 | False | 545 | 245 | 300 | 0.545 | 0.544 | 0.549 | 0.512 | 0.494 | 0.531 | 0.557 | 0.443 | 0.255 | 0.705 | 0.076 | 0.502 | 0.598 | 0.502 | 0.587 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | moderate | 119 | False | 192 | 81 | 111 | 0.500 | 0.489 | 0.477 | 0.415 | 0.410 | 0.420 | 0.559 | 0.441 | 0.265 | 0.724 | 0.109 | 0.398 | 0.559 | 0.430 | 0.571 |
| PhysioSignalOnly_HistGB | rppg_reliability_tier | very_limited | 183 | False | 657 | 377 | 280 | 0.502 | 0.500 | 0.497 | 0.544 | 0.574 | 0.517 | 0.482 | 0.518 | 0.264 | 0.725 | 0.108 | 0.455 | 0.543 | 0.465 | 0.540 |
| Visual_HistGB | ethnicity | Bataknese | 31 | False | 248 | 124 | 124 | 0.476 | 0.476 | 0.498 | 0.508 | 0.479 | 0.540 | 0.411 | 0.589 | 0.264 | 0.726 | 0.125 | 0.419 | 0.573 | 0.407 | 0.536 |
| Visual_HistGB | ethnicity | BugisMakassarese | 36 | False | 288 | 144 | 144 | 0.524 | 0.524 | 0.550 | 0.539 | 0.523 | 0.556 | 0.493 | 0.507 | 0.260 | 0.715 | 0.105 | 0.483 | 0.617 | 0.472 | 0.576 |
| Visual_HistGB | ethnicity | Javanese | 30 | False | 240 | 120 | 120 | 0.500 | 0.500 | 0.564 | 0.474 | 0.500 | 0.450 | 0.550 | 0.450 | 0.250 | 0.692 | 0.113 | 0.485 | 0.658 | 0.429 | 0.583 |
| Visual_HistGB | ethnicity | Madurese | 43 | False | 344 | 172 | 172 | 0.491 | 0.491 | 0.501 | 0.501 | 0.492 | 0.512 | 0.471 | 0.529 | 0.266 | 0.728 | 0.114 | 0.431 | 0.572 | 0.430 | 0.549 |
| Visual_HistGB | ethnicity | Minangkabau | 31 | False | 248 | 124 | 124 | 0.492 | 0.492 | 0.506 | 0.457 | 0.491 | 0.427 | 0.556 | 0.444 | 0.270 | 0.741 | 0.131 | 0.438 | 0.573 | 0.431 | 0.552 |
| Visual_HistGB | ethnicity | Sundanese | 25 | False | 200 | 100 | 100 | 0.450 | 0.450 | 0.460 | 0.518 | 0.461 | 0.590 | 0.310 | 0.690 | 0.284 | 0.770 | 0.172 | 0.352 | 0.560 | 0.350 | 0.545 |
| Visual_HistGB | DISC | C | 63 | False | 504 | 252 | 252 | 0.482 | 0.482 | 0.506 | 0.507 | 0.484 | 0.532 | 0.433 | 0.567 | 0.264 | 0.722 | 0.133 | 0.452 | 0.565 | 0.435 | 0.532 |
| Visual_HistGB | DISC | D | 37 | False | 296 | 148 | 148 | 0.520 | 0.520 | 0.553 | 0.500 | 0.522 | 0.480 | 0.561 | 0.439 | 0.259 | 0.717 | 0.092 | 0.505 | 0.610 | 0.473 | 0.578 |
| Visual_HistGB | DISC | I | 28 | False | 224 | 112 | 112 | 0.536 | 0.536 | 0.530 | 0.523 | 0.538 | 0.509 | 0.562 | 0.438 | 0.259 | 0.713 | 0.078 | 0.442 | 0.615 | 0.455 | 0.607 |
| Visual_HistGB | DISC | S | 68 | False | 544 | 272 | 272 | 0.465 | 0.465 | 0.491 | 0.489 | 0.468 | 0.511 | 0.419 | 0.581 | 0.272 | 0.744 | 0.150 | 0.437 | 0.546 | 0.421 | 0.509 |
| Visual_HistGB | gender | Female | 97 | False | 776 | 388 | 388 | 0.456 | 0.456 | 0.463 | 0.462 | 0.457 | 0.466 | 0.446 | 0.554 | 0.275 | 0.749 | 0.151 | 0.420 | 0.506 | 0.415 | 0.496 |
| Visual_HistGB | gender | Male | 99 | False | 792 | 396 | 396 | 0.525 | 0.525 | 0.559 | 0.539 | 0.524 | 0.556 | 0.495 | 0.505 | 0.255 | 0.706 | 0.092 | 0.515 | 0.605 | 0.491 | 0.564 |
| Visual_HistGB | education | G | 104 | False | 832 | 416 | 416 | 0.510 | 0.510 | 0.543 | 0.523 | 0.509 | 0.538 | 0.481 | 0.519 | 0.259 | 0.714 | 0.105 | 0.499 | 0.591 | 0.475 | 0.549 |
| Visual_HistGB | education | NG | 92 | False | 736 | 368 | 368 | 0.470 | 0.470 | 0.481 | 0.476 | 0.471 | 0.481 | 0.459 | 0.541 | 0.272 | 0.743 | 0.141 | 0.438 | 0.520 | 0.429 | 0.510 |
| Visual_HistGB | order_effect | Side_A | 151 | False | 1208 | 604 | 604 | 0.485 | 0.485 | 0.501 | 0.497 | 0.486 | 0.508 | 0.462 | 0.538 | 0.268 | 0.734 | 0.125 | 0.466 | 0.533 | 0.455 | 0.513 |
| Visual_HistGB | order_effect | Side_B | 45 | False | 360 | 180 | 180 | 0.511 | 0.511 | 0.555 | 0.516 | 0.511 | 0.522 | 0.500 | 0.500 | 0.255 | 0.704 | 0.110 | 0.491 | 0.621 | 0.456 | 0.567 |
| Visual_HistGB | question_id | Q_atmosphere | 196 | False | 392 | 196 | 196 | 0.474 | 0.474 | 0.491 | 0.469 | 0.474 | 0.464 | 0.485 | 0.515 | 0.270 | 0.739 | 0.140 | 0.441 | 0.538 | 0.429 | 0.518 |
| Visual_HistGB | question_id | Q_characteristics | 196 | False | 392 | 196 | 196 | 0.500 | 0.500 | 0.527 | 0.492 | 0.500 | 0.485 | 0.515 | 0.485 | 0.264 | 0.726 | 0.117 | 0.478 | 0.573 | 0.454 | 0.546 |
| Visual_HistGB | question_id | Q_count | 196 | False | 392 | 196 | 196 | 0.533 | 0.533 | 0.553 | 0.565 | 0.529 | 0.607 | 0.459 | 0.541 | 0.255 | 0.706 | 0.080 | 0.506 | 0.603 | 0.490 | 0.577 |
| Visual_HistGB | question_id | Q_retell | 196 | False | 392 | 196 | 196 | 0.457 | 0.457 | 0.480 | 0.474 | 0.459 | 0.490 | 0.423 | 0.577 | 0.271 | 0.739 | 0.152 | 0.431 | 0.532 | 0.413 | 0.498 |
| Visual_HistGB | duration_tier_v34 | 10_to_19.99s | 183 | False | 545 | 245 | 300 | 0.446 | 0.447 | 0.485 | 0.428 | 0.399 | 0.461 | 0.433 | 0.567 | 0.270 | 0.739 | 0.166 | 0.438 | 0.532 | 0.403 | 0.488 |
| Visual_HistGB | duration_tier_v34 | 20_to_29.99s | 119 | False | 192 | 81 | 111 | 0.516 | 0.518 | 0.544 | 0.480 | 0.439 | 0.531 | 0.505 | 0.495 | 0.254 | 0.701 | 0.115 | 0.463 | 0.623 | 0.447 | 0.579 |
| Visual_HistGB | duration_tier_v34 | 5_to_9.99s | 179 | False | 492 | 284 | 208 | 0.500 | 0.499 | 0.512 | 0.538 | 0.577 | 0.504 | 0.495 | 0.505 | 0.268 | 0.736 | 0.127 | 0.460 | 0.567 | 0.455 | 0.545 |
| Visual_HistGB | duration_tier_v34 | ge_30s | 75 | False | 118 | 46 | 72 | 0.500 | 0.512 | 0.503 | 0.468 | 0.400 | 0.565 | 0.458 | 0.542 | 0.268 | 0.733 | 0.154 | 0.420 | 0.600 | 0.432 | 0.580 |
| Visual_HistGB | duration_tier_v34 | lt_5s | 104 | False | 221 | 128 | 93 | 0.557 | 0.550 | 0.561 | 0.608 | 0.623 | 0.594 | 0.505 | 0.495 | 0.252 | 0.699 | 0.100 | 0.486 | 0.644 | 0.493 | 0.623 |
| Visual_HistGB | rppg_reliability_tier | failed | 40 | False | 56 | 35 | 21 | 0.482 | 0.462 | 0.450 | 0.567 | 0.594 | 0.543 | 0.381 | 0.619 | 0.269 | 0.734 | 0.127 | 0.299 | 0.607 | 0.350 | 0.612 |
| Visual_HistGB | rppg_reliability_tier | high | 75 | False | 118 | 46 | 72 | 0.500 | 0.512 | 0.503 | 0.468 | 0.400 | 0.565 | 0.458 | 0.542 | 0.268 | 0.733 | 0.154 | 0.420 | 0.600 | 0.432 | 0.580 |
| Visual_HistGB | rppg_reliability_tier | limited | 183 | False | 545 | 245 | 300 | 0.446 | 0.447 | 0.485 | 0.428 | 0.399 | 0.461 | 0.433 | 0.567 | 0.270 | 0.739 | 0.166 | 0.438 | 0.532 | 0.403 | 0.488 |
| Visual_HistGB | rppg_reliability_tier | moderate | 119 | False | 192 | 81 | 111 | 0.516 | 0.518 | 0.544 | 0.480 | 0.439 | 0.531 | 0.505 | 0.495 | 0.254 | 0.701 | 0.115 | 0.463 | 0.623 | 0.447 | 0.579 |
| Visual_HistGB | rppg_reliability_tier | very_limited | 183 | False | 657 | 377 | 280 | 0.521 | 0.519 | 0.534 | 0.559 | 0.592 | 0.531 | 0.507 | 0.493 | 0.263 | 0.724 | 0.119 | 0.486 | 0.579 | 0.485 | 0.560 |


## T0_claim_check

_Claim check: each manuscript claim against its supporting estimate._

| claim | evidence | verdict |
|---|---|---|
| ALIGN incongruity (R, I) adds value over stacking | ΔAUC = -0.003 (95% CI [-0.005, -0.000]) | NOT SUPPORTED |
| rPPG proxy adds value over external streams | ΔAUC = 0.000 (95% CI [-0.003, 0.003]) | NOT SUPPORTED |
| rPPG proxy adds value over duration | ΔAUC = 0.002 (95% CI [-0.003, 0.008]) | NOT SUPPORTED |
| Linguistic rate adds value over duration | ΔAUC = 0.091 (95% CI [0.067, 0.114]) | SUPPORTED |
| Acoustic stream adds value over duration | ΔAUC = 0.024 (95% CI [0.003, 0.045]) | SUPPORTED |
| Stacking discriminates within duration-matched pairs (<=2 s) | 0.672 (95% CI [0.61, 0.73]) | SUPPORTED |
| R_ALIGN discriminates within duration-matched pairs (<=2 s) | 0.523 (95% CI [0.46, 0.58]) | NOT SUPPORTED |
| ALIGN adds value over stacking under nested tuning (NB01f) | ΔAUC = 0.004 (95% CI [-0.001, 0.009]) | NOT SUPPORTED |
