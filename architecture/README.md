# Architecture diagrams

This folder contains architecture documentation for **How Early Can We Tell? Predicting Multi-Agent LLM Failures from Partial Traces at Scale**.

## Files

- [System architecture](system_architecture.md) — end-to-end data and experiment flow, including partial-trace generation, feature extraction, classification, evaluation, and FP-Growth analysis.
- [Experiment pipeline (Mermaid source)](experiment_pipeline.mmd) — compact flow diagram suitable for rendering in Mermaid-compatible editors.

## Scope and accuracy

The diagrams describe the notebook implementation: MAST-Data ingestion, Pandas-based preparation, Parquet hand-off, Apache Spark in local mode, Spark MLlib feature/model workflows, baseline evaluation, and FP-Growth failure-mode mining.

They intentionally do **not** depict a production real-time service, distributed multi-node deployment, online monitoring API, or automated intervention system, because those are not implemented in the current notebook.
