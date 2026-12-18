# How Early Can We Tell? Predicting Multi-Agent LLM Failures from Partial Traces at Scale

**Can we identify potential failures in a multi-agent AI system before it finishes executing?**

Multi-agent systems powered by Large Language Models (LLMs) can collaborate to solve complex tasks. However, when several agents communicate, exchange information, and use tools, their execution traces can become extremely long and difficult to analyse.

Traditionally, identifying failures involves examining the complete execution trace, often with the help of an expensive LLM-based evaluator.

This project explores a different approach: **Can we predict whether an execution trace contains failure annotations by analysing only its initial portion?**

Using Apache Spark and machine learning techniques, the project investigates early failure prediction, evaluates how well the approach generalises across different agent frameworks, and analyses patterns among failure modes.

## What does this project do?

The project uses the publicly available **MAST-Data dataset**, containing 1,642 annotated execution traces from seven multi-agent frameworks.

Rather than analysing every trace in its entirety, the pipeline:

- Loads and processes multi-agent execution traces.
- Extracts partial traces at different observation levels, from 10% to 100%.
- Converts trace text into numerical features using TF-IDF.
- Trains class-weighted Logistic Regression classifiers.
- Compares predictive performance against simple baselines.
- Evaluates generalisation across frameworks and within individual frameworks.
- Uses FP-Growth to discover frequently co-occurring failure modes.

The goal is not simply to build a classifier, but to understand whether early failure signals genuinely reflect agent behaviour or are influenced by factors such as trace length, model choice, and benchmark characteristics.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Apache Spark | Distributed data processing |
| Spark MLlib | Machine learning pipeline |
| TF-IDF | Text feature extraction |
| Logistic Regression | Failure annotation prediction |
| FP-Growth | Failure-mode association mining |
| AUROC | Model evaluation |

## Dataset

The project uses [MAST-Data](https://huggingface.co/datasets/mcemri/MAST-Data), which contains:

- 1,642 multi-agent execution traces.
- Traces collected from seven frameworks.
- 14 annotated failure modes.
- LLM-generated failure annotations.

The prediction target is whether a trace contains at least one annotated failure mode. This is important: an annotated failure mode does not necessarily mean that the overall task failed.

## Methodology

The experimental pipeline follows these main stages:

1. **Data preparation:** Load the dataset, inspect trace structure, and prepare the annotations.
2. **Partial-trace generation:** Create trace prefixes representing 10% to 100% of each execution.
3. **Feature extraction:** Generate TF-IDF text features and structural features.
4. **Model training:** Train class-weighted Logistic Regression classifiers.
5. **Baseline comparison:** Compare against trace-length and metadata-only baselines.
6. **Evaluation:** Use Leave-One-Framework-Out evaluation and five-fold cross-validation within individual frameworks.
7. **Failure-pattern mining:** Apply FP-Growth to study relationships between the 14 failure modes.

## Key Findings

The experiments produced some interesting, and sometimes unexpected, results:

- Cross-framework text prediction achieved a macro AUROC of **0.49** on full traces, indicating poor generalisation.
- A simple trace-length baseline achieved an AUROC of **0.68**.
- Within individual frameworks, text models achieved AUROC values between **0.61 and 0.81** using only the first 10% of a trace.
- Metadata-only features also explained much of the predictive signal for some frameworks.
- FP-Growth revealed that failure modes frequently occur together.
- Conversation resets were associated with severe, multi-mode runs.

An important takeaway is that apparently strong early prediction results can be misleading. A model may learn which benchmark or language model produced a trace rather than identify behavioural signals that genuinely indicate an emerging failure.

## Limitations

This project is an empirical investigation, not a production-ready real-time monitoring system.

Some limitations include:

- The target represents annotated failure modes, not independently verified task failure.
- The annotations originate from an LLM-based judge.
- The dataset does not provide task identifiers, limiting task-level validation.
- The experiments primarily use Logistic Regression with hashed TF-IDF and simple structural features.
- Spark was executed in local mode; distributed speedup was not established through a scalability benchmark.

## Future Improvements

Potential extensions include:

- Incorporating task-level identifiers for stronger validation.
- Exploring embedding-based representations and behavioural features.
- Learning more specific predictors for individual failure modes.
- Testing on additional multi-agent frameworks and datasets.
- Evaluating scalability on larger datasets and a distributed Spark cluster.
- Investigating whether early predictions can support practical intervention strategies.

## Why this project matters

As multi-agent AI systems become more capable, understanding how and why they fail becomes increasingly important.

This project examines whether their execution traces contain useful early warning signals and, equally importantly, whether those signals are reliable enough to generalise across different systems.

The findings highlight the importance of strong baselines, careful validation, and honest interpretation when building machine learning systems for AI reliability.

## References

- [MAST: Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657)
- [MAST-Data Dataset](https://huggingface.co/datasets/mcemri/MAST-Data)

---

**Project:** How Early Can We Tell? Predicting Multi-Agent LLM Failures from Partial Traces at Scale  
**Domain:** Big Data Analytics | Machine Learning | Multi-Agent AI  
**Core technologies:** Python, Apache Spark, Spark MLlib, TF-IDF, FP-Growth
