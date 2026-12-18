# RSI

Recursive self-improvement: a system uses its own outputs to get better at the same kind of work.

This page starts with the data loop from Wentao Zhang's group at Peking University. The model stays fixed. DataFlow prepares the data, DataFlex changes which data the model sees while it trains, and One-Eval turns an evaluation request into a traceable run. All three sit on one protocol: data is a table, and operators generate, evaluate, filter, and refine.

Papers for this topic are listed on this page. They are not copied into the repository README.

## Data loop

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [DataFlow](https://arxiv.org/abs/2512.16676) | 2025.12 | Liang et al., SIGMOD 2027 | Training data is a table. Operators generate, score, filter, and rewrite rows, and prompts are separate from operators so the same logic can change domain. About 200 operators and six pipelines cover text, math, code, Text-to-SQL, agentic RAG, and knowledge extraction. DataFlow-Agent writes a pipeline from a natural-language request and checks it before it runs. A 10K-sample mix from these pipelines lets a base model pass counterparts trained on 1M Infinity-Instruct examples. Text-to-SQL gains up to 3 execution-accuracy points over SynSQL, code benchmarks gain about 7 points on average, and math gains 1–3 points on MATH, GSM8K, and AIME. | [Code](https://github.com/OpenDCAI/DataFlow) · [Docs](https://opendcai.github.io/DataFlow-Doc/) · [Data](https://huggingface.co/datasets/OpenDCAI/dataflow-instruct-10k) |
| [DataFlex](https://arxiv.org/abs/2603.26164) | 2026.03 | Liang et al., NeurIPS 2026 | A benchmark and training platform on LLaMA-Factory for choosing, mixing, and reweighting data during optimization. Ten methods share one trainer, dataloader, and distributed stack, including DeepSpeed ZeRO-3, and run under the same seeds and splits. Dynamic selection beats training on all the data on MMLU for Mistral-7B and Llama-3.2-3B. The gain is larger on the smaller model, up to 13.3 points. DoReMi and ODM win on different domains when pretraining Qwen2.5-1.5B on SlimPajama at 6B and 30B tokens. | [Code](https://github.com/OpenDCAI/DataFlex) · [Poster](https://neurips.cc/virtual/2026/poster/139364) |
| [One-Eval](https://arxiv.org/abs/2603.09821) | 2026.03 | Shen et al., arXiv 2026 | A sentence such as "evaluate math reasoning" becomes a workflow: pick benchmarks, fetch and align the data, run the model, choose metrics, and write a report. People can stop, edit, and roll back at those steps. Each score keeps the samples behind it. The workflow is built from DataFlow operators and LangGraph. | [Code](https://github.com/OpenDCAI/One-Eval) |
