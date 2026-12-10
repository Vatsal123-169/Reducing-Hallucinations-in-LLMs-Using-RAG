# References

Papers reviewed for this project. PDFs are not re-hosted in this repository; use the links below to read the originals.

## IEEE-style citations

**[1]** Z. Shi, L. Yan, W. Sun, Y. Feng, P. Ren, X. Ma, S. Wang, D. Yin, M. de Rijke, and Z. Ren, "Direct retrieval-augmented optimization: Synergizing knowledge selection and language models," *ACM Trans. Inf. Syst.*, vol. 44, no. 4, Art. 94, May 2026, doi: [10.1145/3795527](https://doi.org/10.1145/3795527).

**[2]** S. M. T. I. Tonmoy, S. M. M. Zaman, V. Jain, A. Rani, V. Rani, A. Chadha, and A. Das, "A comprehensive survey of hallucination mitigation techniques in large language models," *arXiv preprint* arXiv:2401.01313, 2024.

**[3]** C. Wang *et al.*, "Survey on factuality in large language models: Knowledge, retrieval and domain-specificity," *arXiv preprint* arXiv:2310.07521, 2023.

## Links

| # | Paper | Type | Links |
|---|---|---|---|
| 1 | Direct Retrieval-augmented Optimization (DRO) | Journal paper, ACM TOIS 2026 | [DOI](https://doi.org/10.1145/3795527) · [arXiv:2505.03075](https://arxiv.org/abs/2505.03075) · [Code](https://github.com/mangopy/direct-rag-learning) |
| 2 | A Comprehensive Survey of Hallucination Mitigation Techniques in LLMs | Survey, arXiv 2024 | [arXiv:2401.01313](https://arxiv.org/abs/2401.01313) |
| 3 | Survey on Factuality in LLMs: Knowledge, Retrieval and Domain-Specificity | Survey, arXiv 2023 | [arXiv:2310.07521](https://arxiv.org/abs/2310.07521) · [Companion repo](https://github.com/wangcunxiang/LLM-Factuality-Survey) |

## One-line takeaways

1. **DRO** proposes training a generative knowledge-selection model and the LLM generator together, end to end, so that the documents chosen are the ones that actually improve the final answer.
2. **Hallucination mitigation survey** organises the many techniques for reducing hallucination (including retrieval-based ones) into a single taxonomy.
3. **Factuality survey** covers how LLMs store facts, why they get them wrong, how factuality is evaluated, and how retrieval-augmented LLMs can improve it.

---

*Summaries above are my own short descriptions. For authoritative details, please refer to the original papers.*
