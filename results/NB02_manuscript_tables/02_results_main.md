## Results

**Duration is a strong but non-trivial cue.** Duration alone reached an AUC of 0.586 (95% CI [0.568, 0.602]). Deceptive answers were shorter for all four questions, including the two questions asked at the same position in both sessions (Table 1).

**rPPG-derived proxies did not carry information beyond duration.** Several rPPG quality and spectral descriptors were near-deterministic functions of segment length (Table 3). After their removal, the clean rPPG proxy stream reached 0.527 (95% CI [0.498, 0.555]) and added ΔAUC = 0.002 (95% CI [-0.003, 0.008]) over duration. Within duration-matched pairs (≤2 s), its pairwise accuracy was 0.479 (95% CI [0.42, 0.54]).

**Linguistic-rate and acoustic signals survived duration control.** The duration-normalised linguistic stream reached 0.673 (95% CI [0.647, 0.700]) and added ΔAUC = 0.091 (95% CI [0.067, 0.114]) over duration. The acoustic stream reached 0.602 (95% CI [0.576, 0.629]) and added ΔAUC = 0.024 (95% CI [0.003, 0.045]). Facial-landmark (0.513) and upper-body pose (0.506) streams, represented by static per-recording landmark statistics, were near chance.

**Affective–physiological incongruity did not add value.** Adding P_external, R_ALIGN and I_ALIGN to conventional stacking changed AUC by ΔAUC = -0.003 (95% CI [-0.005, -0.000]), and the rPPG stream added ΔAUC = 0.000 (95% CI [-0.003, 0.003]) to the external streams. Within duration-matched pairs, R_ALIGN (0.523 (95% CI [0.46, 0.58])) and I_ALIGN (0.526 (95% CI [0.47, 0.58])) were at chance level. In contrast, stacking reached 0.672 (95% CI [0.61, 0.73]), and its accuracy across the four questions ranged from 0.689 to 0.740. The conclusions were unchanged under nested hyperparameter tuning (ALIGN vs. stacking: ΔAUC = 0.004 (95% CI [-0.001, 0.009])).
