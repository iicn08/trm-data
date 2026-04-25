# Supplementary Evaluation Data
This directory includes all evaluation data gathered during experimentation and research.

Data repository structure **(data/)**:
* **system_1**: evaluation data for 5 LLMs used for LLM vs LRM comparison.
* **system_2**: evaluation data for all 23 LRMs in our evaluation. (6,210 runs)
* **tables**: per-model performance tables across metrics.
* **logits**: data collected during logits analysis of models, particularly log-odds of continuation and entropy. (Warning: files are quite large)
* **evals**: processed evaluation data for both system_1 (LLM) and system_2 (LRM) models.
* **extracts**: processed extraction data for LRMs using the extractor module, includes extract messages, response classification categories and metadata.
* **classes**: includes classifications of final responses for adjusted hallucination rate scoring of LLM models (for LLM vs LRM comparison).
* **aware**: includes most per-model dissociative statement awareness logs, with per-trace annotations.
* **annotations**: includes per-model, per-trace reasoning token attractor annotations with one large file `annotations.jsonl` to summarize data.
* **aime** and **gpqa**: includes evaluation data of preamble-primed models (vs baseline) on AIME-25 and GPQA-Diamond benchmarks.
* **model_table.csv**: per-model, per-tier/regime performance metrics.
* **table.csv**: overall performance metrics across all models.
