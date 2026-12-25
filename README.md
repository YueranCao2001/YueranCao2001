![Evren Cao · Forward Deployed Engineer](./evren.svg)

**Jincheng Technology** · Artificial Intelligence and Micro Structure Laboratory (AIMS-Lab), Shanghai Jiao Tong University · Minhang, Shanghai

I build AI systems and industrial software for manufacturing teams. My work starts on the shop floor, where operators walk me through the decisions they make and the limits they work within. After testing models and prototypes in the lab, I work with those teams to integrate the software, run field trials and hand it over.

### Engineering work

![Illustrations of an LLM workspace with source review, a time-series forecast and an exploded mechanical assembly](./figures/engineering.svg)

**LLM platforms** · I built a web and desktop workspace where engineers can search technical references, run tools and draft documents. Long tasks run in the background. Reviewers can trace citations to the original text and compare drafts side by side.

**Forecasting and control** · I develop models that forecast several steps ahead from production data. Historical replay and simulation let me compare strategies, test operating limits and identify when an operator should step in.

**Interactive 3D** · I built tools for reviewing workshop layouts and mechanical assemblies. Engineers can adjust dimensions, inspect cross-sections and check clearances before committing to a design.

**Systems integration** · I develop APIs, data services and on-site inference software. When a dashboard disagrees with a field reading, I trace the signal through the system, reproduce the fault and verify the fix with operators.

### Publication

**[SurgClip](https://ieeexplore.ieee.org/document/11582803)** · First author, CSCWD 2026 · [Code and experiments](https://github.com/YueranCao2001/surgclip)

I adapted CLIP to rank seven surgical phase descriptions for each video frame. I measured retrieval accuracy and estimated storage savings from vector compression. In a separate CPU benchmark, quantizing the adapter to INT8 cut its file size by 74.7% but more than tripled its latency.

[![Adapter-only benchmark. FP32 to INT8 reduced file size from 2.006 to 0.507 MiB and raised CPU latency from 0.0474 to 0.1605 ms.](./figures/surgclip.svg)](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json)

Adapter only, excluding the CLIP backbone · [Benchmark data](https://github.com/YueranCao2001/surgclip/blob/main/results/int8_benchmark_summary.json)

### Technical stack

**Models & data** · Python, PyTorch, Transformers, scikit-learn, SciPy, SQL  
**Applications & 3D** · TypeScript, React, Electron, Three.js, C++  
**Infrastructure** · FastAPI, PostgreSQL, Redis, Docker, Linux, Playwright

[LinkedIn](https://www.linkedin.com/in/yueran-cao-50bb88328/) · [Hugging Face](https://huggingface.co/YueranCao2001) · [Kaggle](https://www.kaggle.com/yuerancao2001)
