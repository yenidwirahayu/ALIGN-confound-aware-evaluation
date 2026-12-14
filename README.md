# Does Affective–Physiological Incongruity Add Value? A Confound-Aware Evaluation of Multimodal Testimonial Video Analytics

Code, derived data and result tables for the article submitted to *Information Systems Frontiers*
(Special Issue: Artificial Intelligence, Affective Computing and Video Analytics for Intelligent Information Systems).

Author: Yeni Dwi Rahayu (Universitas Muhammadiyah Jember) · [yenidwirahayu@unmuhjember.ac.id](mailto:yenidwirahayu@unmuhjember.ac.id)

## What this repository contains

| Folder/File | Content |
|---|---|
| `notebooks/` | Jupyter notebooks for the main analysis pipeline. Outputs are cleared for portability. |
| `results/NB02_manuscript_tables/` | Tables reported in the article and online resources. |
| `results/NB01_v45_benchmark/` | Benchmark, nested-evaluation and subgroup-summary files from the main modelling run. |
| `data/rppg_features_derived.csv` | rPPG-derived, non-clinical proxy features for 1,568 recordings. |
| `figures/` | Manuscript figures, if available at bundle creation time. |

## Pipeline order

1. **NB00** – feature factory: rPPG extraction using POS at 10 Hz in the 0.75–2.5 Hz band, landmark aggregation, feature merging and duration-proxy audit.
2. **NB01** – participant-independent modelling, duration baseline, stacking versus ALIGN, nested evaluation and subgroup robustness summaries.
3. **NB02** – manuscript tables, online-resource tables and claim checks; no model training.

Scripts and notebooks included in this repository:

* `NB00.ipynb`
* `NB01.ipynb`
* `NB02.ipynb`

## Reproducing

```bash
pip install -r requirements.txt
export ALIGN_ROOT=/path/to/ALIGN      # Windows: set ALIGN_ROOT=F:\path\to\ALIGN
```

Expected layout under `ALIGN_ROOT`:

```text
dataset/
outputs/
manuscript/
```

`NB00` requires access to restricted raw videos for rPPG extraction. The downstream manuscript tables can be checked from derived outputs and result tables without redistributing raw videos.

## Data

- Public dataset features and permitted audio files are available at https://doi.org/10.5281/zenodo.24387696 under CC BY 4.0.
- Raw videos are **not** distributed in this repository because they contain identifiable faces. Access to restricted materials can be requested from the author under a data-use agreement and institutional approval.
- `data/rppg_features_derived.csv` contains non-clinical rPPG proxy features derived for the analyses reported in the article.
- `filename_stem` matches the public release and encodes condition and demographic codes.

## Privacy and sensitive data

This GitHub repository does **not** contain raw videos, facial images, raw audio files or identifiable participant records. The released materials consist of derived features, result tables, figures and analysis notebooks intended to support reproducibility of the analyses reported in the article.

## Important limitations and intended use

- Stimulus and condition are fully aliased in the dataset; results describe condition-level differences, not deception detection.
- rPPG features are non-clinical proxies without a contact reference; they are not heart rate or HRV.
- This code is for research on controlled recordings. It must **not** be used to judge the credibility of individuals, or for screening, legal, forensic, immigration, educational-discipline or employment decisions.

## Citation

See `CITATION.cff`. Please also cite the dataset DOI above.

## License

Code: MIT, see `LICENSE`.

Derived data and result tables: CC BY 4.0, consistent with the public dataset release and attribution requirements.
