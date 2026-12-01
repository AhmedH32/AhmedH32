# Ahmed Hassan

**AI Backend & LLM Engineer** · Alexandria, Egypt (Open to Remote)  
B.Sc. Computer Engineering @ AASTMT (Rank #1 · GPA 3.93/4.00 · Expected Jan 2027)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/ahmed-hassan-a6130a254)
[![Codeforces](https://img.shields.io/badge/Codeforces-Expert%201618-1F8ACB?style=flat&logo=codeforces&logoColor=white)](https://codeforces.com/profile/Ahmedhassan3233)
[![Email](https://img.shields.io/badge/Email-ahmed.h.moustafa2003%40gmail.com-333333?style=flat&logo=gmail&logoColor=white)](mailto:ahmed.h.moustafa2003@gmail.com)

I build low-latency LLM/VLM serving backends, evaluated RAG pipelines, and structured-output inference systems in Python and Modern C++.

---

## Featured Engineering Work

### [AI Gym Coach (Marany)](https://github.com/AhmedH32/ai-gym-coach) · [Live App](https://ai-gym-coach-nine.vercel.app/) · [API Docs](https://ahmed-h-moustafa2003--ai-gym-coach-v2-gymcoachservice-api.us-east.modal.run/docs)
*Production RAG & high-throughput LLM serving backend (`vLLM`, `FastAPI`, `ChromaDB`, `Modal GPUs`, `GitHub Actions`, `React Native`)*
- **vLLM Serving & Prefix Caching:** Cut p50 E2E latency from `105.4 s` to **4.49 s** (A10G) / **3.10 s** (L40S), lifted single-user decode to **130.5 tok/s** (`7.66 ms` ITL, L40S), and cut ~3.8K-token warm TTFT from `27.1 s` to **48.5 ms** via 4-bit AWQ, FlashAttention-2, CUDA graphs, and prefix caching.
- **Semantic Routing & Two-Stage RAG:** Replaced a 7B QLoRA router (`15.78 s`) with vLLM Semantic Router's `vela3-fast` (`380M` UltraBERT; **56.7 ms** A10G / **42.0 ms** L40S p50); paired with decoupled colloquial-cue indexing (BGE) + Cross-Encoder reranking, raising Recall@3 (`58.3% → 100.0%`) and MRR (`0.562 → 0.958` in `61.6 ms` p50).
- **Concurrency Bulkheads & CI/CD SLO Gates:** Co-located 4 models (~8B params) on a 24 GB GPU at **100% (16/16)** burst reliability (**251.5 tok/s** aggregate decode on A10G; **3,902.5 tok/s** total throughput w/ prefix cache on L40S) using `asyncio.Semaphore` bulkheads (`5.78 → 2.44 GiB` peak VRAM, 0 OOMs), gated by a 4-stage GitHub Actions/Modal staging pipeline enforcing CUDA ABI parity, SSE TTFT/ITL, 8-user burst accuracy, and a 3.2 GB VRAM ceiling.

### [MediBot](https://github.com/AhmedH32/medibot)
*Hybrid edge-to-cloud AI backend & serverless VLM arbitration stack (`vLLM`, `llama.cpp`, `Modal L40S`, `ChromaDB`, `ONNX Runtime`, `YOLO26n`, `Firebase/FCM`, `pytest`)*
- **Serverless VLM Fall Verification:** Benchmarked 5 FP8 VLMs (dense vs. sparse MoE) across 3 privacy-masking modes on a 35-image Le2i/URFD benchmark, locking `Qwen3.6-35B-A3B-FP8` at **100% fall recall (48/48)** and **98.2% specificity (56/57)** over 3 seeds; deployed on Modal L40S with native MTP (`K=2`, ~139–180 tok/s), post-`</think>` XGrammar JSON (~130 ms), and GPU snapshots + vLLM Sleep Mode (**6.52 s** warm E2E; ~44 s cold start; **2.94 s** `/wake_up` VRAM reload; `4/4` live E2E).
- **Clinical Triage & Parent-Document RAG:** Built a 150-protocol clinical RAG store (parent-doc max-pooling over top-20 child cues + patient risk-modifier late fusion) fronted by a pure-NumPy Stage-1 gate (**0.9919** 5-fold Cross-Val / **0.9712** OOD ROC-AUC); on a sealed 120-sentence OOD bake-off, GBNF-constrained Gemma 4 E2B cut clinical error cost **52.0%** (`356 → 171`) at **90.8%** accuracy and **100%** schema adherence while reusing resident models vs. a `+241 MB` NLI cross-encoder.
- **Streaming Voice Engine & HIL Verification:** Engineered a single-pass `llama-server` pipeline with pinned system/profile KV prefix caching (isolating background memory compaction on a separate slot), early ~5–8 token `[TAG]` escalation + Severity Floor Lock, async Piper TTS clause pipelining, JSON-only Firebase/FCM multicast alerts, and a 50 Hz (`5/10-byte`) binary UART daemon validated across **27/27** automated `pytest` HIL tests.

### [Earthquake-Induced Tsunami Early Warning System](https://github.com/AhmedH32/earthquake-tsunami-prediction)
*Applied ML & cost-asymmetric risk calibration (`Python`, `Scikit-Learn`, `NumPy`)*
- Eliminated anti-meridian coordinate discontinuities via 3D unit-sphere Cartesian projections `(x, y, z)` with cyclical temporal features, and formulated an `O(N log N)` cost-asymmetric threshold sweep (`τ* = 0.324`) raising test recall to **96.6%** (`F2 = 0.922`).

---

## Core Technical Stack

| Area | Technologies |
| :--- | :--- |
| **LLM/VLM Serving & AI** | `vLLM`, `llama.cpp`, `PyTorch`, `ONNX Runtime`, Structured Outputs (`XGrammar`, `GBNF`), Hybrid RAG (`ChromaDB`, `FAISS`, Bi-Encoder & Cross-Encoder Reranking), `PEFT/QLoRA`, `YOLO` |
| **Backend & Systems** | `Python` (`FastAPI`, `AsyncIO`, `Pydantic v2`), `Modern C++ (17/20)`, REST & SSE Streaming APIs, Concurrency Control, Binary Framing & Serial/TCP Protocols, Latency & VRAM Profiling |
| **Cloud, Data & DevOps** | `Modal` Serverless GPUs (`L40S`, `A10G`, `L4`, `T4`), `Firebase` (`Firestore`, `FCM`), `Docker` / `Docker Compose`, `GitHub Actions`, `Linux` (`x86`/`ARM64`), `pytest`, `Git` |
| **Client** | `TypeScript`, `React`, `React Native` (`Expo`, Web & Android), `Vercel` |

---

## Competitive Programming & Academic Standing

- **Codeforces Expert (Peak Rating 1618):** 1,500+ algorithmic problems solved in Modern C++ (DP, graph theory, combinatorics, lazy segment trees, HLD).
- **3x ECPC National Finalist (2024, 2025, 2026) & NUCPA Finalist (2026).**
- **Rank #1 in Cohort (GPA 3.93/4.00):** Computer Engineering, AASTMT.
