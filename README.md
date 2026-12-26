<div align="center">

<img src="assets/header.svg" alt="Kayam Dhungana. Clinical AI, agentic systems, LLM evals, AI infrastructure." width="100%">

### Teaching retrieval systems to say "I&nbsp;don't&nbsp;know."<br>Still learning the same lesson&nbsp;myself.

[![Email](https://img.shields.io/badge/Email-Kayam4kd%40gmail.com-2dd4bf?style=flat-square&logo=gmail&logoColor=white&labelColor=0d1117)](mailto:Kayam4kd@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-kayam--dhungana-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/kayam-dhungana)

</div>

I build AI systems for healthcare and spend most of my time on retrieval, evaluation, and reliability: getting a model to cite where an answer came from, and to refuse when it can't. I'm still learning, and I write the evals before I trust the output.

## Featured projects

<a href="https://github.com/kayam2x/labellens"><img src="assets/labellens-card.svg" alt="LabelLens: cited FDA label answers, or a refusal. 86.2% recall@8 on 240 questions." width="560"></a>

- Searches **500 FDA drug labels** with hybrid BM25 and dense retrieval, then reranks with a cross-encoder
- A **sentence-level verifier** checks every claim against its source, and the system refuses when the labels don't say
- Runs on a **local model**, with evaluation and refusal tests in the repo
- [Source and full results](https://github.com/kayam2x/labellens)

<img src="assets/pipeline.svg" alt="How LabelLens answers: query, search, rerank, verify, then a cited answer, or a refusal." width="580">

<a href="https://github.com/kayam2x/labellens"><img src="assets/labellens-citation.png" alt="LabelLens answering a dosing question with a highlighted citation in the source panel" width="720"></a>

<img src="assets/billaudit-card.svg" alt="BillAudit, in development, private repository: medical billing and coding discrepancies." width="560">

- Uses **public CMS data**: Physician Fee Schedule, HCPCS, and NCCI
- A **deterministic verifier** checks each finding, so a model can suggest an error but can't make one up
- Built and tested on **synthetic billing data**
- Status: in development. The repository is private.

## Research

Since September 2026 I've worked with Dr. Ljubica Caldovic's research group at Children's National, on AI-assisted PubMed literature screening for traumatic brain injury and hypoxic-ischemic injury.

## Stack

| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white&labelColor=0d1117) |
| **AI and ML** | ![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FF9D00?style=flat-square&logo=huggingface&logoColor=white&labelColor=0d1117) ![Ollama](https://img.shields.io/badge/Ollama-1f2937?style=flat-square&logo=ollama&logoColor=white&labelColor=0d1117) |
| **Retrieval** | ![BM25](https://img.shields.io/badge/BM25-2dd4bf?style=flat-square&labelColor=0d1117) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white&labelColor=0d1117) |
| **Backend and frontend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=0d1117) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white&labelColor=0d1117) |
| **Testing and tools** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white&labelColor=0d1117) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white&labelColor=0d1117) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white&labelColor=0d1117) |

<sub>Recently completed: Google AI Essentials (Google, Aug 2026) · MATLAB Onramp (MathWorks, Dec 2026)</sub>
