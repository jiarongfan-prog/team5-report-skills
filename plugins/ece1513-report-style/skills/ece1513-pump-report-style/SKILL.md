---
name: ece1513-pump-report-style
description: Use when writing, editing or unifying any section of the ECE1513 Team 5 report on water pump fault detection (MIMII, PCA/GMM/AE, adaptive ensemble).
---

# ECE1513 pump report: style rules

Apply these rules to every section of the report "Listening Is All You Need: Detecting Water Pump Faults from Sound with Unsupervised Learning" (ECE1513, Session A, Team 5), whether drafting a new section, editing a teammate's section, or doing the final consistency pass. The report uses the IEEE conference template, has a 4-page limit, and is written in English.

## Terms

- Write "autoencoder (AE)" at first use, then "AE". Same pattern for principal component analysis (PCA), Gaussian mixture model (GMM), signal-to-noise ratio (SNR), and Malfunctioning Industrial Machine Investigation and Inspection (MIMII).
- Say "pump", never "machine", for id_00, id_02, id_04, id_06.
- One pump at one noise level is a "pump–SNR condition" (12 in total).
- Call PCA, GMM and the AE "detectors". PCA is the "primary detector"; GMM and the AE are the alternatives.
- The final model is the "adaptive ensemble" (adaptive PCA–AE ensemble).
- A "window" is the 640-dimensional vector of 5 consecutive log-mel frames. A "clip score" is the mean of the 309 window scores.

## Notation

- Window score: a(x). Clip score: A(X).
- Ensemble weight: α = weight on PCA; the AE gets 1 − α.
- Ensemble score: A_ens(X) = α z_PCA(X) + (1 − α) z_AE(X), with z-scores computed from normal validation clips.

## Numbers

- Report AUC with 3 decimals (0.830, not 0.83 or 0.8305).
- Write SNRs as 6, 0 and −6 dB.
- Always say "AUC" or "ROC-AUC", never "accuracy".
- Results are means over the four pumps (macro average) unless a pump is named.
- Do not call differences "significant": there is one data split and no confidence intervals.

Reference values (mean test ROC-AUC, 6 / 0 / −6 dB):

| Detector | 6 dB | 0 dB | −6 dB | Mean |
|---|---|---|---|---|
| GMM | 0.892 | 0.823 | 0.739 | 0.818 |
| PCA | 0.981 | 0.912 | 0.789 | 0.894 |
| AE | 0.906 | 0.847 | 0.750 | 0.834 |
| Adaptive ensemble | 0.985 | 0.929 | 0.830 | 0.915 |

If a section quotes a number that differs from this table, flag it rather than silently changing either one. Ensemble and fixed-weight (α = 0.5) numbers are pending a final check in Adaptive_Ensemble.ipynb.

## Tense and voice

- Present tense for what a method does ("PCA projects…").
- Past tense for what the team did ("we tested 90%, 95% and 99%…").
- Active voice with "we" is fine.

## Section shape

- Each System Design subsection: what the detector does → how it scores a window → hyperparameters and why they were chosen (selection by validation ROC-AUC) → one-line limitation. About 200 words maximum.
- Do not repeat dataset, split or feature details; refer to Sec. II-A and II-B instead.
- The Ensemble subsection must say it was designed after the base comparison showed that PCA and the AE fail on different pumps (id_00 vs id_02). It was not planned from the start. This matches the Introduction.
- Model parameters are fitted on normal training data only; hyperparameters and ensemble weights use the labelled validation set; the test set is used once. Never describe the system as using no labels at all.

## Citations

- IEEE numeric style, [1]–[8], numbered as in the draft's reference list: [1] MIMII paper, [2] DCASE 2020 Task 2, [3] Jolliffe & Cadima PCA review, [4] Dempster et al. EM, [5] Hinton & Salakhutdinov autoencoder, [6] Zimek et al. ensembles, [7] MIMII Zenodo dataset, [8] Fawcett ROC.
- Any new reference needs full details: authors, title, venue, year, DOI.
- No citations in the abstract.

## Writing

- Plain, specific sentences. No "not X but Y" contrasts, no em dashes, no padded triads, no words like "crucial", "robust" (figurative), "leverage", "delve".
- Hedge findings and explanations ("may", "one possible reason"); do not hedge what the team did.
- Do not claim the method is new to the field; it is a course-project comparison plus an ensemble.

## Workflow

1. Each teammate writes their section in the shared Google Doc (_Report_Draft) following these rules.
2. One consistency pass over the whole document: terms, transitions, numbers against the table above.
3. A final humanizer pass over the full text, changing wording only, never numbers, citations or conclusions.
4. Convert once to a single main.tex and a single refs.bib, and upload to Overleaf in one go.
5. Keep the AI-use acknowledgement accurate, listing every AI tool actually used.
