# Reem Zekry

AI engineer in Cairo. I build LLM systems — assistants, retrieval, classification — and I ship the evaluation and the guardrails with them, not after them.

[LinkedIn](https://www.linkedin.com/in/reemhatemzekry) · [GitHub](https://github.com/ReemZekry) · [Kaggle](https://www.kaggle.com/reemhatemzekry)

I work across the whole path: data, model, evaluation, and the interface someone actually uses. Most of my recent work is banking assistants and retrieval systems, where a wrong answer costs something, so the engineering goes into what happens when the model is wrong — guardrails, refusals, and numbers from an evaluation set rather than a claim in a README.

## Now

- **AI Lead at GDG**, since July 2026.
- **AI Engineer**, most recently at **Teradata Egypt** (Jun – Nov 2026), before that **Orange** (Feb – Jun 2026).
- Building in the open: [natural-language-to-sql-agent](https://github.com/ReemZekry/natural-language-to-sql-agent) puts three independent safety layers between an LLM and a database; [measured-rag-retrieval](https://github.com/ReemZekry/measured-rag-retrieval) compares dense, hybrid and re-ranked retrieval on the same 60 questions instead of arguing about which one is better.

## Community

- Project Management Team Lead, Enactus Benha (Nov 2024 – Aug 2025)
- Tech Lead, Google Developer Student Clubs (Jul 2022 – Jul 2023), AI Technical before that (Sep 2021 – Jul 2022)
- Scientific member, IEEE
- Judge at AI and robotics competitions

## Education

- **BSc Computer Science, AI major**, Benha University, Oct 2021 – Jul 2025. GPA 3.6/4.
- **Graduation project:** PCOS diagnosis from medical imaging with deep learning and generative AI — 95.3% accuracy across 30,000 patients.

## How I work

Prompting a model to be careful is not a control. A metric I did not measure is an opinion. An explanation is part of the deliverable, not a bonus.

Three habits follow from that: a baseline before any change, a failure path for anything that can act on real data, and the evaluation set checked in next to the code.

## Process

1. **Frame it as a number.** What the question is, what the metric is, what counts as wrong.
2. **Build the smallest pipeline that produces that number.**
3. **Measure the baseline** before touching the model.
4. **Harden the expensive failure** — guardrail, refusal or human confirmation — and leave the cheap ones alone.
5. **Ship the evaluation with the code**, so the result can be re-run and argued with.

## Skills

- **LLM and agents** — Hugging Face Transformers, LangGraph, MCP, RAG, FAISS, prompt design, Mistral and Gemini APIs, Ollama
- **Deep learning** — PyTorch, TensorFlow, Keras, OpenCV
- **Data** — Python, SQL, pandas, NumPy, Matplotlib, Seaborn
- **Deployment** — FastAPI, Docker, Git
