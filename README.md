# Reducing Hallucinations in LLMs Using RAG

A literature review and research-gap analysis on how **Retrieval-Augmented Generation (RAG)** can reduce hallucinations in Large Language Models.

> **Status:** Research phase. This repo holds the literature review, findings and gap analysis. It does not contain a working RAG implementation yet.

---

## The Problem

Large Language Models often produce fluent but factually wrong or unsupported answers, known as **hallucinations**. This is a serious obstacle in domains where accuracy matters, such as education, healthcare, law and research. Because LLMs rely only on knowledge frozen into their parameters at training time, they can't reliably handle recent, niche or domain-specific facts.

## Why RAG?

Retrieval-Augmented Generation grounds the model's answer in external documents:

1. **Retrieve** relevant passages from a knowledge source for the user's query.
2. **Augment** the prompt with the retrieved evidence.
3. **Generate** an answer conditioned on that evidence.

```
User Query -> Retriever -> Relevant Documents -> LLM (query + evidence) -> Grounded Answer
```

This keeps knowledge updatable without retraining and makes answers easier to verify against sources.

## Key Findings and Research Gaps

Reading across the surveyed papers, RAG helps but does not fully solve hallucination. The main open problems I identified:

| Gap | Why it matters |
|---|---|
| **Noisy retrieval** | Irrelevant or low-quality retrieved passages can mislead the model into a wrong answer. |
| **Conflicting sources** | Retrieved documents may disagree, and the model needs a way to decide what to trust. |
| **Latency vs. factuality** | More retrieval and verification improves accuracy but slows responses. |
| **Long-tail knowledge** | Rare or niche facts are poorly covered by both the model and common retrievers. |
| **Query reformulation** | Poorly phrased queries retrieve poor evidence, so rewriting queries is an open lever. |

Full details are in [`RAG_Findings_and_Research_Gaps.pdf`](RAG_Findings_and_Research_Gaps.pdf).

## Repository Contents

| File / Folder | Description |
|---|---|
| `RAG_Findings_and_Research_Gaps.pdf` | Synthesis of findings and the research gaps identified |
| `Research_Papers_Summary.pdf` | IEEE-style summaries of the papers reviewed |

## Papers Reviewed

- Shi et al., **DRO**, *ACM Transactions on Information Systems*, 2026
- Tonmoy et al., *A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models*, [arXiv:2401.01313](https://arxiv.org/abs/2401.01313)
- *Survey on Factuality in Large Language Models*

## Roadmap

- [x] Select topic and review the literature
- [x] Summarise papers and identify research gaps
- [ ] Expand into a full technical report (problem, background, existing work, gaps, methodologies, applications, limitations, future work)
- [ ] Build a small RAG prototype and compare answers with and without retrieval

## Author

**Vatsal Dixit**, B.Tech CSE (AI & ML), Bennett University

[GitHub](https://github.com/Vatsal123-169) | [LinkedIn](https://www.linkedin.com/in/vatsal-dixit-5a260434a/)

---

*This is a student research project. Summaries are my own reading of the cited papers; please refer to the original sources for authoritative details.*
