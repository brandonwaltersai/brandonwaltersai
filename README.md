# Brandon Walters
### Applied AI Engineer | Secure AI Systems & Model Evaluation

Building secure, reliable AI systems for mission and enterprise environments. **Active Clearance.**

I combine hands-on AI/ML engineering with 20+ years across cybersecurity, intelligence, secure mission systems, and enterprise modernization. My focus is moving AI beyond the demo through measurable evaluation, explicit failure handling, reproducible deployment, containerized AI/ML workflows, GPU-aware engineering, and human escalation when a system should not act autonomously.

![MSDA](https://img.shields.io/badge/M.S.-Data%20Analytics-3E6B8A)
![Cyber](https://img.shields.io/badge/M.S.-Cyber%20Operations-3E6B8A)
![BA Cert](https://img.shields.io/badge/Grad%20Cert-Business%20Analytics-3E6B8A)
![PMP](https://img.shields.io/badge/PMI-PMP%C2%AE-3E6B8A)
![SecurityX](https://img.shields.io/badge/CompTIA-SecurityX-3E6B8A)

**Selected results:** 100% citation-ID validity among returned answers on a reported 120-prompt RAG evaluation with 98.3% retrieval presence (legacy coverage metric) and 89.2% escalation appropriateness · macro-F1 0.781 on 14,870 later complaints never used in training (previous model: 0.738), for a nine-class NLP service · Spark LinearSVC training in ~3 minutes versus ~43 minutes for nonlinear RBF SVM with a substantial minority-recall tradeoff · 91.86% test accuracy across controlled CNN architecture experiments.

## Engineering focus
- **AI / LLM Engineering:** RAG, hybrid retrieval, FAISS, citation grounding, safe escalation, Hugging Face Transformers, PEFT/LoRA/QLoRA, instruction tuning, sentence embeddings, NLP, and model evaluation
- **AI Infrastructure / MLOps:** Docker, Docker Compose, container networking, FastAPI, `uv`, Ollama, GPU-enabled containers, Kubernetes, CI/CD, regression testing, and reproducible ML environments
- **GPU / Accelerated Computing:** CUDA Python, CuPy, RAPIDS cuDF, Numba, custom CUDA kernels, host/device memory, shared memory, memory coalescing, and GPU performance concepts
- **Distributed Data / ML:** Apache Spark / PySpark, MLlib, distributed model benchmarking, ETL, and data-lake workflows
- **Secure Mission Systems:** threat intelligence, threat hunting, Splunk, Zero Trust, RMF/ATO, NIST 800-37/800-53, cross-domain solutions, requirements engineering, and technical delivery

## Featured engineering work

| Repo | Engineering signal |
|---|---|
| [rag-capstone-qa](https://github.com/brandonwaltersai/rag-capstone-qa) | Retrieval-grounded QA with hybrid retrieval, hard citation validation, pre-generation safety escalation, structured human handoff, and reproducible evaluation — 100% citation-ID validity, 98.3% retrieval presence (historical evaluation), 89.2% escalation appropriateness, 2.00s mean / 3.01s p95 latency |
| [ai-service-delivery](https://github.com/brandonwaltersai/ai-service-delivery) | Nine-class complaint-triage service on public CFPB data, served through FastAPI with Docker, tests, upstream-redacted source data, model governance, and low-confidence human review — macro-F1 0.781 on 14,870 later complaints never used in training, with calibration and missed targets documented |
| [distributed-ml-svm-benchmark](https://github.com/brandonwaltersai/distributed-ml-svm-benchmark) | Spark MLlib LinearSVC versus nonlinear RBF SVM under class imbalance — ~3 min versus ~43 min training, exposing the tradeoff between distributed speed/raw accuracy and minority-class recall/balanced accuracy |
| [zero-shot-reliability](https://github.com/brandonwaltersai/zero-shot-reliability) | CLIP zero-shot image classification, label-set sensitivity, confidence-gap/entropy analysis, and confident failure modes that simple threshold guardrails do not reliably catch |
| [deep-learning-computer-vision](https://github.com/brandonwaltersai/deep-learning-computer-vision) | Controlled CNN architecture experiments plus a DCGAN trained from scratch on Fashion-MNIST — 91.86% best test accuracy with generated samples, loss curves, and limitations documented |
| [deepdream-experiment-runner](https://github.com/brandonwaltersai/deepdream-experiment-runner) | Config-driven InceptionV3 DeepDream experiments with tiled gradients, failure isolation, resume behavior, quantitative image-change metrics, and documented provenance |

<details>
<summary><b>Supporting ML and statistical studies</b></summary>

| Repo | Demonstrates |
|---|---|
| [ensemble-methods-benchmark](https://github.com/brandonwaltersai/ensemble-methods-benchmark) | Bagging vs. boosting vs. stacking under class imbalance, plus ROC-based threshold tuning |
| [credit-default-classification](https://github.com/brandonwaltersai/credit-default-classification) | Class weighting, cross-validation, balanced accuracy, and ROC AUC on an imbalanced credit-risk dataset |
| [bank-marketing-decision-tree](https://github.com/brandonwaltersai/bank-marketing-decision-tree) | Decision-tree tuning under class imbalance and the operational cost of optimizing the wrong metric |
| [whas500-survival-analysis](https://github.com/brandonwaltersai/whas500-survival-analysis) | Kaplan-Meier, log-rank testing, Cox proportional hazards, and concordance evaluation |

</details>

## Evidence boundaries

- The RAG capstone metrics above are historical; citation-ID validity is not claim-level correctness, and retrieval presence is not retrieval relevance.
- The Secure Document Intelligence extension is a local research reference, not a production-certified system. See its [model experiment and limitations](https://github.com/brandonwaltersai/rag-capstone-qa/blob/main/docs/document-intelligence-model-experiment.md).
- The complaint-triage service is a local reference application; its review threshold was set on training data to accept predictions at 90% accuracy and reached 89.8% on later complaints, so it is not a risk guarantee.
- The distributed SVM results are historical comparisons of different model families; they do not establish a multi-node scaling advantage.

## Technical development

Current technical development is concentrated on the production side of AI systems:

- **Open-source LLM systems:** Hugging Face Transformers, GPU inference, PEFT/LoRA/QLoRA, quantization, instruction tuning, RAG, sentence embeddings, benchmarking, and model cards
- **Production-inference concepts:** vLLM architecture, KV-cache memory pressure, PagedAttention, continuous batching, request scheduling, concurrency, streaming, and latency-vs-throughput tradeoffs
- **Containerized AI/ML:** Docker, Docker Compose, container networking, volumes, reproducible Python environments with `uv`, Ollama/Open WebUI, GPU-enabled model serving, and multi-service application patterns
- **GPU-accelerated computing:** CUDA Python, CuPy, RAPIDS cuDF, Numba, custom CUDA kernels, thread/block/grid execution, GPU memory movement, shared memory, and memory coalescing
- **ML data engineering:** cleaning and wrangling, imputation, EDA, outlier analysis, feature engineering, encoding, scaling, and transformation

The distinction matters: containerization, CUDA/GPU exercises, open-source-model deployment, QLoRA/RAG, and benchmarking are hands-on training; vLLM, multi-GPU scaling, autoscaling, and large-scale observability are currently represented as studied production concepts rather than claimed production ownership.

## Education & credentials
- **M.S., Data Analytics — University of Maryland Global Campus | May 2026 | GPA 3.80**
- **Graduate Certificate, Business Analytics — University of Maryland Global Campus | May 2026**
- **M.S., Cyber Operations — University of Maryland Global Campus | June 2022 | GPA 4.00**
- **B.A., Intelligence Studies, Concentration in Intelligence Operations — American Military University**
- **PMP® | CompTIA SecurityX | Security+ CE | Data+ ce | Network+ CE | CEH | CNDA**
- **Clearance: Active Clearance**

## Design philosophy

The common thread across my AI work is **safe failure over confident failure**. Unsupported RAG answers with missing or invalid citation IDs are blocked by code-level checks, low-confidence classifier decisions are routed to human review, and evaluation artifacts document where systems are weak rather than hiding failure modes behind aggregate metrics.

I care about the full path from **data → model → API → container → GPU/inference → orchestration → monitoring → security → operational use**.

*Portfolio lists above include Brandon-authored/refactored work only. Forked repositories on this account are retained as reference material and are not presented as original portfolio projects.*

## Connect
[LinkedIn](https://www.linkedin.com/in/bw172b29208/)
