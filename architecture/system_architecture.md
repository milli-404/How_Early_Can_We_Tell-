# System architecture

This diagram reflects the implementation in the project notebook. It describes the research/experimental pipeline, not a deployed real-time monitoring service.

```mermaid
flowchart TD
    A["MAST-Data dataset<br/>1,642 annotated traces"] --> B["Load dataset<br/>Hugging Face Datasets"]
    B --> C["Inspect and flatten records<br/>trace, framework, LLM, benchmark"]
    C --> D["Extract trajectory text<br/>and 14 failure-mode labels"]
    D --> E["Create binary target<br/>any annotated mode present"]
    E --> F["Persist prepared data<br/>Parquet"]
    F --> G["Apache Spark<br/>local[*] session"]
    G --> H["Generate partial trace prefixes<br/>10%, 25%, 50%, 75%, 100%"]
    H --> I["Feature engineering"]
    I --> I1["Text features<br/>tokenization, stop-word removal,<br/>HashingTF, IDF, normalization"]
    I --> I2["Structural features<br/>error rate, repetition ratio,<br/>line count"]
    I --> I3["Metadata features<br/>LLM and benchmark"]
    I1 --> J["Class-weighted Logistic Regression"]
    I2 --> J
    I3 --> J
    J --> K["Evaluation and baselines<br/>AUROC, leave-one-framework-out,<br/>within-framework 5-fold CV"]
    K --> L["Results tables and plots<br/>CSV and PNG"]
    D --> M["Failure-mode transactions<br/>14 annotation indicators"]
    M --> N["FP-Growth association mining"]
    N --> O["Frequent itemsets and rules<br/>support, confidence, lift"]
    L --> P["Research interpretation<br/>early signal vs. dataset/framework effects"]
    O --> P
```

## Component responsibilities

| Component | Implemented responsibility |
|---|---|
| MAST-Data | Supplies multi-agent execution traces and failure annotations. |
| Dataset preparation | Flattens nested trace content, extracts trajectory text, and constructs failure labels. |
| Partial-trace generation | Creates prefixes at selected observation fractions. |
| Text pipeline | Uses Spark tokenization, stop-word removal, HashingTF, IDF, and vector normalization. |
| Structural pipeline | Derives simple trace-level indicators such as error rate and repetition ratio. |
| Metadata baseline | Uses framework-related metadata such as LLM and benchmark to test possible dataset bias. |
| Classifier | Trains class-weighted Logistic Regression models. |
| Evaluation | Compares text models with structural/metadata and trace-length baselines using AUROC. |
| Pattern mining | Applies Spark FP-Growth to co-occurring annotated failure modes. |
| Outputs | Saves experiment results and visualizations for analysis. |

## Important scope note

The notebook starts Spark with `master("local[*]")`. Therefore, this architecture documents Spark-based processing in local mode. It does not claim a validated multi-node cluster, production streaming ingestion, online inference, or automated intervention.
