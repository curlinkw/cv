[GitHub](https://github.com/curlinkw) · [Telegram: @curlinkw](https://t.me/curlinkw)

---

Education
=========

### Moscow Institute of Physics and Technology (MIPT, МФТИ) — 2020–2024

Faculty of Applied Mathematics and Informatics (ФПМИ), Department of ABBYY.

### All-Russian Olympiad in Informatics (ВСОШ)

Two-time prize-winner in grades 9 and 10; the grade 11 edition was not held due to COVID.

# Experience & Projects

## Independent Researcher & Engineer — March 2026 – Present

Independent research and engineering on long-term memory for AI systems and product integration. *Full ownership and responsibility* across research, architecture, implementation, deployment, and operation.

### Long-Term Memory for Chat

Built long-term memory for chat using custom memory algorithms on top of **LangGraph** and a custom parser. Calibration of the memory algorithms is *in progress*. A public chat assistant extended with this memory is available at [chat.puku.pw](https://chat.puku.pw). It uses **Yandex OAuth**, requires a custom **DeepSeek** API key, and is currently completely free to use.

### [puku-markdown](https://github.com/curlinkw/puku-markdown/tree/main) — Pure CommonMark Parser & Renderer

Open-source, pure CommonMark parser and renderer used as the Markdown AST layer inside the memory system. Explicit-stack, dependency-free **Python 3.12+**, fully CommonMark-compliant for block elements, and includes a round-trip-compliant renderer back to text. Began as a refactoring of `markdown-it-py`; widely used across personal products, including the memory system. Published on **PyPI**.

### Stack & Production

Containerized and operated for reproducibility and low operational overhead.
   -    **Deployment / infrastructure:** container orchestration with **Docker Swarm**; **Traefik** reverse proxy; private **PyPI** and **Docker registries** on dedicated infrastructure servers, separate from production application servers.
   -    **Backend / coordination:** asynchronous memory service on **ARQ** workers; **Redis** for coordination and pub/sub.
   -    **Persistence:** **Postgres** for the **LangGraph** checkpointer, chat-interface state, and long-term memory; custom serializable memory schema modeled with **SQLAlchemy ORM** and managed through **Atlas** migrations.
   -    **Chat surface / experimentation:** private **Chainlit** fork with security fixes and behavioral changes; **MLflow** for prompt and hyperparameter experimentation and tracking.

---

## Yandex — Product Search — October 2025 – February 2026

Trained and integrated LLM models to construct the filters-section for an entity on the market from raw HTML-extracted data aggregated from many sources. Worked within Yandex infrastructure (**Nirvana**, etc.), owning model training and raw-data processing.

Product search is the filters you see when searching in the products vertical. The model extracted filters from the sites of various sources and marketplaces (Ozon, Market, and other platforms). Example search: [refrigerator — products vertical](https://ya.ru/search?text=%D1%85%D0%BE%D0%BB%D0%BE%D0%B4%D0%B8%D0%BB%D1%8C%D0%BD%D0%B8%D0%BA&products_mode=1&lr=10849).

   -    **Raw-data processing:** Built preprocessing and filtering pipelines for noisy, heterogeneous HTML-extracted data from many sources; normalized, cleaned, deduplicated, and validated records into reliable training inputs.
   -    **Human data annotation leadership:** Led human data annotation: formulated annotation tasks, coordinated with teams and annotators, and evaluated annotation results. The annotated data was used for model training.
   -    **LLM annotation pipeline:** Developed a pipeline for annotating and evaluating data using larger LLMs; the resulting annotations were used in model training.
   -    **Model training:** Trained LLM models on large-scale raw data, including data annotated by humans and by LLMs, iterating on architecture, hyperparameters, and training objectives; handled source-dependent variation, missing attributes, and noisy extractions.
   -    **Evaluation & integration:** Designed evaluation metrics, validated model quality, and successfully integrated the models into the production search pipeline; collaborated with the product team to define requirements and rollout.

---

## Sberbank — Procurement Department — September 2024 – June 2025

Built LLM agents to analyze procurement documents, including purchase requests, using **LangGraph**, **FAISS**, **RAG**, and related tooling.
   -    **Agentic document analysis:** Designed LangGraph-based agent workflows to analyze procurement documents, decomposing document review into multi-step LLM-driven processes.
   -    **Retrieval-augmented analysis:** Built FAISS-backed retrieval over procurement document collections to ground model outputs in source documents and support document-level analysis.
   -    **Procurement use cases:** Automated analysis of purchase requests and related procurement documents to support the procurement department.
   -    **Stack:** **LangGraph**, **FAISS**, **RAG**, and related LLM tooling.

---

## Tinkoff — Speech-to-Text Inference Optimization — September 2023 – March 2024

Worked on accelerating voice-to-text models at the C/CUDA level, contributing to a fork of **FasterTransformer** and running profiling and optimization experiments for **Whisper** and **Conformer**.
   -    **Low-level inference optimization:** Implemented and tuned C/CUDA components in a **FasterTransformer** fork to improve speech-to-text model inference speed.
   -    **Model profiling:** Profiled **Whisper** and **Conformer** workloads to identify performance bottlenecks and guide optimization work.
   -    **Optimization experiments:** Ran targeted experiments to evaluate and improve inference performance for voice-to-text models.
   -    **Stack:** **C**, **CUDA**, **FasterTransformer** fork, **Whisper**, **Conformer**.

---

## Diploma Research — ABBYY · Moscow · September 2023 – March 2024

Trained handwritten-text recognition models (ResNet family) in **PyTorch** and **PyTorch Lightning**, owning the training and augmentation work on synthetic and human-annotated datasets supplied by the company.

   -    **Data augmentation & training:** Designed and ran systematic data-augmentation experiments to improve recognition robustness; managed the training pipeline and evaluation loop in **PyTorch Lightning**.
   -    **Experiment iteration:** Iterated on architecture and augmentation choices against a fixed validation protocol, keeping experiments reproducible.
   -    **Outcome:** Boosted recognition quality and *significantly* improved training stability.
