# Supplementary Evaluation Data
This directory includes all evaluation data gathered during experimentation and research.

**Data Repository Structure (data/):**
* **system_1/**: Evaluation data for 5 LLMs (used in LLM vs LRM comparison).
* **system_2/**: Evaluation data for 23 LRMs (6,210 runs total).
* **tables/**: Per-model performance tables across metrics.
* **logits/**: Logits analysis data (log-odds, entropy) (Warning: Files are very large).
* **evals/**: Processed evaluation data for both LLMs and LRMs.
* **extracts/**: Extracted messages, classifications, and metadata for LRMs.
* **classes/**: Final response classifications for LLMs (used in adjusted hallucination scoring).
* **aware/**: Logs of dissociative statement awareness with per-trace annotations.
* **annotations/**: Token attractor annotations per model and trace, including summary files (annotations_1 and annotations_2).
* **aime/** and **gpqa/**: Evaluation data for preamble-primed models vs baselines on AIME-25 and GPQA-Diamond.
* **model_table.csv**: Performance metrics per model and tier/regime.
* **table.csv**: Overall performance metrics across all models.
