# Hi, I'm Gopi Krishna Reddy Pittu

**AI / LLM Engineer — building applied, production-patterned LLM systems with a security and evaluation focus.**

I design and ship retrieval and agentic systems on top of foundation models: RAG pipelines, tool-using agents, guardrails, and the evaluation harnesses that prove they actually work. I come from a cybersecurity background (M.S. in Cybersecurity), so I tend to build with an eye for failure modes, adversarial inputs, and measurable reliability rather than demos that only work once.

Open to AI Engineer roles, especially at the intersection of applied LLM engineering and security.

---

## Featured Projects

**[Aegis Index](https://github.com/GopiKrishnaPittu/Aegis_Index)** — a security-focused RAG service over NIST, CVE, and MITRE ATT&CK sources.
Hybrid (dense + BM25) retrieval, cross-encoder reranking, sentence-level context pruning, and a confidence gate that *refuses* to answer before ever calling the LLM when nothing relevant is retrieved. Every default was chosen from a real evaluation harness (retrieval + LLM-as-judge metrics), not intuition — including catching a "90% token reduction win" that had silently broken an answer. FastAPI + Streamlit.

**[Lumen Proxy](https://github.com/GopiKrishnaPittu/Lumen_Proxy)** — an agentic AI security gateway that defends LLM applications against prompt injection.
A tiered architecture where a fast local heuristic engine resolves most inputs and escalates the rest to an LLM "judge" for semantic reasoning, with a real-time monitoring dashboard and a full audit trail for every decision.

---

## What I Work With

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs%20%26%20RAG-000000?logo=openai&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FCA326?logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)

- **LLM application layer:** RAG, hybrid retrieval, reranking, context/prompt engineering, agentic & tool-using workflows
- **Reliability & safety:** evaluation harnesses (LLM-as-judge, retrieval metrics), confidence gating, adversarial robustness, prompt-injection defense
- **Stack:** Python, sentence-transformers, ChromaDB, BM25, FastAPI, Streamlit, Gemini API
- **Foundations:** M.S. Cybersecurity · B.Tech Computer Science

---

## How I Build

I measure instead of assuming, I stay honest about limitations (my project READMEs document where things *failed* and what I learned), and I treat "ship it" as including "prove it works." Most of what's worth reading in my repos is in the engineering notes, not just the code.

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/gopi-krishna-pittu)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/GopiKrishnaPittu)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:gopikrishnapittu21@gmail.com)
<!--
**GopiKrishnaPittu/GopiKrishnaPittu** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
