![Evren Cao · Forward Deployed Engineer](./evren.svg)

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

I build AI systems and industrial software for manufacturers. My role combines fieldwork with model validation, full-stack development and on-site delivery. Recent projects include an engineering workspace powered by language models and tools for testing production decisions in simulation.

### Engineering work

![Concept drawing of a production floor with an exploded mechanical assembly, connected workstations and a forecast](./figures/engineering.svg)

**LLM platforms** · The web and desktop workspace connects project files, conversations and engineering tools. A language model interprets requests and locates the relevant passages. Deterministic checks verify values, units and permissions before calculations run.

**3D design** · A single dimension change can affect the model, drawings and bill of materials. Engineers can inspect a cross-section, check clearances and compare revisions side by side before signing off.

**Forecasting and optimization** · Offline simulations use multi-step forecasts to compare operating strategies. One study weighed water quality against energy use. Another mapped product quality risk against the cost of changing process settings.

**Systems integration** · I developed monitoring tools, electronic batch records and on-site inference services. When a display and a sensor disagree, replaying commands and readings on the same timeline helps pinpoint the fault.

### Inference under load

Two local tests ran Qwen3 8B on a single RTX 5070 at the same average rate. Switching from evenly spaced requests to bursts of four every 3.2 seconds pushed p90 queue time from **7.24 ms to 1,482.70 ms**. Both runs completed all 80 requests.

[![Queue time for evenly spaced requests and bursts of four. Each dot represents one arrival in a 12.8-second window.](./figures/inference.svg)](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md)

[Load test and setup](https://github.com/YueranCao2001/learning-record/blob/main/practice/local-inference/stage-report.md) · [Routing evaluation](https://github.com/YueranCao2001/learning-record/blob/main/practice/intent-routing/model-card-rejection-v2.md) · [Retrieval and citation checks](https://github.com/YueranCao2001/learning-record/blob/main/practice/rag-baseline/closeout-20261222.md)

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code and experiments](https://github.com/YueranCao2001/surgclip)

SurgClip adapts CLIP to rank seven surgical phase descriptions for each video frame. Separate tests measured retrieval accuracy and assessed vector compression. Quantizing the adapter to INT8 cut file size by **74.7%** but more than tripled CPU latency in this benchmark.

[![Adapter-only benchmark. FP32 to INT8 reduced file size from 2.006 to 0.507 MiB and raised CPU latency from 0.0474 to 0.1605 ms.](./figures/surgclip.svg)](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json)

Adapter only, excluding the CLIP backbone · [Benchmark data](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json)

### Technical stack

**Models and data** · Python, PyTorch, Transformers, LoRA, scikit-learn, SciPy, SQL  
**Applications and 3D** · TypeScript, React, Electron, Three.js, WebGL, C++  
**Services and deployment** · FastAPI, PostgreSQL, SQLite, Redis, Docker, Linux, Playwright

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
