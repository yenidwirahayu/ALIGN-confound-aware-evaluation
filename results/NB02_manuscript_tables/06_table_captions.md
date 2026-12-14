## Table captions

- **T1_duration_by_question**: Recording duration by question content and condition. Question order differed between sessions (positions 1 and 4 swapped); stimulus video is fully aliased with condition.
- **T2_rppg_reliability_tiers**: rPPG-derived proxy extraction was attempted for all 1568 recordings; 1512 (96.4%) produced a computable proxy. Tiers are duration-aware and are not physiological validation.
- **T2b_rppg_failure_reasons**: Reasons for rPPG proxy extraction failure.
- **T3_duration_proxy_audit**: Duration-proxy audit. Features with absolute Spearman rho >= 0.6 against recording duration were removed from the clean feature sets; text counts were replaced by duration-normalised rates.
- **T4_stream_auc_and_incremental**: Participant-independent out-of-fold ROC-AUC per stream (95% participant-clustered bootstrap CI) and incremental AUC when the stream is added to a duration-only logistic model.
- **T5_fusion_and_align_comparisons**: Fusion comparisons. Delta = AUC(model_a) - AUC(model_b) with participant-clustered paired bootstrap 95% CI.
- **T6_pairwise_accuracy**: Within-participant, within-question pairwise accuracy: probability that the deceptive recording receives the higher score than the truthful recording of the same participant answering the same question (0.5 = chance). dd = absolute duration difference within the pair.
- **T6b_pairwise_by_question**: Pairwise accuracy by question content (all pairs).
- **T7_loqo_question_content**: Strict leave-one-question-out ROC-AUC (held-out question content and held-out participant fold).
- **S1_track1a_best_per_feature_set**: Supplementary: best model per original feature set (NB01 v4.5, Track 1A). dur_prob_spearman_r = correlation between predicted probability and duration.
- **S2_nested_primary_comparison**: Supplementary: nested evaluation (NB01 v4.5).
- **S3_sensitivity_fixed_vs_tuned**: Supplementary: fixed vs nested-tuned stream AUC.
- **S4_sensitivity_fusion_tuned**: Supplementary: fusion comparisons with nested-tuned streams and meta-model.
- **S5_chosen_hyperparameters**: Supplementary: hyperparameters selected per outer fold.
- **S6_sensitivity_pairwise_tuned**: Supplementary: pairwise accuracy with tuned models.
- **S7_fairness_disparity**: Supplementary: subgroup performance disparities (model-performance variation, not group traits).
- **S8_subgroup_audit**: Supplementary: subgroup audit.
- **T0_claim_check**: Claim check: each manuscript claim against its supporting estimate.
