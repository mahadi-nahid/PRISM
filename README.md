# PRISM: Agentic Retrieval with LLMs for Multi-Hop Question Answering

### We propose an agentic retrieval framework for multi-hop QA that balances precision and recall via iterative LLM agents, yielding compact evidence, outperforming baselines, and boosting QA accuracy with less irrelevant context.



<image src="method.png">


  
## Abstract 

> Retrieval plays a central role in multi-hop question answering (QA), where answering complex questions requires gathering multiple pieces of evidence.
We propose **PRISM**, an agentic retrieval framework that leverages large language models (LLMs) in a structured loop to retrieve relevant evidence with high precision and recall. PRISM decomposes retrieval into three specialized agents: a Question Analyzer that breaks complex queries into sub-questions, a Selector that identifies the most relevant context for each sub-question (focusing on precision), and an Adder that brings in any missing evidence (focusing on recall). The iterative interaction between the Selector and Adder produces a compact yet comprehensive evidence set, avoiding both brittle error propagation and noisy context accumulation. It achieves higher retrieval accuracy while filtering out distracting content, enabling downstream QA models to surpass full-context answer accuracy while relying on significantly less irrelevant information. Experiments on four challenging multi-hop QA benchmarks, including HotpotQA, 2WikiMultiHopQA, MuSiQue, and MultiHopRAG, demonstrate that our approach consistently outperforms strong baselines.

## Citation

If you want to cite our papers, please use:

```bibtex
@inproceedings{
nahid-rafiei-2024-prism,
title={PRISM}: Agentic Retrieval with {LLM}s for Multi-Hop Question Answering,
author="Nahid, Md Mahadi Hasan and Rafiei, Davood",
booktitle={The 2026 Conference on Empirical Methods in Natural Language Processing},
year={2026},
url={https://openreview.net/forum?id=hxDlSTfubN}
}
```
