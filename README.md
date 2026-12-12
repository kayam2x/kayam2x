# Kayam Dhungana

I build evidence-grounded AI for health: systems that cite their sources and say "not found" when the data doesn't support an answer.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=0d1117)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white&labelColor=0d1117)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logoColor=white&labelColor=0d1117)
![Ollama](https://img.shields.io/badge/Ollama-FFFFFF?style=flat-square&logo=ollama&logoColor=black&labelColor=0d1117)

## Projects

| Project | What it does | Results |
| --- | --- | --- |
| [LabelLens](https://github.com/kayam2x/labellens) | Answers questions about FDA drug labels. Every sentence cites the label section and version it came from. Hybrid BM25 + dense search, cross-encoder rerank, sentence-level verifier, local 7B model. | 86.2% recall@8 on 240 answerable questions. Refused 30 of 30 unanswerable held-out questions. 87.2% citation precision on the 13 of 20 answerable questions it answered. |
| [ecg-breakpoint](https://github.com/kayam2x/ecg-breakpoint) | Pre-registered study of when a beat detector stops working under electrode-motion noise. 44 MIT-BIH records, noise added at known SNRs, reproducible with `make`. | Pan-Tompkins passes the pre-registered thresholds down to 12 dB SNR and fails at 6 dB. Extra filtering did not move that point. |

Both READMEs list their limitations. LabelLens still struggles with cross-drug questions, and I'm working on that.

## Background

Eagle Scout. Emergency department volunteer. Built a biomarker literature pipeline for a hospital research team. Active Virginia Pharmacy Technician Trainee. Working through the Google Data Analytics Certificate (courses 1 to 4 of 8 done).

## Contact

[LinkedIn](https://www.linkedin.com/in/kayam-dhungana) · [kayam2x@gmail.com](mailto:kayam2x@gmail.com) · Northern Virginia
